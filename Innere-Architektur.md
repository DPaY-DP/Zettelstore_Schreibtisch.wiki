<img width="1142" height="943" alt="067249a1-f9a2-477e-8539-1e32b4d70a3c" src="https://github.com/user-attachments/assets/c2142b7a-b757-439b-8019-094ac7fb857d" />

# Interne Architektur der Schreibtischfunktion

## Architekturidee

Die interne Architektur der Schreibtischfunktion ist komponentenbasiert aufgebaut. Die einzelnen Komponenten übernehmen jeweils abgegrenzte Aufgaben und arbeiten über definierte Schnittstellen zusammen. Dadurch wird die Darstellung der Zettel von der Verwaltung ihrer Anordnung, der Klassen und der Verknüpfungen sowie von der Speicherung des Layouts getrennt.

## Aufteilung in Komponenten

Die Komponente **Schreibtisch-UI** bildet die Schnittstelle zwischen dem Nutzer und der Schreibtischfunktion. Sie stellt die Arbeitsfläche (Canvas) sowie Bedienelemente für den Ansichtswechsel, das Zoomen und das Verschieben des sichtbaren Ausschnitts bereit. Die Benutzeroberfläche ist von der Verwaltung der einzelnen Funktionen getrennt, damit die Darstellung und Bedienung angepasst werden können, ohne sämtliche Verwaltungslogik ändern zu müssen.

Die **Layoutverwaltung** ist für die räumliche Anordnung der Zettel verantwortlich. Sie ermöglicht das Platzieren und Verschieben von Zetteln und unterstützt die automatische Positionierung von Zetteln, für die noch keine Position gespeichert wurde.

Die **Klassenverwaltung** übernimmt das Erstellen, Umbenennen und Löschen von Klassen sowie die Zuordnung von Zetteln zu diesen Klassen. Diese Funktionen werden getrennt von der Layoutverwaltung behandelt, da die thematische Gruppierung eine andere fachliche Aufgabe als die räumliche Positionierung erfüllt. Dadurch können Änderungen an der Klassenverwaltung vorgenommen werden, ohne zwangsläufig die Logik zum Verschieben der Zettel anzupassen.

Die **Verknüpfungsverwaltung** ist für die Darstellung und Bearbeitung der Beziehungen zwischen Zetteln zuständig. Sie unterstützt die Unterscheidung der vorhandenen Verknüpfungsarten und das Erzeugen und Löschen von Verknüpfungen.

Die **Layout-Persistenz** übernimmt das Speichern und Wiederherstellen der für die Schreibtischansicht benötigten Anordnungsdaten. Dazu gehören insbesondere die Positionen der Zettel sowie die für die Arbeitsfläche benötigten Informationen.

Der **Zettelstore-Connector** bildet die Verbindung zwischen der Schreibtischfunktion und der bestehenden Zettelstore-API. Er kapselt den Zugriff auf die Schnittstelle des bestehenden Systems. Die übrigen Komponenten müssen dadurch nicht jeweils selbst die Kommunikation mit der API implementieren. Änderungen an der Kommunikation mit dem Zettelstore können so möglichst auf den Connector begrenzt werden.

## Zusammenspiel der Komponenten und Begründung der Architektur

Der Nutzer bedient die Schreibtischfunktion über einen Webbrowser. Die Schreibtisch-UI nimmt die Bedienhandlungen entgegen und arbeitet mit den jeweils zuständigen Komponenten zusammen. Wird beispielsweise ein Zettel verschoben, wird die Layoutverwaltung für die Positionsänderung verwendet. Soll eine Klassen- oder Verknüpfungsänderung vorgenommen werden, ist die entsprechende Verwaltungskomponente zuständig.

Sollen Anordnungsdaten gespeichert oder wiederhergestellt werden, übernimmt die Layout-Persistenz diese Aufgabe. Der Zettelstore-Connector stellt die Verbindung zur bestehenden Zettelstore-API her. Dadurch wird eine klare Grenze zwischen der neu entwickelten Schreibtischfunktion und dem bestehenden System geschaffen. Die Architektur berücksichtigt damit, dass die Schreibtischansicht eine Erweiterung des Zettelstores und kein vollständig eigenständiges System ist.

Die gemeinsame Nutzung der vorhandenen Zetteldaten ist insbesondere für den Ansichtswechsel relevant. Änderungen an Zetteln sollen in beiden Ansichten sichtbar sein und dürfen beim Wechsel nicht verloren gehen. Deshalb ist es wichtig, die vorhandenen Zettelinhalte nicht unabhängig voneinander in beiden Ansichten zu verwalten.

Die Aufteilung in eigenständige Komponenten unterstützt außerdem die Wartbarkeit und Testbarkeit. Einzelne Funktionen können gezielt überprüft werden, beispielsweise das Speichern einer Zettelposition oder das Entfernen einer Klassen-Zuordnung. Durch die klar abgegrenzte Kommunikation über den Connector lässt sich zudem die Integration mit der Zettelstore-API gesondert testen.

Für die Performance und Schnelligkeit ist die Trennung der Verantwortlichkeiten ebenfalls relevant: Die Verarbeitung von Positionsänderungen, die Darstellung auf dem Canvas und die Kommunikation mit dem Zettelstore haben unterschiedliche Aufgaben. Dadurch können mögliche Verzögerungen gezielter untersucht und Verbesserungen an der jeweils betroffenen Komponente vorgenommen werden.

Insgesamt wurde die Architektur so gegliedert, dass die fachlich unterschiedlichen Aufgaben getrennt behandelt werden, die Kommunikation mit dem bestehenden Zettelstore an einer definierten Grenze erfolgt und die funktionalen sowie nicht-funktionalen Anforderungen bei der Implementierung überprüft werden können.