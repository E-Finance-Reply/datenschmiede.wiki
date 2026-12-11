Architektur und Interna der Extension — gedacht für Entwicklung und Review. Funktionale Beschreibung in der [Funktionalen Dokumentation](Funktionale-Dokumentation), Formate unter [Dateiformate](Dateiformate), Messwerte unter [Performance](Performance).

## Architekturüberblick

Die Extension besteht aus vier Teilen: dem **Extension-Host** (TypeScript, gebündelt nach `dist/extension.js`), der **Kommandozeile** (ebenfalls TypeScript, gebündelt nach `dist/cli.js`, läuft in Node.js ohne VS Code), den **Webviews** der Editoren und des Import-Reviews (ungebündeltes Vanilla-JavaScript unter `media/`) und den **Python-Skripten** unter `python/`: `generate.py` (mit `sql_writer.py`) für Lauf und Vorschau, `notebook_kernel.py` als Notebook-Kernel und `profile_data.py` für das Profil von Datendateien beim Import.

Was beide TypeScript-Bündel brauchen — Modelle, TOML/CSV, Validierung, der Plan eines Laufs, der Python-Prozess —, kommt ohne VS Code aus; nur Editoren, Seitenleiste, Befehle und Benachrichtigungen hängen an der VS-Code-API.

```mermaid
flowchart TB
    subgraph host["Extension-Host (dist/extension.js)"]
        ext["extension.ts<br/>Aktivierung, Befehle"]
        index["WorkspaceIndex<br/>1 Watcher-Satz, 1 Cache"]
        diag["WorkspaceDiagnostics<br/>Problems-Ansicht"]
        side["sidebar/<br/>5 Baumansichten"]
        editors["Table-, Mengen-, Projekt-, Lookup-Editor<br/>(CustomTextEditorProvider)"]
        notebook["GeneratorNotebook<br/>FileGeneratorNotebook"]
        refs["refs/<br/>Umbenennen, Verwendungen"]
        imp["import/<br/>Quellen, Review"]
        run["project/run.ts + planRunner.ts<br/>Lauf mit Fortschritt"]
    end
    subgraph core["ohne VS Code (in beiden Bündeln)"]
        ws["workspace/<br/>Dateien als Daten, Prüfung"]
        plan["project/plan.ts<br/>Plan bauen"]
        proc["project/runnerProcess.ts<br/>Python-Prozess, JSON-Zeilen"]
    end
    cli["cli/ (dist/cli.js)<br/>run, validate"]
    subgraph webviews["Webviews (media/)"]
        editorJs["table.js, project.js +<br/>diagram.js, lookup.js"]
        importJs["import.js"]
    end
    subgraph python["Python (3.10+)"]
        gen["generate.py + sql_writer.py<br/>Lauf & Vorschau"]
        profile["profile_data.py<br/>Profil von Datendateien"]
        kernel["notebook_kernel.py<br/>1 Prozess je Notebook"]
        checks["Prüfskript<br/>Syntax, validate"]
    end
    files[(".td / .tdset / .lkp / .tdgen /<br/>.filegen / .tdproject")]

    ext --> index
    index --> diag
    index --> side
    index --> editors
    index --> refs
    index --- files
    diag --> ws
    editors <-->|postMessage JSON| editorJs
    imp <-->|postMessage JSON| importJs
    notebook <-->|"JSON-Zeilen (stdin/stdout)"| kernel
    run --> plan
    run --> proc
    imp --> proc
    cli --> ws
    cli --> plan
    cli --> proc
    ws --- files
    proc -->|Plan-JSON-Datei| gen
    proc -->|Anfrage-JSON| profile
    gen -->|"Ereignisse (JSON-Zeilen, stdout)"| proc
    diag -->|ein Aufruf für alle Dateien| checks
```

Grundsätze:

- **Modell-Schichten sind vscode-frei** (`table/model.ts`, `generator/types.ts`, `generator/base.ts`, `generator/parameters.ts`, `project/diagram.ts`, `project/plan.ts`, `setop/` (Modell, TOML, Prüfung, benötigte Tabellen), `workspace/`, `refs/` außer `commands`/`follow`/`workspace`, `import/` außer Befehl, Review-Panel und dem Start des Profils, …) — einfach testbar und von der Kommandozeile nutzbar. esbuild prüft das für `dist/cli.js`: Dort ist `vscode` nicht als extern markiert, ein Import, der es erreicht, lässt den Build scheitern.
- **Webviews sind ungebündelt**: `media/*.js` wird direkt geladen, ohne Build-Schritt; gemeinsame Bausteine liegen auf `window.DatenschmiedeCommon` (`common.js`) und in `main.css`. Logik, die aus `src/` gespiegelt wird (Kardinalität, Generator-Anzeige, Platzhalter-Prüfung, geordnete Parameterpaare), ist bewusst doppelt vorhanden und wird beidseitig gepflegt.
- **Eine Quelle je Zuständigkeit**: Einlesen zentral im `WorkspaceIndex` (bzw. `workspace/source.ts` auf der Kommandozeile), Prüfregeln zentral in `workspace/validate.ts`, der Plan zentral in `project/plan.ts`, der Python-Prozess zentral in `project/runnerProcess.ts`, die Stellen, an denen ein Name steht, zentral in `refs/sites.ts`.
- **Alles ist UTF-8 ohne BOM**; die Helfer stehen zentral in `src/encoding.ts`.
- **Alle Formate werden in festem, git-diff-freundlichem Layout geschrieben**; Kommentare/Code der Nutzer bleiben verbatim erhalten (z. B. Zell-Code in `.tdgen`).

## Modulstruktur

```
src/
├── extension.ts          Aktivierung: Index, Editoren, Notebooks, Seitenleiste, Diagnostics, Befehle
├── workspaceIndex.ts     Gemeinsamer Datei-Index (Watcher, Cache, Change-Events)
├── diagnostics.ts        Befunde aus workspace/ → Problems-Ansicht
├── diagnosticMessages.ts Texte der Befunde (über l10n.ts übersetzt, auch für die Kommandozeile)
├── pythonCodeChecks.ts   Python-Prozess der Code-Prüfungen, mit Ergebnis-Cache
├── l10n.ts               Übersetzer für Code mit und ohne VS Code
├── editorWebview.ts      Gemeinsames der vier Custom Editoren (HTML-Hülle, Parse-Fehler, Zurückschreiben)
├── diagramExport.ts      SVG eines Diagramms speichern (ER-Diagramm des Projekt-Editors)
├── newFile.ts            „Neu …“-Befehle: Ordner bestimmen, Namen erfragen, Gerüst schreiben
├── notebookKernel.ts     Notebook-Controller: ein Python-Prozess je Notebook
├── notebookCells.ts      Gemeinsames der Notebook-Abbildungen (Methodenrümpfe, Kopfzelle)
├── dateText.ts           Datums- und Uhrzeittexte lesen und prüfen (Stichtag, Generator-Parameter)
├── encoding.ts           UTF-8-Helfer (decode/encode/Stream-Decoder/pythonEnv)
├── outputChannel.ts      Ausgabekanal „Datenschmiede“ (Lauf-Protokolle)
├── tomlUtil.ts           TOML-Hilfen, ParseError mit Position
├── util.ts               Kleinkram (Nonce, Ranges, relative Links aus Beschreibungen, …)
├── workspace/            der Workspace als Daten, ohne VS Code:
│   ├── items.ts          Pfad, Rohtext und Modell jeder Datei; Referenzlisten der Editoren
│   ├── source.ts         den Workspace von der Platte lesen (Kommandozeile)
│   ├── validate.ts       Prüfung aller Dateien samt dateiübergreifender Befunde
│   ├── codeChecks.ts     Prüfungen mit Python: Syntax der Zellen, validate je Spalte
│   └── findings.ts       Befund mit Position (Diagnostic bzw. pfad:zeile:spalte)
├── sidebar/              views.ts (fünf Baumansichten), commands.ts (Als Text öffnen, Im Explorer anzeigen)
├── table/                .td: model, toml, repository, editorProvider, validation, references,
│                         cardinality, preview, previewDocument, webviewStrings, commands/
├── lookup/               .lkp: model, csv, import (Zellblöcke, CSV), importFlow, repository,
│                         editorProvider, webviewStrings, commands/
├── generator/            Spaltengeneratoren:
│   ├── base.ts           GeneratorBase/GeneratorSpec (deklarative Basisklasse)
│   ├── types.ts          Parametertypen, GeneratorConfig, Referenzen, Vorlagen
│   ├── builtins/         je Datei ein eingebauter Generator, index.ts als Register
│   ├── configToml.ts     der Generator-Teil eines [[columns]]-Blocks
│   ├── custom.ts         custom:<name> aus .tdgen-Dateien
│   ├── notebook.ts       Notebook-Serializer und -Controller für .tdgen
│   ├── notebookCells.ts  Abbildung Datei ↔ Zellen (Rollen, Doku-Zellen)
│   ├── parameters.ts     die Parameterdefinition in ihren drei Schreibweisen (parameters()-Zelle,
│   │                     [[parameters]]-Block, GeneratorParameter) samt ihrer Prüfung
│   ├── pyliteral.ts      Python-Literal-Parser für die parameters()-Zelle
│   └── model/toml/repository
├── filegen/              .filegen: model, toml, validation, notebook, notebookCells, repository,
│                         generator (ein Dateigenerator als Generator mit Parametern)
├── setop/                .tdset: model (die Mengenoperation und ihr Ergebnis als Tabelle), toml,
│                         validation (gegen die Tabellen des Workspace), references (benötigte Tabellen),
│                         preview, repository, editorProvider (Webview des Table Editors), commands/
├── project/              .tdproject: model, toml, validation, editorProvider, webviewStrings,
│                         diagram (ER-Modell), outputFiles, pickerTree, runResults (letzter Lauf),
│                         python (ms-python-API), requirementsCheck (Paketprüfung, ohne VS Code),
│                         requirements (Prüfung und pip-Aufgabe im Editor),
│                         plan (Plan bauen, ohne VS Code), run (Lauf im Editor),
│                         planRunner (Plan-Datei, Benachrichtigungen, Protokoll),
│                         runnerProcess (Python-Prozess und JSON-Zeilen, ohne VS Code),
│                         commands/ (u. a. copyCommandLine)
├── refs/                 Namen und Verweise: sites (wo ein Name steht), rename, usages,
│                         detect (Umbenennung im Editor erkennen), follow (nachziehen),
│                         workspace (Index → Verweis-Workspace), commands
├── import/               Tabellen importieren: ddl/ (SQL-Skripte), bigquery/, csvHeader,
│                         profile/ (Datendateien über Python), delimited, typeMap, suggest,
│                         model (Entwurf), review, plan, reviewPanel, webviewStrings, commands/
└── cli/                  Kommandozeile: main, cli, args, context, python, runCommand,
                          validateCommand, commandLine, strings
media/                    table.js, project.js, diagram.js, lookup.js, import.js, common.js, main.css
python/
├── generate.py           Lauf & Vorschau (Plan-JSON → Dateien/Ereignisse)
├── sql_writer.py         Dateityp SQL: Dialekte, INSERT, CREATE TABLE, Fremdschlüssel
├── profile_data.py       Profil von Datendateien für den Import
├── notebook_kernel.py    persistenter Kernel je .tdgen/.filegen-Notebook
└── tests/                pytest: Lauf, Generatoren, Schreiber, SQL, Kind-Datensätze, Seed, Leer-Anteile,
                          Eindeutigkeit, Hierarchie, Beziehungen (Bedingungen, Anteile, fehlende Datensätze),
                          nachträglich gefüllte Fremdschlüssel, Mengenoperationen, Parameter der Dateigeneratoren,
                          Profil, Kernel
syntaxes/                 TextMate-Grammatiken der Rohtext-Ansicht (gemeinsames TOML, Python eingebettet, .lkp)
language-configuration/   Kommentare, Klammern und Anführungszeichen der Rohtext-Ansicht
l10n/ + package.nls*      Lokalisierung (Standard Englisch, Deutsch als Übersetzung)
```

Die Tests des Extension-Hosts liegen als `<name>.test.ts` neben dem Code, den sie prüfen (siehe [Build & Entwicklung](#build--entwicklung)).

## Workspace-Index

`workspaceIndex.ts` ist die einzige Einlese-Instanz des Extension-Hosts für alle `.td`-, `.tdset`-, `.tdgen`-, `.filegen`-, `.lkp`- und `.tdproject`-Dateien: **ein** FileSystemWatcher-Satz, **ein** gebündeltes (debounced, 400 ms) Änderungs-Event und **ein** gecachter Einlese-Stand — statt dass Diagnostics, Sidebar, Tabellen- und Projekt-Editor jeweils eigene Watcher halten und den Workspace mehrfach einlesen.

- **Invalidierung** durch drei Quellen: Datei-Änderungen auf der Festplatte (Watcher), Eingaben in offenen Editoren (`onDidChangeTextDocument` — gelesen wird immer der aktuelle Buffer-Stand) und das Schließen eines Editors (zurück zum Festplatten-Stand).
- **`snapshot()`** liefert einen vollständigen, in sich konsistenten Stand (`tables`, `sets`, `generators`, `fileGenerators`, `lookups`, `projects` — je Eintrag Pfad, Rohtext, geparstes Modell bzw. `ParseError` mit Position, dazu die URI). Parallele Aufrufer teilen sich denselben laufenden Einlese-Vorgang.
- Die Einträge sind die Typen aus `workspace/items.ts`, ergänzt um die URI. Dieselben Typen liefert auf der Kommandozeile `workspace/source.ts`, das den Workspace von der Platte liest — Prüfung und Plan sehen also in beiden Fällen dieselben Daten.
- Eingelesen wird mit **einem** `findFiles`-Durchlauf, parallel gelesen, Ergebnis in stabiler Pfad-Reihenfolge — damit „erster Treffer gewinnt“-Deduplizierungen (doppelte logische Namen) über Snapshots hinweg, in Editoren und Lauf dieselbe Datei wählen.
- Das Change-Event transportiert die **betroffenen Dateiarten**, sodass Abnehmer gezielt reagieren — Tippen in einer `.td` baut die Projektliste der Sidebar nicht neu.

## Sidebar

`sidebar/views.ts` registriert fünf `TreeDataProvider` in einem eigenen Aktivitätsleisten-Container: Projekte, Schema, Mengenoperationen, Nachschlagelisten, Generatoren. Sie sind reine **Sichten auf den Index**, nie eine zweite Wahrheit.

- Einträge werden **eifrig** gebaut (`prime`), auch für eine zugeklappte oder verborgene Ansicht — alle fünf teilen sich denselben Snapshot, das kostet einen Durchlauf für die ganze Leiste. `getChildren` liefert dann synchron.
- Beschriftet wird mit dem Namen **aus** der Datei; der Dateiname erscheint nur im Tooltip, unter der als Markdown gerenderten Beschreibung (`MarkdownString`, bewusst nicht `isTrusted`). Eine Datei mit kaputtem TOML hat keinen Namen — sie erscheint mit Warnsymbol und Pfad.
- Die **Schema-Ansicht** verschachtelt nach den punktgetrennten Segmenten des `schema`-Felds. Ihr Filter läuft gegen den vollen logischen Namen und steht, solange er aktiv ist, als Beschreibung in der Titelzeile; der Kontextschlüssel `datenschmiede.schemaFiltered` tauscht dann den Filter-Knopf gegen „Schema-Filter aufheben“. „Alle aufklappen“ geht über `reveal` (VS Code beachtet `collapsibleState` nur beim ersten Rendern), weshalb diese Ansicht `getParent` implementiert.
- Datengeneratoren und Dateigeneratoren teilen sich eine Liste — gleiche Benennung, gleicher Einsatzort; das Datei-Icon sagt bereits, welche Art eine Zeile ist.
- Die Aktionen hängen an `contextValue`-Werten der Einträge (`datenschmiede.project`, `.table`, `.set`, `.lookup`, `.generator`, `.fileGenerator`, mit `.invalid` für kaputte Dateien) und stehen in `package.json` unter `view/item/context`; leere Ansichten füllt `viewsWelcome`. Befehle, die aus Seitenleiste, Explorer und Befehlspalette kommen können, wandeln ihr Argument über `toUri` (`sidebar/commands.ts`) in eine Datei-URI.

## Custom Editoren (Webviews)

`table/editorProvider.ts`, `setop/editorProvider.ts`, `project/editorProvider.ts` und `lookup/editorProvider.ts` registrieren je einen `CustomTextEditorProvider` (Viewtypes `datenschmiede.tableEditor`, `.setEditor`, `.projectEditor`, `.lookupEditor`). Gemeinsame Mechanik (`editorWebview.ts`):

- Die Webview lädt ungebündeltes JS aus `media/` (mit Nonce/CSP) und erhält ihre **lokalisierten Beschriftungen** als String-Objekt aus `webviewStrings.ts` — die Webview selbst enthält keine l10n-Logik.
- **Dokument → Webview**: Bei `ready` und bei jeder Dokumentänderung parst der Provider den Text und postet das Modell; kaputtes TOML/CSV ergibt eine Fehleranzeige im Editor plus exakte Position in der Problems-Ansicht.
- **Webview → Dokument**: Editieren postet `{ type: 'edit', … }` mit dem vollständigen Modell; der Provider serialisiert es in das feste Datei-Layout und ersetzt den Dokumenttext per `WorkspaceEdit` — dadurch funktionieren Undo/Redo, Dirty-Flag und „Reopen With Text Editor“ nativ. `SelfEdits` wendet die Änderungen eines Editors **nacheinander** an: Jede baut ihren `WorkspaceEdit` erst, wenn die vorige angewendet ist, sodass zwei unmittelbar aufeinanderfolgende nicht gegen einen veralteten Dokumentstand laufen und verloren gehen. Daran erkennt der Provider auch die eigenen Änderungen wieder; ein Änderungsereignis ohne Inhaltsänderung (nur der Dirty-Status) setzt das Formular nicht zurück.
- **Umbenennungen**: Table- und Lookup-Editor vergleichen den Stand vor und nach einer Änderung (`refs/detect.ts`); unterscheidet sich nur ein Name, bietet `refs/follow.ts` an, die Verweise nachzuziehen (siehe [Namen und Verweise](#namen-und-verweise)).
- **Der Editor einer Mengenoperation ist der Table Editor in einem zweiten Modus**: `setop/editorProvider.ts` lädt dieselbe Webview (`media/table.js`, mit `mode: 'set'` in der ersten Nachricht) und reicht ihr die Mengenoperation als `SetForm` — ihr Ergebnis als Tabelle (`setAsTable` in `setop/model.ts`: die Ergebnisspalten mit dem Datentyp, den die erste Tabelle liefert, und die Ausgabe-Einstellungen), daneben die Operanden. Übersicht, Struktur-Tabs und Vorschau sind dadurch dieselben wie bei einer Tabelle, und was die Ausgabe einer Tabelle prüft oder in den Plan schreibt, arbeitet unverändert auf einer Mengenoperation; nur der Spalten-Tab weicht dem Tab „Mengenoperation“. Die wählbaren Tabellen mit den Datentypen ihrer Spalten kommen fertig vom Host (`toSetSourceTables` in `workspace/items.ts`).
- **Mengenoperationen im Projekt**: Der Auswahlbaum des Tabs „Tabellen“ (`project/pickerTree.ts`) führt sie als Zeilen neben den Tabellen. Hakt man eine an, schickt die Webview nur die Auswahl; der Host trägt sie unter `[[sets]]` ein und ergänzt in derselben Änderung die Tabellen, die sie liest, samt allem, was diese über Fremdschlüssel und Generatoren brauchen (`addSetEdges` in `setop/references.ts` erweitert dafür die Kanten der benötigten Tabellen).
- Workspace-Auswahllisten (referenzierbare Tabellen, Listen, Generatoren, Dateigeneratoren) kommen aus dem **WorkspaceIndex** (aufbereitet über `workspace/items.ts`) und werden bei dessen Change-Event nachgeschoben.
- Der Table Editor persistiert Grid-Spaltenbreiten geräteweit über `globalState` (`datenschmiede.columnWidths`).
- Die **Datei-Vorschau** (`table/commands/previewFile.ts`) öffnet ihr Ergebnis als virtuelles Dokument eines eigenen URI-Schemas (`table/previewDocument.ts`): schreibgeschützt und nie „geändert“, sodass beim Schließen keine Speichern-Frage kommt.

Das **Import-Review** ist kein Custom Editor, sondern ein `WebviewPanel` (`import/reviewPanel.ts`, Seite `media/import.js`). Der Entwurf bleibt im Extension-Host; die Seite arbeitet auf einer Kopie, von der nur die Entscheidungen der Nutzer übernommen werden (`import/review.ts`), und jeder Pfad kommt aus dem im Host berechneten Plan (`import/plan.ts`). Geschrieben wird in **einem** `WorkspaceEdit`, sodass ein Rückgängig den ganzen Import zurücknimmt.

### ER-Diagramm

`project/diagram.ts` baut das Diagramm-Modell im Host — aus dem Projektmodell, den geparsten `.td`-Einträgen und den Zeilen der Übersicht „Generierte Dateien“ (deren geschätzte Min-/Max-Anzahlen wiederverwendet statt neu berechnet werden), ergänzt um die **echten** Zahlen des letzten Laufs aus `runResults.ts`. Bewusst vscode-frei.

Gezeichnet wird in `media/diagram.js`: SVG mit vollautomatischem Layout nach Sugiyama — Longest-Path-Layering (referenzierte Tabellen links), Barycenter-Durchläufe gegen Kreuzungen, vertikale Relaxation. Die Kästen sind rein lesend, die **Ansicht** lässt sich verschieben und zwischen 10 % und 300 % zoomen; ein Verweis auf die eigene Tabelle wird als Schleife gezeichnet. Alle Farben kommen aus VS-Code-Theme-Variablen, damit helle, dunkle und kontrastreiche Themes funktionieren; die Schlüssel-Symbole sind eigene Pfade statt Zeichen der Codicon-Schrift. Standardmäßig zeigen die Kästen nur Schlüsselspalten (jede PK, jede FK und jede von einer Kante referenzierte Zielspalte), „Alle Spalten“ zeigt alle (ab 30 weiteren fasst „+n weitere“ den Rest zusammen). Der SVG-Export schreibt die Farben des Moments fest in die Datei, sodass sie auch außerhalb von VS Code aussieht wie im Editor; gespeichert wird sie über `diagramExport.ts`, das prüft, ob der Text aus der Webview wirklich dieses SVG-Dokument ist.

Ein nachträglich gefüllter Fremdschlüssel wird gestrichelt gezeichnet. Mengenoperationen erscheinen im Diagramm nicht: Es zeigt die Tabellen und ihre Fremdschlüssel.

## Generator-System

`generator/base.ts` definiert die deklarative Basisklasse: Ein `GeneratorSpec` (id, Name, Beschreibung, Parameterliste, optionale Anzeige-Vorlage) reicht; `GeneratorBase` leitet daraus Parameter-Parsing (`parseParams`/`encodeParams` für das `.td`-TOML), Anzeige-Text (`displayString`), Validierung (`validate` → Problems-Ansicht) und die benötigten Referenzen (`requiredRefs` → Generier-Reihenfolge und Tabellen-Mitnahme im Projekt) generisch ab.

- **Eine Parameterdefinition für alles, was Parameter hat**: Die Felder von `GeneratorParameter` (`generator/types.ts` — `name`, `type`, `description`, `choices`, `required`, `placeholder`, `atMost`) gelten für eingebaute Generatoren, eigene Generatoren und eigene Dateigeneratoren gleich. `generator/parameters.ts` hält die drei Schreibweisen im Gleichschritt — das Dict der `parameters()`-Zelle, den `[[parameters]]`-Block der Datei und das Objekt, das ein eingebauter Generator direkt deklariert — und prüft die Definition selbst (`checkParameterDefinitions`: fehlender oder doppelter Name, unbekannter Typ, ein `at_most`, das keinen anderen Parameter der Liste nennt).
- **`orderedPairs`** sind die Parameterpaare, deren erster nicht größer als der zweite sein darf (`[['min', 'max']]`) — Zahlen, Datumswerte oder Uhrzeiten; abgelesen am `atMost` der Parameter (`orderedPairsOf`). Weil die Regel deklarativ ist, wendet der Table Editor sie an, ohne den Generator zu kennen.
- **`referenceSlots`** ist der eine Durchlauf über alle Stellen einer Konfiguration, die etwas anderes nennen (Tabelle, Liste, Spalte, eigene Spalte, `{spalte}`-Platzhalter). Daraus lesen sowohl `requiredRefs` als auch das Umbenennen (`refs/sites.ts`) — sie können sich also nicht widersprechen.
- Die eingebauten Generatoren unter `builtins/` (je Datei einer, `index.ts` als Register in der Reihenfolge der Auswahlliste) überschreiben nur Abweichendes. `builtins/defaultByType.ts` ist der Generator „Default by Type“, der den Standard ausdrücklich wählt; die Werte selbst erzeugt `default_by_type` im Läufer. Die Gegenstücke der Generatoren mit eigenen Parametern stehen in `python/generate.py` im Register `BUILTIN_GENERATORS` (`Runner.gen_date_range`, `gen_sequence`, `gen_normal`, …).

**Benutzerdefinierte Generatoren** (`custom.ts`) entstehen aus den `.tdgen`-Dateien des Index: id `custom:<name>`, Parameter aus den `[[parameters]]`-Blöcken, Anzeige-Vorlage aus `display`. Unbekannte Parameter-Schlüssel im `.td` bleiben beim Parsen erhalten, damit nach dem Umbenennen eines Parameters nichts stillschweigend verloren geht — die Validierung meldet sie stattdessen.

**Dateigeneratoren** sind dieselbe Art Ding (`filegen/generator.ts`): `FileGenerator` erbt von `GeneratorBase` und bekommt die Parameterliste seiner `.filegen`-Datei. Prüfung der Werte, die eine Tabelle in `[output.params]` setzt, die Tabellen und Listen, die diese Werte nennen (Generier-Reihenfolge, Mitnahme im Projekt, Umbenennen), und das Schreiben in die `.td`-Datei kommen dadurch aus der Basisklasse. Seine id beginnt mit `filegen:`, damit sie nie auf das `custom:<name>` eines gleichnamigen Spaltengenerators trifft, und seine Werte gelten für die ganze Datei (`scope: 'file'`) — ein `{…}` darin ist Text, kein Verweis auf eine Spalte. Im Läufer kommen die Werte als `ctx.params` an, mit einem leeren Text für jeden deklarierten Parameter ohne Wert.

Parametertypen sind die Spaltentypen plus `lookup`, `table`, `column` (bezieht seine Auswahl aus dem vorangehenden `table`-/`lookup`-Parameter oder, nach einem `own_column`-Parameter, der eine Fremdschlüssel-Spalte nennt, aus der Tabelle, auf die dieser zeigt) und `own_column` (Spalte der eigenen Tabelle; erzwingt Generier-Reihenfolge *vor* der konfigurierten Spalte).

### Parameter-Vorlagen (`{spalte}`)

Jeder Parameter, der freien Text aufnimmt (also alles außer den Referenztypen und `boolean`), darf statt eines festen Werts `{spalte}`-Platzhalter enthalten. `paramTemplateColumns` in `generator/types.ts` liest sie aus; die Basisklasse

- **validiert** die referenzierten Spalten (`gen-own-column-not-found`) und überspringt für so einen Wert die Datentyp-Prüfung — `{obergrenze}` in einem `integer`-Parameter ist kein „keine Zahl“,
- trägt sie in `requiredRefs.ownColumns` ein, wodurch sie **vorher** erzeugt werden.

Der eingebaute `combine`-Generator ist genau dieser Mechanismus ohne weiteres Zutun — deshalb hat er keine eigene Validierung.

Im Läufer (`Runner.generate_column`) wird eine Spalte mit solchen Parametern **gruppiert nach den aufgelösten Werten** erzeugt: `resolve_param_template` ersetzt die Platzhalter je Datensatz, `groupby(...).indices` liefert die Zeilenpositionen je Kombination, und je Kombination läuft der Generator einmal mit gewöhnlichen Einzelparametern; die Ergebnisse werden über den Positionsindex wieder eingestreut. Dadurch unterstützt **jeder** Generator per-Datensatz-Parameter, ohne davon zu wissen. Damit eigener Code weiterhin zeilenweise passt, bekommt `Context` die Positionen der aktuellen Gruppe (`_slice`), sodass `ctx.column`, `ctx.related` und `ctx.lookup_value` genau deren Datensätze liefern. `combine` selbst löst seine Vorlage vektorisiert in einem Durchgang auf, ohne Gruppierung.

## Notebooks & Python-Kernel

`.tdgen` öffnet als Notebook-Typ `datenschmiede-generator`, `.filegen` als `datenschmiede-filegen`:

- Der **Serializer** bildet die TOML-Datei über `notebookCells.ts` auf Zellen ab (Markdown-Kopf, Einstellungen, `parameters()`, Scratch, Methoden-Zellen; vor jeder Code-Zelle eine kleine Doku-Markdown-Zelle). Jede Zelle trägt ihre Rolle in den Metadaten (`datenschmiedeRole`); beim Speichern wird daraus wieder die Datei — Zell-Code verbatim, `[[parameters]]` aus dem Rückgabewert der `parameters()`-Zelle (geparst über `pyliteral.ts`, für beide Notebook-Typen in `generator/parameters.ts`). Was beide Notebook-Typen gleich machen, steht in `src/notebookCells.ts`.
- Der **Controller** (`NotebookKernelController` in `src/notebookKernel.ts`, je Notebook-Typ einer) startet **einen persistenten Python-Prozess je Notebook** (`python/notebook_kernel.py`, aufgelöst über die aktive Interpreter-Auswahl der Python-Extension). Protokoll: JSON-Zeilen auf stdin/stdout —

```
→ {"type": "init", "lookups": [...]}
→ {"type": "exec", "id": 1, "role": "generate", "code": "..."}
← {"id": 1, "ok": true, "outputs": ["..."]}
← {"id": 1, "ok": false, "error": "...", "ename": "...", "traceback": "..."}
```

- Alle Zellen laufen in **einem gemeinsamen Namespace** (volles Python wie in Jupyter). Nach dem Ausführen einer Methoden-Zelle ruft der Kernel die Methode automatisch mit den aktuellen Testwerten (`params`/`n` bzw. `df`/`params`) auf und zeigt das Ergebnis als Zell-Ausgabe; die `write`-Zelle eines Dateigenerators rendert dabei wie ein Lauf, mit den Standardeinstellungen einer Tabelle. Beim `init` bekommt der Kernel die Nachschlagelisten des Workspace, damit `ctx.lookup`/`ctx.lookup_value` auch im Notebook funktionieren. Outputs sind transient.
- Bekommt ein Generator in seiner Kopfzelle einen neuen Namen und wird gespeichert, bietet `refs/follow.ts` an, die `custom:<name>`-Verweise nachzuziehen.

## Generator-Lauf (Plan + Python-Läufer)

Der Lauf ist zweigeteilt: Der Extension-Host (oder die Kommandozeile) **baut einen Plan**, Python **führt ihn aus**. Es gibt bewusst keinen dauerhaften Python-Prozess — je Lauf/Vorschau wird einer gestartet.

```mermaid
sequenceDiagram
    participant U as Benutzer
    participant R as project/run.ts
    participant PR as planRunner.ts
    participant RP as runnerProcess.ts
    participant PY as generate.py (Python)

    U->>R: „Testdaten generieren“
    R->>R: Projekt parsen, Interpreter auflösen (ms-python-API)
    R->>R: requirements.txt gegen den Interpreter prüfen (requirementsCheck.ts)
    R->>R: Plan bauen (plan.ts) — Tabellen + Mengenoperationen + Lookups + tdgen-/filegen-Code + Ausgabe-Konfig + Seed/Stichtag
    R->>PR: writePlanFile(plan) → globalStorage/plan-<ts>.json
    PR->>RP: runRunnerProcess
    RP->>PY: spawn(pythonPath, generate.py, planFile, tempDir, cwd=Projektordner)
    PY-->>RP: {"event":"start", "seed", "reference_date", …}
    PY->>PY: topologisch sortieren (FK- + Generator-Referenzen)
    loop je Tabelle
        PY-->>RP: {"event":"table_start", …}
        PY->>PY: Spalten vektorisiert füllen, Eindeutigkeit herstellen, Leer-Anteile leeren
        PY->>PY: Datei schreiben — oder zurückstellen, bis verschachtelte Tabellen erzeugt sind
        PY->>PY: fertige Tabelle in den Zwischenspeicher, Arbeitskopie verwerfen
        PY-->>RP: {"event":"table_done", …} (+ "table_written" für Zurückgestelltes)
        RP-->>PR: Ereignis
        PR-->>U: Fortschritts-Notification aktualisieren
    end
    PY->>PY: Mengenoperationen berechnen und schreiben
    PY->>PY: Ladeskripte für SQL schreiben
    PY-->>RP: {"event":"done"} | {"event":"error", …}
    PR->>PR: Plan-Datei löschen
    PR-->>U: Ergebnis-Meldung + Protokoll im Ausgabekanal
```

Details:

- **Plan** (`project/plan.ts`, ohne VS Code): JSON mit allen ausgewählten Tabellen (Spalten mit `unique` und `null_percent`, Generator-Konfigurationen in snake_case, Ausgabe-Konfiguration samt Zielstruktur und den `params` eines eigenen Dateigenerators, `records` als Zahl oder `{min, max}` + treibender FK, `driving_lookup`; an Fremdschlüssel-Spalten `fk_deferred`; je Tabelle `relations` — die Beziehungen mit `name`, `share` (ihr Gewicht als Zahl, oder `null` in allen für gleiche Anteile und überall dort, wo ein Fremdschlüssel die Anzahl bestimmt) und je eingeschränktem Fremdschlüssel einem Eintrag in `keys` mit `column`, `conditions` (jede mit ihrem `connector`) und `create_missing` — sowie `missing_records`, die Fremdschlüssel anderer Tabellen (`table`, `column`, `relation`), denen der Lauf in dieser Tabelle fehlende Datensätze erzeugt), den ausgewählten Mengenoperationen (`sets`), den Nachschlagelisten-Daten, dem Code der benötigten `.tdgen`/`.filegen`-Generatoren sowie `seed` und `reference_date`, sofern das Projekt sie setzt. Der Editor schreibt ihn nach `globalStorage` (nicht in den Workspace), die Kommandozeile in den temporären Ordner des Systems; nach dem Lauf wird er gelöscht.
- **Prozess** (`project/runnerProcess.ts`, ohne VS Code): startet ein Skript aus `python/` mit der Plan-Datei, liest stdout als JSON-Zeilen und legt einen eigenen temporären Ordner für die DuckDB-Datei an, den es in jedem Fall wieder entfernt — auch wenn der Prozess abgebrochen wird. `planRunner.ts` setzt darauf Benachrichtigungen und Ausgabekanal des Editors, `src/cli` die Ausgabe im Terminal; das Profil des Imports (`import/profile/run.ts`) nutzt denselben Weg für `profile_data.py`.
- **Ereignis-Protokoll** (JSON-Zeilen auf stdout): `start` (mit `seed`, `seed_fixed`, `reference_date`) / `table_start` / `column_done` / `table_done` / `table_written` / `done` / `error` / `log` / `preview`. `log`-Events (aus `ctx.log`) und stderr landen im Ausgabekanal; rohe `print()`-Zeilen werden verworfen, weil stdout dem Protokoll gehört. `error` mit `code: "missing-packages"` löst die Notification mit Ein-Klick-Installation aus.
- **Zufall**: `Runner.stream(kind, *names)` leitet jeden Zufallsstrom aus dem Seed und der Identität seines Verwenders ab (Tabelle, Spalte, Nachschlage-Ziehung, Leer-Anteil, Neuziehen für Eindeutigkeit; Namen über CRC32, weil Pythons `hash()` je Prozess anders würfelt). Ohne Seed im Plan zieht der Läufer einen und meldet ihn mit dem `start`-Ereignis. Der Stichtag (`Runner.reference`) ist das „Heute“ der Datumsgeneratoren; Datei- und Ordnernamen nutzen den echten Laufzeitpunkt.
- **Eindeutigkeit und Leer-Anteile**: `Runner.unique_plan` bestimmt, was eindeutig sein muss; `make_unique` bzw. `make_key_unique` (zusammengesetzter Schlüssel) ziehen Duplikate gezielt neu und geben nach erfolglosen Versuchen mit einer Meldung auf. Geleert wird zuletzt, über `null_mask` genau mit dem verlangten Anteil.
- **Hierarchien**: `Runner.self_reference` zieht für jeden Datensatz einen früheren als Elternsatz; der Leer-Anteil bestimmt die Wurzeln, `limit_depth` die maximale Tiefe.
- **Beziehungen, Bedingungen und fehlende Datensätze**: `row_relation` hält je Datensatz einer Tabelle, zu welcher Beziehung er gehört. Bestimmt ein Fremdschlüssel die Anzahl, erzeugt `run_table` je Beziehung die Datensätze ihrer passenden Elternsätze — mit der Kardinalität der Tabelle —, sonst teilt `relation_shares` die Datensätze nach den Gewichten auf (abgerundet, der Rest geht an die größten Nachkommaanteile; ohne Gewichte gleichmäßig). `relation_groups` zerlegt die Werte einer Fremdschlüssel-Spalte nach Beziehung, und `fk_condition_mask` bestimmt je Beziehung, auf welche Datensätze der referenzierten Tabelle sie zeigen darf: „und“ bindet stärker, jedes „oder“ beginnt eine neue Alternative, und ein Datensatz muss alle Bedingungen mindestens einer Alternative erfüllen. Nach jeder Tabelle zählt `fill_missing` über `missing_need` für jeden Eintrag aus `missing_records`, was der fragenden Beziehung fehlt — einen Datensatz, wenn keiner passt, und für einen eindeutigen Fremdschlüssel, dessen Tabelle ihre Anzahl schon kennt (`planned_rows`), so viele, dass jeder Datensatz der Beziehung ein eigenes Ziel hat —, und erzeugt die Tabelle dann noch einmal, höchstens `MISSING_PASSES` (drei) Mal. Die Gruppen dafür (`missing_groups`, bei „oder“ eine je Alternative) hängt `plan_additional` hinter die eigenen Datensätze der Tabelle; `meet_conditions` macht nach jeder erzeugten Spalte deren Werte in diesen Datensätzen passend (setzen, neu ziehen, passende Listenzeile), und `check_additional` prüft am Ende, dass jeder von ihnen jede Bedingung erfüllt — sonst bricht der Lauf ab.
- **Nachträglich gefüllte Fremdschlüssel**: `late_columns` nennt die Spalten einer Tabelle, die erst entstehen, wenn die Tabelle existiert, auf die sie zeigen — den markierten Fremdschlüssel und alles, was aus ihm liest. Für die Reihenfolge der Tabellen zählt er nicht; die Datei der Tabelle wird geschrieben, sobald auch diese Spalten gefüllt sind.
- **Mengenoperationen**: `toPlanSet` macht aus jeder ausgewählten Mengenoperation einen Eintrag in `plan.sets` (`PlanSet`) — die Ergebnisspalten mit dem Datentyp der ersten Tabelle, je Operand Tabelle, Operation und Quellspalten, und dieselbe Ausgabe-Konfiguration wie bei einer Tabelle. Der Läufer berechnet sie nach der letzten Tabelle, in der Reihenfolge des Plans: `set_tables` hält die Tabellen, die sie lesen, bis dahin im Zwischenspeicher, `operand_frame` liest die Quellspalten einer Tabelle unter den Namen der Ergebnisspalten, `combine_set` verknüpft von der ersten zur letzten, und `write_output` schreibt das Ergebnis wie eine Tabelle. Zwei Datensätze sind gleich, wenn sie in jeder Spalte übereinstimmen (`set_key_part`: fehlende Werte gelten wie in SQL als gleich); die Reihenfolge ist die des bisherigen Ergebnisses, bei einer Vereinigung gefolgt von dem, was die Tabelle hinzufügt. Gemeldet wird mit `table_start`/`table_done` und `kind: "set"`, hinter den Tabellen gezählt.
- **Kind-Datensätze**: `Runner.embedded_tables` ermittelt, welche Tabellen eine Datei verschachtelt; solange eine davon fehlt, bleibt die Datei zurückgestellt (`table_done` mit `deferred`), danach folgt `table_written`. `attach_children` hängt die Kind-Datensätze beim Rendern an.
- **SQL**: `sql_writer.py` hält je Dialekt einen Datensatz mit Quoting, Literalen, Typnamen, Blockgrößen und Einbindungsbefehl; `write_load_scripts` schreibt am Ende je Dialekt ein `load_order.sql` mit Reihenfolge und Fremdschlüsseln.
- **Abbruch** über das CancellationToken der Fortschritts-Notification bzw. <kbd>Strg</kbd>+<kbd>C</kbd> auf der Kommandozeile. Ein zweiter Lauf desselben Projekts wird abgewiesen, solange der erste läuft.
- **Vorschau** (`table/preview.ts`) nutzt denselben Läufer mit einem Mini-Plan (20 Datensätze, Ziel-Tabelle + rekursiv referenzierte Tabellen) und der aktiven Python-Umgebung — ganz ohne Projekt. Die Werte-Vorschau bekommt ein `preview`-Ereignis, die Datei-Vorschau lässt die Datei rendern und öffnet sie als schreibgeschütztes virtuelles Dokument. Weil jede Tabelle dabei dieselbe Handvoll Datensätze bekäme, findet ein eindeutiger Fremdschlüssel nicht immer genug eigene Ziele: `Runner.preview_records` gibt einer solchen Tabelle so viele Datensätze, wie er bedienen kann, und meldet die Zahl im Protokoll. Die Vorschau einer Mengenoperation (`setop/preview.ts`) baut denselben Mini-Plan aus den Tabellen, die sie liest, und lässt nur diese eine Mengenoperation berechnen.

### Zwischenspeicher (`TableStore`)

Fertige Tabellen wandern sofort aus dem Arbeitsspeicher in einen Zwischenspeicher; nur die gerade erzeugte Tabelle liegt vollständig im RAM. Alles bereits Fertige wird **spaltenweise** zurückgelesen, wenn eine spätere Tabelle es braucht (FK-Ziehung, `ctx.table`, `ctx.related`, zeilentreue Nachschlage-Ziehungen über FK-Grenzen). Damit wird aus „Summe aller Tabellen“ ungefähr „die größte einzelne“.

- `DuckStore` — eine temporäre DuckDB-Datenbank (nach dem Lauf gelöscht); materialisiert nur die tatsächlich angefragte Spalte. Gewählt, sobald das Paket `duckdb` importierbar ist.
- `MemoryStore` — der Rückfall ohne `duckdb`: dieselbe Schnittstelle, Daten bleiben im Prozess. `release(keep)` verwirft dort Tabellen, die keine kommende Tabelle mehr lesen kann.

Zusätzlich arbeitet der Lauf **kettenweise in die Tiefe**: eine FK-Kette wird fertiggestellt, bevor die nächste beginnt, damit Elterntabellen früh freigegeben werden können. Eine zurückgestellte Datei hält ihre Tabelle und deren verschachtelte Tabellen so lange, bis sie geschrieben ist. Messwerte dazu stehen unter [Performance](Performance).

## Diagnostics

Die Prüfregeln stehen ohne VS Code in `workspace/validate.ts`: Es prüft alle sechs Dateiarten eines Workspace — TOML-/CSV-Struktur (mit Position aus `ParseError`), Tabellen-Validierung inklusive Zyklen (`findTableCycle`/`findColumnCycle`) und der Beziehungen (an der Zeile ihres `[[relations]]`- bzw. `[[relations.keys]]`-Blocks, über `findRelationLineInfo` in `table/toml.ts`), Projekt-Validierung, Mengenoperationen (die Datei für sich über `setop/validation.ts`, an der Zeile des betroffenen `[[operands]]`- oder `[[columns]]`-Blocks, ihre Ausgabe mit den Prüfungen einer Tabelle; die Auswahl eines Projekts über `validateProjectSets` in `project/validation.ts`, an der Zeile des `[[sets]]`-Eintrags), Lookup-Gewichte, Generator-Parameter und die Werte für die Parameter eines Dateigenerators, die Parameterdefinitionen selbst, Knoten der JSON-/XML-Zielstruktur samt Kind-Datensätzen, `.tdgen`- und `.filegen`-Dateien und doppelt vergebene Namen von Tabellen und Mengenoperationen (die sich einen Namensraum teilen), Generatoren, Dateigeneratoren und Nachschlagelisten — und liefert Befunde mit Position (`workspace/findings.ts`). Die Texte kommen aus `diagnosticMessages.ts`.

`diagnostics.ts` ist die **einzige** Quelle der Problems-Ansicht (`DiagnosticCollection` „datenschmiede“): Es macht aus diesen Befunden Diagnostics, mit Quelle `Datenschmiede` und dem Regelcode; die Webviews zeigen dieselben Regeln nur zusätzlich am Feld an.

- Getriggert vom Change-Event des WorkspaceIndex (debounced); ein Reentranz-Schutz merkt höchstens einen Folge-Scan vor.
- **Python-Prüfungen gebündelt** (`workspace/codeChecks.ts`): Syntaxprüfung aller Code-Zellen von `.tdgen` und der `write`-Methode von `.filegen` (nur übersetzt, nie ausgeführt) und die `validate`-Methoden der konfigurierten Generatoren je Spalte laufen in **einem** Python-Aufruf über alle Dateien (statt ein Prozess je Zelle); die Ergebnisse werden über Zeileninfos auf exakte Datei-Positionen gemappt. `pythonCodeChecks.ts` stellt dafür im Editor den Interpreter und merkt sich das letzte Ergebnis: Ändert sich weder Generator-Code noch geprüfte Parameter, startet gar kein Prozess.
- Die Kommandozeile (`validate`) ruft dieselben Funktionen auf — mit `--python` auch die Code-Prüfungen — und gibt die Befunde als `pfad:zeile:spalte` oder JSON aus.

## Namen und Verweise

`src/refs/` hält alles rund um Namen: Umbenennen, Verwendungen, Löschen.

- **`sites.ts`** ist die eine Liste der Stellen, an denen eine Tabellendefinition etwas anderes nennt — Fremdschlüssel, die Beziehungen mit ihren Fremdschlüssel-Spalten und Bedingungen, Generator-Parameter (über `referenceSlots`), `{spalte}`-Platzhalter, `{column:…}` in Datei-, Blatt- und Tabellennamen, Zielstruktur samt Kind-Datensätzen, Satzaufbau, führende Liste, `custom:`-Namen, der Dateigenerator und die Werte für seine Parameter. Umbenennen, Verwendungen und die Warnung vor dem Löschen lesen sie alle.
- **Mengenoperationen** stehen auf der lesenden Seite: `setReferenceSites` nennt die Tabellen ihrer Operanden (`set_table`), die Spalte, die jede für eine Ergebnisspalte liefert (`set_column`), und alles, was ihre Ausgabe nennt — über dieselbe Liste wie bei einer Tabelle, auf ihrem Ergebnis als Tabelle. Sie folgen also einer umbenannten Tabelle oder Spalte; die Mengenoperation selbst und ihre Ergebnisspalten lassen sich umbenennen wie eine Tabelle und ihre Spalten. Ein Projekt nennt sie über ihren Pfad, nicht über ihren Namen.
- **`rename.ts`** ändert Dateien über ihre Modelle, nicht über ihren Text: parsen, die Stellen umbenennen, mit dem eigenen Serializer zurückschreiben. Das ist exakt (eine Spalte `id` wird nur in ihrer Tabelle umbenannt), aber nur für Dateien sicher, die der Serializer genau so geschrieben hätte — eine Datei mit handgeschriebenen Teilen wird übersprungen und genannt.
- **`usages.ts`** unterscheidet *Verweise* (Stellen aus `sites.ts`) von *Nennungen* im Python-Code eines Generators, die angezeigt, aber nie geändert werden.
- **`detect.ts`** erkennt eine Umbenennung im Editor als die Änderung, bei der sich nur ein Name unterscheidet; **`follow.ts`** bietet danach das Nachziehen an — je nach `datenschmiede.updateReferencesOnRename` —, ebenso für umbenannte Generatoren und für `.td`- und `.tdset`-Dateien, die im Explorer verschoben werden (`onWillRenameFiles`, Pfade in den Projekten).
- **`commands.ts`** stellt „Umbenennen…“, „Verwendungen anzeigen“ und „Löschen…“ bereit; `workspace.ts` baut den Verweis-Workspace aus dem Index (ungespeicherte Änderungen offener Editoren eingeschlossen) und wendet einen Umbenennungsplan als ein `WorkspaceEdit` an.

## Import

`src/import/` leitet Tabellendefinitionen aus Bestand ab. Jede Quelle baut einen **Entwurf** (`model.ts`) — nur dort werden aus Entwürfen die Modelle `Table`, `LookupList` und `Project`:

- `ddl/` liest SQL-Skripte: ein Tokenizer, der die lexikalischen Eigenheiten der fünf Dialekte kennt, und ein toleranter Parser, der nur liest, was eine Tabelle beschreibt, und alles andere überspringt und zählt.
- `bigquery/` hält die Schemaabfrage zum Kopieren (`query.ts`), liest ihr gespeichertes Ergebnis (CSV, JSON, JSON Lines) und macht aus verschachtelten Feldern flache Spalten mit JSON-Zielstruktur. Eine Verbindung zu BigQuery gibt es nicht.
- `csvHeader.ts` liest die Kopfzeile von Datendateien (ohne Python), `profile/` startet `python/profile_data.py` über die gewählten Dateien und übersetzt dessen Ergebnis. Das Skript gibt nur Zählungen, Anteile, Längen und vorgeschlagene Wertelisten aus; Werte zum Fremdschlüssel-Vergleich hält es als gesalzene Hashes.
- `typeMap.ts` bildet SQL-Typen auf die Spaltentypen ab, `suggest.ts` leitet aus Spaltennamen Generatoren ab, `plan.ts` berechnet Zielpfade und Konflikte, `review.ts` übernimmt die Entscheidungen aus dem Review.

## Kommandozeile

`src/cli/` ist das zweite esbuild-Bündel `dist/cli.js` (mit Shebang, `bin` im `package.json` als `datenschmiede`). Es liest Argumente ohne Bibliothek (`args.ts`), liest den Workspace über `workspace/source.ts` von der Platte und nutzt für `run` dieselben Bausteine wie der Editor: `project/plan.ts` für den Plan (`--scale` über `scalePlan`), `project/requirementsCheck.ts` für die Paketprüfung und `project/runnerProcess.ts` für den Läufer. `validate` nutzt `workspace/validate.ts` und `workspace/codeChecks.ts`. Den Interpreter findet `cli/python.ts` (Option, `DATENSCHMIEDE_PYTHON`, verknüpfter Interpreter des Projekts, Suchpfad). Die Texte stehen in `cli/strings.ts`, die Meldungen der Prüfungen kommen aus `l10n/bundle.l10n.de.json`; die Rückgabewerte sind in `cli/context.ts` festgelegt.

Im Editor legt `project/commands/copyCommandLine.ts` den Aufruf `node <Erweiterung>/dist/cli.js run <projekt> --root <Workspace-Ordner>` in die Zwischenablage (`cli/commandLine.ts` quotet je Plattform).

## Python-Integration

`project/python.ts` kapselt die offizielle API der Python-Extension (`@vscode/python-extension`):

- `resolveLinkedInterpreter(…)` löst die gespeicherte Verknüpfung (`python_path`/`python_id`) beim Öffnen eines Projekts neu auf und liefert Status (vorhanden? Version ≥ 3.10?).
- `resolveAnyInterpreter()` liefert die aktive Umgebung für projektlose Fälle (Vorschau, Notebook-Kernel, gebündelte Python-Prüfung, Profil beim Import).
- `checkPython310Available()` prüft beim Aktivieren einmal pro Sitzung best-effort, ob überhaupt ein Python 3.10+ existiert.

`project/requirementsCheck.ts` prüft **vor** jedem Lauf die im Projekt hinterlegte `requirements.txt` gegen den Interpreter — offline über `importlib.metadata`, ohne VS Code, sodass die Kommandozeile dieselbe Prüfung nutzt. Versionsangaben, Extras und Umgebungsmarker (`paket[extra]>=1.0 ; python_version >= "3.10"`) werden gelesen; geprüft wird, ob das Paket installiert ist. Kommentare, `-r`-Verweise und URL-Einträge werden übersprungen. Fehlt etwas, bricht der Lauf ab: Der Editor bietet die Installation an (`project/requirements.ts`), die Kommandozeile nennt den `pip install`-Befehl.

Installiert wird als **Aufgabe** (Task-Typ `datenschmiede-pip`) mit einer `ProcessExecution`: `python -m pip install …` direkt mit dem verknüpften Interpreter und einer Argumentliste statt einer Shell-Zeile. So funktioniert es in PowerShell, cmd, bash und zsh gleich, und kein Pfad aus einer Projektdatei und kein Paketname aus einem Läufer-Ereignis kann als Befehl gelesen werden (Paketnamen werden zusätzlich gegen das Namensmuster von PyPI geprüft).

## Kodierung

`src/encoding.ts` bündelt alles UTF-8-Relevante (`decodeUtf8`/`encodeUtf8`/`createStreamDecoder`/`pythonEnv`). Auf Windows ist das keine Formsache: Pythons Standardstreams fallen bei einer Pipe auf die Locale-Kodierung zurück (cp1252 auf einem deutschen System), was jeden Umlaut in Protokoll, Vorschau oder Traceback zerstören würde. Deshalb konfiguriert jeder Python-Einstiegspunkt seine Streams um und bekommt `PYTHONIOENCODING=utf-8`, und Chunks aus Kindprozessen laufen durch einen **streamenden** `TextDecoder` statt durch `chunk.toString('utf8')` — sonst zerfällt ein Mehrbyte-Zeichen an der Chunk-Grenze. Die einzige Stelle mit anderer Kodierung ist die erzeugte Datei selbst.

## Lokalisierung

Standard-Strings sind Englisch (`package.nls.json`, `l10n.t(…)`-Quelltexte); Deutsch liegt als Übersetzung bei (`package.nls.de.json`, `l10n/bundle.l10n.de.json`).

- `src/l10n.ts` ist der Übersetzer für den Code, der mit und ohne VS Code läuft (Prüfungen, Plan): im Editor `vscode.l10n.t`, auf der Kommandozeile das deutsche Bundle von der Platte, in den Tests der englische Text.
- Die Webviews erhalten fertige Strings vom Host (`webviewStrings.ts` je Editor und für das Import-Review); die Sprache bestimmt der Host aus `vscode.env.language`.
- Die Kommandozeile hat ihren eigenen Katalog (`src/cli/strings.ts`) und wählt die Sprache über `--lang`, `DATENSCHMIEDE_LANG` oder die des Systems.
- Die Notebooks wählen ihre Doku-Zellen-Sprache über `vscode.env.language`.

## Build & Entwicklung

```bash
npm install
npm run watch          # esbuild im Watch-Modus
npm run check-types    # TypeScript-Typprüfung (tsc --noEmit)
npm test               # Tests des Extension-Hosts (node:test)
npm run test:py        # Tests des Python-Läufers (pytest)
npm run package        # Produktions-Build → dist/extension.js, dist/cli.js
npm run vsix           # .vsix-Paket (ruft Typprüfung und Produktions-Build auf)
```

- **esbuild** baut zwei Bündel: den Extension-Host (`src/extension.ts` → `dist/extension.js`, CommonJS, extern: `vscode`) und die Kommandozeile (`src/cli/main.ts` → `dist/cli.js`, mit Shebang; `vscode` ist dort nicht extern, ein Import, der es erreicht, lässt den Build scheitern). `media/` und `python/` werden unverändert ausgeliefert.
- Laufzeit-Abhängigkeiten: nur `smol-toml` und `@vscode/python-extension`; `@vscode/codicons` liefert die Icon-Fonts der Webviews (beim Build nach `media/` kopiert).
- **Tests**: Die Tests des Extension-Hosts liegen als `<name>.test.ts` neben dem Code, den sie prüfen, und decken ab, was ohne VS Code läuft — Lesen und Schreiben der Dateiformate (jede Datei unter `samples/` muss das unverändert überstehen), Validierung, Generator-Definitionen, Import, Verweise, der Plan eines Laufs, die Kommandozeile. Die Tests des Läufers liegen unter `python/tests/` und brauchen die Pakete aus `python/tests/requirements.txt`.
- **CI** (`.github/workflows/ci.yml`): bei jedem Push und Pull Request auf Linux und Windows, mit Python 3.10 und der neuesten Version — Typprüfung, Build, Syntax der Webview-Skripte und der Python-Laufzeit, beide Testsuiten, dazu prüft und erzeugt die gebaute Kommandozeile die Beispielprojekte; ein zweiter Job prüft, was die `.vsix` enthielte.
- **Release** (`.github/workflows/release.yml`): Ein Tag `v<version>` lässt zuerst die CI laufen, baut dann die `.vsix` und hängt sie an ein GitHub-Release mit dem passenden CHANGELOG-Abschnitt.
- Start mit **F5** („Extension ausführen“) im Extension Development Host; dort muss `ms-python.python` installiert sein (die automatische Installation von `extensionDependencies` greift nur beim Marketplace-Install).
