🇩🇪 Deutsch | [[🇬🇧 English|Troubleshooting-EN]]

# Fehlersuche

| Problem | Ursache und Lösung |
| :--- | :--- |
| Board wird am Computer nicht erkannt | Treiber für CH340 oder CP210x installieren. Ein Datenkabel verwenden, kein reines Ladekabel |
| Upload unter Linux scheitert mit „Permission denied“ | Benutzer zur Gruppe `dialout` hinzufügen und neu anmelden |
| Kein WLAN `Connect_to_Wordclock` sichtbar | Sind WLAN-Daten gespeichert und erreichbar, startet kein Portal. Uhr über ihre IP aufrufen oder das Portal per dreifachem Stromtrennen öffnen, siehe [[Einrichtung|Einrichtung#portal-erneut-öffnen]] |
| Weboberfläche nicht erreichbar | Gerät und Uhr müssen im selben Netz sein. Die beim Start angezeigte IP oder `http://<Hostname>.local` verwenden. Für Updates Port `:81` anhängen |
| Weboberfläche zeigt „Getrennt“ / „Disconnected“ | Die Seite erreicht die Uhr nicht per WebSocket. Seite neu laden, WLAN prüfen. Bei `WEB_PROTECTED` die Zugangsdaten eingeben |
| Weboberfläche fragt nach Benutzer und Passwort | `WEB_PROTECTED` ist aktiv, mit `WEB_USER` / `WEB_PASSWORD` anmelden |
| LEDs bleiben dunkel | 5 V und GND an Streifen und ESP prüfen, Datenrichtung (DIN, nicht DOUT), LED-Pin in den Hardware-Pins. Bei langen Leitungen oder ohne Pegelanpassung siehe [[Hardware|Hardware#pegelanpassung]] |
| Erste LED flackert oder falsche Farben auf dem Streifen | Typisches Pegelproblem, Pegelwandler oder Dioden-Trick verwenden |
| Farben falsch (z. B. Rot statt Grün) | **Einstellungen → LED-Typ** auf die Farbreihenfolge des Streifens stellen |
| Falsche Buchstaben leuchten | Frontlayout, Bauart, Spiegelung, Mäander und zusätzliche LED pro Reihe unter **Anzeige → Front** prüfen. Nach Änderung der Matrixgröße neu starten |
| ESP startet nicht mehr, seit Taster angeschlossen sind | Ein Taster liegt auf einem Boot-Pin und zieht ihn beim Start auf LOW, anderen GPIO wählen, siehe [[Hardware|Hardware#geeignete-pins]] |
| Uhrzeit falsch | Zeitserver, Zeitzone und Internetzugang prüfen. Ohne WLAN braucht es eine RTC oder die Uhrzeit über das Portal |
| Uhrzeit genau eine Stunde falsch | Zeitzone prüfen (`CET-1CEST,M3.5.0,M10.5.0/3` für Deutschland). ESP8266 mit 5.0.0-rc.4: auf 5.0.0 aktualisieren |
| Uhrzeit nach Stromausfall weg | Ohne RTC normal. RTC einbauen oder Zeit über das Portal neu übernehmen |
| I2C-Scan findet nichts | SDA/SCL vertauscht, falsche GPIO-Nummern oder fehlende Versorgung des Moduls |
| Automatische Helligkeit reagiert nicht | Sensor angeschlossen? BH1750 erscheint im I2C-Scan. In der Weboberfläche Sensorquelle und Umgebungslicht ansehen |
| Helligkeit aus Home Assistant wirkt nicht | Bei aktiver automatischer Helligkeit werden Helligkeitsbefehle über MQTT ignoriert |
| MQTT verbindet nicht | Den Status unter **Smart Home** lesen: Server nicht gefunden, nicht erreichbar, falsche Zugangsdaten, keine Berechtigung oder ungültige Client-ID |
| Uhr erscheint nicht in Home Assistant | MQTT-Discovery in Home Assistant aktiv? In der Weboberfläche **Sende HA Discovery** drücken |
| Nach dem Einschalten aus Apple Home ist die Farbe weiß | Apple Home sendet beim Einschalten die dort gespeicherte Farbe mit, siehe [[MQTT und Home Assistant|MQTT-und-Home-Assistant#befehle]] |
| Alle Einstellungen weg nach Update | Beim Wechsel von 4.x auf 5.x gewollt (neues Speicherformat). Sechsmaliges Stromtrennen in Folge setzt ebenfalls zurück |

## Serielle Ausgabe

Die Firmware gibt Diagnosemeldungen mit 115200 Baud aus:

```sh
pio device monitor -b 115200
```

Mehr Ausgaben schalten `WIFI_VERBOSE` und `WEATHER_VERBOSE` in [[Konfiguration|Konfiguration#start-und-diagnose]] frei. Abstürze lassen sich mit der `.elf` aus den Nightly-Builds auflösen.

Hilft nichts davon, bitte ein [Issue](https://github.com/ESPWortuhr/Multilayout-ESP-Wordclock/issues) mit Version, Chip, Layout und der seriellen Ausgabe anlegen.
