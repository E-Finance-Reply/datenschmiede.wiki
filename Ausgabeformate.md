Jede Tabelle bestimmt selbst, **wie** und **wohin** sie geschrieben wird. Der Dateityp steht in der Karte **Ausgabe** im Übersicht-Tab des Table Editors; je nach Auswahl erscheinen dort andere Einstellungen — und bei JSON, XML und fester Satzlänge zusätzlich ein eigener Tab für den Aufbau der Datei.

![Ausgabe-Karte im Übersicht-Tab](images/table-editor-uebersicht.png)

| Dateityp | Endung | Eigener Tab | Kurz |
| --- | --- | --- | --- |
| [CSV](#csv) | `.csv` | — | Trennzeichen, Quoting, Formate, Encoding |
| [Excel](#excel-xlsx) | `.xlsx` | — | Blattname, Startzelle, Fixieren, Autofilter |
| [JSON](#json) | `.json` | JSON-Struktur | verschachtelte Zielstruktur, JSON Lines |
| [XML](#xml) | `.xml` | XML-Struktur | Elemente, Attribute, Wiederholungen |
| [Feste Satzlänge](#feste-satzlänge) | `.txt` | Satzaufbau | Position, Breite, Ausrichtung, Füllzeichen |
| [Temporäre Tabelle](#temporäre-tabelle) | — | — | wird erzeugt, aber nicht geschrieben |
| [Eigener Dateigenerator](#eigene-dateigeneratoren-filegen) | frei | je nach `structure` | Python schreibt die Datei selbst |

## Dateiname

Der **Dateiname** ist ein Tag-Feld (an Power Automate angelehnt): fester Text frei editierbar, dynamische Teile als klickbare Tags. Über **„Dynamischen Wert einfügen“** kommen Tags hinzu, ein Klick auf ein Tag entfernt es.

| Tag | Einsetzt |
| --- | --- |
| `{schema}` / `{table}` | Schema bzw. Name der Tabelle |
| `{date}` / `{time}` / `{datetime}` / `{timestamp}` | Datum, Uhrzeit, beides, Unix-Zeitstempel des Laufs |
| `{records}` | Anzahl erzeugter Datensätze |
| `{column:<name>}` | Wert dieser Spalte aus dem **ersten** erzeugten Datensatz |

Bleibt das Feld leer, gilt `schema_tabelle`. Die Endung neben dem Feld folgt automatisch dem Dateityp.

## CSV

Der Standard. Einstellungen: **Spaltentrenner**, „jeden Wert in doppelte Anführungszeichen“, **Dezimaltrenner**, **Datums-** und **Zeitstempelformat** (Python-`strftime`), **Kopfzeile** und **Encoding**.

Das Encoding ist die einzige Stelle in der Extension, an der etwas anderes als UTF-8 herauskommen darf — für Empfänger, die auf `cp1252` oder `latin-1` bestehen.

## Excel (XLSX)

Braucht das Python-Paket **`openpyxl`**, das erst beim Schreiben geladen wird.

- **Blattname** — mit denselben `{…}`-Variablen wie der Dateiname
- **Startzelle** der Tabelle, z. B. `B3` — davor bleibt Platz für einen eigenen Kopf
- **Kopfzeile**, **Kopfzeile fixieren**, **Autofilter**
- **Spaltenbreiten an den Inhalt anpassen**
- **Datums-/Zeitstempelformat**

Für die Datei-Vorschau entfällt Excel: Eine Binärdatei lässt sich nicht als Text anzeigen.

## JSON

CSV und Excel schreiben die Spalten so, wie sie sind. JSON und XML sind dagegen **datensatzförmig** — die flach erzeugten Spalten müssen in eine verschachtelte Form gebracht werden. Dafür erscheint der Tab **JSON-Struktur**.

Einstellungen: **Wurzel-Eigenschaft** (leer = reines Array), **Einrückung**, **JSON Lines** (ein Datensatz je Zeile, ohne umgebendes Array), **Nicht-ASCII maskieren**, Datums-/Zeitstempelformat und Encoding.

![Tab „JSON-Struktur“](images/table-editor-json-struktur.png)

Der Tab zeigt die Zielstruktur **eines** Datensatzes als eingerückten Baum — Aufbau *und* Wertzuordnung in einem Grid, denn beides gehört zum selben Knoten. Je Zeile: links Name, Art und Werttyp, rechts — nur bei Blättern — woraus der Wert kommt.

| Art | Bedeutung |
| --- | --- |
| **Objekt** | verschachtelt seine Kindknoten (`{ … }`) |
| **Array** | schreibt **einen Eintrag je Kindknoten** (`[ … ]`); die Namen der Kinder werden nicht verwendet |
| **Wert** | ein Blatt, das einen Wert bekommt — mit **Werttyp** automatisch, Text, Zahl, Ganzzahl oder Wahrheitswert |

Die **Wertzuordnung** steht in denselben Zeilen: Jedes Blatt wird entweder aus einer **Spalte** der Tabelle gefüllt oder aus einem **festen Text** (eine Währung, eine Systemkennung, die gar nicht generiert wird). Objekte und Arrays lassen beides leer.

Die Knöpfe **„Aus Spalten erzeugen“** und **„Struktur leeren“** erzeugen bzw. verwerfen eine flache Struktur mit einem Blatt je Spalte. Ohne festgelegte Struktur wird genau diese flache Form geschrieben — ein Wechsel auf JSON liefert also sofort brauchbare Ausgabe.

## XML

Einstellungen: **Wurzel-** und **Datensatz-Element**, **Einrückung**, `<?xml …?>`-**Deklaration**, Datums-/Zeitstempelformat und Encoding. Der Tab **XML-Struktur** funktioniert wie bei JSON, mit zwei Unterschieden:

![Tab „XML-Struktur“](images/table-editor-xml-struktur.png)

- es gibt zusätzlich die Art **Attribut** — sie hängt als Attribut am übergeordneten Element
- der **Werttyp** entfällt, da XML nur Text kennt

Ein **Array** wird in XML zum **wiederholten Element**, das den Namen des *Arrays* trägt:

```xml
<!-- Array "Reference" mit zwei Kindern -->
<Reference>ORD-000001/NL</Reference>
<Reference>Andrzej Rosenow</Reference>
```

Ist ein Kind selbst ein **Objekt**, wird daraus je Eintrag ein Element mit dem Array-Namen, gefüllt mit den Kindern des Objekts. Die Anzahl der Einträge ergibt sich aus der Anzahl der Kindknoten und ist damit für alle Datensätze gleich.

JSON und XML halten **je eine eigene** Struktur, ein Wechsel zwischen beiden überschreibt also nichts.

## Feste Satzlänge

Schreibt eine Textdatei, in der die Felder **ohne Trennzeichen** nebeneinander stehen — allein Reihenfolge und Breite bestimmen, wo ein Wert beginnt und endet. Einstellungen: **Zeilenende** (LF/CRLF), **Dezimaltrenner**, **Kopfzeile**, „zu lange Werte abschneiden“, Datums-/Zeitstempelformat und Encoding.

![Tab „Satzaufbau“](images/table-editor-satzaufbau.png)

Der Tab **Satzaufbau** hat eine Zeile je Feld:

| Feld | Bedeutung |
| --- | --- |
| **Spalte** | welche Spalte das Feld füllt |
| **Ab** | Startposition (1-basiert) — ergibt sich aus den Breiten davor und wird nur angezeigt |
| **Breite** | die feste Zeichenzahl des Felds |
| **Ausrichtung** | links oder rechts (Beträge und Zähler typischerweise rechts) |
| **Auffüllen** | Leerzeichen oder Null |

Unter dem Grid steht die resultierende **Satzlänge**. Werte, die nicht in ihr Feld passen, werden standardmäßig abgeschnitten (abschaltbar) — andernfalls verschöbe ein zu langer Wert alle folgenden Felder, was ein Fixed-Length-Leser gerade nicht verkraftet. Bei rechtsbündigen Feldern bleiben dabei die *hinteren* Zeichen stehen, damit einer Zahl nicht die niedrigen Stellen fehlen.

## Temporäre Tabelle

Die Datensätze entstehen wie gewohnt — andere Tabellen können sie über Fremdschlüssel referenzieren, Generatoren sie über `ctx.table`/`ctx.related` lesen —, es wird aber **keine Datei** geschrieben.

Das ist der Weg für Wertevorräte und Zwischenstufen: eine Adresstabelle, aus der andere Tabellen ziehen; eine Hilfstabelle, die nur eine Kette verbindet. Im Lauf-Protokoll erscheint sie mit Datensatzanzahl, aber ohne Dateinamen.

## Eigene Dateigeneratoren (`.filegen`)

Reichen die eingebauten Dateitypen nicht — ein CSV hinter einem Block Kopfzeilen, ein Report mit Fußzeile, ein proprietäres Layout —, schreibt ein **Dateigenerator** die Datei komplett selbst. Wo ein `.tdgen` die Werte *einer Spalte* erzeugt, erzeugt ein `.filegen` die *ganze Datei*: Nach dem Generieren bekommt seine `write`-Methode den fertigen DataFrame und gibt den Dateiinhalt zurück.

![Dateigenerator als Notebook](images/filegen-notebook.png)

Eine `.filegen`-Datei öffnet — wie ein `.tdgen` — als **Notebook** mit persistentem Python-Prozess:

- **Kopfzelle** (Markdown): Name und Beschreibung
- **Einstellungen**: `extension` (die geschriebene Dateiendung) und `structure` — `"none"`, `"json"` oder `"xml"`. Bei `json`/`xml` bekommt jede Tabelle, die diesen Generator verwendet, den passenden Struktur-Tab, und `ctx.as_json(df)`/`ctx.as_xml(df)` liefern genau diese Struktur fertig gerendert
- **Testwerte**: eine freie Zelle, die ein kleines `df` für den Testlauf baut
- **`write`**: die eine Pflichtmethode. Rückgabe `str` (mit dem Encoding der Tabelle geschrieben) oder `bytes` (unverändert geschrieben — so kommt z. B. eine Excel-Mappe heraus)

### Das `ctx`-Objekt im Dateigenerator

Die eingebauten Schreiber stehen als fertige Renderings bereit, damit ein Generator, der die Datensätze nur *umhüllt*, sie nicht nachbauen muss:

| Zugriff | Liefert |
| --- | --- |
| `ctx.as_csv(df)` | die Datensätze als CSV mit den Einstellungen der Tabelle |
| `ctx.as_json(df)` / `ctx.as_xml(df)` | gerendert gemäß der Zielstruktur der Tabelle |
| `ctx.as_fixed(df)` / `ctx.as_excel(df)` | feste Satzlänge bzw. Excel-Mappe (`bytes`) |
| `ctx.label`, `ctx.schema`, `ctx.table_name` | Bezeichner der laufenden Tabelle |
| `ctx.records`, `ctx.columns`, `ctx.file_name`, `ctx.now` | Auskunft über den Erzeugungsvorgang |
| `ctx.pd` / `ctx.np` | pandas / numpy |
| `ctx.log(...)` | schreibt ins Lauf-Protokoll |

In der Ausgabe-Karte der Tabelle erscheinen alle Dateigeneratoren des Workspace unter **„Eigene Dateigeneratoren“**.

## Datei-Vorschau

Der **Play-Knopf in der Editor-Titelleiste** (Befehl **„Datenschmiede: Datei-Vorschau“**, <kbd>Strg</kbd>+<kbd>F5</kbd>) erzeugt 20 Datensätze inklusive aller referenzierten Tabellen und öffnet die **fertige Datei** als **neuen, ungespeicherten Editor** — für jeden Dateityp, auch für einen eigenen Dateigenerator. Geschrieben wird dabei nichts.

![Datei-Vorschau als ungespeicherter Editor](images/table-editor-datei-vorschau.png)

Damit lässt sich das Ergebnis lesen, durchsuchen und kopieren wie jede andere Datei — die beste Kontrolle dafür, ob bei fester Satzlänge die Spalten wirklich untereinander stehen oder ob die XML-Verschachtelung stimmt. Die Vorschau braucht **kein Projekt**: Sie nutzt die in VS Code aktive Python-Umgebung.

Daneben gibt es im Spalten-Tab den **Vorschau-Knopf**, der die reinen **Werte** als Tabelle im Dialog zeigt — siehe [Benutzerhandbuch](Benutzerhandbuch#vorschau-20-datensätze-auf-knopfdruck).
