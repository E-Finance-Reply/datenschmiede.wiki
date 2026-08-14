Architektur und Interna der Extension — gedacht für Entwicklung und Review. Funktionale Beschreibung in der [Funktionalen Dokumentation](Funktionale-Dokumentation), Formate unter [Dateiformate](Dateiformate).

## Architekturüberblick

Die Extension besteht aus drei Schichten: dem **Extension-Host** (TypeScript, gebündelt nach `dist/extension.js`), den **Webviews** der Custom-Editoren (ungebündeltes Vanilla-JavaScript unter `media/`) und zwei **Python-Laufzeiten** (`python/generate.py` für Lauf und Vorschau, `python/notebook_kernel.py` als Notebook-Kernel).

```mermaid
flowchart TB
    subgraph host["Extension-Host (dist/extension.js)"]
        ext["extension.ts<br/>Aktivierung, Befehle"]
        index["WorkspaceIndex<br/>1 Watcher, 1 Cache"]
        diag["WorkspaceDiagnostics<br/>Problems-Ansicht"]
        tableEd["TableEditorProvider"]
        projEd["ProjectEditorProvider"]
        lookupEd["LookupEditorProvider"]
        notebook["GeneratorNotebook<br/>Serializer + Controller"]
        run["project/run.ts + planRunner.ts<br/>Plan bauen, Prozess treiben"]
    end
    subgraph webviews["Webviews (media/)"]
        tableJs["table.js"]
        projJs["project.js"]
        lookupJs["lookup.js"]
        common["common.js + main.css"]
    end
    subgraph python["Python (3.10+)"]
        gen["generate.py<br/>Lauf & Vorschau"]
        kernel["notebook_kernel.py<br/>1 Prozess je Notebook"]
    end
    files[(".td / .lkp / .tdgen / .tdproject<br/>im Workspace")]

    ext --> index
    index --> diag
    index --> tableEd
    index --> projEd
    tableEd <-->|postMessage JSON| tableJs
    projEd <-->|postMessage JSON| projJs
    lookupEd <-->|postMessage JSON| lookupJs
    notebook <-->|"JSON-Zeilen (stdin/stdout)"| kernel
    run -->|Plan-JSON-Datei| gen
    gen -->|"Events (JSON-Zeilen, stdout)"| run
    index --- files
    diag -->|gebündelte Syntax-/validate-Prüfung| gen
```

Grundsätze:

- **Modell-Schichten sind vscode-frei** (`table/model.ts`, `generator/types.ts`, `generator/base.ts`, …) — einfach testbar, nutzbar vom Host wie von den Prüfungen.
- **Webviews sind ungebündelt**: `media/*.js` wird direkt geladen, ohne Build-Schritt; gemeinsame Bausteine liegen in `common.js`/`main.css`.
- **Eine Quelle je Zuständigkeit**: Einlesen zentral im `WorkspaceIndex`, Diagnostics zentral in `WorkspaceDiagnostics`, Python-Prozesssteuerung zentral in `planRunner.ts`.
- **Alle Formate werden in festem, git-diff-freundlichem Layout geschrieben**; Kommentare/Code der Nutzer bleiben verbatim erhalten (z. B. Zell-Code in `.tdgen`).

## Modulstruktur

```
src/
├── extension.ts          Aktivierung: Index, Provider, Diagnostics, Befehle registrieren
├── workspaceIndex.ts     Gemeinsamer Datei-Index (Watcher, Cache, Change-Events)
├── diagnostics.ts        Workspace-weite Validierung → Problems-Ansicht
├── outputChannel.ts      Output-Channel „Datenschmiede“ (Lauf-Protokolle)
├── tomlUtil.ts           TOML-Hilfen, ParseError mit Position
├── util.ts               Kleinkram (Nonce, Ranges, …)
├── table/                .td: model, toml (Parser/Serializer), repository,
│   │                     editorProvider, validation, cardinality, preview,
│   │                     webviewStrings, commands/newTable
├── lookup/               .lkp: model, csv, repository, editorProvider,
│   │                     webviewStrings, commands/newLookup
├── generator/            Generator-System:
│   ├── base.ts           GeneratorBase/GeneratorSpec (deklarative Basisklasse)
│   ├── types.ts          Parameter-Typen, GeneratorConfig, RequiredRefs
│   ├── builtins/         je Datei ein eingebauter Generator + defaultByType
│   ├── custom.ts         custom:<name>-Generatoren aus .tdgen-Dateien
│   ├── model.ts/toml.ts  .tdgen-Dateimodell und (De-)Serialisierung
│   ├── notebook.ts       Notebook-Serializer + Controller + Kernel-Prozesse
│   ├── notebookCells.ts  Abbildung Datei ↔ Zellen (Rollen, Doku-Zellen)
│   ├── pyliteral.ts      Python-Literal-Parser für die parameters()-Zelle
│   └── repository.ts     .tdgen-Einträge des Index
├── project/              .tdproject: model, toml, editorProvider, validation,
│                         python (ms-python-API), run (Plan bauen),
│                         planRunner (Prozess treiben), commands/
├── media/                Webview-Assets: table.js, project.js, lookup.js,
│                         common.js, main.css, codicon.*
├── python/
│   ├── generate.py       Generator-Lauf & Vorschau (Plan-JSON → CSV/Events)
│   └── notebook_kernel.py persistenter Kernel je .tdgen-Notebook
└── l10n/ + package.nls*  Lokalisierung (Standard Englisch, Deutsch als Übersetzung)
```

## Workspace-Index

`workspaceIndex.ts` ist die einzige Einlese-Instanz für alle `.td`-, `.tdgen`-, `.lkp`- und `.tdproject`-Dateien: **ein** FileSystemWatcher-Satz, **ein** gebündeltes (debounced, 400 ms) Änderungs-Event und **ein** gecachter Einlese-Stand — statt dass Diagnostics, Tabellen- und Projekt-Editor jeweils eigene Watcher halten und den Workspace mehrfach einlesen.

- **Invalidierung** durch drei Quellen: Datei-Änderungen auf der Festplatte (Watcher), Eingaben in offenen Editoren (`onDidChangeTextDocument` — gelesen wird immer der aktuelle Buffer-Stand) und das Schließen eines Editors (zurück zum Festplatten-Stand).
- **`snapshot()`** liefert einen vollständigen, in sich konsistenten Stand (`tables`, `generators`, `lookups`, `projects` — je Eintrag Rohtext + geparstes Modell + ggf. `ParseError` mit Position). Parallele Aufrufer teilen sich denselben laufenden Einlese-Vorgang.
- Eingelesen wird mit **einem** `findFiles`-Durchlauf, parallel gelesen, Ergebnis in stabiler Pfad-Reihenfolge — damit „erster Treffer gewinnt“-Deduplizierungen (doppelte logische Namen) über Snapshots hinweg dieselbe Datei wählen.
- Das Change-Event transportiert die **betroffenen Dateiarten** seit dem letzten Event, sodass Abnehmer gezielt reagieren können.

## Custom-Editoren (Webviews)

`table/editorProvider.ts`, `project/editorProvider.ts` und `lookup/editorProvider.ts` registrieren je einen `CustomTextEditorProvider` (Viewtypes `datenschmiede.tableEditor`, `.projectEditor`, `.lookupEditor`). Gemeinsame Mechanik:

- Die Webview lädt ungebündeltes JS aus `media/` (mit Nonce/CSP) und erhält ihre **lokalisierten Beschriftungen** als String-Objekt aus `webviewStrings.ts` (`vscode.l10n`) — die Webview selbst enthält keine l10n-Logik.
- **Dokument → Webview**: Bei `ready` und bei jeder Dokumentänderung parst der Provider den Text und postet das Modell; kaputtes TOML/CSV ergibt eine Fehleranzeige im Editor plus exakte Position in der Problems-Ansicht.
- **Webview → Dokument**: Editieren postet `{ type: 'edit', … }` mit dem vollständigen Modell; der Provider serialisiert es in das feste Datei-Layout und ersetzt den Dokumenttext per `WorkspaceEdit` — dadurch funktionieren Undo/Redo, Dirty-Flag und „Reopen With Text Editor“ nativ.
- Workspace-Auswahlisten (referenzierbare Tabellen, Listen, Generatoren) kommen aus dem **WorkspaceIndex** und werden bei dessen Change-Event nachgeschoben.
- Der Tabellen-Editor persistiert Grid-Spaltenbreiten geräteweit über `globalState` (`datenschmiede.columnWidths`); die Vorschau (`table/preview.ts`) baut einen Mini-Plan und nutzt denselben `planRunner` wie der echte Lauf.

## Generator-System

`generator/base.ts` definiert die deklarative Basisklasse: Ein `GeneratorSpec` (id, Name, Beschreibung, Parameterliste, optionale Anzeige-Vorlage) reicht; `GeneratorBase` leitet daraus Parameter-Parsing (`parseParams`/`encodeParams` für das `.td`-TOML), Anzeige-Text (`displayString`), Validierung (`validate` → Problems-Ansicht) und die benötigten Referenzen (`requiredRefs` → Generier-Reihenfolge und Tabellen-Mitnahme im Projekt) generisch ab. Die eingebauten Generatoren unter `builtins/` (eine Datei je Generator) überschreiben nur Abweichendes; `builtins/defaultByType.ts` liefert die Standards je Datentyp.

**Benutzerdefinierte Generatoren** (`custom.ts`) entstehen aus den `.tdgen`-Dateien des Index: id `custom:<name>`, Parameter aus den `[[parameters]]`-Blöcken. Unbekannte Parameter-Schlüssel im `.td` bleiben beim Parsen erhalten, damit nach dem Umbenennen eines Parameters nichts stillschweigend verloren geht — die Validierung meldet sie stattdessen.

Parameter-Typen sind die Spaltentypen plus `lookup`, `table`, `column` (bezieht seine Auswahl aus dem vorangehenden `table`-/`lookup`-Parameter) und `own_column` (Spalte der eigenen Tabelle; erzwingt Generier-Reihenfolge *vor* der konfigurierten Spalte).

## Generator-Notebook & Python-Kernel

`.tdgen` öffnet als nativer Notebook-Typ `datenschmiede-generator` (`generator/notebook.ts`):

- Der **Serializer** bildet die TOML-Datei über `notebookCells.ts` auf Zellen ab (Markdown-Kopf, `parameters()`, Scratch, vier Methoden-Zellen; vor jeder Code-Zelle eine kleine Doku-Markdown-Zelle). Jede Zelle trägt ihre Rolle in den Metadaten (`datenschmiedeRole`); beim Speichern wird daraus wieder die Datei — Zell-Code verbatim, `[[parameters]]` aus dem Rückgabewert der `parameters()`-Zelle (geparst über `pyliteral.ts`, einen kleinen Python-Literal-Parser).
- Der **Controller** startet **einen persistenten Python-Prozess je Notebook** (`python/notebook_kernel.py`, aufgelöst über die aktive Interpreter-Auswahl der Python-Extension). Protokoll: JSON-Zeilen auf stdin/stdout —

```
→ {"type": "init", "lookups": [...]}
→ {"type": "exec", "id": 1, "role": "generate", "code": "..."}
← {"id": 1, "ok": true, "outputs": ["..."]}
← {"id": 1, "ok": false, "error": "...", "ename": "...", "traceback": "..."}
```

- Alle Zellen laufen in **einem gemeinsamen Namespace** (volles Python wie in Jupyter). Nach dem Ausführen einer Methoden-Zelle ruft der Kernel die Methode automatisch mit den aktuellen Testwerten (`params`/`n` aus dem Namespace) auf und zeigt das Ergebnis als Zell-Ausgabe; freie Zellen zeigen den Wert ihres letzten Ausdrucks. Beim `init` bekommt der Kernel die Nachschlagelisten des Workspace, damit `ctx.lookup`/`ctx.lookup_value` auch im Notebook funktionieren. Outputs sind transient (werden nicht in die Datei gespeichert).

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
    R->>R: Plan bauen: Tabellen + Lookups + tdgen-Code + Ausgabe-Konfig
    R->>PR: writePlanFile(plan) → globalStorage/plan-<ts>.json
    PR->>PY: spawn(pythonPath, generate.py, planFile, cwd=Projektordner)
    PY->>PY: topologisch sortieren (FK- + Generator-Referenzen)
    loop je Tabelle
        PY-->>PR: {"event":"table_start", …}
        PY->>PY: Spalten vektorisiert füllen (numpy/pandas)
        PY->>PY: CSV schreiben (Trenner, Quoting, Formate, Encoding)
        PY-->>PR: {"event":"table_done", …}
        PR-->>U: Fortschritts-Notification aktualisieren
    end
    PY-->>PR: {"event":"done"} | {"event":"error", …}
    PR->>PR: Plan-Datei löschen
    PR-->>U: Ergebnis-Meldung + Protokoll im Output-Channel
```

Details:

- **Plan**: JSON mit allen ausgewählten Tabellen (Spalten, Generator-Konfigurationen in snake_case, Ausgabe-Konfiguration, `records` als Zahl oder `{min, max}` + treibender FK), den Nachschagelisten-Daten und dem Code der benötigten `.tdgen`-Generatoren. Geschrieben nach `globalStorage` (nicht in den Workspace), nach dem Lauf gelöscht.
- **Ereignis-Protokoll** (JSON-Zeilen auf stdout): `start` / `table_start` / `table_done` / `done` / `error` / `log`. `log`-Events (aus `ctx.log`) und stderr landen im Output-Channel; rohe `print()`-Zeilen werden verworfen, weil stdout dem Protokoll gehört. `error` mit `code: "missing-packages"` löst die Notification mit Ein-Klick-`pip install` in einem sichtbaren Terminal aus.
- **Abbruch** über das CancellationToken der Fortschritts-Notification (Prozess wird beendet, Meldung im Protokoll).
- **Vorschau** (`table/preview.ts`) nutzt denselben Läufer mit einem Mini-Plan (20 Datensätze, Ziel-Tabelle + rekursiv referenzierte Tabellen, `preview`-Event statt CSV-Schreiben) und der aktiven Python-Umgebung — ganz ohne Projekt.
- In `generate.py` selbst: `Context`-Objekt je Tabelle (siehe `ctx`-API), Faker-Instanzen je Locale lazy, fehlende Pakete werden früh gesammelt gemeldet (numpy/pandas beim Start, faker erst bei Bedarf).

## Diagnostics

`diagnostics.ts` ist die **einzige** Quelle der Problems-Ansicht (`DiagnosticCollection` „datenschmiede“) — die früher in den Editor-Providern verstreute Logik lebt ausschließlich hier; die Webviews zeigen dieselben Regeln nur zusätzlich am Feld an.

- Getriggert vom Change-Event des WorkspaceIndex (debounced); ein Reentranz-Schutz merkt höchstens einen Folge-Scan vor, wenn während eines Scans erneut invalidiert wird.
- Geprüft werden alle vier Dateiarten aus dem Index-Snapshot: TOML-/CSV-Struktur (mit Position aus `ParseError`), Tabellen-Validierung inklusive Zyklen (`table/validation.ts`: `findTableCycle`/`findColumnCycle`), Projekt-Validierung (`project/validation.ts`), Lookup-Gewichte, Generator-Parameter.
- **Python-Prüfungen gebündelt**: Syntaxprüfung aller `.tdgen`-Code-Zellen und die `validate`-Methoden der konfigurierten Generatoren laufen in **einem** Python-Aufruf über alle Dateien (statt ein Prozess je Zelle); die Ergebnisse werden über Zeileninfos (`findColumnLineInfo`, `findParameterLineInfo`, …) auf exakte Datei-Positionen gemappt.

## Python-Integration

`project/python.ts` kapselt die offizielle API der Python-Extension (`@vscode/python-extension`):

- `resolveLinkedInterpreter(…)` löst die gespeicherte Verknüpfung (`python_path`/`python_id`) beim Öffnen eines Projekts neu auf und liefert Status (vorhanden? Version ≥ 3.10?).
- `resolveAnyInterpreter()` liefert die aktive Umgebung für projektlose Fälle (Vorschau, Notebook-Kernel, gebündelte Python-Prüfung).
- `checkPython310Available()` prüft beim Aktivieren einmal pro Sitzung best-effort, ob überhaupt ein Python 3.10+ existiert, und verweist sonst auf python.org.

## Lokalisierung

Standard-Strings sind Englisch (`package.nls.json`, `vscode.l10n.t(…)`-Quelltexte); Deutsch liegt als Übersetzung bei (`package.nls.de.json`, `l10n/bundle.l10n.de.json`). Die Webviews erhalten fertige Strings vom Host (`webviewStrings.ts`), das Notebook wählt seine Doku-Zellen-Sprache über `vscode.env.language`.

## Build & Entwicklung

```bash
npm install
npm run watch          # esbuild im Watch-Modus
npm run check-types    # TypeScript-Typprüfung (tsc --noEmit)
npm run package        # Produktions-Build → dist/extension.js
```

- **esbuild** bündelt nur den Extension-Host (`src/extension.ts` → `dist/extension.js`, CommonJS, extern: `vscode`); `media/` und `python/` werden unverändert ausgeliefert.
- Laufzeit-Abhängigkeiten: nur `smol-toml` (TOML-Parser/Serializer) und `@vscode/python-extension` (API-Typen); `@vscode/codicons` liefert die Icon-Fonts der Webviews.
- Start mit **F5** („Extension ausführen“) im Extension Development Host; dort muss `ms-python.python` installiert sein (die automatische Installation von `extensionDependencies` greift nur beim Marketplace-Install).
- Kein Test-Framework im Repo; die Modell-Schichten sind bewusst vscode-frei gehalten, um testbar zu sein.
