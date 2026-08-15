Referenz der fünf Dateiformate. Alle Formate sind Klartext (TOML bzw. CSV), werden von den Editoren in einem **festen, git-diff-freundlichen Layout** geschrieben und lassen sich per Rechtsklick auf den Tab → **„Reopen Editor With…“ → Text Editor** als Rohtext bearbeiten. Kaputte Dateien meldet die Problems-Ansicht mit genauer Zeile/Spalte.

| Datei | Inhalt | Format |
| --- | --- | --- |
| [`.td`](#tabellendefinition-td) | Eine Tabellendefinition | TOML |
| [`.lkp`](#nachschlageliste-lkp) | Eine Nachschlageliste | CSV |
| [`.tdgen`](#generator-tdgen) | Ein Spaltengenerator (Python) | TOML |
| [`.filegen`](#dateigenerator-filegen) | Ein Dateigenerator (Python) | TOML |
| [`.tdproject`](#testdatenprojekt-tdproject) | Ein Testdatenprojekt | TOML |

**Alles ist UTF-8 ohne BOM** — Projektdateien, Plan-JSON und das Protokoll zwischen Extension-Host und Python. Die einzige Ausnahme ist die *erzeugte* Datei: Ihr Encoding kommt aus der Ausgabe-Konfiguration der Tabelle.

**Referenzen laufen über logische Namen**, nicht über Dateipfade: Tabellen als `schema.name`, Nachschlagelisten über ihr `# name:`, Generatoren als `custom:<name>`. Dateien dürfen also umbenannt und verschoben werden; wird dagegen ein *Name* geändert, meldet die Validierung jede betroffene Stelle.

## Tabellendefinition (`.td`)

TOML. Eine Datei = eine Tabelle.

```toml
# Datenschmiede Tabellendefinition
schema = "shop.sales"
name = "bestellungen"
description = """
Beispieltabelle für Bestellungen.
"""

[output]
file_name = "{schema}_{table}_{date}"
format = "csv"

[output.csv]
delimiter = ";"
quote_all = true
decimal = ","
date_format = "%d.%m.%Y"
datetime_format = "%d.%m.%Y %H:%M:%S"
include_header = true
encoding = "utf-8"

[[columns]]
name = "bestell_nr"
type = "uuid"
pk = true
fk = false
description = "Eindeutiger Primärschlüssel"

[[columns]]
name = "kunden_nr"
type = "uuid"
pk = false
fk = true
fk_table = "shop.core.kunden"
fk_column = "kunden_nr"
description = "Verweist auf den Kunden"

[[columns]]
name = "status"
type = "string"
pk = false
fk = false
description = "Bestellstatus"
generator = "lookup"
[columns.generator_params]
list = "bestellstatus"
column = "text"
```

**Regeln**

- `schema` + `name` bilden die logische Identität `schema.name`. Die punktgetrennten Segmente des `schema` ergeben die Namensraum-Ebenen in Schema-Ansicht, Projekt-Editor und FK-Dialog.
- `fk_table`/`fk_column` werden nur bei `fk = true` geschrieben; `fk_table` ist die logische Identität der Zieltabelle.
- Generator und Parameter stehen als `generator = "…"` plus `[columns.generator_params]` am **Ende** ihres Spaltenblocks — eine TOML-Untertabelle verschluckt sonst alle folgenden Schlüssel. Eigene Generatoren heißen `custom:<name>`; ohne `generator`-Eintrag gilt der Standard je Datentyp.
- **Alle Parameterwerte sind Strings** — auch Zahlen. Ungültige Eingaben bleiben so erhalten und werden von der Validierung gemeldet, statt stillschweigend zu verschwinden. Ein Wert darf statt eines festen Werts andere Spalten derselben Tabelle als `{spalte}` referenzieren (siehe [Generatoren](Generatoren#parameter-aus-anderen-spalten-spalte)).
- `hidden = true` an einer Spalte: Sie wird erzeugt (und ist für Generatoren lesbar), aber **nicht** in die Ausgabedatei geschrieben.
- `driving_lookup = "<listenname>"` auf oberster Ebene: Die Tabelle bekommt **genau einen Datensatz je Zeile** dieser Nachschlageliste; die Datensatzanzahl kommt dann aus der Liste und nicht aus dem Projekt.
- `[output]` steht **vor** den `[[columns]]`.

### Ausgabe-Blöcke

`file_name` ist eine Vorlage mit `{…}`-Variablen: `{schema}`, `{table}`, `{date}`, `{time}`, `{datetime}`, `{timestamp}`, `{records}` und `{column:<name>}` (Wert des ersten Datensatzes). Leer ⇒ `schema_tabelle`.

`format` ist `csv`, `xlsx`, `json`, `xml`, `fixed`, `temp` (temporäre Tabelle — wird erzeugt, aber nicht geschrieben) oder `custom:<name>` eines eigenen Dateigenerators.

Die Einstellungen jedes Dateityps stehen in einem eigenen Block. `[output.csv]` wird immer geschrieben; die übrigen nur, wenn der Dateityp ausgewählt ist oder vom Standard abweicht — eine reine CSV-Tabelle bleibt also schlank.

```toml
[output.xlsx]
sheet_name = "{table}"
start_cell = "B3"
include_header = true
freeze_header = true
auto_filter = true
auto_fit_columns = true

[output.json]
root_name = "orders"     # leer = reines Array
indent = 2
json_lines = false
ascii_only = false
encoding = "utf-8"

[output.xml]
root_element = "Orders"
record_element = "Order"
indent = 2
declaration = true
encoding = "utf-8"

[output.fixed]
include_header = false
truncate = true
line_ending = "crlf"
decimal = ","
encoding = "cp1252"
```

Alle Blöcke kennen zusätzlich `date_format` und `datetime_format`.

### Zielstruktur (JSON / XML)

Die Zielstruktur liegt als **flache Liste in Dokumentreihenfolge** vor; die Verschachtelung steckt in `depth` (an der Wurzel weggelassen):

```toml
[[output.xml.nodes]]
name = "OrderId"
kind = "attribute"          # object | array | value | attribute (attribute nur XML)
value_type = "auto"         # auto | string | number | integer | boolean (nur JSON)
source_kind = "column"      # column | text
source = "bestell_nr"

[[output.xml.nodes]]
name = "Customer"
kind = "object"

[[output.xml.nodes]]
name = "Name"
kind = "value"
depth = 1
value_type = "auto"
source_kind = "column"
source = "kunden_name"
```

Die Tiefe steht dort bewusst statt eines Namenspfads: **mehrere Geschwister dürfen denselben Namen tragen** — ein Namenspfad könnte sie nicht auseinanderhalten. JSON und XML halten je eine eigene Struktur, ein Wechsel zwischen beiden überschreibt also nichts. Ohne Struktur wird eine flache Form mit einem Blatt je Spalte geschrieben.

### Satzaufbau (feste Satzlänge)

```toml
[[output.fixed.fields]]
column = "bestell_nr"
width = 20
align = "left"      # left | right
pad = " "           # " " oder "0"

[[output.fixed.fields]]
column = "betrag"
width = 12
align = "right"
pad = "0"
```

Reihenfolge und Breite bestimmen, wo ein Feld beginnt und endet; die Startposition wird daraus berechnet und nicht gespeichert.

## Nachschlageliste (`.lkp`)

CSV, Semikolon-getrennt, alle Werte quotiert; Name und Beschreibung stehen in `#`-Kommentarzeilen am Dateianfang (Zeilenumbrüche der Beschreibung als `\n`). Die Gewichtsspalte ist immer die **letzte** Spalte.

```csv
# Datenschmiede Nachschlageliste
# name: laender
# description: **Länder des Webshops** mit vier Wertespalten …
"code";"name";"waehrung";"ust_satz";"weight"
"DE";"Deutschland";"EUR";"19";"55"
"AT";"Österreich";"EUR";"20";"12"
"CH";"Schweiz";"CHF";"8.1";"10"
```

**Regeln**

- Referenziert wird die Liste über `# name:` — nicht über den Dateinamen.
- Beliebig viele Wertespalten; die Gewichte sind frei (die Summe muss nicht 100 ergeben — gezogen wird proportional). Leere oder nicht-numerische Gewichte meldet die Validierung.
- Je generiertem Datensatz wird **eine Zeile** gezogen; alle Bezüge auf dieselbe Liste (Lookup-Generator, `ctx.lookup_value`) lesen dieselbe Zeile — auch über FK-verbundene Tabellen hinweg.

## Generator (`.tdgen`)

TOML. Öffnet als VS-Code-Notebook; der Code der Zellen bleibt beim Speichern **verbatim** erhalten.

```toml
# Datenschmiede Generator
name = "laufende_nummer"
description = """
Erzeugt **fortlaufende, eindeutige Nummern** mit festem Präfix …
"""

[[parameters]]
name = "prefix"
type = "string"
description = "Fester Text vor der laufenden Nummer, z. B. \"K-\"."
required = true

[[parameters]]
name = "stellen"
type = "string"
description = "Anzahl Stellen mit führenden Nullen."
choices = ["4", "6", "8", "10"]

[code]
generate = """
prefix = params.get("prefix", "")
nummern = ctx.np.arange(params["start"], params["start"] + n)
return ctx.pd.Series([f"{prefix}{wert:0{params['stellen']}d}" for wert in nummern])
"""
parse_params = """
return { … }
"""
display_value = """
return f"…"
"""
validate = """
return []
"""
scratch = """
params = {"prefix": "K-", "start": "100000", "stellen": "6"}
n = 5
"""
```

**Regeln**

- `name` ist die Kennung — im Table Editor erscheint der Generator als `custom:<name>`.
- Die `[[parameters]]`-Blöcke werden beim Speichern aus dem Rückgabewert der `parameters()`-Notebook-Zelle abgeleitet (Felder `name`, `type`, `description`, optional `choices`, `required`, `placeholder`). Parametertypen sind die Spaltentypen plus `lookup`, `table`, `column` und `own_column`.
- Unter `[code]` stehen die Methoden-**Rümpfe** (nicht die `def`-Zeile): `generate` ist Pflicht, `parse_params`, `display_value` und `validate` sind optional. `scratch` nimmt den Inhalt der Test-/Experimentierzelle auf.

## Dateigenerator (`.filegen`)

TOML, ebenfalls als Notebook. Schreibt die Ausgabedatei komplett selbst.

```toml
# Datenschmiede Dateigenerator
name = "csv_mit_kopfblock"
description = """
Schreibt die Datensätze als CSV hinter einem festen Kopfblock …
"""
extension = "csv"
structure = "none"

[code]
write = """
info = [f"#TABELLE={ctx.label}", f"#DATENSAETZE={ctx.records}"]
return "\\n".join(info + [ctx.as_csv(df)])
"""
scratch = """
df = ctx.pd.DataFrame({"a": [1, 2, 3]})
"""
```

**Regeln**

- `extension` ist die geschriebene Dateiendung (ohne Punkt; ein führender wird toleriert).
- `structure` ist `none`, `json` oder `xml`. Bei `json`/`xml` bekommt jede Tabelle mit diesem Dateityp den passenden Struktur-Tab, und `ctx.as_json(df)`/`ctx.as_xml(df)` liefern genau diese Struktur fertig gerendert.
- `write` ist die einzige Pflichtmethode. Rückgabe `str` (mit dem Encoding der Tabelle geschrieben) oder `bytes` (unverändert geschrieben — so entsteht z. B. eine Excel-Mappe).

## Testdatenprojekt (`.tdproject`)

TOML.

```toml
# Datenschmiede Testdatenprojekt
name = "Webshop"
description = """
**Das relationale Beispiel** …
"""
python_path = "C:\\…\\Python313\\python.exe"
python_id = "C:\\…\\Python313\\python.exe"
output_path = "output/webshop_{date}"
requirements = "requirements.txt"

[[tables]]
path = "tables/core/kunden.td"
records = 2000

[[tables]]
path = "tables/core/warengruppen.td"

[[tables]]
path = "tables/sales/bestellungen.td"
records = "1..5"
```

**Regeln**

- `path` ist der **workspace-relative Pfad** zur `.td`-Datei — die einzige Stelle, an der die Extension Pfade statt logischer Namen speichert; beim Öffnen wird gegen den Workspace aufgelöst und Abweichungen werden gemeldet.
- `records`: Zahl ⇒ feste Gesamtanzahl (primäre Tabelle); String `"min..max"` oder `"n"` ⇒ Anzahl je Datensatz der referenzierten Tabelle. Fehlt der Schlüssel ganz, hat die Tabelle eine **führende Nachschlageliste** und bezieht ihre Anzahl von dort.
- `python_path`/`python_id` speichern den verknüpften Interpreter (Pfad + ID der Python-Extension); beide werden beim Öffnen neu aufgelöst, mit Warnung bei verschwundenem oder zu altem Interpreter.
- `output_path` ist eine Vorlage mit den Variablen `{project}`, `{date}`, `{time}`, `{datetime}`, `{timestamp}`; relative Pfade beziehen sich auf den Ordner der Projektdatei, leer gilt `output`.
- `requirements` zeigt auf eine `requirements.txt` mit den Paketen, die eigene Generatoren über `pandas`/`numpy` hinaus brauchen — relativ zur Projektdatei oder absolut. Vor jedem Lauf wird der verknüpfte Interpreter dagegen geprüft.
