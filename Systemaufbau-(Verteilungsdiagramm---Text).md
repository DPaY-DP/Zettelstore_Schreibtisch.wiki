<img width="642" height="642" alt="Verteilungsdiagramm Schreibtischfunktion drawio (2)" src="https://github.com/user-attachments/assets/6e6d9a5f-21b0-4660-8583-9dc8b6622b6f" />

** Aufbau: **
* Das System läuft ausschließlich auf dem Computer des Benutzers. Es besteht aus den 3 Komponenten Webbrowser, der von uns entwickelten Schreibtisch-Software und dem Zettelstore. Der Webbrowser ist nur für die Anzeige zuständig. Die Logik liegt in der Schreibtisch-Software, sowie in unserem Zettelstore.

** Komponenten: **
* Webbrowser: Stellt sowohl die Schreibtisch-, als auch die "alte Ansicht" dar. Der Benutzer kann per Button zwischen beiden Ansichten wechseln.
* Schreibtisch-Software: Stellt die Schreibtischansicht bereit, mit dem Canvas, den Klassen und der überarbeiteten Darstellung der Zettel und Verknüpfungen. Alle Daten werden über die Zettelstore API bereitgestellt.
* Zettelstore: Stellt die alte Ansicht bereit, beinhaltet die HTTP-API und das Dateisystem zur Speicherung der Zettel.

** Kommunikation: **
* Schreibtischansicht: Der Browser ruft die Schreibtischansicht per HTTP von der Schreibtisch-Software auf. Die Schreibtisch-Software holt die benötigten Daten über die API vom Zettelstore.
* Alte Ansicht: Der Browser ruft die alte Ansicht per HTTP direkt von der Web-Oberfläche des Zettelstores ab. Die Schreibtisch-Software ist daran nicht beteiligt.
* Zugriff auf den Zettelstore: Die Schreibtisch-Software greift ausschließlich über die API auf den Zettelstore zu. Dabei liest sie Zettel, Zettelarten und Verknüpfungen, erzeugt und löscht Verknüpfungen. Auf das Dateisystem des Zettelstores greift sie nicht direkt zu.

** Datenhaltung: **
* Alle Daten liegen im Zettelstore. Beide Ansichten nutzen dieselbe Datenquelle.