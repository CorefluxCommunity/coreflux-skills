---
name: lot-core
description: "Core rules for writing any LoT (Language of Things) code - block layout, SET, strings and braces, topics and wildcards, the most common mistakes, and validating before you answer."
---

# LoT core rules

LoT is the Coreflux broker's language. Each entity is one `DEFINE <KIND> <Name>` block:
ACTION, MODEL, RULE, CONNECTOR (old spelling ROUTE), PANEL, THEME, THING, AGENT.

## Layout

- `DEFINE` starts at column 0. Indent 4 spaces per level, never tabs.
- In an ACTION the trigger line (`ON TOPIC "t" DO`, `ON EVERY 5 SECONDS DO`, `ON START DO`)
  is also at column 0, directly under `DEFINE`. Only the body is indented.
- Write keywords in UPPERCASE: `DEFINE`, `ON`, `DO`, `SET`, `WITH`, `IF`, `THEN`, `ELSE`.
- Names of actions, models, rules, connectors and agents are bare: `DEFINE ACTION Heartbeat`.
- Comments start with `//` or `--`.
- `add_action`, `add_model`, `add_rule`, `add_connector` and `broker__create_lot` take exactly
  one DEFINE block. `deploy_lot` takes several and deploys all or none.

```
DEFINE ACTION ForwardTemp
ON TOPIC "sensors/+/temp" DO
    SET "id" WITH TOPIC POSITION 2
    SET "temp" WITH PAYLOAD AS DOUBLE
    IF {temp} > 30 THEN
        PUBLISH TOPIC "alerts/" + {id} WITH "High: " + {temp}
```

## Values

- `SET "name" WITH value`: quoted name, then `WITH`.
- Read a variable as `{name}`, outside quotes. Strings use double quotes.
- `PUBLISH TOPIC "t" WITH value` notifies subscribers; `KEEP TOPIC "t" WITH value` stores state
  for `GET TOPIC` without notifying anyone.
- `IF … THEN`, and every trigger ends with `DO`.
- `TOPIC POSITION n` counts topic levels from 1.
- Secrets and settings: `GET SECRET "NAME"`, `GET ENV "NAME"`. Never write a password in LoT.

## Braces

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

## Topics and wildcards

- `+` matches one level, `#` matches the rest and comes last: `plant/+/temp`, `plant/#`.
- Wildcards go only where you listen: action triggers, rule `TO TOPIC`, connector
  `SOURCE_TOPIC`. `PUBLISH` and `KEEP` need one concrete topic.
- Topics are case-sensitive. Do not publish under `$SYS/`: it belongs to the broker.

## Common mistakes

| WRONG | RIGHT |
| --- | --- |
| `DEFINE ACTION "Heartbeat"` | `DEFINE ACTION Heartbeat` |
| trigger indented under `DEFINE ACTION` | trigger at column 0, body indented 4 |
| `SET x TO 5` / `SET x 5` | `SET "x" WITH 5` |
| `PUBLISH TOPIC "t" MESSAGE "v"` | `PUBLISH TOPIC "t" WITH "v"` |
| `IF {x} > 5` | `IF {x} > 5 THEN` |
| `ON EVERY 10 SECONDS` | `ON EVERY 10 SECONDS DO` |
| `SET "f" WITH temp * 1.8` | `SET "f" WITH {temp} * 1.8` |
| `PUBLISH TOPIC "{id}/status" WITH "on"` | `PUBLISH TOPIC {id} + "/status" WITH "on"` |
| `ON TOPIC "sensors/" + {id} + "/data" DO` | `ON TOPIC "sensors/+/data" DO` then `SET "id" WITH TOPIC POSITION 2` |
| `ON TOPIC "sensors/${id}/data" DO` | `ON TOPIC "sensors/+/data" DO` |
| `PUBLISH TOPIC "alerts/+/high" WITH 1` | `PUBLISH TOPIC "alerts/" + {id} + "/high" WITH 1` |
| `TOPIC POSITION 0` | `TOPIC POSITION 1` |
| `PUBLISH TOPIC "t" WITH { "k": {v} }` | `PUBLISH MODEL` (see `lot-action-integrations`) |
| `PAYLOAD` inside `ON EVERY` / `ON START` | `GET TOPIC "t" AS DOUBLE` |
| `CALL PYTHON "S.f" WITH ({x}) RETURN AS {r}` on one line | `WITH` and `RETURN AS` on their own indented lines |

## Before you answer

Call `validate_lot` with the complete LoT. Fix every error it lists and call it again until it
says `"valid": true`. Only then show the code or deploy it with `deploy_lot`. Inside a DEFINE
AGENT there is no `validate_lot`: deploy with `broker__create_lot`, then fix every error and
warning its result lists and call it again.

Next: `lot-strings-topics`, then the card for your kind (`lot-action`, `lot-model`, `lot-rule`, `lot-connector`, `lot-panel`, `lot-thing`, `lot-agent`, `lot-theme`) · Full reference: `lot-actions-reference`
