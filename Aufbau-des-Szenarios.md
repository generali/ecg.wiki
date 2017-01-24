Die Sensoren ermitteln durch selbstentwickelte Programme die Messwerte der Sensoren.
Die ermittelten Messwerte werden in einem ersten Schritt an der Konsole ausgegeben oder in einer lokalen Datenablage vorgehalten. Da die Daten später mit anderen Sensordaten (ggf. auch anderen Rasperrys) zusammengeführt werden können, ist eine properitäre Datenablage zu vermeiden.

Eine Meldung an einen zentralen Service (z.B. per REST über JSON) ist zu bevorzugen, da so eine Entkopplung der Datenerhebung und -verarbeitunf und - haltung erfolgen kann. Damit können die einzelnen Schritte als Microservices abgebildet werden.

Die Visulaisierung der Daten kann, sofern man keine entsprechenden Systeme oder Knowhow aufweist, ein zeitraubendes Thema sein, daher wird eine erste Visualisierung mit einem bestehenden System vorgeschlagen. Hierzu wird ein IoT-Dashboard genutzt, welches die messadaten entgegennimmt.

Werden verschiedene Messwerte (auch von unterschiedlichen Raspberrys) erfasst, ist es wichtig, dass die Daten unterschiedlich benannte und übergeben werden. Hierzu wird vorgeschlagen, die Messwerte nach dem Schema #Name des Raspberry-Systems#.#eindeutiger Name des Messwerts# zu benennen (Beispiel: ecg1.Temperatur1).

Eine Meldung der Messwerte an einen zentralen Service erfordert eine Internet-Verbindung, so dass bei nichtvorhandener Verbindung ggf. vorrangig die Darstellung und Speicherung auf dem lokalen System erforderlich ist. Dennoch sollte das Verfahren zur Übertragung an ein Drittsystem vorgesehen oder sogar schon implementiert werden - zum Beispiel könnte über Argumente, die dem Prgramm/Skript übergeben werden, die Steuerung der Datenweitergabe gehandhabt werden.

In einer späteren Ausbaustufe kann die (zentrale) Datenvisualisierung mit eigenen Mitteln umgesetzt werden, jedoch sollte bis dahin absehbar sein, dass der Kern der Aufgabe, die Erfassung der Messdaten und die Eskalationslogik, funktionieren und zum Zieltermin umgesetzt werden können.

Die Eskaltions-Logik ist wird auf Grund der Komplexitöt gesondert beschrieben (ausstehend).