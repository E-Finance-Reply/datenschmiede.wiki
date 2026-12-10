Jede Tabelle bestimmt selbst, **wie** und **wohin** sie geschrieben wird. Der Dateityp steht in der Karte **Ausgabe** im Übersicht-Tab des Table Editors; je nach Auswahl erscheinen dort andere Einstellungen — und bei JSON, XML und fester Satzlänge zusätzlich ein eigener Tab für den Aufbau der Datei. Dieselbe Karte hat der Editor einer [Mengenoperation](Funktionale-Dokumentation#mengenoperationen-tdset): Ihr Ergebnis wird mit denselben Dateitypen und Einstellungen geschrieben wie eine Tabelle.

![Karten „Dateiname“ und „Dateityp“ im Übersicht-Tab](images/table-editor-uebersicht.png)

| Dateityp | Endung | Eigener Tab | Kurz |
| --- | --- | --- | --- |
| [CSV](#csv) | `.csv` | — | Trennzeichen, Quoting, Formate, Zeilenende, leere Werte, Wahrheitswerte, Encoding |
| [Excel](#excel-xlsx) | `.xlsx` | — | Blattname, Startzelle, Fixieren, Autofilter |
| [JSON](#json) | `.json` | JSON-Struktur | verschachtelte Zielstruktur, Kind-Datensätze, JSON Lines |
| [XML](#xml) | `.xml` | XML-Struktur | Elemente, Attribute, Wiederholungen, Kind-Datensätze |
| [Feste Satzlänge](#feste-satzlänge) | `.txt` | Satzaufbau | Position, Breite, Ausrichtung, Füllzeichen |
| [SQL](#sql-skript) | `.sql` | — | `INSERT`, auf Wunsch `CREATE TABLE`, fünf Datenbanken, Ladeskript |
| [Parquet](#parquet) | `.parquet` | — | jede Spalte in ihrem Datentyp, Kompression, exakte Dezimalzahlen |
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

Bleibt das Feld leer, gilt `schema_tabelle`. Die Endung neben dem Feld folgt automatisch dem Dateityp. Datum und Uhrzeit sind immer die des echten Laufs, auch wenn das Projekt einen Stichtag hat.

## Leere Werte

Hat eine Spalte einen Anteil leerer Werte (**Leer %** im Spalten-Grid), schreibt jeder Dateityp den leeren Wert auf seine Weise:

| Dateityp | Ein leerer Wert (NULL) steht als |
| --- | --- |
| CSV | der eingestellte Text für leere Werte (ohne Angabe nichts) — immer ohne Anführungszeichen |
| Excel | leere Zelle |
| JSON | `null`, oder die Eigenschaft fehlt ganz |
| XML | leeres Element, kein Element oder `xsi:nil="true"` |
| Feste Satzlänge | ein Feld nur aus Füllzeichen |
| SQL | `NULL` |
| Parquet | Nullwert der Spalte |

Ganzzahlen und Wahrheitswerte bleiben neben leeren Werten, was sie sind (`1`, nicht `1.0`).

## CSV

Der Standard. Einstellungen: **Spaltentrenner**, „Jeden Wert in doppelte Anführungszeichen setzen“, **Dezimaltrenner**, **Datums-** und **Zeitstempelformat** (Python-`strftime`), **Kopfzeile**, **Encoding** und:

- **Zeilenende**: LF, CRLF oder „Wie das System“ — das gilt, solange nichts gewählt ist, und heißt: unter Windows CRLF, sonst LF
- **Text für leere Werte (NULL)**: etwa `NULL` oder `\N`; ohne Angabe steht nichts. Ein leerer Wert steht immer **ohne Anführungszeichen** — auch wenn jeder Wert welche bekommt —, damit er sich von einem leeren Text `""` unterscheidet
- **Wahrheitswerte**: `True / False`, `true / false`, `TRUE / FALSE`, `1 / 0`, `Y / N`, `J / N` oder über „Andere…“ zwei eigene Texte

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

Einstellungen: **Wurzel-Eigenschaft** (leer = reines Array), **Einrückung**, **JSON Lines** (ein Datensatz je Zeile, ohne umgebendes Array), **Nicht-ASCII maskieren**, „Eigenschaften ohne Wert weglassen, statt null zu schreiben“, Datums-/Zeitstempelformat und Encoding.

![Tab „JSON-Struktur“](images/table-editor-json-struktur.png)

Der Tab zeigt die Zielstruktur **eines** Datensatzes als eingerückten Baum — Aufbau *und* Wertzuordnung in einem Grid, denn beides gehört zum selben Knoten. Je Zeile: links Name, Art und Werttyp, rechts — nur bei Blättern — woraus der Wert kommt.

| Art | Bedeutung |
| --- | --- |
| **Objekt** | verschachtelt seine Kindknoten (`{ … }`) |
| **Array** | schreibt **einen Eintrag je Kindknoten** (`[ … ]`); die Namen der Kinder werden nicht verwendet |
| **Wert** | ein Blatt, das einen Wert bekommt — mit **Werttyp** automatisch, Text, Zahl, Ganzzahl oder Wahrheitswert |
| **Kind-Datensätze** | verschachtelt die Datensätze einer **anderen Tabelle**, die per Fremdschlüssel auf diese zeigen — siehe [Kind-Datensätze verschachteln](#kind-datensätze-verschachteln) |

Die **Wertzuordnung** steht in denselben Zeilen: Jedes Blatt wird entweder aus einer **Spalte** der Tabelle gefüllt oder aus einem **festen Text** (eine Währung, eine Systemkennung, die gar nicht generiert wird). Objekte und Arrays lassen beides leer.

Die Knöpfe **„Aus Spalten erzeugen“** und **„Struktur leeren“** erzeugen bzw. verwerfen eine flache Struktur mit einem Blatt je Spalte. Ohne festgelegte Struktur wird genau diese flache Form geschrieben — ein Wechsel auf JSON liefert also sofort brauchbare Ausgabe.

## XML

Einstellungen: **Wurzel-** und **Datensatz-Element**, **Einrückung**, `<?xml …?>`-**Deklaration**, Datums-/Zeitstempelformat, Encoding und **Leere Werte (NULL)**: „Leeres Element“, „Element weglassen“ oder `xsi:nil="true"`. Der Tab **XML-Struktur** funktioniert wie bei JSON, mit zwei Unterschieden:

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

## Kind-Datensätze verschachteln

Eine Bestellung mit ihren Positionen, ein Kunde mit seinen Adressen: In JSON und XML stehen abhängige Datensätze meist **in** ihrem Elternsatz und nicht in einer Datei daneben. Dafür gibt es die Knotenart **Kind-Datensätze**. In den beiden Spalten der Wertzuordnung stehen bei ihr

- die **Tabelle**, deren Datensätze verschachtelt werden — zur Auswahl stehen genau die Tabellen, die einen Fremdschlüssel auf diese haben —, und
- die **Fremdschlüssel-Spalte**, über die ihre Datensätze hierher gehören.

![Kind-Datensätze in der Struktur der Bestellungen](images/table-editor-kind-datensaetze.png)

Die Knoten **unter** dem Kind-Datensätze-Knoten beschreiben *einen* Kind-Datensatz; ihre Blätter werden aus den Spalten der **Kindtabelle** gefüllt. Ohne solche Knoten wird je geschriebener Spalte der Kindtabelle ein Wert geschrieben. Kind-Datensätze lassen sich weiter verschachteln (die Pakete einer Position in der Position in der Bestellung).

```json
{
  "bestell_nr": "B-2026-00000001",
  "positionen": [
    { "pos": 1, "artikel_nr": "A-001303", "menge": 6 },
    { "pos": 2, "artikel_nr": "A-001373", "menge": 8 }
  ]
}
```

- JSON schreibt je Kind-Datensatz ein Objekt in eine Liste (ohne Kinder die leere Liste `[]`), XML je Kind-Datensatz ein Element mit dem Namen des Knotens.
- Die Kindtabelle wird wie gewohnt erzeugt und schreibt außerdem ihre eigene Datei — wer die nicht braucht, stellt sie auf den Dateityp **temporäre Tabelle**.
- Datums- und Zeitwerte der Kind-Datensätze werden so formatiert wie die der Datei, in der sie stehen.
- Kinder entstehen nach ihren Eltern. Die Datei der Elterntabelle wird deshalb erst geschrieben, **sobald alle verschachtelten Tabellen erzeugt sind**; das Protokoll des Laufs sagt das dazu.
- Ein Projekt, das die Elterntabelle enthält, nimmt die verschachtelten Tabellen automatisch mit (im Tab **Tabellen** gesperrt, wie bei Fremdschlüsseln).
- Auch eigene **Dateigeneratoren mit Zielstruktur** bekommen die Kind-Datensätze über `ctx.as_json(df)` bzw. `ctx.as_xml(df)`.

Im Beispiel zeigt das die Tabelle `shop.sales.bestellungen`: Jede Bestellung enthält ihre Positionen und ihre Lieferung.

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

## SQL-Skript

Der Dateityp **SQL** schreibt je Tabelle ein Skript mit `INSERT`-Anweisungen, auf Wunsch davor `CREATE TABLE`. Die Werte stehen typgerecht im Skript, leere als `NULL`.

| Einstellung | Bedeutung |
| --- | --- |
| **Datenbank** | „Standard-SQL (neutral)“, **BigQuery**, **PostgreSQL**, **SQL Server** oder **MySQL / MariaDB** — bestimmt, wie Namen und Texte gequotet, Wahrheits- und Datumswerte geschrieben und die Datentypen genannt werden |
| **Tabelle** | „Nur füllen (INSERT)“, „Anlegen, dann füllen (CREATE TABLE)“ oder „Löschen, anlegen, dann füllen“ |
| **Tabellenname im Skript** | Vorlage mit denselben `{…}`-Variablen wie der Dateiname; Punkte trennen Schema und Tabelle, z. B. `staging.{table}`. Leer gilt Schema und Name dieser Tabelle |
| **Datensätze je INSERT** | leer: 1 bei Standard-SQL, 500 bei BigQuery, sonst 1000; SQL Server nimmt höchstens 1000 |
| Primärschlüssel und Eindeutigkeit als Constraints | schreibt Primärschlüssel und eindeutige Spalten in `CREATE TABLE`; Fremdschlüssel stehen im Ladeskript |
| Transaktion | fasst die `INSERT`-Anweisungen in eine Transaktion |
| **Zeilenende**, **Encoding** | wie bei den Textformaten |

**Ladeskript**: Sobald ein Lauf mindestens eine Tabelle als SQL geschrieben hat, entsteht im Ausgabeordner zusätzlich `load_order.sql` (bei mehreren Datenbanken eines je Datenbank, etwa `load_order_postgres.sql`). Es nennt die Reihenfolge, in der die SQL-Dateien geladen werden — Eltern zuerst, wo die Datenbank es kennt als Einbindung (`\i` bei PostgreSQL, `SOURCE` bei MySQL/MariaDB, `:r` bei SQL Server) —, und fügt danach die **Fremdschlüssel** hinzu. Die Tabellen-Skripte selbst enthalten keine: So lassen sie sich in beliebiger Reihenfolge laden, und eine Tabelle darf sogar auf sich selbst verweisen. Ein Fremdschlüssel entsteht nur zwischen Tabellen, deren Skripte beide die Tabelle anlegen („Anlegen, dann füllen“ oder „Löschen, anlegen, dann füllen“) und ihre Schlüssel als Constraints schreiben, und nur auf eine Spalte, die Primärschlüssel oder eindeutig ist; alles andere steht als Kommentar im Skript, damit nichts stillschweigend fehlt.

Im Beispiel schreibt `shop.export.artikelstamm` ein Skript für BigQuery: Es löscht die Tabelle und legt sie mit Primärschlüssel neu an, danach folgen die `INSERT`-Anweisungen in Blöcken. Die Datei-Vorschau öffnet ein SQL-Skript mit SQL-Hervorhebung.

## Parquet

Schreibt jede Spalte in ihrem **Datentyp** — ein Datum als Datum, eine Ganzzahl als Ganzzahl, leere Werte als leer. Braucht das Python-Paket **`pyarrow`**, das erst beim Schreiben geladen wird.

- **Kompression**: Snappy, Zstandard, Gzip oder keine
- **Auflösung der Zeitstempel**: Mikrosekunden, Millisekunden oder Nanosekunden
- **Nachkommastellen von decimal-Spalten**: Mit einer Zahl (0 bis 38) werden `decimal`-Spalten als exakte Dezimalzahlen mit so vielen Stellen geschrieben (wie eine `NUMERIC`-Spalte sie lädt), leer als Gleitkommazahlen

Als Binärdatei entfällt Parquet in der Datei-Vorschau; die Werte-Vorschau des Spalten-Tabs zeigt die Werte. Im Beispiel schreibt `shop.export.messwerte` eine Parquet-Datei mit Zstandard-Kompression und exakten Dezimalzahlen.

## Temporäre Tabelle

Die Datensätze entstehen wie gewohnt — andere Tabellen können sie über Fremdschlüssel referenzieren, Generatoren sie über `ctx.table`/`ctx.related` lesen, Zielstrukturen sie als Kind-Datensätze verschachteln —, es wird aber **keine Datei** geschrieben.

Das ist der Weg für Wertevorräte und Zwischenstufen: eine Adresstabelle, aus der andere Tabellen ziehen; eine Hilfstabelle, die nur eine Kette verbindet. Im Lauf-Protokoll erscheint sie mit Datensatzanzahl, aber ohne Dateinamen.

## Eigene Dateigeneratoren (`.filegen`)

Reichen die eingebauten Dateitypen nicht — ein CSV hinter einem Block Kopfzeilen, ein Report mit Fußzeile, ein proprietäres Layout —, schreibt ein **Dateigenerator** die Datei komplett selbst. Wo ein `.tdgen` die Werte *einer Spalte* erzeugt, erzeugt ein `.filegen` die *ganze Datei*: Nach dem Generieren bekommt seine `write`-Methode den fertigen DataFrame und gibt den Dateiinhalt zurück.

![Dateigenerator als Notebook](images/filegen-notebook.png)

Eine `.filegen`-Datei öffnet — wie ein `.tdgen` — als **Notebook** mit persistentem Python-Prozess:

- **Kopfzelle** (Markdown): Name und Beschreibung
- **Einstellungen**: `extension` (die geschriebene Dateiendung) und `structure` — `"none"`, `"json"` oder `"xml"`. Bei `json`/`xml` bekommt jede Tabelle, die diesen Generator verwendet, den passenden Struktur-Tab, und `ctx.as_json(df)`/`ctx.as_xml(df)` liefern genau diese Struktur fertig gerendert
- **`parameters()`-Zelle**: die Parameter des Dateigenerators, beschrieben wie die eines `.tdgen` (siehe [Parameterdefinition](Generatoren#parameterdefinition)). Ihre Werte setzt jede Tabelle für sich, im Code kommen sie als `ctx.params` an
- **Testwerte**: eine freie Zelle, die ein kleines `df` für den Testlauf baut — und, wo der Generator Parameter hat, deren Testwerte als `params = {…}`
- **`write`**: die eine Pflichtmethode. Rückgabe `str` (mit dem Encoding der Tabelle geschrieben) oder `bytes` (unverändert geschrieben — so kommt z. B. eine Excel-Mappe heraus)

Im Notebook ruft das Ausführen der `write`-Zelle die Methode mit dem `df` der Testwerte-Zelle auf und zeigt das Ergebnis darunter — gerendert wie im echten Lauf, mit den Standardeinstellungen einer Tabelle.

### Das `ctx`-Objekt im Dateigenerator

Die eingebauten Schreiber stehen als fertige Renderings bereit, damit ein Generator, der die Datensätze nur *umhüllt*, sie nicht nachbauen muss:

| Zugriff | Liefert |
| --- | --- |
| `ctx.as_csv(df)` | die Datensätze als CSV mit den Einstellungen der Tabelle; einzelne lassen sich überschreiben (`delimiter`, `include_header`, `decimal`, `quote_all`, `line_ending`, `null_token`, `bool_true`, `bool_false`) |
| `ctx.as_json(df)` / `ctx.as_xml(df)` | gerendert gemäß der Zielstruktur der Tabelle, samt Kind-Datensätzen |
| `ctx.as_fixed(df)` / `ctx.as_excel(df)` | feste Satzlänge bzw. Excel-Mappe (`bytes`) |
| `ctx.as_sql()` / `ctx.as_parquet()` | SQL-Skript (`str`) bzw. Parquet-Datei (`bytes`) mit den Einstellungen der Tabelle — einzelne lassen sich überschreiben, etwa `ctx.as_sql(dialect="postgres")` |
| `ctx.params` | die Werte, die die Tabelle für die Parameter gesetzt hat — ein Dict mit dem Text je Parametername, `""` für einen leer gelassenen |
| `ctx.lookup("liste", "spalte")` / `ctx.table("label", "spalte")` | die Werte einer Nachschlageliste bzw. die erzeugten Werte einer anderen Tabelle — für Parameter, die auf etwas verweisen |
| `ctx.label`, `ctx.schema`, `ctx.table_name` | Bezeichner der laufenden Tabelle |
| `ctx.records`, `ctx.columns`, `ctx.file_name`, `ctx.now` | Auskunft über den Erzeugungsvorgang |
| `ctx.pd` / `ctx.np` | pandas / numpy |
| `ctx.log(...)` | schreibt ins Lauf-Protokoll |

`ctx.as_sql()` und `ctx.as_parquet()` arbeiten ohne Argument auf den Datensätzen in ihren **Datentypen** — das `df` der `write`-Methode enthält Datumswerte bereits als formatierten Text. Ein eigenes `df` lässt sich trotzdem übergeben.

Die Parameter gelten für die ganze Datei; ein `{spalte}` in einem Wert ist hier deshalb einfacher Text und kein Verweis auf eine Spalte. Eine Tabelle, die über einen Parameter vom Typ `table` genannt ist, gehört zum Lauf: Das Projekt nimmt sie automatisch auf, und die Datei wird erst geschrieben, wenn es sie gibt — gleich, welche der beiden zuerst erzeugt wird.

In der Karte **„Dateityp“** der Tabelle erscheinen alle Dateigeneratoren des Workspace unter **„Eigene Dateigeneratoren“**. Hat der gewählte Generator Parameter, stehen sie direkt darunter — mit denselben Eingabefeldern wie im Parameter-Dialog einer Spalte (Auswahllisten für Tabellen, Nachschlagelisten und Spalten, Datumsfelder, feste Wertelisten) und denselben Prüfungen: Ein fehlender Pflichtwert, eine Zahl, die keine ist, oder ein Verweis auf etwas, das es nicht mehr gibt, steht als Hinweis an der Karte und in der Problems-Ansicht. Ein Parameter vom Typ `own_column` bietet die Spalten an, die in die Datei geschrieben werden. Die Werte stehen in der `.td`-Datei als Block `[output.params]`; Umbenennen und „Verwendungen“ folgen ihnen wie den Parametern einer Spalte.

![Karte „Dateityp“ mit den Parametern eines eigenen Dateigenerators](images/table-editor-dateigenerator-parameter.png)

Beispiele unter [`samples/filegen/`](https://github.com/E-Finance-Reply/datenschmiede/tree/main/samples/filegen): `csv_mit_kopfblock` (CSV hinter einem Kopfblock; Kennung und Zeile der Kopfzeile sind Parameter, die `partnerexport` setzt) und `json_umschlag` (JSON-Struktur der Tabelle in einem Umschlag mit Metadaten).

## Datei-Vorschau

Der **Play-Knopf in der Editor-Titelleiste** (Befehl **„Datenschmiede: Datei-Vorschau“**, <kbd>Strg</kbd>+<kbd>F5</kbd>) erzeugt 20 Datensätze inklusive aller referenzierten Tabellen und öffnet die **fertige Datei** als **schreibgeschützten Vorschau-Editor** — für jeden Dateityp, auch CSV und einen eigenen Dateigenerator; ein SQL-Skript öffnet mit SQL-Hervorhebung. Geschrieben wird dabei nichts, und beim Schließen fragt nichts nach dem Speichern. Excel und Parquet entfallen hier, ebenso ein Dateigenerator, der `bytes` liefert: Eine Binärdatei lässt sich nicht als Text anzeigen. Eine temporäre Tabelle schreibt keine Datei und hat deshalb keine Vorschau.

![Datei-Vorschau als schreibgeschützter Editor](images/table-editor-datei-vorschau.png)

Damit lässt sich das Ergebnis lesen, durchsuchen und kopieren wie jede andere Datei — die beste Kontrolle dafür, ob bei fester Satzlänge die Spalten wirklich untereinander stehen oder ob die XML-Verschachtelung stimmt. Die Vorschau braucht **kein Projekt**: Sie nutzt die in VS Code aktive Python-Umgebung. Aus der Befehlspalette heraus nimmt der Befehl den Table Editor im Vordergrund oder fragt, welche `.td` des Workspace gemeint ist. Für eine Mengenoperation zeigt dieselbe Vorschau die Datei ihres Ergebnisses, berechnet aus je 20 Datensätzen ihrer Tabellen.

Daneben gibt es im Spalten-Tab den **Vorschau-Knopf**, der die reinen **Werte** als Tabelle im Dialog zeigt — siehe [Benutzerhandbuch](Benutzerhandbuch#vorschau-20-datensätze-auf-knopfdruck).
