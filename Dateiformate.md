Referenz der vier Dateiformate. Alle Formate sind Klartext (TOML bzw. CSV), werden von den Editoren in einem **festen, git-diff-freundlichen Layout** geschrieben und lassen sich per Rechtsklick auf den Tab → **„Reopen Editor With…“ → Text Editor** als Rohtext bearbeiten. Kaputte Dateien meldet die Problems-Ansicht mit genauer Zeile/Spalte.

## Tabellendefinition (`.td`)

TOML. Eine Datei = eine Tabelle.

```toml
# Datenschmiede Tabellendefinition
schema = "public"
name = "orders"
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
name = "id"
type = "uuid"
pk = true
fk = false
description = "Eindeutiger Primärschlüssel"

[[columns]]
name = "customer_id"
type = "uuid"
pk = false
fk = true
fk_table = "public.customers"
fk_column = "id"
description = "Verweist auf den Kunden"

[[columns]]
name = "status"
type = "string"
pk = false
fk = false
description = "Bestellstatus"
generator = "lookup"

[columns.generator_params]
lookup = "order_status"
column = "status"
```

Regeln:

- `schema` + `name` bilden die logische Identität `schema.name`, über die andere Dateien die Tabelle referenzieren — der Dateipfad ist ohne Bedeutung.
- `fk_table`/`fk_column` werden nur bei `fk = true` geschrieben; `fk_table` referenziert die logische Identität `schema.name`.
- Generator und Parameter einer Spalte stehen als `generator = "…"` plus `[columns.generator_params]` am **Ende** ihres Blocks; benutzerdefinierte Generatoren als `generator = "custom:<name>"`. Ohne `generator`-Eintrag gilt der Standard je Datentyp.
- Alle Parameterwerte werden als **Strings** gespeichert — auch Zahlen. Ungültige Eingaben bleiben so erhalten und werden von der Validierung gemeldet, statt stillschweigend verworfen zu werden.
- Der Dateiname der Ausgabe ist eine Vorlage mit `{…}`-Variablen (`{schema}`, `{table}`, `{date}`, `{time}`, `{datetime}`, `{timestamp}`, `{records}` oder `{column:<name>}` für den Wert des ersten Datensatzes). Leer ⇒ `schema_tabelle`.

## Nachschlageliste (`.lkp`)

CSV, Semikolon-getrennt, alle Werte quotiert; Name und Beschreibung stehen in `#`-Kommentarzeilen am Dateianfang (Zeilenumbrüche der Beschreibung als `\n`). Die Gewichtsspalte ist immer die **letzte** Spalte.

```csv
# Datenschmiede Nachschlageliste
# name: countries
# description: **Länderverteilung** des Webshop-Beispiels …
"code";"name";"currency";"weight"
"DE";"Deutschland";"EUR";"55"
"AT";"Österreich";"EUR";"15"
"CH";"Schweiz";"CHF";"10"
"NL";"Niederlande";"EUR";"8"
"FR";"Frankreich";"EUR";"7"
"PL";"Polen";"PLN";"5"
```

Regeln:

- Referenziert wird die Liste über `# name:` — nicht über den Dateinamen.
- Beliebig viele Wertespalten; die Gewichte sind frei (die Summe muss nicht 100 % ergeben — gezogen wird proportional). Leere oder nicht-numerische Gewichte meldet die Validierung.
- Je generiertem Datensatz wird **eine Zeile** gezogen; alle Bezüge auf dieselbe Liste (Lookup-Generator, `ctx.lookup_value`) lesen dieselbe Zeile — auch über FK-verbundene Tabellen hinweg.

## Generator (`.tdgen`)

TOML. Öffnet als VS-Code-Notebook; der Code der Zellen bleibt beim Speichern **verbatim** erhalten.

```toml
# Datenschmiede Generator
name = "sequential_id"
description = """
Erzeugt **fortlaufende, eindeutige Kennungen** mit festem Präfix …
"""

[[parameters]]
name = "prefix"
type = "string"
description = "Fester Präfix vor der laufenden Nummer, z. B. \"ORD-\"."
required = true

[[parameters]]
name = "digits"
type = "string"
description = "Anzahl Stellen mit führenden Nullen."
choices = ["4", "6", "8"]

[code]
generate = """
prefix = params.get("prefix", "")
start = params.get("start", 1)
digits = params.get("digits", 6)
numbers = ctx.np.arange(start, start + n)
return ctx.pd.Series([f"{prefix}{num:0{digits}d}" for num in numbers])
"""
parse_params = """
return { … }
"""
display_value = """
return f"…"
"""
```

Regeln:

- `name` ist die Kennung — im Tabellen-Editor erscheint der Generator als `custom:<name>`.
- Die `[[parameters]]`-Blöcke werden beim Speichern aus dem Rückgabewert der `parameters()`-Notebook-Zelle abgeleitet (Felder: `name`, `type`, `description`, optional `choices`, `required`, `placeholder`; Typen = Spaltentypen plus `lookup`/`table`/`column`/`own_column`).
- Unter `[code]` stehen die Methoden-**Rümpfe** (nicht die `def`-Zeile): `generate` ist Pflicht; `parse_params`, `display_value` und `validate` sind optional. Ein zusätzlicher Schlüssel `scratch` nimmt den Inhalt der Test-/Experimentier-Zelle auf.

## Testdatenprojekt (`.tdproject`)

TOML.

```toml
# Datenschmiede Testdatenprojekt
name = "Webshop Demo"
description = """
**Durchgängiges Beispielprojekt** über alle Funktionen der Extension …
"""
python_path = "C:\\…\\Python313\\python.exe"
python_id = "C:\\…\\Python313\\python.exe"
output_path = "output/webshop_{date}"

[[tables]]
path = "tables/customers.td"
records = 25000

[[tables]]
path = "tables/orders.td"
records = "1..5"

[[tables]]
path = "tables/order_items.td"
records = "1..4"
```

Regeln:

- `path` ist der **workspace-relative Pfad** zur `.td`-Datei — die einzige Stelle, an der die Extension Pfade statt logischer Namen speichert; beim Öffnen wird gegen den Workspace aufgelöst und Abweichungen werden gemeldet.
- `records`: Zahl ⇒ feste Gesamtanzahl (primäre Tabelle); String `"min..max"` oder `"n"` ⇒ Anzahl je Datensatz der referenzierten Tabelle (referenzierte Tabelle). Die Werte bleiben Strings/Zahlen wie eingegeben, ungültige Eingaben meldet die Validierung.
- `python_path`/`python_id` speichern den verknüpften Interpreter (Pfad + ID der Python-Extension); beide werden beim Öffnen neu aufgelöst, mit Warnung bei verschwundenem oder zu altem Interpreter.
- `output_path` ist eine Vorlage mit Variablen (`{project}`, `{date}`, `{time}`, `{datetime}`, `{timestamp}`); relative Pfade beziehen sich auf den Ordner der Projektdatei, leer gilt `output`.
