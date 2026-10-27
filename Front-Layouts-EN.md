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

The folder [`svg`](https://github.com/ESPWortuhr/Multilayout-ESP-Wordclock/tree/main/svg) has a front plate for every layout, each in two versions:

- `SVG_withStandardFontEditable`: letters as editable text (Helvetica)
- `SVG_withStancilFontNonEditable`: letters in DIN Next Stencil as paths, ready for a laser cutter or plotter. A stencil font keeps the inner parts of letters such as A, O or R. Bengali has the editable version only

The letter centres sit exactly at the LED spacing in both directions. The minute LEDs are drawn as dots.

| Size | LED strip | Spacing | Layouts |
| :--- | :--- | :--- | :--- |
| 250 × 250 mm | 60 LEDs/m | 16.67 mm | all 10 × 10, 10 × 11 and 11 × 11 layouts |
| 300 × 300 mm | 60 LEDs/m | 16.67 mm | all 8 × 8, 9 × 8, 10 × 10, 10 × 11, 11 × 11, 11 × 12 and 13 × 13 layouts |
| 400 × 400 mm | 74 LEDs/m, every second LED used (21 LEDs per row) | 27.03 mm, rows 30 mm | all 10 × 10, 10 × 11 and 11 × 11 layouts, minute LEDs as a strip at the bottom centre |
| 500 × 500 mm | 30 LEDs/m | 33.33 mm | all 10 × 10, 10 × 11 and 11 × 11 layouts |
| 400 × 400 mm | 60 LEDs/m | 16.67 mm | 16 × 18 |
| 400 × 300 mm | 60 LEDs/m | 16.67 mm | 16 × 8 |
| 300 × 500 mm | 60 LEDs/m | 16.67 mm | 22 × 11 weather |

The 10 × 11 and 11 × 11 layouts are therefore available in all four sizes. For 40 × 40 cm, choose the build type "Every second LED corresponds to one letter" and under **Minutes** "Normal (7 LEDs)" in the web interface: the minute LEDs sit there as a 7-LED strip centred below the last row, every second one lights up.

Build templates for foam grids, back plates and frames are next to them.

### Layers

Every file is split into layers named after the laser operation. All layers show the front view and line up with each other. To work from the back, flip the sheet horizontally.

| Layer | Content | When opened |
| :--- | :--- | :--- |
| Background (do not laser) | background area | visible |
| Minutes (engrave) | minute dots | visible |
| Letters (engrave) | letters | visible |
| Spacing Foam (cut) | one cell per LED for the light grid | hidden |
| Instruction (mark) | LED strips with every LED position and the minute LEDs (green) | hidden |
| Instruction (cut) | outline, cable slots between the rows, channels between the minute LEDs, continuous channel at the side, hole for the data feed (red) | hidden |
| Direction (mark if needed) | data path from DIN to the numbered minute LEDs, solder bridges for GND (blue) and +5V (orange) | hidden |

Seen from the front, the strip starts at the top right and runs in a zigzag. With 10 rows it ends at the bottom right, and the minute LEDs follow bottom right, bottom left, top left, top right. The 40 × 40 fronts follow the build guide with areas for the ESP and power supply and the minute strip at the bottom centre. 16 × 8 has no minute LEDs and therefore no build layers.

### Regenerating the templates

`svg/createFrontSVG.py` reads the letters from the "Layout Front" comment block of the layout files in `include/WordClockTypes/` and generates the fronts:

```sh
python3 svg/createFrontSVG.py              # all layouts, existing files are kept
python3 svg/createFrontSVG.py Ger13x13     # selected layouts only
python3 svg/createFrontSVG.py --force      # overwrite existing files
```

The stencil version needs Inkscape and the DIN Next Stencil font.

Adding a new layout: see [[Development|Development-EN#new-front-layout]].
