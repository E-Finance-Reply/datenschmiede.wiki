Jede Spalte einer Tabelle kann einen **Generator** bekommen, der beim Lauf ihre Werte erzeugt. Diese Seite beschreibt die eingebauten Generatoren, die Parameter-Vorlagen mit `{spalte}` und die eigenen Generatoren als `.tdgen`-Notebook. Wie eine ganze *Datei* selbst geschrieben wird, steht unter [Ausgabeformate](Ausgabeformate#eigene-dateigeneratoren-filegen).

## Generator zuweisen

Im Tab **Spalten** des Table Editors trägt jede Zeile ganz rechts die Spalte **Spaltengenerator**: eine Auswahlliste mit allen eingebauten und allen im Workspace gefundenen eigenen Generatoren (letztere unter „Eigene Generatoren“, mit ihrer Beschreibung als Tooltip). Der **Stift** daneben öffnet den Parameter-Dialog.

![Parameter-Dialog eines Generators](images/table-editor-generator-dialog.png)

Der Dialog zeigt je Parameter ein zum Datentyp passendes Eingabefeld: Zahlenfelder, Datumsfelder, Auswahllisten bei vorgegebenen Werten und Auswahlbäume für Referenzen (Tabelle, Spalte, Nachschlageliste). Nach dem Schließen zeigt die Zelle den **Anzeige-Text** der Konfiguration, z. B. `Random Int: 1 … 100` oder `laufende_nummer: K-100000 aufsteigend`.

Ohne Generator greift ein sinnvoller **Standard je Datentyp** — laufende Nummer bei `integer`, UUID4 bei `uuid`, Zufallsdatum bei `date`, und so weiter. Derselbe Standard lässt sich auch ausdrücklich auswählen.

## Eingebaute Generatoren

| Generator | Erzeugt | Parameter |
| --- | --- | --- |
| **Standard je Datentyp** | den Vorgabewert des Datentyps (laufende Nummer, UUID4, Zufallsdatum, …) | — |
| **Random Int** | gleichverteilte Ganzzahlen in `[min, max]` | `min`, `max` |
| **Random Float** | gleichverteilte Gleitkommazahlen, gerundet | `min`, `max`, `decimals` |
| **Faker** | realistische Werte über [faker](https://faker.readthedocs.io/) | `provider`, `locale` (je als Auswahlliste) |
| **Nachschlageliste** | gewichtete Werte aus einer `.lkp`-Liste | `list`, `column` |
| **Kombinieren** | eine Vorlage aus Werten anderer Spalten | `template` |
| **Fremdschlüssel** | Werte aus der referenzierten Spalte | — (kommt aus `fk_table`/`fk_column`) |

**Nachschlageliste**: Je Datensatz wird **eine Zeile** gezogen — alle Spalten, die aus derselben Liste ziehen, lesen dieselbe Zeile. Zieht ein Kunde `land` = „CH“, liefert `waehrung` aus derselben Zeile „CHF“. Das gilt auch über FK-verbundene Tabellen hinweg, sodass die Bestellung eines Schweizer Kunden ebenfalls „CHF“ bekommt. Details unter [Nachschlagelisten](Funktionale-Dokumentation#nachschlagelisten-lkp).

**Fremdschlüssel** wird beim Anhaken der FK-Checkbox automatisch und fest zugewiesen. Die **erste** FK-Spalte einer Tabelle ist die *treibende*: Sie bestimmt zusammen mit der Kardinalität des Projekts die Datensatzanzahl. Weitere FK-Spalten ziehen nur Werte, ohne die Anzahl zu beeinflussen.

**Kombinieren** ersetzt `{spaltenname}`-Platzhalter je Datensatz durch den Wert dieser Spalte, z. B. `{vorname}.{nachname}@example.com`. Die referenzierten Spalten werden dadurch garantiert vorher erzeugt.

## Parameter aus anderen Spalten (`{spalte}`)

Ein Parameterwert muss kein fester Wert sein: Er darf **andere Spalten derselben Tabelle** als `{spalte}` referenzieren und unterscheidet sich damit **von Datensatz zu Datensatz**.

![Parameter mit Spaltenreferenz](images/table-editor-param-template.png)

Typische Fälle:

| Generator | Parameter | Wirkung |
| --- | --- | --- |
| Faker | `locale` = `{locale_code}` | jeder Datensatz bekommt Namen in der Sprache seiner Zeile |
| Faker | `locale` = `de_{land}` | fester Text und Platzhalter gemischt |
| Random Int | `max` = `{obergrenze}` | jede Zeile würfelt in ihrem eigenen Rahmen |
| eigener Generator | beliebiger Textparameter | rechnet je Datensatz anders |

Das funktioniert in **jedem freien Textparameter jedes Generators** — eingebaut wie eigen, ohne dass der Generator etwas davon wissen muss. Der Lauf löst die Platzhalter je Datensatz auf, **gruppiert** die Datensätze nach den entstandenen Werten und ruft den Generator einmal je Kombination mit ganz gewöhnlichen Einzelparametern auf; die Ergebnisse werden anschließend wieder an ihre Zeilen verteilt. Eigener Code merkt davon nichts: `ctx.column(…)`, `ctx.related(…)` und `ctx.lookup_value(…)` liefern innerhalb eines Aufrufs genau die Datensätze der Gruppe, bleiben also zeilentreu.

**Was zu beachten ist**

- Referenzierte Spalten werden automatisch **vorher** erzeugt. Zirkuläre Bezüge meldet der Lauf.
- Zeigt ein Platzhalter auf eine Spalte, die es nicht (mehr) gibt — oder auf die Spalte selbst —, erscheint das in der **Problems-Ansicht**.
- Die Datentyp-Prüfung entfällt für so einen Wert: `{obergrenze}` in einem Ganzzahl-Parameter ist keine ungültige Zahl, sondern eine Referenz. Geprüft wird beim Lauf.
- Ausgenommen sind Parameter, die keinen freien Text aufnehmen: die **Referenztypen** (Tabelle, Nachschlageliste, Spalte) und **Wahrheitswerte**. Bei Auswahllisten und Datumsfeldern schaltet der Knopf neben dem Feld auf freie Texteingabe um.
- Je mehr **verschiedene** Werte die referenzierte Spalte hat, desto mehr Generator-Aufrufe entstehen. Bei sehr vielen weist das Lauf-Protokoll darauf hin — dann lieber eine Spalte mit wenigen Ausprägungen referenzieren (Land, Sparte, Klasse) als eine mit lauter Einzelwerten (UUID, laufende Nummer). Zahlen dazu unter [Performance](Performance#parameter-vorlagen-spalte).

## Eigene Generatoren (`.tdgen`)

Reichen die eingebauten nicht, entsteht über **„Datenschmiede: Neuen Generator erstellen…“** eine `.tdgen`-Datei. Sie öffnet als **echtes VS-Code-Notebook** — Monaco-Editoren je Zelle (Python-Highlighting, IntelliSense) und ein **persistenter Python-Prozess je Notebook** als Kernel: Variablen, Importe und Funktionen bleiben zwischen Zell-Ausführungen erhalten, wie in Jupyter.

![Generator-Notebook mit Kopfzelle und parameters()-Zelle](images/generator-notebook.png)

Der Aufbau von oben nach unten:

1. **Markdown-Kopfzelle**: `# Name` plus Beschreibung — der Name ist die Kennung, unter der der Generator im Table Editor als `custom:<name>` erscheint.
2. **`parameters()`-Zelle**: gibt die Parameterdefinitionen als Literal-Liste von Dicts zurück (`name`, `type`, `description`, optional `choices`, `required`, `placeholder`). Beim Speichern leitet der Serializer daraus die `[[parameters]]`-Blöcke der Datei ab — der Code bleibt verbatim erhalten.
3. **Scratch-Zelle**: Testwerte (`params = {…}`, `n = 10`) und freie Experimente; der echte Lauf ignoriert sie.
4. Die vier **Methoden-Zellen**. Das Ausführen einer Zelle definiert die Methode *und* ruft sie automatisch mit den aktuellen Testwerten auf; das Ergebnis erscheint nativ unter der Zelle.

| Methode | Pflicht | Aufgabe |
| --- | --- | --- |
| `generate(params, n, ctx) -> pandas.Series` | ja | erzeugt die Werte |
| `parse_params(params)` | nein | wandelt die String-Parameter in typisierte Werte |
| `display_value(params)` | nein | kompakte Zusammenfassung für Grid, Lauf-Protokoll und Vorschau |
| `validate(params)` | nein | eigene Prüfungen — Warnungen erscheinen an den konfigurierten Spalten in der Problems-Ansicht |

![Ausgeführte generate-Zelle mit Ergebnis](images/generator-notebook-generate.png)

### Parametertypen

Die Spaltentypen (`string`, `integer`, `float`, `decimal`, `boolean`, `date`, `datetime`, `uuid`, `email`, …) plus vier Referenztypen:

| Typ | Auswahl im Table Editor | Wirkung |
| --- | --- | --- |
| `lookup` | Nachschlagelisten des Workspace | die Liste wird ins Projekt mitgenommen |
| `table` | Tabellen des Workspace | die Tabelle wird mitgenommen und **vorher** erzeugt |
| `column` | Spalten der zuvor gewählten Tabelle/Liste | wie bei `fk_table`/`fk_column` |
| `own_column` | Spalten der **eigenen** Tabelle | wird garantiert **vor** dieser Spalte erzeugt |

### Das `ctx`-Objekt

| Zugriff | Liefert |
| --- | --- |
| `ctx.rng` | numpy-Zufallsgenerator |
| `ctx.pd` / `ctx.np` | pandas / numpy |
| `ctx.faker(locale)` | Faker-Instanz je Locale |
| `ctx.column("name")` | Werte einer anderen Spalte derselben Tabelle |
| `ctx.table("label", "spalte")` | Werte einer Spalte einer anderen Tabelle (zufälliger Zug) |
| `ctx.related("fk_spalte", "spalte")` | zeilengenauer Join über eine FK-Spalte, auch mehrstufig: `related("bestell_nr.kunden_nr", "land")` |
| `ctx.lookup("liste", "spalte")` | rohe Werte einer Nachschlageliste |
| `ctx.lookup_value("liste", "spalte")` | ein Wert je Datensatz aus der **konsistent gezogenen** Listenzeile |
| `ctx.log(...)` | schreibt ins Lauf-Protokoll (Ausgabekanal „Datenschmiede“) |

`print()` geht bewusst nicht: Die Standardausgabe gehört dem Ereignisprotokoll zwischen Python und Extension-Host. `print(..., file=sys.stderr)` landet ebenfalls im Ausgabekanal.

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

Unter [`samples/generators/`](https://github.com/m-lange/datenschmiede/tree/main/samples/generators) liegen sieben Generatoren, die zusammen jedes Muster zeigen:

| Datei | Zeigt |
| --- | --- |
| `laufende_nummer` | vektorisierte Sequenzen, `parse_params`, `display_value`, eigene `validate`-Prüfung |
| `ean13` | Prüfziffernrechnung über eine Spalte derselben Tabelle (`own_column`) |
| `iban_de` | gültige Prüfziffern nach ISO 7064, Bankleitzahl zeilenkonsistent über `ctx.lookup_value` |
| `fremdwert` | zufälliger Zug aus einer anderen Tabelle (`ctx.table`) |
| `elternwert` | zeilengenauer Join über eine FK-Kette (`ctx.related`), auch mehrstufig |
| `positionssumme` | Aggregation im Stil von `SUM(...) GROUP BY` |
| `wertklasse` | Klassifikation einer eigenen Spalte, mit selbst geschriebener `parameters()`-Zelle |

### Zusätzliche Pakete

Importiert ein eigener Generator mehr als `pandas`/`numpy`, gehören diese Pakete in eine `requirements.txt`, die im Projekt hinterlegt wird. **Vor** jedem Lauf prüft die Extension den verknüpften Interpreter dagegen und bietet die Installation an, statt den Lauf mitten in einem `ModuleNotFoundError` scheitern zu lassen — siehe [Testdatenprojekte](Funktionale-Dokumentation#zusätzliche-python-pakete).
