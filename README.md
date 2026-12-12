# Home Assistant wall-tablet dashboard: shareable tabs

Dark, big-tile dashboard built for a wall tablet. Each tab is its own file, so take only what you want.
All personal data was removed. Entity names are placeholders: you MUST change them to your own (search each file for the entity ids).

## What you need (HACS front-end cards)
- button-card (almost every tab)
- card-mod (Travel, Cameras, Finance, Health, Home)
- Optional: restriction-card (I lock my Health tab with a PIN; not included)

## How to use a tab
1. Settings > Dashboards > your dashboard > three dots > Raw configuration editor.
2. Paste `button-card-templates.yaml` at the top level once (above `views:`). Tabs Lights, Media, Home and Groceries need it.
3. Paste a tab file as one item under `views:`.
4. Change the entity ids (and anything marked CHANGE) in that file.
Each file has a comment block at the top saying what it needs.

## Tabs
| File | What it is | Needs besides cards |
|---|---|---|
| home.yaml | Thermostat dial, weather, clickable house map showing lit rooms, Today/Tomorrow calendar leaves | climate + weather entity, 2 input_text calendar helpers, input_boolean.away |
| lights.yaml | Illustrated light/switch tiles | any lights/switches |
| cameras.yaml | Camera grid with glow frames | camera entities |
| media.yaml + script-speaker-tap.yaml | Speaker tiles + Spotify "stereo" with prev/play/next | SpotifyPlus integration, media_players |
| stocks.yaml | Quote board with day and 52-week range bars | yahoofinance sensors |
| finance.yaml | Upcoming distributions table that projects future pay dates itself (generic example data) | input_number helpers for shares and rate |
| sports-view.yaml + sports.html + sports-goal-to-tablet.yaml | Live NHL/NFL scores + optional goal alert with a full-screen spinning team-colour light | sports.html in /config/www, Fully Kiosk for the tablet parts |
| status.yaml | Water-leak tiles, speed-test dials, printer toner gauges | leak sensors, Ookla Speedtest, printer sensors |
| travel.yaml | Trip list with flights, "No upcoming trips" when empty | none (edit the trips line) |
| groceries.yaml | Tap-to-add grocery list (trimmed example) | one input_boolean per item, a script to send the list |
| health.yaml | Weight, steps, sleep, waist, blood-pressure log (template, no data) | your own sensors with the same names |
| nutrition.yaml | Calories and macros tiles with goals (template, no data) | your own sensors with the same names |
| popup-*.yaml | Full-screen alerts: cold, leak, low tablet battery, money tomorrow, doorbell camera | open them from your own automations |

## Heads up
- Sports uses ESPN's unofficial public scoreboard feed (no key). It can change or stop working without notice.
- Weights are in lb, belly in inches, prices in CAD in the examples. Change the unit text if you use metric.
- Health and Nutrition are layouts only. The data pipeline behind mine (Apple Health and MyFitnessPal via Health Auto Export plus template sensors) is not included.
- Tested on a Lenovo tablet running Fully Kiosk Browser. Layouts use viewport height, so tune the numbers if your screen differs.
- Provided as is, no support promised.
