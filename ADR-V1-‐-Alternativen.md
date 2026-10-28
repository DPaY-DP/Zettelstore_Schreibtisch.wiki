Wir haben folgende Architekturen in der Präsenzvorlesungen kennengelernt die für uns potenziell angemessen sind:
- 2 - Schicht-Architektur

Vorteile
- Einfacher Aufbau: Wenige Schichten machen die Architektur übersichtlich und erleichtern den Einstieg.
- Geringerer Entwicklungsaufwand: Für eine überschaubare Anwendung sind weniger separate Komponenten und Schnittstellen notwendig.
- Direkte Kommunikation: Daten können mit relativ wenig zusätzlichem Vermittlungsaufwand verarbeitet werden.
- Gut für kleine Anwendungen: Für eine einfache Zettelansicht mit wenigen Funktionen kann dieser Aufbau ausreichen.

Nachteile
- Starke Kopplung möglich: Benutzeroberfläche und Geschäftslogik können eng miteinander verbunden sein, wenn sie gemeinsam im Client liegen.
- Erschwerte Wartbarkeit: Änderungen an der Darstellung können Auswirkungen auf die Logik haben.
- Begrenzte Erweiterbarkeit: Klassenverwaltung, Verknüpfungen und verschiedene Zetteldarstellungen lassen sich schwieriger unabhängig erweitern, wenn die Verantwortlichkeiten nicht klar getrennt sind.
- Performance-Risiken: Bei vielen Zetteln kann eine ungünstige Aufteilung zu unnötiger Datenübertragung oder hoher Belastung des Clients führen.


- 3 - Schicht-Architektur


- Pipes & Filters


- Model View Controller (MVC)