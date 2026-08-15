Dieses Handbuch führt Schritt für Schritt von der Installation bis zur fertigen Datei. Die Screenshots zeigen das mitgelieferte Beispielprojekt **„Webshop“** (VS Code in englischer Anzeigesprache; mit deutschem Sprachpaket erscheinen alle Beschriftungen der Extension auf Deutsch).

## 1. Installation & Voraussetzungen

**Benötigt werden:**

1. **VS Code** ab Version 1.125
2. Die **Python-Extension** `ms-python.python` — Datenschmiede deklariert sie als Abhängigkeit; beim regulären Marketplace-Install wird sie automatisch mitinstalliert
3. **Python 3.10 oder neuer** mit `pandas` und `numpy`

```bash
pip install pandas numpy faker openpyxl duckdb
```

Nur `pandas` und `numpy` sind Pflicht. `faker` braucht der Faker-Generator, `openpyxl` der Dateityp Excel, und `duckdb` senkt bei großen Läufen den Speicherbedarf (siehe [Performance](Performance)). Fehlt eine Python-3.10+-Installation, weist die Extension beim Aktivieren einmal pro Sitzung darauf hin. Fehlende Pakete meldet der Lauf später mit **Ein-Klick-Installation** in einem sichtbaren Terminal — vorab muss also nichts weiter eingerichtet werden.

**Aus dem Quellcode** (solange die Extension nicht im Marketplace liegt):

```bash
git clone https://github.com/m-lange/datenschmiede.git
cd datenschmiede
npm install
npm run package
```

Anschließend den Ordner in VS Code öffnen und mit **F5** („Extension ausführen“) ein Extension-Development-Host-Fenster starten. In diesem Profil muss `ms-python.python` installiert sein (bei einem frischen Profil ggf. einmalig manuell).

## 2. Schnellstart: die Beispielprojekte

Der Ordner [`samples/`](https://github.com/m-lange/datenschmiede/tree/main/samples) enthält **zwei** Projekte, die zusammen jede Funktion zeigen: **Webshop** für die Beziehungen und **Exportformate** für die Ausgabeformate. Jede Datei erklärt in ihrer Beschreibung selbst, welche Funktion sie demonstriert — die Beispiele sind damit gleichzeitig die Tour durch die Extension.

```mermaid
erDiagram
    warengruppen ||--o{ produkte : "40..80 je Gruppe"
    kunden ||--o{ bestellungen : "1..5 je Kunde"
    bestellungen ||--o{ positionen : "1..4 je Bestellung"
    bestellungen ||--|| lieferungen : "genau 1"
    produkte ||--o{ positionen : "referenziert"
    adressen }o..o{ bestellungen : "Wertevorrat (temporär)"

    kunden {
        string kunden_nr PK "K-100000, laufende_nummer"
        string land "Nachschlageliste laender"
        string waehrung "gleiche Listenzeile wie land"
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
        string bestell_nr PK "ORD-000001"
        string kunden_nr FK "treibende FK-Spalte"
    }
    positionen {
        integer position_id PK
        string bestell_nr FK "treibend"
        string artikel_nr FK "gewöhnlicher FK"
        decimal einzelpreis "elternwert über artikel_nr"
    }
    lieferungen {
        string liefer_nr PK
        string bestell_nr FK "genau 1 je Bestellung"
    }
```

**So probiert man es aus:**

1. Den Ordner `samples/` in VS Code öffnen
2. `webshop.tdproject` anklicken — der Projekt-Editor öffnet sich
3. Im Übersicht-Tab einen **Python-Interpreter** verknüpfen, falls noch keiner gesetzt ist
4. Auf **„Testdaten generieren“** klicken (Knopf im Übersicht-Tab, Run-Knopf in der Editor-Titelleiste oder <kbd>Strg</kbd>+<kbd>F5</kbd>)
5. Die fertigen Dateien liegen danach unter `samples/output/webshop_<datum>/`

## 3. Die Seitenleiste

Das Datenschmiede-Symbol in der Aktivitätsleiste öffnet vier Ansichten über den ganzen Workspace: **Projekte**, **Schema**, **Nachschlagelisten** und **Generatoren**.

![Die vier Ansichten der Seitenleiste](images/sidebar.png)

Beschriftet wird mit dem Namen **aus** der Datei — der Dateiname steht nur im Tooltip, zusammen mit der gerendert dargestellten Beschreibung. Ein Klick öffnet die Datei im passenden Editor. Die Schema-Ansicht verschachtelt die Tabellen nach ihrem `schema`-Feld und hat einen **Filter** in der Titelleiste.

Das ist der schnellste Weg durch ein gewachsenes Projekt: Statt sich durch Ordner zu klicken, sieht man die *logische* Struktur — und findet eine Tabelle über ihren Namensraum, auch wenn ihre Datei ganz woanders liegt.

## 4. Eine Tabelle definieren (`.td`)

Neue Tabellen entstehen über **„Datenschmiede: Neue Tabelle erstellen…“** (Befehlspalette <kbd>Strg</kbd>+<kbd>Umschalt</kbd>+<kbd>P</kbd> oder Rechtsklick im Explorer). Jede `.td`-Datei beschreibt **eine Tabelle** und öffnet als grafischer Editor.

### Tab „Übersicht“: Identität und Ausgabe

![Table Editor, Übersicht-Tab](images/table-editor-uebersicht.png)

- **Name** und **Schema** bilden zusammen die logische Identität `schema.name` (z. B. `shop.sales.bestellungen`), über die andere Dateien die Tabelle referenzieren. Die Datei darf jederzeit umbenannt oder verschoben werden — Referenzen zeigen auf den logischen Namen, nicht auf den Pfad.
- **Beschreibung**: unterstützt Markdown, wird gerendert angezeigt und per Klick als Rohtext bearbeitet. Das gilt für Beschreibungen überall in der Extension.
- Die Karte **Ausgabe** legt Dateiname und Dateityp fest — siehe [Schritt 7](#7-das-ausgabeformat-festlegen).

### Tab „Spalten“: das Spalten-Grid

![Table Editor, Spalten-Grid](images/table-editor-spalten.png)

Eine Zeile je Spalte mit Name, Datentyp, Beschreibung, den Checkboxen **PK**/**FK** und dem **Spaltengenerator**. Zeilen lassen sich hinzufügen, verschieben und entfernen; Spaltenbreiten passen sich dem Inhalt an und sind per Ziehgriff einstellbar.

### Fremdschlüssel setzen

Ein Klick auf die **FK-Checkbox** öffnet den Auswahl-Dialog:

![FK-Dialog mit Live-Suche und Schema-Baum](images/table-editor-fk-dialog.png)

Oben eine **Live-Suche** über alle Tabellen und Spalten des Workspace, darunter der **Schema-Baum**. Ausgewählt wird eine **Spalte** — damit stehen Ziel-Tabelle und Ziel-Spalte in einem Schritt fest. Der Generator **Fremdschlüssel** wird dabei automatisch zugewiesen.

> **Wichtig:** Die **erste** FK-Spalte einer Tabelle ist die *treibende*. Sie bestimmt zusammen mit der Kardinalität aus dem Projekt, wie viele Datensätze die Tabelle bekommt. Jede weitere FK-Spalte zieht nur Werte.

### Generator wählen und konfigurieren

Die Auswahlliste in der Spalte „Spaltengenerator“ bietet alle eingebauten und alle im Workspace gefundenen eigenen Generatoren. Der **Stift** daneben öffnet den Parameter-Dialog:

![Parameter-Dialog eines Generators](images/table-editor-generator-dialog.png)

Danach zeigt die Zelle den Anzeige-Text der Konfiguration, z. B. `Random Int: 1 … 100`. Ohne Generator greift ein sinnvoller Standard je Datentyp.

Ein Parameterwert muss kein fester Wert sein — er darf **andere Spalten derselben Tabelle** als `{spalte}` referenzieren und unterscheidet sich dann von Datensatz zu Datensatz:

![Parameter mit Spaltenreferenz](images/table-editor-param-template.png)

Damit bekommt zum Beispiel jeder Datensatz eine Faker-Locale passend zu seinem Land (`locale` = `{locale_code}`) oder eine eigene Obergrenze (`max` = `{kreditrahmen}`). Details unter [Generatoren](Generatoren#parameter-aus-anderen-spalten-spalte).

### Vorschau: 20 Datensätze auf Knopfdruck

![Vorschau-Dialog mit 20 generierten Datensätzen](images/table-editor-vorschau.png)

Der **Vorschau-Knopf** in der Toolbar erzeugt 20 Datensätze mit der aktuellen Konfiguration — inklusive aller referenzierten Tabellen — über denselben Python-Läufer wie der echte Lauf. Die Vorschau braucht **kein Projekt**: Sie nutzt die in VS Code aktive Python-Umgebung. Geschrieben wird nichts.

Gut zu erkennen ist dabei die **Zeilen-Konsistenz** der Nachschlagelisten: Ein Kunde mit Land „CH“ bekommt aus derselben Listenzeile die Währung „CHF“.

> **Hinweis:** Die Anzahl zu erzeugender Datensätze gehört bewusst **nicht** zur Tabellendefinition, sondern wird je Testdatenprojekt festgelegt.

## 5. Nachschlagelisten (`.lkp`)

Eine Nachschlageliste ist eine gewichtete Wertetabelle, aus der der Nachschlagelisten-Generator und eigene Generatoren ziehen. Anlegen über **„Datenschmiede: Neue Nachschlageliste erstellen…“**.

![Lookup Editor, Übersicht mit Verteilungs-Diagramm](images/lookup-editor-uebersicht.png)

Der **Übersicht**-Tab zeigt Name, Beschreibung und ein **Verteilungs-Diagramm** — ein Balken je Zeile, skaliert relativ zum größten Gewicht.

![Lookup Editor, Werte-Grid](images/lookup-editor-werte.png)

Der **Werte**-Tab ist ein Grid mit beliebig vielen Wertespalten und der festen **Gewichtsspalte** am Ende. Spalten werden über ihre Kopfzelle umbenannt; die Phantom-Kopfzelle **„+ Neue Spalte“** legt beim Tippen eine neue an. Die Gewichte sind frei — gezogen wird proportional, die Summe muss nicht 100 ergeben.

**Zeilen-Konsistenz:** Je Datensatz wird **eine Zeile** gezogen. Alle Spalten, die aus derselben Liste ziehen, lesen dieselbe Zeile — auch über FK-verbundene Tabellen hinweg.

Eine Liste kann auch **führend** für eine Tabelle sein: Die Tabelle bekommt dann genau einen Datensatz je Listenzeile, jede Zeile genau einmal. So wird eine vorgegebene Schlüsselliste zur Grundlage des Modells.

## 6. Eigene Generatoren schreiben (`.tdgen`)

Reichen die eingebauten Generatoren nicht, entsteht über **„Datenschmiede: Neuen Generator erstellen…“** eine `.tdgen`-Datei. Sie öffnet als **echtes VS-Code-Notebook** — mit Monaco-Editoren je Zelle und einem **persistenten Python-Prozess je Notebook** als Kernel; Variablen, Importe und Funktionen bleiben zwischen Zell-Ausführungen erhalten, wie in Jupyter.

![Generator-Notebook mit Kopfzelle und parameters()-Zelle](images/generator-notebook.png)

Der Aufbau von oben nach unten:

1. **Markdown-Kopfzelle**: `# Name` plus Beschreibung — der Name ist die Kennung, unter der der Generator im Table Editor als `custom:<name>` erscheint
2. **`parameters()`-Zelle**: gibt die Parameterdefinitionen als Liste von Dicts zurück
3. **Scratch-Zelle**: Testwerte (`params = {…}`, `n = 10`) — der echte Lauf ignoriert sie
4. die **Methoden-Zellen**: `generate` (Pflicht), `parse_params`, `display_value`, `validate`

Das Ausführen einer Methoden-Zelle definiert die Methode *und* ruft sie mit den aktuellen Testwerten auf; das Ergebnis erscheint direkt darunter:

![Ausgeführte generate-Zelle mit Ergebnis](images/generator-notebook-generate.png)

Die vollständige `ctx`-API und alle Beispiele stehen unter [Generatoren](Generatoren).

## 7. Das Ausgabeformat festlegen

In der Karte **Ausgabe** des Übersicht-Tabs steht, wie die Tabelle geschrieben wird: **CSV**, **Excel**, **JSON**, **XML**, **feste Satzlänge**, **temporäre Tabelle** (wird erzeugt, aber nicht geschrieben) oder ein **eigener Dateigenerator**.

Der **Dateiname** ist ein Tag-Feld: fester Text frei editierbar, dynamische Teile wie Datum, Zeitstempel, Schema oder Datensatzanzahl als klickbare Tags.

JSON, XML und feste Satzlänge bringen einen zusätzlichen Tab mit, in dem der Aufbau der Datei beschrieben wird — die verschachtelte Zielstruktur bzw. der Satzaufbau mit Position, Breite und Ausrichtung je Feld:

![Tab „Satzaufbau“ bei fester Satzlänge](images/table-editor-satzaufbau.png)

Der **Play-Knopf in der Editor-Titelleiste** (<kbd>Strg</kbd>+<kbd>F5</kbd>) erzeugt daraus 20 Datensätze als **fertige Datei** und öffnet sie als ungespeicherten Editor:

![Datei-Vorschau als ungespeicherter Editor](images/table-editor-datei-vorschau.png)

Alle Einstellungen je Dateityp stehen unter [Ausgabeformate](Ausgabeformate).

## 8. Testdatenprojekt anlegen und laufen lassen (`.tdproject`)

Ein Testdatenprojekt bündelt eine Auswahl von Tabellen mit Datensatzanzahl, verknüpftem Python-Interpreter und Ausgabeordner. Anlegen über **„Datenschmiede: Neues Testdatenprojekt erstellen…“**.

### Tab „Übersicht“

![Projekt-Editor, Übersicht-Tab](images/projekt-editor-uebersicht.png)

- **Python-Interpreter**: Status samt Version und **„Ändern…“**-Knopf. Öffnet man ein Projekt ohne verknüpften Interpreter, fragt die Extension aktiv danach
- **Zusätzliche Python-Pakete**: eine `requirements.txt` mit dem, was eigene Generatoren über `pandas`/`numpy` hinaus brauchen. Vor jedem Lauf wird der Interpreter dagegen geprüft
- **Ausgabeordner** als Tag-Feld, z. B. `output/webshop_{date}`
- **„Generierte Dateien“**: je Tabelle die Dateiname-Vorlage und die berechnete Datensatzanzahl — bei referenzierten Tabellen die Kardinalität entlang der FK-Kette multipliziert (`2.000 × 1..5 → 2.000..10.000`)

### Tab „Tabellen“

![Projekt-Editor, Tabellen-Tab](images/projekt-editor-tabellen.png)

Alle Tabellen des Workspace als Baum, gruppiert nach den Segmenten ihres Schemas. Ein Suchfeld filtert live.

- **Checkbox**: Auswählen nimmt alle über Fremdschlüssel und Generator-Referenzen (rekursiv) benötigten Tabellen automatisch mit. Benötigte Tabellen lassen sich nicht abwählen, solange eine andere ausgewählte sie referenziert — so bleibt jede FK-Spalte auflösbar
- **Datensätze**: **primäre** Tabellen (ohne ausgehenden Fremdschlüssel) bekommen eine feste Gesamtanzahl; **referenzierte** die Anzahl **je Datensatz** der referenzierten Tabelle — als feste Zahl (`5`) oder Bereich (`1..3`)

### Tab „ER-Diagramm“

![Projekt-Editor, ER-Diagramm](images/projekt-editor-diagramm.png)

Zeigt die Beziehungen spaltengenau, mit der Kardinalität am Pfeil und der Datensatzanzahl im Kasten — geschätzt aus der Konfiguration und, nach dem ersten Lauf, tatsächlich gezählt. Ein Klick auf einen Kasten öffnet die zugehörige `.td`-Datei.

### Der Lauf

![Generator-Lauf mit Fortschrittsanzeige und Protokoll](images/generator-lauf.png)

Während des Laufs erscheint eine **abbrechbare Benachrichtigung** mit Fortschrittsbalken, und das **Lauf-Protokoll** im Ausgabekanal „Datenschmiede“ schreibt live mit: je Tabelle die Spalten mit Häkchen, Datensatzzahlen und geschriebene Dateien — inklusive `ctx.log`-Ausgaben eigener Generatoren und vollständiger Python-Tracebacks im Fehlerfall.

Das Ergebnis: eine Datei je Tabelle gemäß ihrer Ausgabe-Konfiguration im aufgelösten Ausgabeordner.

## 9. Fehler finden: die Problems-Ansicht

Eine Workspace-weite Hintergrund-Prüfung validiert **alle** Datenschmiede-Dateien — auch die, die in keinem Editor geöffnet sind — und trägt Probleme mit Sprungziel in VS Codes **Problems-Ansicht** ein (<kbd>Strg</kbd>+<kbd>Umschalt</kbd>+<kbd>M</kbd>).

![Problems-Ansicht mit Datenschmiede-Meldungen](images/problems.png)

Gemeldet werden unter anderem fehlende FK-Ziele, ungültige Generator-Parameter, `{spalte}`-Platzhalter auf nicht existierende Spalten, Referenzen auf umbenannte oder gelöschte Dateien, zyklische Referenzen, fehlende Gewichte, Python-Syntaxfehler in `.tdgen`-Zellen und kaputtes TOML/CSV mit genauer Zeile und Spalte.

**Wichtig für die tägliche Arbeit:** Dateien dürfen umbenannt und verschoben werden, ohne dass Referenzen brechen — referenziert wird über logische Namen. Wird dagegen ein *Name* geändert oder eine Datei gelöscht, melden alle betroffenen Stellen das sofort.

## 10. Tipps

- **Rohtext bearbeiten:** Jede Datei lässt sich per Rechtsklick auf den Tab → **„Reopen Editor With…“ → Text Editor** als Klartext öffnen — z. B. um kaputtes TOML zu reparieren oder Änderungen im Git-Diff zu prüfen.
- **Git-Diffs bleiben klein:** Alle Editoren schreiben ihre Dateien in einem festen, diff-freundlichen Layout.
- **Vorschau statt Testlauf:** Beide Vorschauen funktionieren jederzeit ohne Projekt — ideal beim Feilen an Generator-Parametern oder am Satzaufbau.
- **Temporäre Tabellen für Wertevorräte:** Eine Tabelle, aus der nur andere ziehen, braucht keine Datei zu schreiben.
- **Beschreibungen nutzen:** Markdown-Beschreibungen an Tabellen, Spalten, Listen und Generatoren sind die eingebaute Dokumentation des Datenmodells — sie erscheinen auch in Tooltips und Auswahllisten. Das Beispielprojekt macht es vor.
- **Bei großen Läufen `duckdb` installieren:** Das senkt den Spitzenspeicher deutlich, siehe [Performance](Performance).
