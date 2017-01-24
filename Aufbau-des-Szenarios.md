Im Rahmen des Projektaufbaus werden einer oder mehrere Raspberrys zur Entwicklung genutzt. Damit eine zentrale Erfassung, sowie Logikverarbeitung für die Eskalationsprozesse, genutzt kann, ist eine Zentralisierung erforderlich. Im Rahmen des Contest steht vorrangig die "neue Technologie" im Fokus.

Für die Umsetzung sind folgende Aspekte angedacht:

1. Die Sensoren ermitteln durch selbstentwickelte Programme die Messwerte der Sensoren.
Die ermittelten Messwerte werden in einem ersten Schritt an der Konsole ausgegeben oder in einer lokalen Datenablage vorgehalten. Da die Daten später mit anderen Sensordaten (ggf. auch anderen Rasperrys) zusammengeführt werden können, ist eine properitäre Datenablage zu vermeiden.

2. Eine Meldung an einen zentralen Service (z.B. per REST über JSON) ist zu bevorzugen, da so eine Entkopplung der Datenerhebung und -verarbeitunf und - haltung erfolgen kann. Damit können die einzelnen Schritte als Microservices abgebildet werden.

3. Die Visulaisierung der Daten kann, sofern man keine entsprechenden Systeme oder Knowhow aufweist, ein zeitraubendes Thema sein, daher wird eine erste Visualisierung mit einem bestehenden System vorgeschlagen. Hierzu wird ein IoT-Dashboard genutzt, welches die messadaten entgegennimmt.

4. Werden verschiedene Messwerte (auch von unterschiedlichen Raspberrys) erfasst, ist es wichtig, dass die Daten unterschiedlich benannte und übergeben werden. Hierzu wird vorgeschlagen, die Messwerte nach dem Schema #Name des Raspberry-Systems#.#eindeutiger Name des Messwerts# zu benennen (Beispiel: ecg1.Temperatur1).

5. Eine Meldung der Messwerte an einen zentralen Service erfordert eine Internet-Verbindung, so dass bei nichtvorhandener Verbindung ggf. vorrangig die Darstellung und Speicherung auf dem lokalen System erforderlich ist. Dennoch sollte das Verfahren zur Übertragung an ein Drittsystem vorgesehen oder sogar schon implementiert werden - zum Beispiel könnte über Argumente, die dem Prgramm/Skript übergeben werden, die Steuerung der Datenweitergabe gehandhabt werden.

6. In einer späteren Ausbaustufe kann die (zentrale) Datenvisualisierung mit eigenen Mitteln umgesetzt werden, jedoch sollte bis dahin absehbar sein, dass der Kern der Aufgabe, die Erfassung der Messdaten und die Eskalationslogik, funktionieren und zum Zieltermin umgesetzt werden können.

7. Die Eskaltions-Logik ist wird auf Grund der Komplexitöt gesondert beschrieben (ausstehend).