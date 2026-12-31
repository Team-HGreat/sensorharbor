# HGreat's SensorHarbor (Beta)

> **Beta:** SensorHarbor ist neu. Melde Fehler gern über die Issues.

**Temperaturen, Lüfter, Takt, Leistung und FPS auf frei gestaltbaren Panels.**
Für das App-Fenster, ein kleines Display im Gehäuse, den zweiten Bildschirm oder dein Handy und Tablet im Heimnetz.

*Hardware sensor panels for Windows: temperatures, fans, clocks, power and FPS on panels you design yourself. Interface in English, German, Spanish, French and Italian.*

## Funktionen

- **Baukasten:** Werte, Rundinstrumente, Balken, Verläufe, Lüfter, Symbole und eigene Bilder frei anordnen, mit Rückgängig, Speichern und Verwerfen
- **Panel-Werft:** Messwerte, Farben und Hintergrund wählen, jede Kachel einzeln anpassen, fertig
- **Ampelfarben** mit eigenen Grenzen, 16 fertige Elemente und automatisch erkannte Gerätenamen
- **12 Vorlagen**, darunter vier mit besonders vielen Werten. Beim Anlegen siehst du eine Vorschau und für welche Auflösungen die Vorlage geeignet ist
- **Dein PC:** alle wichtigen Werte im Bild deines Rechners, auch wie viel SensorHarbor selbst verbraucht
- **Mehrere Bildschirme:** je Panel ein Bildschirm, Start mit Windows
- **Handy und Tablet:** Panels im Browser, nur im Heimnetz und nur mit Schlüssel (anfangs aus)
- **Wetter:** Werte deiner eigenen Wetterstation über Home Assistant oder für einen Ort von Open-Meteo.com, frei wählbar
- **Server:** Auslastung, Temperatur, Festplatten und Container deines eigenen Servers
- **Andere Apps und Geräte:** 3D-Drucker mit Moonraker, QNAP-NAS, ungelesene Mails (IMAP), Nutzung von Claude Code und eigene Widgets für jede Adresse, die JSON liefert. Alles nur lesend
- **Animierter Hafen** als Kachel oder Hintergrund. Er hält beim Spielen an, auf Handy und Tablet steht er
- **Matrix-Animation** als Kachel oder Hintergrund
- **Warnungen**, Verlauf über 10 Minuten, einstellbare Aktualisierung und weiche Übergänge
- **Fünf Sprachen:** Deutsch, Englisch, Spanisch, Französisch und Italienisch
- **Harbor-Familie:** zeigt und steuert Musik aus TuneHarbor, zeigt Werte aus HealthHarbor

## Installation

**Windows 10/11 (64-bit):** `SensorHarbor-Setup-x.y.z.exe` aus dem [neuesten Release](https://github.com/Team-HGreat/sensorharbor/releases/latest). Neue Versionen lädt die App selbst, installiert wird auf Knopfdruck.

Das Setup ist nicht signiert. Windows SmartScreen kann deshalb warnen: „Weitere Informationen“, dann „Trotzdem ausführen“.

**Eigener Server (freiwillig, Linux mit Docker):** `SensorHarbor-Server-x.y.z.zip` aus dem Release auf dem Server entpacken und im Ordner `docker compose up -d` ausführen. Der Schlüssel steht danach in `docker logs sensorharbor-server`. Adresse und Schlüssel trägst du in SensorHarbor unter Einstellungen ein. Festplatten und die Containerliste schaltest du in `compose.yaml` frei. Nutze den Container nur im Heimnetz.

## Gut zu wissen

- **Sensor-Treiber:** Für CPU-Temperatur, Lüfter und Spannungen braucht es den Treiber [PawnIO](https://pawnio.eu). Er liegt nicht bei. SensorHarbor lädt ihn erst, wenn du in den Einstellungen darauf klickst, direkt vom Hersteller.
- **Adminrechte:** Nur der kleine Sensor-Helfer läuft mit Adminrechten. Er liest nur und nimmt keine Befehle an.
- **Datenschutz:** SensorHarbor sammelt und verschickt keine Daten über dich oder deinen PC. Ins Internet geht die App nur für die Suche nach Updates und auf Knopfdruck für den Sensor-Treiber, beides bei GitHub, und bei eingeschaltetem Wetter zu Open-Meteo.com. Open-Meteo bekommt dabei den gesuchten Ort und seine Lage, bei einer eigenen Station nur auf Wunsch und auf etwa einen Kilometer gerundet. Richtest du Mail ein, fragt die App deinen Mailserver ab, eigene Widgets nur die Adressen, die du selbst einträgst. Kennwörter und Schlüssel bleiben verschlüsselt auf deinem PC. GitHub und Open-Meteo sehen wie bei jedem Abruf deine IP-Adresse.
- Welche Werte es gibt, hängt von deiner Hardware ab. Lüfter ordnest du bei manchen Mainboards einmal selbst zu.
- Alle Angaben ohne Gewähr. SensorHarbor zeigt nur an und regelt weder Lüfter noch Spannungen.

## Lizenzen

Gemessen wird mit [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) (MPL-2.0, enthält [PawnIO.Modules](https://github.com/namazso/PawnIO.Modules), LGPL-2.1) und [PresentMon](https://github.com/GameTechDev/PresentMon) (MIT). Alle Lizenztexte stehen in `LIZENZEN.txt` im Programmordner unter `resources`. Der Quelltext von PawnIO.Modules liegt jedem Release bei.

Wetterdaten: [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0), Ortssuche: GeoNames (CC BY 4.0).

Produktnamen wie Creality, QNAP, Gmail und Claude gehören ihren jeweiligen Inhabern. SensorHarbor steht mit ihnen in keiner Verbindung.

---

Ein Hafen, viele Werkzeuge. **[Mehr aus der Harbor-Familie →](https://harbor.team-hgreat.com.de/)**

© 2026 Team HGreat
