Referenz der sechs Dateiformate. Alle Formate sind Klartext (TOML bzw. CSV), werden von den Editoren in einem **festen, git-diff-freundlichen Layout** geschrieben und lassen sich per Rechtsklick auf den Tab → **„Reopen Editor With…“ → Text Editor** (oder „Als Text öffnen“ in der Seitenleiste) als Rohtext bearbeiten — mit Syntaxhervorhebung für Abschnitte, Schlüssel, Werte und `{platzhalter}`, den Python-Code der Generatoren als eingebettetes Python, mit Kommentar-Umschaltung und automatisch geschlossenen Klammern und Anführungszeichen. Kaputte Dateien meldet die Problems-Ansicht mit genauer Zeile/Spalte.

| Datei | Inhalt | Format |
| --- | --- | --- |
| [`.td`](#tabellendefinition-td) | Eine Tabellendefinition | TOML |
| [`.lkp`](#nachschlageliste-lkp) | Eine Nachschlageliste | CSV |
| [`.tdgen`](#generator-tdgen) | Ein Spaltengenerator (Python) | TOML |
| [`.filegen`](#dateigenerator-filegen) | Ein Dateigenerator (Python) | TOML |
| [`.tdchain`](#verknüpfungskette-tdchain) | Eine Verknüpfungskette | TOML |
| [`.tdproject`](#testdatenprojekt-tdproject) | Ein Testdatenprojekt | TOML |

**Alles ist UTF-8 ohne BOM** — Projektdateien, Plan-JSON und das Protokoll zwischen Extension-Host und Python. Die einzige Ausnahme ist die *erzeugte* Datei: Ihr Encoding kommt aus der Ausgabe-Konfiguration der Tabelle.

**Referenzen laufen über logische Namen**, nicht über Dateipfade: Tabellen als `schema.name`, Nachschlagelisten über ihr `# name:`, Verknüpfungsketten über ihr `name`, Generatoren als `custom:<name>`. Dateien dürfen also umbenannt und verschoben werden; wird dagegen ein *Name* geändert, zieht die Extension die Verweise auf Wunsch nach — in Dateien, die so auf der Platte stehen, wie die Editoren sie schreiben —, und die Validierung meldet jede Stelle, die sich nicht mehr auflösen lässt.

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
line_ending = "crlf"
null_token = "NULL"

[[columns]]
name = "bestell_nr"
type = "string"
pk = true
fk = false
description = "Eindeutiger Primärschlüssel"
generator = "sequence"
[columns.generator_params]
pattern = "B-########"

[[columns]]
name = "kunden_nr"
type = "string"
pk = false
fk = true
fk_table = "shop.core.kunden"
fk_column = "kunden_nr"
description = "Verweist auf den Kunden"

[[columns]]
name = "gutschein"
type = "string"
pk = false
fk = false
unique = true
null_percent = 80
description = "Gutscheincode — nur jede fünfte Bestellung hat einen"
generator = "pattern"
[columns.generator_params]
mask = "GS-????-####"

[[columns]]
name = "status"
type = "string"
pk = false
fk = false
description = "Bestellstatus"
generator = "lookup"
[columns.generator_params]
list = "bestellstatus"
column = "code"
```

**Regeln**

- `schema` + `name` bilden die logische Identität `schema.name`. Die punktgetrennten Segmente des `schema` ergeben die Namensraum-Ebenen in Schema-Ansicht, Projekt-Editor und FK-Dialog.
- `type` ist einer der Spaltentypen `string`, `text`, `integer`, `float`, `decimal`, `boolean`, `date`, `datetime`, `time`, `uuid`, `email` oder `json`.
- `fk_table`/`fk_column` werden nur bei `fk = true` geschrieben; `fk_table` ist die logische Identität der Zieltabelle — auch die eigene Tabelle (eine Hierarchie).
- `fk_deferred = true` direkt darunter: Der Fremdschlüssel wird **nachträglich gefüllt** — für zwei Tabellen, die aufeinander zeigen — und bestimmt nie die Datensatzanzahl seiner Tabelle.
- `fk_conditions = [ … ]` steht nur dort, wo der Fremdschlüssel **Bedingungen** hat: je Bedingung eine Zeile `{ column = "…", operator = "…", value = "…" }` mit der Spalte der referenzierten Tabelle, dem Vergleich (`=`, `!=`, `<`, `<=`, `>`, `>=`, `in`) und dem Wert als Text. `fk_additional_records = 25` darunter nennt, wie viele Datensätze, die diese Bedingungen erfüllen, ein Lauf in der referenzierten Tabelle zusätzlich erzeugt; es fehlt, wo es keine sind.
- `hidden = true` an einer Spalte: Sie wird erzeugt (und ist für Generatoren lesbar), aber **nicht** in die Ausgabedatei geschrieben.
- `unique = true` an einer Spalte: Ihre Werte sind eindeutig (UQ im Grid). Die einzige Primärschlüssel-Spalte ist es auch ohne den Schlüssel.
- `null_percent = …` an einer Spalte: der Anteil leerer Werte in Prozent (0 bis 100, Dezimalstellen erlaubt; Leer % im Grid).
- `hidden`, `unique` und `null_percent` stehen nur dort, wo sie gesetzt sind — in dieser Reihenfolge, vor `description`.
- Generator und Parameter stehen als `generator = "…"` plus `[columns.generator_params]` am **Ende** ihres Spaltenblocks — eine TOML-Untertabelle verschluckt sonst alle folgenden Schlüssel. Die Kennungen der eingebauten Generatoren stehen unter [Generatoren](Generatoren#eingebaute-generatoren); eigene heißen `custom:<name>`; ohne `generator`-Eintrag gilt der Standard je Datentyp (an einer FK-Spalte der Fremdschlüssel-Generator).
- **Alle Parameterwerte sind Strings** — auch Zahlen. Ungültige Eingaben bleiben so erhalten und werden von der Validierung gemeldet, statt stillschweigend zu verschwinden. Ein Wert darf statt eines festen Werts andere Spalten derselben Tabelle als `{spalte}` referenzieren (siehe [Generatoren](Generatoren#parameter-aus-anderen-spalten-spalte)).
- Die maximale Tiefe einer Hierarchie steht beim Fremdschlüssel-Generator: `generator = "foreign-key"` mit `max_depth = "3"` in `[columns.generator_params]`.
- `driving_lookup = "<listenname>"` auf oberster Ebene: Die Tabelle bekommt **genau einen Datensatz je Zeile** dieser Nachschlageliste; die Datensatzanzahl kommt dann aus der Liste und nicht aus dem Projekt.
- `[output]` steht **vor** den `[[columns]]`.

Ein Fremdschlüssel mit Bedingung, wie ihn `shop.sales.lieferungen` im Beispiel trägt:

```toml
[[columns]]
name = "bestell_nr"
type = "string"
pk = false
fk = true
fk_table = "shop.sales.bestellungen"
fk_column = "bestell_nr"
fk_conditions = [
	{ column = "status", operator = "in", value = "VERSANDT, GELIEFERT" },
]
unique = true
description = "Zugehörige Bestellung — nur versandte und gelieferte"
```

### Ausgabe-Blöcke

`file_name` ist eine Vorlage mit `{…}`-Variablen: `{schema}`, `{table}`, `{date}`, `{time}`, `{datetime}`, `{timestamp}`, `{records}` und `{column:<name>}` (Wert des ersten Datensatzes). Leer ⇒ `schema_tabelle`.

`format` ist `csv`, `xlsx`, `json`, `xml`, `fixed`, `sql`, `parquet`, `temp` (temporäre Tabelle — wird erzeugt, aber nicht geschrieben) oder `custom:<name>` eines eigenen Dateigenerators. Einen unbekannten Wert meldet die Validierung, und der Lauf bricht an ihm ab.

Die Einstellungen jedes Dateityps stehen in einem eigenen Block. `[output.csv]` wird immer geschrieben; die übrigen nur, wenn der Dateityp ausgewählt ist oder vom Standard abweicht — eine reine CSV-Tabelle bleibt also schlank. In `[output.csv]` stehen `line_ending` (`"lf"` oder `"crlf"`; fehlt es, gilt das Zeilenende des Systems), `null_token` (der Text für leere Werte) und `bool_true`/`bool_false` (Standard `"True"`/`"False"`) nur, wenn sie vom Standard abweichen.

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
omit_nulls = true        # nur wenn gesetzt: Eigenschaften ohne Wert weglassen

[output.xml]
root_element = "Orders"
record_element = "Order"
indent = 2
declaration = true
encoding = "utf-8"
null_handling = "nil"    # empty | omit | nil — nur wenn nicht empty

[output.fixed]
include_header = false
truncate = true
line_ending = "crlf"
decimal = ","
encoding = "cp1252"

[output.sql]
dialect = "postgres"     # ansi | bigquery | postgres | sqlserver | mysql
table_name = "staging.{table}"
create_table = "create"  # none | create | drop_create
constraints = true
batch_size = 0           # 0 = passend zur Datenbank
transaction = false
line_ending = "lf"
encoding = "utf-8"

[output.parquet]
compression = "zstd"     # snappy | zstd | gzip | none
timestamp_unit = "us"    # us | ms | ns
decimal_scale = 2        # nur wenn gesetzt; ohne: decimal als Gleitkommazahl
```

Die Blöcke für CSV, Excel, JSON, XML und feste Satzlänge kennen zusätzlich `date_format` und `datetime_format`; SQL und Parquet schreiben Datums- und Zeitwerte in ihrem Typ.

### Zielstruktur (JSON / XML)

Die Zielstruktur liegt als **flache Liste in Dokumentreihenfolge** vor; die Verschachtelung steckt in `depth` (an der Wurzel weggelassen):

```toml
[[output.xml.nodes]]
name = "OrderId"
kind = "attribute"          # object | array | value | attribute | children (attribute nur XML)
value_type = "auto"         # auto | string | number | integer | boolean (nur JSON)
source_kind = "column"      # column | constant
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

[[output.xml.nodes]]
name = "Position"
kind = "children"
table = "shop.sales.positionen"
via = "bestell_nr"

[[output.xml.nodes]]
name = "Artikel"
kind = "value"
depth = 1
value_type = "auto"
source_kind = "column"
source = "artikel_nr"
```

`value_type`, `source_kind` und `source` stehen nur an Blättern (`value`, `attribute`); `source_kind = "constant"` macht `source` zum festen Text. Ein Knoten der Art `children` nennt mit `table` die Tabelle, deren Datensätze er verschachtelt, und mit `via` deren Fremdschlüssel-Spalte, die hierher zeigt; die Knoten darunter beschreiben einen Kind-Datensatz und werden aus den Spalten **dieser** Tabelle gefüllt (ohne Knoten darunter: ein Wert je geschriebener Spalte).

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

CSV, Semikolon-getrennt, alle Werte quotiert; Name und Beschreibung stehen in `#`-Kommentarzeilen am Dateianfang (Zeilenumbrüche der Beschreibung als `\n`). Die Gewichtsspalte heißt `weight` und ist immer die **letzte** Spalte.

```csv
# Datenschmiede Nachschlageliste
# name: laender
# description: **Länder des Webshops** mit fünf Wertespalten …
"code";"name";"waehrung";"ust_satz";"locale";"weight"
"DE";"Deutschland";"EUR";"19";"de_DE";"55"
"AT";"Österreich";"EUR";"20";"de_AT";"12"
"CH";"Schweiz";"CHF";"8.1";"de_CH";"10"
```

**Regeln**

- Referenziert wird die Liste über `# name:` — nicht über den Dateinamen.
- Beliebig viele Wertespalten; keine darf `weight` heißen. Die Gewichte sind frei (die Summe muss nicht 100 ergeben — gezogen wird proportional). Leere oder nicht-numerische Gewichte meldet die Validierung.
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
- Die `[[parameters]]`-Blöcke werden beim Speichern aus dem Rückgabewert der `parameters()`-Notebook-Zelle abgeleitet (Felder `name`, `type`, `description`, optional `choices` und `required`). Parametertypen sind die Spaltentypen plus `lookup`, `table`, `column` und `own_column`.
- Unter `[code]` stehen die Methoden-**Rümpfe** (nicht die `def`-Zeile): `generate` ist Pflicht, `parse_params`, `display_value` und `validate` sind optional. `scratch` nimmt den Inhalt der Test-/Experimentierzelle auf.
- `parameters` unter `[code]` (vor `generate`) hält den Rumpf der `parameters()`-Zelle wörtlich — die `[[parameters]]`-Blöcke sind die daraus abgeleitete Form. Fehlt der Schlüssel, baut das Notebook die Zelle aus den `[[parameters]]`-Blöcken auf.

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

- `extension` ist die geschriebene Dateiendung (ohne Punkt; ein führender wird toleriert). Zeichen, die ein Dateiname nicht haben kann, meldet die Validierung.
- `structure` ist `none`, `json` oder `xml`. Bei `json`/`xml` bekommt jede Tabelle mit diesem Dateityp den passenden Struktur-Tab, und `ctx.as_json(df)`/`ctx.as_xml(df)` liefern genau diese Struktur fertig gerendert.
- `write` ist die einzige Pflichtmethode. Rückgabe `str` (mit dem Encoding der Tabelle geschrieben) oder `bytes` (unverändert geschrieben — so entsteht z. B. eine Excel-Mappe).

## Verknüpfungskette (`.tdchain`)

TOML. Eine Datei = eine Kette.

```toml
# Datenschmiede Verknüpfungskette
name = "Zugestellte Lieferung in die Schweiz"
description = """
**Drei zusammengehörige Datensätze über drei Tabellen** …
"""

[[steps]]
table = "shop.core.kunden"
conditions = [
	{ column = "land", operator = "=", value = "CH" },
]

[[steps]]
table = "shop.sales.bestellungen"
link = { table = "shop.sales.bestellungen", column = "kunden_nr" }
conditions = [
	{ column = "status", operator = "=", value = "GELIEFERT" },
]

[[steps]]
table = "shop.sales.lieferungen"
link = { table = "shop.sales.lieferungen", column = "bestell_nr" }
conditions = [
	{ column = "zugestellt", operator = "=", value = "true" },
]
```

Gelesen: ein Kunde aus der Schweiz; eine Bestellung mit dem Status `GELIEFERT`, deren `kunden_nr` auf ihn zeigt; eine zugestellte Lieferung, deren `bestell_nr` auf diese Bestellung zeigt.

**Regeln**

- `name` ist der Name, unter dem Projekte die Kette auswählen. Bleibt er leer, gilt der Dateiname ohne Endung. Tragen zwei Kettendateien denselben Namen, meldet es die Validierung, und bis das behoben ist, gilt die Datei, deren Pfad alphabetisch zuerst kommt.
- Jeder `[[steps]]`-Block ist ein Schritt, in der Reihenfolge der Kette; `table` ist die logische Identität `schema.name` seiner Tabelle. Dieselbe Tabelle darf mehrfach vorkommen.
- `link` steht ab dem zweiten Schritt und nennt den Fremdschlüssel, der den Schritt mit dem davor verbindet: `table` ist die Tabelle, die den Fremdschlüssel **trägt** — die des Schritts selbst oder die des Schritts davor —, `column` seine Spalte.
- `conditions` steht nur dort, wo der Schritt Bedingungen hat: je Bedingung eine Zeile mit der Spalte der Tabelle des Schritts, dem Vergleich (`=`, `!=`, `<`, `<=`, `>`, `>=`, `in`) und dem Wert als Text — geschrieben wie `fk_conditions` einer Tabellendefinition.
- Wie oft die Kette erzeugt wird, steht nicht hier, sondern im Projekt, das sie auswählt.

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
seed = 20260815
reference_date = "2026-08-15"

[[tables]]
path = "tables/core/kunden.td"
records = 2000

[[tables]]
path = "tables/core/warengruppen.td"

[[tables]]
path = "tables/sales/bestellungen.td"
records = "1..5"

[[tables]]
path = "tables/sales/lieferungen.td"
records = 1

[[chains]]
name = "Zugestellte Lieferung in die Schweiz"
records = 25
```

**Regeln**

- `path` ist der **workspace-relative Pfad** zur `.td`-Datei — die einzige Stelle, an der die Extension Pfade statt logischer Namen speichert; beim Öffnen wird gegen den Workspace aufgelöst und Abweichungen werden gemeldet. Wird eine `.td`-Datei im Explorer umbenannt oder verschoben, führt die Extension diese Pfade mit.
- `records`: eine Zahl (ohne Anführungszeichen geschrieben) oder ein Bereich `"min..max"` (als String). Bei einer **primären** Tabelle (ohne ausgehenden Fremdschlüssel) ist es die feste Gesamtanzahl, bei einer **referenzierten** die Anzahl je Datensatz der referenzierten Tabelle — `records = 1` an den Lieferungen heißt also eine je Bestellung. Fehlt der Schlüssel ganz, hat die Tabelle eine **führende Nachschlageliste** und bezieht ihre Anzahl von dort.
- `[[chains]]` steht hinter den Tabellen: je ausgewählter [Verknüpfungskette](#verknüpfungskette-tdchain) ein Block mit ihrem `name` und mit `records`, der Anzahl, wie oft ein Lauf sie erzeugt (eine ganze Zahl ab 1). Die Schritte stehen in der `.tdchain`-Datei. Ältere Projektdateien, in denen die Schritte noch als `[[chains.steps]]` unter dem Eintrag stehen, werden gelesen und unverändert zurückgeschrieben; der Projekt-Editor bietet an, sie in eigene Dateien zu verschieben, und bis dahin startet kein Lauf.
- `python_path`/`python_id` speichern den verknüpften Interpreter (Pfad + ID der Python-Extension); beide werden beim Öffnen neu aufgelöst, mit Warnung bei verschwundenem oder zu altem Interpreter.
- `output_path` ist eine Vorlage mit den Variablen `{project}`, `{date}`, `{time}`, `{datetime}`, `{timestamp}`; relative Pfade beziehen sich auf den Ordner der Projektdatei, leer gilt `output`.
- `requirements` zeigt auf eine `requirements.txt` mit den Paketen, die eigene Generatoren über `pandas`/`numpy` hinaus brauchen — relativ zur Projektdatei oder absolut. Vor jedem Lauf wird der verknüpfte Interpreter dagegen geprüft.
- `seed` ist eine ganze Zahl, aus der sich alle Zufallswerte ableiten; `reference_date` der Stichtag (`"2026-01-31"`, auf Wunsch mit Uhrzeit wie `"2026-01-31 14:30"`). Beide stehen nur dort, wo sie gesetzt sind; ohne Seed würfelt jeder Lauf einen eigenen, ohne Stichtag gilt der Zeitpunkt des Laufs. Ungültige Werte meldet die Validierung.
- `output_path`, `requirements`, `seed` und `reference_date` werden nur geschrieben, wenn sie gesetzt sind.
