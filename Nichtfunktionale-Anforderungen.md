### NFA 1. Das System soll den Ansichtswechsel bei 500 Zetteln in unter 3 Sekunden durchführen
Die Messung erfolgt über die Devtools im Browser/Applikation.

Vorbedingung: Der Zettelstore ist geöffnet.

Eingabe: Klick auf den Button "Ansicht wechseln".  

Ergebnis: Die jeweils andere Ansicht wird mit den gleichen Zetteln angezeigt.

Akzeptanzkriterien: Der Ansichtswechsel findet unter 3 Sekunden statt.


### NFA 2. Das System soll bei 500 Zetteln auf Verschieben und Zoomen innerhalb von 200ms reagieren
Die Messung erfolgt über die Devtools im Browser/Applikation.

Vorbedingung: Der Zettelstore ist geöffnet.

Eingabe: Verschieben eines Zettels oder zoomen.  

Ergebnis: Der Zettel ändert seine Position auf dem Schreibtisch-Canvas oder es wird gezoomt. 

Akzeptanzkriterien: Das System reagiert auf verschieben und Zoomen innerhalb von 200ms.

### NFA 3. Das System soll beim Ansichtswechsel keine Daten verändern oder verlieren
Vorbedingung: Der Zettelstore ist geöffnet.

Eingabe: Klick auf den Button "Ansicht wechseln".  

Ergebnis: Die jeweils andere Ansicht wird mit den gleichen Zetteln angezeigt.

Akzeptanzkriterien: Der Ansichtswechsel findet ohne Datenverlust statt.

### NFA 4. Das System soll in den aktuellen Versionen von Chrome (156.0.8078.47/.48) und Firefox (158.0) vollständig bedienbar sein
Vorbedingung: Der Zettelstore ist geöffnet.

Eingabe: -  

Ergebnis: Der Zettelstore funktioniert wie erwartet.

Akzeptanzkriterien: Der Zettelstore funktioniert wie erwartet.