Die Erfassung der Metriken erfolgt per JSON anhand definierter Kennzeichnungen.

Für die systemnahen Metriken erfolgt die Erfassung im Format

Systemname (Hostname).Seriennummer.Bezeichnung Metrik

Die Erfassung erfolgt durch das Bash-Skript system.sh, welches diese ersten beiden Kennzeichnungen automatisch ermittelt und setzt. Damit ist sichergestellt, dass selbst bei identischen Hostnamen eine getrennte Erfassung der Metriken erfolgt.

Der Hostname ist dabei der menschlich lesbare Name, um eine Suche nach der Metrik zu ermöglichen. Sollte der Hostname auf mehreren Systemen verwendet werden, werden die Messwerte zumindest durch die eindeutige Seriennummer auseinander gehalten.

Die Bezeichnung der Metrik ergib sich aus folgender Übersicht, die die bereits reservierten Bezeichnungen berücksichtig. **Hinweis:** Sollte eine neue Metrik erforderlich sein, ist diese hier von dem Autor zu erfassen, so dass keine Metriken redundant oder missverständlich genutzt werden.

(SYSTEM.SERIAL meint hierbei Hostname.Seriennummer des jeweiligen Systems)

Metrik: **SYSTEM.SERIAL.cpu**

System: alle

Sensor: CPU-Auslastung

Wertebereich: 0 - 100%

---

Metrik: **SYSTEM.SERIAL.sdcard_free**

System: alle

Sensor: freier Speicher SD-Karte

Wertebereich: 32GB - 0 GB

---

Metrik: **SYSTEM.SERIAL.mem_free**

System: alle

Sensor: freier Speicher RAM

Wertebereich: 1000MB - 0MB

---

Metrik: **SYSTEM.SERIAL.eth0.in**

System: alle

Sensor: LAN IO Eingang

Wertebereich: xxx KB

---

Metrik: **SYSTEM.SERIAL.eth0.out**

System: alle

Sensor: LAN IO Ausgang

Wertebereich: xxx KB

---

Metrik: **SYSTEM.SERIAL.wlan0.in**

System: alle

Sensor: WLAN0 IO Eingang

Wertebereich: xxx KB

---

Metrik: **SYSTEM.SERIAL.wlan0.out**

System: alle

Sensor: WLAN0 IO Ausgang

Wertebereich: xxx KB

---

Metrik: **SYSTEM.SERIAL.voltage**

System: alle

Sensor: anliegende Spannung des Systems

Wertebereich: 0 - 1.8

---

Metrik: **ECG1.temperatur**

System: ECG1

Sensor: Termperatur

Wertebereich: -30 - +80

---

Metrik: **ECG1.pressuremat**

System: ECG1

Sensor: Trittmatte

Wertebereich: 0/1

---

Metrik: **ECG.SNO2**

System: ECG1

Sensor: Gas

Wertebereich: 0 - 255

---

Metrik: **ECG1.bluetooth**

System: ECG1

Sensor: Bluetooth Mac-Adresse

Wertebereich: 0/1

---

