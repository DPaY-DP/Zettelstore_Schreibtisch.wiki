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

### NFA 3. Das System soll beim Ansichtswechsel einen konsistenten Datenstand gewährleisten.
Vorbedingung: Der Zettelstore ist geöffnet und es wurden Änderungen an den Zetteln vorgenommen.

Eingabe: Klick auf den Button "Ansicht wechseln".  

Ergebnis: Die jeweils andere Ansicht wird mit dem aktuellen Datenstand der Zettel angezeigt. 

Akzeptanzkriterien: - Änderungen an Zetteln bleiben beim Ansichtswechsel erhalten
                    - in beiden Ansichten werden die gleichen aktuellen Inhalte der     
                      Zettel angezeigt

### NFA 4. Das System soll in den jeweils aktuellen stabilen Versionen von  Google Chrome, Mozilla Firefox und Safari unter macOS die Nutzung der Zettelansicht und die Schreibtischansicht ermöglichen.
Vorbedingung: Der Zettelstore ist in einem der genannten Browser geöffnet.

Eingabe: Der Nutzer wechselt zwischen den verschiedenen Ansichten, platziert und verschiebt Zettel oder verwendet die Zoomfunktion. 

Ergebnis: Die ausgeführten Handlungen werden korrekt in den Browsern umgesetzt.

Akzeptanzkriterien: - die Zettelansicht und die Schreibtischansicht können in allen 
                      unterstützten Browsern verwendet werden
                    - bei neuen Browserversionen wird die Kompatibilität erneut 
                      überprüft