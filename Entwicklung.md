🇩🇪 Deutsch | [[🇬🇧 English|Development-EN]]

# Entwicklung

Pull Requests für neue Sprachen, Frontlayouts oder Fehlerkorrekturen sind willkommen.

## Projektaufbau

| Ordner | Inhalt |
| :--- | :--- |
| `src/`, `include/` | Firmware. `src/WordClock.cpp` ist der Einstieg |
| `include/WordClockTypes/` | ein Header pro Frontlayout |
| `include/Render/` | Farb- und Übergangsstufen der Anzeige |
| `webpage/` | Weboberfläche (HTML, CSS, JavaScript, Sprachdateien), wird beim Build per Grunt verkleinert und in die Firmware eingebettet |
| `test/` | Host-Tests ohne PlatformIO |
| `svg/`, `3D_Model/` | Vorlagen für Fronten und Gehäuse |
| `docs/` | Anleitung als LaTeX/PDF |

## Bauen und testen

```sh
npm ci                 # einmalig, für den Build der Weboberfläche
pio run                # alle drei Umgebungen, wie die CI
pio run -e ESP8266     # nur eine Umgebung
bash test/run.sh       # Host-Tests mit Address- und UB-Sanitizer
```

## Code-Formatierung

Das Projekt nutzt `clang-format` mit der Konfiguration in `.clang-format`. Die CI prüft mit **clang-format 11**, neuere Versionen formatieren an einzelnen Stellen anders.

```sh
clang-format -i $(git ls-files '*.h' '*.hpp' '*.cpp' '*.ino')
```

## CI

| Workflow | Prüft |
| :--- | :--- |
| PlatformIO CI | Build für ESP8266, ESP32 und ESP32-C3 |
| Run clang-format Linter | Formatierung |
| Nightly Firmware | Täglicher Build mit Firmware-Artefakten |

Alle drei müssen grün sein, bevor ein PR gemergt wird.

## Neues Frontlayout

1. Die Layout-Datei als `.hpp` nach `include/WordClockTypes/` legen. Der Build bindet alle Dateien dort automatisch über `include/ClockType.gen.h` ein. Am Ende der Datei steht die Instanz, z. B. `De10x11Alternative_t _de10x11Alternative;`.
2. Das Layout in `CLOCK_TYPES_LIST` in `include/WordClockState.h` eintragen:
   ```c
   X(Ger10x11Alternative, 13, _de10x11Alternative, "de-10-11-alt")
   ```
   Die Parameter sind Name der Aufzählung, eine **eindeutige ID** (nächste freie Nummer), Name der Instanz und i18n-Schlüssel. Die Liste ist nach Sprachen gruppiert.
3. Den Anzeigenamen unter dem i18n-Schlüssel in `webpage/language/*.js` im Abschnitt `view.front` ergänzen. Die Auswahlliste der Weboberfläche wird automatisch erzeugt.
4. Mit `python3 svg/createFrontSVG.py <Name>` die Frontplatte erzeugen, siehe [[Frontlayouts|Frontlayouts#vorlagen-neu-erzeugen]].
5. Optional eine auskommentierte `DEFAULT_LAYOUT`-Zeile in `include/Config.h` ergänzen und die Sprache in [[Frontlayouts]] eintragen.

## Releases

Ein Release enthält pro Chip eine `.bin` (`ESP8266_V<Version>.bin`, `ESP32_…`, `ESP32C3_…`) und `SHA256SUMS`. Die Änderungen stehen in `CHANGELOG.md`, der Release-Text ist der Abschnitt der jeweiligen Version.
