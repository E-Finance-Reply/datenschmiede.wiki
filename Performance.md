Wie schnell ist ein großer Lauf, wie viel Speicher braucht er — und **wie lange dauert eine bestimmte Datenmenge**? Diese Seite misst es an einem bewusst unangenehmen Projekt (**200 Tabellen, 6.000 Spalten, 7,4 Mio. Datensätze**) und leitet daraus ein Rechenmodell ab, mit dem sich ein eigener Lauf vorab abschätzen lässt.

Wer nur die Abschätzung braucht: → [Wie lange dauert es?](#wie-lange-dauert-es)

## Der Testaufbau

Das Testprojekt wird von einem Skript mit festem Zufallsstartwert erzeugt und ist damit reproduzierbar.

| Kennzahl | Wert |
| --- | --- |
| Tabellen | 200 |
| Spalten je Tabelle | 30 (6.000 insgesamt) |
| Fremdschlüsselebenen | 8 |
| Fremdschlüsselspalten | 527 |
| Tabellenübergreifende Generator-Bezüge (`ctx.table`) | 53 |
| Zeilengenaue Joins (`ctx.related`) | 176 |
| Nachschlagelisten | 5 |
| Eigene Generatoren (`.tdgen`) | 4 (aus `samples/generators/`) |
| Datensätze | 7.384.528 |
| Erzeugte Einzelwerte | 221.535.840 |
| Ausgabe | CSV, eine Datei je Tabelle, zusammen 2,9 GB |

![ER-Diagramm des Lastprojekts mit 200 Tabellen](images/perf-diagramm.png)

*Das ER-Diagramm des Projekt-Editors bei 200 Tabellen — die Kästen tragen die berechnete Datensatzanzahl, die Kanten sind die 527 Fremdschlüssel.*

**Die Verflechtung**: Ebene 0 sind 24 primäre Tabellen mit fester Datensatzanzahl. Jede Tabelle einer höheren Ebene hat eine **treibende** FK-Spalte auf die Ebene darunter (Kardinalität meist `1`, teils `1..2`/`1..3`) und **ein bis drei weitere** FK-Spalten auf beliebige frühere Tabellen. Dazu kommen 53 Spalten, die über `ctx.table` aus einer anderen Tabelle ziehen, und in fast jeder Tabelle eine Spalte, die über `ctx.related` einen zeilengenauen Join auf die Elterntabelle macht. Kurz: Es wird ständig auf schon fertige Tabellen zurückgegriffen — genau der Fall, der den Zwischenspeicher belastet.

**Die 30 Spalten** je Tabelle decken jeden Generator-Typ ab:

| Anzahl | Art |
| --- | --- |
| 1 | Primärschlüssel (UUID, Standard je Datentyp) |
| 2–4 | Fremdschlüssel |
| 6 | Nachschlageliste (zeilenkonsistent aus 5 Listen) |
| 3 | Faker (`first_name`, `last_name`, `name`) |
| 2 | Kombinieren (`{vorname}.{nachname}@example.com`) |
| 7 | Random Int / Random Float |
| 2 | **Parameter-Vorlage `{spalte}`** — Faker-Locale je Datensatz, Obergrenze je Datensatz |
| 3 | eigene Generatoren (`laufende_nummer`, `elternwert`, `wertklasse`) |
| 1 | eigener Generator mit `ctx.table` (ab Ebene 1) |
| 5 | Standard je Datentyp (Datum, Zeitstempel, Wahrheitswert, Text, Zähler) |

### Messumgebung

| | |
| --- | --- |
| CPU | Intel Core Ultra 7 165U (12 Kerne / 14 Threads) |
| RAM | 64 GB |
| Datenträger | NVMe-SSD |
| Betriebssystem | Windows 11 Pro (Build 26200) |
| Python | 3.13.15 |
| Bibliotheken | pandas 2.3.3, numpy 2.3.5, faker 40.15.0, duckdb 1.5.2 |

### Wie gemessen wurde

Gemessen wird **der Prozess, den die Extension startet**: `python/generate.py` mit genau dem Plan-JSON, das der Extension-Host aus Projekt, Tabellen, Listen und Generatoren baut. Die Zeit je Tabelle kommt aus dem Ereignisprotokoll, das auch die Fortschrittsanzeige speist; der Speicherwert ist der **Peak Working Set** des Python-Prozesses — er ist monoton, eine Abtastung kann das Maximum also nicht verpassen.

Nicht enthalten ist die Zeit des Extension-Hosts fürs Planbauen; sie liegt bei diesem Projekt bei rund einer Sekunde und fällt einmal an.

Alle Zeitangaben gelten für **einen Kern**: Der Läufer ist ein einzelner Python-Prozess, der Tabellen nacheinander erzeugt. Er profitiert von den vektorisierten numpy/pandas-Operationen, aber nicht von mehr Kernen.

## Ergebnisse

| | Mit `duckdb` | Ohne `duckdb` |
| --- | ---: | ---: |
| Laufzeit | **776,6 s** (12:57 min) | **452,1 s** (7:32 min) |
| Spitzenspeicher | **967 MB** | **3.490 MB** |
| Datensätze je Sekunde | 9.509 | 16.328 |
| Einzelwerte je Sekunde | 285.271 | 489.855 |

Beide Läufe erzeugen dieselben 200 Tabellen und dieselben 2,9 GB Ausgabe (die Datensatzzahl schwankt um 0,04 %, weil Kardinalitätsbereiche wie `1..3` ohne Seed im Projekt je Lauf neu gewürfelt werden).

Die wichtigste Beobachtung: **99,7 % der Laufzeit steckt in der Erzeugung der Tabellen selbst** — die Einzelzeiten summieren sich auf 774,5 s von 776,6 s. Sortierung, Planauswertung und Protokoll fallen nicht ins Gewicht.

Die Verteilung über die Tabellen:

| | Datensätze | Zeit |
| --- | ---: | ---: |
| kleinste Tabelle | 18.000 | 1,4 s |
| Median | 27.035 | 2,7 s |
| größte Tabelle | 216.654 | 14,9 s |

## Wie lange dauert es?

Die Laufzeit hängt an drei Dingen: **wie viele Werte** erzeugt werden (Datensätze × Spalten), **womit** sie erzeugt werden (der Generator je Spalte) und **wohin** sie geschrieben werden. Die folgenden Bausteine sind einzeln gemessen — je 20 gleichartige Spalten über 200.000 Datensätze, Ausgabetyp *temporäre Tabelle*, sodass nur die Erzeugung zählt.

### Kosten je Generator

| Generator | µs je Wert | Werte je Sekunde |
| --- | ---: | ---: |
| Random Int | 0,08 | 12.900.000 |
| Standard `integer` (laufende Nummer) | 0,08 | 12.500.000 |
| Standard `date` / Random Float | 0,15 | 6.600.000 |
| Nachschlageliste | 0,28 | 3.600.000 |
| `ctx.related` (zeilengenauer Join) | 0,68 | 1.500.000 |
| Kombinieren | 0,94 | 1.100.000 |
| Fremdschlüssel (Ziehung) | 1,19 | 840.000 |
| Eigener Generator, vektorisiert | 1,31 | 760.000 |
| Standard `uuid` | 1,59 | 630.000 |
| **Faker** | **10,90** | **92.000** |

**Faker ist mit weitem Abstand der teuerste Generator** — rund 140-mal so teuer wie eine Zufallszahl, weil er als einziger je Datensatz einen Python-Aufruf macht statt vektorisiert zu arbeiten. Drei Faker-Spalten kosten mehr als die restlichen 27 Spalten zusammen.

### Kosten je Ausgabeformat

Dieselben 100.000 Datensätze mit 30 Spalten (3 Mio. Werte), einmal in jedem der folgenden Formate — SQL-Skript und Parquet sind in dieser Messung nicht enthalten. *Nur erzeugen* ist der Dateityp **temporäre Tabelle**, der nichts schreibt — die Differenz dazu ist die reine Schreibzeit.

| Dateityp | Gesamt | davon Schreiben | µs je Wert | Dateigröße |
| --- | ---: | ---: | ---: | ---: |
| Nur erzeugen (temporär) | 4,3 s | — | — | — |
| Feste Satzlänge | 8,9 s | 4,6 s | 1,53 | 58 MB |
| CSV | 9,5 s | 5,2 s | 1,73 | 26 MB |
| JSON | 9,5 s | 5,2 s | 1,73 | 77 MB |
| XML | 13,6 s | 9,4 s | 3,12 | 86 MB |
| Excel (XLSX) | 47,0 s | 42,7 s | 14,20 | 23 MB |

Bei einer typischen Spaltenmischung ist das **Schreiben ähnlich teuer wie das Erzeugen** — bei schlanken Zahlenspalten sogar deutlich teurer. Excel ist der Ausreißer: `openpyxl` baut jede Zelle als Objekt auf und kostet rund das Achtfache von CSV.

### Die Formel

```
Laufzeit ≈ 1,5 s                          Prozessstart
         + 0,1 s × Tabellen               Planauswertung, Zwischenspeicher, Dateien
         + Datensätze × Σ(Spaltenkosten)  Erzeugen (Tabelle oben)
         + Werte × Schreibkosten          Schreiben (Tabelle oben)
```

**Beispielrechnung** für das Testprojekt: 200 Tabellen, 7,38 Mio. Datensätze, 30 Spalten, CSV.

| Posten | Rechnung | Zeit |
| --- | --- | ---: |
| Grundkosten | 1,5 s + 200 × 0,1 s | 22 s |
| Erzeugen | 7,38 Mio. × 45,8 µs je Datensatz | 338 s |
| Schreiben | 221,5 Mio. Werte × 1,73 µs | 383 s |
| **Summe** | | **743 s** |
| **Gemessen (ohne `duckdb`)** | | **452 s** |
| **Gemessen (mit `duckdb`)** | | **777 s** |

Die Rechnung trifft die Größenordnung, aber nicht mehr: Sie kennt weder den Rückleseaufschlag des Zwischenspeichers noch die Tatsache, dass Faker je nach Provider unterschiedlich teuer ist (`word` ist ein Vielfaches billiger als `name`) und kurze Zahlenfelder schneller geschrieben werden als der gemittelte Wert. Als grobe Hausnummer mit **±40 %** ist sie brauchbar; wer es genauer braucht, nimmt die gemessenen **Profile** oder rechnet einen kleinen Probelauf hoch.

### Gemessene Profile

Je 30 Spalten, Ausgabe CSV. Die Angabe ist der **Grenzaufwand** je Datensatz, also ohne die einmaligen Grundkosten:

| Profil | Spaltenmischung | µs je Datensatz | Datensätze/s |
| --- | --- | ---: | ---: |
| **Schlank** | Zahlen, Datum, Nachschlagelisten — kein Faker, keine UUID | 42 | 23.600 |
| **Gemischt** | wie das Testprojekt: 3 Faker von 30 Spalten | 102 | 9.800 |
| **Faker-lastig** | 10 Faker von 30 Spalten | 123 | 8.100 |

*Schlank* und *Faker-lastig* sind an einer einzelnen Tabelle mit 200.000 Datensätzen gemessen, *Gemischt* am vollen 200-Tabellen-Lauf **mit** `duckdb` — es enthält damit den Rückleseaufschlag des Zwischenspeichers. Ohne das Paket liegt dasselbe Projekt bei **58 µs je Datensatz** (17.200 Datensätze/s).

### Hochrechnung

Daraus ergeben sich die folgenden Erwartungswerte — 30 Spalten je Datensatz, Ausgabe CSV, inklusive 22 s Grundkosten für 200 Tabellen:

| Datensätze | Werte | Schlank | Gemischt | Faker-lastig |
| ---: | ---: | ---: | ---: | ---: |
| 100.000 | 3 Mio. | 26 s | 32 s | 34 s |
| 500.000 | 15 Mio. | 43 s | 73 s | 84 s |
| 1 Mio. | 30 Mio. | 1:04 min | 2:04 min | 2:25 min |
| 5 Mio. | 150 Mio. | 3:52 min | 8:52 min | 10:37 min |
| **7,4 Mio.** | **222 Mio.** | **5:33 min** | **12:57 min** *(gemessen)* | **15:32 min** |
| 10 Mio. | 300 Mio. | 7:22 min | 17:22 min | 20:52 min |
| 25 Mio. | 750 Mio. | 17:52 min | 42:52 min | 51:37 min |
| 50 Mio. | 1,5 Mrd. | 35:22 min | 1:25 h | 1:43 h |
| 100 Mio. | 3 Mrd. | 1:10 h | 2:50 h | 3:25 h |

**So passt man die Zahlen an:**

- **Andere Spaltenzahl** — die Laufzeit skaliert mit Datensätzen × Spalten. 60 statt 30 Spalten ⇒ etwa doppelt so lange
- **Anderes Format** — XML rund 1,4-mal, Excel rund 3-mal so lange wie CSV (bei 30 Spalten und gemischtem Profil); *temporäre Tabelle* spart die Schreibzeit komplett
- **Ohne `duckdb`** — bei stark verflochtenen Modellen bis zu 40 % schneller, dafür ein Vielfaches an Speicher
- **Faker vermeiden** — jede Faker-Spalte weniger spart rund 11 µs je Datensatz, also 11 Sekunden je Million Datensätze

Der Zusammenhang ist **linear**: Ein Probelauf mit einem Zehntel der Datensätze dauert (abzüglich der Grundkosten) ein Zehntel der Zeit. Das ist die zuverlässigste Abschätzung — die Konfiguration einmal klein laufen lassen und hochrechnen.

## Speicherbedarf und DuckDB

Nur die Tabelle, die gerade erzeugt wird, liegt vollständig im Arbeitsspeicher; alles Fertige wandert in den **Zwischenspeicher** und wird spaltenweise zurückgelesen, wenn eine spätere Tabelle es braucht. Welcher Zwischenspeicher verwendet wird, entscheidet allein, ob das Python-Paket `duckdb` installiert ist.

| | Mit `duckdb` | Ohne `duckdb` |
| --- | ---: | ---: |
| Spitzenspeicher | 967 MB | 3.490 MB |
| Laufzeit | 776,6 s | 452,1 s |

**DuckDB tauscht Zeit gegen Speicher** — bei diesem Projekt Faktor **3,6 weniger Speicher** für **72 % mehr Laufzeit**. Der Aufschlag entsteht nicht beim Schreiben, sondern beim **Zurücklesen**: Dieses Projekt greift über 750-mal auf bereits fertige Tabellen zu (527 FK-Spalten, 53 `ctx.table`, 176 `ctx.related`). Jeder Zugriff ist mit DuckDB eine Abfrage samt Materialisierung, im Arbeitsspeicher dagegen ein Wörterbuch-Zugriff.

Daraus folgt eine einfache Regel:

- **Viel RAM, mäßig verflochtenes Modell** → ohne `duckdb` ist der Lauf schneller
- **Wenig RAM oder sehr große Einzeltabellen** → `duckdb` hält den Bedarf klein und verhindert, dass der Lauf am Speicher scheitert
- Je **stärker verflochten** das Modell, desto teurer wird DuckDB — die Zahl der Rückgriffe ist der Treiber, nicht die Datenmenge

Im Ausgabekanal „Datenschmiede“ steht zu Beginn jedes Laufs, welcher Zwischenspeicher verwendet wird (`Storing generated tables via duckdb` bzw. `memory`).

Der Spitzenspeicher richtet sich nach der **größten einzelnen Tabelle**, nicht nach der Summe: 967 MB bei einer größten Tabelle von 216.654 Datensätzen × 30 Spalten. Ein Projekt mit doppelt so vielen, aber gleich großen Tabellen braucht kaum mehr Speicher — eines mit einer einzigen sehr großen Tabelle dagegen deutlich mehr.

## Skalierung über die Datenmenge

Dasselbe Projekt — 200 Tabellen, dieselben 6.000 Spalten, dieselbe Verflechtung — nur mit anderen Datensatzanzahlen (jeweils mit `duckdb`):

| Datensätze | Laufzeit | Datensätze/s | Spitzenspeicher |
| ---: | ---: | ---: | ---: |
| 82.290 | 30,0 s | 2.745 | 286 MB |
| 817.505 | 87,7 s | 9.325 | 435 MB |
| 7.384.528 | 776,6 s | 9.509 | 967 MB |

Bei kleinen Projekten dominieren die Grundkosten — deshalb liegt der 82.000-Datensätze-Lauf bei nur 2.745 Datensätzen je Sekunde. Ab etwa einer halben Million Datensätzen ist der Durchsatz stabil.

## Parameter-Vorlagen (`{spalte}`)

Ein Parameter, der eine andere Spalte als `{spalte}` referenziert, lässt die Spalte **gruppiert nach den aufgelösten Werten** erzeugen: ein Generator-Aufruf je verschiedener Kombination. Die Kosten hängen damit an der **Zahl der verschiedenen Werte** der referenzierten Spalte, nicht an der Datenmenge.

100.000 Datensätze, eine Random-Int-Spalte, deren Obergrenze aus einer anderen Spalte kommt:

| Obergrenze | Verschiedene Werte | Laufzeit | Aufschlag |
| --- | ---: | ---: | ---: |
| fester Wert | — | 1,83 s | — |
| `{spalte}` | 5 | 1,93 s | +0,10 s |
| `{spalte}` | 90 | 2,34 s | +0,51 s |
| `{spalte}` | ~63.000 | 9,78 s | +7,95 s |

**Bis in die Größenordnung von hundert verschiedenen Werten ist die Vorlage praktisch gratis.** Erst bei Zehntausenden — also wenn auf eine Spalte mit lauter Einzelwerten wie UUID oder laufender Nummer verwiesen wird — vervielfacht sich die Zeit für diese eine Spalte. Der Lauf weist im Protokoll darauf hin, sobald mehr als 1.000 Kombinationen entstehen.

Ein zweiter Fall ist die **Faker-Locale je Datensatz**:

| | Laufzeit |
| --- | ---: |
| feste Locale | 2,95 s |
| `{locale_code}` mit 5 Locales | 5,77 s |

Der Aufschlag von 2,8 s kommt hier fast vollständig daher, dass Faker **fünf Sprachpakete** laden muss statt einem — nicht von der Gruppierung selbst. Das ist ein einmaliger Aufwand je Locale und wächst nicht mit der Datenmenge.

Praktisch heißt das: Referenzieren Sie Spalten mit **wenigen Ausprägungen** — Land, Sparte, Klasse, Status. Genau dafür ist die Funktion gedacht.

## Empfehlungen

- **Faker sparsam einsetzen.** Er ist der mit Abstand teuerste Generator (rund 11 µs je Wert gegenüber 0,08 µs für eine Zufallszahl). Wo ein realistischer Name nicht wirklich gebraucht wird, sind Nachschlageliste oder `Kombinieren` um Größenordnungen billiger.
- **Eigene Generatoren vektorisieren.** `ctx.np`/`ctx.pd` über alle `n` Datensätze statt einer Python-Schleife — siehe [Generatoren](Generatoren#schnell-bleiben). Vektorisiert kostet ein eigener Generator 1,3 µs je Wert, als Schleife schnell das Zehnfache.
- **`duckdb` gezielt einsetzen.** Es senkt den Spitzenspeicher deutlich, kostet aber Zeit, sobald viel auf fertige Tabellen zurückgegriffen wird.
- **Excel nur für kleine Dateien.** Für Massendaten CSV, JSON, feste Satzlänge oder XML wählen (SQL-Skript und Parquet sind hier nicht gemessen).
- **Zwischenstufen als temporäre Tabelle.** Wertevorräte und Hilfstabellen, die niemand als Datei braucht, sparen die komplette Schreibzeit — bei schlanken Tabellen über die Hälfte.
- **`{spalte}`-Vorlagen auf Spalten mit wenigen Werten.** Bis etwa hundert Ausprägungen ist der Aufwand vernachlässigbar.
- **Vor dem großen Lauf die Vorschau nutzen.** 20 Datensätze über denselben Läufer zeigen in Sekunden, ob Format und Werte stimmen — das erspart einen 13-Minuten-Lauf mit falschem Ergebnis.
