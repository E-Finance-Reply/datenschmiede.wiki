Referenz aller Funktionen der Extension. Für den Einstieg mit Screenshots siehe das [Benutzerhandbuch](Benutzerhandbuch), für die Interna die [Technische Dokumentation](Technische-Dokumentation).

## Konzept

Datenschmiede modelliert Testdaten aus vier Bausteinen, die jeweils als eigene Klartext-Datei im Workspace liegen:

```mermaid
flowchart LR
    td[".td<br/>Tabellendefinition"] -->|wählt aus| project[".tdproject<br/>Testdatenprojekt"]
    lkp[".lkp<br/>Nachschlageliste"] -.->|Lookup-Generator| td
    tdgen[".tdgen<br/>eigener Generator"] -.->|custom:name| td
    td -->|fk_table = schema.name| td
    project -->|Generator-Lauf| csv["CSV-Dateien"]
```

- **`.td` — Tabellendefinition**: Spalten, Schlüssel, Generator-Zuweisungen und Ausgabe-Konfiguration einer Tabelle
- **`.lkp` — Nachschlageliste**: gewichtete Wertetabelle als Datenquelle für Generatoren
- **`.tdgen` — benutzerdefinierter Generator**: Python-Code als Notebook, im Tabellen-Editor als `custom:<name>` wählbar
- **`.tdproject` — Testdatenprojekt**: Tabellenauswahl, Datensatzanzahlen, Python-Interpreter und Ausgabeordner — die Einheit, die der Generator-Lauf ausführt

Alle vier Dateitypen öffnen standardmäßig in grafischen Editoren (Custom Editor bzw. Notebook) und lassen sich über **„Reopen Editor With…“ → Text Editor** jederzeit als Rohtext bearbeiten. Die Formate sind in [Dateiformate](Dateiformate) dokumentiert.

### Referenzen über logische Namen

Referenzen zeigen **nie auf Dateipfade**, sondern immer auf logische Namen:

| Referenz auf | über |
| --- | --- |
| Tabelle | `schema.name` (z. B. `shop.core.customers`) |
| Nachschlageliste | ihren Namen (Feld „Name“ im Editor, `# name:`-Kopfzeile der Datei) |
| Benutzerdefinierten Generator | `custom:<name>` (Name aus der Markdown-Kopfzelle) |

Dateien dürfen deshalb umbenannt und verschoben werden, ohne Referenzen zu brechen. Wird dagegen ein *Name* geändert oder eine Datei gelöscht, melden alle betroffenen Stellen das als Problem in der Problems-Ansicht. Nur das Testdatenprojekt speichert workspace-relative Pfade zu seinen Tabellen (und löst sie beim Öffnen gegen den Workspace auf).

### Befehle

| Befehl (Kategorie „Datenschmiede“) | Wirkung |
| --- | --- |
| Neue Tabelle erstellen… | legt eine `.td`-Datei an und öffnet den Tabellen-Editor |
| Neue Nachschlageliste erstellen… | legt eine `.lkp`-Datei an und öffnet den Lookup-Editor |
| Neuen Generator erstellen… | legt eine `.tdgen`-Datei an und öffnet das Generator-Notebook |
| Neues Testdatenprojekt erstellen… | legt eine `.tdproject`-Datei an und öffnet den Projekt-Editor |
| Python-Interpreter auswählen… | verknüpft einen Interpreter mit einem Projekt |
| Testdaten generieren | startet den Generator-Lauf des aktiven Projekts |

Alle Befehle stehen in der Befehlspalette und (bis auf die letzten beiden) im Explorer-Kontextmenü. Der Run-Knopf erscheint zusätzlich in der Editor-Titelleiste des Projekt-Editors.

## Tabellen (`.td`)

Jede `.td`-Datei beschreibt **eine Tabelle**; der Editor hat die Tabs **Übersicht** und **Spalten**.

### Übersicht

- **Schema**, **Name**, **Beschreibung** (Markdown, gerendert, per Klick als Rohtext editierbar)
- Karte **Ausgabe**:
  - **Dateiname** als Tag-Feld (an Power Automate angelehnt): fester Text plus dynamische Tags — Datum, Uhrzeit, Zeitstempel, Schema, Tabellenname, Datensatzanzahl oder der Wert einer Spalte aus dem ersten generierten Datensatz. Leer ⇒ `schema_tabelle`
  - **Dateityp** (vorerst CSV): Spaltentrenner, „jeden Wert in doppelte Anführungszeichen“, Dezimaltrenner, Datums-/Zeitstempelformat, Kopfzeile, Encoding

### Spalten

Grid mit einer Zeile je Spalte: Name, Datentyp, Beschreibung, **PK**/**FK**, **Referenzierte Tabelle**/**Referenzierte Spalte** (nur bei FK aktiv, Auswahl aus dem Workspace als `schema.name`, Selbst-Referenzen gesperrt) und **Spaltengenerator**. Zeilen sind verschieb- und löschbar; Spaltenbreiten passen sich dem Inhalt an und sind per Ziehgriff einstellbar (geräteweit gemerkt, gilt für alle `.td`-Dateien).

### Vorschau

Der Vorschau-Knopf erzeugt **20 Datensätze** über denselben Python-Läufer wie der echte Lauf — inklusive aller (rekursiv) referenzierten Tabellen — und zeigt sie im Dialog. Sie braucht kein Projekt, nutzt die in VS Code aktive Python-Umgebung (3.10+) und schreibt nichts auf die Festplatte.

Die **Datensatzanzahl** ist bewusst nicht Teil der Tabellendefinition — sie gehört zum Testdatenprojekt, damit dieselbe Tabelle in mehreren Projekten unterschiedlich dimensioniert werden kann.

## Spaltengeneratoren

Jede Spalte kann einen Generator zugewiesen bekommen; ohne Zuweisung greift ein Standard je Datentyp (laufende Nummer, UUID4, Zufallsdatum, …).

### Eingebaute Generatoren

| Generator | Erzeugt | Parameter |
| --- | --- | --- |
| **Random Int** | gleichverteilte Ganzzahlen in [min, max] | min, max |
| **Random Float** | gleichverteilte Gleitkommazahlen in [min, max] | min, max, Nachkommastellen |
| **Faker** | realistische Werte (Namen, Adressen, E-Mails, …) über das Python-Paket [faker](https://faker.readthedocs.io/) | Provider und Locale als vordefinierte Auswahl |
| **Nachschlageliste** | gewichtete Werte aus einer `.lkp`-Liste | Liste, Wertespalte |
| **Kombinieren** | kombiniert Werte anderer Spalten derselben Tabelle über eine Vorlage mit `{spaltenname}`-Platzhaltern | Vorlage |
| **Fremdschlüssel** | Werte der referenzierten Spalte — wird beim Anhaken der FK-Checkbox automatisch und fest zugewiesen | — |

Dazu kommen alle **benutzerdefinierten Generatoren** des Workspace (`custom:<name>`, siehe unten) mit ihren selbst deklarierten Parametern.

### Parameter-Dialog

Der Stift neben der Generator-Auswahl öffnet den Parameter-Dialog. Jeder Parametertyp bekommt ein passendes Eingabefeld; Parameter mit `choices` eine Auswahlliste. Referenz-Parameter sind besonders:

| Parametertyp | Auswahl aus |
| --- | --- |
| `lookup` | allen Nachschlagelisten des Workspace |
| `table` | allen Tabellen des Workspace (`schema.name`) |
| `column` | den Spalten der im *vorangehenden* `table`-/`lookup`-Parameter gewählten Tabelle/Liste |
| `own_column` | den Spalten der eigenen Tabelle — die referenzierte Spalte wird garantiert *vor* der konfigurierten Spalte generiert |

Nach dem Bestätigen zeigt die Grid-Zelle den Anzeige-Text der Konfiguration (z. B. `Random Int: 1 … 100`); bei benutzerdefinierten Generatoren liefert deren `display_value` den Text.

## Nachschlagelisten (`.lkp`)

Gewichtete Wertetabellen mit beliebig vielen Wertespalten und einer festen Gewichtsspalte am Ende. Der Editor hat die Tabs **Übersicht** (Name, Beschreibung, Verteilungs-Diagramm — ein Balken je Zeile, relativ zum größten Gewicht) und **Werte** (Grid; Spalten über die Kopfzelle umbenennen, „+ Neue Spalte“ als Phantom-Kopfzelle; Summenzeile rein informativ, Summen ≠ 100 % sind erlaubt).

**Zeilen-Konsistenz:** Je generiertem Datensatz wird **eine Listen-Zeile** gezogen. Alle Spalten, die aus derselben Liste ziehen — per Lookup-Generator oder per `ctx.lookup_value` in eigenem Code — lesen dieselbe Zeile, auch über FK-verbundene Tabellen hinweg. So bleiben zusammengehörige Werte (Land ↔ Währung, Status ↔ Statustext) über das ganze Datenmodell konsistent.

## Benutzerdefinierte Generatoren (`.tdgen`)

Eine `.tdgen`-Datei öffnet als natives VS-Code-Notebook mit persistentem Python-Kernel je Notebook (Variablen und Importe bleiben zwischen Ausführungen erhalten). Zellen:

1. **Markdown-Kopfzelle** — `# Name` + Beschreibung
2. **`parameters()`** — Parameterdefinitionen als Literal-Liste von Dicts; Typen = Spaltentypen plus `lookup`/`table`/`column`/`own_column`; beim Speichern werden daraus die `[[parameters]]`-Blöcke der Datei abgeleitet
3. **Scratch-Zelle** — Testwerte `params`/`n` und freie Experimente; zusätzliche eigene Zellen wandern beim Speichern hierhin
4. **Methoden-Zellen** — Ausführen definiert die Methode und ruft sie sofort mit den Testwerten auf:
   - `generate(params, n, ctx) -> pandas.Series` *(Pflicht)*
   - `parse_params(params)` *(optional)* — Strings → typisierte Werte
   - `display_value(params)` *(optional)* — Anzeige-Text für Grid, Protokoll, Vorschau
   - `validate(params)` *(optional)* — eigene Prüfungen; Meldungen erscheinen als Warnungen an den konfigurierten Spalten

Das `ctx`-Objekt (identisch im Kernel und im echten Lauf, soweit ohne Tabellendaten möglich): `rng`, `pd`/`np`, `faker(locale)`, `column("name")`, `table("label", "spalte")`, `related("fk_spalte", "spalte")` (zeilengenauer Join über FK-Spalten, mehrstufig per Punktnotation), `lookup("liste", "spalte")`, `lookup_value("liste", "spalte")` (konsistent gezogene Zeile) und `log(...)`.

Die mitgelieferten Beispiele decken die typischen Muster ab:

| Beispiel | Demonstriert |
| --- | --- |
| `sequential_id` | vektorisierte fortlaufende Kennungen (`ORD-001000`), `parse_params`, `choices` |
| `tracking_code` | Referenz auf eine andere Tabelle via `ctx.table` |
| `related_sum` | Aggregation `SUM(...) GROUP BY` über `ctx.related` |
| `value_category` | kategorisiert eine Spalte derselben Tabelle via `own_column` |
| `parent_value` | übernimmt zeilengenau einen Wert der führenden Tabelle |
| `iban` | gültige Prüfziffern nach ISO 7064, eigene `validate`-Prüfung |
| `lei` | Legal Entity Identifier nach ISO 17442 |

## Testdatenprojekte (`.tdproject`)

Der Projekt-Editor hat die Tabs **Übersicht** und **Tabellen**.

**Übersicht:** Name, Beschreibung, Python-Interpreter (Status + Version, „Ändern…“), Start-Knopf, **Ausgabeordner** als Tag-Feld (`output/{project}_{datetime}` u. ä.; relativ zum Ordner der Projektdatei; leer ⇒ `output`) und die Übersicht **„Generierte Dateien“** mit Dateiname-Vorlage und **berechneter Datensatzanzahl** je Tabelle.

**Tabellen:** alle `.td`-Tabellen des Workspace als Baum, gruppiert nach den Punkt-getrennten Segmenten des `schema`-Felds (nicht nach Ordnern). Suchfeld filtert live nach Name, Namensraum oder Pfad; Namensraum-Kontextmenü mit „Alle auswählen/abwählen“ und „Alle auf-/zuklappen“.

### Auswahl-Logik und Kardinalität

- Das **Auswählen** einer Tabelle nimmt automatisch alle Tabellen mit auf, die sie über Fremdschlüssel oder Generator-Referenzen (rekursiv) benötigt. Benötigte Tabellen sind gesperrt, solange eine ausgewählte Tabelle sie referenziert — jede FK-Spalte im Projekt bleibt so auflösbar.
- **Primäre Tabellen** (ohne ausgehenden Fremdschlüssel) bekommen eine feste Gesamtanzahl.
- **Referenzierte Tabellen** bekommen eine Anzahl **je Datensatz** der referenzierten Tabelle — fest (`5`) oder als Bereich (`1..3`). Die tatsächliche Anzahl ergibt sich beim Lauf; die Übersicht rechnet die Spanne entlang der FK-Kette hoch:

```mermaid
flowchart LR
    customers["customers<br/>25.000 fest"] -->|"× 1..5"| orders["orders<br/>25.000..125.000"]
    orders -->|"× 1..4"| items["order_items<br/>25.000..500.000"]
    orders -->|"× 1"| shipments["shipments<br/>= orders"]
```

### Python-Interpreter

Der Lauf braucht Python 3.10+ mit `pandas`/`numpy` (und `faker` für den Faker-Generator). Die Extension nutzt die offizielle API der Python-Extension (`ms-python.python`), statt selbst nach Interpretern zu suchen:

- Projekt ohne Interpreter ⇒ die Extension fragt beim Öffnen aktiv; die Auswahl wird als `python_path`/`python_id` in der Projektdatei gespeichert und beim Öffnen neu aufgelöst (mit Warnung bei verschwundenem oder zu altem Interpreter)
- jederzeit änderbar über **„Datenschmiede: Python-Interpreter auswählen…“** oder den „Ändern…“-Knopf
- beim Aktivieren prüft die Extension einmal pro Sitzung, ob überhaupt Python 3.10+ vorhanden ist

## Generator-Lauf

Der Lauf ([`python/generate.py`](https://github.com/m-lange/datenschmiede/blob/main/python/generate.py)) arbeitet in drei Schritten:

1. **Reihenfolge bestimmen** — Tabellen topologisch nach Fremdschlüssel- und Generator-Referenzen; innerhalb einer Tabelle Spalte für Spalte (abhängige Spalten nach ihren Quellen, Custom-Code zuletzt)
2. **Daten erzeugen** — vektorisiert über pandas/numpy. Referenzierte Tabellen entstehen über die Kardinalität je Datensatz der referenzierten Tabelle; die treibende FK-Spalte (erste FK-Spalte der Tabelle) wird dabei gleich miterzeugt
3. **Schreiben** — eine CSV-Datei je Tabelle gemäß ihrer Ausgabe-Konfiguration in den aufgelösten Ausgabeordner

Während des Laufs: abbrechbare Fortschritts-Benachrichtigung, Live-Protokoll im Output-Channel **„Datenschmiede“** (Tabellen, Spalten, `ctx.log`-Ausgaben, Python-Tracebacks), Ein-Klick-Installation fehlender Pakete in einem sichtbaren Terminal.

## Validierung

Eine Workspace-weite Hintergrund-Prüfung validiert **alle** Datenschmiede-Dateien — unabhängig davon, ob sie geöffnet sind — und trägt Probleme mit Sprungziel in die Problems-Ansicht ein; die Editoren zeigen dieselben Probleme direkt am Feld. Geprüft wird bei jeder Änderung (auch ungespeichert, debounced):

| Kategorie | Beispiele |
| --- | --- |
| Struktur | kaputtes TOML/CSV mit genauer Zeile/Spalte |
| Referenzen | FK-Ziele fehlen oder existieren nicht mehr; Referenzen auf umbenannte/gelöschte Tabellen, Spalten, Nachschlagelisten, Generatoren |
| Zyklen | zyklische Tabellen- und Spalten-Referenzen |
| Generator-Konfiguration | fehlende Pflicht-Parameter, ungültige Werte, unbekannte Generator-IDs |
| Nachschlagelisten | leere/ungültige Gewichte |
| Python | Syntaxfehler in `.tdgen`-Code-Zellen; Meldungen der eigenen `validate`-Methode an den konfigurierten Spalten |

## Grenzen & Roadmap

- Ausgabeformat: aktuell CSV; JSON, SQL-Inserts und Parquet sind angedacht
- Weitere eingebaute Generatoren (Sequenzen mit Mustern, Normalverteilungen) sind angedacht
