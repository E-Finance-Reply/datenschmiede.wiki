Alle Funktionen im Detail. Der schrittweise Einstieg steht im [Benutzerhandbuch](Benutzerhandbuch), die Ausgabeseite unter [Ausgabeformate](Ausgabeformate), die Generatoren unter [Generatoren](Generatoren), die Dateisyntax unter [Dateiformate](Dateiformate).

## Konzept

Datenschmiede erzeugt **synthetische Testdaten** aus sechs Arten von Klartext-Dateien, für die die Extension grafische Editoren mitbringt:

| Datei | Inhalt | Editor |
| --- | --- | --- |
| `.td` | eine Tabellendefinition | Table Editor (Webview, 3–4 Tabs) |
| `.tdset` | eine Mengenoperation | Mengenoperations-Editor (Webview, 2–3 Tabs) |
| `.lkp` | eine Nachschlageliste | Lookup-Editor (Webview, 2 Tabs) |
| `.tdgen` | ein Spaltengenerator (Python) | Notebook mit Python-Kernel |
| `.filegen` | ein Dateigenerator (Python) | Notebook mit Python-Kernel |
| `.tdproject` | ein Testdatenprojekt | Projekt-Editor (Webview, 3 Tabs) |

Drei Eigenschaften ziehen sich durch alles:

- **Referenzen über logische Namen.** Tabellen werden als `schema.name` referenziert, Nachschlagelisten über ihren Namen, Generatoren als `custom:<name>` — nie über Dateipfade. Dateien dürfen umbenannt und verschoben werden; wird dagegen ein *Name* geändert, bietet die Extension an, die Verweise nachzuziehen (siehe [Umbenennen und Verwendungen](#umbenennen-und-verwendungen)), und was sich nicht mehr auflösen lässt — etwa nach dem Löschen einer Datei —, melden alle betroffenen Stellen als Problem.
- **Klartext, git-freundlich.** Unter der Haube sind alle Dateien TOML bzw. CSV in einem festen Layout. Per Rechtsklick auf den Tab → **„Reopen Editor With…“ → Text Editor** lässt sich jede als Rohtext bearbeiten — mit Syntaxhervorhebung, auch in Diffs und bei Merge-Konflikten: Abschnitte, Schlüssel, Werte und `{platzhalter}` in den TOML-Dateien, der Python-Code der Generatoren als Python.
- **Markdown überall.** Beschreibungen an Tabellen, Spalten, Mengenoperationen, Listen, Generatoren und Projekten werden gerendert angezeigt und per Klick als Rohtext bearbeitet — sie sind die eingebaute Dokumentation des Datenmodells und erscheinen auch in Tooltips und Auswahllisten. Ein Link mit relativem Ziel (`[laender](../../lookups/laender.lkp)`) öffnet die Datei in ihrem Editor; das Ziel wird relativ zur Datei mit der Beschreibung aufgelöst und muss im Workspace liegen.

## Die Seitenleiste

Die Extension bringt einen eigenen Eintrag in der **Aktivitätsleiste** mit fünf Ansichten über den ganzen Workspace:

![Seitenleiste mit den fünf Ansichten](images/sidebar.png)

| Ansicht | Zeigt |
| --- | --- |
| **Projekte** | alle `.tdproject`-Dateien |
| **Schema** | alle Tabellen, verschachtelt nach den punktgetrennten Segmenten ihres `schema`-Felds |
| **Mengenoperationen** | alle `.tdset`-Dateien, unter ihrem Namen `schema.name` |
| **Nachschlagelisten** | alle `.lkp`-Dateien |
| **Generatoren** | alle `.tdgen`- und `.filegen`-Dateien, am Symbol unterscheidbar |

Beschriftet wird mit dem Namen **aus** der Datei, nicht mit dem Dateinamen — der steht im Tooltip, unter der gerendert dargestellten Beschreibung. Ein Klick öffnet die Datei im passenden Editor. Eine Datei mit kaputtem TOML hat keinen Namen; sie erscheint mit Warnsymbol und Pfad, damit sie sich öffnen und reparieren lässt.

In der Titelzeile jeder Ansicht legt **+** eine neue Datei dieser Art an (in der Ansicht **Generatoren** je einer für Generator und Dateigenerator); die Ansicht **Schema** bietet dort außerdem „Tabellen importieren…“, die Ansicht **Nachschlagelisten** „Neue Nachschlageliste aus CSV…“. Eine leere Ansicht sagt, wofür sie da ist, und bietet das Anlegen der ersten Datei an.

Was sich mit einem Eintrag tun lässt:

| Eintrag | Symbol in der Zeile | Kontextmenü |
| --- | --- | --- |
| Projekt | „Testdaten generieren“ | „Testdaten generieren“, „Kommandozeile kopieren“ |
| Tabelle, Mengenoperation | „Datei-Vorschau“, „Verwendungen anzeigen“ | „Datei-Vorschau“, „Verwendungen anzeigen“, „Umbenennen…“ |
| Nachschlageliste, Generator, Dateigenerator | „Verwendungen anzeigen“ | „Verwendungen anzeigen“, „Umbenennen…“ |

Das Kontextmenü jeder Datei — auch einer mit kaputtem TOML — bietet zusätzlich **„Als Text öffnen“** (die Datei statt des Editors), **„Im Explorer anzeigen“** und **„Löschen…“**, das sie in den Papierkorb verschiebt und vorher sagt, was sie noch verwendet.

Die **Schema-Ansicht** hat zusätzlich einen **Filter** („Schema filtern…“, Trichter in der Titelleiste) und **„Alle aufklappen“**. Der Filter läuft gegen den vollen logischen Namen, sodass sowohl `shop` als auch `kunden` die Tabelle `shop.core.kunden` findet; ist er aktiv, steht er in der Titelzeile der Ansicht, und an der Stelle des Trichters hebt **„Schema-Filter aufheben“** ihn wieder auf — eine gefilterte Ansicht soll nicht wie der ganze Workspace aussehen.

## Tabellen (`.td`)

Jede `.td`-Datei beschreibt **eine Tabelle** und öffnet als Editor mit drei Tabs — „Übersicht“, „Spalten“ und „Beziehungen“ (siehe [Beziehungen](#beziehungen-nur-bestimmte-datensätze-referenzieren)); die Dateitypen JSON, XML und feste Satzlänge bringen je einen vierten mit (siehe [Ausgabeformate](Ausgabeformate)).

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

Geändert wird das Ziel später über den **Stift in den Zeilenaktionen**; der Fremdschlüssel-Generator zeigt das Ziel in seiner Anzeige (`Fremdschlüssel → shop.core.kunden.kunden_nr`).

Die **erste** FK-Spalte einer Tabelle, die auf eine *andere* Tabelle zeigt und nicht nachträglich gefüllt wird, ist die **treibende**: Sie bestimmt zusammen mit der Kardinalität des Projekts die Datensatzanzahl. Jede weitere FK-Spalte zieht nur Werte aus ihrer referenzierten Spalte.

Steht das Ziel, zeigt derselbe Dialog darunter für einen Verweis auf eine *andere* Tabelle den Haken **„Nachträglich füllen“** (siehe [Gegenseitige Referenzen](#gegenseitige-referenzen-nachträglich-füllen)) und für einen Verweis auf die eigene Tabelle die **maximale Tiefe** (siehe [Hierarchien](#hierarchien-fremdschlüssel-auf-die-eigene-tabelle)). Auf welche Datensätze der Fremdschlüssel zeigen darf, legt der Dialog nicht fest: Er verweist mit **„Beziehungen öffnen“** auf den Tab „Beziehungen“.

#### Beziehungen: nur bestimmte Datensätze referenzieren

Ein Fremdschlüssel zeigt normalerweise auf *irgendeinen* Datensatz der referenzierten Tabelle. Der Tab **„Beziehungen“** schränkt das ein — für **alle Fremdschlüssel der Tabelle zugleich**. Eine Tabelle hat keine, eine oder beliebig viele Beziehungen (ihre Zahl steht im Titel des Tabs); jede ist eine Karte mit einem Block je Fremdschlüssel-Spalte, und in jedem Block stehen die **Bedingungen**, die ein Datensatz der referenzierten Tabelle erfüllen muss: Zeilen aus **Spalte der referenzierten Tabelle**, **Vergleich** und **Wert**.

![Tab „Beziehungen“ mit einer Beziehung](images/table-editor-beziehungen.png)

- **Eine Beziehung, ein Fremdschlüssel**: Eine Lieferung gibt es nur zu Bestellungen mit `status in VERSANDT, GELIEFERT`.
- **Eine Beziehung, mehrere Fremdschlüssel**: Jeder Datensatz erfüllt alle Blöcke gleichzeitig — eine Verknüpfungstabelle `kunde_produkt` nur aus Kunden mit `aktiv = true` **und** Produkten mit `lieferbar = true`.
- **Mehrere Beziehungen**: Jeder Datensatz der Tabelle gehört zu **genau einer** — „Kunden aus Deutschland bekommen Produkte, die in Deutschland verkauft werden“ neben „Kunden aus Österreich bekommen österreichische Produkte“. So entsteht eine Verknüpfungstabelle, deren Paare zusammenpassen, statt jeden Kunden mit jedem Produkt zu mischen.
- Ein Fremdschlüssel **ohne Bedingungen** in einer Beziehung ist dort nicht eingeschränkt, und in einer Tabelle **ohne Beziehung** darf jeder Fremdschlüssel auf jeden Datensatz zeigen.

![Tab „Beziehungen“ mit zwei Beziehungen über zwei Fremdschlüssel](images/table-editor-beziehungen-mehrere.png)

Das Bild zeigt eine Verknüpfungstabelle aus Kunden und Produkten mit zwei Beziehungen. Ihr erster Fremdschlüssel bestimmt die Datensätze: Jede Beziehung erzeugt Einträge für die Kunden, die zu ihr passen. Die erste legt außerdem einen hochpreisigen Artikel an, falls es keinen gibt (siehe [Fehlende Datensätze erzeugen](#fehlende-datensätze-erzeugen)). Die Tabelle `merkzettel` ist für dieses Bild gebaut und gehört nicht zum mitgelieferten Beispiel.

Jede Beziehung kann einen **Namen** tragen (er steht in Meldungen, im Protokoll des Laufs und im ER-Diagramm; ohne Namen zählt ihre Nummer). Die Anzeige des Fremdschlüssel-Generators nennt die Bedingungen dahinter (`Fremdschlüssel → shop.sales.bestellungen.bestell_nr (status in VERSANDT, GELIEFERT)`), bei mehreren Beziehungen deren Anzahl (`(2 Beziehungen)`), und das ER-Diagramm zeigt sie im Tooltip des Pfeils.

| Vergleich | Bedeutung |
| --- | --- |
| `=`, `!=` | gleich bzw. ungleich dem Wert. Bleibt der Wert **leer**, heißt `=`: Datensätze **ohne** Wert in dieser Spalte, und `!=`: Datensätze **mit** einem Wert |
| `<`, `<=`, `>`, `>=` | kleiner bzw. größer — für Zahlen, Datums- und Zeitwerte, bei Texten alphabetisch |
| `in` | einer von mehreren Werten, durch Komma getrennt (`DE, AT, CH`); ein Komma im Wert selbst wird als `\,` geschrieben |

- Ab der zweiten Bedingung eines Blocks steht davor, wie sie mit der vorigen verknüpft ist: **und** oder **oder**. „und“ bindet stärker, wie in SQL: `status = aktiv` und `land = DE` oder `vip = true` heißt *(aktiv und DE) oder vip*. Eine Klammer um ein „oder“ gibt es nicht — wer `a und (b oder c)` meint, schreibt `a und b oder a und c`, oder nimmt für Werte derselben Spalte `in`.
- Der Wert ist eine **Konstante** und wird so gelesen, wie die verglichene Spalte ihre Werte hält: als Zahl, als Wahrheitswert (`true`/`false`, `ja`/`nein`, `1`/`0`), als Datum oder Zeitpunkt — auch relativ zum Stichtag wie `today-90d` — oder als Uhrzeit, sonst als Text (Groß- und Kleinschreibung zählen). Passt er nicht zur Spalte (`abc` für eine Zahl), bricht der Lauf mit einer Meldung ab, die Spalte und Bedingung nennt.
- Ein Datensatz **ohne Wert** in der verglichenen Spalte erfüllt keinen Vergleich außer `!=`.
- Ein **eindeutiger** Fremdschlüssel verteilt sich auf die passenden Datensätze, über alle Beziehungen hinweg jeden höchstens einmal; reichen sie nicht für alle Datensätze, bricht der Lauf mit einer Meldung ab. Ein **Leer-Anteil** wirkt wie sonst obendrauf.
- Erfüllt **kein** Datensatz die Bedingungen, bleibt die Spalte bei den Datensätzen dieser Beziehung leer (bzw. die Beziehung ohne Datensätze), und das Protokoll des Laufs sagt es.
- Verglichen wird mit den Spalten der referenzierten Tabelle, auch mit verborgenen. Fehlt eine davon, etwa nach einer Umbenennung von Hand, meldet es die Problems-Ansicht; eine Umbenennung über die Extension zieht die Bedingung mit — auch dann, wenn die Fremdschlüssel-Spalte selbst umbenannt wird (siehe [Umbenennen und Verwendungen](#umbenennen-und-verwendungen)).
- Wird die referenzierte **Tabelle** eines Fremdschlüssels gewechselt, das FK-Häkchen entfernt oder die Spalte gelöscht, entfallen seine Bedingungen in allen Beziehungen — sie nennen Spalten der bisherigen Tabelle. Eine andere Spalte derselben Tabelle zu wählen behält sie.

##### Welcher Datensatz zu welcher Beziehung gehört

Wie viele Datensätze eine Tabelle bekommt, legt **immer das Projekt** fest — eine Beziehung hat keine eigene Anzahl. Sie sagt nur, wie sich diese Datensätze auf die Beziehungen verteilen:

![Tab „Beziehungen“ mit zwei Beziehungen und ihren Anteilen](images/table-editor-beziehungen-anteile.png)

Im Bild gehen 70 % der Gutscheine an Stammkunden und 30 % an Kunden mit Newsletter. Die Tabelle `gutscheine` ist für dieses Bild gebaut und gehört nicht zum mitgelieferten Beispiel: Ihr Fremdschlüssel wird [nachträglich gefüllt](#gegenseitige-referenzen-nachträglich-füllen) und bestimmt deshalb nicht die Datensatzanzahl — die Tabelle hat eine eigene Anzahl im Projekt.

- Hat die Tabelle eine **eigene Anzahl** im Projekt oder eine führende Nachschlageliste, steht an jeder Beziehung das Feld **„Anteil“** — sobald es mehr als eine gibt. Die Zahlen sind **Gewichte** und werden auf 100 % umgerechnet: `70` und `30` ergeben 70 % und 30 %, `30` und `30` je die Hälfte, `2` und `1` zwei Drittel und ein Drittel. Neben dem Feld steht, worauf der Anteil hinausläuft (`= 66,7 %`). Ein Anteil von `0` gibt einer Beziehung keinen Datensatz.
- Bleiben **alle** Anteile leer, werden die Datensätze **gleichmäßig** verteilt (100 Datensätze und drei Beziehungen: 34, 33, 33). Sobald ein Feld gefüllt ist, brauchen alle eines; ein fehlender Anteil, einer, der keine Zahl ab 0 ist, und Anteile, die alle `0` sind, stehen in der Problems-Ansicht und halten den Lauf an.
- Die Datensätze stehen eine Beziehung nach der anderen in der Datei. Gerundet wird auf ganze Datensätze: Jede Beziehung bekommt ihren Anteil abgerundet, und was übrig bleibt, geht an die, die dabei am meisten verloren haben (10 Datensätze im Verhältnis `1` zu `2`: 3 und 7).
- Bestimmt ein Fremdschlüssel die **Datensatzanzahl** der Tabelle (der erste auf eine andere Tabelle; im Tab als *bestimmt die Datensätze* markiert), gibt es das Feld nicht: Dort erzeugt **jede Beziehung eigene Datensätze** — für jeden Datensatz der referenzierten Tabelle, auf den dieser Fremdschlüssel in ihr zeigen darf, so viele, wie die Kardinalität des Projekts sagt. Wie sich die Datensätze auf die Beziehungen verteilen, ergibt sich dort aus den Daten; wer keiner Beziehung entspricht, bekommt keinen. Ein Anteil, der in einer solchen Tabelle noch steht, hat keine Wirkung und wird als Warnung gemeldet.
- Entspricht ein Elternsatz **mehreren** Beziehungen, bekommt er von jeder welche; eine Beziehung, die den bestimmenden Fremdschlüssel nicht einschränkt, erzeugt für jeden Elternsatz Datensätze. Ist der Fremdschlüssel **eindeutig**, müssen sich die Bedingungen der Beziehungen deshalb ausschließen — sonst bricht der Lauf mit einer Meldung ab.
- Die **Vorschau** gibt jeder Tabelle 20 Datensätze und teilt sie wie eine eigene Anzahl auf: nach den Anteilen oder, ohne Angabe, gleichmäßig.
- Die Übersicht „Generierte Dateien“ schätzt die Anzahl einer Tabelle, deren bestimmender Fremdschlüssel eingeschränkt ist, als Spanne ab `0` (bzw. ab dem einen Datensatz, den „Fehlende Datensätze erzeugen“ sicher ergibt, siehe unten) — wie viele Datensätze passen, weiß erst der Lauf.

Im mitgelieferten Beispiel bestimmt der Fremdschlüssel die Datensätze: Die Beziehung „versandt oder geliefert“ der Tabelle `shop.sales.lieferungen` gibt nur versandten und gelieferten Bestellungen eine Lieferung.

##### Fehlende Datensätze erzeugen

Bringt die referenzierte Tabelle von sich aus keine oder zu wenige passende Datensätze hervor — ihre Statusliste kennt kein `aktiv`, die Kombination ist selten —, hilft der Haken **„Fehlende Datensätze erzeugen“** unter den Bedingungen eines Fremdschlüssels. Der Lauf zählt dann nach dem Erzeugen der referenzierten Tabelle, was dieser Beziehung fehlt, und erzeugt **genau das** — ohne dass eine Zahl anzugeben wäre:

- Erfüllt **kein** Datensatz die Bedingungen, entsteht **einer**, der es tut: Der Fremdschlüssel hat dann etwas, worauf er zeigen kann. Aus 2.000 Kunden ohne einen aktiven werden 2.001, der letzte mit `status = aktiv` und `land = DE`. Gibt es schon einen passenden, entsteht nichts.
- Ist der Fremdschlüssel **eindeutig**, braucht jeder seiner Datensätze ein eigenes Ziel. Dann wird aufgefüllt, bis es für jeden Datensatz der Beziehung eines gibt: 30 Gutscheine für je einen eigenen aktiven Kunden und 12 aktive Kunden ergeben 18 weitere. Leer bleibende Fremdschlüssel (Leer %) brauchen kein Ziel, und bei mehreren Beziehungen zählt der Anteil der jeweiligen Beziehung.
- Das Auffüllen setzt voraus, dass die Datensatzanzahl der **fragenden** Tabelle vor ihrem Erzeugen feststeht: eine eigene Anzahl im Projekt, eine führende Nachschlageliste, die Vorschau — oder ein nachträglich gefüllter Fremdschlüssel, dessen Tabelle dann schon existiert. Bestimmt ein anderer Fremdschlüssel ihre Anzahl, entsteht nur der eine Datensatz, und reichen die Ziele eines eindeutigen Fremdschlüssels dann nicht, bricht der Lauf mit einer Meldung ab. Dasselbe gilt, wenn die fragende Tabelle ihrerseits Datensätze für eine dritte dazubekommt: Mitgezählt werden nur die, die das Projekt ihr gibt.
- Dafür wird die referenzierte Tabelle **noch einmal erzeugt**, mit den fehlenden Datensätzen obendrauf; das Protokoll des Laufs nennt, wem wie viele fehlten. Ihre eigenen Datensätze können dabei anders ausfallen (eine eindeutige Spalte zieht unter mehr Datensätzen), deshalb wird danach noch einmal gezählt — höchstens viermal entsteht die Tabelle. Mit demselben Seed ist das Ergebnis dasselbe.
- Die erzeugten Datensätze stehen **am Ende** der referenzierten Tabelle und sind Datensätze wie alle anderen: fortlaufend nummeriert, in ihrer Datei, von jedem Fremdschlüssel referenzierbar. Hängt an der Tabelle eine weitere, bekommen auch sie deren Kind-Datensätze.
- Die Spalten, auf die die Bedingungen schauen, werden **passend gemacht**: Bei `=` und `in` wird der Wert gesetzt (bei `in` zufällig einer der Werte), bei `!=`, `<`, `<=`, `>` und `>=` wird der Generator der Spalte für diese Datensätze erneut gezogen, bis der Wert passt. Liefert er nie einen passenden — ein fester Wert, ein Bereich neben der Bedingung —, bricht der Lauf mit einer Meldung ab.
- Sind Bedingungen mit **oder** verknüpft, verteilen sich die Datensätze gleichmäßig auf die Alternativen: Jeder erzeugte Datensatz erfüllt eine davon vollständig.
- Liest die Spalte aus einer **Nachschlageliste**, wird statt des Werts die passende **Zeile** gewählt: Was der Datensatz sonst aus dieser Liste liest, passt weiter dazu.
- Spalten, die aus der gesetzten abgeleitet sind (Combine, `{spalte}`-Parameter, eigene Generatoren), sehen den gesetzten Wert, und ein **Leer-Anteil** der Spalte spart ihn aus. Muss die Spalte **eindeutig** sein, lässt sich derselbe Wert nicht mehrfach setzen — der Lauf bricht dann ab, statt Datensätze zu liefern, die nur angeblich passen.
- Jeder Fremdschlüssel jeder Beziehung mit dem Haken bekommt **eigene** Datensätze, auch wenn mehrere auf dieselbe Tabelle zeigen. Die Übersicht „Generierte Dateien“ und das ER-Diagramm zeigen die Anzahl der referenzierten Tabelle dann als Spanne (`2.000..2.001`) — wie viele fehlen, weiß erst der Lauf —, und der Tooltip der Kante sagt, dass dort fehlende Datensätze erzeugt werden. Die Anzeige des Generators nennt es hinter den Bedingungen (`… (status = aktiv und land = DE; erzeugt fehlende Datensätze)`).
- Hat die referenzierte Tabelle selbst mehrere Beziehungen, wechseln sich diese bei den erzeugten Datensätzen ab.
- **Nicht möglich** ist der Haken für einen Verweis auf die eigene Tabelle (Hierarchie) und für eine Tabelle mit **führender Nachschlageliste** — sie hat genau einen Datensatz je Listenzeile. Beides meldet die Problems-Ansicht. Schaut eine Bedingung auf eine Spalte der referenzierten Tabelle, die nachträglich gefüllt wird, lässt sich nicht zählen, was fehlt: Der Lauf bricht mit einer Meldung ab. Ohne Bedingungen gibt es den Haken nicht.

Die feste Zahl **„Zusätzliche Datensätze“** früherer Versionen und eine eigene **„Anzahl“** je Beziehung gibt es nicht mehr. Dateien, in denen sie noch stehen (`fk_additional_records`, `additional_records`, `records` in einer Beziehung), werden gelesen, ohne sie zu beachten: Es entsteht nichts, bis der Haken gesetzt ist, und beim nächsten Speichern verschwinden die Zeilen.

#### Hierarchien: Fremdschlüssel auf die eigene Tabelle

Im Dialog steht auch die eigene Tabelle zur Auswahl (als *diese Tabelle* markiert, mit allen Spalten außer der Fremdschlüssel-Spalte selbst). Ein solcher Verweis macht aus der Tabelle eine **Hierarchie** — Mitarbeiter und ihre Vorgesetzten, Warengruppen und ihre Obergruppen, Kunden, die Kunden werben:

- Jeder Datensatz verweist auf einen Datensatz **weiter oben** in der Datei. So entsteht nie ein Kreis, und eine Datei, die von oben nach unten geladen wird, findet den Elternsatz immer schon vor. Welcher frühere Datensatz es ist, wird gleichmäßig gezogen — das ergibt die Form echter Hierarchien: wenige oben, viele unten.
- **Leer %** der Spalte ist der Anteil der Datensätze **an der Spitze**, also ohne Elternsatz. Der erste Datensatz gehört immer dazu; ohne Leer-Anteil ist er die einzige Wurzel.
- **Maximale Tiefe** (das Feld erscheint im Dialog, sobald die eigene Tabelle referenziert ist) begrenzt die Anzahl der Ebenen; `1` heißt: niemand hat einen Elternsatz. Datensätze, die tiefer lägen, werden weiter oben eingehängt.
- Ist die Spalte **eindeutig**, hat jeder Datensatz höchstens ein Kind — es entstehen Ketten.
- **Bedingungen** im Tab „Beziehungen“ (siehe oben) schränken ein, wer Elternsatz sein kann — nur Mitarbeiter mit `rolle = Leitung` haben Unterstellte. Verglichen wird mit den übrigen Spalten der eigenen Tabelle; Datensätze, zu denen es weiter oben keinen passenden gibt, stehen an der Spitze.
- An der **Anzahl** der Datensätze ändert der Verweis nichts: Die Tabelle bleibt eine mit eigener Anzahl im Projekt (bzw. hängt weiter an ihrem ersten Fremdschlüssel auf eine *andere* Tabelle). Im ER-Diagramm erscheint er als Schleife an der Tabelle.

Im Beispiel zeigt das die Spalte `geworben_von` der Tabelle `shop.core.kunden`: 70 % der Kunden kamen von selbst, und tiefer als drei Ebenen reicht keine Kette.

#### Gegenseitige Referenzen: nachträglich füllen

Zwei Tabellen können **aufeinander** zeigen — ein Konto hat einen Inhaber (`konten.inhaber → kunden`), und der Kunde nennt sein Hauptkonto (`kunden.hauptkonto → konten`). Keine der beiden kann dann zuerst fertig sein. Das löst der Haken **„Nachträglich füllen“** im Fremdschlüssel-Dialog (unter dem Ziel, für jeden Verweis auf eine *andere* Tabelle): Er gehört an **einen** der beiden Fremdschlüssel und legt damit fest, welche Tabelle vorangeht.

- Die Tabelle mit dem markierten Fremdschlüssel wird **zuerst** erzeugt, noch ohne diese Spalte; danach entsteht die andere, die auf sie zeigt, und zum Schluss wird die Spalte **nachgetragen** — im Beispiel: Kunden, Konten, dann das Hauptkonto jedes Kunden. Geschrieben wird die Datei der ersten Tabelle erst, wenn sie vollständig ist.
- Ein solcher Fremdschlüssel **bestimmt nie die Datensatzanzahl** seiner Tabelle: Sie bleibt eine mit eigener Anzahl im Projekt (bzw. hängt an ihrem ersten *nicht* markierten Fremdschlüssel).
- Mit ihm warten alle Spalten, die aus ihm **abgeleitet** sind (Combine, `{spalte}`-Parameter, Generatoren, die über ihn lesen). Die übrigen Spalten der Tabelle stehen der anderen Tabelle schon zur Verfügung — nur die nachgetragenen nicht: Wer sie von dort aus lesen will, bekommt eine Meldung des Laufs.
- Bedingungen, **Leer %**, **Eindeutig** und „Fehlende Datensätze erzeugen“ gelten wie bei jedem Fremdschlüssel. Die Anzeige des Generators zeigt einen gestrichelten Pfeil (`Fremdschlüssel ⇢ bank.konten.id`), das ER-Diagramm eine gestrichelte Kante.
- Ohne den Haken meldet die Problems-Ansicht den Kreis als **zyklische Referenz** und nennt die beteiligten Tabellen; an einem Verweis auf die eigene Tabelle (Hierarchie) hat er keine Wirkung, auch das wird gemeldet.
- Im `load_order.sql` eines SQL-Laufs stört der Kreis nicht: Die Fremdschlüssel werden dort ohnehin erst nach allen Daten angelegt.

Der Verweis sagt *irgendein* Konto — nicht eines des Kunden selbst.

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

Ein **eindeutiger Fremdschlüssel** findet unter 20 Datensätzen der referenzierten Tabelle nicht immer 20 eigene Ziele — erst recht nicht mit einer Bedingung („nur versandte Bestellungen“). Die Vorschau erzeugt dann so viele Datensätze, wie er bedienen kann, so wie ein Projekt es tut, in dem er die Datensatzanzahl bestimmt; das Protokoll im Ausgabekanal nennt die Zahl. Mit „Fehlende Datensätze erzeugen“ entstehen die Ziele stattdessen in der referenzierten Tabelle, und es bleibt bei 20 Datensätzen. Mehrere Beziehungen teilen sich die Datensätze der Vorschau nach ihren Anteilen — ohne Angabe gleichmäßig.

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

## Mengenoperationen (`.tdset`)

Eine Mengenoperation verknüpft **zwei oder mehr erzeugte Tabellen nach dem Lauf** zu einem Ergebnis und schreibt es als **eigene Datei** — wie in SQL mit `UNION`, `UNION ALL`, `INTERSECT` und `MINUS`. Damit entstehen Dateien, die sich aus den Tabellen ergeben, statt selbst erzeugt zu werden: alle Partner aus Kunden und Lieferanten, die Bestellungen ohne Lieferung, die Artikel, die in beiden Katalogen stehen. Jede `.tdset`-Datei beschreibt eine Mengenoperation und öffnet als Editor mit zwei Tabs; die Dateitypen JSON, XML und feste Satzlänge bringen wie im Table Editor je einen dritten mit.

| Operation | Ergebnis |
| :--- | :--- |
| `UNION` | die Datensätze beider Seiten, jeder verschiedene einmal |
| `UNION ALL` | die Datensätze beider Seiten, wie sie sind — Duplikate bleiben |
| `INTERSECT` | die verschiedenen Datensätze des bisherigen Ergebnisses, die auch die Tabelle enthält |
| `MINUS` | die verschiedenen Datensätze des bisherigen Ergebnisses, die die Tabelle **nicht** enthält |

### Tab „Mengenoperation“

![Mengenoperations-Editor, Tab „Mengenoperation“](images/mengenoperation-editor.png)

Der Tab hat zwei Listen:

- **Tabellen**: Die erste ist die Ausgangstabelle, jede weitere bekommt ihre Operation. Verknüpft wird **von oben nach unten**, ohne Klammern und ohne Vorrang: `A UNION B MINUS C` ist `(A UNION B) MINUS C`. Die Reihenfolge lässt sich mit den Pfeilen der Zeile ändern.
- **Ergebnisspalten**: je Zeile der Name der Spalte in der Ergebnisdatei und — je Tabelle eine Auswahl — die Spalte, die sie dort liefert. Zugeordnet wird also **der Position nach, nicht dem Namen nach**: `land` kann aus `kunden.land` und aus `lieferungen.empfaenger_land` kommen. **„Spalten der ersten Tabelle“** übernimmt deren Spalten als Ergebnisspalten; die übrigen Tabellen bekommen ihre gleichnamigen zugeordnet.

Was dabei gilt:

- Zwei Datensätze sind **gleich, wenn sie in allen Ergebnisspalten übereinstimmen** — zwei leere Werte gelten dabei als gleich. Wer nur Schlüssel vergleichen will, nimmt nur die Schlüsselspalten als Ergebnisspalten.
- Der **Datentyp** einer Ergebnisspalte ist der der Spalte, die die erste Tabelle liefert. Liefert eine andere Tabelle einen anderen Datentyp, warnt der Editor: Verglichen werden die Werte, wie sie erzeugt wurden, eine Zahl `7` ist also nicht der Text `"7"`.
- Die **Reihenfolge** des Ergebnisses ist die der Ausgangstabelle; ein `UNION` hängt an, was die weitere Tabelle Neues bringt.
- Verknüpft werden **Tabellen** — auch temporäre, die selbst keine Datei schreiben —, nicht die Ergebnisse anderer Mengenoperationen.

### Tab „Übersicht“ und Ausgabe

**Schema**, **Name** und **Beschreibung** bezeichnen die Mengenoperation wie eine Tabelle; beide teilen sich den Namensraum, ein Name darf also nicht doppelt vergeben sein. Darunter steht dieselbe Karte **Ausgabe** wie im Table Editor: CSV, Excel, JSON, XML, feste Satzlänge, SQL-Skript, Parquet oder ein [eigener Dateigenerator](Ausgabeformate#eigene-dateigeneratoren-filegen), mit allen Einstellungen, der Dateiname-Vorlage samt Variablen (`{records}` ist die Anzahl des Ergebnisses) und — je nach Dateityp — den Tabs für Zielstruktur und Satzaufbau, die sich auf die Ergebnisspalten beziehen (siehe [Ausgabeformate](Ausgabeformate)).

### Vorschau

Der Knopf **„Vorschau“** im Tab „Mengenoperation“ zeigt die ersten Datensätze des Ergebnisses als Tabelle, die **Datei-Vorschau** (Play-Knopf der Titelleiste, <kbd>Strg</kbd>+<kbd>F5</kbd>, Symbol in der Seitenleiste) die fertige Datei. Beide erzeugen die beteiligten Tabellen mit je 20 Datensätzen — jede für sich, wie die [Vorschau einer Tabelle](#vorschauen). Sie zeigen damit, **wie** das Ergebnis aufgebaut und geschrieben wird; wie viele Datensätze es enthält, sagt erst ein Lauf mit den Anzahlen eines Projekts.

### Im Projekt und im Lauf

In einem [Testdatenprojekt](#testdatenprojekte-tdproject) steht eine Mengenoperation im [Tab „Tabellen“](#tab-tabellen) unter ihrem Schema neben den Tabellen. Sie auszuwählen nimmt die Tabellen mit auf, die sie liest; eine Datensatzanzahl hat sie nicht, ihre Zeile zeigt stattdessen, was sie verknüpft. Der Lauf berechnet die Mengenoperationen **nach der letzten Tabelle**, in der Reihenfolge des Projekts, und schreibt jede wie eine Tabelle.

Wird eine Tabelle oder Spalte umbenannt, folgt der neue Name auch in die Mengenoperationen (siehe [Umbenennen und Verwendungen](#umbenennen-und-verwendungen)); was einem Ergebnis im Weg steht, meldet die [Problems-Ansicht](#validierung-problems-ansicht).

Im Beispiel gibt es zwei: `sets/offene_bestellungen.tdset` zieht von den Bestellungen die ab, zu denen es eine Lieferung gibt (`bestellungen MINUS lieferungen` über `bestell_nr`) — übrig bleiben die neuen, bezahlten und stornierten. `sets/laender.tdset` sammelt per `UNION` die Länder aus Kunden, Adressen (einer temporären Tabelle) und Lieferungen, wo die Spalte `empfaenger_land` heißt, und schreibt sie als JSON.

## Testdatenprojekte (`.tdproject`)

Ein Testdatenprojekt bündelt eine Auswahl von Tabellen mit Datensatzanzahl je Tabelle — und die [Mengenoperationen](#mengenoperationen-tdset), die daraus berechnet werden —, verknüpftem Python-Interpreter und Ausgabeordner: die Grundlage für den Generator-Lauf. Der Editor hat drei Tabs.

### Tab „Übersicht“

![Projekt-Editor, Übersicht](images/projekt-editor-uebersicht.png)

- **Python-Interpreter**: Status samt Version und **„Ändern…“**-Knopf
- **Zusätzliche Python-Pakete**: Pfad zu einer `requirements.txt` — siehe unten
- **Ausgabeordner** als Tag-Feld: fester Text (auch per Ordner-Auswahldialog) plus Variablen wie `{date}`, `{time}`, `{datetime}`, `{timestamp}` und `{project}`, z. B. `output/{project}_{datetime}`. Relative Pfade beziehen sich auf den Ordner der Projektdatei; der Projektname ergibt immer genau einen Ordnernamen (ein `/` darin wird zu `_`); leer gilt `output`
- **Seed** und **Stichtag** — siehe unten
- der **Start-Knopf** des Laufs
- die Übersicht **„Generierte Dateien“**: je ausgewählter Tabelle die Dateiname-Vorlage und die aus der Konfiguration **berechnete Datensatzanzahl** — bei referenzierten Tabellen die Kardinalität entlang der FK-Kette multipliziert (z. B. `2.000 × 1..5 → 2.000..10.000`) —, daneben unter **„Letzter Lauf“** die Anzahl, die der letzte Lauf wirklich erzeugt hat, mit einem Balken zum Größenvergleich. Was „Fehlende Datensätze erzeugen“ einer Tabelle höchstens bringt, steht als Spanne dabei (`2.000..2.001`); bestimmt ein Fremdschlüssel mit Bedingungen die Anzahl, beginnt die Spanne bei dem, was sicher entsteht (im Beispiel `0..10.000` Lieferungen), und hat die Tabelle mehrere Beziehungen, werden deren Spannen addiert — jede mit der Kardinalität des Projekts. Eine ausgewählte Mengenoperation steht als weitere Datei darunter; ihre Anzahl ergibt sich erst im Lauf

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

Die [Mengenoperationen](#mengenoperationen-tdset) des Workspace stehen im selben Baum, unter ihrem Schema und mit eigenem Symbol. Eine auszuwählen nimmt die Tabellen mit auf, die sie liest — die bleiben gesperrt, solange die Mengenoperation ausgewählt ist. Statt eines Datensätze-Felds zeigt ihre Zeile, was sie verknüpft (`bestellungen MINUS lieferungen`); in der Projektdatei steht sie als `[[sets]]`-Eintrag mit ihrem Pfad. Die Zahl im Titel des Tabs zählt nur die Tabellen.

### Tab „ER-Diagramm“

![Projekt-Editor, ER-Diagramm](images/projekt-editor-diagramm.png)

Zeigt die ausgewählten Tabellen des Projekts als Diagramm: je Tabelle ein Kasten mit ihren **Schlüsselspalten** (jede PK, jede FK und jede von einer Kante referenzierte Zielspalte), verbunden durch die Fremdschlüssel-Kanten mit der **Kardinalität** am Pfeil; ein Verweis auf die eigene Tabelle erscheint als Schleife, ein [nachträglich gefüllter](#gegenseitige-referenzen-nachträglich-füllen) Fremdschlüssel als gestrichelte Kante (die Tabelle, die zuerst entsteht, steht links), und die Bedingungen, die die [Beziehungen](#beziehungen-nur-bestimmte-datensätze-referenzieren) der Tabelle für einen Fremdschlüssel festlegen, nennt der Tooltip seines Pfeils — bei mehreren oder benannten Beziehungen je Beziehung mit ihrem Namen bzw. ihrer Nummer —, ebenso, dass eine Beziehung dort fehlende Datensätze erzeugt. Im Kasten steht die Datensatzanzahl: die geschätzte Spanne aus der Konfiguration und, sobald das Projekt einmal gelaufen ist, die **tatsächliche** Zahl des letzten Laufs.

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
2. **Daten erzeugen** — vektorisiert über pandas/numpy; referenzierte Tabellen entstehen über die Kardinalität je Datensatz der referenzierten Tabelle, die treibende FK-Spalte gleich mit. Hat die Tabelle [Beziehungen](#beziehungen-nur-bestimmte-datensätze-referenzieren), erzeugt jede ihre eigenen Datensätze — für die Datensätze, auf die der treibende Fremdschlüssel in ihr zeigen darf, mit der Kardinalität des Projekts —, während eine Tabelle mit eigener Anzahl ihre Datensätze nach den Anteilen auf die Beziehungen verteilt; jeder weitere Fremdschlüssel zieht nur aus den Datensätzen, die die Bedingungen der Beziehung seines Datensatzes erfüllen. Bei einer führenden Nachschlageliste ergibt sich die Anzahl stattdessen aus der Liste. Doppelte Werte eindeutiger Spalten werden gezielt neu gezogen; zuletzt werden die Leer-Anteile geleert. Steht die Tabelle, zählt der Lauf, welche Datensätze den Beziehungen anderer Tabellen mit „Fehlende Datensätze erzeugen“ in ihr fehlen, und erzeugt sie dann noch einmal, mit diesen Datensätzen obendrauf: Ihre Bedingungsspalten werden passend gemacht, und zum Schluss prüft der Lauf, dass sie ihre Bedingungen erfüllen — sonst bricht er ab
3. **Schreiben** — eine Datei je Tabelle im konfigurierten Dateityp (CSV, Excel, JSON, XML, SQL, Parquet, feste Satzlänge oder ein eigener Dateigenerator) in den aufgelösten Ausgabeordner; temporäre Tabellen werden erzeugt, aber nicht geschrieben. Verschachtelt eine Datei die Datensätze anderer Tabellen, wird sie erst geschrieben, sobald diese erzeugt sind — das Protokoll sagt das dazu
4. **Mengenoperationen** — nach der letzten Tabelle werden die [Mengenoperationen](#mengenoperationen-tdset) des Projekts berechnet und wie Tabellen geschrieben, jede als eigene Datei
5. **Ladeskript** — sobald mindestens eine Tabelle als SQL geschrieben wurde, entsteht zusätzlich `load_order.sql` mit der Reihenfolge der SQL-Dateien und den Fremdschlüsseln (siehe [SQL-Skript](Ausgabeformate#sql-skript))

Der Fortschritt erscheint als **abbrechbare Benachrichtigung** mit Fortschrittsbalken. Das vollständige Protokoll — Tabellen, Spalten mit Werteanzahl, `ctx.log`-Ausgaben, Python-Tracebacks — steht im Ausgabekanal **„Datenschmiede“**; dort steht auch, welcher Zwischenspeicher verwendet wird und mit welchem Seed und Stichtag der Lauf erzeugt hat. Fehlende Python-Pakete werden mit Ein-Klick-Installation in einem sichtbaren Terminal gemeldet — Excel braucht zusätzlich `openpyxl`, Parquet `pyarrow`; beide werden erst beim Schreiben geladen. Ein unbekannter Dateityp bricht den Lauf ab.

### Speicherverhalten

Fertige Tabellen wandern sofort aus dem Arbeitsspeicher in einen **Zwischenspeicher**: Nur die Tabelle, die gerade erzeugt wird, liegt vollständig im RAM; alles bereits Fertige wird spaltenweise zurückgelesen, wenn eine spätere Tabelle es braucht (FK-Ziehung, `ctx.table`, `ctx.related`, zeilentreue Nachschlage-Ziehungen über FK-Grenzen).

Ist das Python-Paket **`duckdb`** installiert, liegt dieser Zwischenspeicher in einer temporären DuckDB-Datenbank (nach dem Lauf gelöscht), sonst im Arbeitsspeicher. Zusätzlich arbeitet der Lauf **kettenweise in die Tiefe**: eine FK-Kette wird fertiggestellt, bevor die nächste beginnt, damit Elterntabellen früh freigegeben werden können. Gemessene Zahlen stehen unter [Performance](Performance).

## Umbenennen und Verwendungen

Weil alles über Namen verknüpft ist, zieht eine Umbenennung Kreise: der Fremdschlüssel einer anderen Tabelle, der Parameter eines Generators, ein `{spalte}`-Platzhalter, ein Knoten der Zielstruktur. Die Extension kennt diese Stellen und folgt dem neuen Namen dorthin.

| Was | Wo der Name verwendet wird |
| --- | --- |
| **Tabelle** (`schema.name`) | Fremdschlüssel anderer Tabellen, Generator-Parameter vom Typ Tabelle (auch die eines Dateigenerators), Kind-Datensätze einer Zielstruktur, die Tabellen einer Mengenoperation |
| **Spalte** | Fremdschlüssel, die auf sie zeigen, und die Bedingungen der Beziehungen, die sie prüfen; die Spaltenzuordnung einer Mengenoperation; in der eigenen Tabelle: die Fremdschlüssel-Blöcke der Beziehungen, Parameter vom Typ „eigene Spalte“, `{spalte}`-Platzhalter, `{column:spalte}` in Datei-, Blatt- und Tabellennamen, Zielstruktur (JSON/XML), Satzaufbau |
| **Nachschlageliste** | Generator-Parameter vom Typ Liste (auch die eigener Generatoren), führende Nachschlageliste |
| **Spalte einer Liste** | die Spaltenauswahl der Generatoren, die aus der Liste lesen |
| **Generator / Dateigenerator** | `custom:<name>` als Generator einer Spalte bzw. als Dateityp einer Tabelle oder Mengenoperation |

- **Im Editor umbenannt**: Wird der Name einer Tabelle, einer Spalte, einer Liste oder einer Listenspalte geändert und das Feld verlassen, bietet eine Meldung an, die Verweise nachzuziehen („… heißt jetzt …“, mit der Zahl der Stellen und Dateien). Dasselbe geschieht, wenn ein Generator in seinem Notebook einen neuen Namen bekommt und gespeichert wird. Die Einstellung `datenschmiede.updateReferencesOnRename` legt fest, ob gefragt, immer oder nie nachgezogen wird (siehe [Einstellungen](#einstellungen)).
- **„Umbenennen…“** (Kontextmenü der Seitenleiste, Explorer → **Datenschmiede**, Befehlspalette für den Editor im Vordergrund) benennt ausdrücklich um: die Tabelle bzw. Liste selbst oder eine ihrer Spalten, einen Generator oder Dateigenerator — samt aller Verweise in einem Schritt, den ein **Rückgängig** vollständig zurücknimmt. Ein Name, den es schon gibt, wird abgelehnt. Auch eine Mengenoperation und ihre Ergebnisspalten lassen sich so umbenennen — auf sie verweist nichts, der neue Spaltenname folgt aber in ihre eigenen Ausgabe-Einstellungen.
- **„Verwendungen anzeigen“** listet die Stellen auf; <kbd>Enter</kbd> öffnet die Datei im Editor, der Knopf der Zeile ihren Text an der Stelle. Namen, die nur im Python-Code eines Generators stehen (`ctx.table("…")`), erscheinen getrennt als *im Code genannt* — sie werden angezeigt, aber nie geändert.
- **„Löschen…“** in der Seitenleiste verschiebt eine Datei in den Papierkorb und sagt vorher, was sie noch verwendet — auch die Projekte, die eine Tabelle oder Mengenoperation auflisten.
- **Dateien verschieben**: Projekte führen ihre Tabellen und Mengenoperationen über den Pfad. Wird eine `.td`- oder `.tdset`-Datei (oder ein Ordner darüber) im Explorer umbenannt oder verschoben, werden die Pfade in den `.tdproject`-Dateien mitgeführt; VS Code fragt dabei selbst nach, ob die Extension das tun darf.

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

Erzeugt die Dateien des Projekts und meldet Tabelle für Tabelle — und danach Mengenoperation für Mengenoperation —, was entstanden ist.

| Option | Wirkung |
| --- | --- |
| `--root <Ordner>` | Workspace-Ordner: darauf beziehen sich die Tabellenpfade des Projekts, und darin werden Nachschlagelisten und Generatoren gesucht. Ohne die Option ist es der nächste Ordner oberhalb der Projektdatei, unter dem alle Tabellen des Projekts liegen |
| `--python <Pfad>` | Interpreter (Python ab 3.10). Ohne die Option: die Umgebungsvariable `DATENSCHMIEDE_PYTHON`, dann der im Projekt verknüpfte Interpreter, sofern es ihn auf diesem Rechner gibt, dann `python` bzw. `python3` aus dem Suchpfad |
| `--seed <Zahl>`, `--date <Datum>` | Seed und Stichtag dieses Laufs statt der im Projekt gesetzten |
| `--output <Ordner>` | Ausgabeordner statt des im Projekt gesetzten, relativ zum aktuellen Ordner; Variablen wie `{date}` gelten weiter |
| `--scale <Faktor>` | multipliziert die festen Datensatzanzahlen — `0.1` für einen schnellen Probelauf, `10` für einen Lasttest. Anzahlen je referenziertem Datensatz (`1..3`) bleiben, sie wachsen über ihre Elterntabellen mit; was „Fehlende Datensätze erzeugen“ ergibt, zählt der Lauf ohnehin selbst |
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
- an den Beziehungen einer Tabelle: ein **Anteil**, der keine Zahl ab 0 ist, ein fehlender Anteil, wo eine andere Beziehung der Tabelle einen hat, Anteile, die alle `0` sind, und ein Anteil ohne Wirkung (ein Fremdschlüssel bestimmt die Datensatzanzahl — eine Warnung); ein Eintrag ohne Spalte, für eine Spalte, die kein Fremdschlüssel der Tabelle (mehr) ist, oder ein zweiter für dieselbe Spalte
- an den Bedingungen einer Beziehung: eine fehlende Spalte, ein fehlender Wert, wo der Vergleich einen braucht, ein unbekannter Vergleich, eine unbekannte Verknüpfung, eine Spalte, die die referenzierte Tabelle nicht hat, und in einer Hierarchie eine Bedingung auf die Fremdschlüssel-Spalte selbst; „Fehlende Datensätze erzeugen“ an einem Verweis auf die eigene Tabelle oder für eine Tabelle mit führender Nachschlageliste
- „Nachträglich füllen“ an einem Verweis auf die eigene Tabelle
- fehlende oder ungültige Generator-Parameter — auch Grenzen in falscher Reihenfolge (`min` größer als `max`) —, ebenso bei den Parametern eines eigenen Dateigenerators in der Karte „Ausgabe“
- `{spalte}`-Platzhalter, die auf eine nicht existierende Spalte (oder auf die Spalte selbst) zeigen
- Referenzen auf umbenannte oder gelöschte Tabellen, Spalten, Nachschlagelisten, Generatoren und Dateigeneratoren
- zyklische Referenzen zwischen Tabellen (sofern nicht einer der beteiligten Fremdschlüssel nachträglich gefüllt wird) und zwischen Spalten
- ungültige Leer-Anteile und solche, die nicht gehen: am Primärschlüssel und am Fremdschlüssel, der die Datensatzanzahl bestimmt
- ein eindeutiger Fremdschlüssel, der die Datensatzanzahl bestimmt, mit mehr als `1` bzw. `0..1` Datensätzen je Elternsatz im Projekt
- unbenannte oder nicht zugeordnete Knoten der JSON-/XML-Zielstruktur, Kind-Datensätze ohne Tabelle oder über eine Spalte, die kein Fremdschlüssel hierher ist, und Felder des Satzaufbaus ohne Spalte oder Breite
- ein unbekannter Dateityp und eine ungültige Zahl von Nachkommastellen für Parquet
- fehlende oder ungültige Datensatzanzahlen, verschwundene Tabellendateien, Tabellen, die eine Tabelle des Projekts braucht, die aber nicht zum Projekt gehören, sowie ein ungültiger Seed oder Stichtag im Projekt
- an Mengenoperationen: eine unbekannte Operation, ein Eintrag ohne Tabelle, eine Tabelle oder Spalte, die es nicht (mehr) gibt, eine Tabelle ohne Spalte für eine Ergebnisspalte, eine Ergebnisspalte ohne oder mit doppeltem Namen, ein Name, den schon eine Tabelle trägt, und — als Warnung — eine Mengenoperation mit weniger als zwei Tabellen oder ohne Ergebnisspalten sowie eine Spalte mit anderem Datentyp als dem der ersten Tabelle; dazu alles, was an der Ausgabe einer Tabelle gemeldet wird
- an den Mengenoperationen eines Projekts, an der Zeile ihres `[[sets]]`-Eintrags: eine Datei, die es nicht gibt, und eine Tabelle, die die Mengenoperation liest, die aber nicht zum Projekt gehört
- ein Projekt, das noch `[[chains]]`-Einträge enthält, bekommt an der Zeile des ersten eine Warnung: Verknüpfungsketten werden nicht mehr unterstützt, die Einträge bleiben ohne Wirkung und entfallen beim nächsten Speichern des Projekts
- fehlende oder ungültige Gewichte in Nachschlagelisten
- doppelt vergebene Namen, in jeder beteiligten Datei: zwei Tabellen mit demselben `schema.name`, zwei Generatoren, Dateigeneratoren oder Nachschlagelisten gleichen Namens. Verweise laufen über den Namen und können die Dateien nicht auseinanderhalten; bis das behoben ist, gilt überall — in den Editoren wie im Lauf — die Datei, deren Pfad alphabetisch zuerst kommt
- an Generatoren ein fehlender Name, unbenannte, doppelte oder unbekannt typisierte Parameter, ein `at_most`, das keinen anderen Parameter der Datei nennt, eine `parameters()`-Zelle ohne Literal-Liste und eine leere `generate`-Methode; an Dateigeneratoren ein fehlender Name, eine unbekannte Struktur, eine unbrauchbare Dateiendung, eine leere `write`-Methode und dieselben Prüfungen der Parameter
- Python-Syntaxfehler in den Code-Zellen von `.tdgen` und `.filegen` (nur übersetzt, nie ausgeführt) sowie Meldungen aus eigenen `validate`-Methoden
- kaputtes TOML/CSV mit genauer Zeile und Spalte

## Befehle und Tastenkürzel

| Befehl | Wirkung |
| --- | --- |
| **Datenschmiede: Neue Tabelle erstellen…** | legt eine `.td` an |
| **Datenschmiede: Neue Mengenoperation erstellen…** | legt eine `.tdset` an |
| **Datenschmiede: Neue Nachschlageliste erstellen…** | legt eine `.lkp` an |
| **Datenschmiede: Neue Nachschlageliste aus CSV…** | legt eine `.lkp` mit den Zeilen einer CSV-Datei an |
| **Datenschmiede: Neuen Generator erstellen…** | legt eine `.tdgen` an |
| **Datenschmiede: Neuen Dateigenerator erstellen…** | legt eine `.filegen` an |
| **Datenschmiede: Neues Testdatenprojekt erstellen…** | legt eine `.tdproject` an |
| **Datenschmiede: Tabellen importieren…** | leitet Tabellendefinitionen aus einem SQL-Skript, einem BigQuery-Schemaexport oder Datendateien ab |
| **Datenschmiede: BigQuery-Schemaabfrage kopieren** | legt die Abfrage für den BigQuery-Import in die Zwischenablage |
| **Datenschmiede: Python-Interpreter auswählen…** | verknüpft einen Interpreter mit dem Projekt |
| **Datenschmiede: Testdaten generieren** | startet den Lauf des offenen Projekts |
| **Datenschmiede: Testdaten generieren (Projekt auswählen)…** | fragt zuerst nach dem Projekt |
| **Datenschmiede: Kommandozeile kopieren** | legt den Aufruf der Kommandozeile für das Projekt in die Zwischenablage |
| **Datenschmiede: Datei-Vorschau** | erzeugt 20 Datensätze einer Tabelle — oder das Ergebnis einer Mengenoperation aus je 20 Datensätzen ihrer Tabellen — als fertige Datei |
| **Datenschmiede: Umbenennen…** | benennt eine Tabelle, Mengenoperation, Liste, Spalte oder einen Generator samt aller Verweise um |
| **Datenschmiede: Verwendungen anzeigen** | listet die Stellen, die einen Namen verwenden |
| **Datenschmiede: Schema filtern…** | grenzt die Schema-Ansicht ein |

Nur in den Menüs der Seitenleiste stehen „Schema-Filter aufheben“, „Alle aufklappen“, „Als Text öffnen“, „Im Explorer anzeigen“ und „Löschen…“.

Die „Neu…“-Befehle stehen auch im **Kontextmenü des Explorers** unter **Datenschmiede** und als **+** in der Titelzeile der Ansichten der Seitenleiste. Aus dem Explorer heraus landet die neue Datei im angeklickten Ordner; sonst fragt der Befehl nach dem Ordner und schlägt zuerst die vor, in denen schon Dateien dieser Art liegen (gibt es nur einen Ort, entfällt die Frage). Im Explorer-Untermenü stehen außerdem „Testdaten generieren“ und „Kommandozeile kopieren“ auf einer `.tdproject`, „Datei-Vorschau“ auf einer `.td` oder `.tdset`, „Tabellen importieren…“, „Neue Nachschlageliste aus CSV…“ auf Ordnern und auf `.csv`-, `.tsv`- und `.txt`-Dateien sowie „Verwendungen anzeigen“ und „Umbenennen…“ auf `.td`, `.tdset`, `.lkp`, `.tdgen` und `.filegen`.

<kbd>Strg</kbd>+<kbd>F5</kbd> — VS Codes gewohntes „Starten ohne Debugging“ — startet das, worum es im gerade offenen Editor geht: im Projekt den Lauf, in einer Tabelle oder Mengenoperation die Datei-Vorschau. Es greift nur, solange einer dieser Editoren im Vordergrund ist; überall sonst behält das Kürzel seine übliche Bedeutung. Umbelegen lässt es sich wie jedes andere über **Datei → Einstellungen → Tastenkombinationen**.

### Einstellungen

| Einstellung | Wirkung |
| --- | --- |
| `datenschmiede.updateReferencesOnRename` | Was mit den Verweisen geschieht, wenn eine Tabelle, eine Spalte, eine Nachschlageliste oder ein Generator im Editor umbenannt oder die Datei einer Tabelle oder Mengenoperation verschoben wird: `prompt` (Standard) fragt jedes Mal, `always` zieht sie ohne Rückfrage nach, `never` lässt sie, wie sie sind — die Problems-Ansicht meldet dann, was sich nicht mehr auflösen lässt |

## Sprache

Die Oberfläche ist auf **Englisch** und **Deutsch** verfügbar und folgt der Anzeigesprache von VS Code; die Kommandozeile folgt der Sprache des Systems (oder `--lang`). Die Screenshots dieses Wikis zeigen die englische Oberfläche mit deutschen Inhalten aus dem Beispielprojekt.
