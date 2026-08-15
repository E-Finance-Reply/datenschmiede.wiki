Alle Funktionen im Detail. Der schrittweise Einstieg steht im [Benutzerhandbuch](Benutzerhandbuch), die Ausgabeseite unter [Ausgabeformate](Ausgabeformate), die Generatoren unter [Generatoren](Generatoren), die Dateisyntax unter [Dateiformate](Dateiformate).

## Konzept

Datenschmiede erzeugt **synthetische Testdaten** aus fünf Arten von Klartext-Dateien, für die die Extension grafische Editoren mitbringt:

| Datei | Inhalt | Editor |
| --- | --- | --- |
| `.td` | eine Tabellendefinition | Table Editor (Webview, 2–3 Tabs) |
| `.lkp` | eine Nachschlageliste | Lookup Editor (Webview, 2 Tabs) |
| `.tdgen` | ein Spaltengenerator (Python) | Notebook mit Python-Kernel |
| `.filegen` | ein Dateigenerator (Python) | Notebook mit Python-Kernel |
| `.tdproject` | ein Testdatenprojekt | Projekt-Editor (Webview, 3 Tabs) |

Drei Eigenschaften ziehen sich durch alles:

- **Referenzen über logische Namen.** Tabellen werden als `schema.name` referenziert, Nachschlagelisten über ihren Namen, Generatoren als `custom:<name>` — nie über Dateipfade. Dateien dürfen umbenannt und verschoben werden; wird dagegen ein *Name* geändert oder eine Datei gelöscht, melden alle betroffenen Stellen das als Problem.
- **Klartext, git-freundlich.** Unter der Haube sind alle Dateien TOML bzw. CSV in einem festen Layout. Per Rechtsklick auf den Tab → **„Reopen Editor With…“ → Text Editor** lässt sich jede als Rohtext bearbeiten.
- **Markdown überall.** Beschreibungen an Tabellen, Spalten, Listen, Generatoren und Projekten werden gerendert angezeigt und per Klick als Rohtext bearbeitet — sie sind die eingebaute Dokumentation des Datenmodells und erscheinen auch in Tooltips und Auswahllisten.

## Die Seitenleiste

Die Extension bringt einen eigenen Eintrag in der **Aktivitätsleiste** mit vier Ansichten über den ganzen Workspace:

![Seitenleiste mit den vier Ansichten](images/sidebar.png)

| Ansicht | Zeigt |
| --- | --- |
| **Projekte** | alle `.tdproject`-Dateien |
| **Schema** | alle Tabellen, verschachtelt nach den punktgetrennten Segmenten ihres `schema`-Felds |
| **Nachschlagelisten** | alle `.lkp`-Dateien |
| **Generatoren** | alle `.tdgen`- und `.filegen`-Dateien, am Symbol unterscheidbar |

Beschriftet wird mit dem Namen **aus** der Datei, nicht mit dem Dateinamen — der steht im Tooltip, unter der gerendert dargestellten Beschreibung. Ein Klick öffnet die Datei im passenden Editor. Eine Datei mit kaputtem TOML hat keinen Namen; sie erscheint mit Warnsymbol und Pfad, damit sie sich öffnen und reparieren lässt.

Die **Schema-Ansicht** hat zusätzlich einen **Filter** (Trichter in der Titelleiste) und **„Alle aufklappen“**. Der Filter läuft gegen den vollen logischen Namen, sodass sowohl `shop` als auch `kunden` die Tabelle `shop.core.kunden` findet; ist er aktiv, steht er in der Titelzeile der Ansicht — eine gefilterte Ansicht soll nicht wie der ganze Workspace aussehen.

## Tabellen (`.td`)

Jede `.td`-Datei beschreibt **eine Tabelle** und öffnet als Editor mit zwei Tabs; die Dateitypen JSON, XML und feste Satzlänge bringen je einen dritten mit (siehe [Ausgabeformate](Ausgabeformate)).

### Tab „Übersicht“

**Schema**, **Name** und **Beschreibung** bilden die Identität. Dazu die Karte **Ausgabe** mit Dateiname, Dateityp und dessen Einstellungen — im Detail unter [Ausgabeformate](Ausgabeformate).

Ebenfalls hier: die **führende Nachschlageliste** (siehe unten).

### Tab „Spalten“

![Spalten-Grid des Table Editors](images/table-editor-spalten.png)

Ein Grid mit einer Zeile je Spalte:

| Feld | Bedeutung |
| --- | --- |
| **Name** | Spaltenname in der Ausgabe |
| **Datentyp** | `string`, `text`, `integer`, `float`, `decimal`, `boolean`, `date`, `datetime`, `uuid`, `email`, … |
| **Beschreibung** | Markdown, einzeilig mit Ellipsis |
| **PK / FK** | Primär- und Fremdschlüssel |
| **Spaltengenerator** | welcher Generator die Werte erzeugt — siehe [Generatoren](Generatoren) |

Zeilen lassen sich hinzufügen, verschieben und entfernen; Spaltenbreiten passen sich dem Inhalt an und sind per Ziehgriff einstellbar (geräteweit gemerkt). Eine Spalte kann **verborgen** werden: Sie wird erzeugt und ist für Generatoren lesbar, landet aber nicht in der Ausgabedatei — praktisch für Hilfswerte, aus denen andere Spalten rechnen.

### Fremdschlüssel

Ein Klick auf die **FK-Checkbox** öffnet den Dialog **„Referenzierte Tabelle und Spalte“**:

![FK-Dialog mit Live-Suche und Schema-Baum](images/table-editor-fk-dialog.png)

Oben eine **Live-Suche** über alle Tabellen und Spalten des Workspace, darunter der **Schema-Baum** — Namensräume, darunter die Tabellen, darunter deren Spalten. Ausgewählt wird eine **Spalte**, womit Ziel-Tabelle und Ziel-Spalte in einem Schritt feststehen; die eigene Tabelle steht nicht zur Auswahl. Bricht man ab, ohne ein Ziel zu wählen, wird die Checkbox wieder abgewählt.

Geändert wird die Beziehung später über den **Stift neben dem Spaltengenerator**; der Fremdschlüssel-Generator zeigt das Ziel in seiner Anzeige (`Fremdschlüssel → shop.core.kunden.kunden_nr`).

Die **erste** FK-Spalte einer Tabelle ist die **treibende**: Sie bestimmt zusammen mit der Kardinalität des Projekts die Datensatzanzahl. Jede weitere FK-Spalte zieht nur Werte aus ihrer referenzierten Spalte.

### Führende Nachschlageliste

Im Übersicht-Tab lässt sich eine **führende Nachschlageliste** auswählen. Dann gilt für die Tabelle:

- sie bekommt **genau einen Datensatz je Zeile** der Liste — jede Zeile **genau einmal** und in Listenreihenfolge, nicht gezogen und nicht wiederholt
- die **Datensatzanzahl kommt aus der Liste**, nicht aus dem Projekt; im Projekt-Editor braucht die Tabelle deshalb kein Anzahl-Feld
- alle Nachschlage-Spalten dieser Tabelle lesen **dieselbe Listenzeile**, passen also innerhalb eines Datensatzes zusammen

Das ist der Weg, wenn eine **vorgegebene Liste von Schlüsseln** die Grundlage bilden soll — Geschäftspartner-IDs, Mandanten, Filialen: die Liste einmal pflegen, und alle abhängigen Tabellen hängen sich per Fremdschlüssel daran. Da jede Zeile genau einmal vorkommt, bleibt die Schlüsselspalte ein echter Primärschlüssel.

### Vorschauen

Zwei Vorschauen, beide über denselben Python-Läufer wie der echte Lauf, beide mit 20 Datensätzen inklusive aller referenzierten Tabellen, beide **ohne Projekt** (sie nutzen die in VS Code aktive Python-Umgebung):

- der **Vorschau-Knopf** in der Toolbar des Spalten-Tabs zeigt die **Werte** als Tabelle im Dialog
- der **Play-Knopf in der Editor-Titelleiste** (<kbd>Strg</kbd>+<kbd>F5</kbd>) erzeugt die **fertige Datei** und öffnet sie als ungespeicherten Editor — siehe [Datei-Vorschau](Ausgabeformate#datei-vorschau)

Die Anzahl zu erzeugender Datensätze gehört bewusst **nicht** zur Tabellendefinition, sondern wird je Testdatenprojekt festgelegt — außer bei einer führenden Nachschlageliste.

## Nachschlagelisten (`.lkp`)

Eine Nachschlageliste ist eine gewichtete Wertetabelle (z. B. Länder mit Währung und Verteilungs-Gewicht), aus der der Nachschlagelisten-Generator und eigene Generatoren (`ctx.lookup`/`ctx.lookup_value`) ziehen.

![Lookup Editor, Übersicht mit Verteilungs-Diagramm](images/lookup-editor-uebersicht.png)

**Tab „Übersicht“**: Name (darüber wird die Liste referenziert), Beschreibung und ein **Verteilungs-Diagramm** — ein Balken je Zeile, skaliert relativ zum größten Gewicht, sodass die Verteilung auf einen Blick prüfbar ist.

![Lookup Editor, Werte-Grid mit Gewichtsspalte](images/lookup-editor-werte.png)

**Tab „Werte“**: ein Grid mit beliebig vielen Wertespalten und der festen **Gewichtsspalte** am Ende. Spalten werden direkt über ihre Kopfzelle umbenannt; die Phantom-Kopfzelle **„+ Neue Spalte“** legt beim Tippen eine neue an. Die Gewichte sind frei (auch über 100 in Summe) — die Summenzeile zeigt den Gesamtwert rein informativ, gezogen wird immer proportional; nur leere oder ungültige Gewichte werden als Problem gemeldet. Die Werkzeugleiste bietet **„Gleichmäßig verteilen“** und **„Auf 100 % skalieren“**.

**Zeilen-Konsistenz** ist der Kern: Je Datensatz wird **eine Zeile** gezogen, und alle Spalten, die aus derselben Liste ziehen, lesen dieselbe Zeile — auch über FK-verbundene Tabellen hinweg. Zieht ein Kunde das Land „CH“, bekommt seine Bestellung aus derselben Zeile die Währung „CHF“.

## Testdatenprojekte (`.tdproject`)

Ein Testdatenprojekt bündelt eine Auswahl von Tabellen mit Datensatzanzahl je Tabelle, verknüpftem Python-Interpreter und Ausgabeordner — die Grundlage für den Generator-Lauf. Der Editor hat drei Tabs.

### Tab „Übersicht“

![Projekt-Editor, Übersicht](images/projekt-editor-uebersicht.png)

- **Python-Interpreter**: Status samt Version und **„Ändern…“**-Knopf
- **Zusätzliche Python-Pakete**: Pfad zu einer `requirements.txt` — siehe unten
- **Ausgabeordner** als Tag-Feld: fester Text (auch per Ordner-Auswahldialog) plus Variablen wie `{date}`, `{time}`, `{datetime}`, `{timestamp}` und `{project}`, z. B. `output/{project}_{datetime}`. Relative Pfade beziehen sich auf den Ordner der Projektdatei; leer gilt `output`
- der **Start-Knopf** des Laufs
- die Übersicht **„Generierte Dateien“**: je ausgewählter Tabelle die Dateiname-Vorlage und die aus der Konfiguration **berechnete Datensatzanzahl** — bei referenzierten Tabellen die Kardinalität entlang der FK-Kette multipliziert (z. B. `2.000 × 1..5 → 2.000..10.000`), daneben die tatsächlichen Zahlen des letzten Laufs

### Zusätzliche Python-Pakete

Eigene Generatoren dürfen mehr importieren als `pandas`/`numpy`. Welche Pakete das sind, steht in einer `requirements.txt`, die hier hinterlegt wird — relativ zur Projektdatei oder absolut, wahlweise über einen Dateiauswahl-Dialog.

**Vor** jedem Lauf wird der verknüpfte Interpreter dagegen geprüft (offline, über `importlib.metadata`); fehlt etwas, bricht der Lauf ab und bietet die Installation in einem sichtbaren Terminal an (`pip install -r …`) — installiert wird nichts von allein. Kommentare, `-r`-Verweise und URL-Einträge werden übersprungen; Versionsangaben, Extras und Umgebungsmarker (`paket[extra]>=1.0 ; python_version >= "3.10"`) versteht die Prüfung.

### Tab „Tabellen“

![Projekt-Editor, Tabellen-Tab](images/projekt-editor-tabellen.png)

Alle `.td`-Tabellen des Workspace als Baum-Tabelle, gruppiert nach den **punktgetrennten Segmenten ihres `schema`-Felds** (nicht nach Ordnerstruktur) — `ag.cor.sapbp` ergibt drei verschachtelte Namensraum-Ebenen. Ein Suchfeld filtert live nach Name, Namensraum oder Pfad; das Kontextmenü eines Namensraums bietet „Alle auswählen/abwählen“ und „Alle auf-/zuklappen“ für seinen Teilbaum.

Jede Tabellenzeile hat:

- eine **Checkbox**: Auswählen nimmt alle über Fremdschlüssel und Generator-Referenzen (rekursiv) benötigten Tabellen automatisch mit auf; benötigte Tabellen lassen sich nicht abwählen, solange eine andere ausgewählte sie noch referenziert — so bleibt jede FK-Spalte im Projekt auflösbar
- ein **Datensätze**-Feld, sobald sie ausgewählt ist: **primäre** Tabellen (ohne ausgehenden Fremdschlüssel) bekommen eine feste Gesamtanzahl (mit Tausendertrennzeichen angezeigt), **referenzierte** Tabellen die Anzahl **je Datensatz** der referenzierten Tabelle — als feste Zahl (`5`) oder Bereich (`1..3`). Tabellen mit führender Nachschlageliste brauchen kein Feld
- einen Knopf zum direkten **Öffnen** der `.td`-Datei

### Tab „ER-Diagramm“

![Projekt-Editor, ER-Diagramm](images/projekt-editor-diagramm.png)

Zeigt die ausgewählten Tabellen des Projekts als Diagramm: je Tabelle ein Kasten mit ihren **Schlüsselspalten** (jede PK, jede FK und jede von einer Kante referenzierte Zielspalte — nicht alle Spalten), verbunden durch die Fremdschlüssel-Kanten mit der **Kardinalität** am Pfeil. Im Kasten steht die Datensatzanzahl: die geschätzte Spanne aus der Konfiguration und, sobald das Projekt einmal gelaufen ist, die **tatsächliche** Zahl des letzten Laufs.

Das Layout ist vollautomatisch — referenzierte Tabellen links, referenzierende rechts —, die Ansicht read-only. Ein Klick auf einen Kasten öffnet die zugehörige `.td`-Datei. Alle Farben kommen aus dem VS-Code-Theme, helle wie dunkle Themes funktionieren also gleichermaßen.

### Python-Interpreter

Der Lauf braucht **Python 3.10 oder neuer** mit `pandas`/`numpy` (plus `faker` für den Faker-Generator und `openpyxl` für den Dateityp Excel). Optional, aber bei großen Projekten empfohlen: **`duckdb`** als Zwischenspeicher (siehe unten und [Performance](Performance)).

Die Extension nutzt die offizielle API der [Python-Extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python) (`ms-python.python`, als Abhängigkeit deklariert), statt selbst nach Interpretern zu suchen:

- Öffnet man ein Projekt ohne verknüpften Interpreter, fragt die Extension aktiv danach; die Auswahl wird in der Projektdatei gespeichert und beim Öffnen neu aufgelöst — inklusive Warnung, falls der Pfad nicht mehr existiert oder zu alt ist
- Auch direkt über **„Datenschmiede: Python-Interpreter auswählen…“** erreichbar
- Beim Aktivieren prüft die Extension einmal pro Sitzung, ob überhaupt eine Python-3.10+-Installation vorhanden ist, und verweist andernfalls auf [python.org](https://www.python.org/downloads/)

## Generator-Lauf

Gestartet wird über den **Run-Knopf** in der Editor-Titelleiste des Projekt-Editors, den Start-Knopf im Übersicht-Tab, den Befehl **„Datenschmiede: Testdaten generieren“** oder <kbd>Strg</kbd>+<kbd>F5</kbd>. Ohne offenen Projekt-Editor führt **„Datenschmiede: Testdaten generieren (Projekt auswählen)…“** zum selben Lauf; er fragt zuerst, welches `.tdproject` gemeint ist (bei genau einem entfällt die Frage).

![Lauf mit Fortschrittsanzeige und Protokoll](images/generator-lauf.png)

Ablauf:

1. **Reihenfolge bestimmen** — Tabellen topologisch nach Fremdschlüssel- und Generator-Referenzen, innerhalb einer Tabelle Spalte für Spalte (abhängige Spalten nach ihren Quellen, eigener Code zuletzt)
2. **Daten erzeugen** — vektorisiert über pandas/numpy; referenzierte Tabellen entstehen über die Kardinalität je Datensatz der referenzierten Tabelle, die treibende FK-Spalte gleich mit. Bei einer führenden Nachschlageliste ergibt sich die Anzahl stattdessen aus der Liste
3. **Schreiben** — eine Datei je Tabelle im konfigurierten Dateityp in den aufgelösten Ausgabeordner; temporäre Tabellen werden erzeugt, aber nicht geschrieben

Der Fortschritt erscheint als **abbrechbare Benachrichtigung** mit Fortschrittsbalken. Das vollständige Protokoll — Tabellen, Spalten mit Werteanzahl, `ctx.log`-Ausgaben, Python-Tracebacks — steht im Ausgabekanal **„Datenschmiede“**; dort steht auch, welcher Zwischenspeicher verwendet wird. Fehlende Python-Pakete werden mit Ein-Klick-Installation in einem sichtbaren Terminal gemeldet.

### Speicherverhalten

Fertige Tabellen wandern sofort aus dem Arbeitsspeicher in einen **Zwischenspeicher**: Nur die Tabelle, die gerade erzeugt wird, liegt vollständig im RAM; alles bereits Fertige wird spaltenweise zurückgelesen, wenn eine spätere Tabelle es braucht (FK-Ziehung, `ctx.table`, `ctx.related`, zeilentreue Nachschlage-Ziehungen über FK-Grenzen).

Ist das Python-Paket **`duckdb`** installiert, liegt dieser Zwischenspeicher in einer temporären DuckDB-Datenbank (nach dem Lauf gelöscht), sonst im Arbeitsspeicher. Zusätzlich arbeitet der Lauf **kettenweise in die Tiefe**: eine FK-Kette wird fertiggestellt, bevor die nächste beginnt, damit Elterntabellen früh freigegeben werden können. Gemessene Zahlen stehen unter [Performance](Performance).

## Validierung (Problems-Ansicht)

Eine Workspace-weite Hintergrund-Prüfung validiert **alle** Datenschmiede-Dateien — auch die, die in keinem Editor geöffnet sind — und trägt Probleme mit Sprungziel in VS Codes **Problems-Ansicht** ein (<kbd>Strg</kbd>+<kbd>Umschalt</kbd>+<kbd>M</kbd>); die Editoren markieren dieselben Probleme zusätzlich direkt am Feld.

![Problems-Ansicht mit Datenschmiede-Meldungen](images/problems.png)

Gemeldet werden unter anderem:

- fehlende oder nicht (mehr) existierende FK-Ziele
- fehlende oder ungültige Generator-Parameter
- `{spalte}`-Platzhalter, die auf eine nicht existierende Spalte (oder auf die Spalte selbst) zeigen
- Referenzen auf umbenannte oder gelöschte Tabellen, Spalten, Nachschlagelisten und Generatoren
- zyklische Referenzen zwischen Tabellen und zwischen Spalten
- fehlende oder ungültige Gewichte in Nachschlagelisten
- unbenannte oder nicht zugeordnete Knoten der JSON-/XML-Zielstruktur
- doppelt vergebene logische Tabellennamen
- Python-Syntaxfehler in `.tdgen`-Code-Zellen sowie Meldungen aus eigenen `validate`-Methoden
- kaputtes TOML/CSV mit genauer Zeile und Spalte

## Befehle und Tastenkürzel

| Befehl | Wirkung |
| --- | --- |
| **Datenschmiede: Neue Tabelle erstellen…** | legt eine `.td` an |
| **Datenschmiede: Neue Nachschlageliste erstellen…** | legt eine `.lkp` an |
| **Datenschmiede: Neuen Generator erstellen…** | legt eine `.tdgen` an |
| **Datenschmiede: Neuen Dateigenerator erstellen…** | legt eine `.filegen` an |
| **Datenschmiede: Neues Testdatenprojekt erstellen…** | legt eine `.tdproject` an |
| **Datenschmiede: Python-Interpreter auswählen…** | verknüpft einen Interpreter mit dem Projekt |
| **Datenschmiede: Testdaten generieren** | startet den Lauf des offenen Projekts |
| **Datenschmiede: Testdaten generieren (Projekt auswählen)…** | fragt zuerst nach dem Projekt |
| **Datenschmiede: Datei-Vorschau** | erzeugt 20 Datensätze als fertige Datei |

Alle „Neu…“-Befehle stehen auch im **Kontextmenü des Explorers**.

<kbd>Strg</kbd>+<kbd>F5</kbd> — VS Codes gewohntes „Starten ohne Debugging“ — startet das, worum es im gerade offenen Editor geht: im Projekt den Lauf, in einer Tabelle die Datei-Vorschau. Es greift nur, solange einer dieser beiden Editoren im Vordergrund ist; überall sonst behält das Kürzel seine übliche Bedeutung. Umbelegen lässt es sich wie jedes andere über **Datei → Einstellungen → Tastenkombinationen**.

## Sprache

Die Oberfläche ist auf **Englisch** und **Deutsch** verfügbar und folgt der Anzeigesprache von VS Code. Die Screenshots dieses Wikis zeigen die englische Oberfläche mit deutschen Inhalten aus dem Beispielprojekt.
