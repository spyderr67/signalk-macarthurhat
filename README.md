# signalk-macarthurhat

Richtet das [MacArthur HAT](https://macarthur-hat-documentation.readthedocs.io/) v1.2 ohne OpenPlotter für Signal K ein.

Du wählst, welche Anschlüsse des HAT du benutzt, und das Skript richtet nur diese ein.

- **Raspberry Pi:** 4 oder 5
- **Signal K:** über den [Universal Installer](https://github.com/dirkwa/signalk-universal-installer), unter [HaLOS](https://github.com/halos-org/halos) oder direkt auf dem Pi installiert

Das Skript ist bisher nur mit nachgestellten Geräten getestet, noch nicht auf einem echten Pi.

## Einrichten

Auf dem Pi als normaler Benutzer ausführen, nicht mit `sudo`:

    bash <(curl -fsSL https://raw.githubusercontent.com/spyderr67/signalk-macarthurhat/main/macarthur-setup.sh)

Das Skript stellt ein paar Fragen und richtet danach alles ein. Pfeiltasten bewegen die Auswahl, die Leertaste kreuzt an, Enter bestätigt.

1. **Einrichten:** Anschlüsse auswählen, auf Wunsch einen WLAN-Hotspot anlegen und die Änderung an der Boot-Konfiguration bestätigen. Vorher wird eine Sicherungskopie angelegt. Das geht auch ohne angeschlossene Geräte. Danach startet der Pi neu.
2. **Prüfen:** Wieder anmelden und `macarthur-hat` eingeben. Diesen Befehl legt das Skript beim Einrichten an, er funktioniert ohne Internet. Er sucht die angeschlossenen Geräte und legt fehlende Verbindungen in Signal K an. Die Geräte müssen dafür Strom haben.

| Befehl | Wirkung |
|---|---|
| `macarthur-hat einrichten` | Auswahl der Anschlüsse ändern |
| `macarthur-hat pruefen` | testen und mit Signal K verbinden |
| `macarthur-hat hotspot` | WLAN-Hotspot einrichten, ein- und ausschalten |
| `macarthur-hat hotspot aendern` | Name, Passwort oder Netzwerkport ändern |
| `macarthur-hat hotspot loeschen` | Hotspot löschen |
| `macarthur-hat entfernen` | alles zurücknehmen |

Nach `entfernen` bleiben Gruppen, installierte Pakete, `cmdline.txt` und die Verbindungen in Signal K unverändert. Zum Aktualisieren den ersten Befehl mit `einrichten` am Ende noch einmal ausführen.

## WLAN-Hotspot

Der Pi kann ein eigenes WLAN aufbauen und gleichzeitig mit einem anderen WLAN verbunden bleiben. Geräte im Hotspot nutzen dessen Internet mit.

- Signal K im Hotspot: `http://10.42.0.1:3000`
- SSH im Hotspot: `ssh <Benutzer>@10.42.0.1`

Der eingebaute WLAN-Chip kann beides nur auf demselben Kanal. Der Dienst `macarthur-hotspot` legt dafür den zweiten Adapter `ap0` an und stellt den Hotspot immer auf den Kanal des anderen WLANs ein. Daraus folgt:

- Wechselt das andere WLAN den Kanal, startet der Hotspot kurz neu.
- Ist das andere WLAN im 5-GHz-Band, läuft auch der Hotspot dort. Auf den Kanälen 52 bis 144 darf der Pi keinen Hotspot aufbauen. Abhilfe: im Router einen Kanal von 36 bis 48 oder 2,4 GHz einstellen.
- Beide WLANs teilen sich die Geschwindigkeit.
- Es gibt [Berichte](https://github.com/raspberrypi/bookworm-feedback/issues/220), dass der Pi 5 in diesem Betrieb nach Stunden oder Tagen das andere WLAN verliert. Zuverlässiger ist ein zweiter WLAN-Adapter am USB-Anschluss. Sind mehrere Adapter da, fragt das Skript, welcher den Hotspot aufbaut.

### Netzwerkport mit zum Hotspot nehmen

Auf Wunsch gehört auch der Netzwerkport des Pi zum Hotspot. Geräte am Kabel, einzeln oder über einen Switch, sind dann im selben Netz wie die Geräte im WLAN und bekommen ihre Adresse vom Pi.

- Der Pi wartet nach dem Einstecken etwa eine Minute. Findet er in dieser Zeit einen Router am Kabel, bleibt der Port außerhalb des Hotspots und der Pi nutzt das Internet des Routers wie gewohnt.
- Hängt dauerhaft ein Router am Kabel, die Frage mit Nein beantworten. Startet er langsamer als der Pi, erkennt der Pi ihn nicht rechtzeitig und verteilt in dessen Netz falsche Adressen.
- Ist der Hotspot aus, arbeitet der Port wieder normal.

Voraussetzung für den Hotspot ist NetworkManager, also Raspberry Pi OS ab Bookworm.

## Was eingerichtet wird

| Nr. | Funktion | Pins | Pi 5 | Pi 4 |
|---|---|---|---|---|
| 1 | AIS (MAIANA) | GPIO14, GPIO15 | `/dev/ttyAMA0` | `/dev/ttyAMA0` |
| 2 | NMEA 0183, Anschluss 1 | GPIO4, GPIO5 | `/dev/ttyAMA2` | `/dev/ttyAMA3` |
| 2 | NMEA 0183, Anschluss 2 | GPIO12, GPIO13 | `/dev/ttyAMA4` | `/dev/ttyAMA5` |
| 3 | NMEA 2000, 250 kbit/s | SPI0 CE1, GPIO25 | `can0` | `can0` |
| 4 | 1-Wire | GPIO19 | `/sys/bus/w1/devices` | `/sys/bus/w1/devices` |
| 5 | I2C-Sensoren | GPIO2, GPIO3 | `/dev/i2c-1` | `/dev/i2c-1` |
| 6 | Seatalk1, nur Empfang | GPIO20 | UDP-Port 10141 | UDP-Port 10141 |
| 7 | Ein/Aus-Schalter | GPIO21, GPIO26 | Dienst `macarthur-schalter` | Dienst `macarthur-schalter` |

Auf dem Pi 4 schaltet Nummer 1 das eingebaute Bluetooth ab, weil es dieselbe Schnittstelle braucht.

### HaLOS

Das Skript erkennt HaLOS von selbst. Der Signal-K-Container hat dort schon Zugriff auf die Geräte und das Netzwerk des Pi. Weil Signal K unter HaLOS eine Anmeldung verlangt, zeigt `pruefen` die Angaben für fehlende Verbindungen an, und du legst sie unter Data Connections selbst an.

### Signal K ohne Universal Installer

Findet das Skript den Container des Universal Installers nicht, richtet es nur die Schnittstellen auf dem Pi ein. Läuft Signal K direkt auf dem Pi, reicht das. Das Skript dann als der Benutzer starten, unter dem Signal K läuft. In einem anderen Container musst du die angezeigten Geräte selbst durchreichen.

Ist in Signal K eine Anmeldung eingerichtet, kann `pruefen` die Verbindungen dort nicht selbst anlegen und zeigt stattdessen die nötigen Angaben. Hat Signal K einen anderen Port als 3000, `SIGNALK_PORT=…` vor den Befehl setzen.

### Ein/Aus-Schalter

Nur sinnvoll, wenn das 12-V-Strommodul des HAT den Pi versorgt. Wird 12V SW abgeschaltet, fährt der Pi nach etwa drei Sekunden herunter, danach nimmt das HAT ihm den Strom. Beim Einschalten startet er wieder.

Der Schalter wird erst überwacht, wenn seit dem Start 12 V an 12V SW anlagen. Am Schreibtisch mit USB-Netzteil bleibt der Pi also an. Netzteil und Strommodul nicht gleichzeitig anschließen.

Vor der ersten Benutzung `pruefen` ausführen. Es kontrolliert, ob das Strommodul bis zum Ende des Herunterfahrens an bleibt.

### Seatalk1

Ein Dienst auf dem Pi (`macarthur-seatalk`) liest die Daten und schickt sie als `$STALK`-Sätze an Signal K. `pruefen` legt dort die passende Verbindung an. Die Seatalk-Verbindung von Signal K selbst funktioniert im Container des Universal Installers nicht, weil ihm die Python-Bibliothek `gpiod` fehlt. Der Dienst braucht `python3-libgpiod` ab Version 2.

## Passende Plugins

- MAIANA: [signalk-maiana](https://github.com/Noetskal/signalk-maiana)
- BME680 und MPU-9250/6500: [signalk-i2c](https://github.com/Noetskal/signalk-i2c)
- 1-Wire: [signalk-1wire-temperature](https://github.com/johansolve/signalk-1wire-temperature)

Lizenz: MIT
