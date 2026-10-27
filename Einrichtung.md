🇩🇪 Deutsch | [[🇬🇧 English|Setup-EN]]

# Einrichtung

## Erster Start mit WLAN

1. Nach dem Flashen öffnet die Uhr das WLAN `Connect_to_Wordclock`. Mit Smartphone oder Laptop verbinden.
2. Das Einrichtungsportal (Captive Portal) öffnet sich von selbst. Falls nicht, `http://192.168.4.1` aufrufen.
3. Das Heim-WLAN wählen und das Passwort eintragen.
4. Die Uhr startet neu, verbindet sich und zeigt ihre IP-Adresse als Laufschrift an.
5. Die Weboberfläche unter dieser IP-Adresse öffnen, oder über mDNS unter `http://ESPWordclock.local` (bzw. `http://<Hostname>.local`).

SSID und Passwort des Portals lassen sich in [[Konfiguration]] ändern (`CP_SSID`, `CP_PROTECTED`, `CP_PASSWORD`).

## Offline einstellen über das Einrichtungsportal

Die Uhr lässt sich ganz ohne Heimnetz in Betrieb nehmen und grundlegend einstellen, nur mit dem Smartphone:

1. Mit dem WLAN `Connect_to_Wordclock` verbinden. Sobald eine Seite des Portals offen ist, übernimmt die Uhr die Uhrzeit des Smartphones und stellt eine vorhandene RTC gleich mit.
2. Im Portal **Clock** öffnen. Dort lassen sich einstellen:
   - Vordergrundfarbe
   - Uhrvariante (Frontlayout)
   - die sechs Layout-Schalter
   - Bauart der Matrix
   - die Uhrzeit von Hand, falls die automatische Übernahme nicht klappt
3. Mit **Save settings** speichern. Eine geänderte Matrixgröße gilt erst nach einem Neustart.
4. **Continue without WiFi** verlässt das Portal. Erst jetzt zeigt die Uhr Farbe und Uhrzeit an, solange das Portal offen ist, steht die Anzeige.

### Betrieb ohne WLAN

| | Ohne RTC | Mit RTC |
| :--- | :--- | :--- |
| Portal | bleibt offen, bis es über „Continue without WiFi“ verlassen wird | schließt sich nach 120 s ohne Bedienung von selbst |
| Uhrzeit | vom Smartphone | aus der RTC |
| Nach Stromausfall | Uhrzeit verloren, über das Portal neu übernehmen | läuft weiter |

Ist kein WLAN erreichbar, versucht die Uhr etwa 20 Sekunden lang zu verbinden und öffnet dann das Portal. Mit RTC dauert der Start ohne WLAN also bis zu etwa 20 s + 120 s.

Zum Anschluss einer RTC siehe [[Hardware|Hardware#rtc-echtzeituhr]].

## Portal erneut öffnen

- **Automatisch:** beim ersten Start und immer dann, wenn das gespeicherte WLAN nicht erreichbar ist.
- **Bei bestehender WLAN-Verbindung:** die Uhr **dreimal hintereinander** kurz vom Strom trennen, jeweils bevor sie fertig gestartet ist (innerhalb weniger Sekunden). Beim dritten Start öffnet sich das Portal, die WLAN-Daten bleiben erhalten.
- **Aus der Weboberfläche:** unter **Einstellungen → Wi-Fi / WLAN** die Neukonfiguration starten.

> **Achtung:** Beim **sechsten** Start in Folge setzt die Uhr alle Einstellungen auf Werkseinstellungen zurück, die WLAN-Daten bleiben erhalten. Die Zählung beginnt neu, sobald die Uhr einmal vollständig gestartet ist.

## WLAN ändern oder abschalten

Unter **Einstellungen → Wi-Fi / WLAN** in der Weboberfläche lässt sich die WLAN-Einrichtung neu starten oder das WLAN bis zum nächsten Neustart abschalten.

## Neustart und Werkseinstellungen

Unter **Einstellungen → Neu starten / Zurücksetzen** startet die Uhr neu oder setzt alle Einstellungen auf Standardwerte zurück. Nach Änderungen an Matrixgröße, Bauart oder Hardware-Pins weist die Weboberfläche auf einen nötigen Neustart hin.

Weiter: [[Weboberfläche|Weboberflaeche]]
