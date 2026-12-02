---
name: lot-model
description: "Writing a DEFINE MODEL - field types, topic bindings and AS TRIGGER, defaults and constraints, COLLAPSED / KEEP behaviours, STORE IN a database, inheritance with FROM, and filling a model from an action with PUBLISH MODEL."
---

# Writing a DEFINE MODEL

A model is a JSON schema: typed fields, each filled from a topic, a default or an action.

```
DEFINE MODEL <Name> [COLLAPSED] [KEEP] [FROM <Parent>] [WITH TOPIC "<output topic>"]
    ADD <TYPE> "<field>" WITH TOPIC "<input topic>" [AS TRIGGER]
    ADD <TYPE> "<field>" WITH <default>
```

- The model name is bare; field names and topics are quoted.
- Names that are LoT keywords (`Device`, `Event`, `Unit`, `Tag`, `Table`, `Type`, `Alarm`,
  `Metric`, `Store`) are rejected: use `DeviceInfo`, `EventRecord`.
- Header clauses (`COLLAPSED`, `KEEP`, `FROM`, `WITH TOPIC`, `RETAIN`, `QOS1`) may come in any order.

## Field types

`STRING`, `INT`, `DOUBLE`, `BOOL`, `ARRAY`, `OBJECT`, or another model's name (`ADD Reading "last"`).
There is no `JSON` or `TIMESTAMP` type: use `OBJECT`, and `STRING` with `WITH TIMESTAMP "ISO"`.

## Topic-bound model (no action needed)

```
DEFINE MODEL BoilerStatus COLLAPSED WITH TOPIC "factory/boiler/data"
    ADD STRING "boilerId" WITH TOPIC "factory/boiler/id" AS TRIGGER
    ADD DOUBLE "temperature" WITH TOPIC "factory/boiler/temp"
    ADD DOUBLE "pressure" WITH TOPIC "factory/boiler/pressure"
    ADD STRING "timestamp" WITH TIMESTAMP "UTC"
```

- A message on an `AS TRIGGER` field's topic publishes the model, with every other field at
  its last known value. A topic-bound model needs at least one `AS TRIGGER` field.
- Several fields may be `AS TRIGGER`.
- `WITH TOPIC` on a field is literal text: no `{x}` and no `${x}`.

## Defaults: WITH, never WITH VALUE

```
ADD STRING "id" WITH RANDOM UUID
ADD STRING "timestamp" WITH TIMESTAMP "ISO"
ADD STRING "status" WITH "ok"
ADD INT "count" WITH DEFAULT 0
ADD BOOL "active" WITH FALSE
```

`WITH x` and `WITH DEFAULT x` are the same. `WITH VALUE` is rejected for anything but a literal.

## Constraints

```
DEFINE MODEL TankReading COLLAPSED
    ADD DOUBLE "level" WITH CONSTRAINT BETWEEN 0 AND 100
    ADD STRING "unit" WITH "pct" WITH CONSTRAINT IN ("pct", "mm")
    ADD STRING "tank_id" WITH CONSTRAINT MATCHES "^T[0-9]{3}$"
```

Atoms: `MIN`, `MAX`, `BETWEEN a AND b`, `IN (…)`, `MATCHES "regex"`, `LENGTH BETWEEN a AND b`;
join them with `AND`. Once a model has a constraint, every field without a default must be
given a value, and a bad value stops the publish with an error.

## Behaviours

| Header | Output |
| --- | --- |
| (none) | JSON on the model topic, plus each field on `<topic>/<field>` |
| `COLLAPSED` | One JSON object on the model topic only |
| `KEEP` | JSON published; per-field values kept in the broker, not sent |

`RETAIN` and `QOS0` / `QOS1` / `QOS2` on the header apply when an action runs `PUBLISH MODEL`.

## Filled by an action: PUBLISH MODEL

Use this when the data needs logic, or the same shape repeats for many assets. Put constant and
generated fields in the model; the action passes only what changes.

```
DEFINE MODEL MachineStatus COLLAPSED
    ADD STRING "timestamp" WITH TIMESTAMP "UTC"
    ADD STRING "plant" WITH "Factory-A"
    ADD STRING "machineId"
    ADD STRING "state"
    ADD INT "partCount"

DEFINE ACTION TrackMachines
ON TOPIC "machines/+/cycle" DO
    SET "machine" WITH TOPIC POSITION 2
    SET "parts" WITH PAYLOAD.parts AS INT
    PUBLISH MODEL MachineStatus TO "machines/" + {machine} + "/status" WITH
        machineId = {machine}
        state = "running"
        partCount = {parts}
```

The `TO` topic of `PUBLISH MODEL` is an expression, so it can be built with `+`.
Assigning JSON text to an `OBJECT` or `ARRAY` field embeds it as JSON, not as a string.

## Store in a database

```
DEFINE MODEL SensorLog WITH TOPIC "sensors/log"
    ADD DOUBLE "temperature" WITH TOPIC "sensors/temp" AS TRIGGER
    ADD STRING "timestamp" WITH TIMESTAMP "ISO"
    STORE IN "MyDB" WITH TABLE "sensor_readings"
```

- Conditional: `STORE IN "MyDB" WITH TABLE "alerts" WHEN {temperature} > 50`.
- `"MyDB"` is a database connector (see `lot-connector`). Always give `WITH TABLE`.
- A failed write is only logged, unless the model has `ON ERROR`.
- Do not use `FETCH FROM`: it is not implemented.

## Inheritance with FROM

```
DEFINE MODEL BaseSensor WITH TOPIC "sensors/base"
    ADD STRING "deviceId" WITH TOPIC "sensors/id" AS TRIGGER
    ADD STRING "timestamp" WITH TIMESTAMP "ISO"

DEFINE MODEL TemperatureSensor FROM BaseSensor WITH TOPIC "sensors/temperature"
    ADD DOUBLE "celsius" WITH TOPIC "sensors/temp/celsius" AS TRIGGER
```

The child gets every parent field and adds its own. Define the parent first.

## Common mistakes

| WRONG | RIGHT |
| --- | --- |
| `DEFINE MODEL "SensorReading"` | `DEFINE MODEL SensorReading` |
| `ADD STRING "ts" WITH VALUE TIMESTAMP "ISO"` | `ADD STRING "ts" WITH TIMESTAMP "ISO"` |
| `ADD STRING "id" WITH VALUE RANDOM UUID` | `ADD STRING "id" WITH RANDOM UUID` |
| topic-bound model with no `AS TRIGGER` | at least one field `AS TRIGGER` |
| `ADD JSON "cfg"` / `ADD TIMESTAMP "ts"` | `ADD OBJECT "cfg"` / `ADD STRING "ts" WITH TIMESTAMP "ISO"` |
| `ADD STRING "data"` for received JSON | `ADD OBJECT "data"` |
| `DEFINE MODEL Device` | `DEFINE MODEL DeviceInfo` |
| child model before its parent | parent first |
| `ADD DOUBLE "t" WITH TOPIC "sensors/{id}/t"` | a fixed topic, or `PUBLISH MODEL` from an action |
| a model for a PLC register | `ADD TAG` on the OT connector (`lot-connector`) |

Next: `lot-core`, `lot-action-integrations`, `lot-connector` · Full reference: `lot-models-reference`
