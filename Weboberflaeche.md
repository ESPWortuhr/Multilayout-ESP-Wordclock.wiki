🇩🇪 Deutsch | [[🇬🇧 English|Web-Interface-EN]]

# Weboberfläche

Die Weboberfläche läuft direkt auf der Uhr. Aufruf über die IP-Adresse der Uhr oder `http://<Hostname>.local`. Sie folgt dem hellen oder dunklen Modus des Systems, zeigt am Desktop eine Seitenleiste und am Smartphone eine Tab-Leiste und ist auf Deutsch, Englisch, Niederländisch, Spanisch, Italienisch, Ungarisch und Russisch verfügbar. Oben rechts stehen Sprachauswahl und Verbindungsstatus.

Alle Änderungen gehen sofort an die Uhr. Änderungen aus Home Assistant oder über die Taster erscheinen sofort in jeder offenen Weboberfläche.

![Weboberfläche hell](https://raw.githubusercontent.com/ESPWortuhr/Multilayout-ESP-Wordclock/main/pics/wortuhr-webpage-light.png)

## Farben

### Farbmodus

| Modus | Wirkung |
| :--- | :--- |
| Monochrom | Alle Wörter in der Vordergrundfarbe |
| Polychrom | Zeilenweiser Verlauf von der Vordergrund- (Hauptfarbe) zur Sekundärfarbe. Die Minuten-LEDs leuchten in der Sekundärfarbe. Gilt auch für Digitaluhr, Laufschrift, Farbe und Symbol |
| Zufällig pro Wort | Jedes Wort bekommt eine eigene zufällige Farbe. Nur in der Wortuhr, andere Modi nutzen die Vordergrundfarbe |

Der Farbmodus wirkt auch während eines Übergangs, Farbänderungen werden übernommen, ohne die Animation neu zu starten.

### Farbe wählen

Unter **Was einfärben?** wird gewählt, welche Farbe das Farbrad gerade ändert: Hauptfarbe bzw. Vordergrund, Sekundärfarbe (nur Polychrom), Hintergrund und Rahmen (nur mit Sekundenrahmen).

- **Farbrad** für Farbton und Sättigung, daneben der Hex-Wert
- **Helligkeit** der gewählten Farbe
- **Farbtemperatur** von warm bis kalt, setzt ein Weiß mit passender Tönung
- **Favoriten**: acht voreingestellte Farben zum schnellen Wechseln

### Helligkeit

| Modus | Einstellung |
| :--- | :--- |
| Manuell | Helligkeit für acht Zeitfenster von 0:00 bis 23:59, jeweils 100 %, 80 %, 60 %, 40 %, 20 % oder Aus. So wird die Uhr nachts dunkler, auch ohne Sensor |
| Automatisch | Regelung über LDR oder BH1750. Einstellbar sind minimale Helligkeit bei Dunkelheit (0–100 %), maximale Helligkeit (10–100 %) und das Umgebungslicht, ab dem die maximale Helligkeit erreicht ist (10–1500 lx). Angezeigt werden Umgebungslicht, Sensorquelle und aktuelle LED-Helligkeit |

Maximale Helligkeiten über 80 % lassen dauerhaft leuchtende LEDs schneller altern.

## Funktionen

### Modus

| Modus | Beschreibung |
| :--- | :--- |
| Wortuhr | Die Uhrzeit in Worten |
| Farbe | Alle LEDs in einer festen Farbe |
| Sekunden | Die Sekunden als große Ziffern |
| Digitaluhr | Stunden und Minuten als Ziffern |
| Laufschrift | Ein frei wählbarer Text läuft über die Matrix. Ein oder zwei Zeichen werden statisch und zentriert angezeigt, ein- oder zweistellige Zahlen wie eine kleine Digitalanzeige |
| Regenbogen | Regenbogen-Zyklus über die ganze Matrix |
| Farbwechsel | Die ganze Matrix wechselt langsam die Farbe |
| Feuer | Flammenanimation von unten nach oben, ohne Uhrzeit |
| Symbol | Herz, Smiley, Note, Schneeflocke, Brief, Glocke, Stop oder Standby |

Darunter erscheinen nur die Regler, die zum Modus passen: Helligkeit, Geschwindigkeit, Lauftext, Symbolauswahl. Für Feuer zusätzlich **Abkühlung** (20–120, Standard 65: höher = niedrigere Flammen) und **Funkenflug** (40–220, Standard 120: höher = unruhigeres Feuer).

### Übergang

Wie die Wortmatrix beim Minutenwechsel animiert wird: Keines, Hoch scrollen, Runter scrollen, Nach links schieben, Nach rechts schieben, Überblenden, Laser, Matrix-Regen, Bälle, Feuerwerk, Schlange oder Zufällig. Die **Dauer** ist kurz, mittel oder lang. **Demo** spielt den gewählten Übergang sofort ab.

### Geburtstage und Silvester

- **Geburtstage:** bis zu fünf Termine im Format `MM-TT`. An diesen Tagen erscheint alle fünf Minuten eine Feuerwerk-Animation. Fronten mit den Wörtern „Happy Birthday“ (z. B. das deutsche Alternativ-Layout) zeigen diese statt der Uhrzeit.
- **Silvester:** Countdown zum Jahreswechsel, danach Feuerwerk.

## Anzeigeoptionen

### Front

- **Wahl der Uhrvariante:** das Frontlayout, siehe [[Frontlayouts]]
- **Bauart:** eine LED pro Buchstabe, jede zweite LED, oder zwei, drei bzw. vier LEDs pro Buchstabe
- **Verlegung:** Minutenzählrichtung umkehren, vertikal oder horizontal spiegeln, Layout drehen, zusätzliche LED pro Reihe, Reihen im Mäander
- **Layout-Schalter:** zusätzliche Wörter oder Varianten, je nach Layout

Änderungen von Matrixgröße und Bauart gelten erst nach einem Neustart.

### Sprache

- **„Es ist“-Anzeige:** Aus, stündlich, halbstündlich, viertelstündlich oder permanent
- **Viertel und Zwanzig:** z. B. „viertel nach neun“ oder „viertel zehn“, „zwanzig nach neun“ oder „zehn vor halb zehn“, „viertel vor zehn“ oder „dreiviertel zehn“. Im Englischen „Quarter to ten“ oder „A quarter to ten“

Es erscheinen nur Varianten, für die die Front die passenden Wörter hat. Die Voreinstellung richtet sich nach der Front und wird bei jedem Frontwechsel neu gesetzt. Bei manchen Sprachen (z. B. Spanisch, Türkisch, Russisch, Bengalisch, Ungarisch) ist die Schreibweise fest.

### Minuten

Aus, 4 LEDs, 7 LEDs oder in Worten, je nachdem, was Front und Verdrahtung hergeben.

### Sekunden

**Anzahl LEDs im Sekundenrahmen** (0–200, 0 = aus). Ist ein Rahmen eingetragen, zeigt er die Sekunden als Punkt, Sektor oder umlaufenden Sektor, und unter **Farben** erscheint die Auswahl **Rahmen**. Anschluss siehe [[Hardware|Hardware#sekundenrahmen]].

### Boot

Was beim Neustart passiert: LEDs kurz aufblitzen lassen, alle LEDs einmal durchlaufen lassen, WLAN-Symbol während der Netzwerksuche, IP-Adresse anzeigen.

## Smart Home

MQTT-Server, Port, Benutzer, Passwort, Client-ID und Topic eintragen und MQTT aktivieren. Der Status zeigt, ob die Verbindung steht oder woran sie scheitert: Server nicht gefunden, nicht erreichbar, falsche Zugangsdaten, keine Berechtigung oder ungültige Client-ID. **Sende HA Discovery** meldet die Uhr bei Home Assistant an. Details: [[MQTT und Home Assistant|MQTT-und-Home-Assistant]].

## Einstellungen

| Bereich | Inhalt |
| :--- | :--- |
| Status | Verbindung zur Uhr trennen oder herstellen |
| LED-Typ | Farbreihenfolge WS2812 (BRG, GRB, RGB, RBG, BGR) oder SK6812 RGBW. Falsche Farben? Hier zuerst prüfen |
| Typ der Weiß-LED | Warmweiß, Neutralweiß oder Kaltweiß bei RGBW |
| Hardware-Pins | LED-Pin, drei Taster, I2C-Pins und I2C-Scan, siehe [[Hardware|Hardware#pins]] |
| Zeitserver | NTP-Server, Standard `pool.ntp.org` |
| Zeitzone | POSIX-Zeitzone, für Deutschland `CET-1CEST,M3.5.0,M10.5.0/3`. Enthält auch die Sommerzeitregeln |
| Uhrzeit manuell einstellen | Für Tests oder den Betrieb ohne WLAN. Mit Zeitserver wird später wieder synchronisiert |
| Hostname | Name im Netzwerk, Standard `ESPWordclock`. Wird ohne Neustart übernommen. Mehrere Uhren brauchen verschiedene Namen |
| Wetter | OpenWeatherMap-API-Schlüssel und City-ID (bis 8 Stellen) für Wetter-Fronten. Veraltete Vorhersagen werden ausgeblendet |
| Wi-Fi / WLAN | WLAN-Einrichtung neu starten oder WLAN bis zum Neustart abschalten |
| Neu starten / Zurücksetzen | Neustart oder alle Einstellungen auf Standard |

## Über

Version der Firmware und Chip, z. B. `5.0.0 ESP8266`.
