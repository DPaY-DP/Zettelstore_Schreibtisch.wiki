# 2 - Schicht-Architektur
## Vorteile
-⁠ Einfacher Aufbau: Wenige Schichten machen die Architektur übersichtlich und erleichtern den Einstieg.
- Geringerer Entwicklungsaufwand: Für eine überschaubare Anwendung sind weniger separate Komponenten und Schnittstellen notwendig.
- Direkte Kommunikation: Daten können mit relativ wenig zusätzlichem Vermittlungsaufwand verarbeitet werden.
- Gut für kleine Anwendungen: Für eine einfache Zettelansicht mit wenigen Funktionen kann dieser Aufbau ausreichen.

## Nachteile
- Starke Kopplung möglich: Benutzeroberfläche und Geschäftslogik können eng miteinander verbunden sein, wenn sie gemeinsam im Client liegen.
- Erschwerte Wartbarkeit: Änderungen an der Darstellung können Auswirkungen auf die Logik haben.
- ⁠Begrenzte Erweiterbarkeit: Klassenverwaltung, Verknüpfungen und verschiedene Zetteldarstellungen lassen sich schwieriger unabhängig erweitern, wenn die Verantwortlichkeiten nicht klar getrennt sind.
- Performance-Risiken: Bei vielen Zetteln kann eine ungünstige Aufteilung zu unnötiger Datenübertragung oder hoher Belastung des Clients führen.

# 3 - Schicht-Architektur
## Vorteile
- Klare Trennung: Die Darstellung des Canvas kann unabhängig von der Logik für Klassen und Zettel weiterentwickelt werden.
- ⁠Gute Wartbarkeit: Änderungen an einer Schicht müssen nicht zwangsläufig Änderungen an allen anderen Schichten verursachen.
- Gute Testbarkeit: Die einzelnen Bereiche lassen sich gezielter testen.
- Definierte Schnittstellen: Die Kommunikation zwischen den Schichten kann klar geregelt werden.
- ⁠Gute Erweiterbarkeit: Neue Funktionen, beispielsweise zusätzliche Zettelarten, können leichter in den passenden Bereich integriert werden.

## Nachteile
- ⁠⁠Höherer Entwicklungsaufwand: Die Aufteilung und die Schnittstellen müssen geplant und umgesetzt werden.
- Zusätzliche Kommunikation: Anfragen durchlaufen gegebenenfalls mehrere Schichten, was zusätzlichen Aufwand verursachen kann.
- Mehr Komplexität: Für sehr einfache Funktionen kann die Trennung unnötig aufwendig sein.
- ⁠Keine automatische Performance-Garantie: Eine saubere Schichtentrennung allein sorgt nicht dafür, dass Zoom und Verschieben innerhalb von 200 Millisekunden funktionieren.

# Pipes & Filters
## Vorteile
- ⁠Wiederverwendbare Filter: Einzelne Verarbeitungsschritte können für unterschiedliche Abläufe verwendet werden.
- Klare Einzelaufgaben: Jeder Filter hat eine abgegrenzte Verantwortung.
- Gute Testbarkeit: Filter lassen sich häufig isoliert mit Eingabe- und Ausgabedaten testen.
- Flexibler Ablauf: Verarbeitungsschritte können ergänzt, entfernt oder neu angeordnet werden.
- Gut für Datenverarbeitung: Besonders geeignet für aufeinanderfolgende Schritte wie Einlesen, Filtern, Umwandeln und Ausgeben von Daten.

## Nachteile
⁠- ⁠Nicht ideal für direkte Benutzerinteraktionen: Aktionen wie Ziehen, Zoomen und unmittelbares visuelles Feedback passen nicht natürlich in eine lineare Verarbeitungskette.
- Zusätzlicher Übergabeaufwand: Daten müssen zwischen den Filtern weitergegeben werden.
- Schwieriger bei komplexem Zustand: Der Zustand einer interaktiven Arbeitsfläche muss oft dauerhaft und in mehreren Richtungen verändert werden.
- Fehlerbehandlung wird komplexer: Fehler in einzelnen Filtern und die Weitergabe dieser Fehler müssen berücksichtigt werden.
- ⁠Nicht jeder Ablauf ist linear: Benutzeraktionen können jederzeit neue Verarbeitungsschritte auslösen oder bestehende Abläufe unterbrechen.

# Model View Controller (MVC)
## Vorteile
- ⁠Trennung von Darstellung und Daten: Die Schreibtischansicht kann anders aussehen als die ursprüngliche Zettelansicht, ohne dass die Zetteldaten selbst neu aufgebaut werden müssen.
- ⁠Gut für interaktive Oberflächen: Benutzeraktionen wie Ansichtswechsel, Auswahl oder Öffnen eines Zettels lassen sich gezielt behandeln.
- Gute Wartbarkeit: Die Darstellung und die Verarbeitung von Benutzeraktionen können getrennt weiterentwickelt werden.
- Mehrere Ansichten möglich: Das bestehende Zettelmodell kann grundsätzlich von unterschiedlichen Views genutzt werden.
- ⁠Gezielte Tests: Controller-Verhalten und Darstellungslogik können separat geprüft werden.

## Nachteile
- ⁠Zusätzlicher Strukturierungsaufwand: Model, View und Controller müssen sinnvoll abgegrenzt werden.
- Komplexität bei großen Oberflächen: Ein Controller kann zu viele Aufgaben übernehmen, wenn er nicht weiter aufgeteilt wird.
- ⁠Synchronisierung von Zustand und Darstellung: Änderungen an Zetteln, Klassen, Verknüpfungen und Canvas-Positionen müssen konsistent dargestellt werden.
- ⁠MVC löst nicht alle Architekturfragen: Datenpersistenz, Schnittstellen zum bestehenden Zettelstore und die interne Systemstruktur müssen zusätzlich geplant werden.
- Performance muss gezielt umgesetzt werden: Häufige Mausbewegungen und Zoom-Operationen dürfen nicht unnötig aufwendige Aktualisierungen auslösen.

