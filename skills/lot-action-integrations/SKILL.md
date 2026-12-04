---
name: lot-action-integrations
description: "Calling out from a LoT action - CALL ACTION, CALL PYTHON, CALL MCP, CALL LLM, CALL AGENT, TRIGGER a connector event, PUBLISH MODEL, ON ERROR and TRY / CATCH."
---

# Calls, models and errors in actions

## Layout of a CALL

`CALL PYTHON`, `CALL MCP`, `CALL LLM` and `CALL AGENT` put `WITH (…)` and `RETURN AS {name}` on
their own lines, indented under the CALL. The one-line form is rejected.

```
CALL PYTHON "SensorUtils.analyze"
    WITH ({readings})
    RETURN AS {stats}
```

## CALL ACTION

Runs a callable action (one with `INPUT` lines; see `lot-action`). Deploy it first.

```
CALL ACTION CalcAverage
    WITH value1 = {a}, value2 = {b}
    RETURN avg
```

One line also works: `CALL ACTION "CalcAverage" WITH value1 = {a}, value2 = {b} RETURN avg`.
Several outputs: `RETURN avg, spread`. Calling the same callable twice in one action does not
compile: split the action.

## CALL PYTHON

```
DEFINE ACTION ClassifyReading
ON TOPIC "sensors/+/temp" DO
    SET "temp" WITH PAYLOAD AS DOUBLE
    CALL PYTHON "SensorUtils.classify"
        WITH ({temp}, 15, 75)
        RETURN AS {level}
    IF {level} == "high" THEN
        PUBLISH TOPIC "alerts/temp" WITH "HIGH: " + {temp}
```

- The name is `"ScriptName.function"`. Deploy the script first (`add_python`); its first lines
  hold `# Script Name: SensorUtils`. See `python-scripts`.
- Arguments are positional. A returned dict or list arrives as JSON: read `{stats}.mean`.
- Python `None` returns NULL. A failed call returns NULL, or raises inside `TRY` / `ON ERROR`.

## CALL MCP, CALL LLM, CALL AGENT

```
CALL MCP "MyMcpRoute.search"
    WITH (query = "pump manual")
    RETURN AS {result}

CALL LLM "MyLlm.generate"
    WITH (prompt = "Summarize: " + {data})
    RETURN AS {answer}

CALL AGENT "LineAssistant.execute"
    WITH (task = PAYLOAD, session_id = TOPIC POSITION 3)
    RETURN AS {verdict}
```

- One string `"<Connector>.<tool>"` for MCP; there is no `TOOL` keyword.
- Arguments are named: `name = value`, comma-separated.
- An agent's methods are `execute` (takes `task`, optional `session_id`) and `clear_history`.

## TRIGGER a connector event

```
TRIGGER "MyDB" TO {reading} FOR "StoreReading"
```

Connector name, then `TO` the data to send, then `FOR` the event name.

## GET MODEL

`SET "data" WITH GET MODEL "SensorData" FROM "MyDB" WHERE id EQUALS "sensor1"` reads a row
through a database connector. No match gives an empty object.

## PUBLISH MODEL

Publishes a JSON payload shaped by a `DEFINE MODEL` (see `lot-model`). This is how an action
builds structured JSON.

```
DEFINE MODEL SensorReading COLLAPSED
    ADD STRING "timestamp" WITH TIMESTAMP "UTC"
    ADD STRING "deviceId"
    ADD DOUBLE "temperature"

DEFINE ACTION StreamSensor
ON TOPIC "sensors/+/raw" DO
    SET "id" WITH TOPIC POSITION 2
    SET "temp" WITH PAYLOAD AS DOUBLE
    PUBLISH MODEL SensorReading TO "sensors/" + {id} + "/processed" WITH
        deviceId = {id}
        temperature = {temp}
```

Each field goes on its own indented line, `field = value`. Fields with a default fill themselves.

## ON ERROR

A handler for errors that escape the action body. It sits at column 0, like the trigger.

```
DEFINE ACTION SensorRead
ON TOPIC "sensors/+/data" DO
    SET "v" WITH PAYLOAD AS DOUBLE
    PUBLISH TOPIC "out" WITH {v} * 2
ON ERROR
    PUBLISH TOPIC "errors/sensor" WITH ERROR.MESSAGE
```

- `ERROR.MESSAGE`, `ERROR.CODE`, `ERROR.SOURCE` exist only in `ON ERROR` and `CATCH`.
- The rest of the body stops. With `ON ERROR`, failed casts and `CALL PYTHON` raise instead of
  returning `0` / NULL.
- On a callable action `ON ERROR` comes after the `RETURN` / `OUTPUT` lines.

## TRY / CATCH

Recover inside the body and carry on:

```
DEFINE ACTION ReadSetpoint
ON TOPIC "line/1/setpoint" DO
    TRY
        SET "sp" WITH PAYLOAD AS INT
        KEEP TOPIC "line/1/setpoint/ok" WITH {sp}
    CATCH
        PUBLISH TOPIC "line/1/setpoint/error" WITH ERROR.MESSAGE
    PUBLISH TOPIC "line/1/setpoint/done" WITH "checked"
```

- Only in an action body: not in models, connector events, `ON ERROR` or `CATCH`.
- Neither `TRY` nor `CATCH` may be empty. Work done before the error is not undone.

## Common mistakes

| WRONG | RIGHT |
| --- | --- |
| `CALL PYTHON "S.f" WITH (x) RETURN AS {r}` | `WITH` and `RETURN AS` on indented lines |
| `CALL MCP "Route" TOOL "search"` | `CALL MCP "Route.search"` |
| `CALL AGENT "Planner" METHOD "execute"` | `CALL AGENT "Planner.execute"` |
| the event name before the data | `TRIGGER "MyDB" TO {x} FOR "Event"`: data after `TO`, event after `FOR` |
| `ERROR.MESSAGE` in the main body | only in `ON ERROR` or `CATCH` |
| `PUBLISH TOPIC "t" WITH "{\"a\": 1}"` | `PUBLISH MODEL` |
| `ON ERROR` indented under the body | `ON ERROR` at column 0 |

Next: `lot-action`, `lot-action-expressions`, `lot-model`, `lot-agent` · Full reference: `lot-actions-reference` (sections "Integration Calls", "ON ERROR", "TRY / CATCH")
