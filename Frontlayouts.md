🇩🇪 Deutsch | [[🇬🇧 English|Front-Layouts-EN]]

# Frontlayouts

Die Sprache der Uhr ergibt sich aus dem Frontlayout. Alle Layouts sind in jeder Firmware enthalten und werden in der Weboberfläche unter **Anzeige → Front → Wahl der Uhrvariante** umgeschaltet. Das eingestellte Layout muss zur gebauten Buchstabenmaske und zur Anordnung der LEDs passen.

## Sprachen und Layouts

| | Sprache | Eigenname | Layouts (Zeilen × Spalten) |
|---|---|---|---|
| 🇩🇪 | Deutsch | Deutsch | 10 × 11 (Standard, Alternativ, Uhr, Nero, mrrioes), 11 × 11 (Standard, Version 2, panbachi), 13 × 13, 16 × 8, 16 × 18, 22 × 11 Wetter, 8 × 8, 8 × 8 Viertelstunden |
| 🇩🇪 | Bayerisch | Boarisch | 10 × 11 |
| 🇩🇪 | Schwäbisch | Schwäbisch | 10 × 11, 11 × 11 |
| 🇬🇧 | Englisch | English | 10 × 11, 11 × 12, 8 × 8 |
| 🇳🇱 | Niederländisch | Nederlands | 10 × 11 |
| 🇫🇷 | Französisch | Français | 10 × 11 |
| 🇪🇸 | Spanisch | Español | 10 × 11, 8 × 8 Viertelstunden |
| 🇮🇹 | Italienisch | Italiano | 10 × 11 |
| 🇨🇭 | Schweizerdeutsch | Schwiizerdütsch | 10 × 11, 10 × 11 Version 2, 10 × 11 Züridütsch (Zürich) |
| 🇸🇪 | Schwedisch | Svenska | 10 × 11 |
| 🇭🇺 | Ungarisch | Magyar | 10 × 10 |
| 🇷🇴 | Rumänisch | Română | 10 × 11 |
| 🇷🇺 | Russisch | Русский | 10 × 11 |
| 🇹🇷 | Türkisch | Türkçe | 10 × 11 |
| 🇧🇩 | Bengalisch | বাংলা | 9 × 8 |

Die Standard-Firmware startet mit dem deutschen Layout `Ger10x11Alternative` (10 Zeilen à 11 LEDs plus 4 Minuten-LEDs, mit zusätzlichen Wörtern wie „dreiviertel“ und „Happy Birthday“).

## Besondere Layouts

- **22 × 11 Wetter:** zwei 11 × 11-Matrizen, die zweite zeigt die Wettervorhersage von OpenWeatherMap. API-Schlüssel und City-ID in der Weboberfläche unter **Einstellungen → Wetter** eintragen.
- **16 × 18:** 24-Stunden-Anzeige.
- **8 × 8:** kompakte Uhren mit 64 LEDs. Die Viertelstunden-Varianten (Deutsch, Spanisch) zeigen die Zeit in Viertelstunden.
- **Sekundenrahmen:** bei allen Layouts außer 16 × 8 und 22 × 11 Wetter nachrüstbar, siehe [[Hardware|Hardware#sekundenrahmen]].

## Bauart

Wie viele LEDs einen Buchstaben ausleuchten:

| Bauart | Verwendung |
| :--- | :--- |
| Jede LED entspricht einem Buchstaben | Standard, z. B. 60 LEDs/m bei 25 × 25 cm |
| Jede zweite LED entspricht einem Buchstaben | Dichter Streifen, z. B. 74 LEDs/m bei 35 × 35 cm |
| Je zwei, drei oder vier LEDs pro Buchstabe | Große Fronten |

## Verlegung der LEDs

Passt die Anzeige nicht zur Front, helfen diese Schalter unter **Anzeige → Front**:

- Minutenzählrichtung invertieren
- vertikal oder horizontal spiegeln
- horizontales und vertikales Layout drehen
- zusätzliche LED pro Reihe (eine blinde LED am Zeilenende)
- Reihen in Mäander angeordnet (Zick-Zack statt alle Zeilen in gleicher Richtung)

Die Standardwerte dafür stehen in [[Konfiguration]].

## Sprachvarianten

Unter **Anzeige → Sprache** lassen sich die „Es ist“-Anzeige und die Schreibweisen für Viertel und Zwanzig umstellen, siehe [[Weboberfläche|Weboberflaeche#sprache]].

## Vorlagen

SVG-Vorlagen für Frontplatten (250 × 250, 300 × 300, 400 × 400, 500 × 300 und 500 × 500 mm, mit Stencil-Schrift oder editierbarer Standardschrift) liegen im Ordner [`svg`](https://github.com/ESPWortuhr/Multilayout-ESP-Wordclock/tree/main/svg), erzeugt mit `svg/createFrontSVG.py`.

Ein neues Layout hinzufügen: siehe [[Entwicklung|Entwicklung#neues-frontlayout]].
