# Datenschmiede

**Datenschmiede** ist eine VS-Code-Extension für **synthetische Testdaten**: Tabellen visuell definieren, Spalten mit Generatoren belegen, Tabellen zu Projekten bündeln — und die Daten vektorisiert über **pandas/numpy** erzeugen, als **CSV, Excel, JSON, XML, mit fester Satzlänge oder über einen eigenen Dateigenerator**, mit konsistenten Fremdschlüssel-Beziehungen über beliebig viele Ebenen.

Alle Dateitypen sind unter der Haube normale Klartext-Dateien (TOML bzw. CSV) und damit git-freundlich; die Extension stellt dafür grafische Custom Editoren bereit.

![Projekt-Editor mit ER-Diagramm](images/projekt-editor-diagramm.png)

## Seiten dieses Wikis

| Seite | Inhalt |
| --- | --- |
| **[Benutzerhandbuch](Benutzerhandbuch)** | Schritt für Schritt von der Installation bis zur fertigen Datei — mit Screenshots aller Editoren |
| **[Funktionale Dokumentation](Funktionale-Dokumentation)** | Alle Funktionen im Detail: Seitenleiste, Editoren, Projekte, ER-Diagramm, Lauf, Validierung |
| **[Generatoren](Generatoren)** | Eingebaute Generatoren, Parameter aus anderen Spalten, eigene Generatoren als Notebook |
| **[Ausgabeformate](Ausgabeformate)** | CSV, Excel, JSON, XML, feste Satzlänge, temporäre Tabellen, eigene Dateigeneratoren |
| **[Performance](Performance)** | Messwerte: 200 Tabellen, 6.000 Spalten, 7,4 Mio. Datensätze — Zeit und Speicher |
| **[Technische Dokumentation](Technische-Dokumentation)** | Architektur und Interna: Modulstruktur, Workspace-Index, Webviews, Kernel, Läufer |
| **[Dateiformate](Dateiformate)** | Referenz der fünf Dateiformate `.td`, `.lkp`, `.tdgen`, `.filegen` und `.tdproject` |

## Die fünf Dateitypen auf einen Blick

| Dateityp | Inhalt | Anlegen über Befehl |
| --- | --- | --- |
| `.td` | Eine Tabellendefinition (Spalten, Schlüssel, Generatoren, Ausgabe) | **Datenschmiede: Neue Tabelle erstellen…** |
| `.lkp` | Eine Nachschlageliste (gewichtete Wertezeilen) | **Datenschmiede: Neue Nachschlageliste erstellen…** |
| `.tdgen` | Ein Spaltengenerator (Python, als Notebook) | **Datenschmiede: Neuen Generator erstellen…** |
| `.filegen` | Ein Dateigenerator (Python, als Notebook) | **Datenschmiede: Neuen Dateigenerator erstellen…** |
| `.tdproject` | Ein Testdatenprojekt (Tabellenauswahl, Anzahlen, Interpreter, Ausgabeordner) | **Datenschmiede: Neues Testdatenprojekt erstellen…** |

**Referenzen über logische Namen**: Tabellen werden als `schema.name` referenziert, Nachschlagelisten über ihren Namen, Generatoren als `custom:<name>` — nie über Dateipfade. Dateien dürfen also umbenannt und verschoben werden, ohne Referenzen zu brechen.

## Voraussetzungen

- **VS Code** ab 1.125
- Die [Python-Extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python) (`ms-python.python`) — als Abhängigkeit deklariert
- **Python 3.10 oder neuer** mit `pandas` und `numpy`

```bash
pip install pandas numpy faker openpyxl duckdb
```

`faker` braucht nur der Faker-Generator, `openpyxl` nur der Dateityp Excel, `duckdb` ist optional und senkt bei großen Läufen den Speicherbedarf. Fehlende Pakete meldet der Lauf mit Ein-Klick-Installation.

## Einstieg

Unter [`samples/`](https://github.com/m-lange/datenschmiede/tree/main/samples) liegen **zwei Beispielprojekte**, die zusammen jede Funktion der Extension zeigen — 14 Tabellen, 5 Nachschlagelisten, 7 eigene Generatoren und 2 eigene Dateigeneratoren, jede Datei mit einer ausführlichen Beschreibung, welche Funktion sie demonstriert.

- **[`webshop.tdproject`](https://github.com/m-lange/datenschmiede/blob/main/samples/webshop.tdproject)** — *die Beziehungen*: sieben Tabellen in zwei Namensräumen, FK-Ketten über drei Ebenen, Kardinalitäten, führende Nachschlageliste, temporäre Tabelle als Wertevorrat
- **[`exporte.tdproject`](https://github.com/m-lange/datenschmiede/blob/main/samples/exporte.tdproject)** — *die Ausgabeformate*: je eine eigenständige Tabelle pro Dateityp, alle ohne Fremdschlüssel und damit direkt über die Vorschau ausprobierbar

Einfach den Ordner `samples/` in VS Code öffnen und ein Projekt anklicken. Der Weg von dort steht im [Benutzerhandbuch](Benutzerhandbuch).
