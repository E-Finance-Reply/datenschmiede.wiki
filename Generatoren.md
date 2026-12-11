Jede Spalte einer Tabelle kann einen **Generator** bekommen, der beim Lauf ihre Werte erzeugt. Diese Seite beschreibt die eingebauten Generatoren, die Parameter-Vorlagen mit `{spalte}` und die eigenen Generatoren als `.tdgen`-Notebook. Wie eine ganze *Datei* selbst geschrieben wird, steht unter [Ausgabeformate](Ausgabeformate#eigene-dateigeneratoren-filegen).

## Generator zuweisen

Im Tab **Spalten** des Table Editors trägt jede Zeile die Spalte **Spaltengenerator**: eine Auswahlliste mit allen eingebauten (unter „Eingebaute Generatoren“) und allen im Workspace gefundenen eigenen Generatoren (unter „Eigene Generatoren“, mit ihrer Beschreibung als Tooltip). Der **Stift** in den Zeilenaktionen öffnet den Parameter-Dialog.

![Parameter-Dialog eines Generators](images/table-editor-generator-dialog.png)

Der Dialog zeigt je Parameter ein zum Datentyp passendes Eingabefeld: Zahlenfelder, Datums-, Zeitstempel- und Uhrzeitfelder, Auswahllisten bei vorgegebenen Werten und Auswahlbäume für Referenzen (Tabelle, Spalte, Nachschlageliste). Nach dem Schließen zeigt die Zelle den **Anzeige-Text** der Konfiguration, z. B. `Random Int: 1 … 100` oder `laufende_nummer (prefix: K-, start: 100000, stellen: 6)`.

Ohne Generator greift ein sinnvoller **Standard je Datentyp** — laufende Nummer bei `integer`, UUID4 bei `uuid`, ein Datum der letzten 365 Tage vor dem Stichtag bei `date`, und so weiter. Derselbe Standard lässt sich mit **Default by Type** auch ausdrücklich auswählen.

Wie viele Werte leer bleiben (**Leer %**) und ob sie eindeutig sein müssen (**UQ**), steht nicht im Generator, sondern an der Spalte: Der Generator erzeugt immer vollständige Werte, der Lauf zieht doppelte gezielt neu und leert zuletzt den gewünschten Anteil — siehe [Tabellen](Funktionale-Dokumentation#tabellen-td).

## Eingebaute Generatoren

Die Auswahlliste nennt die Generatoren mit ihrem Namen; in der `.td`-Datei steht die Kennung (`generator = "…"`).

| Generator | Kennung | Erzeugt | Parameter |
| --- | --- | --- | --- |
| **Default by Type** | `default` | den Standard des Datentyps (laufende Nummer, UUID4, Zufallsdatum, …) | — |
| **Random Int** | `random-int` | gleichverteilte Ganzzahlen in `[min, max]` | `min`, `max` |
| **Random Float** | `random-float` | gleichverteilte Gleitkommazahlen, gerundet | `min`, `max`, `decimals` |
| **Normal Distribution** | `normal` | normalverteilte Zahlen um einen Mittelwert, auf Wunsch begrenzt | `mean`, `stddev`, `min`, `max`, `decimals` |
| **Date Range** | `date-range` | gleichverteilte Datumswerte zwischen zwei Grenzen, auf Wunsch nur Montag bis Freitag | `min`, `max`, `business_days` |
| **Timestamp Range** | `datetime-range` | gleichverteilte Zeitstempel (sekundengenau) | `min`, `max` |
| **Time Range** | `time-range` | gleichverteilte Uhrzeiten (sekundengenau), etwa `08:00` bis `17:00` | `min`, `max` |
| **Date Offset** | `date-offset` | ein Datum in zufälligem Abstand zu einer anderen Datumsspalte desselben Datensatzes | `base`, `min`, `max`, `unit` |
| **Sequence** | `sequence` | laufende Nummer, auf Wunsch in ein Muster gesetzt und je Wert einer anderen Spalte neu beginnend | `start`, `step`, `pattern`, `restart_by` |
| **Pattern** | `pattern` | zufälligen Text fester Form nach einer Maske | `mask` |
| **Choice** | `choice` | einen von wenigen festen Werten, auf Wunsch gewichtet | `values`, `weights` |
| **Constant** | `constant` | in jedem Datensatz denselben Wert | `value` |
| **Faker** | `faker` | realistische Werte über [faker](https://faker.readthedocs.io/) | `provider`, `locale` (je als Auswahlliste) |
| **Lookup List** | `lookup` | gewichtete Werte aus einer `.lkp`-Liste | `list`, `column` |
| **Combine** | `combine` | eine Vorlage aus Werten anderer Spalten | `template` |
| **Related Value** | `related` | den Wert einer Spalte genau des Datensatzes, auf den ein Fremdschlüssel zeigt | `fk`, `column` |
| **Foreign Key** | `foreign-key` | Werte aus der referenzierten Spalte — mit Bedingungen nur aus den Datensätzen, die sie erfüllen | — (kommt aus `fk_table`/`fk_column`, Bedingungen aus den `[[relations]]` der Tabelle); bei einer Hierarchie `max_depth` |

Parameterpaare, die geordnet sein müssen (`min` nicht größer als `max`), prüfen Table Editor und Problems-Ansicht nach derselben Regel, sobald beide einen festen Wert haben.

### Zahlen

**Random Int** und **Random Float** ziehen gleichverteilt; Random Float rundet auf `decimals` Nachkommastellen.

**Normal Distribution** erzeugt normalverteilte Zahlen um einen Mittelwert (`mean`) mit der Standardabweichung `stddev` — viele Werte in der Mitte, wenige weit draußen, wie bei einem Warenkorbwert oder einer Dauer. Mit `min`/`max` liegt kein Wert außerhalb: Was außerhalb läge, wird neu gezogen, statt auf die Grenze gesetzt zu werden, wo sich die Werte sonst stauen. Gerundet wird auf `decimals` Stellen (Standard 2, in einer `integer`-Spalte ganze Zahlen).

### Datum und Uhrzeit

**Date Range**, **Timestamp Range** und **Time Range** ziehen gleichverteilt zwischen `min` und `max` (beide eingeschlossen). Die Grenzen von Datum und Zeitstempel dürfen **relativ** sein: `today` oder `now`, auf Wunsch verschoben um Tage (`d`), Wochen (`w`), Monate (`m`), Jahre (`y`) oder Stunden (`h`) — `today-90d` bis `today` sind die letzten neunzig Tage, `now-12h` bis `now` die letzten zwölf Stunden. Relativ heißt: zum **Stichtag** des Projekts, sonst zum Zeitpunkt des Laufs. Im Dialog schaltet der Knopf neben dem Datumsfeld auf Texteingabe um. **Date Range** kann sich mit `business_days` auf Montag bis Freitag beschränken.

**Date Offset** setzt ein Datum in zufälligem Abstand zu einer anderen Datums- oder Zeitstempelspalte **desselben Datensatzes** (`base`): Lieferdatum ein bis fünf Tage nach dem Bestelldatum (`min` = `1`, `max` = `5`), mit negativem Abstand auch davor. `unit` ist `days` (Standard), `hours` oder `minutes`. Ein Datensatz ohne Ausgangsdatum bekommt auch kein Datum. Soll das Datum nach einem Datum einer *anderen* Tabelle liegen, holt man jenes zuerst mit **Related Value** in eine (auf Wunsch verborgene) Spalte — so macht es `lieferungen.versanddatum` im Beispiel.

### Kennungen und feste Werte

**Sequence** zählt von `start` (Standard 1) in Schritten von `step` (Standard 1). Mit `pattern` wird die Nummer in einen Text gesetzt; eine Folge von `#` markiert ihre Stellen, aufgefüllt mit Nullen: `K-######` ergibt `K-000001`, `K-000002`, … — eine längere Nummer wird vollständig geschrieben, nie abgeschnitten. Da `{…}` eine Spalte meint, lassen sich beide mischen: `{jahr}-####` nummeriert je Jahr. Mit `restart_by` beginnt die Zählung **je Wert einer anderen Spalte** neu — mit dem Fremdschlüssel zur Bestellung ist das die Position 1, 2, 3 innerhalb jeder Bestellung (Spalte `pos` der Positionen im Beispiel).

**Pattern** erzeugt zufälligen Text fester Form: In der Maske steht `#` für eine Ziffer, `?` für einen Großbuchstaben, `*` für eines von beiden, alles andere bleibt, wie es steht; ein `\` davor schreibt ein Zeichen unverändert (`\#` ist ein `#`). `??-####` ergibt etwa `KX-4821`, `INV-*****` etwa `INV-7Q0ZM`.

**Choice** wählt je Datensatz einen von wenigen festen Werten, durch Kommas getrennt (`neu, bezahlt, versandt`; ein Komma im Wert wird `\,` geschrieben) — auf Wunsch mit einem Gewicht je Wert (`60, 30, 10`), sonst gleich wahrscheinlich. Das ist die Nachschlageliste für die Handvoll Werte, die keine eigene Datei lohnt; mehrere Spalten, die zusammenpassen müssen (ein Land und seine Währung), brauchen eine Nachschlageliste, die für alle dieselbe Zeile zieht.

**Constant** schreibt in jeden Datensatz denselben Wert. Choice und Constant schreiben ihre Werte im Datentyp der Spalte: `42` in einer `integer`-Spalte ist die Zahl, `true` in einer `boolean`-Spalte der Wahrheitswert.

### Listen, Faker und abgeleitete Werte

**Faker** liefert realistische Werte über das Python-Paket faker; Provider (`first_name`, `street_address`, `iban`, …) und Locale (`de_DE`, `fr_FR`, …) stehen als Auswahl bereit. Faker ist mit Abstand der teuerste Generator — siehe [Performance](Performance#kosten-je-generator).

**Lookup List**: Je Datensatz wird **eine Zeile** gezogen — alle Spalten, die aus derselben Liste ziehen, lesen dieselbe Zeile. Zieht ein Kunde `land` = „CH“, liefert `waehrung` aus derselben Zeile „CHF“. Das gilt auch über FK-verbundene Tabellen hinweg, sodass die Bestellung eines Schweizer Kunden ebenfalls „CHF“ bekommt. Details unter [Nachschlagelisten](Funktionale-Dokumentation#nachschlagelisten-lkp).

**Combine** ersetzt `{spaltenname}`-Platzhalter je Datensatz durch den Wert dieser Spalte, z. B. `{vorname}.{nachname}@example.com`. Die referenzierten Spalten werden dadurch garantiert vorher erzeugt.

**Related Value** liest den Wert einer Spalte **genau des Datensatzes, auf den ein Fremdschlüssel zeigt** — den Preis des Produkts in der Bestellposition (`einzelpreis` der Positionen im Beispiel). Gelesen, nicht gezogen, passt er also immer zum Schlüssel daneben; ein Datensatz mit leerem Fremdschlüssel bekommt keinen Wert. `fk` nennt die Fremdschlüssel-Spalte der eigenen Tabelle, `column` bietet dann die Spalten der Tabelle an, auf die sie zeigt. Über mehrere Fremdschlüssel hintereinander geht es mit `ctx.related` in einem eigenen Generator.

**Foreign Key**, der Fremdschlüssel-Generator, wird beim Anhaken der FK-Checkbox automatisch und fest zugewiesen; die Zelle zeigt dann das Ziel (`Fremdschlüssel → shop.core.kunden.kunden_nr`). Die **erste** FK-Spalte einer Tabelle, die auf eine andere Tabelle zeigt, ist die *treibende*: Sie bestimmt zusammen mit der Kardinalität des Projekts die Datensatzanzahl. Weitere FK-Spalten ziehen nur Werte, ohne die Anzahl zu beeinflussen. Zeigt der Fremdschlüssel auf die eigene Tabelle, entsteht eine [Hierarchie](Funktionale-Dokumentation#hierarchien-fremdschlüssel-auf-die-eigene-tabelle); ihre maximale Tiefe steht als `max_depth` bei den Parametern. Die [Beziehungen](Funktionale-Dokumentation#beziehungen-nur-bestimmte-datensätze-referenzieren) der Tabelle — ein eigener Tab — schränken ein, auf welche Datensätze der Fremdschlüssel zeigt (die Zelle nennt die Bedingungen hinter dem Ziel und ob dort fehlende Datensätze erzeugt werden, bei mehreren Beziehungen deren Anzahl), und ein [nachträglich gefüllter](Funktionale-Dokumentation#gegenseitige-referenzen-nachträglich-füllen) Fremdschlüssel — in der Zelle mit gestricheltem Pfeil `⇢` — erlaubt zwei Tabellen, aufeinander zu zeigen.

## Parameter aus anderen Spalten (`{spalte}`)

Ein Parameterwert muss kein fester Wert sein: Er darf **andere Spalten derselben Tabelle** als `{spalte}` referenzieren und unterscheidet sich damit **von Datensatz zu Datensatz**.

![Parameter mit Spaltenreferenz](images/table-editor-param-template.png)

Typische Fälle:

| Generator | Parameter | Wirkung |
| --- | --- | --- |
| Faker | `locale` = `{locale_code}` | jeder Datensatz bekommt Namen in der Sprache seiner Zeile |
| Faker | `locale` = `de_{land}` | fester Text und Platzhalter gemischt |
| Random Int | `max` = `{obergrenze}` | jede Zeile würfelt in ihrem eigenen Rahmen |
| Sequence | `pattern` = `{jahr}-####` | eine Nummernfolge je Jahr |
| eigener Generator | beliebiger Textparameter | rechnet je Datensatz anders |

Das funktioniert in **jedem freien Textparameter jedes Generators** — eingebaut wie eigen, ohne dass der Generator etwas davon wissen muss. Der Lauf löst die Platzhalter je Datensatz auf, **gruppiert** die Datensätze nach den entstandenen Werten und ruft den Generator einmal je Kombination mit ganz gewöhnlichen Einzelparametern auf; die Ergebnisse werden anschließend wieder an ihre Zeilen verteilt. Eigener Code merkt davon nichts: `ctx.column(…)`, `ctx.related(…)` und `ctx.lookup_value(…)` liefern innerhalb eines Aufrufs genau die Datensätze der Gruppe, bleiben also zeilentreu.

**Was zu beachten ist**

- Referenzierte Spalten werden automatisch **vorher** erzeugt. Zirkuläre Bezüge meldet die Problems-Ansicht, und der Lauf bricht an ihnen ab.
- Zeigt ein Platzhalter auf eine Spalte, die es nicht (mehr) gibt — oder auf die Spalte selbst —, erscheint das in der **Problems-Ansicht**.
- Die Datentyp-Prüfung entfällt für so einen Wert: `{obergrenze}` in einem Ganzzahl-Parameter ist keine ungültige Zahl, sondern eine Referenz. Geprüft wird beim Lauf.
- Ausgenommen sind Parameter, die keinen freien Text aufnehmen: die **Referenztypen** (Tabelle, Nachschlageliste, Spalte) und **Wahrheitswerte**. Bei Auswahllisten und Datumsfeldern schaltet der Knopf neben dem Feld auf freie Texteingabe um.
- Je mehr **verschiedene** Werte die referenzierte Spalte hat, desto mehr Generator-Aufrufe entstehen. Bei sehr vielen weist das Lauf-Protokoll darauf hin — dann lieber eine Spalte mit wenigen Ausprägungen referenzieren (Land, Sparte, Klasse) als eine mit lauter Einzelwerten (UUID, laufende Nummer). Zahlen dazu unter [Performance](Performance#parameter-vorlagen-spalte).

## Eigene Generatoren (`.tdgen`)

Reichen die eingebauten nicht, entsteht über **„Datenschmiede: Neuen Generator erstellen…“** eine `.tdgen`-Datei. Sie öffnet als **echtes VS-Code-Notebook** — Monaco-Editoren je Zelle (Python-Highlighting, IntelliSense) und ein **persistenter Python-Prozess je Notebook** als Kernel: Variablen, Importe und Funktionen bleiben zwischen Zell-Ausführungen erhalten, wie in Jupyter.

![Generator-Notebook mit Kopfzelle und parameters()-Zelle](images/generator-notebook.png)

Der Aufbau von oben nach unten:

1. **Markdown-Kopfzelle**: `# Name` plus Beschreibung — der Name ist die Kennung, unter der der Generator im Table Editor als `custom:<name>` erscheint. Wird er hier geändert und das Notebook gespeichert, bietet die Extension an, die Verweise nachzuziehen (siehe [Umbenennen und Verwendungen](Funktionale-Dokumentation#umbenennen-und-verwendungen)).
2. **Einstellungen**: `display` — der Text, mit dem eine Konfiguration in der Generator-Zelle des Table Editors erscheint, als Vorlage mit `{parameter}`-Platzhaltern (z. B. `display = "{min} … {max}"`; ein leerer Wert erscheint als `?`). Ohne Vorlage steht dort `Name (parameter: wert, …)`.
3. **`parameters()`-Zelle**: gibt die Parameterdefinitionen als Literal-Liste von Dicts zurück (siehe [Parameterdefinition](#parameterdefinition)). Beim Speichern leitet der Serializer daraus die `[[parameters]]`-Blöcke der Datei ab — der Code bleibt verbatim erhalten.
4. **Scratch-Zelle**: Testwerte (`params = {…}`, `n = 10`) und freie Experimente; der echte Lauf ignoriert sie.
5. Die vier **Methoden-Zellen**. Das Ausführen einer Zelle definiert die Methode *und* ruft sie automatisch mit den aktuellen Testwerten auf; das Ergebnis erscheint nativ unter der Zelle.

| Methode | Pflicht | Aufgabe |
| --- | --- | --- |
| `generate(params, n, ctx) -> pandas.Series` | ja | erzeugt die Werte |
| `parse_params(params)` | nein | wandelt die String-Parameter in typisierte Werte |
| `display_value(params)` | nein | kompakte einzeilige Zusammenfassung einer Konfiguration — das Notebook zeigt sie beim Ausführen der Zelle; ein Lauf ruft sie nicht auf |
| `validate(params)` | nein | eigene Prüfungen — Warnungen erscheinen an den konfigurierten Spalten in der Problems-Ansicht |

![Ausgeführte generate-Zelle mit Ergebnis](images/generator-notebook-generate.png)

### Parameterdefinition

Eingebaute Generatoren, eigene Generatoren (`.tdgen`) und [Dateigeneratoren](Ausgabeformate#eigene-dateigeneratoren-filegen) (`.filegen`) beschreiben ihre Parameter auf dieselbe Weise, und der Table Editor baut daraus überall dieselben Eingabefelder und Prüfungen — im Parameter-Dialog einer Spalte wie in der Karte „Dateityp“. Ein Parameter ist ein Dict mit diesen Schlüsseln (in der Datei ein Block `[[parameters]]` mit denselben Namen):

| Schlüssel | Bedeutung |
| --- | --- |
| `name` | Name, unter dem der Wert im Code ankommt (Pflicht, eindeutig) |
| `type` | ein Spaltentyp oder ein Referenztyp (siehe unten). Ohne Angabe `string` |
| `description` | Erläuterung unter dem Eingabefeld (Markdown) |
| `choices` | feste Werteliste — aus dem Eingabefeld wird eine Auswahl |
| `required` | `True` für einen Pflichtparameter |
| `placeholder` | Beispieltext im leeren Eingabefeld |
| `at_most` | Name eines anderen Parameters, den dieser nicht übersteigen darf — `min` mit `"at_most": "max"`. Verglichen werden zwei feste Zahlen, Datums- oder Zeitwerte |

```python
return [
    {"name": "prefix", "type": "string", "required": True, "placeholder": "K-"},
    {"name": "stellen", "type": "string", "choices": ["4", "6", "8"]},
    {"name": "min", "type": "integer", "at_most": "max"},
    {"name": "max", "type": "integer"},
]
```

Ein unbekannter Datentyp, ein doppelter oder fehlender Name und ein `at_most`, das keinen anderen Parameter der Datei nennt, erscheinen in der Problems-Ansicht an der Generator-Datei.

Als `type` gelten die Spaltentypen (`string`, `text`, `integer`, `float`, `decimal`, `boolean`, `date`, `datetime`, `time`, `uuid`, `email`, `json`) plus vier Referenztypen:

| Typ | Auswahl im Table Editor | Wirkung |
| --- | --- | --- |
| `lookup` | Nachschlagelisten des Workspace | die Liste wird ins Projekt mitgenommen |
| `table` | Tabellen des Workspace | die Tabelle wird mitgenommen und **vorher** erzeugt |
| `column` | Spalten der zuvor gewählten Tabelle/Liste | wie bei `fk_table`/`fk_column` |
| `own_column` | Spalten der **eigenen** Tabelle | wird garantiert **vor** dieser Spalte erzeugt |

### Das `ctx`-Objekt

| Zugriff | Liefert |
| --- | --- |
| `ctx.rng` | numpy-Zufallsgenerator — der eigene Zufallsstrom der Spalte |
| `ctx.pd` / `ctx.np` | pandas / numpy |
| `ctx.faker(locale)` | Faker-Instanz je Locale, aus dem Zufallsstrom der Spalte gestartet |
| `ctx.column("name")` | Werte einer anderen Spalte derselben Tabelle |
| `ctx.table("label", "spalte")` | alle Werte einer Spalte einer anderen, bereits erzeugten Tabelle |
| `ctx.related("fk_spalte", "spalte")` | zeilengenauer Join über eine FK-Spalte, auch mehrstufig: `related("bestell_nr.kunden_nr", "land")`; ein Datensatz mit leerem Fremdschlüssel bekommt keinen Wert |
| `ctx.lookup("liste", "spalte")` | rohe Werte einer Nachschlageliste |
| `ctx.lookup_value("liste", "spalte")` | ein Wert je Datensatz aus der **konsistent gezogenen** Listenzeile |
| `ctx.log(...)` | schreibt ins Lauf-Protokoll (Ausgabekanal „Datenschmiede“) |

`print()` geht bewusst nicht: Die Standardausgabe gehört dem Ereignisprotokoll zwischen Python und Extension-Host. `print(..., file=sys.stderr)` landet ebenfalls im Ausgabekanal.

Mit einem **Seed** im Projekt wiederholen sich `ctx.rng`, `ctx.faker(…)` sowie `numpy.random` und `random` in jedem Lauf; `uuid.uuid4()` und die Systemzeit nicht. Wer wiederholbare Daten will, zieht deshalb aus `ctx.rng` — siehe [Seed und Stichtag](Funktionale-Dokumentation#seed-und-stichtag).

### Schnell bleiben

`generate` bekommt `n` und gibt `n` Werte zurück — **vektorisiert** über numpy/pandas, nicht in einer Python-Schleife. Der Unterschied trägt bei Millionen Datensätzen:

```python
# gut: ein Aufruf für alle Datensätze
nummern = ctx.np.arange(start, start + n)
return ctx.pd.Series([f"{prefix}{wert:06d}" for wert in nummern])

# schlecht: eine Python-Schleife mit Zufallszug je Datensatz
return ctx.pd.Series([f"{prefix}{ctx.rng.integers(0, 10**6):06d}" for _ in range(n)])
```

### Beispiele

Unter [`samples/generators/`](https://github.com/E-Finance-Reply/datenschmiede/tree/main/samples/generators) liegen sieben Generatoren, die zusammen jedes Muster zeigen:

| Datei | Zeigt |
| --- | --- |
| `laufende_nummer` | vektorisierte Sequenzen, `parse_params`, `display_value`, eigene `validate`-Prüfung — dasselbe, was der eingebaute Generator Sequence kann, als eigener Code |
| `ean13` | Prüfziffernrechnung über eine Spalte derselben Tabelle (`own_column`) |
| `iban_de` | gültige Prüfziffern nach ISO 7064, Bankleitzahl zeilenkonsistent über `ctx.lookup_value` |
| `fremdwert` | zufälliger Zug aus einer anderen Tabelle (`ctx.table`) |
| `elternwert` | zeilengenauer Join über eine FK-Kette (`ctx.related`), auch mehrstufig |
| `positionssumme` | Aggregation im Stil von `SUM(...) GROUP BY` |
| `wertklasse` | Klassifikation einer eigenen Spalte, mit selbst geschriebener `parameters()`-Zelle, Anzeige-Vorlage (`display`), Beispieltexten (`placeholder`) und einer Grenze, die die andere nicht übersteigen darf (`at_most`) |

### Zusätzliche Pakete

Importiert ein eigener Generator mehr als `pandas`/`numpy`, gehören diese Pakete in eine `requirements.txt`, die im Projekt hinterlegt wird. **Vor** jedem Lauf prüft die Extension den verknüpften Interpreter dagegen und bietet die Installation an, statt den Lauf mitten in einem `ModuleNotFoundError` scheitern zu lassen — siehe [Testdatenprojekte](Funktionale-Dokumentation#zusätzliche-python-pakete).
