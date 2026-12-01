# F1 Live Map

[![Buy me a coffee](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/ialias)

🇮🇹 [Leggi in italiano](README.it.md)

A Home Assistant integration that puts live Formula 1 on your dashboard: during practice,
qualifying, sprints and races the cards show the circuit map with driver positions, standings,
timing and the other information from [f1dash.net](https://f1dash.net). Outside a session they
show the next event with a countdown.

No account or subscription needed.

## Installation

### From the Home Assistant Marketplace (recommended)

1. Open **Settings → Marketplace**.
2. Select **Add from link** in the upper-right corner.
3. Paste `https://github.com/iAlias/F1LiveMap` and select **Add** (type **Integration**, if asked).
4. Open **F1 Live Map**, select **Install** and restart if asked.
5. **Settings → Devices & services → Add integration → F1 Live Map**

On Home Assistant 2026.10 or older, use HACS instead: **Custom repositories**, category **Integration**.

## Cards

Edit a dashboard, select **Add card** and search for "F1". The cards work as soon as they are
added, with no YAML. Card and entity names are in Italian.

| Card | What it shows |
|---|---|
| **F1 Mappa live** | The circuit map with live driver positions. Buttons inside the map switch between 2D, 3D and satellite views. |
| **F1 Dashboard live** | The full dashboard: standings, timing, gaps, team radio, race control. |
| **F1 Prossima sessione** | Grand Prix, session type, local date and time, countdown. |

The two live cards turn on by themselves when there is a session. Otherwise they show the next
session and an **Apri comunque** (open anyway) button.

Live card options, editable in the visual editor:

- **Height:** frame height in pixels. The embedded page has its own header above the map: if the
  map is cut off, increase this value.
- **Always show:** keeps the map or dashboard visible outside sessions too.
- **Hide the cookie banner** (on): crops the bottom strip of the embedded page, where f1dash.net
  shows its cookie request. The banner is left unanswered, it is not accepted on your behalf.
  Anything else the site pins to the bottom of its window disappears with it, and the last
  200-300 pixels of the page cannot be reached by scrolling: if you need them, increase the height
  or turn the option off.

Below the frame, **full screen** expands the card; the same button takes you back. On devices
without true full screen (such as iPhone) the card still fills the whole window.

If the cards do not appear in the picker after installing, clear the browser cache and reload.

## Entities

| Entity | Description |
|---|---|
| `binary_sensor.f1_sessione_in_corso` | On during a session. Attributes hold Grand Prix, session, circuit and start time. |
| `sensor.f1_prossima_sessione` | Date and time of the next session. |

You can use them in automations, for example to get a notification when the race starts.

## Options

From **Settings → Devices & services → F1 Live Map → Configure**:

- **Minutes before** (default 15): how long before the start the session counts as running.
- **Extra minutes after the end** (default 30): margin for delays and red flags.

## Limitations

- The calendar gives session start times but not end times. The integration assumes 120 minutes
  for the race and 60 for other sessions, plus the extra minutes. If a session runs much longer
  the card may close early: increase the extra minutes or use **Apri comunque**.
- Map and dashboard are f1dash.net pages embedded in the card: content, language and advertising
  are the site's own. Team radio is in English.
- If f1dash.net is unreachable or stops allowing embedding, the live cards cannot show anything;
  the open-in-new-tab link remains.

## Data sources

- Calendar: [Jolpica F1 API](https://github.com/jolpica/jolpica-f1).
- Map and live data: [f1dash.net](https://f1dash.net).

Unofficial project, not affiliated with Formula 1, FIA, f1dash.net or Jolpica. F1 and Formula 1
are trademarks of Formula One Licensing B.V.
