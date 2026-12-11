Dieses Handbuch führt Schritt für Schritt von der Installation bis zur fertigen Datei. Die Screenshots zeigen das mitgelieferte Beispielprojekt **„Webshop“** (VS Code in englischer Anzeigesprache; mit deutschem Sprachpaket erscheinen alle Beschriftungen der Extension auf Deutsch).

## 1. Installation & Voraussetzungen

**Benötigt werden:**

1. **VS Code** ab Version 1.125
2. Die **Python-Extension** `ms-python.python` — Datenschmiede deklariert sie als Abhängigkeit; beim Einspielen der Extension wird sie normalerweise automatisch mitinstalliert. Schlägt das fehl (etwa ohne Marketplace-Zugriff), muss sie vorher installiert werden
3. **Python 3.10 oder neuer** mit `pandas` und `numpy`

```bash
pip install pandas numpy faker openpyxl pyarrow duckdb
```

Nur `pandas` und `numpy` sind Pflicht. `faker` braucht der Faker-Generator, `openpyxl` der Dateityp Excel, `pyarrow` der Dateityp Parquet, und `duckdb` senkt bei großen Läufen den Speicherbedarf (siehe [Performance](Performance)). Fehlt eine Python-3.10+-Installation, weist die Extension beim Aktivieren einmal pro Sitzung darauf hin. Fehlende Pakete meldet der Lauf später mit **Ein-Klick-Installation**: `pip` startet dann als sichtbare Aufgabe im Terminal, direkt mit dem verknüpften Interpreter — vorab muss also nichts weiter eingerichtet werden.

**Aus einem Release:** Die Extension wird nicht über den Marketplace verteilt, sondern als `.vsix`-Paket. Die neueste Version liegt immer unter **[datenschmiede-td.vsix](https://github.com/E-Finance-Reply/datenschmiede/releases/latest/download/datenschmiede-td.vsix)**, ältere Versionen unter [Releases](https://github.com/E-Finance-Reply/datenschmiede/releases). Die Datei in VS Code über die Befehlspalette → **„Extensions: Install from VSIX…“** auswählen. Auf der Kommandozeile geht dasselbe mit:

```bash
code --install-extension datenschmiede-td.vsix
```

**Aus dem Quellcode:**

```bash
git clone https://github.com/E-Finance-Reply/datenschmiede.git
cd datenschmiede
npm install
npm run vsix        # baut datenschmiede-td-<version>.vsix im Projektordner
```

Zum Ausprobieren ohne Paket den Ordner in VS Code öffnen und mit **F5** („Extension ausführen“) ein Extension-Development-Host-Fenster starten. In diesem Profil muss `ms-python.python` installiert sein (bei einem frischen Profil ggf. einmalig manuell).

## 2. Schnellstart: die Beispielprojekte

Der Ordner [`samples/`](https://github.com/E-Finance-Reply/datenschmiede/tree/main/samples) enthält **zwei** Projekte, die zusammen jede Funktion zeigen: **Webshop** für die Beziehungen und **Exportformate** für die Ausgabeformate. Jede Datei erklärt in ihrer Beschreibung selbst, welche Funktion sie demonstriert — die Beispiele sind damit gleichzeitig die Tour durch die Extension.

```mermaid
erDiagram
    warengruppen ||--o{ produkte : "40..80 je Gruppe"
    kunden ||--o{ bestellungen : "1..5 je Kunde"
    kunden |o--o{ kunden : "geworben_von (Hierarchie)"
    bestellungen ||--o{ positionen : "1..4 je Bestellung"
    bestellungen ||--o| lieferungen : "genau 1, nur versandte"
    produkte ||--o{ positionen : "referenziert"
    adressen }o..o{ bestellungen : "Wertevorrat (temporär)"

    kunden {
        string kunden_nr PK "K-100000, laufende_nummer"
        string land "Nachschlageliste laender"
        string waehrung "gleiche Listenzeile wie land"
        string geworben_von FK "eigene Tabelle, Tiefe höchstens 3"
    }
    warengruppen {
        string gruppe_id PK "führende Nachschlageliste: 8 Zeilen"
    }
    produkte {
        string artikel_nr PK "A-001000"
        string gruppe_id FK "treibende FK-Spalte"
        string ean "ean13 über own_column"
    }
    bestellungen {
        string bestell_nr PK "B-2026-00000001, Datei als JSON"
        string kunden_nr FK "treibende FK-Spalte"
    }
    positionen {
        integer position_id PK
        string bestell_nr FK "treibend"
        string artikel_nr FK "gewöhnlicher FK"
        integer pos "Sequence, je Bestellung neu"
        decimal einzelpreis "Related Value über artikel_nr"
    }
    lieferungen {
        string liefer_nr PK
        string bestell_nr FK "eindeutig, nur zu versandten Bestellungen"
    }
```

Fünf Dinge zeigt das Beispiel zusätzlich: `geworben_von` macht aus den Kunden eine **Hierarchie** (Kunden werben Kunden, 70 % stehen an der Spitze), die Bestellungen werden als **JSON** geschrieben, in dem jede Bestellung ihre Positionen und ihre Lieferung enthält, eine Lieferung gibt es nur zu versandten und gelieferten Bestellungen (eine **Beziehung** mit Bedingung, im [Tab „Beziehungen“](#tab-beziehungen-nur-bestimmte-datensätze-referenzieren)), zwei **Mengenoperationen** rechnen nach dem Lauf mit den erzeugten Tabellen — `offene_bestellungen` (Bestellungen `MINUS` Lieferungen) und `laender` (`UNION` der Länder aus drei Tabellen) —, und **Seed** und **Stichtag** sind gesetzt — jeder Lauf erzeugt dieselben Datensätze.

**So probiert man es aus:**

1. Den Ordner `samples/` in VS Code öffnen
2. `webshop.tdproject` anklicken — der Projekt-Editor öffnet sich
3. Im Übersicht-Tab einen **Python-Interpreter** verknüpfen, falls noch keiner gesetzt ist
4. Auf **„Testdaten generieren“** klicken (Knopf im Übersicht-Tab, Run-Knopf in der Editor-Titelleiste oder <kbd>Strg</kbd>+<kbd>F5</kbd>)
5. Die fertigen Dateien liegen danach unter `samples/output/webshop_<datum>/`

## 3. Die Seitenleiste

Das Datenschmiede-Symbol in der Aktivitätsleiste öffnet fünf Ansichten über den ganzen Workspace: **Projekte**, **Schema**, **Mengenoperationen**, **Nachschlagelisten** und **Generatoren**.

![Die fünf Ansichten der Seitenleiste](images/sidebar.png)

Beschriftet wird mit dem Namen **aus** der Datei — der Dateiname steht nur im Tooltip, zusammen mit der gerendert dargestellten Beschreibung. Ein Klick öffnet die Datei im passenden Editor. Die Schema-Ansicht verschachtelt die Tabellen nach ihrem `schema`-Feld und hat in der Titelleiste einen **Filter** („Schema filtern…“, aufgehoben über „Schema-Filter aufheben“) und „Alle aufklappen“.

Die Ansichten sind nicht nur zum Lesen da:

- **+** in der Titelzeile jeder Ansicht legt eine neue Datei dieser Art an; eine leere Ansicht sagt, wofür sie da ist, und bietet das Anlegen der ersten Datei an
- ein Projekt lässt sich direkt aus seiner Zeile **erzeugen**, eine Tabelle oder Mengenoperation als **Vorschau** öffnen
- das Kontextmenü jeder Datei bietet „Als Text öffnen“, „Im Explorer anzeigen“ und „Löschen…“, bei Tabellen, Mengenoperationen, Listen und Generatoren außerdem „Verwendungen anzeigen“ und „Umbenennen…“ (siehe [Schritt 10](#10-fehler-finden-die-problems-ansicht))

Das ist der schnellste Weg durch ein gewachsenes Projekt: Statt sich durch Ordner zu klicken, sieht man die *logische* Struktur — und findet eine Tabelle über ihren Namensraum, auch wenn ihre Datei ganz woanders liegt.

## 4. Eine Tabelle definieren (`.td`)

Neue Tabellen entstehen über **„Datenschmiede: Neue Tabelle erstellen…“** (Befehlspalette <kbd>Strg</kbd>+<kbd>Umschalt</kbd>+<kbd>P</kbd>, **+** in der Schema-Ansicht oder Rechtsklick im Explorer → **Datenschmiede**). Jede `.td`-Datei beschreibt **eine Tabelle** und öffnet als grafischer Editor.

### Tab „Übersicht“: Identität und Ausgabe

![Table Editor, Übersicht-Tab](images/table-editor-uebersicht.png)

- **Name** und **Schema** bilden zusammen die logische Identität `schema.name` (z. B. `shop.sales.bestellungen`), über die andere Dateien die Tabelle referenzieren. Die Datei darf jederzeit umbenannt oder verschoben werden — Referenzen zeigen auf den logischen Namen, nicht auf den Pfad.
- **Beschreibung**: unterstützt Markdown, wird gerendert angezeigt und per Klick als Rohtext bearbeitet. Das gilt für Beschreibungen überall in der Extension.
- Die Karte **Ausgabe** legt Dateiname und Dateityp fest — siehe [Schritt 7](#7-das-ausgabeformat-festlegen).

### Tab „Spalten“: das Spalten-Grid

![Table Editor, Spalten-Grid](images/table-editor-spalten.png)

Eine Zeile je Spalte mit Name, Datentyp, Beschreibung, den Checkboxen **PK**, **FK** und **UQ**, dem Feld **Leer %** und dem **Spaltengenerator**. Zeilen lassen sich hinzufügen, verschieben und entfernen; Spaltenbreiten passen sich dem Inhalt an und sind per Ziehgriff einstellbar. Das **Auge** in den Zeilenaktionen nimmt eine Spalte aus der Ausgabedatei heraus — ihre Werte werden trotzdem erzeugt, etwa für andere Generatoren.

- **UQ** macht eine Spalte **eindeutig**: jeder Wert kommt höchstens einmal vor. Die einzige Primärschlüssel-Spalte einer Tabelle ist es immer; bei einem Primärschlüssel aus mehreren Spalten ist es ihre Kombination.
- **Leer %** legt fest, bei wie viel Prozent der Datensätze die Spalte **keinen Wert** bekommt — genau dieser Anteil, nicht nur im Mittel.

Die Einzelheiten stehen in der [Funktionalen Dokumentation](Funktionale-Dokumentation#tabellen-td).

### Fremdschlüssel setzen

Ein Klick auf die **FK-Checkbox** öffnet den Auswahl-Dialog:

![FK-Dialog mit Live-Suche und Schema-Baum](images/table-editor-fk-dialog.png)

Oben eine **Live-Suche** über alle Tabellen und Spalten des Workspace, darunter der **Schema-Baum**. Ausgewählt wird eine **Spalte** — damit stehen Ziel-Tabelle und Ziel-Spalte in einem Schritt fest. Der Fremdschlüssel-Generator wird dabei automatisch zugewiesen; die Zelle zeigt danach das Ziel (`Fremdschlüssel → shop.core.kunden.kunden_nr`). Auch die eigene Tabelle steht zur Auswahl (*diese Tabelle*): Ein solcher Verweis macht aus ihr eine **Hierarchie**, im Beispiel die Spalte `geworben_von` der Kunden.

> **Wichtig:** Die **erste** FK-Spalte einer Tabelle, die auf eine *andere* Tabelle zeigt, ist die *treibende*. Sie bestimmt zusammen mit der Kardinalität aus dem Projekt, wie viele Datensätze die Tabelle bekommt. Jede weitere FK-Spalte zieht nur Werte.

Geändert wird das Ziel später über den **Stift** in den Zeilenaktionen. Steht es, zeigt der Dialog für einen Verweis auf eine *andere* Tabelle den Haken **„Nachträglich füllen“** — für zwei Tabellen, die aufeinander zeigen: Er gehört an einen der beiden Fremdschlüssel; dessen Spalte wird nachgetragen, sobald die andere Tabelle existiert (siehe [Gegenseitige Referenzen](Funktionale-Dokumentation#gegenseitige-referenzen-nachträglich-füllen)). Bei einem Verweis auf die eigene Tabelle steht dort stattdessen die **maximale Tiefe** der Hierarchie, wie im Bild.

Auf **welche** Datensätze ein Fremdschlüssel zeigen darf, legt der Dialog nicht fest — dafür verweist er mit **„Beziehungen öffnen“** auf den Tab „Beziehungen“.

### Tab „Beziehungen“: nur bestimmte Datensätze referenzieren

Ein Fremdschlüssel zeigt normalerweise auf *irgendeinen* Datensatz der referenzierten Tabelle. Der Tab **„Beziehungen“** schränkt das ein — für **alle Fremdschlüssel der Tabelle zugleich**. Eine Tabelle hat keine, eine oder beliebig viele Beziehungen; ihre Zahl steht im Titel des Tabs.

![Tab „Beziehungen“ mit einer Beziehung](images/table-editor-beziehungen.png)

**„Beziehung hinzufügen“** legt eine Karte an, mit einem Block je Fremdschlüssel-Spalte der Tabelle:

- **Bedingungen**: Zeilen aus Spalte der referenzierten Tabelle, Vergleich und Wert. Der Fremdschlüssel zeigt in dieser Beziehung nur auf Datensätze, die sie erfüllen — im Beispiel gibt es eine Lieferung nur zu Bestellungen mit `status in VERSANDT, GELIEFERT`. Ab der zweiten Bedingung steht davor, wie sie an die vorige anschließt: **und** oder **oder** („und“ bindet stärker, wie in SQL). Ein Block ohne Bedingungen schränkt seinen Fremdschlüssel nicht ein
- **Name** (optional): Er steht in Meldungen, im Protokoll des Laufs und im ER-Diagramm
- **Fehlende Datensätze erzeugen** (der Haken unter den Bedingungen): Findet die Beziehung in der referenzierten Tabelle keinen passenden Datensatz, erzeugt der Lauf dort einen — und für einen eindeutigen Fremdschlüssel so viele, dass jeder seiner Datensätze ein eigenes Ziel hat. Eine Zahl ist nicht anzugeben

Wie viele Datensätze die Tabelle bekommt, legt immer das **Projekt** fest — eine Beziehung hat keine eigene Anzahl.

Mit **mehreren Beziehungen** gehört jeder Datensatz der Tabelle zu genau einer. So entsteht zum Beispiel eine **Verknüpfungstabelle**, deren Paare zusammenpassen, statt jeden Kunden mit jedem Produkt zu mischen:

![Tab „Beziehungen“ mit zwei Beziehungen über zwei Fremdschlüssel](images/table-editor-beziehungen-mehrere.png)

Hier merken sich Stammkunden (ab 2.500 Bonuspunkten) hochpreisige Artikel, die übrigen Kunden aus Deutschland und Österreich solche, die günstig oder gut lieferbar sind — und wer keiner Beziehung entspricht, bekommt keinen Eintrag. Der Fremdschlüssel `kunden_nr` *bestimmt die Datensätze*: Jede Beziehung erzeugt für jeden Kunden, der zu ihr passt, so viele Einträge, wie die Kardinalität des Projekts sagt. Die Tabelle `merkzettel` ist für dieses Bild gebaut und gehört nicht zum mitgelieferten Beispiel.

Hat die Tabelle dagegen eine **eigene Anzahl** im Projekt, steht an jeder Beziehung das Feld **„Anteil“**: Es sagt, wie sich die Datensätze auf die Beziehungen verteilen.

![Tab „Beziehungen“ mit zwei Beziehungen und ihren Anteilen](images/table-editor-beziehungen-anteile.png)

Die Zahlen sind **Gewichte** und werden auf 100 % umgerechnet: `70` und `30` ergeben 70 % und 30 %, `2` und `1` zwei Drittel und ein Drittel; neben dem Feld steht, worauf der Anteil hinausläuft. Bleiben alle Felder leer, wird gleichmäßig verteilt. Im Bild gehen 70 % der Gutscheine an Stammkunden und 30 % an Kunden mit Newsletter; weil jeder Kunde höchstens einen Gutschein bekommt (der Fremdschlüssel ist eindeutig), sorgt „Fehlende Datensätze erzeugen“ dafür, dass es für jeden Gutschein einen passenden Kunden gibt. Auch die Tabelle `gutscheine` ist für das Bild gebaut: Ihr Fremdschlüssel wird nachträglich gefüllt, deshalb hat sie eine eigene Anzahl im Projekt. Mehr dazu unter [Welcher Datensatz zu welcher Beziehung gehört](Funktionale-Dokumentation#welcher-datensatz-zu-welcher-beziehung-gehört) und [Fehlende Datensätze erzeugen](Funktionale-Dokumentation#fehlende-datensätze-erzeugen).

Alle Regeln stehen unter [Beziehungen](Funktionale-Dokumentation#beziehungen-nur-bestimmte-datensätze-referenzieren).

### Generator wählen und konfigurieren

Die Auswahlliste in der Spalte „Spaltengenerator“ bietet alle eingebauten und alle im Workspace gefundenen eigenen Generatoren. Der **Stift** in den Zeilenaktionen öffnet den Parameter-Dialog:

![Parameter-Dialog eines Generators](images/table-editor-generator-dialog.png)

Danach zeigt die Zelle den Anzeige-Text der Konfiguration, z. B. `Random Int: 1 … 100`. Ohne Generator greift ein sinnvoller Standard je Datentyp.

Ein Parameterwert muss kein fester Wert sein — er darf **andere Spalten derselben Tabelle** als `{spalte}` referenzieren und unterscheidet sich dann von Datensatz zu Datensatz:

![Parameter mit Spaltenreferenz](images/table-editor-param-template.png)

Damit bekommt zum Beispiel jeder Datensatz eine Faker-Locale passend zu seinem Land (`locale` = `{locale_code}`) oder eine eigene Obergrenze (`max` = `{kreditrahmen}`). Details unter [Generatoren](Generatoren#parameter-aus-anderen-spalten-spalte).

### Vorschau: 20 Datensätze auf Knopfdruck

![Vorschau-Dialog mit 20 generierten Datensätzen](images/table-editor-vorschau.png)

Der **Vorschau-Knopf** in der Toolbar erzeugt 20 Datensätze mit der aktuellen Konfiguration — inklusive aller referenzierten Tabellen — über denselben Python-Läufer wie der echte Lauf. Die Vorschau braucht **kein Projekt**: Sie nutzt die in VS Code aktive Python-Umgebung. Geschrieben wird nichts; leere Werte erscheinen als `NULL`.

Gut zu erkennen ist dabei die **Zeilen-Konsistenz** der Nachschlagelisten: Ein Kunde mit Land „CH“ bekommt aus derselben Listenzeile die Währung „CHF“.

> **Hinweis:** Die Anzahl zu erzeugender Datensätze gehört bewusst **nicht** zur Tabellendefinition, sondern wird je Testdatenprojekt festgelegt.

### Tabellen importieren statt anlegen

Wo es die Tabellen schon gibt — als `CREATE TABLE`-Skript, als BigQuery-Dataset oder als Datendateien —, leitet **„Datenschmiede: Tabellen importieren…“** die Definitionen daraus ab. Alles Gefundene erscheint zuerst in einem **Review**, in dem Tabellen und Spalten abgewählt, umbenannt und einem Schema zugeordnet werden; erst danach entstehen die Dateien, auf Wunsch samt Testdatenprojekt. Die Quellen und Regeln stehen unter [Tabellen aus Bestand importieren](Funktionale-Dokumentation#tabellen-aus-bestand-importieren).

## 5. Nachschlagelisten (`.lkp`)

Eine Nachschlageliste ist eine gewichtete Wertetabelle, aus der der Nachschlagelisten-Generator und eigene Generatoren ziehen. Anlegen über **„Datenschmiede: Neue Nachschlageliste erstellen…“** oder aus einer CSV-Datei über **„Datenschmiede: Neue Nachschlageliste aus CSV…“**.

![Lookup Editor, Übersicht mit Verteilungs-Diagramm](images/lookup-editor-uebersicht.png)

Der **Übersicht**-Tab zeigt Name, Beschreibung und ein **Verteilungs-Diagramm** — ein Balken je Zeile, skaliert relativ zum größten Gewicht.

![Lookup Editor, Werte-Grid](images/lookup-editor-werte.png)

Der **Werte**-Tab ist ein Grid mit beliebig vielen Wertespalten und der festen **Gewichtsspalte** am Ende. Spalten werden über ihre Kopfzelle umbenannt; die Phantom-Kopfzelle **„+ Neue Spalte“** legt beim Tippen eine neue an. Die Gewichte sind frei — gezogen wird proportional, die Summe muss nicht 100 ergeben.

Werte müssen nicht getippt werden: Ein in Excel kopierter Zellblock lässt sich mit <kbd>Strg</kbd>+<kbd>V</kbd> direkt ins Grid einfügen, **„Zeilen einfügen“** hängt den Inhalt der Zwischenablage ans Ende an, und **„CSV importieren…“** übernimmt die Zeilen einer CSV-Datei — mit Gewichten aus einer ihrer Spalten oder aus der Häufigkeit jeder Zeile.

**Zeilen-Konsistenz:** Je Datensatz wird **eine Zeile** gezogen. Alle Spalten, die aus derselben Liste ziehen, lesen dieselbe Zeile — auch über FK-verbundene Tabellen hinweg.

Eine Liste kann auch **führend** für eine Tabelle sein: Die Tabelle bekommt dann genau einen Datensatz je Listenzeile, jede Zeile genau einmal. So wird eine vorgegebene Schlüsselliste zur Grundlage des Modells.

## 6. Eigene Generatoren schreiben (`.tdgen`)

Reichen die eingebauten Generatoren nicht, entsteht über **„Datenschmiede: Neuen Generator erstellen…“** eine `.tdgen`-Datei. Sie öffnet als **echtes VS-Code-Notebook** — mit Monaco-Editoren je Zelle und einem **persistenten Python-Prozess je Notebook** als Kernel; Variablen, Importe und Funktionen bleiben zwischen Zell-Ausführungen erhalten, wie in Jupyter.

![Generator-Notebook mit Kopfzelle und parameters()-Zelle](images/generator-notebook.png)

Der Aufbau von oben nach unten:

1. **Markdown-Kopfzelle**: `# Name` plus Beschreibung — der Name ist die Kennung, unter der der Generator im Table Editor als `custom:<name>` erscheint
2. **Einstellungen**: `display` — der Text, mit dem eine Konfiguration in der Generator-Zelle des Table Editors erscheint, als Vorlage mit `{parameter}`-Platzhaltern
3. **`parameters()`-Zelle**: gibt die Parameterdefinitionen als Liste von Dicts zurück — Name, Datentyp und auf Wunsch Beschreibung, Werteliste, Pflicht, Beispieltext und eine Obergrenze (siehe [Parameterdefinition](Generatoren#parameterdefinition))
4. **Scratch-Zelle**: Testwerte (`params = {…}`, `n = 10`) — der echte Lauf ignoriert sie
5. die **Methoden-Zellen**: `generate` (Pflicht), `parse_params`, `display_value`, `validate`

Das Ausführen einer Methoden-Zelle definiert die Methode *und* ruft sie mit den aktuellen Testwerten auf; das Ergebnis erscheint direkt darunter:

![Ausgeführte generate-Zelle mit Ergebnis](images/generator-notebook-generate.png)

Die vollständige `ctx`-API und alle Beispiele stehen unter [Generatoren](Generatoren).

## 7. Das Ausgabeformat festlegen

In der Karte **Ausgabe** des Übersicht-Tabs steht, wie die Tabelle geschrieben wird: **CSV**, **Excel**, **JSON**, **XML**, **feste Satzlänge**, **SQL** (ein Skript mit `INSERT`-Anweisungen für eine von fünf Datenbanken), **Parquet**, **temporäre Tabelle** (wird erzeugt, aber nicht geschrieben) oder ein **eigener Dateigenerator**.

Der **Dateiname** ist ein Tag-Feld: fester Text frei editierbar, dynamische Teile wie Datum, Zeitstempel, Schema oder Datensatzanzahl als klickbare Tags.

JSON, XML und feste Satzlänge bringen einen zusätzlichen Tab mit, in dem der Aufbau der Datei beschrieben wird — die verschachtelte Zielstruktur bzw. der Satzaufbau mit Position, Breite und Ausrichtung je Feld:

![Tab „Satzaufbau“ bei fester Satzlänge](images/table-editor-satzaufbau.png)

In der Zielstruktur von JSON und XML lassen sich außerdem die Datensätze einer anderen Tabelle verschachteln — im Beispiel stehen die Positionen und die Lieferung in ihrer Bestellung (siehe [Kind-Datensätze](Ausgabeformate#kind-datensätze-verschachteln)).

Der **Play-Knopf in der Editor-Titelleiste** (<kbd>Strg</kbd>+<kbd>F5</kbd>) erzeugt daraus 20 Datensätze als **fertige Datei** und öffnet sie als schreibgeschützten Vorschau-Editor — für jeden Dateityp außer den Binärformaten Excel und Parquet:

![Datei-Vorschau als schreibgeschützter Editor](images/table-editor-datei-vorschau.png)

Ein **eigener Dateigenerator** kann Parameter haben — beschrieben wie die eines Spaltengenerators. Ihre Werte setzt jede Tabelle für sich, direkt unter der Auswahl des Dateityps und mit denselben Eingabefeldern und Prüfungen wie im Parameter-Dialog einer Spalte:

![Karte „Dateityp“ mit den Parametern eines eigenen Dateigenerators](images/table-editor-dateigenerator-parameter.png)

Alle Einstellungen je Dateityp stehen unter [Ausgabeformate](Ausgabeformate).

## 8. Mengenoperationen (`.tdset`)

Manche Dateien ergeben sich aus den Tabellen, statt selbst erzeugt zu werden: alle Partner aus Kunden und Lieferanten, die Bestellungen ohne Lieferung, die Länder, die in irgendeiner Tabelle vorkommen. Eine **Mengenoperation** verknüpft dafür zwei oder mehr erzeugte Tabellen **nach dem Lauf** — wie in SQL mit `UNION`, `UNION ALL`, `INTERSECT` und `MINUS` — und schreibt das Ergebnis als eigene Datei. Angelegt wird sie über **„Datenschmiede: Neue Mengenoperation erstellen…“** oder **+** in der Ansicht **Mengenoperationen**.

![Mengenoperations-Editor, Tab „Mengenoperation“](images/mengenoperation-editor.png)

Der Tab **„Mengenoperation“** hat zwei Listen:

1. **Tabellen**: Die erste ist die Ausgangstabelle, jede weitere bekommt ihre Operation. Verknüpft wird von oben nach unten, ohne Klammern und ohne Vorrang — `A UNION B MINUS C` ist `(A UNION B) MINUS C`
2. **Ergebnisspalten**: je Zeile der Name der Spalte in der Ergebnisdatei und, je Tabelle, die Spalte, die sie dort liefert. Zugeordnet wird also der Position nach, nicht dem Namen nach — im Beispiel kommt `land` aus `kunden.land`, `adressen.land` und `lieferungen.empfaenger_land`. **„Spalten der ersten Tabelle“** übernimmt deren Spalten als Ergebnisspalten

Zwei Datensätze gelten als gleich, wenn sie in **allen Ergebnisspalten** übereinstimmen. Wer nur Schlüssel vergleichen will, nimmt nur die Schlüsselspalten als Ergebnisspalten.

Der Tab **„Übersicht“** enthält Schema, Name und Beschreibung und dieselbe Karte **Ausgabe** wie der Table Editor ([Schritt 7](#7-das-ausgabeformat-festlegen)): Das Ergebnis wird als CSV, Excel, JSON, XML, mit fester Satzlänge, als SQL-Skript, Parquet oder über einen eigenen Dateigenerator geschrieben, mit allen Einstellungen des Dateityps.

Der Knopf **„Vorschau“** zeigt die ersten Datensätze des Ergebnisses als Tabelle, der **Play-Knopf in der Editor-Titelleiste** (<kbd>Strg</kbd>+<kbd>F5</kbd>) die fertige Datei. Beide erzeugen die beteiligten Tabellen mit je 20 Datensätzen — sie zeigen, *wie* das Ergebnis aufgebaut ist; wie viele Datensätze es enthält, sagt erst ein Lauf.

In ein Projekt kommt eine Mengenoperation über den [Tab „Tabellen“](#tab-tabellen). Alle Regeln stehen unter [Mengenoperationen](Funktionale-Dokumentation#mengenoperationen-tdset).

## 9. Testdatenprojekt anlegen und laufen lassen (`.tdproject`)

Ein Testdatenprojekt bündelt eine Auswahl von Tabellen mit Datensatzanzahl — und die Mengenoperationen, die daraus berechnet werden —, verknüpftem Python-Interpreter und Ausgabeordner. Anlegen über **„Datenschmiede: Neues Testdatenprojekt erstellen…“**.

### Tab „Übersicht“

![Projekt-Editor, Übersicht-Tab](images/projekt-editor-uebersicht.png)

- **Python-Interpreter**: Status samt Version und **„Ändern…“**-Knopf. Öffnet man ein Projekt ohne verknüpften Interpreter, fragt die Extension aktiv danach
- **Zusätzliche Python-Pakete**: eine `requirements.txt` mit dem, was eigene Generatoren über `pandas`/`numpy` hinaus brauchen. Vor jedem Lauf wird der Interpreter dagegen geprüft
- **Seed** und **Stichtag**: Mit einem Seed erzeugt dasselbe Projekt wieder dieselben Datensätze; der Stichtag ist das „Heute“ der erzeugten Datumswerte. Darunter steht, womit der letzte Lauf lief, und **„Beide übernehmen“** trägt diese Werte ein — so lässt sich jeder Lauf nachträglich wiederholen
- **Ausgabeordner** als Tag-Feld, z. B. `output/webshop_{date}`
- **„Generierte Dateien“**: je Tabelle die Dateiname-Vorlage und die berechnete Datensatzanzahl — bei referenzierten Tabellen die Kardinalität entlang der FK-Kette multipliziert (`2.000 × 1..5 → 2.000..10.000`) —, daneben unter **„Letzter Lauf“** die Anzahl, die der letzte Lauf wirklich erzeugt hat. Eine ausgewählte Mengenoperation steht als weitere Datei darunter; ihre Anzahl ergibt sich erst im Lauf

### Tab „Tabellen“

![Projekt-Editor, Tabellen-Tab](images/projekt-editor-tabellen.png)

Alle Tabellen des Workspace als Baum, gruppiert nach den Segmenten ihres Schemas. Ein Suchfeld filtert live.

- **Checkbox**: Auswählen nimmt alle über Fremdschlüssel und Generator-Referenzen (rekursiv) benötigten Tabellen automatisch mit — ebenso die Tabellen, deren Datensätze in der Datei einer ausgewählten verschachtelt werden. Benötigte Tabellen lassen sich nicht abwählen, solange eine andere ausgewählte sie referenziert — so bleibt jede FK-Spalte auflösbar. Kommt ein Verweis auf eine Tabelle außerhalb des Projekts später dazu, steht sie ohne Häkchen da, und die Problems-Ansicht meldet es
- **Datensätze**: **primäre** Tabellen (ohne ausgehenden Fremdschlüssel) bekommen eine feste Gesamtanzahl; **referenzierte** die Anzahl **je Datensatz** der referenzierten Tabelle — als feste Zahl (`5`) oder Bereich (`1..3`)
- **Mengenoperationen** stehen im selben Baum, unter ihrem Schema und mit eigenem Symbol. Eine auszuwählen nimmt die Tabellen mit auf, die sie liest — die bleiben gesperrt, solange die Mengenoperation ausgewählt ist. Eine Datensatzanzahl hat sie nicht; ihre Zeile zeigt stattdessen, was sie verknüpft (`bestellungen MINUS lieferungen`)

### Tab „ER-Diagramm“

![Projekt-Editor, ER-Diagramm](images/projekt-editor-diagramm.png)

Zeigt die Beziehungen spaltengenau, mit der Kardinalität am Pfeil und der Datensatzanzahl im Kasten — geschätzt aus der Konfiguration und, nach dem ersten Lauf, tatsächlich gezählt. Ein Verweis auf die eigene Tabelle erscheint als Schleife, ein nachträglich gefüllter Fremdschlüssel als gestrichelte Kante. Ein Klick auf einen Kasten öffnet die zugehörige `.td`-Datei.

Die Ansicht zeigt zunächst das ganze Diagramm; Ziehen und das Mausrad verschieben sie, <kbd>Strg</kbd>+Mausrad zoomt. **„Alle Spalten“** zeigt in den Kästen alle Spalten statt nur der Schlüsselspalten, **„SVG“** speichert das Diagramm als eigenständige Datei.

### Der Lauf

![Generator-Lauf mit Fortschrittsanzeige und Protokoll](images/generator-lauf.png)

Während des Laufs erscheint eine **abbrechbare Benachrichtigung** mit Fortschrittsbalken, und das **Lauf-Protokoll** im Ausgabekanal „Datenschmiede“ schreibt live mit: Seed und Stichtag des Laufs, je Tabelle die Spalten mit Häkchen, Datensatzzahlen und geschriebene Dateien, danach je Mengenoperation die Anzahl und Datei ihres Ergebnisses — inklusive `ctx.log`-Ausgaben eigener Generatoren und vollständiger Python-Tracebacks im Fehlerfall.

Das Ergebnis: eine Datei je Tabelle und je Mengenoperation gemäß ihrer Ausgabe-Konfiguration im aufgelösten Ausgabeordner — und, sobald Tabellen als SQL geschrieben wurden, ein Ladeskript `load_order.sql` mit ihrer Reihenfolge und den Fremdschlüsseln.

### Ohne Editor: die Kommandozeile

Dasselbe Projekt lässt sich auch in einem Terminal oder einer Pipeline erzeugen. **„Datenschmiede: Kommandozeile kopieren“** (Befehlspalette bei offenem Projekt, Kontextmenü des Projekts in Seitenleiste und Explorer) legt den fertigen Aufruf in die Zwischenablage:

```bash
node <Erweiterung>/dist/cli.js run webshop.tdproject
```

Er braucht **Node.js** ab Version 20 und liest dieselben Dateien wie der Run-Knopf. Optionen, `validate` und Rückgabewerte stehen unter [Kommandozeile](Funktionale-Dokumentation#kommandozeile).

## 10. Fehler finden: die Problems-Ansicht

Eine Workspace-weite Hintergrund-Prüfung validiert **alle** Datenschmiede-Dateien — auch die, die in keinem Editor geöffnet sind — und trägt Probleme mit Sprungziel in VS Codes **Problems-Ansicht** ein (<kbd>Strg</kbd>+<kbd>Umschalt</kbd>+<kbd>M</kbd>).

![Problems-Ansicht mit Datenschmiede-Meldungen](images/problems.png)

Gemeldet werden unter anderem fehlende FK-Ziele, Tabellen, die ein Projekt braucht, aber nicht enthält, ungültige Generator-Parameter, `{spalte}`-Platzhalter auf nicht existierende Spalten, Referenzen auf umbenannte oder gelöschte Dateien, Beziehungen mit Bedingungen auf Spalten, die es nicht gibt, oder mit einem fehlenden oder ungültigen Anteil, Mengenoperationen, deren Tabellen oder Spalten es nicht (mehr) gibt, zyklische Referenzen, Leer-Anteile, die nicht gehen (etwa am Primärschlüssel), fehlende Gewichte, doppelte Namen, Python-Syntaxfehler in `.tdgen`- und `.filegen`-Zellen und kaputtes TOML/CSV mit genauer Zeile und Spalte.

### Umbenennen, ohne Verweise zu brechen

Dateien dürfen umbenannt und verschoben werden, ohne dass Referenzen brechen — referenziert wird über logische Namen. Wird dagegen ein *Name* geändert — einer Tabelle, Spalte, Nachschlageliste, Listenspalte oder eines Generators —, bietet die Extension an, alle Verweise darauf nachzuziehen. **„Umbenennen…“** im Kontextmenü erledigt dasselbe ausdrücklich in einem Schritt, **„Verwendungen anzeigen“** listet vorher, wo ein Name überall steht. Was sich trotzdem nicht mehr auflösen lässt — etwa nach dem Löschen einer Datei —, melden alle betroffenen Stellen sofort. Mehr dazu unter [Umbenennen und Verwendungen](Funktionale-Dokumentation#umbenennen-und-verwendungen).

## 11. Tipps

- **Rohtext bearbeiten:** Jede Datei lässt sich per Rechtsklick auf den Tab → **„Reopen Editor With…“ → Text Editor** (oder „Als Text öffnen“ in der Seitenleiste) als Klartext öffnen — mit Syntaxhervorhebung, z. B. um kaputtes TOML zu reparieren oder Änderungen im Git-Diff zu prüfen.
- **Git-Diffs bleiben klein:** Alle Editoren schreiben ihre Dateien in einem festen, diff-freundlichen Layout.
- **Vorschau statt Testlauf:** Beide Vorschauen funktionieren jederzeit ohne Projekt — ideal beim Feilen an Generator-Parametern oder am Satzaufbau.
- **Wiederholbare Läufe:** Seed und Stichtag im Projekt setzen — dann erzeugt jeder Lauf, an jedem Tag, dieselben Datensätze. Eine neue Tabelle oder Spalte lässt die Werte aller übrigen dabei unverändert.
- **Passende Elternsätze garantieren:** Soll ein Fremdschlüssel nur auf bestimmte Datensätze zeigen und dort immer etwas finden, genügt eine Beziehung mit Bedingungen und dem Haken „Fehlende Datensätze erzeugen“.
- **Verknüpfungstabellen, deren Paare zusammenpassen:** Mehrere Beziehungen legen für beide Fremdschlüssel zugleich fest, wer zu wem gehört.
- **Abgeleitete Dateien nicht erzeugen, sondern berechnen:** Was sich aus Tabellen ergibt — „alle ohne …“, „alle aus beiden“ —, schreibt eine Mengenoperation nach dem Lauf, passend zu den erzeugten Daten.
- **Temporäre Tabellen für Wertevorräte:** Eine Tabelle, aus der nur andere ziehen, braucht keine Datei zu schreiben.
- **Beschreibungen nutzen:** Markdown-Beschreibungen an Tabellen, Spalten, Listen und Generatoren sind die eingebaute Dokumentation des Datenmodells — sie erscheinen auch in Tooltips und Auswahllisten. Das Beispielprojekt macht es vor.
- **Bei großen Läufen `duckdb` installieren:** Das senkt den Spitzenspeicher deutlich, siehe [Performance](Performance).
