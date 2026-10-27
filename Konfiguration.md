🇩🇪 Deutsch | [[🇬🇧 English|Configuration-EN]]

# Konfiguration

Die Standardwerte der Firmware stehen in [`include/Config.h`](https://github.com/ESPWortuhr/Multilayout-ESP-Wordclock/blob/main/include/Config.h). Sie gelten beim ersten Start und nach einem Zurücksetzen. Fast alles lässt sich danach in der [[Weboberfläche|Weboberflaeche]] ändern, eine Änderung in `Config.h` braucht einen eigenen Build (siehe [[Installation]]).

## Hardware und Pins

| Einstellung | Bedeutung | Standard |
| :--- | :--- | :--- |
| `LED_PIN` | GPIO für die LED-Daten | `3` (RX) |
| `POWER_BUTTON_PIN`, `MODE_BUTTON_PIN`, `SPEED_BUTTON_PIN` | GPIO der Taster, `255` = aus | `255` |
| `SDA_PIN_ESP8266` / `SCL_PIN_ESP8266` | I2C auf dem ESP8266 | `D2` / `D1` |
| `SDA_PIN_ESP32` / `SCL_PIN_ESP32` | I2C auf dem ESP32, `255` = aus | `255` |
| `SDA_PIN_ESP32C3` / `SCL_PIN_ESP32C3` | I2C auf dem ESP32-C3, `255` = aus | `255` |
| `RTC_Type` | `RTC_DS3231`, `RTC_DS1307` oder `RTC_PCF8523` | `RTC_DS3231` |

## Front und LEDs

| Einstellung | Bedeutung | Standard |
| :--- | :--- | :--- |
| `DEFAULT_LAYOUT` | Frontlayout und damit Sprache, alle Werte stehen auskommentiert in `Config.h` | `Ger10x11Alternative` |
| `DEFAULT_LEDTYPE` | Farbreihenfolge: `Brg`, `Grb`, `Rgb`, `Rbg`, `Bgr` oder `Grbw` (SK6812) | `Grb` |
| `WHITE_LEDTYPE` | Weiß-LED bei RGBW: `WarmWhite`, `NeutralWhite`, `ColdWhite` | `NeutralWhite` |
| `DEFAULT_HUE` | Farbton beim ersten Start (0–360) | `120` (Grün) |
| `DEFAULT_BRIGHTNESS` | Helligkeit beim ersten Start in % | `100` |
| `DEFAULT_BUILDTYPE` | Bauart: `Normal`, `DoubleResM1`, `DoubleRes`, `TrippleRes`, `QuadRes` | `Normal` |
| `MINUTE_…` | Minutenanzeige: `MINUTE_Off`, `MINUTE_LED4x`, `MINUTE_LED7x` | `MINUTE_LED4x` |
| `IT_IS_…` | „Es ist“: `Off`, `Permanent`, `Quarterly`, `HalfHourly`, `Hourly` | `IT_IS_Permanent` |

## Verlegung der Matrix

| Einstellung | Bedeutung | Standard |
| :--- | :--- | :--- |
| `REVERSE_MINUTE_DIR` | Laufrichtung der Minuten-LEDs umkehren | `false` |
| `MIRROR_FRONT_VERTICAL` | Anzeige vertikal spiegeln | `false` |
| `MIRROR_FRONT_HORIZONTAL` | Anzeige horizontal spiegeln | `false` |
| `FLIP_HORIZONTAL_VERTICAL` | X- und Y-Achse tauschen | `false` |
| `EXTRA_LED_PER_ROW` | eine blinde LED pro Zeile | `false` |
| `MEANDER_ROWS` | Streifen im Zick-Zack verklebt | `true` |

## Helligkeit

Für die automatische Helligkeit wird ein LDR oder ein BH1750 genutzt. Ist ein BH1750 am I2C-Bus vorhanden, hat er Vorrang. Für den LDR beschreiben drei Werte den Spannungsteiler (empfohlen: LDR Typ 5528, 10 kΩ):

| Einstellung | Bedeutung | Standard |
| :--- | :--- | :--- |
| `AUTOBRIGHT_LDR_RESBRIGHT` | Widerstand des LDR bei Helligkeit (10 lx) in kΩ | `15` |
| `AUTOBRIGHT_LDR_RESDARK` | Widerstand des LDR bei Dunkelheit (0 lx) in kΩ | `1000` |
| `AUTOBRIGHT_LDR_RESDIVIDER` | Festwiderstand im Spannungsteiler in kΩ | `10` |

## WLAN und Portal

| Einstellung | Bedeutung | Standard |
| :--- | :--- | :--- |
| `MANUAL_WIFI_SETTINGS` | WLAN-Daten fest einkompilieren statt über das Portal | `false` |
| `WIFI_SSID`, `WIFI_PASSWORD` | WLAN-Daten, nur mit `MANUAL_WIFI_SETTINGS` | – |
| `CP_PROTECTED` | Einrichtungsportal mit Passwort | `false` |
| `CP_SSID`, `CP_PASSWORD` | Name und Passwort des Portals | `Connect_to_Wordclock` |

## Zugriffsschutz

| Einstellung | Bedeutung | Standard |
| :--- | :--- | :--- |
| `WEB_PROTECTED` | Benutzername und Passwort für die Steuerung (WebSocket) und die Update-Seite auf Port 81 | `false` |
| `WEB_USER`, `WEB_PASSWORD` | Zugangsdaten | `admin` / `CHANGE_THIS_PASSWORD` |

Das Standardpasswort unbedingt ändern, wenn der Schutz aktiviert wird.

## MQTT

`MQTT_SERVER`, `MQTT_PORT`, `MQTT_CLIENT_ID`, `MQTT_USER`, `MQTT_PASSWORD` und `MQTT_TOPIC` sind auskommentiert. Wer sie setzt, hat die MQTT-Zugangsdaten schon beim ersten Start. Sonst werden sie in der Weboberfläche unter **Smart Home** eingetragen.

## Start und Diagnose

| Einstellung | Bedeutung | Standard |
| :--- | :--- | :--- |
| `BOOT_SHOWIP` | IP-Adresse beim Start anzeigen | `true` |
| `BOOT_LEDSWEEP` | alle LEDs beim Start einmal durchlaufen lassen | `false` |
| `GENERAL_VERBOSE`, `WIFI_VERBOSE`, `WEATHER_VERBOSE` | Ausgaben auf der seriellen Schnittstelle (115200 Baud) | `true`, `false`, `false` |
| `SERNR` | Version des Speicherformats. Ändert sie sich, werden alle Einstellungen zurückgesetzt | `500` |
