---
name: lot-strings-topics
description: "Building strings and topics in LoT actions - concatenation, ${} interpolation, where interpolation does not apply, wildcards in triggers, TOPIC POSITION, and building a topic from a wildcard segment."
---

# Strings and topics in actions

<!-- brace-table:start -->
| You write | Where | Meaning |
| --- | --- | --- |
| `{x}` | Outside quotes, in an action | The variable `x` |
| `"a/" + {x} + "/b"` | Action, any string expression | Concatenation (the default) |
| `"a/${x}/b"` | Action, string expression | Same as the line above |
| `"avg=${{x}.ROUND(1)}"` | Action, string expression | A method call goes inside `${…}`. `"${x}.ROUND(1)"` leaves the text `.ROUND(1)`. |
| `"a/{x}/b"` | Action | **Literal text `{x}`** — a bug. Use one of the two lines above. |
| `ON TOPIC "a/+/b"` + `TOPIC POSITION 2` | Action trigger | Trigger topics are literal patterns. Never `+ {x}` or `${x}` in a trigger. |
| `'{payload.json.x}'`, `"r/{topic.2}"` | Connector `QUERY` / `DESTINATION_TOPIC` | Filled in by the connector. Actions do not use this. |
| `"{{path}}/temp"` | `DEFINE THING` template | Thing parameter, replaced when the Thing expands. |
<!-- brace-table:end -->

## Join strings with `+` (the default)

```
SET "msg" WITH "Temperature: " + {temp} + " C"
PUBLISH TOPIC "sensors/" + {zone} + "/processed" WITH {result}
PUBLISH TOPIC {prefix} + "/status" WITH "online"
```

WRONG: `PUBLISH TOPIC "{prefix}/status" WITH "online"`: publishes to the topic named
`{prefix}/status`, braces and all. It deploys without an error.

## `${…}` interpolation (same result as `+`)

```
PUBLISH TOPIC "devices/${deviceId}/status" WITH "online"
SET "msg" WITH "Temperature: ${temp} C, next ${{count} + 1}"
```

- `"a${x}b"` is exactly `"a" + {x} + "b"`. Inside `${…}` a bare name means `{name}`.
- Write `\$` for a literal `$`.
- WRONG: `"devices/{deviceId}/status"`: no `$`, so it is plain text.

## Where strings stay literal

Interpolation and `+` work wherever a string is an expression: `PUBLISH TOPIC`, `KEEP TOPIC`,
`WITH`, `SET`, `GET TOPIC`, `IF`, `CALL` arguments. These stay literal text:

- **Trigger topics**: `ON TOPIC`, `ON CHANGE`, `ON SUBSCRIBE`, `RISING`, `FALLING`, `TIMER ON`.
- Model topics, `GET ENV` / `GET SECRET` / `GET JSON` names, `TIMESTAMP` formats, `REGEX`
  patterns, `REPLACE` text, `CALL PYTHON` / `CALL MCP` names, `SUM OF TOPIC "filter"`.

## Wildcards in a trigger, TOPIC POSITION in the body

A trigger cannot hold a variable. Put `+` where the variable part is, then read that level:

```
DEFINE ACTION AlertPerDevice
ON TOPIC "sensors/+/data" DO
    SET "deviceId" WITH TOPIC POSITION 2
    SET "temp" WITH PAYLOAD AS DOUBLE
    IF {temp} > 30 THEN
        PUBLISH TOPIC "alerts/" + {deviceId} WITH "High: " + {temp}
```

WRONG twins of the trigger line:

```
ON TOPIC "sensors/" + {deviceId} + "/data" DO
ON TOPIC "sensors/${deviceId}/data" DO
ON TOPIC "sensors/{deviceId}/data" DO
```

- `TOPIC POSITION 1` is the first level: in `sensors/pump1/data`, position 2 is `pump1`.
- `+` is one level, `#` is every level after it and must be last (`plant/#`).
- `ON TOPIC "plant/#"` also fires for `plant/a/b/c`.

## Publish to a concrete topic

`PUBLISH` and `KEEP` never take `+` or `#`. Build the concrete topic from the levels you read:

```
DEFINE ACTION ForwardReading
ON TOPIC "zones/+/line/+/temp" DO
    SET "zone" WITH TOPIC POSITION 2
    SET "line" WITH TOPIC POSITION 4
    KEEP TOPIC "state/" + {zone} + "/" + {line} + "/temp" WITH PAYLOAD
    PUBLISH TOPIC "zones/${zone}/line/${line}/processed" WITH PAYLOAD
```

WRONG: `PUBLISH TOPIC "zones/+/line/+/processed" WITH PAYLOAD`.

## Reading another topic

`GET TOPIC` takes an expression, so build its topic the same way:
`SET "limit" WITH GET TOPIC "config/" + {zone} + "/limit" AS DOUBLE`.

Next: `lot-core`, `lot-action`, `lot-action-expressions` · Full reference: `lot-actions-reference` (section "String interpolation")
