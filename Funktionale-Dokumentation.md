Alle Funktionen im Detail. Der schrittweise Einstieg steht im [Benutzerhandbuch](Benutzerhandbuch), die Ausgabeseite unter [Ausgabeformate](Ausgabeformate), die Generatoren unter [Generatoren](Generatoren), die Dateisyntax unter [Dateiformate](Dateiformate).

## Konzept

Datenschmiede erzeugt **synthetische Testdaten** aus sechs Arten von Klartext-Dateien, für die die Extension grafische Editoren mitbringt:

| Datei | Inhalt | Editor |
| --- | --- | --- |
| `.td` | eine Tabellendefinition | Table Editor (Webview, 2–3 Tabs) |
| `.lkp` | eine Nachschlageliste | Lookup-Editor (Webview, 2 Tabs) |
| `.tdgen` | ein Spaltengenerator (Python) | Notebook mit Python-Kernel |
| `.filegen` | ein Dateigenerator (Python) | Notebook mit Python-Kernel |
| `.tdchain` | eine Verknüpfungskette | Ketten-Editor (Webview, 2 Tabs) |
| `.tdproject` | ein Testdatenprojekt | Projekt-Editor (Webview, 4 Tabs) |

Drei Eigenschaften ziehen sich durch alles:

- **Referenzen über logische Namen.** Tabellen werden als `schema.name` referenziert, Nachschlagelisten und Verknüpfungsketten über ihren Namen, Generatoren als `custom:<name>` — nie über Dateipfade. Dateien dürfen umbenannt und verschoben werden; wird dagegen ein *Name* geändert, bietet die Extension an, die Verweise nachzuziehen (siehe [Umbenennen und Verwendungen](#umbenennen-und-verwendungen)), und was sich nicht mehr auflösen lässt — etwa nach dem Löschen einer Datei —, melden alle betroffenen Stellen als Problem.
- **Klartext, git-freundlich.** Unter der Haube sind alle Dateien TOML bzw. CSV in einem festen Layout. Per Rechtsklick auf den Tab → **„Reopen Editor With…“ → Text Editor** lässt sich jede als Rohtext bearbeiten — mit Syntaxhervorhebung, auch in Diffs und bei Merge-Konflikten: Abschnitte, Schlüssel, Werte und `{platzhalter}` in den TOML-Dateien, der Python-Code der Generatoren als Python.
- **Markdown überall.** Beschreibungen an Tabellen, Spalten, Listen, Generatoren, Ketten und Projekten werden gerendert angezeigt und per Klick als Rohtext bearbeitet — sie sind die eingebaute Dokumentation des Datenmodells und erscheinen auch in Tooltips und Auswahllisten. Ein Link mit relativem Ziel (`[laender](../../lookups/laender.lkp)`) öffnet die Datei in ihrem Editor; das Ziel wird relativ zur Datei mit der Beschreibung aufgelöst und muss im Workspace liegen.

## Die Seitenleiste

Die Extension bringt einen eigenen Eintrag in der **Aktivitätsleiste** mit fünf Ansichten über den ganzen Workspace:

![Seitenleiste mit den fünf Ansichten](images/sidebar.png)

| Ansicht | Zeigt |
| --- | --- |
| **Projekte** | alle `.tdproject`-Dateien |
| **Schema** | alle Tabellen, verschachtelt nach den punktgetrennten Segmenten ihres `schema`-Felds |
| **Ketten** | alle `.tdchain`-Dateien |
| **Nachschlagelisten** | alle `.lkp`-Dateien |
| **Generatoren** | alle `.tdgen`- und `.filegen`-Dateien, am Symbol unterscheidbar |

Beschriftet wird mit dem Namen **aus** der Datei, nicht mit dem Dateinamen — der steht im Tooltip, unter der gerendert dargestellten Beschreibung. Ein Klick öffnet die Datei im passenden Editor. Eine Datei mit kaputtem TOML hat keinen Namen; sie erscheint mit Warnsymbol und Pfad, damit sie sich öffnen und reparieren lässt.

In der Titelzeile jeder Ansicht legt **+** eine neue Datei dieser Art an (in der Ansicht **Generatoren** je einer für Generator und Dateigenerator); die Ansicht **Schema** bietet dort außerdem „Tabellen importieren…“, die Ansicht **Nachschlagelisten** „Neue Nachschlageliste aus CSV…“. Eine leere Ansicht sagt, wofür sie da ist, und bietet das Anlegen der ersten Datei an.

Was sich mit einem Eintrag tun lässt:

| Eintrag | Symbol in der Zeile | Kontextmenü |
| --- | --- | --- |
| Projekt | „Testdaten generieren“ | „Testdaten generieren“, „Kommandozeile kopieren“ |
| Tabelle | „Datei-Vorschau“, „Verwendungen anzeigen“ | „Datei-Vorschau“, „Verwendungen anzeigen“, „Umbenennen…“ |
| Verknüpfungskette, Nachschlageliste, Generator, Dateigenerator | „Verwendungen anzeigen“ | „Verwendungen anzeigen“, „Umbenennen…“ |

Das Kontextmenü jeder Datei — auch einer mit kaputtem TOML — bietet zusätzlich **„Als Text öffnen“** (die Datei statt des Editors), **„Im Explorer anzeigen“** und **„Löschen…“**, das sie in den Papierkorb verschiebt und vorher sagt, was sie noch verwendet.

Die **Schema-Ansicht** hat zusätzlich einen **Filter** („Schema filtern…“, Trichter in der Titelleiste) und **„Alle aufklappen“**. Der Filter läuft gegen den vollen logischen Namen, sodass sowohl `shop` als auch `kunden` die Tabelle `shop.core.kunden` findet; ist er aktiv, steht er in der Titelzeile der Ansicht, und an der Stelle des Trichters hebt **„Schema-Filter aufheben“** ihn wieder auf — eine gefilterte Ansicht soll nicht wie der ganze Workspace aussehen.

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
| **Datentyp** | `string`, `text`, `integer`, `float`, `decimal`, `boolean`, `date`, `datetime`, `time`, `uuid`, `email` oder `json` |
| **Beschreibung** | Markdown, einzeilig mit Ellipsis |
| **PK / FK** | Primär- und Fremdschlüssel |
| **UQ** | die Werte der Spalte sind eindeutig (siehe unten) |
| **Leer %** | Anteil der Datensätze ohne Wert (siehe unten) |
| **Spaltengenerator** | welcher Generator die Werte erzeugt — siehe [Generatoren](Generatoren) |

Zeilen lassen sich hinzufügen, verschieben und entfernen; Spaltenbreiten passen sich dem Inhalt an und sind per Ziehgriff einstellbar (geräteweit gemerkt). Rechts stehen die **Zeilenaktionen** — der Stift für die Generator-Parameter, Verschieben, Verbergen, Entfernen —; sie bleiben beim seitlichen Scrollen stehen. Eine Spalte kann über das **Auge** **verborgen** werden: Sie wird erzeugt und ist für Generatoren lesbar, landet aber nicht in der Ausgabedatei — praktisch für Hilfswerte, aus denen andere Spalten rechnen.

### Eindeutige Spalten (UQ)

Das Häkchen **UQ** macht eine Spalte **eindeutig**: jeder Wert kommt höchstens einmal vor. Der Lauf zieht doppelte Werte gezielt neu — die übrigen bleiben, wie sie ohne das Häkchen wären — und bricht mit einer Meldung ab, die Spalte und Zahlen nennt, wenn ein Generator nicht genug verschiedene Werte hergibt (etwa `1 … 9` für zehn Datensätze).

- Die **einzige Primärschlüssel-Spalte** einer Tabelle ist immer eindeutig, auch ohne Häkchen (es ist dort gesetzt und gesperrt).
- Hat der Primärschlüssel **mehrere Spalten**, ist nur ihre **Kombination** eindeutig — der Fall einer Verknüpfungstabelle: dasselbe Paar kommt nicht zweimal vor, jede Spalte für sich wiederholt sich. Ein Hinweis über dem Grid sagt das.
- Eine **Nachschlageliste** gibt für eine eindeutige Spalte jede ihrer Zeilen höchstens einmal aus, ein eindeutiger **Fremdschlüssel** jeden Elternteil höchstens einmal (eine 1:1-Beziehung). Bestimmt dieser Fremdschlüssel die Datensatzanzahl, muss im Projekt `1` oder `0..1` stehen — alles darüber meldet die Problems-Ansicht.
- Nicht neu ziehen lässt sich, was aus anderen Spalten zusammengesetzt ist (Combine): dort müssen die Quellen eindeutig sein.

### Leere Werte (Leer %)

Die Spalte **Leer %** legt fest, bei wie viel Prozent der Datensätze eine Spalte **keinen Wert** bekommt (NULL). Der Lauf leert genau diesen Anteil, nicht nur im Mittel — 10 % sind also auch in der Vorschau mit 20 Datensätzen zwei leere Werte.

- Geleert wird **zuletzt**: Spalten, die aus einer anderen abgeleitet sind (Combine, `{spalte}`-Parameter, eigene Generatoren), sehen immer deren vollständige Werte.
- Ein **Fremdschlüssel** mit Leer-Anteil ist eine *optionale Beziehung*: Der Datensatz hat dann keinen Elternteil, und alles, was er vom Elternteil übernähme (zeilentreue Werte über Related Value oder `ctx.related`, die gemeinsame Zeile einer Nachschlageliste), bleibt leer bzw. wird eigenständig gezogen.
- **Nicht möglich** ist ein Leer-Anteil für einen Primärschlüssel und für den Fremdschlüssel, der die Datensatzanzahl der Tabelle bestimmt — beides meldet die Problems-Ansicht.
- Ganzzahlen und Wahrheitswerte bleiben neben leeren Werten, was sie sind (`1`, nicht `1.0`); wie ein leerer Wert in der Datei steht, bestimmt der Dateityp (siehe [Leere Werte](Ausgabeformate#leere-werte)).

### Fremdschlüssel

Ein Klick auf die **FK-Checkbox** öffnet den Dialog **„Referenzierte Tabelle und Spalte“**:

![FK-Dialog mit Live-Suche und Schema-Baum](images/table-editor-fk-dialog.png)

Oben eine **Live-Suche** über alle Tabellen und Spalten des Workspace, darunter der **Schema-Baum** — Namensräume, darunter die Tabellen, darunter deren Spalten. Ausgewählt wird eine **Spalte**, womit Ziel-Tabelle und Ziel-Spalte in einem Schritt feststehen. Bricht man ab, ohne ein Ziel zu wählen, wird die Checkbox wieder abgewählt.

Geändert wird die Beziehung später über den **Stift in den Zeilenaktionen**; der Fremdschlüssel-Generator zeigt das Ziel in seiner Anzeige (`Fremdschlüssel → shop.core.kunden.kunden_nr`).

Die **erste** FK-Spalte einer Tabelle, die auf eine *andere* Tabelle zeigt und nicht nachträglich gefüllt wird, ist die **treibende**: Sie bestimmt zusammen mit der Kardinalität des Projekts die Datensatzanzahl. Jede weitere FK-Spalte zieht nur Werte aus ihrer referenzierten Spalte.

Steht die Beziehung, zeigt derselbe Dialog darunter die Abschnitte **„Bedingungen“** und **„Zusätzliche Datensätze“** und — für einen Verweis auf eine *andere* Tabelle — den Haken **„Nachträglich füllen“**:

![FK-Dialog mit Bedingungen, zusätzlichen Datensätzen und „Nachträglich füllen“](images/table-editor-fk-bedingungen.png)

#### Bedingungen: nur bestimmte Datensätze referenzieren

Ein Fremdschlüssel zeigt normalerweise auf *irgendeinen* Datensatz der referenzierten Tabelle. Mit **Bedingungen** — eine oder mehrere Zeilen aus **Spalte der referenzierten Tabelle**, **Vergleich** und **Wert** — referenziert er nur die Datensätze, die **alle** erfüllen: eine Lieferung nur zu Bestellungen mit `status in VERSANDT, GELIEFERT`, ein Vertrag nur zu Kunden mit `aktiv = true` **und** `land = DE`. Die Bedingungen stehen in der Anzeige des Generators dahinter (`Fremdschlüssel → shop.sales.bestellungen.bestell_nr (status in VERSANDT, GELIEFERT)`) und im ER-Diagramm im Tooltip des Pfeils.

| Vergleich | Bedeutung |
| --- | --- |
| `=`, `!=` | gleich bzw. ungleich dem Wert. Bleibt der Wert **leer**, heißt `=`: Datensätze **ohne** Wert in dieser Spalte, und `!=`: Datensätze **mit** einem Wert |
| `<`, `<=`, `>`, `>=` | kleiner bzw. größer — für Zahlen, Datums- und Zeitwerte, bei Texten alphabetisch |
| `in` | einer von mehreren Werten, durch Komma getrennt (`DE, AT, CH`); ein Komma im Wert selbst wird als `\,` geschrieben |

- Der Wert ist eine **Konstante** und wird so gelesen, wie die verglichene Spalte ihre Werte hält: als Zahl, als Wahrheitswert (`true`/`false`, `ja`/`nein`, `1`/`0`), als Datum oder Zeitpunkt — auch relativ zum Stichtag wie `today-90d` — oder als Uhrzeit, sonst als Text (Groß- und Kleinschreibung zählen). Passt er nicht zur Spalte (`abc` für eine Zahl), bricht der Lauf mit einer Meldung ab, die Spalte und Bedingung nennt.
- Ein Datensatz **ohne Wert** in der verglichenen Spalte erfüllt keinen Vergleich außer `!=`.
- Bestimmt der Fremdschlüssel die **Datensatzanzahl** der Tabelle, bekommen auch nur die passenden Elternsätze Kind-Datensätze: Die Kardinalität im Projekt gilt je *passendem* Datensatz. Die Übersicht „Generierte Dateien“ schätzt die Anzahl dann als Spanne ab `0` (bzw. ab dem, was zusätzliche Datensätze und Verknüpfungsketten sicher ergeben) — wie viele Datensätze passen, weiß erst der Lauf.
- Ein **eindeutiger** Fremdschlüssel verteilt sich auf die passenden Datensätze; reichen sie nicht für alle Datensätze, bricht der Lauf mit einer Meldung ab. Ein **Leer-Anteil** wirkt wie sonst obendrauf.
- Erfüllt **kein** Datensatz die Bedingungen, bleibt die Spalte leer (bzw. die Tabelle ohne Datensätze), und das Protokoll des Laufs sagt es.
- Verglichen wird mit den Spalten der referenzierten Tabelle, auch mit verborgenen. Fehlt eine davon, etwa nach einer Umbenennung von Hand, meldet es die Problems-Ansicht; eine Umbenennung über die Extension zieht die Bedingung mit (siehe [Umbenennen und Verwendungen](#umbenennen-und-verwendungen)).
- Wird die referenzierte **Tabelle** gewechselt oder die Beziehung entfernt, entfallen die Bedingungen — sie nennen Spalten der bisherigen Tabelle. Eine andere Spalte derselben Tabelle zu wählen behält sie.

Im Beispiel zeigt das die Spalte `bestell_nr` der Tabelle `shop.sales.lieferungen`.

##### Zusätzliche Datensätze: passende Elternsätze erzeugen

Bringt die referenzierte Tabelle von sich aus keine oder zu wenige passende Datensätze hervor — ihre Statusliste kennt kein `aktiv`, die Kombination ist selten —, hilft das Feld **„Zusätzliche Datensätze“** unter den Bedingungen: So viele Datensätze, die **alle Bedingungen erfüllen**, erzeugt ein Lauf in der referenzierten Tabelle — **immer, und zusätzlich** zu denen, die sie ohnehin bekommt. Aus 2.000 Kunden und `25` werden 2.025, die letzten 25 mit `status = aktiv` und `land = DE`. Die Anzeige des Generators nennt die Anzahl hinter den Bedingungen (`… (status = aktiv, land = DE; +25)`).

- Die zusätzlichen Datensätze stehen **am Ende** der referenzierten Tabelle und sind Datensätze wie alle anderen: fortlaufend nummeriert, in ihrer Datei, von jedem Fremdschlüssel referenzierbar. Hängt an der Tabelle eine weitere, bekommen auch sie deren Kind-Datensätze.
- Die Spalten, auf die die Bedingungen schauen, werden **passend gemacht**: Bei `=` und `in` wird der Wert gesetzt (bei `in` zufällig einer der Werte), bei `!=`, `<`, `<=`, `>` und `>=` wird der Generator der Spalte für diese Datensätze erneut gezogen, bis der Wert passt. Liefert er nie einen passenden — ein fester Wert, ein Bereich neben der Bedingung —, bricht der Lauf mit einer Meldung ab.
- Liest die Spalte aus einer **Nachschlageliste**, wird statt des Werts die passende **Zeile** gewählt: Was der Datensatz sonst aus dieser Liste liest, passt weiter dazu.
- Spalten, die aus der gesetzten abgeleitet sind (Combine, `{spalte}`-Parameter, eigene Generatoren), sehen den gesetzten Wert, und ein **Leer-Anteil** der Spalte spart ihn aus. Muss die Spalte **eindeutig** sein, lässt sich derselbe Wert nicht mehrfach setzen — der Lauf bricht dann ab, statt Datensätze zu liefern, die nur angeblich passen.
- Jeder Fremdschlüssel mit einer Anzahl bekommt **eigene** Datensätze, auch wenn mehrere auf dieselbe Tabelle zeigen. Die Anzahl zählt in der Übersicht „Generierte Dateien“ und im ER-Diagramm bei der referenzierten Tabelle mit, `--scale` der Kommandozeile skaliert sie wie eine feste Datensatzanzahl, und die Vorschau erzeugt höchstens 20 davon.
- **Nicht möglich** ist die Angabe für einen Verweis auf die eigene Tabelle (Hierarchie) und für eine Tabelle mit **führender Nachschlageliste** — sie hat genau einen Datensatz je Listenzeile. Beides meldet die Problems-Ansicht.

#### Hierarchien: Fremdschlüssel auf die eigene Tabelle

Im Dialog steht auch die eigene Tabelle zur Auswahl (als *diese Tabelle* markiert, mit allen Spalten außer der Fremdschlüssel-Spalte selbst). Ein solcher Verweis macht aus der Tabelle eine **Hierarchie** — Mitarbeiter und ihre Vorgesetzten, Warengruppen und ihre Obergruppen, Kunden, die Kunden werben:

- Jeder Datensatz verweist auf einen Datensatz **weiter oben** in der Datei. So entsteht nie ein Kreis, und eine Datei, die von oben nach unten geladen wird, findet den Elternsatz immer schon vor. Welcher frühere Datensatz es ist, wird gleichmäßig gezogen — das ergibt die Form echter Hierarchien: wenige oben, viele unten.
- **Leer %** der Spalte ist der Anteil der Datensätze **an der Spitze**, also ohne Elternsatz. Der erste Datensatz gehört immer dazu; ohne Leer-Anteil ist er die einzige Wurzel.
- **Maximale Tiefe** (das Feld erscheint im Dialog, sobald die eigene Tabelle referenziert ist) begrenzt die Anzahl der Ebenen; `1` heißt: niemand hat einen Elternsatz. Datensätze, die tiefer lägen, werden weiter oben eingehängt.
- Ist die Spalte **eindeutig**, hat jeder Datensatz höchstens ein Kind — es entstehen Ketten.
- **Bedingungen** (siehe oben) schränken ein, wer Elternsatz sein kann — nur Mitarbeiter mit `rolle = Leitung` haben Unterstellte. Verglichen wird mit den übrigen Spalten der eigenen Tabelle; Datensätze, zu denen es weiter oben keinen passenden gibt, stehen an der Spitze.
- An der **Anzahl** der Datensätze ändert der Verweis nichts: Die Tabelle bleibt eine mit eigener Anzahl im Projekt (bzw. hängt weiter an ihrem ersten Fremdschlüssel auf eine *andere* Tabelle). Im ER-Diagramm erscheint er als Schleife an der Tabelle.

Im Beispiel zeigt das die Spalte `geworben_von` der Tabelle `shop.core.kunden`: 70 % der Kunden kamen von selbst, und tiefer als drei Ebenen reicht keine Kette.

#### Gegenseitige Referenzen: nachträglich füllen

Zwei Tabellen können **aufeinander** zeigen — ein Konto hat einen Inhaber (`konten.inhaber → kunden`), und der Kunde nennt sein Hauptkonto (`kunden.hauptkonto → konten`). Keine der beiden kann dann zuerst fertig sein. Das löst der Haken **„Nachträglich füllen“** im Fremdschlüssel-Dialog (unter dem Ziel, für jeden Verweis auf eine *andere* Tabelle): Er gehört an **einen** der beiden Fremdschlüssel und legt damit fest, welche Tabelle vorangeht.

- Die Tabelle mit dem markierten Fremdschlüssel wird **zuerst** erzeugt, noch ohne diese Spalte; danach entsteht die andere, die auf sie zeigt, und zum Schluss wird die Spalte **nachgetragen** — im Beispiel: Kunden, Konten, dann das Hauptkonto jedes Kunden. Geschrieben wird die Datei der ersten Tabelle erst, wenn sie vollständig ist.
- Ein solcher Fremdschlüssel **bestimmt nie die Datensatzanzahl** seiner Tabelle: Sie bleibt eine mit eigener Anzahl im Projekt (bzw. hängt an ihrem ersten *nicht* markierten Fremdschlüssel).
- Mit ihm warten alle Spalten, die aus ihm **abgeleitet** sind (Combine, `{spalte}`-Parameter, Generatoren, die über ihn lesen). Die übrigen Spalten der Tabelle stehen der anderen Tabelle schon zur Verfügung — nur die nachgetragenen nicht: Wer sie von dort aus lesen will, bekommt eine Meldung des Laufs.
- Bedingungen, **Leer %**, **Eindeutig** und „Zusätzliche Datensätze“ gelten wie bei jedem Fremdschlüssel. Die Anzeige des Generators zeigt einen gestrichelten Pfeil (`Fremdschlüssel ⇢ bank.konten.id`), das ER-Diagramm eine gestrichelte Kante.
- Ohne den Haken meldet die Problems-Ansicht den Kreis als **zyklische Referenz** und nennt die beteiligten Tabellen; an einem Verweis auf die eigene Tabelle (Hierarchie) hat er keine Wirkung, auch das wird gemeldet.
- Im `load_order.sql` eines SQL-Laufs stört der Kreis nicht: Die Fremdschlüssel werden dort ohnehin erst nach allen Daten angelegt.

Der Verweis sagt *irgendein* Konto — nicht eines des Kunden selbst. Wo es auf bestimmte, zueinander passende Datensätze ankommt, legt eine [Verknüpfungskette](#verknüpfungsketten-tdchain) sie fest.

### Führende Nachschlageliste

Im Übersicht-Tab lässt sich eine **führende Nachschlageliste** auswählen. Dann gilt für die Tabelle:

- sie bekommt **genau einen Datensatz je Zeile** der Liste — jede Zeile **genau einmal** und in Listenreihenfolge, nicht gezogen und nicht wiederholt
- die **Datensatzanzahl kommt aus der Liste**, nicht aus dem Projekt; im Projekt-Editor braucht die Tabelle deshalb kein Anzahl-Feld
- alle Nachschlage-Spalten dieser Tabelle lesen **dieselbe Listenzeile**, passen also innerhalb eines Datensatzes zusammen

Das ist der Weg, wenn eine **vorgegebene Liste von Schlüsseln** die Grundlage bilden soll — Geschäftspartner-IDs, Mandanten, Filialen: die Liste einmal pflegen, und alle abhängigen Tabellen hängen sich per Fremdschlüssel daran. Da jede Zeile genau einmal vorkommt, bleibt die Schlüsselspalte ein echter Primärschlüssel.

### Vorschauen

Zwei Vorschauen, beide über denselben Python-Läufer wie der echte Lauf, beide mit 20 Datensätzen inklusive aller referenzierten Tabellen, beide **ohne Projekt** (sie nutzen die in VS Code aktive Python-Umgebung):

- der **Vorschau-Knopf** in der Toolbar des Spalten-Tabs zeigt die **Werte** als Tabelle im Dialog; leere Werte erscheinen als `NULL`
- der **Play-Knopf in der Editor-Titelleiste** (<kbd>Strg</kbd>+<kbd>F5</kbd>) erzeugt die **fertige Datei** und öffnet sie als schreibgeschützten Vorschau-Editor — für jeden Dateityp außer den Binärformaten Excel und Parquet, ein SQL-Skript mit SQL-Hervorhebung; siehe [Datei-Vorschau](Ausgabeformate#datei-vorschau)

Die Datei-Vorschau steht auch in der Seitenleiste (Symbol in der Zeile einer Tabelle) und im Explorer auf einer `.td`. Aus der Befehlspalette heraus nimmt **„Datenschmiede: Datei-Vorschau“** den Table Editor im Vordergrund — und gibt es keinen, fragt der Befehl, welche `.td` des Workspace gemeint ist, und zeigt je Eintrag den konfigurierten Dateityp (bei genau einer Tabelle entfällt die Frage).

Die Anzahl zu erzeugender Datensätze gehört bewusst **nicht** zur Tabellendefinition, sondern wird je Testdatenprojekt festgelegt — außer bei einer führenden Nachschlageliste.

## Nachschlagelisten (`.lkp`)

Eine Nachschlageliste ist eine gewichtete Wertetabelle (z. B. Länder mit Währung und Verteilungs-Gewicht), aus der der Nachschlagelisten-Generator und eigene Generatoren (`ctx.lookup`/`ctx.lookup_value`) ziehen.

![Lookup Editor, Übersicht mit Verteilungs-Diagramm](images/lookup-editor-uebersicht.png)

**Tab „Übersicht“**: Name (darüber wird die Liste referenziert), Beschreibung und ein **Verteilungs-Diagramm** — ein Balken je Zeile, skaliert relativ zum größten Gewicht, sodass die Verteilung auf einen Blick prüfbar ist.

![Lookup Editor, Werte-Grid mit Gewichtsspalte](images/lookup-editor-werte.png)

**Tab „Werte“**: ein Grid mit beliebig vielen Wertespalten und der festen **Gewichtsspalte** am Ende. Spalten werden direkt über ihre Kopfzelle umbenannt; die Phantom-Kopfzelle **„+ Neue Spalte“** legt beim Tippen eine neue an. Die Gewichte sind frei (auch über 100 in Summe) — die Summenzeile zeigt den Gesamtwert rein informativ, gezogen wird immer proportional; nur leere oder ungültige Gewichte werden als Problem gemeldet. Die Werkzeugleiste bietet **„Gleichmäßig verteilen“** und **„Auf 100 % skalieren“**.

Werte müssen nicht getippt werden:

- **Einfügen aus Excel**: Ein kopierter Zellblock lässt sich mit <kbd>Strg</kbd>+<kbd>V</kbd> direkt ins Grid einfügen. Er füllt die Liste ab der Zelle, in der der Cursor steht, nach rechts und unten und legt fehlende Zeilen und Spalten an; in eine Kopfzelle eingefügt, gilt seine erste Zeile als Spaltennamen. Eine letzte Spalte, die nur Zahlen (auch `25 %`) enthält und über die Wertespalten hinausreicht, landet in der Gewichtsspalte. **„Zeilen einfügen“** hängt den Inhalt der Zwischenablage ans Ende an.
- **„CSV importieren…“** übernimmt die Zeilen einer CSV-Datei (Trennzeichen und Kodierung werden erkannt) und fragt, ob die erste Zeile die Spaltennamen enthält und woher die Gewichte kommen: aus einer Spalte der Datei, gleich verteilt oder aus der **Häufigkeit** — dann wird jede unterschiedliche Zeile einmal übernommen, gewichtet danach, wie oft sie vorkommt. Hat die Liste schon Zeilen, werden sie ersetzt oder die neuen angehängt.
- **„Neue Nachschlageliste aus CSV…“** (Befehlspalette, Seitenleiste, im Explorer auf einer `.csv`) legt auf demselben Weg eine neue Liste an.

Gewichte werden dabei nie stillschweigend erfunden: Eine leere Liste bekommt beim Einfügen ohne Gewichte eine Gleichverteilung, Zählungen werden in Prozentanteile umgerechnet — aber Zeilen, die ohne Gewicht an eine gewichtete Liste angehängt werden, bleiben ohne Gewicht und sind als Problem markiert, statt die Verteilung unbemerkt zu verschieben.

**Zeilen-Konsistenz** ist der Kern: Je Datensatz wird **eine Zeile** gezogen, und alle Spalten, die aus derselben Liste ziehen, lesen dieselbe Zeile — auch über FK-verbundene Tabellen hinweg. Zieht ein Kunde das Land „CH“, bekommt seine Bestellung aus derselben Zeile die Währung „CHF“.

## Tabellen aus Bestand importieren

Tabellendefinitionen müssen nicht von Hand entstehen: **„Datenschmiede: Tabellen importieren…“** leitet sie aus dem ab, was Tabellen schon beschreibt. Der Befehl steht in der Befehlspalette, im Kontextmenü des Explorers unter **Datenschmiede** (der angeklickte Ordner ist dann das Ziel) und in der Titelzeile der Ansicht **Schema**.

| Quelle | Was gelesen wird | Was daraus entsteht |
| --- | --- | --- |
| **SQL-Skript** | `CREATE TABLE`-Anweisungen aus einer Datei, der Zwischenablage oder dem aktiven Editor | Tabellen mit Typen, Primär- und Fremdschlüsseln, `NOT NULL`, `UNIQUE`, Kommentaren |
| **BigQuery-Schemaexport** | das gespeicherte Ergebnis einer Abfrage auf `INFORMATION_SCHEMA` (CSV, JSON, JSON Lines) | dasselbe, dazu verschachtelte Felder und auf Wunsch Zeilenanzahlen |
| **Kopfzeile von Datendateien** | die erste Zeile von CSV-Dateien und ein Blick auf die ersten 200 Zeilen | je Datei eine Tabelle, Spalten mit erratenem Typ |
| **Profil von Datendateien** | CSV-, Excel-, JSON- und Parquet-Dateien, vollständig, mit Python | Typen, Leer-Anteile, Eindeutigkeit, Wertebereiche, Sequenzen, Wertelisten, Beziehungen zwischen den Dateien |

### Review

Jede Quelle endet im selben **Review**: einer Seite, die zeigt, was gefunden wurde, bevor irgendetwas geschrieben wird.

![Review eines Imports aus einem SQL-Skript](images/import-review.png)

- **Ziel**: der Ordner unterhalb des Workspace-Ordners, die Ablage (einsortiert als `tables/<Schema>/<Name>.td` und `lookups/<Name>.lkp` oder alles in einen Ordner), der **Dateityp der Tabellen** („Wie die Quelle nahelegt“: ein SQL-Skript im erkannten Dialekt für Tabellen aus einer Datenbank, das Format der Ausgangsdatei für Tabellen aus Datendateien) und auf Wunsch ein **Testdatenprojekt** mit allen importierten Tabellen.
- **Tabellen**: Jede lässt sich abwählen, umbenennen und einem Schema zuordnen; mit Projekt kommt die Datensatzanzahl dazu — für eine Tabelle, die an einem Fremdschlüssel hängt, je Elternsatz. Aufgeklappt zeigt eine Tabelle ihre **Spalten**: abwählbar, umbenennbar, mit Typ, PK, FK (abschaltbar), UQ, Leer %, dem vorgesehenen Generator und Hinweisen, wo beim Übernehmen etwas verloren geht.
- **Kollisionen**: Gibt es eine Tabelle dieses Namens im Workspace schon, ist die importierte zunächst abgewählt. Sie lässt sich umbenennen oder — nur ausdrücklich, mit Rückfrage — die vorhandene Datei **an ihrem Ort ersetzen**, sodass Projekte, die sie nennen, weiter stimmen. Zwei Tabellen eines Namens, ein belegter Listen- oder Projektname oder ein Ordner außerhalb des Workspace sperren den Import, bis sie geklärt sind.
- **Schreiben**: Alle Dateien entstehen in einem Schritt; ein **Rückgängig** nimmt den ganzen Import zurück. Danach öffnet sich das neue Projekt bzw. die erste Tabelle.

Jede importierte Spalte bekommt einen Generator, sodass die Tabellen sofort lauffähig sind: Fremdschlüssel den Fremdschlüssel-Generator, hochgezählte Schlüssel eine laufende Nummer (Sequence), `ENUM`-Spalten eine Auswahl aus ihren Werten (Choice) — und Spalten, deren **Name** sagt, was sie enthalten (`vorname`, `last_name`, `plz`, `ort`, `telefon`, `iban`, `firma` …), den passenden Faker-Generator; `email` wird zum Typ `email`. Mehrdeutige Namen (`name`, `land`) bleiben beim Standard ihres Typs. Ein Fremdschlüssel auf die eigene Tabelle wird als [Hierarchie](#hierarchien-fremdschlüssel-auf-die-eigene-tabelle) übernommen.

### SQL-Skript

Gelesen werden die Dialekte **Standard-SQL, BigQuery, PostgreSQL, SQL Server und MySQL/MariaDB**; welcher vorliegt, wird am Skript erkannt. Neben `CREATE TABLE` zählen `ALTER TABLE … ADD PRIMARY KEY/FOREIGN KEY/UNIQUE`, `COMMENT ON TABLE/COLUMN`, `CREATE UNIQUE INDEX` und die Kommentare der Dialekte (`COMMENT '…'`, `OPTIONS(description=…)`, `MS_Description`). Alles andere — `INSERT`, `CREATE INDEX`, Prozeduren — wird übersprungen und gezählt; `CREATE TABLE … AS SELECT` ergibt keine Tabelle, weil das Skript ihre Spalten nicht nennt.

| Typ der Tabelle | SQL-Typen |
| --- | --- |
| Ganzzahl | `INT`, `INTEGER`, `SMALLINT`, `BIGINT`, `TINYINT`, `INT64`, `SERIAL` … |
| Dezimalzahl | `DECIMAL`, `NUMERIC`, `NUMBER`, `MONEY`, `BIGNUMERIC` |
| Gleitkommazahl | `FLOAT`, `REAL`, `DOUBLE PRECISION`, `FLOAT64` |
| Wahrheitswert | `BOOL`, `BOOLEAN`, `BIT`, `TINYINT(1)` |
| Datum / Uhrzeit / Zeitstempel | `DATE` / `TIME` / `DATETIME`, `TIMESTAMP`, `DATETIME2`, `DATETIMEOFFSET` |
| UUID | `UUID`, `UNIQUEIDENTIFIER` |
| JSON | `JSON`, `JSONB`, `STRUCT`, Arrays |
| Langtext | `TEXT`, `CLOB`, `XML`, `NVARCHAR(MAX)` |
| Zeichenkette | `CHAR`, `VARCHAR`, `STRING`, `ENUM` — und mit Hinweis im Review Binär-, Geo- und Intervalltypen sowie alles Unbekannte |

Vom Namen einer Tabelle zählen die letzten beiden Teile als Schema und Name (`projekt.dataset.tabelle` → `dataset.tabelle`). Fremdschlüssel werden gegen die Tabellen des Skripts und dann gegen die des Workspace aufgelöst; ein `REFERENCES t` ohne Spalte meint den Primärschlüssel von `t`. Bei einem **Fremdschlüssel über mehrere Spalten** wird die erste Spalte der echte Fremdschlüssel, die übrigen übernehmen über den Generator Related Value die Werte genau des Datensatzes, auf den sie zeigt — unabhängig gezogen ergäben sie Kombinationen, die es in der Zieltabelle nicht gibt.

Im Explorer genügt **Datenschmiede → Tabellen importieren…** auf einer `.sql`-Datei.

### BigQuery

Die Extension verbindet sich **nicht** mit BigQuery: Sie kennt keine Zugangsdaten und baut keine Verbindung auf. Gelesen wird eine Datei, die man selbst exportiert:

1. **„Datenschmiede: BigQuery-Schemaabfrage kopieren“** fragt nach dem Dataset (`dataset` oder `projekt.dataset`) und legt eine Abfrage auf `INFORMATION_SCHEMA.TABLES` in die Zwischenablage — auf Wunsch mit den Zeilenanzahlen aus `__TABLES__`.
2. Die Abfrage in der BigQuery-Konsole oder mit `bq query` ausführen und das Ergebnis als **CSV oder JSON speichern**.
3. **Tabellen importieren… → BigQuery-Schemaexport** öffnet die gespeicherte Datei.

Die Abfrage liefert je Tabelle deren `ddl` — die `CREATE TABLE`-Anweisung, die BigQuery selbst dafür schreibt, mit Spalten, verschachtelten Typen, Beschreibungen und (nicht erzwungenen) Primär- und Fremdschlüsseln. Auch ein Export von `INFORMATION_SCHEMA.COLUMNS` oder `COLUMN_FIELD_PATHS` wird gelesen; er enthält allerdings keine Schlüssel, worauf das Review hinweist.

**Verschachtelte und wiederholte Felder** (`STRUCT`, `ARRAY`) werden zu flachen Spalten, benannt nach ihrem Pfad (`address.geo.lat` → `address_geo_lat`); die Verschachtelung selbst steht als **JSON-Zielstruktur** in der Tabelle. Eine solche Tabelle wird als **JSON Lines** geschrieben — in genau der Form, in der BigQuery sie lädt; flache Tabellen als SQL-Skript im BigQuery-Dialekt. Mit Zeilenanzahlen startet ein neues Projekt mit den echten Mengen: der Anzahl je Tabelle und, für Tabellen an einem Fremdschlüssel, dem Verhältnis zur Elterntabelle.

### Datendateien

**Kopfzeile**: je CSV-Datei eine Tabelle, benannt nach der Datei. Gelesen werden nur die ersten 256 KB; aus den ersten 200 Zeilen werden die Typen erraten (Zahlen mit Dezimalpunkt oder -komma, Datumsformate, Wahrheitswerte, UUIDs, E-Mail-Adressen; Zahlen mit führender Null bleiben Zeichenketten). Von den Werten wird **nichts** übernommen. Trennzeichen, Kodierung, Dezimalzeichen und Datumsformat der Datei werden zur Ausgabe-Einstellung der Tabelle, sodass die erzeugte Datei aussieht wie die Vorlage.

**Profil**: Python liest die gewählten Dateien auf diesem Rechner vollständig (sehr große in einer Stichprobe) und zählt. Vorher wird gefragt, welche Dateien gelesen werden; gesendet wird nichts. Aus dem Ergebnis werden:

- Typ, **Leer-Anteil** und **Eindeutigkeit** je Spalte
- **Wertebereiche** von Zahlen und Datumswerten als Generator — nach außen gerundet (zwei signifikante Stellen, ganze Monate), damit der kleinste und der größte Wert der Datei nicht als solche in der Tabelle stehen; normalverteilte Zahlen bekommen die Normalverteilung
- **laufende Nummern** mit ihrem Muster (`K-000001` → `K-######`)
- **Fremdschlüssel-Kandidaten**: Spalten, deren Werte (fast) vollständig in einer eindeutigen Spalte einer anderen Datei vorkommen, samt der Anzahl Kindsätze je Elternsatz; eingeschaltet sind nur die deutlichen (≥ 99 % und passende Namen)
- **Wertelisten** für Spalten mit wenigen verschiedenen Werten, als vorgeschlagene Nachschlageliste mit den Häufigkeiten als Gewichten

Wertelisten sind die einzige Stelle, an der **echte Werte** in den Workspace gelangen können — deshalb sind sie im Review **ausgeschaltet**, bis sie angenommen werden, zeigen dort ihre Werte und lassen sich zeilenweise abwählen. Vorgeschlagen werden sie nur für Spalten mit höchstens 50 verschiedenen, sich wiederholenden Werten; seltene Werte (unter fünf Vorkommen, in Dateien mit weniger als 100 Zeilen unter zwei) werden nicht aufgeführt, freie Texte, E-Mail-Adressen und eindeutige Spalten nie. Die Regeln stehen im Skript `python/profile_data.py`, das nichts anderes ausgibt als Zählungen, Anteile, Längen und diese Listen. Für Excel-Dateien braucht es das Python-Paket `openpyxl`, für Parquet `pyarrow`.

## Verknüpfungsketten (`.tdchain`)

Zufällig erzeugte Daten enthalten selten genau die Konstellation, die ein Test braucht: einen VIP-Kunden mit einem Depotkonto, das zugleich das Hauptkonto eines Firmenkunden ist, der wiederum ein Kreditkonto hat. Eine **Verknüpfungskette** beschreibt eine solche Folge Schritt für Schritt — in einer eigenen Datei mit eigenem Editor. Ein [Testdatenprojekt](#testdatenprojekte-tdproject) wählt sie im Tab [„Ketten“](#tab-ketten) aus und legt fest, wie oft sie entsteht; sein Lauf erzeugt sie dann **zusätzlich** zu den Datensätzen, die die Tabellen ohnehin bekommen.

### Tab „Kette“

![Ketten-Editor, Tab „Kette“](images/ketten-editor-kette.png)

Der Tab enthält den **Namen**, eine Beschreibung (Markdown) und die **Schritte**. Unter dem Namen wählen Projekte die Kette aus; bleibt das Feld leer, gilt der Dateiname ohne Endung.

- Ein Schritt nennt eine **Tabelle** des Workspace und beliebig viele **Bedingungen** über deren Spalten — dieselben Vergleiche und Werte wie bei den [Bedingungen eines Fremdschlüssels](#bedingungen-nur-bestimmte-datensätze-referenzieren).
- Ab dem zweiten Schritt steht darüber **„verknüpft über“**: der Fremdschlüssel, der den Schritt mit dem davor verbindet. Zur Auswahl stehen die Fremdschlüssel zwischen den beiden Tabellen, in beiden Richtungen; gibt es genau einen, ist er schon gewählt.
- Dieselbe Tabelle darf **mehrfach** vorkommen — Kunde → Konto → Kunde → Konto. Dafür müssen die beiden Tabellen aufeinander zeigen, einer der beiden Fremdschlüssel also [nachträglich gefüllt](#gegenseitige-referenzen-nachträglich-füllen) werden.

### Tab „Diagramm“

![Ketten-Editor, Tab „Diagramm“](images/ketten-editor-diagramm.png)

Zeigt die Kette als Bild, gezeichnet wie das [ER-Diagramm](#tab-er-diagramm) eines Projekts: je Schritt ein Kasten, in der Reihenfolge der Schritte und mit „Schritt n“ überschrieben — eine Tabelle, die zweimal vorkommt, steht also zweimal da. Die Kanten sind die Fremdschlüssel der Verknüpfungen; die Kästen zeigen die Schlüsselspalten und die Spalten, auf die eine Bedingung schaut, mit der Bedingung daneben (`= CH`). Hat der Fremdschlüssel einer Verknüpfung selbst Bedingungen, stehen sie beim Datensatz, auf den er zeigt, mit dabei. Ein Klick auf einen Kasten öffnet die `.td`-Datei seiner Tabelle; Verschieben, Zoomen, **„Alle Spalten“** und **„SVG“** arbeiten wie dort.

### Was ein Lauf daraus macht

Ein Lauf erzeugt je Kette und Schritt **einen Datensatz**: Er erfüllt die Bedingungen des Schritts, und der Fremdschlüssel der Verknüpfung zeigt genau auf den Datensatz des Nachbarschritts derselben Kette. Aus `Anzahl = 5` im Projekt und vier Schritten werden also fünf Ketten mit je vier Datensätzen.

- Die Spalten, auf die die Bedingungen schauen, werden **passend gemacht** wie bei den [zusätzlichen Datensätzen](#zusätzliche-datensätze-passende-elternsätze-erzeugen) eines Fremdschlüssels: gesetzt, neu gezogen oder als passende Zeile einer Nachschlageliste gewählt. Hat der Fremdschlüssel der Verknüpfung selbst Bedingungen, gelten sie für den Datensatz, auf den er zeigt, zusätzlich.
- Die Datensätze eines Schritts stehen **am Ende** seiner Tabelle. Hängt die Tabelle über den Fremdschlüssel der Verknüpfung an der des Nachbarschritts (er bestimmt ihre Datensatzanzahl), ist der Datensatz stattdessen **einer der Kind-Datensätze**, die dessen Datensatz ohnehin bekommt — die Kardinalität im Projekt bleibt gewahrt. Braucht eine Kette mehr Kinder eines Datensatzes, als die Kardinalität erlaubt, bricht der Lauf mit einer Meldung ab.
- Alle **übrigen** Spalten und Fremdschlüssel der Datensätze werden wie sonst erzeugt; ein **Leer-Anteil** spart die Verknüpfungen und die Bedingungsspalten aus, und ein **eindeutiger** Fremdschlüssel behält die Verknüpfungen der Ketten und verteilt die übrigen Datensätze um sie herum.
- Am Ende **prüft** der Lauf jede Kette: Erfüllt ein Datensatz seine Bedingungen nicht oder zeigt eine Verknüpfung woandershin, bricht er ab, statt Daten zu liefern, die nur angeblich passen.
- Die Datensätze zählen in der Übersicht „Generierte Dateien“ und im ER-Diagramm des Projekts mit, das Protokoll des Laufs nennt sie je Kette und Schritt, und `--scale` der Kommandozeile skaliert die Anzahl wie eine feste Datensatzanzahl. Die Vorschau einer Tabelle kennt kein Projekt und damit keine Ketten.
- **Nicht möglich** ist eine Verknüpfung über einen Verweis auf die eigene Tabelle (Hierarchie), ein Schritt in einer Tabelle mit **führender Nachschlageliste** und derselbe Fremdschlüssel für **beide** Nachbarn eines Schritts — er hat nur einen Wert. Das und alles, was nicht (mehr) zusammenpasst — eine Tabelle, die es nicht mehr gibt, eine umbenannte Spalte —, zeigt der Editor am Feld und die Problems-Ansicht an der Zeile des Schritts in der Kettendatei; ein Projekt, das eine solche Kette auswählt, meldet das an seinem Eintrag und läuft nicht.

Im Beispiel legt `chains/lieferung_schweiz.tdchain` drei Schritte fest: ein Kunde mit `land = CH`, eine seiner Bestellungen mit `status = GELIEFERT` und deren Lieferung mit `zugestellt = true`. Das Projekt „Webshop“ nimmt sie 25-mal auf; weil Bestellungen und Lieferungen über die Fremdschlüssel der Verknüpfungen an ihren Elterntabellen hängen, kommen dabei nur 25 Kunden hinzu — die Bestellungen und Lieferungen der Kette sind welche von denen, die diese Kunden ohnehin bekommen.

### Ketten aus älteren Projekten

Projekte aus der Zeit, als die Schritte noch in der Projektdatei standen (`[[chains.steps]]`), bleiben lesbar: Der Projekt-Editor bietet beim Öffnen und im Tab „Ketten“ an, solche Ketten in eigene `.tdchain`-Dateien neben dem Projekt zu verschieben. Bis dahin meldet die Problems-Ansicht sie, ein Lauf startet nicht, und eine Umbenennung von Tabellen oder Spalten zieht ihre Schritte nicht nach.

## Testdatenprojekte (`.tdproject`)

Ein Testdatenprojekt bündelt eine Auswahl von Tabellen mit Datensatzanzahl je Tabelle, ausgewählten Verknüpfungsketten, verknüpftem Python-Interpreter und Ausgabeordner — die Grundlage für den Generator-Lauf. Der Editor hat vier Tabs.

### Tab „Übersicht“

![Projekt-Editor, Übersicht](images/projekt-editor-uebersicht.png)

- **Python-Interpreter**: Status samt Version und **„Ändern…“**-Knopf
- **Zusätzliche Python-Pakete**: Pfad zu einer `requirements.txt` — siehe unten
- **Ausgabeordner** als Tag-Feld: fester Text (auch per Ordner-Auswahldialog) plus Variablen wie `{date}`, `{time}`, `{datetime}`, `{timestamp}` und `{project}`, z. B. `output/{project}_{datetime}`. Relative Pfade beziehen sich auf den Ordner der Projektdatei; der Projektname ergibt immer genau einen Ordnernamen (ein `/` darin wird zu `_`); leer gilt `output`
- **Seed** und **Stichtag** — siehe unten
- der **Start-Knopf** des Laufs
- die Übersicht **„Generierte Dateien“**: je ausgewählter Tabelle die Dateiname-Vorlage und die aus der Konfiguration **berechnete Datensatzanzahl** — bei referenzierten Tabellen die Kardinalität entlang der FK-Kette multipliziert (z. B. `2.000 × 1..5 → 2.000..10.000`) —, daneben unter **„Letzter Lauf“** die Anzahl, die der letzte Lauf wirklich erzeugt hat, mit einem Balken zum Größenvergleich. Die Datensätze aus Verknüpfungsketten und aus „Zusätzliche Datensätze“ zählen mit; bestimmt ein Fremdschlüssel mit Bedingungen die Anzahl, beginnt die Spanne bei dem, was sicher entsteht (im Beispiel `25..10.125` Lieferungen)

### Seed und Stichtag

Was einen Lauf wiederholbar macht:

- Alle Zufallswerte leiten sich aus dem **Seed** ab (eine ganze Zahl). Dasselbe Projekt mit demselben Seed erzeugt wieder dieselben Datensätze; ohne Seed würfelt jeder Lauf einen eigenen.
- Der **Stichtag** (`2026-01-31`, auf Wunsch mit Uhrzeit) ist das „Heute“ der erzeugten Daten: Datumswerte, die von jetzt aus zurückrechnen (etwa der Standard für `date`-Spalten, „die letzten 365 Tage“, oder eine Grenze wie `today-90d`), rechnen stattdessen von dort. Leer gilt der Zeitpunkt des Laufs. Die Variablen für Datum und Uhrzeit in Datei- und Ordnernamen zeigen immer den echten Laufzeitpunkt.
- Unter den Feldern steht, **womit der letzte Lauf lief** — auch dann, wenn Seed oder Stichtag gar nicht gesetzt waren. **„Beide übernehmen“** trägt die Werte ein, womit sich jeder Lauf nachträglich wiederholen lässt; dieselben Angaben stehen im Protokoll des Laufs.
- Jede Tabelle, jede Spalte und jede Ziehung aus einer Nachschlageliste hat ihren eigenen Zufallsstrom. Eine neue Tabelle oder Spalte lässt die Werte aller übrigen deshalb unverändert.
- In eigenen Generatoren wiederholen sich `ctx.rng`, `ctx.faker(…)` sowie `numpy.random` und `random`; `uuid.uuid4()` und die Systemzeit nicht. Über verschiedene Versionen von numpy, pandas oder Faker hinweg sind gleiche Werte nicht zugesagt.

### Zusätzliche Python-Pakete

Eigene Generatoren dürfen mehr importieren als `pandas`/`numpy`. Welche Pakete das sind, steht in einer `requirements.txt`, die hier hinterlegt wird — relativ zur Projektdatei oder absolut, wahlweise über einen Dateiauswahl-Dialog.

**Vor** jedem Lauf wird der verknüpfte Interpreter dagegen geprüft (offline, über `importlib.metadata`); fehlt etwas, bricht der Lauf ab und bietet die Installation in einem sichtbaren Terminal an (`pip install -r …`, gestartet direkt mit dem verknüpften Interpreter, sodass es in jeder Shell funktioniert) — installiert wird nichts von allein. Kommentare, `-r`-Verweise und URL-Einträge werden übersprungen; Versionsangaben, Extras und Umgebungsmarker (`paket[extra]>=1.0 ; python_version >= "3.10"`) versteht die Prüfung.

### Tab „Tabellen“

![Projekt-Editor, Tabellen-Tab](images/projekt-editor-tabellen.png)

Alle `.td`-Tabellen des Workspace als Baum-Tabelle, gruppiert nach den **punktgetrennten Segmenten ihres `schema`-Felds** (nicht nach Ordnerstruktur) — `ag.cor.sapbp` ergibt drei verschachtelte Namensraum-Ebenen. Ein Suchfeld filtert live nach Name, Namensraum oder Pfad; das Kontextmenü eines Namensraums bietet „Alle auswählen/abwählen“ und „Alle auf-/zuklappen“ für seinen Teilbaum.

Jede Tabellenzeile hat:

- eine **Checkbox**: Auswählen nimmt alle über Fremdschlüssel und Generator-Referenzen (rekursiv) benötigten Tabellen automatisch mit auf, ebenso die Tabellen, deren Datensätze in ihrer Datei als [Kind-Datensätze](Ausgabeformate#kind-datensätze-verschachteln) verschachtelt werden; benötigte Tabellen lassen sich nicht abwählen, solange eine andere ausgewählte sie noch referenziert — so bleibt jede FK-Spalte im Projekt auflösbar. Bekommt eine Tabelle des Projekts später einen Verweis auf eine Tabelle, die nicht dazugehört, steht diese ohne Häkchen da, die Problems-Ansicht meldet es, und ein Lauf startet erst, wenn sie ausgewählt ist
- ein **Datensätze**-Feld, sobald sie ausgewählt ist: **primäre** Tabellen (ohne ausgehenden Fremdschlüssel) bekommen eine feste Gesamtanzahl (mit Tausendertrennzeichen angezeigt), **referenzierte** Tabellen die Anzahl **je Datensatz** der referenzierten Tabelle — als feste Zahl (`5`) oder Bereich (`1..3`). Tabellen mit führender Nachschlageliste brauchen kein Feld
- einen Knopf zum direkten **Öffnen** der `.td`-Datei

### Tab „Ketten“

![Projekt-Editor, Ketten-Tab](images/projekt-editor-ketten.png)

Die [Verknüpfungsketten](#verknüpfungsketten-tdchain) des Workspace zum Auswählen — festgelegte Folgen zusammengehöriger Datensätze über mehrere Tabellen, jede eine eigene `.tdchain`-Datei. Jede Zeile zeigt den Namen der Kette, ihre Schritte auf einen Blick (`shop.core.kunden → shop.sales.bestellungen → shop.sales.lieferungen`) und ihren Pfad:

- ein **Haken** nimmt die Kette ins Projekt auf. Die Tabellen ihrer Schritte kommen dabei mit, soweit sie noch fehlen — samt allem, was sie über Fremdschlüssel und Generatoren brauchen; ihre Datensatzanzahl ist danach im Tab „Tabellen“ einzutragen. Wird der Haken entfernt, bleiben die Tabellen im Projekt
- das Feld **Anzahl** daneben sagt, wie oft ein Lauf die Kette erzeugt (zunächst `1`); dieselbe Kette kann in mehreren Projekten stehen, je mit eigener Anzahl
- der Knopf der Zeile öffnet die Kette in ihrem Editor, **„Neue Kette…“** legt eine an
- was nicht passt — eine Kette, die es nicht mehr gibt, eine fehlende Anzahl, eine Tabelle der Kette, die nicht zum Projekt gehört, eine Kette mit eigenen Problemen —, steht an der Zeile und in der Problems-Ansicht und hält den Lauf an

### Tab „ER-Diagramm“

![Projekt-Editor, ER-Diagramm](images/projekt-editor-diagramm.png)

Zeigt die ausgewählten Tabellen des Projekts als Diagramm: je Tabelle ein Kasten mit ihren **Schlüsselspalten** (jede PK, jede FK und jede von einer Kante referenzierte Zielspalte), verbunden durch die Fremdschlüssel-Kanten mit der **Kardinalität** am Pfeil; ein Verweis auf die eigene Tabelle erscheint als Schleife, ein [nachträglich gefüllter](#gegenseitige-referenzen-nachträglich-füllen) Fremdschlüssel als gestrichelte Kante (die Tabelle, die zuerst entsteht, steht links), und die Bedingungen eines Fremdschlüssels nennt der Tooltip seines Pfeils. Im Kasten steht die Datensatzanzahl: die geschätzte Spanne aus der Konfiguration und, sobald das Projekt einmal gelaufen ist, die **tatsächliche** Zahl des letzten Laufs.

Die Kästen sind vollautomatisch angeordnet — referenzierte Tabellen links, referenzierende rechts — und rein lesend. Ein Klick auf einen Kasten öffnet die zugehörige `.td`-Datei. Die Ansicht zeigt zunächst das ganze Diagramm und lässt sich danach bewegen:

| Aktion | Maus | Tastatur |
| --- | --- | --- |
| Verschieben | ziehen, oder Mausrad (mit Umschalt: seitwärts) | Pfeiltasten (mit Umschalt: größere Schritte) |
| Zoomen (10 % bis 300 %) | <kbd>Strg</kbd>+Mausrad bzw. Zwei-Finger-Zoom, an der Stelle des Zeigers; Knöpfe zum Verkleinern und Vergrößern | `+` und `-` |
| 100 % | Klick auf die Zoomstufe | `0` |
| Ganzes Diagramm einpassen | Knopf zum Einpassen | `F` |

**„Alle Spalten“** schaltet die Kästen von den Schlüsselspalten auf alle Spalten um (ab 30 weiteren Spalten fasst eine Zeile „+n weitere“ den Rest zusammen). **„SVG“** speichert das Diagramm in natürlicher Größe als eigenständige SVG-Datei — mit den Farben des gerade eingestellten Themes fest in der Datei, sodass sie in Browser, Wiki oder Präsentation genauso aussieht wie im Editor. Im Editor selbst kommen alle Farben aus dem VS-Code-Theme, helle wie dunkle Themes funktionieren also gleichermaßen.

### Python-Interpreter

Der Lauf braucht **Python 3.10 oder neuer** mit `pandas`/`numpy` (plus `faker` für den Faker-Generator, `openpyxl` für den Dateityp Excel und `pyarrow` für Parquet). Optional, aber bei großen Projekten empfohlen: **`duckdb`** als Zwischenspeicher (siehe unten und [Performance](Performance)).

Die Extension nutzt die offizielle API der [Python-Extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python) (`ms-python.python`, als Abhängigkeit deklariert), statt selbst nach Interpretern zu suchen:

- Öffnet man ein Projekt ohne verknüpften Interpreter, fragt die Extension aktiv danach; die Auswahl wird in der Projektdatei gespeichert und beim Öffnen neu aufgelöst — inklusive Warnung, falls der Pfad nicht mehr existiert oder zu alt ist
- Auch direkt über **„Datenschmiede: Python-Interpreter auswählen…“** erreichbar
- Beim Aktivieren prüft die Extension einmal pro Sitzung, ob überhaupt eine Python-3.10+-Installation vorhanden ist, und verweist andernfalls auf [python.org](https://www.python.org/downloads/)

## Generator-Lauf

Gestartet wird über den **Run-Knopf** in der Editor-Titelleiste des Projekt-Editors, den Start-Knopf im Übersicht-Tab, den Befehl **„Datenschmiede: Testdaten generieren“**, <kbd>Strg</kbd>+<kbd>F5</kbd> oder direkt aus der Zeile des Projekts in der Seitenleiste. Ohne offenen Projekt-Editor führt **„Datenschmiede: Testdaten generieren (Projekt auswählen)…“** zum selben Lauf; er fragt zuerst, welches `.tdproject` gemeint ist (bei genau einem entfällt die Frage). Solange der Lauf eines Projekts läuft, startet kein zweiter für dasselbe Projekt: ein weiterer Start meldet nur, dass bereits generiert wird.

![Lauf mit Fortschrittsanzeige und Protokoll](images/generator-lauf.png)

Ablauf:

1. **Reihenfolge bestimmen** — Tabellen topologisch nach Fremdschlüssel- und Generator-Referenzen, innerhalb einer Tabelle Spalte für Spalte (abhängige Spalten nach ihren Quellen, eigener Code zuletzt). Ein Fremdschlüssel, der nachträglich gefüllt wird, zählt dabei nicht: Seine Spalte entsteht, sobald die Tabelle existiert, auf die er zeigt
2. **Daten erzeugen** — vektorisiert über pandas/numpy; referenzierte Tabellen entstehen über die Kardinalität je Datensatz der referenzierten Tabelle, die treibende FK-Spalte gleich mit. Bei einer führenden Nachschlageliste ergibt sich die Anzahl stattdessen aus der Liste. Dazu kommen die zusätzlichen Datensätze der Fremdschlüssel und die Datensätze der Verknüpfungsketten, deren Bedingungsspalten passend gemacht werden. Doppelte Werte eindeutiger Spalten werden gezielt neu gezogen; zuletzt werden die Leer-Anteile geleert. Zum Schluss prüft der Lauf, dass diese Datensätze ihre Bedingungen erfüllen und jede Verknüpfung einer Kette stimmt — sonst bricht er ab
3. **Schreiben** — eine Datei je Tabelle im konfigurierten Dateityp (CSV, Excel, JSON, XML, SQL, Parquet, feste Satzlänge oder ein eigener Dateigenerator) in den aufgelösten Ausgabeordner; temporäre Tabellen werden erzeugt, aber nicht geschrieben. Verschachtelt eine Datei die Datensätze anderer Tabellen, wird sie erst geschrieben, sobald diese erzeugt sind — das Protokoll sagt das dazu
4. **Ladeskript** — sobald mindestens eine Tabelle als SQL geschrieben wurde, entsteht zusätzlich `load_order.sql` mit der Reihenfolge der SQL-Dateien und den Fremdschlüsseln (siehe [SQL-Skript](Ausgabeformate#sql-skript))

Der Fortschritt erscheint als **abbrechbare Benachrichtigung** mit Fortschrittsbalken. Das vollständige Protokoll — Tabellen, Spalten mit Werteanzahl, `ctx.log`-Ausgaben, Python-Tracebacks — steht im Ausgabekanal **„Datenschmiede“**; dort steht auch, welcher Zwischenspeicher verwendet wird und mit welchem Seed und Stichtag der Lauf erzeugt hat. Fehlende Python-Pakete werden mit Ein-Klick-Installation in einem sichtbaren Terminal gemeldet — Excel braucht zusätzlich `openpyxl`, Parquet `pyarrow`; beide werden erst beim Schreiben geladen. Ein unbekannter Dateityp bricht den Lauf ab.

### Speicherverhalten

Fertige Tabellen wandern sofort aus dem Arbeitsspeicher in einen **Zwischenspeicher**: Nur die Tabelle, die gerade erzeugt wird, liegt vollständig im RAM; alles bereits Fertige wird spaltenweise zurückgelesen, wenn eine spätere Tabelle es braucht (FK-Ziehung, `ctx.table`, `ctx.related`, zeilentreue Nachschlage-Ziehungen über FK-Grenzen).

Ist das Python-Paket **`duckdb`** installiert, liegt dieser Zwischenspeicher in einer temporären DuckDB-Datenbank (nach dem Lauf gelöscht), sonst im Arbeitsspeicher. Zusätzlich arbeitet der Lauf **kettenweise in die Tiefe**: eine FK-Kette wird fertiggestellt, bevor die nächste beginnt, damit Elterntabellen früh freigegeben werden können. Gemessene Zahlen stehen unter [Performance](Performance).

## Umbenennen und Verwendungen

Weil alles über Namen verknüpft ist, zieht eine Umbenennung Kreise: der Fremdschlüssel einer anderen Tabelle, der Parameter eines Generators, ein `{spalte}`-Platzhalter, ein Knoten der Zielstruktur. Die Extension kennt diese Stellen und folgt dem neuen Namen dorthin.

| Was | Wo der Name verwendet wird |
| --- | --- |
| **Tabelle** (`schema.name`) | Fremdschlüssel anderer Tabellen, Generator-Parameter vom Typ Tabelle, Kind-Datensätze einer Zielstruktur, die Schritte und Verknüpfungen der Verknüpfungsketten |
| **Spalte** | Fremdschlüssel, die auf sie zeigen, und deren Bedingungen; Verknüpfungen und Bedingungen der Verknüpfungsketten; in der eigenen Tabelle: Parameter vom Typ „eigene Spalte“, `{spalte}`-Platzhalter, `{column:spalte}` in Datei-, Blatt- und Tabellennamen, Zielstruktur (JSON/XML), Satzaufbau |
| **Nachschlageliste** | Generator-Parameter vom Typ Liste (auch die eigener Generatoren), führende Nachschlageliste |
| **Spalte einer Liste** | die Spaltenauswahl der Generatoren, die aus der Liste lesen |
| **Generator / Dateigenerator** | `custom:<name>` als Generator einer Spalte bzw. als Dateityp einer Tabelle |
| **Verknüpfungskette** | die Projekte, die sie auswählen |

- **Im Editor umbenannt**: Wird der Name einer Tabelle, einer Spalte, einer Liste, einer Listenspalte oder einer Kette geändert und das Feld verlassen, bietet eine Meldung an, die Verweise nachzuziehen („… heißt jetzt …“, mit der Zahl der Stellen und Dateien). Dasselbe geschieht, wenn ein Generator in seinem Notebook einen neuen Namen bekommt und gespeichert wird. Die Einstellung `datenschmiede.updateReferencesOnRename` legt fest, ob gefragt, immer oder nie nachgezogen wird (siehe [Einstellungen](#einstellungen)).
- **„Umbenennen…“** (Kontextmenü der Seitenleiste, Explorer → **Datenschmiede**, Befehlspalette für den Editor im Vordergrund) benennt ausdrücklich um: die Tabelle bzw. Liste selbst oder eine ihrer Spalten, eine Verknüpfungskette, einen Generator oder Dateigenerator — samt aller Verweise in einem Schritt, den ein **Rückgängig** vollständig zurücknimmt. Ein Name, den es schon gibt, wird abgelehnt.
- **„Verwendungen anzeigen“** listet die Stellen auf; <kbd>Enter</kbd> öffnet die Datei im Editor, der Knopf der Zeile ihren Text an der Stelle. Namen, die nur im Python-Code eines Generators stehen (`ctx.table("…")`), erscheinen getrennt als *im Code genannt* — sie werden angezeigt, aber nie geändert.
- **„Löschen…“** in der Seitenleiste verschiebt eine Datei in den Papierkorb und sagt vorher, was sie noch verwendet — auch die Projekte, die eine Tabelle auflisten oder eine Kette auswählen.
- **Dateien verschieben**: Projekte führen ihre Tabellen über den Pfad. Wird eine `.td`-Datei (oder ein Ordner darüber) im Explorer umbenannt oder verschoben, werden die Pfade in den `.tdproject`-Dateien mitgeführt; VS Code fragt dabei selbst nach, ob die Extension das tun darf.

![Verwendungen einer Tabelle](images/verwendungen.png)

Geändert werden nur Dateien, die so auf der Platte stehen, wie die Editoren sie schreiben. Eine Datei mit handgeschriebenen Teilen (Kommentare, eigene Anordnung) oder mit Syntaxfehlern bleibt unangetastet und wird in der Meldung genannt; die Problems-Ansicht zeigt dann, was in ihr nicht mehr passt. Wird im Editor umbenannt, sind die Namensänderung und das Nachziehen zwei Rückgängig-Schritte.

## Kommandozeile

Ein Projekt lässt sich auch **ohne den Editor** erzeugen — in einem Terminal, einem Skript oder einer Pipeline. Die Extension bringt dafür `dist/cli.js` mit: dieselben Dateien, derselbe Plan und derselbe Läufer wie beim Run-Knopf, nur dass **Node.js** (ab Version 20) den Aufruf übernimmt statt VS Code.

```bash
node <Erweiterung>/dist/cli.js run webshop.tdproject
node <Erweiterung>/dist/cli.js validate .
```

Den fertigen Aufruf für ein Projekt legt **„Datenschmiede: Kommandozeile kopieren“** in die Zwischenablage (Befehlspalette, Kontextmenü des Projekts in Seitenleiste und Explorer) — samt dem Pfad der installierten Extension, der sich mit jeder Version ändert, und dem Workspace-Ordner als `--root`. Für eine Pipeline genügt die `.vsix` eines Releases: Sie ist ein ZIP-Archiv, entpackt liegt die Kommandozeile unter `extension/dist/cli.js` und bringt alles mit, was sie braucht. In einem ausgecheckten und gebauten Repository macht `npm link` daraus den Befehl `datenschmiede`.

### `run <projekt.tdproject>`

Erzeugt die Dateien des Projekts und meldet Tabelle für Tabelle, was entstanden ist.

| Option | Wirkung |
| --- | --- |
| `--root <Ordner>` | Workspace-Ordner: darauf beziehen sich die Tabellenpfade des Projekts, und darin werden Nachschlagelisten und Generatoren gesucht. Ohne die Option ist es der nächste Ordner oberhalb der Projektdatei, unter dem alle Tabellen des Projekts liegen |
| `--python <Pfad>` | Interpreter (Python ab 3.10). Ohne die Option: die Umgebungsvariable `DATENSCHMIEDE_PYTHON`, dann der im Projekt verknüpfte Interpreter, sofern es ihn auf diesem Rechner gibt, dann `python` bzw. `python3` aus dem Suchpfad |
| `--seed <Zahl>`, `--date <Datum>` | Seed und Stichtag dieses Laufs statt der im Projekt gesetzten |
| `--output <Ordner>` | Ausgabeordner statt des im Projekt gesetzten, relativ zum aktuellen Ordner; Variablen wie `{date}` gelten weiter |
| `--scale <Faktor>` | multipliziert die festen Datensatzanzahlen — `0.1` für einen schnellen Probelauf, `10` für einen Lasttest. Anzahlen je referenziertem Datensatz (`1..3`) bleiben, sie wachsen über ihre Elterntabellen mit. Die Anzahl der Verknüpfungsketten und die zusätzlichen Datensätze eines Fremdschlüssels werden mitskaliert |
| `--check` | hält vor dem Erzeugen an: liest alles, baut den Plan, prüft Interpreter und Pakete und sagt, ob der Lauf starten kann |
| `--emit-plan <Datei>` | schreibt den Plan des Laufs als JSON (`-` für die Standardausgabe) und hält an — ganz ohne Python |
| `--json` | gibt den Fortschritt als JSON-Zeilen aus: die Ereignisse des Läufers, unverändert |

Fehlt ein Python-Paket — eines des Läufers oder eines aus der Requirements-Datei des Projekts —, nennt der Aufruf den passenden `pip install`-Befehl und endet; installiert wird nichts von selbst. Ein mit <kbd>Strg</kbd>+<kbd>C</kbd> abgebrochener Lauf räumt seine temporären Dateien auf.

### `validate [Ordner]`

Prüft alle Dateien des Ordners (ohne Angabe: des aktuellen) nach denselben Regeln wie die [Problems-Ansicht](#validierung-problems-ansicht) und gibt je Befund eine Zeile aus:

```text
tables/sales/positionen.td:64:1: Fehler [fk-table-not-found] Fremdschlüssel-Spalte „artikel_nr“ referenziert die Tabelle „shop.core.artikel“, die nicht gefunden wurde. …
```

| Option | Wirkung |
| --- | --- |
| `--python <Pfad>` | prüft mit diesem Interpreter auch den Code der Generatoren: die Syntax aller Methoden und die `validate`-Methode je Spalte. Ohne die Option entfallen diese beiden Prüfungen — der Editor hat immer einen Interpreter, eine Pipeline nicht unbedingt |
| `--strict` | Warnungen zählen als Probleme |
| `--json` | ein JSON-Dokument mit allen Befunden statt der Zeilen |

### Rückgabewerte und Sprache

| Wert | Bedeutung |
| --- | --- |
| `0` | fertig |
| `1` | das Erzeugen ist fehlgeschlagen (Fehler im Läufer oder in eigenem Code) |
| `2` | Probleme in den Dateien: das Projekt ist nicht lauffähig, oder `validate` hat Fehler gefunden |
| `3` | kein brauchbarer Interpreter, oder es fehlen Pakete |
| `4` | Datei oder Ordner nicht gefunden |
| `64` | falscher Aufruf |
| `130` | abgebrochen |

Die Meldungen erscheinen in der Sprache des Systems; `--lang de` bzw. `--lang en` oder die Umgebungsvariable `DATENSCHMIEDE_LANG` legen sie fest. `--help` listet alle Optionen, `--version` nennt die Version der Extension.

## Validierung (Problems-Ansicht)

Eine Workspace-weite Hintergrund-Prüfung validiert **alle** Datenschmiede-Dateien — auch die, die in keinem Editor geöffnet sind — und trägt Probleme mit Sprungziel in VS Codes **Problems-Ansicht** ein (<kbd>Strg</kbd>+<kbd>Umschalt</kbd>+<kbd>M</kbd>); die Editoren markieren dieselben Probleme zusätzlich direkt am Feld. `validate` auf der [Kommandozeile](#kommandozeile) prüft nach denselben Regeln.

![Problems-Ansicht mit Datenschmiede-Meldungen](images/problems.png)

Gemeldet werden unter anderem:

- fehlende oder nicht (mehr) existierende FK-Ziele, eine FK-Spalte, die auf sich selbst zeigt, und eine ungültige maximale Tiefe einer Hierarchie
- an den Bedingungen eines Fremdschlüssels: eine fehlende Spalte, ein fehlender Wert, wo der Vergleich einen braucht, ein unbekannter Vergleich, eine Spalte, die die referenzierte Tabelle nicht hat, und in einer Hierarchie eine Bedingung auf die Fremdschlüssel-Spalte selbst; „Zusätzliche Datensätze“ mit ungültiger Anzahl, an einem Verweis auf die eigene Tabelle oder für eine Tabelle mit führender Nachschlageliste; „Nachträglich füllen“ an einem Verweis auf die eigene Tabelle
- fehlende oder ungültige Generator-Parameter — auch Grenzen in falscher Reihenfolge (`min` größer als `max`)
- `{spalte}`-Platzhalter, die auf eine nicht existierende Spalte (oder auf die Spalte selbst) zeigen
- Referenzen auf umbenannte oder gelöschte Tabellen, Spalten, Nachschlagelisten, Generatoren und Dateigeneratoren
- zyklische Referenzen zwischen Tabellen (sofern nicht einer der beteiligten Fremdschlüssel nachträglich gefüllt wird) und zwischen Spalten
- ungültige Leer-Anteile und solche, die nicht gehen: am Primärschlüssel und am Fremdschlüssel, der die Datensatzanzahl bestimmt
- ein eindeutiger Fremdschlüssel, der die Datensatzanzahl bestimmt, mit mehr als `1` bzw. `0..1` Datensätzen je Elternsatz im Projekt
- unbenannte oder nicht zugeordnete Knoten der JSON-/XML-Zielstruktur, Kind-Datensätze ohne Tabelle oder über eine Spalte, die kein Fremdschlüssel hierher ist, und Felder des Satzaufbaus ohne Spalte oder Breite
- ein unbekannter Dateityp und eine ungültige Zahl von Nachkommastellen für Parquet
- fehlende oder ungültige Datensatzanzahlen, verschwundene Tabellendateien, Tabellen, die eine Tabelle des Projekts braucht, die aber nicht zum Projekt gehören, sowie ein ungültiger Seed oder Stichtag im Projekt
- an Verknüpfungsketten, in der `.tdchain`-Datei an der Zeile des Schritts: eine Kette ohne Schritte, ein Schritt ohne Tabelle, mit einer Tabelle, die es nicht gibt, oder mit einer, die eine führende Nachschlageliste hat, eine fehlende oder nicht (mehr) passende Verknüpfung, eine Verknüpfung über einen Verweis auf die eigene Tabelle, derselbe Fremdschlüssel für beide Nachbarn eines Schritts, unvollständige oder ungültige Bedingungen und Bedingungen auf Spalten, die es nicht gibt
- an den Ketten eines Projekts, an der Zeile ihres `[[chains]]`-Eintrags: ein Eintrag ohne Namen, eine Kette, die es nicht gibt, eine fehlende oder ungültige Anzahl, eine Tabelle der Kette, die nicht zum Projekt gehört, eine Kette mit eigenen Problemen und eine, deren Schritte noch in der Projektdatei stehen
- fehlende oder ungültige Gewichte in Nachschlagelisten
- doppelt vergebene Namen, in jeder beteiligten Datei: zwei Tabellen mit demselben `schema.name`, zwei Generatoren, Dateigeneratoren, Nachschlagelisten oder Verknüpfungsketten gleichen Namens. Verweise laufen über den Namen und können die Dateien nicht auseinanderhalten; bis das behoben ist, gilt überall — in den Editoren wie im Lauf — die Datei, deren Pfad alphabetisch zuerst kommt
- an Generatoren ein fehlender Name, unbenannte, doppelte oder unbekannt typisierte Parameter, eine `parameters()`-Zelle ohne Literal-Liste und eine leere `generate`-Methode; an Dateigeneratoren ein fehlender Name, eine unbekannte Struktur, eine unbrauchbare Dateiendung und eine leere `write`-Methode
- Python-Syntaxfehler in den Code-Zellen von `.tdgen` und `.filegen` (nur übersetzt, nie ausgeführt) sowie Meldungen aus eigenen `validate`-Methoden
- kaputtes TOML/CSV mit genauer Zeile und Spalte

## Befehle und Tastenkürzel

| Befehl | Wirkung |
| --- | --- |
| **Datenschmiede: Neue Tabelle erstellen…** | legt eine `.td` an |
| **Datenschmiede: Neue Nachschlageliste erstellen…** | legt eine `.lkp` an |
| **Datenschmiede: Neue Nachschlageliste aus CSV…** | legt eine `.lkp` mit den Zeilen einer CSV-Datei an |
| **Datenschmiede: Neuen Generator erstellen…** | legt eine `.tdgen` an |
| **Datenschmiede: Neuen Dateigenerator erstellen…** | legt eine `.filegen` an |
| **Datenschmiede: Neue Verknüpfungskette erstellen…** | legt eine `.tdchain` an |
| **Datenschmiede: Neues Testdatenprojekt erstellen…** | legt eine `.tdproject` an |
| **Datenschmiede: Tabellen importieren…** | leitet Tabellendefinitionen aus einem SQL-Skript, einem BigQuery-Schemaexport oder Datendateien ab |
| **Datenschmiede: BigQuery-Schemaabfrage kopieren** | legt die Abfrage für den BigQuery-Import in die Zwischenablage |
| **Datenschmiede: Python-Interpreter auswählen…** | verknüpft einen Interpreter mit dem Projekt |
| **Datenschmiede: Testdaten generieren** | startet den Lauf des offenen Projekts |
| **Datenschmiede: Testdaten generieren (Projekt auswählen)…** | fragt zuerst nach dem Projekt |
| **Datenschmiede: Kommandozeile kopieren** | legt den Aufruf der Kommandozeile für das Projekt in die Zwischenablage |
| **Datenschmiede: Datei-Vorschau** | erzeugt 20 Datensätze als fertige Datei |
| **Datenschmiede: Umbenennen…** | benennt eine Tabelle, Liste, Spalte, Verknüpfungskette oder einen Generator samt aller Verweise um |
| **Datenschmiede: Verwendungen anzeigen** | listet die Stellen, die einen Namen verwenden |
| **Datenschmiede: Schema filtern…** | grenzt die Schema-Ansicht ein |

Nur in den Menüs der Seitenleiste stehen „Schema-Filter aufheben“, „Alle aufklappen“, „Als Text öffnen“, „Im Explorer anzeigen“ und „Löschen…“.

Die „Neu…“-Befehle stehen auch im **Kontextmenü des Explorers** unter **Datenschmiede** und als **+** in der Titelzeile der Ansichten der Seitenleiste. Aus dem Explorer heraus landet die neue Datei im angeklickten Ordner; sonst fragt der Befehl nach dem Ordner und schlägt zuerst die vor, in denen schon Dateien dieser Art liegen (gibt es nur einen Ort, entfällt die Frage). Im Explorer-Untermenü stehen außerdem „Testdaten generieren“ und „Kommandozeile kopieren“ auf einer `.tdproject`, „Datei-Vorschau“ auf einer `.td`, „Tabellen importieren…“, „Neue Nachschlageliste aus CSV…“ auf Ordnern und auf `.csv`-, `.tsv`- und `.txt`-Dateien sowie „Verwendungen anzeigen“ und „Umbenennen…“ auf `.td`, `.lkp`, `.tdgen`, `.filegen` und `.tdchain`.

<kbd>Strg</kbd>+<kbd>F5</kbd> — VS Codes gewohntes „Starten ohne Debugging“ — startet das, worum es im gerade offenen Editor geht: im Projekt den Lauf, in einer Tabelle die Datei-Vorschau. Es greift nur, solange einer dieser beiden Editoren im Vordergrund ist; überall sonst behält das Kürzel seine übliche Bedeutung. Umbelegen lässt es sich wie jedes andere über **Datei → Einstellungen → Tastenkombinationen**.

### Einstellungen

| Einstellung | Wirkung |
| --- | --- |
| `datenschmiede.updateReferencesOnRename` | Was mit den Verweisen geschieht, wenn eine Tabelle, eine Spalte, eine Nachschlageliste, eine Verknüpfungskette oder ein Generator im Editor umbenannt oder eine Tabellendatei verschoben wird: `prompt` (Standard) fragt jedes Mal, `always` zieht sie ohne Rückfrage nach, `never` lässt sie, wie sie sind — die Problems-Ansicht meldet dann, was sich nicht mehr auflösen lässt |

## Sprache

Die Oberfläche ist auf **Englisch** und **Deutsch** verfügbar und folgt der Anzeigesprache von VS Code; die Kommandozeile folgt der Sprache des Systems (oder `--lang`). Die Screenshots dieses Wikis zeigen die englische Oberfläche mit deutschen Inhalten aus dem Beispielprojekt.
