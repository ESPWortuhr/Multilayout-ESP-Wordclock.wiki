[[🇩🇪 Deutsch|Fehlersuche]] | 🇬🇧 English

# Troubleshooting

| Problem | Cause and solution |
| :--- | :--- |
| Board is not detected by the computer | Install the driver for CH340 or CP210x. Use a data cable, not a charge-only cable |
| Upload on Linux fails with “Permission denied” | Add your user to the `dialout` group and log in again |
| No Wi-Fi network `Connect_to_Wordclock` visible | If Wi-Fi credentials are saved and the network is reachable, no portal starts. Open the clock via its IP or open the portal by disconnecting power three times, see [[Setup|Setup-EN#reopen-the-portal]] |
| Web interface not reachable | Device and clock must be on the same network. Use the IP shown at startup or `http://<hostname>.local`. For updates, append port `:81` |
| Web interface shows “Disconnected” (“Getrennt” in German) | The page cannot reach the clock via WebSocket. Reload the page, check Wi-Fi. With `WEB_PROTECTED`, enter the credentials |
| Web interface asks for username and password | `WEB_PROTECTED` is active, log in with `WEB_USER` / `WEB_PASSWORD` |
| LEDs stay dark | Check 5 V and GND at strip and ESP, data direction (DIN, not DOUT), LED pin in the hardware pins. With long cables or without level shifting see [[Hardware|Hardware-EN#level-shifting]] |
| First LED flickers or wrong colours on the strip | Typical level problem, use a level shifter or the diode trick |
| Wrong colours (e.g. red instead of green) | Set **Settings → LED Type** to the colour order of the strip |
| Wrong letters light up | Check front layout, build type, mirroring, meander and extra LED per row under **Display → Front**. Restart after changing the matrix size |
| ESP no longer starts since buttons were connected | A button is on a boot pin and pulls it LOW at startup, choose a different GPIO, see [[Hardware|Hardware-EN#suitable-pins]] |
| Wrong time | Check time server, timezone and internet access. Without Wi-Fi, an RTC or the time via the portal is needed |
| Time off by exactly one hour | Check the timezone (`CET-1CEST,M3.5.0,M10.5.0/3` for Germany). ESP8266 with 5.0.0-rc.4: update to 5.0.0 |
| Time gone after a power failure | Normal without an RTC. Install an RTC or take over the time again via the portal |
| I2C scan finds nothing | SDA/SCL swapped, wrong GPIO numbers or missing supply to the module |
| Automatic brightness does not react | Sensor connected? The BH1750 appears in the I2C scan. In the web interface, look at sensor source and ambient light |
| Brightness from Home Assistant has no effect | With automatic brightness active, brightness commands via MQTT are ignored |
| MQTT does not connect | Read the status under **Smart Home**: server not found, not reachable, wrong credentials, not authorised or invalid client ID |
| Clock does not appear in Home Assistant | Is MQTT discovery active in Home Assistant? Press **Send HA Discovery** in the web interface |
| After switching on from Apple Home the colour is white | Apple Home sends the colour stored there when switching on, see [[MQTT and Home Assistant|MQTT-and-Home-Assistant-EN#commands]] |
| All settings gone after an update | Intended when switching from 4.x to 5.x (new storage format). Disconnecting power six times in a row also resets |

## Serial output

The firmware prints diagnostic messages at 115200 baud:

```sh
pio device monitor -b 115200
```

`WIFI_VERBOSE` and `WEATHER_VERBOSE` in [[Configuration|Configuration-EN#startup-and-diagnostics]] enable more output. Crashes can be resolved with the `.elf` from the nightly builds.

If none of this helps, please open an [issue](https://github.com/ESPWortuhr/Multilayout-ESP-Wordclock/issues) with version, chip, layout and the serial output.
