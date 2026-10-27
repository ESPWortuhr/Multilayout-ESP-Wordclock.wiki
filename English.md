[[🇩🇪 Deutsch|Home]] | 🇬🇧 English

# ESP Wordclock Wiki

Welcome to the wiki of the Multilayout-ESP-Wordclock. It covers everything that goes beyond the [readme](https://github.com/ESPWortuhr/Multilayout-ESP-Wordclock#readme): assembly, setup, all functions of the web interface, configuration and smart home integration. The pages describe version **5.0.0**.

## Contents

| Page | Contents |
| :--- | :--- |
| [[Installation|Installation-EN]] | Building the firmware yourself or flashing a pre-built one, updates, nightly builds |
| [[Setup|Setup-EN]] | First start, Wi-Fi, offline setup via the portal, resetting |
| [[Hardware|Hardware-EN]] | Parts, mechanical construction, wiring, level shifting, pins, buttons, RTC and sensors |
| [[Web interface|Web-Interface-EN]] | Colours, modes, transitions, display options and settings in detail |
| [[Front layouts|Front-Layouts-EN]] | Languages, layouts, build types and language variants |
| [[Configuration|Configuration-EN]] | All settings in `include/Config.h` |
| [[MQTT and Home Assistant|MQTT-and-Home-Assistant-EN]] | Topics, commands, auto-discovery, entities |
| [[Troubleshooting|Troubleshooting-EN]] | Common problems and first checks |
| [[Development|Development-EN]] | Contributing, new front layouts, code formatting, CI |

## Features at a glance

- 15 languages and dialects with over 30 front layouts
- Web interface with light and dark mode, on desktop and smartphone, in seven languages
- Colour modes Monochrome, Polychrome (gradient) and Random per word, RGB and RGBW LEDs
- Modes Wordclock, Digital Clock, Scrollingtext, Symbol, Color, Rainbow, Color Change, Fire and Seconds
- Transition animations, birthday and New Year's Eve animations
- Brightness by time of day or automatic via LDR or BH1750
- Offline operation with RTC, setup without a home network via the portal
- Home Assistant via MQTT with auto-discovery
- Weather display via OpenWeatherMap on suitable fronts
- Update over Wi-Fi

Found a mistake or is something missing? Feel free to extend the wiki. Please report firmware bugs as an [issue](https://github.com/ESPWortuhr/Multilayout-ESP-Wordclock/issues).
