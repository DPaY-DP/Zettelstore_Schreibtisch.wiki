## Konsequenzen

### Kurzfristige Auswirkungen
Für unser Projekt müssen die Schreibtisch-UI, die Verwaltung von Zettelpositionen, Klassen und Verknüpfungen sowie der Zugriff auf die Zettelstore-API klar voneinander abgegrenzt werden. Dadurch entsteht zunächst zusätzlicher Entwicklungsaufwand. Gleichzeitig können die einzelnen Funktionen gezielter getestet und Fehler leichter eingegrenzt werden.

### Langfristige Auswirkungen
Die Architektur erleichtert die Erweiterung und Wartung der Schreibtischfunktion, beispielsweise bei Änderungen an der Klassenverwaltung oder der Darstellung von Zetteln. Änderungen an der Zettelstore-API können zunächst im Connector angepasst werden. Voraussetzung dafür sind klar definierte Schnittstellen. Außerdem müssen wir sicherstellen, dass der Ansichtswechsel bei 500 Zetteln unter drei Sekunden bleibt und Verschieben sowie Zoomen innerhalb von 200 Millisekunden reagieren.