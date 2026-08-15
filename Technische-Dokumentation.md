Architektur und Interna der Extension — gedacht für Entwicklung und Review. Funktionale Beschreibung in der [Funktionalen Dokumentation](Funktionale-Dokumentation), Formate unter [Dateiformate](Dateiformate), Messwerte unter [Performance](Performance).

## Architekturüberblick

Die Extension besteht aus drei Schichten: dem **Extension-Host** (TypeScript, gebündelt nach `dist/extension.js`), den **Webviews** der Custom Editoren (ungebündeltes Vanilla-JavaScript unter `media/`) und zwei **Python-Laufzeiten** (`python/generate.py` für Lauf und Vorschau, `python/notebook_kernel.py` als Notebook-Kernel).

```mermaid
flowchart TB
    subgraph host["Extension-Host (dist/extension.js)"]
        ext["extension.ts<br/>Aktivierung, Befehle"]
        index["WorkspaceIndex<br/>1 Watcher-Satz, 1 Cache"]
        diag["WorkspaceDiagnostics<br/>Problems-Ansicht"]
        side["sidebar/views.ts<br/>4 Baumansichten"]
        tableEd["TableEditorProvider"]
        projEd["ProjectEditorProvider"]
        lookupEd["LookupEditorProvider"]
        notebook["GeneratorNotebook<br/>FileGeneratorNotebook"]
        run["project/run.ts + planRunner.ts<br/>Plan bauen, Prozess treiben"]
    end
    subgraph webviews["Webviews (media/)"]
        tableJs["table.js"]
        projJs["project.js + diagram.js"]
        lookupJs["lookup.js"]
        common["common.js + main.css"]
    end
    subgraph python["Python (3.10+)"]
        gen["generate.py<br/>Lauf & Vorschau"]
        kernel["notebook_kernel.py<br/>1 Prozess je Notebook"]
    end
    files[(".td / .lkp / .tdgen /<br/>.filegen / .tdproject")]

    ext --> index
    index --> diag
    index --> side
    index --> tableEd
    index --> projEd
    tableEd <-->|postMessage JSON| tableJs
    projEd <-->|postMessage JSON| projJs
    lookupEd <-->|postMessage JSON| lookupJs
    notebook <-->|"JSON-Zeilen (stdin/stdout)"| kernel
    run -->|Plan-JSON-Datei| gen
    gen -->|"Ereignisse (JSON-Zeilen, stdout)"| run
    index --- files
    diag -->|gebündelte Syntax-/validate-Prüfung| gen
```

Grundsätze:

- **Modell-Schichten sind vscode-frei** (`table/model.ts`, `generator/types.ts`, `generator/base.ts`, `project/diagram.ts`, …) — einfach testbar, nutzbar vom Host wie von den Prüfungen.
- **Webviews sind ungebündelt**: `media/*.js` wird direkt geladen, ohne Build-Schritt; gemeinsame Bausteine liegen auf `window.DatenschmiedeCommon` (`common.js`) und in `main.css`. Logik, die aus `src/` gespiegelt wird (Kardinalität, Generator-Anzeige, Platzhalter-Prüfung), ist bewusst doppelt vorhanden und wird beidseitig gepflegt.
- **Eine Quelle je Zuständigkeit**: Einlesen zentral im `WorkspaceIndex`, Diagnostics zentral in `WorkspaceDiagnostics`, Python-Prozesssteuerung zentral in `planRunner.ts`.
- **Alles ist UTF-8 ohne BOM**; die Helfer stehen zentral in `src/encoding.ts`.
- **Alle Formate werden in festem, git-diff-freundlichem Layout geschrieben**; Kommentare/Code der Nutzer bleiben verbatim erhalten (z. B. Zell-Code in `.tdgen`).

## Modulstruktur

```
src/
├── extension.ts          Aktivierung: Index, Provider, Sidebar, Diagnostics, Befehle
├── workspaceIndex.ts     Gemeinsamer Datei-Index (Watcher, Cache, Change-Events)
├── diagnostics.ts        Workspace-weite Validierung → Problems-Ansicht
├── encoding.ts           UTF-8-Helfer (decode/encode/Stream-Decoder/pythonEnv)
├── outputChannel.ts      Ausgabekanal „Datenschmiede“ (Lauf-Protokolle)
├── tomlUtil.ts           TOML-Hilfen, ParseError mit Position
├── util.ts               Kleinkram (Nonce, Ranges, …)
├── sidebar/views.ts      Die vier Baumansichten der Aktivitätsleiste
├── table/                .td: model, toml, repository, editorProvider, validation,
│                         cardinality, preview, webviewStrings, commands/
├── lookup/               .lkp: model, csv, repository, editorProvider, …
├── generator/            Spaltengeneratoren:
│   ├── base.ts           GeneratorBase/GeneratorSpec (deklarative Basisklasse)
│   ├── types.ts          Parametertypen, GeneratorConfig, RequiredRefs, Vorlagen
│   ├── builtins/         je Datei ein eingebauter Generator + defaultByType
│   ├── custom.ts         custom:<name> aus .tdgen-Dateien
│   ├── notebook.ts       Notebook-Serializer + Controller + Kernel-Prozesse
│   ├── notebookCells.ts  Abbildung Datei ↔ Zellen (Rollen, Doku-Zellen)
│   ├── pyliteral.ts      Python-Literal-Parser für die parameters()-Zelle
│   └── model/toml/repository
├── filegen/              .filegen: model, toml, notebook, notebookCells, repository
├── project/              .tdproject: model, toml, editorProvider, validation,
│                         diagram (ER-Modell), runResults (Zahlen des letzten Laufs),
│                         python (ms-python-API), requirements (Paketprüfung),
│                         run (Plan bauen), planRunner (Prozess treiben)
media/                    table.js, project.js, diagram.js, lookup.js, common.js, main.css
python/
├── generate.py           Lauf & Vorschau (Plan-JSON → Dateien/Ereignisse)
└── notebook_kernel.py    persistenter Kernel je .tdgen/.filegen-Notebook
l10n/ + package.nls*      Lokalisierung (Standard Englisch, Deutsch als Übersetzung)
```

## Workspace-Index

`workspaceIndex.ts` ist die einzige Einlese-Instanz für alle `.td`-, `.tdgen`-, `.filegen`-, `.lkp`- und `.tdproject`-Dateien: **ein** FileSystemWatcher-Satz, **ein** gebündeltes (debounced, 400 ms) Änderungs-Event und **ein** gecachter Einlese-Stand — statt dass Diagnostics, Sidebar, Tabellen- und Projekt-Editor jeweils eigene Watcher halten und den Workspace mehrfach einlesen.

- **Invalidierung** durch drei Quellen: Datei-Änderungen auf der Festplatte (Watcher), Eingaben in offenen Editoren (`onDidChangeTextDocument` — gelesen wird immer der aktuelle Buffer-Stand) und das Schließen eines Editors (zurück zum Festplatten-Stand).
- **`snapshot()`** liefert einen vollständigen, in sich konsistenten Stand (`tables`, `generators`, `fileGenerators`, `lookups`, `projects` — je Eintrag Rohtext + geparstes Modell + ggf. `ParseError` mit Position). Parallele Aufrufer teilen sich denselben laufenden Einlese-Vorgang.
- Eingelesen wird mit **einem** `findFiles`-Durchlauf, parallel gelesen, Ergebnis in stabiler Pfad-Reihenfolge — damit „erster Treffer gewinnt“-Deduplizierungen (doppelte logische Namen) über Snapshots hinweg dieselbe Datei wählen.
- Das Change-Event transportiert die **betroffenen Dateiarten**, sodass Abnehmer gezielt reagieren — Tippen in einer `.td` baut die Projektliste der Sidebar nicht neu.

## Sidebar

`sidebar/views.ts` registriert vier `TreeDataProvider` in einem eigenen Aktivitätsleisten-Container: Projekte, Schema, Nachschlagelisten, Generatoren. Sie sind reine **Sichten auf den Index**, nie eine zweite Wahrheit.

- Einträge werden **eifrig** gebaut (`prime`), auch für eine zugeklappte oder verborgene Ansicht — alle vier teilen sich denselben Snapshot, das kostet einen Durchlauf für die ganze Leiste. `getChildren` liefert dann synchron.
- Beschriftet wird mit dem Namen **aus** der Datei; der Dateiname erscheint nur im Tooltip, unter der als Markdown gerenderten Beschreibung (`MarkdownString`, bewusst nicht `isTrusted`). Eine Datei mit kaputtem TOML hat keinen Namen — sie erscheint mit Warnsymbol und Pfad.
- Die **Schema-Ansicht** verschachtelt nach den punktgetrennten Segmenten des `schema`-Felds. Ihr Filter läuft gegen den vollen logischen Namen; „Alle aufklappen“ geht über `reveal` (VS Code beachtet `collapsibleState` nur beim ersten Rendern), weshalb diese Ansicht `getParent` implementiert.
- Datengeneratoren und Dateigeneratoren teilen sich eine Liste — gleiche Benennung, gleicher Einsatzort; das Datei-Icon sagt bereits, welche Art eine Zeile ist.

## Custom Editoren (Webviews)

`table/editorProvider.ts`, `project/editorProvider.ts` und `lookup/editorProvider.ts` registrieren je einen `CustomTextEditorProvider` (Viewtypes `datenschmiede.tableEditor`, `.projectEditor`, `.lookupEditor`). Gemeinsame Mechanik:

- Die Webview lädt ungebündeltes JS aus `media/` (mit Nonce/CSP) und erhält ihre **lokalisierten Beschriftungen** als String-Objekt aus `webviewStrings.ts` (`vscode.l10n`) — die Webview selbst enthält keine l10n-Logik.
- **Dokument → Webview**: Bei `ready` und bei jeder Dokumentänderung parst der Provider den Text und postet das Modell; kaputtes TOML/CSV ergibt eine Fehleranzeige im Editor plus exakte Position in der Problems-Ansicht.
- **Webview → Dokument**: Editieren postet `{ type: 'edit', … }` mit dem vollständigen Modell; der Provider serialisiert es in das feste Datei-Layout und ersetzt den Dokumenttext per `WorkspaceEdit` — dadurch funktionieren Undo/Redo, Dirty-Flag und „Reopen With Text Editor“ nativ.
- Workspace-Auswahllisten (referenzierbare Tabellen, Listen, Generatoren) kommen aus dem **WorkspaceIndex** und werden bei dessen Change-Event nachgeschoben.
- Der Table Editor persistiert Grid-Spaltenbreiten geräteweit über `globalState` (`datenschmiede.columnWidths`).

### ER-Diagramm

`project/diagram.ts` baut das Diagramm-Modell im Host — aus dem Projektmodell, den geparsten `.td`-Einträgen und den Zeilen der Übersicht „Generierte Dateien“ (deren geschätzte Min-/Max-Anzahlen wiederverwendet statt neu berechnet werden), ergänzt um die **echten** Zahlen des letzten Laufs aus `runResults.ts`. Bewusst vscode-frei.

Gezeichnet wird in `media/diagram.js`: read-only SVG mit vollautomatischem Layout nach Sugiyama — Longest-Path-Layering (referenzierte Tabellen links), Barycenter-Durchläufe gegen Kreuzungen, vertikale Relaxation. Alle Farben kommen aus VS-Code-Theme-Variablen, damit helle, dunkle und kontrastreiche Themes funktionieren. Gezeigt werden nur Schlüsselspalten (jede PK, jede FK und jede von einer Kante referenzierte Zielspalte), nicht alle 30 Spalten einer Tabelle.

## Generator-System

`generator/base.ts` definiert die deklarative Basisklasse: Ein `GeneratorSpec` (id, Name, Beschreibung, Parameterliste, optionale Anzeige-Vorlage) reicht; `GeneratorBase` leitet daraus Parameter-Parsing (`parseParams`/`encodeParams` für das `.td`-TOML), Anzeige-Text (`displayString`), Validierung (`validate` → Problems-Ansicht) und die benötigten Referenzen (`requiredRefs` → Generier-Reihenfolge und Tabellen-Mitnahme im Projekt) generisch ab. Die eingebauten Generatoren unter `builtins/` überschreiben nur Abweichendes; `builtins/defaultByType.ts` liefert die Standards je Datentyp.

**Benutzerdefinierte Generatoren** (`custom.ts`) entstehen aus den `.tdgen`-Dateien des Index: id `custom:<name>`, Parameter aus den `[[parameters]]`-Blöcken. Unbekannte Parameter-Schlüssel im `.td` bleiben beim Parsen erhalten, damit nach dem Umbenennen eines Parameters nichts stillschweigend verloren geht — die Validierung meldet sie stattdessen.

Parametertypen sind die Spaltentypen plus `lookup`, `table`, `column` (bezieht seine Auswahl aus dem vorangehenden `table`-/`lookup`-Parameter) und `own_column` (Spalte der eigenen Tabelle; erzwingt Generier-Reihenfolge *vor* der konfigurierten Spalte).

### Parameter-Vorlagen (`{spalte}`)

Jeder Parameter, der freien Text aufnimmt (also alles außer den Referenztypen und `boolean`), darf statt eines festen Werts `{spalte}`-Platzhalter enthalten. `paramTemplateColumns` in `generator/types.ts` liest sie aus; die Basisklasse

- **validiert** die referenzierten Spalten (`gen-own-column-not-found`) und überspringt für so einen Wert die Datentyp-Prüfung — `{obergrenze}` in einem `integer`-Parameter ist kein „keine Zahl“,
- trägt sie in `requiredRefs.ownColumns` ein, wodurch sie **vorher** erzeugt werden.

Der eingebaute `combine`-Generator ist genau dieser Mechanismus ohne weiteres Zutun — deshalb hat er keine eigene Validierung mehr.

Im Läufer (`Runner.generate_column`) wird eine Spalte mit solchen Parametern **gruppiert nach den aufgelösten Werten** erzeugt: `resolve_param_template` ersetzt die Platzhalter je Datensatz, `groupby(...).indices` liefert die Zeilenpositionen je Kombination, und je Kombination läuft der Generator einmal mit gewöhnlichen Einzelparametern; die Ergebnisse werden über den Positionsindex wieder eingestreut. Dadurch unterstützt **jeder** Generator per-Datensatz-Parameter, ohne davon zu wissen. Damit eigener Code weiterhin zeilenweise passt, bekommt `Context` die Positionen der aktuellen Gruppe (`_slice`), sodass `ctx.column`, `ctx.related` und `ctx.lookup_value` genau deren Datensätze liefern.

## Notebooks & Python-Kernel

`.tdgen` öffnet als Notebook-Typ `datenschmiede-generator`, `.filegen` als `datenschmiede-filegen`:

- Der **Serializer** bildet die TOML-Datei über `notebookCells.ts` auf Zellen ab (Markdown-Kopf, `parameters()`, Scratch, Methoden-Zellen; vor jeder Code-Zelle eine kleine Doku-Markdown-Zelle). Jede Zelle trägt ihre Rolle in den Metadaten (`datenschmiedeRole`); beim Speichern wird daraus wieder die Datei — Zell-Code verbatim, `[[parameters]]` aus dem Rückgabewert der `parameters()`-Zelle (geparst über `pyliteral.ts`).
- Der **Controller** startet **einen persistenten Python-Prozess je Notebook** (`python/notebook_kernel.py`, aufgelöst über die aktive Interpreter-Auswahl der Python-Extension). Protokoll: JSON-Zeilen auf stdin/stdout —

```
→ {"type": "init", "lookups": [...]}
→ {"type": "exec", "id": 1, "role": "generate", "code": "..."}
← {"id": 1, "ok": true, "outputs": ["..."]}
← {"id": 1, "ok": false, "error": "...", "ename": "...", "traceback": "..."}
```

- Alle Zellen laufen in **einem gemeinsamen Namespace** (volles Python wie in Jupyter). Nach dem Ausführen einer Methoden-Zelle ruft der Kernel die Methode automatisch mit den aktuellen Testwerten (`params`/`n` bzw. `df`) auf und zeigt das Ergebnis als Zell-Ausgabe. Beim `init` bekommt der Kernel die Nachschlagelisten des Workspace, damit `ctx.lookup`/`ctx.lookup_value` auch im Notebook funktionieren. Outputs sind transient.

## Generator-Lauf (Plan + Python-Läufer)

Der Lauf ist zweigeteilt: Der Extension-Host **baut einen Plan**, Python **führt ihn aus**. Es gibt bewusst keinen dauerhaften Python-Prozess — je Lauf/Vorschau wird einer gestartet.

```mermaid
sequenceDiagram
    participant U as Benutzer
    participant R as project/run.ts
    participant PR as planRunner.ts
    participant PY as generate.py (Python)

    U->>R: „Testdaten generieren“
    R->>R: Projekt parsen, Interpreter auflösen (ms-python-API)
    R->>R: requirements.txt gegen den Interpreter prüfen
    R->>R: Plan bauen: Tabellen + Lookups + tdgen-/filegen-Code + Ausgabe-Konfig
    R->>PR: writePlanFile(plan) → globalStorage/plan-<ts>.json
    PR->>PY: spawn(pythonPath, generate.py, planFile, cwd=Projektordner)
    PY->>PY: topologisch sortieren (FK- + Generator-Referenzen)
    loop je Tabelle
        PY-->>PR: {"event":"table_start", …}
        PY->>PY: Spalten vektorisiert füllen (numpy/pandas)
        PY->>PY: Datei schreiben (CSV/Excel/JSON/XML/fest/eigener Generator)
        PY->>PY: fertige Tabelle in den Zwischenspeicher, Arbeitskopie verwerfen
        PY-->>PR: {"event":"table_done", …}
        PR-->>U: Fortschritts-Notification aktualisieren
    end
    PY-->>PR: {"event":"done"} | {"event":"error", …}
    PR->>PR: Plan-Datei löschen
    PR-->>U: Ergebnis-Meldung + Protokoll im Ausgabekanal
```

Details:

- **Plan**: JSON mit allen ausgewählten Tabellen (Spalten, Generator-Konfigurationen in snake_case, Ausgabe-Konfiguration, `records` als Zahl oder `{min, max}` + treibender FK, `driving_lookup`), den Nachschlagelisten-Daten und dem Code der benötigten `.tdgen`/`.filegen`-Generatoren. Geschrieben nach `globalStorage` (nicht in den Workspace), nach dem Lauf gelöscht.
- **Ereignis-Protokoll** (JSON-Zeilen auf stdout): `start` / `table_start` / `column_done` / `table_done` / `done` / `error` / `log` / `preview`. `log`-Events (aus `ctx.log`) und stderr landen im Ausgabekanal; rohe `print()`-Zeilen werden verworfen, weil stdout dem Protokoll gehört. `error` mit `code: "missing-packages"` löst die Notification mit Ein-Klick-`pip install` in einem sichtbaren Terminal aus.
- **Abbruch** über das CancellationToken der Fortschritts-Notification.
- **Vorschau** (`table/preview.ts`) nutzt denselben Läufer mit einem Mini-Plan (20 Datensätze, Ziel-Tabelle + rekursiv referenzierte Tabellen) und der aktiven Python-Umgebung — ganz ohne Projekt. Die Werte-Vorschau bekommt ein `preview`-Ereignis, die Datei-Vorschau lässt die Datei rendern und öffnet sie als ungespeicherten Editor.

### Zwischenspeicher (`TableStore`)

Fertige Tabellen wandern sofort aus dem Arbeitsspeicher in einen Zwischenspeicher; nur die gerade erzeugte Tabelle liegt vollständig im RAM. Alles bereits Fertige wird **spaltenweise** zurückgelesen, wenn eine spätere Tabelle es braucht (FK-Ziehung, `ctx.table`, `ctx.related`, zeilentreue Nachschlage-Ziehungen über FK-Grenzen). Damit wird aus „Summe aller Tabellen“ ungefähr „die größte einzelne“.

- `DuckStore` — eine temporäre DuckDB-Datenbank (nach dem Lauf gelöscht); materialisiert nur die tatsächlich angefragte Spalte. Gewählt, sobald das Paket `duckdb` importierbar ist.
- `MemoryStore` — der Rückfall ohne `duckdb`: dieselbe Schnittstelle, Daten bleiben im Prozess. `release(keep)` verwirft dort Tabellen, die keine kommende Tabelle mehr lesen kann.

Zusätzlich arbeitet der Lauf **kettenweise in die Tiefe**: eine FK-Kette wird fertiggestellt, bevor die nächste beginnt, damit Elterntabellen früh freigegeben werden können. Messwerte dazu stehen unter [Performance](Performance).

## Diagnostics

`diagnostics.ts` ist die **einzige** Quelle der Problems-Ansicht (`DiagnosticCollection` „datenschmiede“); die Webviews zeigen dieselben Regeln nur zusätzlich am Feld an.

- Getriggert vom Change-Event des WorkspaceIndex (debounced); ein Reentranz-Schutz merkt höchstens einen Folge-Scan vor.
- Geprüft werden alle fünf Dateiarten aus dem Index-Snapshot: TOML-/CSV-Struktur (mit Position aus `ParseError`), Tabellen-Validierung inklusive Zyklen (`findTableCycle`/`findColumnCycle`), Projekt-Validierung, Lookup-Gewichte, Generator-Parameter, Knoten der JSON-/XML-Zielstruktur, doppelt definierte logische Tabellennamen.
- **Python-Prüfungen gebündelt**: Syntaxprüfung aller `.tdgen`-Code-Zellen und die `validate`-Methoden der konfigurierten Generatoren laufen in **einem** Python-Aufruf über alle Dateien (statt ein Prozess je Zelle); die Ergebnisse werden über Zeileninfos auf exakte Datei-Positionen gemappt.

## Python-Integration

`project/python.ts` kapselt die offizielle API der Python-Extension (`@vscode/python-extension`):

- `resolveLinkedInterpreter(…)` löst die gespeicherte Verknüpfung (`python_path`/`python_id`) beim Öffnen eines Projekts neu auf und liefert Status (vorhanden? Version ≥ 3.10?).
- `resolveAnyInterpreter()` liefert die aktive Umgebung für projektlose Fälle (Vorschau, Notebook-Kernel, gebündelte Python-Prüfung).
- `checkPython310Available()` prüft beim Aktivieren einmal pro Sitzung best-effort, ob überhaupt ein Python 3.10+ existiert.

`project/requirements.ts` prüft **vor** jedem Lauf die im Projekt hinterlegte `requirements.txt` gegen den verknüpften Interpreter — offline über `importlib.metadata`, mit Verständnis für Versionsangaben, Extras und Umgebungsmarker (`paket[extra]>=1.0 ; python_version >= "3.10"`); Kommentare, `-r`-Verweise und URL-Einträge werden übersprungen. Fehlt etwas, bricht der Lauf ab und bietet `pip install -r …` in einem sichtbaren Terminal an.

## Kodierung

`src/encoding.ts` bündelt alles UTF-8-Relevante (`decodeUtf8`/`encodeUtf8`/`createStreamDecoder`/`pythonEnv`). Auf Windows ist das keine Formsache: Pythons Standardstreams fallen bei einer Pipe auf die Locale-Kodierung zurück (cp1252 auf einem deutschen System), was jeden Umlaut in Protokoll, Vorschau oder Traceback zerstören würde. Deshalb konfiguriert jeder Python-Einstiegspunkt seine Streams um und bekommt `PYTHONIOENCODING=utf-8`, und Chunks aus Kindprozessen laufen durch einen **streamenden** `TextDecoder` statt durch `chunk.toString('utf8')` — sonst zerfällt ein Mehrbyte-Zeichen an der Chunk-Grenze. Die einzige Stelle mit anderer Kodierung ist die erzeugte Datei selbst.

## Lokalisierung

Standard-Strings sind Englisch (`package.nls.json`, `vscode.l10n.t(…)`-Quelltexte); Deutsch liegt als Übersetzung bei (`package.nls.de.json`, `l10n/bundle.l10n.de.json`). Die Webviews erhalten fertige Strings vom Host (`webviewStrings.ts`), die Notebooks wählen ihre Doku-Zellen-Sprache über `vscode.env.language`.

## Build & Entwicklung

```bash
npm install
npm run watch          # esbuild im Watch-Modus
npm run check-types    # TypeScript-Typprüfung (tsc --noEmit)
npm run package        # Produktions-Build → dist/extension.js
```

- **esbuild** bündelt nur den Extension-Host (`src/extension.ts` → `dist/extension.js`, CommonJS, extern: `vscode`); `media/` und `python/` werden unverändert ausgeliefert.
- Laufzeit-Abhängigkeiten: nur `smol-toml` und `@vscode/python-extension`; `@vscode/codicons` liefert die Icon-Fonts der Webviews.
- Start mit **F5** („Extension ausführen“) im Extension Development Host; dort muss `ms-python.python` installiert sein (die automatische Installation von `extensionDependencies` greift nur beim Marketplace-Install).
- Kein Test-Framework im Repo; die Modell-Schichten sind bewusst vscode-frei gehalten, um testbar zu sein.
