---
name: lot-action
description: "Writing a DEFINE ACTION - triggers, SET / GET TOPIC / PUBLISH / KEEP, IF / SWITCH / FOR, callable actions with INPUT and RETURN, and the common action mistakes."
---

# Writing a DEFINE ACTION

```
DEFINE ACTION <Name>
<trigger> DO
    <statements>
```

The name is bare (no quotes, no spaces). The trigger is at column 0, the body 4 spaces in.

## Triggers (one per example)

```
DEFINE ACTION Heartbeat
ON EVERY 10 SECONDS DO
    PUBLISH TOPIC "system/heartbeat" WITH TIMESTAMP "ISO"
```
Units: `MILLISECONDS`, `SECONDS`, `MINUTES`, `HOURS`, `DAYS`, `WEEKS`, `MONTHS`, `YEARS`.

```
DEFINE ACTION ShiftStart
ON EVERY WEEKDAY AT "06:00:00" DO
    KEEP TOPIC "state/shift" WITH "day"
```
Days: `MONDAY` … `SUNDAY`, `WEEKDAY`, `WEEKEND`. Time is 24-hour `"HH:mm:ss"`.

```
DEFINE ACTION NightlyReport
ON CRON "0 2 * * *" DO
    PUBLISH TOPIC "reports/run" WITH "start"
```
Five fields: `"minute hour day-of-month month day-of-week"`, in UTC unless you add
`WITH TIMEZONE "Europe/Lisbon"` after the string. `"0 0 1 * *"` is midnight on the 1st of every
month; `"0 0 * * *"` is every midnight; `"0 8 * * 1"` is Mondays at 08:00.

```
DEFINE ACTION ProcessSensor
ON TOPIC "sensors/+/data" DO
    SET "deviceId" WITH TOPIC POSITION 2
    SET "temp" WITH PAYLOAD AS DOUBLE
    PUBLISH TOPIC "processed/" + {deviceId} WITH {temp}
```

- `ON CHANGE "sensors/+/data" DO`: like ON TOPIC, but skips a payload equal to the last one.
- `ON TOPIC "plc/run" RISING DO` / `FALLING DO`: fires when a BOOL payload goes false→true /
  true→false. The first value only records the state.
- `ON TOPIC "door/open" TIMER ON 30 SECONDS DO`: fires once when the payload stays true that long.
- `ON START DO`: once when the broker starts.
- `ON CONNECT DO`, `ON DISCONNECT DO`, `ON SUBSCRIBE "sensors/#" DO`: client sessions; use the
  keywords `CLIENTID`, `USER`, `ENDPOINT` (no braces).

`PAYLOAD` and `TOPIC POSITION` exist only in `ON TOPIC` / `ON CHANGE` actions. Elsewhere read a
value with `GET TOPIC "t"`. Trigger topics are literal: see `lot-strings-topics`.

## Variables and topics

```
SET "temp" WITH PAYLOAD AS DOUBLE
SET "temp" WITH PAYLOAD.readings.temperature AS DOUBLE
SET "mode" WITH GET TOPIC "state/mode" AS STRING
SET "host" WITH GET ENV "DB_HOST"
SET "pass" WITH GET SECRET "DB_PASSWORD"
SET "total" WITH SUM OF TOPIC "plant/+/kw"
```

- Types for `AS`: `INT`, `DOUBLE`, `BOOL`, `STRING`, `TIMESTAMP`, `OBJECT`, `ARRAY`.
- Read JSON members with a dot: `PAYLOAD.temperature`, `PAYLOAD.devices[0].id`, `{report}.unit`.
- Aggregates over many topics: `SUM`, `AVG`, `MIN`, `MAX`, `COUNT OF TOPIC "filter"`.

```
PUBLISH TOPIC "alerts/zone1" WITH "Hot: " + {temp}
PUBLISH TOPIC "output/state" WITH {state} RETAIN
KEEP TOPIC "state/counter" WITH {count} + 1
```

- **PUBLISH** sends to subscribers (dashboards, connectors, other systems).
- **KEEP** stores a value that another action reads with `GET TOPIC`, without sending it.
- The payload follows `WITH`, never `MESSAGE`. `RETAIN` / `QOS1` apply to PUBLISH only.
- Forward binary data with `WITH PAYLOAD AS BYTES`.

## Control flow

```
IF {temp} > 85 THEN
    PUBLISH TOPIC "alerts/temp" WITH "critical"
ELSE IF {temp} > 70 THEN
    PUBLISH TOPIC "alerts/temp" WITH "warning"
ELSE
    PUBLISH TOPIC "alerts/temp" WITH "ok"
```

Operators: `==`, `!=`, `>`, `<`, `>=`, `<=`, `AND`, `OR`, `NOT`, `CONTAINS`,
`MATCHES REGEX "^abc"`. Word forms: `EQUALS`, `IS`, `NOT EQUALS`, `GREATER THAN`, `LESS THAN`.

```
SWITCH {status}
    CASE "on" THEN
        PUBLISH TOPIC "led" WITH "1"
    CASE "off" THEN
        PUBLISH TOPIC "led" WITH "0"
    DEFAULT THEN
        PUBLISH TOPIC "led" WITH "unknown"
```

```
SET "total" WITH 0
FOR reading IN PAYLOAD.values
    IF {reading} < 0 THEN
        CONTINUE
    SET "total" WITH {total} + {reading}
PUBLISH TOPIC "line/1/total" WITH {total}
```

- `FOR x IN …` walks array elements, object keys or string characters.
- `WHILE <condition>` and `REPEAT … UNTIL <condition>` also loop. `BREAK` leaves a loop.
- A loop stops with an error after 1,000,000 iterations; every run has a 30 s limit.

## Callable actions

A callable action has no trigger: `INPUT` lines, `DO`, then `RETURN` with one `OUTPUT` per line.

```
DEFINE ACTION CalcAverage
INPUT value1 AS DOUBLE
INPUT value2 AS DOUBLE
DO
    SET "avg" WITH ({value1} + {value2}) / 2
RETURN
    OUTPUT avg
```

Call it from another action (deploy the callable first):

```
DEFINE ACTION AverageTwo
ON TOPIC "pair/+" DO
    SET "a" WITH PAYLOAD.a AS DOUBLE
    SET "b" WITH PAYLOAD.b AS DOUBLE
    CALL ACTION CalcAverage
        WITH value1 = {a}, value2 = {b}
        RETURN avg
    PUBLISH TOPIC "pair/avg" WITH {avg}
```

The number of `RETURN` names must match the callee's `OUTPUT` lines.

## Common mistakes

| WRONG | RIGHT |
| --- | --- |
| `DEFINE ACTION "Heartbeat"` | `DEFINE ACTION Heartbeat` |
| `    ON EVERY 1 SECONDS DO` (indented) | `ON EVERY 1 SECONDS DO` at column 0 |
| `ON EVERY 10 SECONDS` | `ON EVERY 10 SECONDS DO` |
| `IF {x} > 5` | `IF {x} > 5 THEN` |
| `SET x TO "v"` | `SET "x" WITH "v"` |
| `PUBLISH TOPIC "t" MESSAGE "v"` | `PUBLISH TOPIC "t" WITH "v"` |
| `KEEP TOPIC "t" WITH {v} RETAIN` | `PUBLISH TOPIC "t" WITH {v} RETAIN` (RETAIN is PUBLISH only) |
| `PUBLISH TOPIC "{id}/status" WITH 1` | `PUBLISH TOPIC {id} + "/status" WITH 1` |
| `ON TOPIC "sensors/" + {id} DO` | `ON TOPIC "sensors/+" DO` + `SET "id" WITH TOPIC POSITION 2` |
| `ON TOPIC "sensors/${id}/data" DO` | `ON TOPIC "sensors/+/data" DO` |
| `PUBLISH TOPIC "out/+" WITH 1` | a concrete topic: `"out/" + {id}` |
| `TOPIC POSITION 0` | `TOPIC POSITION 1` (1-based) |
| `PAYLOAD` in `ON EVERY` / `ON START` | `GET TOPIC "t" AS DOUBLE` |
| `CASE "a"` with no `THEN` | `CASE "a" THEN` |
| `RETURN OUTPUT a, b` | `RETURN`, then one `OUTPUT` per line |
| `WITH { "k": {v} }` | `PUBLISH MODEL` or a dict from `CALL PYTHON` |
| `IF {name} STARTS_WITH "a"` | `IF {name} MATCHES REGEX "^a" THEN` |

Next: `lot-strings-topics`, `lot-action-expressions`, `lot-action-integrations` · Full reference: `lot-actions-reference`
