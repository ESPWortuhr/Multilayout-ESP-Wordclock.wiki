🇩🇪 Deutsch | [[🇬🇧 English|MQTT-and-Home-Assistant-EN]]

# MQTT und Home Assistant

## Einrichtung

1. In der Weboberfläche unter **Smart Home** Server, Port (meist `1883`), Benutzer, Passwort, Client-ID und Topic eintragen und MQTT aktivieren.
2. Der Status darunter zeigt, ob die Verbindung steht oder woran sie scheitert: Server nicht gefunden, nicht erreichbar, falsche Zugangsdaten, keine Berechtigung oder ungültige Client-ID.
3. In Home Assistant muss die MQTT-Integration mit aktivierter Discovery laufen. Die Uhr meldet sich dann von selbst an, sonst **Sende HA Discovery** in der Weboberfläche drücken.

Die Zugangsdaten lassen sich auch in [[Konfiguration|Konfiguration#mqtt]] vorbelegen.

## Topics

`<TOPIC>` ist das Topic aus der Weboberfläche, Standard `ESPWordclock`.

| Topic | Richtung | Inhalt |
| :--- | :--- | :--- |
| `<TOPIC>/cmd` | an die Uhr | JSON-Befehle (Licht) |
| `<TOPIC>/status` | von der Uhr | Zustand nach jeder Änderung |
| `<TOPIC>/availability` | von der Uhr | `online` / `offline` (Last Will) |
| `<TOPIC>/diagnostics` | von der Uhr | Lux, LED-Verstärkung, Sensorquelle, WLAN-Signal, IP, Laufzeit |
| `<TOPIC>/<entität>/set` und `/state` | beide | Zusatz-Entitäten wie Lauftext, Effektgeschwindigkeit, automatische Helligkeit und Übergänge |

## Befehle

Die Uhr nutzt das **JSON-Light-Schema** von Home Assistant. Mehrere Felder lassen sich in einer Nachricht kombinieren.

| Feld | Werte | Wirkung |
| :--- | :--- | :--- |
| `state` | `"ON"`, `"OFF"` | LEDs an oder aus, Großschreibung ist Pflicht |
| `brightness` | `0`–`255` | Helligkeit von Vordergrund- und Sekundärfarbe gemeinsam |
| `color` | `{"h": 0–360, "s": 0–100}` | Vordergrundfarbe |
| `effect` | siehe unten | Anzeigemodus |
| `scrolling_text` | Text | Text für die Laufschrift |

**Effekte:** `Wordclock`, `Seconds`, `Digitalclock`, `Scrollingtext`, `Rainbowcycle`, `Rainbow`, `Fire`, `Color`, `Symbol`.

### Regeln für Helligkeit und Farbe

- Ein Helligkeitsbefehl setzt Vordergrund- und Sekundärfarbe gemeinsam. Bei Polychrom wird der ganze Verlauf samt Minuten-LEDs heller oder dunkler, ein in der Weboberfläche eingestellter Helligkeitsunterschied zwischen beiden Farben geht dabei verloren.
- Ist die automatische Helligkeit aktiv, werden Helligkeitsbefehle ignoriert.
- Ein Farbbefehl ändert nur die Vordergrundfarbe. Die Sekundärfarbe gibt es nur in der Weboberfläche.
- Aus- und Einschalten wirkt auf alle Farben, beim Einschalten kommt die vorherige Helligkeit zurück.

> **Hinweis zu Apple Home:** Über die HomeKit-Bridge von Home Assistant schickt Apple Home beim Einschalten die zuletzt dort gespeicherte Farbe mit. Wer die Uhr per Automation einschaltet und danach eine weiße Vordergrundfarbe sieht, sollte die Farbe in der Automation mit setzen.

### Beispiele

```json
{ "state": "ON", "brightness": 255, "color": { "h": 0, "s": 100 } }
```

```json
{ "effect": "Scrollingtext", "scrolling_text": "Hallo Welt!" }
```

```json
{ "state": "OFF" }
```

### Status

```json
{
  "state": "ON",
  "color": { "h": 120, "s": 100 },
  "brightness": 128,
  "color_mode": "hs",
  "effect": "Wordclock"
}
```

`color_mode: "hs"` sagt Home Assistant, dass die Farbe als Farbton und Sättigung vorliegt.

## Auto-Discovery

Die Uhr sendet ihre Konfiguration (retained), wenn sie sich mit dem Broker verbindet, wenn Home Assistant neu startet und wenn **Sende HA Discovery** in der Weboberfläche gedrückt wird:

- `homeassistant/light/<MAC>/config` für das Licht
- `homeassistant/<Typ>/<MAC>_<ID>/config` für alle weiteren Entitäten

`<MAC>` ist die MAC-Adresse ohne Doppelpunkte. Home Assistant fasst alle Entitäten zu einem Gerät zusammen, mit Link zur Weboberfläche.

| Entität | Typ | Funktion |
| :--- | :--- | :--- |
| Licht | `light` | Ein/Aus, Helligkeit, Farbe, alle Effekte |
| Scrolling Text | `text` | Lauftext setzen |
| Message | `notify` | Text senden, der sofort als Laufschrift erscheint |
| Effect Speed | `number` | Geschwindigkeit 1–10 |
| Auto Brightness | `switch` | automatische Helligkeit an/aus |
| Transition Type | `select` | Übergang: Off, Roll Up, Roll Down, Shift Left, Shift Right, Fade, Laser, Matrix Rain, Balls, Fire, Snake, Random |
| Transition Colorize | `select` | Farbmodus: Off (einfarbig), Gradient (Polychrom), Random (zufällig pro Wort) |
| Transition Duration | `select` | Short, Medium, Long |
| Illuminance, LED Gain, WiFi Signal, IP Address, Uptime | `sensor` | Diagnose |

Systeme, die das Home-Assistant-Format nachbilden (z. B. openHAB), finden die Uhr ebenfalls.

Beim Update von 5.0.0-rc.1 wird die alte Discovery als ein Gerätepaket einmalig auf Einzel-Entitäten umgestellt, Bereiche und Namen in Home Assistant bleiben erhalten.
