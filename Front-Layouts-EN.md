[[🇩🇪 Deutsch|Frontlayouts]] | 🇬🇧 English

# Front layouts

The language of the clock results from the front layout. All layouts are included in every firmware and are switched in the web interface under **Display → Front → Choice of Clock Variant**. The selected layout must match the letter mask you built and the arrangement of the LEDs.

## Languages and layouts

| | Language | Native name | Layouts (rows × columns) |
|---|---|---|---|
| 🇩🇪 | German | Deutsch | 10 × 11 (Standard, Alternative, Clock, Nero, mrrioes), 11 × 11 (Standard, Version 2, panbachi), 13 × 13, 16 × 8, 16 × 18, 22 × 11 Weather, 8 × 8, 8 × 8 Quarter hours |
| 🇩🇪 | Bavarian | Boarisch | 10 × 11 |
| 🇩🇪 | Swabian | Schwäbisch | 10 × 11, 11 × 11 |
| 🇬🇧 | English | English | 10 × 11, 11 × 12, 8 × 8 |
| 🇳🇱 | Dutch | Nederlands | 10 × 11 |
| 🇫🇷 | French | Français | 10 × 11 |
| 🇪🇸 | Spanish | Español | 10 × 11, 8 × 8 Quarter hours |
| 🇮🇹 | Italian | Italiano | 10 × 11 |
| 🇨🇭 | Swiss German | Schwiizerdütsch | 10 × 11, 10 × 11 Version 2, 10 × 11 Züridütsch (Zurich) |
| 🇸🇪 | Swedish | Svenska | 10 × 11 |
| 🇭🇺 | Hungarian | Magyar | 10 × 10 |
| 🇷🇴 | Romanian | Română | 10 × 11 |
| 🇷🇺 | Russian | Русский | 10 × 11 |
| 🇹🇷 | Turkish | Türkçe | 10 × 11 |
| 🇧🇩 | Bengali | বাংলা | 9 × 8 |

The default firmware starts with the German layout `Ger10x11Alternative` (10 rows of 11 LEDs plus 4 minute LEDs, with additional words such as “dreiviertel” and “Happy Birthday”).

## Special layouts

- **22 × 11 Weather:** two 11 × 11 matrices, the second shows the weather forecast from OpenWeatherMap. Enter API key and city ID in the web interface under **Settings → Weather**.
- **16 × 18:** 24-hour display.
- **8 × 8:** compact clocks with 64 LEDs. The quarter-hour variants (German, Spanish) show the time in quarter hours.
- **Seconds frame:** can be retrofitted to all layouts except 16 × 8 and 22 × 11 Weather, see [[Hardware|Hardware-EN#seconds-frame]].

## Build type

How many LEDs illuminate one letter:

| Build type | Use |
| :--- | :--- |
| Each LED corresponds to one letter | Standard, e.g. 60 LEDs/m at 25 × 25 cm |
| Every second LED corresponds to one letter | Dense strip, e.g. 74 LEDs/m at 35 × 35 cm |
| Two, three or four LEDs per letter | Large fronts |

## LED arrangement

If the display does not match the front, these switches under **Display → Front** help:

- Invert Minute Counting Direction
- Mirror Word Clock Vertically or Horizontally
- Flip Horizontally and Vertically Layout
- Add Extra LED per Row (a blind LED at the end of the row)
- Rows placed in meanders (zigzag instead of all rows in the same direction)

The default values for these are in [[Configuration|Configuration-EN]].

## Language variants

Under **Display → Language** you can change the “It is” display and the wording for quarter and twenty, see [[Web interface|Web-Interface-EN#language]].

## Templates

SVG templates for front plates (250 × 250, 300 × 300, 400 × 400, 500 × 300 and 500 × 500 mm, with stencil font or editable standard font) are in the folder [`svg`](https://github.com/ESPWortuhr/Multilayout-ESP-Wordclock/tree/main/svg), generated with `svg/createFrontSVG.py`.

Adding a new layout: see [[Development|Development-EN#new-front-layout]].
