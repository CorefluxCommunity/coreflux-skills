---
name: lot-panel
description: "Writing a LoTV DEFINE PANEL dashboard - header and grid layout, choosing components, SET vs BIND, binding topics and JSON fields, ON CLICK / ON CHANGE / ON TOGGLE events, visibility, and deploying with add_panel."
---

# Writing a DEFINE PANEL

```
DEFINE PANEL "ZoneDashboard"
    WITH TITLE "Zone 1"
    WITH LAYOUT "grid" COLUMNS 3
    WITH VISIBILITY PUBLIC
    WITH STATE PUBLISHED

    ADD COMPONENT "TempGauge" WITH TYPE "gauge"
        SET LABEL "Temperature (°C)"
        SET UNIT "°C"
        SET RANGE FROM 0 TO 150
        BIND VALUE TO TOPIC "factory/zone1/temp" AS NUMBER

    ADD COMPONENT "TempTrend" WITH TYPE "realtime-chart"
        SET LABEL "Temperature trend"
        BIND VALUE TO TOPIC "factory/zone1/temp"
            SET SERIES_LABEL "Temperature"

    ADD COMPONENT "PumpRunning" WITH TYPE "indicator"
        SET LABEL "Pump"
        BIND STATE TO TOPIC "factory/zone1/pump/running"
```

## Layout rules

- The panel name is quoted. Every `WITH` header line and every top-level `ADD COMPONENT` is
  indented exactly 4 spaces; component `SET` / `BIND` / `ON` lines 4 more. Never mix.
- Always write `WITH LAYOUT "grid" COLUMNS n`. Count the top-level components: 1–3 → that
  number, 4–6 → 3, 7 or more → 4, a form only → 2. Without it every widget stacks full-width.
- HMI / SCADA screens use `WITH LAYOUT "positioned"`, and each component then needs
  `SET POSITION X 50 Y 80`, `SET WIDTH 200`, `SET HEIGHT 200`.
- `WITH STATE PUBLISHED` is needed for anyone to see the panel.
- `WITH VISIBILITY` is a bare word: `PUBLIC`, `SHARED` (with `WITH SHARE TO GROUP "ops"`) or
  `PRIVATE` (the default).
- Order: gauges and indicators first, then charts, then tables, then controls.
- Three or more named sections (Overview, Process, Setpoints): one panel per section plus a
  navigation panel with `NAVIGATE TO PANEL` buttons.

## Components, in order of preference

| Type | Use for | Needs |
| --- | --- | --- |
| `"gauge"` | a number (temperature, level, KPI) | `SET RANGE FROM a TO b`, `SET UNIT` |
| `"realtime-chart"` | a number that keeps changing | `BIND VALUE`, `SET SERIES_LABEL` under it |
| `"chart"` | a JSON array with timestamps | `BIND DATA`, `SET COLUMNS "timestamp,temp"` |
| `"indicator"` | on/off, run/stop, alarm | `BIND STATE` |
| `"map"` | positions | `BIND LOCATION` / `BIND MARKERS` / `BIND TRACE` |
| `"table"` | a JSON array of records | `BIND DATA`, `SET COLUMNS` |
| `"svg"` | a custom drawing | load `draw-svg-visu` |
| `"text"` | labels, status text | `BIND CONTENT` or `SET CONTENT` |
| `"card"` | a group of child components | `SET TITLE` |
| `"button"`, `"switch"`, `"slider"`, `"text-field"` | controls, only when the user asks | an `ON … DO` publish |
| `"value"` | last resort, text only | never for numbers |

Write the type in lowercase kebab-case (`"realtime-chart"`, `"text-field"`). There is no
`"label"` (use `"text"`) and no `"form"` (use a `"card"` with fields and a button). Every panel
needs at least one gauge, chart, realtime-chart, indicator, map or svg.

## SET vs WITH vs BIND

- `ADD COMPONENT "Id" WITH TYPE "gauge"`: the id is quoted, the type comes once, on this line.
- Every property is an indented `SET`: `SET LABEL`, `SET UNIT`, `SET RANGE FROM 0 TO 100`,
  `SET DECIMALS 1`, `SET COLUMNS "a,b"`.
- Every data source is an indented `BIND <TARGET> TO <SOURCE> "<ref>"`.
  - Targets: `VALUE`, `STATE`, `CONTENT`, `COLOR`, `TITLE`, `LABEL`, `MAX`, `MIN`, `VISIBLE`,
    `DATA`, `SPEED`, `LOCATION`, `MARKERS`, `TRACE`.
  - Sources: `TOPIC`, `MODEL`, `QUERY`.
  - Optional suffix: `AS NUMBER`, `AS BOOLEAN` or `AS STRING`. Nothing else.

## Binding to topic payloads

Look at the payload first (`explore_topics(filter="…", response_format="detailed")`, or
`broker__read_mqtt` in a DEFINE AGENT). Never guess that a sub-topic exists.

| Payload | Bind |
| --- | --- |
| a number `31.4` | `BIND VALUE TO TOPIC "t" AS NUMBER` |
| text `running` | `BIND STATE TO TOPIC "t"` |
| object `{"temp": 31.4}` | `BIND VALUE TO TOPIC "t" WITH JSON_PATH "temp" AS NUMBER` |
| array `[{"temp": 31.4}, …]` | `WITH JSON_PATH "0.temp"`, or `BIND DATA` for a chart / table |
| `{"data": [ … ]}` in a table | `BIND DATA TO TOPIC "t" WITH JSON_PATH "data"` + `SET COLUMNS` |
| a model field | `BIND VALUE TO MODEL "SensorReading.temperature"` |
| connector health | `BIND STATE TO TOPIC "$SYS/Coreflux/Routes/<Name>/status" WITH JSON_PATH "health"` |

A topic with `+` binds every match: `BIND MARKERS TO TOPIC "fleet/+/position"`.

## Events

Events end with `DO`; the actions go on the next lines, indented further.

```
    ADD COMPONENT "StartBtn" WITH TYPE "button"
        SET LABEL "Start"
        ON CLICK DO
            PUBLISH TOPIC "machine/cmd" WITH "start"

    ADD COMPONENT "SpeedSlider" WITH TYPE "slider"
        SET RANGE FROM 0 TO 100
        BIND VALUE TO TOPIC "line/speed"
        ON CHANGE DO
            PUBLISH TOPIC "line/speed/cmd" WITH VALUE

    ADD COMPONENT "LampSwitch" WITH TYPE "switch"
        BIND VALUE TO TOPIC "lamp/state"
        ON TOGGLE DO
            PUBLISH TOPIC "lamp/cmd" WITH STATE
```

Other actions under `DO`: `NAVIGATE TO PANEL "Detail"`, `NAVIGATE BACK`,
`INVOKE ACTION "ProcessOrder" WITH "id" = VALUE`. A control without its `ON … DO` publish is dead.
Limit who may use a control with `WITH INTERACT FOR GROUP "supervisors"`.

## Deploy

`add_panel` deploys a panel (not `deploy_lot`). It is a write: in Insight mode, show the source
instead. Read the warnings in its response: a warning means the source is not canonical, so fix
and redeploy. `get_panel_code` returns an existing panel's source.

## Common mistakes

| WRONG | RIGHT |
| --- | --- |
| no `WITH LAYOUT` line | `WITH LAYOUT "grid" COLUMNS 3` |
| no `WITH STATE PUBLISHED` | add it to the header |
| `WITH VISIBILITY "published"` | `WITH VISIBILITY PUBLIC` |
| `WITH UNIT "°C"` on a component | `SET UNIT "°C"` |
| `WITH RANGE 0, 200` | `SET RANGE FROM 0 TO 200` |
| `BIND TOPIC "kpi/x"` | `BIND VALUE TO TOPIC "kpi/x"` |
| `BIND VALUE TOPIC "kpi/x"` | `BIND VALUE TO TOPIC "kpi/x"` |
| `BIND SERIES "Temp" TO TOPIC "t"` | `BIND VALUE TO TOPIC "t"` + `SET SERIES_LABEL "Temp"` |
| `AS LENGTH` / `AS COUNT` | bind a number topic `AS NUMBER` |
| `ADD COMPONENT Gauge` | `ADD COMPONENT "TempGauge" WITH TYPE "gauge"` |
| `WITH TYPE "label"` | `WITH TYPE "text"` |
| `ON CLICK PUBLISH TOPIC "t"` | `ON CLICK DO` then the publish on the next line |
| a chart or table with no `SET COLUMNS` | `SET COLUMNS "timestamp,temp"` |
| a gauge bound to a JSON object | add `WITH JSON_PATH "field"` |
| `"value"` for a number | `"gauge"` |
| a switch added next to every indicator | an indicator only, unless the user asks |

Next: `lot-core`, `lot-theme`, `draw-svg-visu` · Full reference: `lot-panels-reference` (sections "Map Component", "Table Component", "Agent widgets")
