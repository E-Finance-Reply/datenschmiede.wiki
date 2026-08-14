# Datenschmiede

**Datenschmiede** ist eine VS-Code-Extension für **synthetische Testdaten**: Tabellen werden visuell definiert, Spalten mit Generatoren belegt, Tabellen zu Projekten gebündelt — und die Daten anschließend vektorisiert über **pandas/numpy** erzeugt, als CSV mit konsistenten Fremdschlüssel-Beziehungen über beliebig viele Ebenen.

Alle Dateitypen sind unter der Haube normale Klartext-Dateien (TOML bzw. CSV) und damit git-freundlich; die Extension stellt dafür grafische Custom-Editoren bereit.

![Projekt-Editor mit Übersicht und generierten Dateien](images/projekt-editor-uebersicht.png)

## Seiten dieses Wikis

| Seite | Inhalt |
| --- | --- |
| **[Benutzerhandbuch](Benutzerhandbuch)** | Schritt für Schritt von der Installation bis zum fertigen CSV — mit Screenshots aller Editoren |
| **[Funktionale Dokumentation](Funktionale-Dokumentation)** | Alle Funktionen im Detail: Editoren, Generatoren, Nachschlagelisten, Projekte, Validierung, Generator-Lauf |
| **[Technische Dokumentation](Technische-Dokumentation)** | Architektur und Interna: Modulstruktur, Workspace-Index, Webview-Editoren, Notebook-Kernel, Python-Läufer, Diagnostics |
| **[Dateiformate](Dateiformate)** | Referenz der vier Dateiformate `.td`, `.lkp`, `.tdgen` und `.tdproject` |

## Die vier Dateitypen auf einen Blick

| Dateityp | Inhalt | Anlegen über Befehl |
| --- | --- | --- |
| `.td` | Eine Tabellendefinition (Spalten, Schlüssel, Generatoren, Ausgabe) | **Datenschmiede: Neue Tabelle erstellen…** |
| `.lkp` | Eine Nachschlageliste (gewichtete Wertezeilen) | **Datenschmiede: Neue Nachschlageliste erstellen…** |
| `.tdgen` | Ein benutzerdefinierter Generator (Python, als Notebook) | **Datenschmiede: Neuen Generator erstellen…** |
| `.tdproject` | Ein Testdatenprojekt (Tabellenauswahl, Anzahlen, Interpreter, Ausgabeordner) | **Datenschmiede: Neues Testdatenprojekt erstellen…** |

## Voraussetzungen

- **VS Code** ab 1.125
- Die [Python-Extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python) (`ms-python.python`) — als Abhängigkeit deklariert
- **Python 3.10 oder neuer** mit `pandas` und `numpy` (plus `faker` für den Faker-Generator) — fehlende Pakete meldet der Lauf mit Ein-Klick-Installation

## Einstieg

Am schnellsten über das mitgelieferte Beispielprojekt **„Webshop Demo“** unter [`samples/`](https://github.com/m-lange/datenschmiede/tree/main/samples): fünf Tabellen in zwei Namensräumen mit FK-Ketten über drei Ebenen, drei Nachschlagelisten und sieben benutzerdefinierte Generatoren — jede Datei beschreibt selbst, welche Funktion sie demonstriert. Einfach den Ordner in VS Code öffnen und `webshop-demo.tdproject` anklicken. Details im [Benutzerhandbuch](Benutzerhandbuch).
