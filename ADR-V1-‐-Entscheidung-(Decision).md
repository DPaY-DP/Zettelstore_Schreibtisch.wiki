Wir entscheiden uns für die 3 Schicht - Architektur aus folgenden Gründen: 

- Hohen Wartbarkeit der 3 - Schicht- Architektur, Aufgaben an mehrere Personen aufteilen zu können.
- Funktionen lassen sich gezielter testen.
- Die Schreibtisch-Software ist ein geregelte Schnittstelle zwischen der Schreibtisch-Software und dem Zettelstore. Dadurch verändert die Architektur nicht die Daten, dies macht nur der Zettelstore Backend selber.
- Hohe Perfomance ist zwar ein Nachteil, aber bei einer so kleinen Software wird dieser Punkt funktionieren. 