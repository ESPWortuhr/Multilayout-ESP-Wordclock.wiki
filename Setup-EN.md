[[🇩🇪 Deutsch|Einrichtung]] | 🇬🇧 English

# Setup

## First start with Wi-Fi

1. After flashing, the clock opens the Wi-Fi network `Connect_to_Wordclock`. Connect to it with a smartphone or laptop.
2. The setup portal (captive portal) opens by itself. If not, open `http://192.168.4.1`.
3. Choose your home Wi-Fi and enter the password.
4. The clock restarts, connects and shows its IP address as scrolling text.
5. Open the web interface at this IP address, or via mDNS at `http://ESPWordclock.local` (or `http://<hostname>.local`).

SSID and password of the portal can be changed in [[Configuration|Configuration-EN]] (`CP_SSID`, `CP_PROTECTED`, `CP_PASSWORD`).

## Offline setup via the setup portal

The clock can be put into operation and set up in the basics entirely without a home network, using just a smartphone:

1. Connect to the Wi-Fi network `Connect_to_Wordclock`. As soon as a page of the portal is open, the clock takes over the time of the smartphone and sets an existing RTC at the same time.
2. Open **Clock** in the portal. The following can be set there:
   - foreground colour
   - clock variant (front layout)
   - the six layout switches
   - build type of the matrix
   - the time by hand, in case the automatic transfer does not work
3. Save with **Save settings**. A changed matrix size only applies after a restart.
4. **Continue without WiFi** leaves the portal. Only now does the clock show colour and time; while the portal is open, the display does not update.

### Operation without Wi-Fi

| | Without RTC | With RTC |
| :--- | :--- | :--- |
| Portal | stays open until it is left via “Continue without WiFi” | closes by itself after 120 s without interaction |
| Time | from the smartphone | from the RTC |
| After a power failure | time lost, take it over again via the portal | keeps running |

If no Wi-Fi network is reachable, the clock tries to connect for about 20 seconds and then opens the portal. With an RTC, startup without Wi-Fi therefore takes up to about 20 s + 120 s.

For connecting an RTC, see [[Hardware|Hardware-EN#rtc-real-time-clock]].

## Reopen the portal

- **Automatically:** on the first start and whenever the saved Wi-Fi network is not reachable.
- **With an existing Wi-Fi connection:** disconnect the clock from power briefly **three times in a row**, each time before it has finished starting (within a few seconds). On the third start the portal opens; the Wi-Fi credentials are kept.
- **From the web interface:** start the reconfiguration under **Settings → Wi-Fi**.

> **Caution:** On the **sixth** start in a row, the clock resets all settings to factory defaults; the Wi-Fi credentials are kept. The count starts again as soon as the clock has started up completely once.

## Change or switch off Wi-Fi

Under **Settings → Wi-Fi** in the web interface you can restart the Wi-Fi setup or switch Wi-Fi off until the next restart.

## Restart and factory reset

Under **Settings → Restart / Reset** the clock restarts or resets all settings to default values. After changes to matrix size, build type or hardware pins, the web interface points out that a restart is needed.

Next: [[Web interface|Web-Interface-EN]]
