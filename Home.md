# Datenschmiede

**Datenschmiede** ist eine VS-Code-Extension für **synthetische Testdaten**: Tabellen visuell definieren oder aus Bestand importieren, Spalten mit Generatoren belegen, Tabellen zu Projekten bündeln — und die Daten vektorisiert über **pandas/numpy** erzeugen, als **CSV, Excel, JSON, XML, SQL-Skript, Parquet, mit fester Satzlänge oder über einen eigenen Dateigenerator**, mit konsistenten Fremdschlüssel-Beziehungen über beliebig viele Ebenen. **Mengenoperationen** (`UNION`, `INTERSECT`, `MINUS`) verknüpfen erzeugte Tabellen nach dem Lauf zu weiteren Dateien. Mit **Seed** und **Stichtag** erzeugt ein Projekt bei jedem Lauf wieder dieselben Datensätze, und über die mitgelieferte **Kommandozeile** entstehen sie auch ohne den Editor — in einem Terminal, einem Skript oder einer Pipeline.

Alle Dateitypen sind unter der Haube normale Klartext-Dateien (TOML bzw. CSV) und damit git-freundlich; die Extension stellt dafür grafische Custom Editoren bereit.

![Projekt-Editor mit ER-Diagramm](images/projekt-editor-diagramm.png)

## Seiten dieses Wikis

| Seite | Inhalt |
| --- | --- |
| **[Benutzerhandbuch](Benutzerhandbuch)** | Schritt für Schritt von der Installation bis zur fertigen Datei — mit Screenshots aller Editoren |
| **[Funktionale Dokumentation](Funktionale-Dokumentation)** | Alle Funktionen im Detail: Seitenleiste, Editoren, Import, Mengenoperationen, Projekte, ER-Diagramm, Lauf, Umbenennen, Kommandozeile, Validierung |
| **[Generatoren](Generatoren)** | Eingebaute Generatoren, Parameter aus anderen Spalten, eigene Generatoren als Notebook |
| **[Ausgabeformate](Ausgabeformate)** | CSV, Excel, JSON, XML, feste Satzlänge, SQL-Skript, Parquet, temporäre Tabellen, eigene Dateigeneratoren |
| **[Performance](Performance)** | Messwerte: 200 Tabellen, 6.000 Spalten, 7,4 Mio. Datensätze — Zeit und Speicher |
| **[Technische Dokumentation](Technische-Dokumentation)** | Architektur und Interna: Modulstruktur, Workspace-Index, Webviews, Kernel, Läufer, Kommandozeile, Tests |
| **[Dateiformate](Dateiformate)** | Referenz der sechs Dateiformate `.td`, `.tdset`, `.lkp`, `.tdgen`, `.filegen` und `.tdproject` |

## Die sechs Dateitypen auf einen Blick

| Dateityp | Inhalt | Anlegen über Befehl |
| --- | --- | --- |
| `.td` | Eine Tabellendefinition (Spalten, Schlüssel, Generatoren, Ausgabe) | **Datenschmiede: Neue Tabelle erstellen…** |
| `.tdset` | Eine Mengenoperation (`UNION`, `INTERSECT`, `MINUS` über erzeugte Tabellen, mit eigener Ausgabe) | **Datenschmiede: Neue Mengenoperation erstellen…** |
| `.lkp` | Eine Nachschlageliste (gewichtete Wertezeilen) | **Datenschmiede: Neue Nachschlageliste erstellen…** |
| `.tdgen` | Ein Spaltengenerator (Python, als Notebook) | **Datenschmiede: Neuen Generator erstellen…** |
| `.filegen` | Ein Dateigenerator (Python, als Notebook) | **Datenschmiede: Neuen Dateigenerator erstellen…** |
| `.tdproject` | Ein Testdatenprojekt (Tabellenauswahl, Anzahlen, ausgewählte Mengenoperationen, Interpreter, Ausgabeordner, Seed und Stichtag) | **Datenschmiede: Neues Testdatenprojekt erstellen…** |

Tabellendefinitionen müssen nicht von Hand entstehen: **Datenschmiede: Tabellen importieren…** leitet sie aus einem SQL-Skript, einem gespeicherten BigQuery-Schemaexport oder aus Datendateien ab — siehe [Tabellen aus Bestand importieren](Funktionale-Dokumentation#tabellen-aus-bestand-importieren).

**Referenzen über logische Namen**: Tabellen werden als `schema.name` referenziert, Nachschlagelisten über ihren Namen, Generatoren als `custom:<name>` — nie über Dateipfade. Dateien dürfen also umbenannt und verschoben werden, ohne Referenzen zu brechen; wird ein *Name* geändert, zieht die Extension die Verweise darauf auf Wunsch nach — siehe [Umbenennen und Verwendungen](Funktionale-Dokumentation#umbenennen-und-verwendungen).

## Voraussetzungen

- **VS Code** ab 1.125
- Die [Python-Extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python) (`ms-python.python`) — als Abhängigkeit deklariert
- **Python 3.10 oder neuer** mit `pandas` und `numpy`

```bash
pip install pandas numpy faker openpyxl pyarrow duckdb
```

`faker` braucht nur der Faker-Generator, `openpyxl` nur der Dateityp Excel, `pyarrow` nur der Dateityp Parquet, `duckdb` ist optional und senkt bei großen Läufen den Speicherbedarf. Fehlende Pakete meldet der Lauf mit Ein-Klick-Installation. Die Kommandozeile braucht zusätzlich **Node.js** ab Version 20.

## Einstieg

Die Extension wird als `.vsix`-Paket verteilt; fertige Pakete liegen unter [Releases](https://github.com/E-Finance-Reply/datenschmiede/releases). Wie sie installiert wird, steht im [Benutzerhandbuch](Benutzerhandbuch#1-installation--voraussetzungen).

Unter [`samples/`](https://github.com/E-Finance-Reply/datenschmiede/tree/main/samples) liegen **zwei Beispielprojekte**, die zusammen jede Funktion der Extension zeigen — 16 Tabellen, 2 Mengenoperationen, 5 Nachschlagelisten, 7 eigene Generatoren und 2 eigene Dateigeneratoren, jede Datei mit einer ausführlichen Beschreibung, welche Funktion sie demonstriert.

- **[`webshop.tdproject`](https://github.com/E-Finance-Reply/datenschmiede/blob/main/samples/webshop.tdproject)** — *die Beziehungen*: sieben Tabellen in zwei Namensräumen, FK-Ketten über drei Ebenen, Kardinalitäten, führende Nachschlageliste, temporäre Tabelle als Wertevorrat, eine **Hierarchie** (Kunden werben Kunden), ein **Fremdschlüssel mit Bedingung** (eine Lieferung gibt es nur zu versandten und gelieferten Bestellungen) und Bestellungen als **JSON mit verschachtelten Kind-Datensätzen** (jede Bestellung enthält ihre Positionen und ihre Lieferung). Zwei **Mengenoperationen** rechnen danach mit den erzeugten Tabellen: [`offene_bestellungen.tdset`](https://github.com/E-Finance-Reply/datenschmiede/blob/main/samples/sets/offene_bestellungen.tdset) (Bestellungen `MINUS` Lieferungen) und [`laender.tdset`](https://github.com/E-Finance-Reply/datenschmiede/blob/main/samples/sets/laender.tdset) (`UNION` über drei Tabellen, eine davon temporär). **Seed** und **Stichtag** sind gesetzt, jeder Lauf erzeugt also dieselben Datensätze
- **[`exporte.tdproject`](https://github.com/E-Finance-Reply/datenschmiede/blob/main/samples/exporte.tdproject)** — *die Ausgabeformate*: je eine eigenständige Tabelle pro Dateityp — darunter ein SQL-Skript für BigQuery und eine Parquet-Datei —, alle ohne Fremdschlüssel und damit direkt über die Vorschau ausprobierbar

Einfach den Ordner `samples/` in VS Code öffnen und ein Projekt anklicken. Der Weg von dort steht im [Benutzerhandbuch](Benutzerhandbuch).
