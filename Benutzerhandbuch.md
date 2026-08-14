Dieses Handbuch führt Schritt für Schritt von der Installation bis zum fertigen CSV. Die Screenshots zeigen das mitgelieferte Beispielprojekt **„Webshop Demo“** (VS Code in englischer Anzeigesprache; mit installiertem deutschen Sprachpaket erscheinen alle Beschriftungen der Extension auf Deutsch).

## 1. Installation & Voraussetzungen

**Benötigt werden:**

1. **VS Code** ab Version 1.125
2. Die **Python-Extension** `ms-python.python` — Datenschmiede deklariert sie als Abhängigkeit; beim regulären Marketplace-Install wird sie automatisch mitinstalliert
3. **Python 3.10 oder neuer** mit den Paketen `pandas` und `numpy`; für den Faker-Generator zusätzlich `faker`

```bash
pip install pandas numpy faker
```

Fehlt eine Python-3.10+-Installation, weist die Extension beim Aktivieren einmal pro Sitzung darauf hin und verlinkt auf [python.org](https://www.python.org/downloads/). Fehlende Pakete meldet der Generator-Lauf später mit **Ein-Klick-Installation** in einem sichtbaren Terminal — vorab muss also nichts weiter eingerichtet werden.

**Aus dem Quellcode** (solange die Extension nicht im Marketplace liegt):

```bash
git clone https://github.com/m-lange/datenschmiede.git
cd datenschmiede
npm install
npm run package
```

Anschließend den Ordner in VS Code öffnen und mit **F5** („Extension ausführen“) ein Extension-Development-Host-Fenster starten. In diesem Profil muss `ms-python.python` installiert sein (bei einem frischen Profil ggf. einmalig manuell).

## 2. Schnellstart: das Beispielprojekt

Der Ordner [`samples/`](https://github.com/m-lange/datenschmiede/tree/main/samples) enthält das durchgängige Beispielprojekt **„Webshop Demo“**: fünf Tabellen in zwei Namensräumen (`shop.core` und `shop.sales`) mit Fremdschlüssel-Ketten über drei Ebenen, drei Nachschlagelisten und sieben benutzerdefinierte Generatoren.

```mermaid
erDiagram
    customers ||--o{ orders : "1..5 je Kunde"
    orders ||--o{ order_items : "1..4 je Bestellung"
    orders ||--|| shipments : "genau 1 je Bestellung"
    products ||--o{ order_items : "referenziert"

    customers {
        string id PK "CUST-000001, sequential_id"
        string country "Nachschlageliste countries"
    }
    products {
        string sku PK "SKU-…"
    }
    orders {
        string id PK "ORD-001000"
        string customer_id FK "treibende FK-Spalte"
        string currency "gleiche Listen-Zeile wie country"
    }
    order_items {
        string id PK
        string order_id FK
        string product_sku FK
    }
    shipments {
        string id PK
        string order_id FK
        string tracking_code "ctx.table(...)"
    }
```

**So probiert man es aus:**

1. Den Ordner `samples/` in VS Code öffnen
2. `webshop-demo.tdproject` anklicken — der Projekt-Editor öffnet sich
3. Auf **„Testdaten generieren“** klicken (grüner Knopf im Übersicht-Tab oder Run-Knopf in der Editor-Titelleiste)
4. Die fertigen CSV-Dateien liegen danach unter `samples/output/webshop_<datum>/`

Jede Beispieldatei erklärt in ihrer Beschreibung selbst, welche Funktion sie demonstriert — die Dateien sind damit gleichzeitig die Tour durch die Extension.

## 3. Eine Tabelle definieren (`.td`)

Neue Tabellen entstehen über den Befehl **„Datenschmiede: Neue Tabelle erstellen…“** (Befehlspalette `Strg+Umschalt+P` oder Rechtsklick im Explorer). Jede `.td`-Datei beschreibt **eine Tabelle** und öffnet als grafischer Editor mit zwei Tabs.

### Tab „Übersicht“: Identität und Ausgabe

![Tabellen-Editor, Übersicht-Tab](images/table-editor-uebersicht.png)

- **Name** und **Schema** bilden zusammen die logische Identität `schema.name` (z. B. `shop.sales.orders`), über die andere Dateien die Tabelle referenzieren. Die Datei darf jederzeit umbenannt oder verschoben werden — Referenzen zeigen auf den logischen Namen, nicht auf den Pfad.
- **Beschreibung**: unterstützt Markdown (fett, kursiv, Code, Links, Listen), wird gerendert angezeigt und per Klick als Rohtext bearbeitet. Das gilt für Beschreibungen überall in der Extension.
- Karte **„Ausgabe“**:
  - **Dateiname** als Tag-Feld: fester Text frei editierbar, dynamische Teile als klickbare Tags — Datum, Uhrzeit, Zeitstempel, Schema, Tabellenname, Datensatzanzahl oder der Wert einer Spalte aus dem ersten generierten Datensatz. Über **„Dynamischen Wert einfügen“** kommen Tags hinzu, ein Klick auf ein Tag entfernt es. Bleibt das Feld leer, gilt `schema_tabelle`.
  - **Dateityp** (vorerst CSV) mit Spaltentrenner, Option „jeden Wert in doppelte Anführungszeichen“, Dezimaltrenner, Datums-/Zeitstempelformat, Kopfzeile und Encoding.

### Tab „Spalten“: das Spalten-Grid

![Tabellen-Editor, Spalten-Grid](images/table-editor-spalten.png)

Eine Zeile je Spalte mit:

| Feld | Bedeutung |
| --- | --- |
| **Name** | Spaltenname in der Ausgabe |
| **Datentyp** | `string`, `integer`, `decimal`, `date`, `uuid`, `email`, … |
| **Beschreibung** | Markdown, einzeilig mit Ellipsis |
| **PK / FK** | Checkboxen für Primär-/Fremdschlüssel |
| **Referenzierte Tabelle / Spalte** | nur bei FK aktiv; Auswahl aus dem Workspace, angezeigt als `schema.name`; Selbst-Referenzen sind gesperrt |
| **Spaltengenerator** | welcher Generator die Werte erzeugt (siehe unten) |

Zeilen lassen sich hinzufügen, verschieben und entfernen. Spaltenbreiten passen sich dem Inhalt an und sind per Ziehgriff einstellbar — die Einstellung wird geräteweit gemerkt.

**Generator wählen und konfigurieren:** Die Auswahlliste in der Spalte „Spaltengenerator“ bietet alle eingebauten und alle im Workspace gefundenen benutzerdefinierten Generatoren an. Der **Stift** daneben öffnet den Parameter-Dialog mit je Parametertyp passendem Eingabefeld; danach zeigt die Zelle den Anzeige-Text der Konfiguration, z. B. `Random Int: 1 … 100` oder `sequential_id (prefix: ORD-, start: 1000, digits: 6)`. Ohne Generator greift ein sinnvoller Standard je Datentyp (laufende Nummer, UUID4, Zufallsdatum, …).

**Fremdschlüssel:** Beim Anhaken der FK-Checkbox wird der Generator **Fremdschlüssel** automatisch und fest zugewiesen — er zieht Werte aus der referenzierten Spalte. Die erste FK-Spalte einer Tabelle ist die *treibende* FK-Spalte: sie bestimmt zusammen mit der Kardinalität des Projekts die Datensatzanzahl.

### Vorschau: 20 Datensätze auf Knopfdruck

![Vorschau-Dialog mit 20 generierten Datensätzen](images/table-editor-vorschau.png)

Der **Vorschau-Knopf** in der Toolbar erzeugt 20 Datensätze mit der aktuellen Konfiguration — inklusive aller referenzierten Tabellen — über denselben Python-Läufer wie der echte Lauf und zeigt sie als Tabelle im Dialog. Die Vorschau braucht **kein Projekt**: sie nutzt die in VS Code aktive Python-Umgebung (3.10+). Geschrieben wird dabei nichts.

Im Screenshot gut zu erkennen: fortlaufende Bestellnummern (`ORD-001000`, …), Fremdschlüssel auf Kunden, gewichtete Status-Werte und die **Zeilen-Konsistenz** der Nachschageliste — polnische Kunden (`PL`) bekommen `PLN`, alle anderen die Währung ihrer Listen-Zeile.

> **Hinweis:** Die Anzahl zu erzeugender Datensätze gehört bewusst **nicht** zur Tabellendefinition, sondern wird je Testdatenprojekt festgelegt.

## 4. Nachschlagelisten (`.lkp`)

Eine Nachschlageliste ist eine gewichtete Wertetabelle (z. B. Länder mit Währung und Verteilungs-Gewicht), aus der der Nachschlagelisten-Generator und benutzerdefinierte Generatoren ziehen. Anlegen über **„Datenschmiede: Neue Nachschlageliste erstellen…“**.

### Tab „Übersicht“ mit Verteilungs-Diagramm

![Lookup-Editor, Übersicht mit Verteilungs-Diagramm](images/lookup-editor-uebersicht.png)

- **Name**: darüber wird die Liste referenziert (nicht über den Dateipfad)
- **Beschreibung**: Markdown, wie überall
- **Verteilungs-Diagramm**: ein Balken je Zeile, skaliert relativ zum größten Gewicht — die Verteilung ist auf einen Blick prüfbar

### Tab „Werte“: das Werte-Grid

![Lookup-Editor, Werte-Grid mit Gewichtsspalte](images/lookup-editor-werte.png)

- Beliebig viele **Wertespalten**, die feste **Gewichtsspalte** steht immer am Ende
- Spalten werden direkt über ihre Kopfzelle umbenannt; die Phantom-Kopfzelle **„+ Neue Spalte“** legt beim Tippen eine neue an
- Die Gewichte sind frei — auch über 100 % in Summe; die Summenzeile zeigt den Gesamtwert rein informativ. Gezogen wird immer proportional; nur leere oder ungültige Gewichte werden als Problem gemeldet

**Zeilen-Konsistenz:** Je Datensatz wird **eine Zeile** der Liste gezogen — alle Spalten, die aus derselben Liste ziehen, lesen dieselbe Zeile. Das gilt auch über FK-verbundene Tabellen hinweg: zieht der Kunde das Land „CH“, bekommt seine Bestellung aus derselben Listen-Zeile die Währung „CHF“.

## 5. Eigene Generatoren schreiben (`.tdgen`)

Reichen die eingebauten Generatoren nicht, entsteht über **„Datenschmiede: Neuen Generator erstellen…“** ein benutzerdefinierter Generator: eine `.tdgen`-Datei, die als **echtes VS-Code-Notebook** öffnet — mit Monaco-Editoren je Zelle (Python-Highlighting, IntelliSense) und einem **persistenten Python-Prozess je Notebook** als Kernel. Variablen, Importe und Funktionen bleiben zwischen Zell-Ausführungen erhalten, wie in Jupyter.

![Generator-Notebook mit Markdown-Kopf und parameters()-Zelle](images/generator-notebook.png)

Der Aufbau von oben nach unten:

1. **Markdown-Kopfzelle**: `# Name` plus Beschreibung — der Name ist die Kennung, unter der der Generator im Tabellen-Editor als `custom:<name>` erscheint
2. **`parameters()`-Zelle**: gibt die Parameterdefinitionen als Literal-Liste von Dicts zurück (`name`, `type`, `description`, optional `choices`, `required`). Als Typen stehen die Spaltentypen plus `lookup`/`table`/`column`/`own_column` zur Verfügung. Beim Speichern leitet der Serializer daraus die `[[parameters]]`-Blöcke der Datei ab — der Code selbst bleibt verbatim erhalten
3. **Scratch-Zelle**: Testwerte (`params = {…}`, `n = 10`) und freie Experimente — der echte Lauf ignoriert sie
4. Die vier **Methoden-Zellen** — das Ausführen einer Zelle definiert die Methode *und* ruft sie automatisch mit den aktuellen Testwerten auf; das Ergebnis erscheint nativ unter der Zelle:

| Methode | Pflicht | Aufgabe |
| --- | --- | --- |
| `generate(params, n, ctx) -> pandas.Series` | ja | erzeugt die Werte |
| `parse_params(params)` | nein | wandelt die String-Parameter in typisierte Werte |
| `display_value(params)` | nein | kompakte Zusammenfassung für Lauf-Protokoll und Vorschau |
| `validate(params)` | nein | eigene Prüfungen — Warnungen erscheinen an den konfigurierten Spalten in der Problems-Ansicht |

![Generator-Notebook: ausgeführte generate-Zelle mit IBAN-Ausgabe](images/generator-notebook-generate.png)

Im Screenshot der Beispiel-Generator `iban`: die `generate`-Zelle wurde ausgeführt und zeigt direkt darunter zehn IBANs mit gültigen Prüfziffern, erzeugt aus den Testwerten der Scratch-Zelle.

### Das `ctx`-Objekt

In `generate` steht `ctx` mit folgenden Zugriffen bereit:

| Zugriff | Liefert |
| --- | --- |
| `ctx.rng` | numpy-Zufallsgenerator |
| `ctx.pd` / `ctx.np` | pandas / numpy |
| `ctx.faker(locale)` | Faker-Instanz je Locale |
| `ctx.column("name")` | Werte einer anderen Spalte derselben Tabelle |
| `ctx.table("label", "spalte")` | Werte einer Spalte einer anderen Tabelle |
| `ctx.related("fk_spalte", "spalte")` | zeilengenauer Join über eine FK-Spalte, auch mehrstufig: `related("order_id.customer_id", "country")` |
| `ctx.lookup("liste", "spalte")` | rohe Werte einer Nachschlageliste |
| `ctx.lookup_value("liste", "spalte")` | ein Wert je Datensatz aus der **konsistent gezogenen** Listen-Zeile |
| `ctx.log(...)` | schreibt ins Lauf-Protokoll (Output-Channel „Datenschmiede“) |

Die Beispiele unter [`samples/generators/`](https://github.com/m-lange/datenschmiede/tree/main/samples/generators) decken alle Muster ab — von vektorisierten Sequenzen (`sequential_id`) über tabellenübergreifende Referenzen (`tracking_code`) und Aggregationen (`related_sum`) bis zu Prüfziffern-Generatoren mit eigener `validate`-Prüfung (`iban`, `lei`).

## 6. Testdatenprojekt anlegen und laufen lassen (`.tdproject`)

Ein Testdatenprojekt bündelt eine Auswahl von Tabellen mit Datensatzanzahl je Tabelle, verknüpftem Python-Interpreter und Ausgabeordner. Anlegen über **„Datenschmiede: Neues Testdatenprojekt erstellen…“**.

### Tab „Übersicht“

![Projekt-Editor, Übersicht-Tab](images/projekt-editor-uebersicht.png)

- **Python-Interpreter**: Status samt Version und **„Ändern…“**-Knopf. Öffnet man ein Projekt ohne verknüpften Interpreter, fragt die Extension aktiv danach; die Auswahl wird in der Projektdatei gespeichert und beim Öffnen neu aufgelöst — mit Warnung, falls der Pfad nicht mehr existiert oder zu alt ist. Auch über den Befehl **„Datenschmiede: Python-Interpreter auswählen…“** erreichbar.
- **Ausgabeordner** als Tag-Feld: fester Text (auch per Ordner-Auswahldialog) plus Variablen wie Datum, Uhrzeit, Zeitstempel und Projektname, z. B. `output/webshop_{date}`. Relative Pfade beziehen sich auf den Ordner der Projektdatei; leer gilt `output`.
- **„Generierte Dateien“**: je ausgewählter Tabelle die Dateiname-Vorlage und die aus der Konfiguration **berechnete Datensatzanzahl** — bei referenzierten Tabellen wird die Kardinalität entlang der FK-Kette multipliziert (z. B. `25.000 × 1..5 → 25.000..125.000`).

### Tab „Tabellen“

![Projekt-Editor, Tabellen-Tab mit Namensraum-Baum](images/projekt-editor-tabellen.png)

Alle `.td`-Tabellen des Workspace als Baum, gruppiert nach den **Punkt-getrennten Segmenten ihres Schemas** (nicht nach Ordnerstruktur) — `shop.core` und `shop.sales` ergeben hier den Baum `shop → core/sales`. Ein Suchfeld filtert live; das Kontextmenü eines Namensraums bietet „Alle auswählen/abwählen“ und „Alle auf-/zuklappen“.

- **Checkbox**: Auswählen nimmt alle über Fremdschlüssel und Generator-Referenzen (rekursiv) benötigten Tabellen automatisch mit. Benötigte Tabellen lassen sich nicht abwählen, solange eine andere ausgewählte sie referenziert (im Screenshot ausgegraut) — so bleibt jede FK-Spalte auflösbar.
- **Datensätze**: **primäre** Tabellen (ohne ausgehenden Fremdschlüssel) bekommen eine feste Gesamtanzahl; **referenzierte** Tabellen die Anzahl **je Datensatz** der referenzierten Tabelle — als feste Zahl (`5`) oder Bereich (`1..3`).

### Der Lauf

![Generator-Lauf mit Fortschrittsanzeige und Protokoll](images/generator-lauf.png)

Gestartet wird über den **Run-Knopf** in der Editor-Titelleiste, den grünen Start-Knopf im Übersicht-Tab oder den Befehl **„Datenschmiede: Testdaten generieren“**. Während des Laufs:

- erscheint eine **abbrechbare Benachrichtigung** mit Fortschrittsbalken (unten rechts),
- schreibt das **Lauf-Protokoll** im Output-Channel „Datenschmiede“ live mit: je Tabelle die Spalten mit Häkchen, Datensatzzahlen und die geschriebenen Dateien — inklusive `ctx.log`-Ausgaben eigener Generatoren und vollständiger Python-Tracebacks im Fehlerfall,
- werden fehlende Python-Pakete mit **Ein-Klick-Installation** in einem sichtbaren Terminal gemeldet.

Das Ergebnis: eine CSV-Datei je Tabelle gemäß ihrer Ausgabe-Konfiguration im aufgelösten Ausgabeordner des Projekts.

## 7. Fehler finden: die Problems-Ansicht

Eine Workspace-weite Hintergrund-Prüfung validiert **alle** Datenschmiede-Dateien — auch die, die in keinem Editor geöffnet sind — und trägt Probleme mit Sprungziel in VS Codes **Problems-Ansicht** ein (`Strg+Umschalt+M`). Die Editoren markieren dieselben Probleme zusätzlich direkt am Feld.

Gemeldet werden unter anderem:

- fehlende oder nicht (mehr) existierende FK-Ziele,
- fehlende oder ungültige Generator-Parameter,
- Referenzen auf umbenannte oder gelöschte Tabellen, Spalten, Nachschlagelisten und Generatoren,
- zyklische Referenzen,
- fehlende Gewichte in Nachschlagelisten,
- Python-Syntaxfehler in `.tdgen`-Code-Zellen,
- kaputtes TOML/CSV mit genauer Zeile/Spalte.

**Wichtig für die tägliche Arbeit:** Dateien dürfen umbenannt und verschoben werden, ohne dass Referenzen brechen — referenziert wird über logische Namen (`schema.name`, Listenname, `custom:<name>`). Wird dagegen ein *Name* geändert oder eine Datei gelöscht, melden alle betroffenen Stellen das sofort als Problem.

## 8. Tipps

- **Rohtext bearbeiten:** Jede Datei lässt sich per Rechtsklick auf den Tab → **„Reopen Editor With…“** → **Text Editor** als Klartext öffnen — z. B. um kaputtes TOML zu reparieren oder Änderungen im git-Diff zu prüfen.
- **Git-Diffs bleiben klein:** Alle Editoren schreiben ihre Dateien in einem festen, diff-freundlichen Layout.
- **Vorschau statt Testlauf:** Die 20-Datensätze-Vorschau im Tabellen-Editor funktioniert jederzeit ohne Projekt — ideal beim Feilen an Generator-Parametern.
- **Beschreibungen nutzen:** Markdown-Beschreibungen an Tabellen, Spalten, Listen und Generatoren sind die eingebaute Dokumentation des Datenmodells — das Beispielprojekt macht es vor.
