Um eine deutlichere Unterscheidung und auch Skripte so dynamisch zu gestalten, dass die Sensoren-Daten per Variablen konfliktfrei melden können, können beispielsweise die Systemnamen (Hostname) zur Erzeugung der Metriken genutzt werden.

In Bash-Shellskript kann hierzu der Hostname genutzt werden. In Bash kann ergänzend hierzu auch die Seriennummer genutzt werden.

Beispiel Bash:
MYHOSTNAME=``hostname``
MYSERIAL=``cat /proc/cpuinfo | grep Serial | cut -d ' ' -f 2``

---
Name:     System  (Serial)

René:     ECG1    (000000004871fae9)
