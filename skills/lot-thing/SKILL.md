---
name: lot-thing
description: "Writing or explaining a DEFINE THING - templates and roots, WITH clauses, {{param}} placeholders, expanded child names, and why a Thing-owned entity must be changed through its Thing."
---

# Writing a DEFINE THING

A Thing groups the connectors, models, actions, rules, agents and panels of one asset. A
**template** describes the asset; a **root** deploys it. The broker expands a root into
ordinary entities, its **children**, and keeps owning them.

```
DEFINE THING TEMPLATE TempSensor
    WITH PARAM limit 80
    WITH MODEL Reading WITH TOPIC "{{path}}/reading"
        ADD DOUBLE "temperature" WITH TOPIC "{{path}}/temp" AS TRIGGER
        ADD STRING "ts" WITH TIMESTAMP "ISO"
    WITH ACTION Overheat
    ON TOPIC "{{path}}/temp" DO
        SET "temp" WITH PAYLOAD AS DOUBLE
        IF {temp} > {{limit}} THEN
            PUBLISH TOPIC "{{path}}/alarm" WITH "overheat " + {temp}

DEFINE THING Oven
    WITH THING inlet OF TempSensor
    WITH THING outlet OF TempSensor
        WITH PARAM limit 120
```

`TempSensor` deploys nothing. `Oven` deploys `Oven_inlet_Reading`, `Oven_outlet_Reading`,
`Oven_inlet_Overheat` (alarm above 80) and `Oven_outlet_Overheat` (alarm above 120).

## Clauses

- A clause is a normal declaration with `DEFINE` replaced by `WITH`, indented 4 spaces under
  `DEFINE THING`: `WITH MODEL`, `WITH ACTION`, `WITH RULE`, `WITH AGENT`, `WITH PANEL`,
  `WITH CONNECTOR <n> WITH TYPE <t>` (or `WITH ROUTE`).
- An action clause's trigger (`ON TOPIC … DO`), `INPUT`, `DO` and `RETURN` sit at the **same
  column as its `WITH ACTION` line**, exactly as under `DEFINE ACTION`.
- `WITH THING <child> OF <Template>` adds one instance of a template. `OF` must name a
  `DEFINE THING TEMPLATE`.
- `DEFINE THING north OF Station` is a root that is one instance; only `WITH PARAM` lines follow.
- Names use letters, digits and `_` only: no spaces, `-` or `.`.

## Params and `{{placeholders}}`

- `WITH PARAM name value` in a template is a default; `WITH PARAM name` alone is required.
  Under `WITH THING … OF T` it passes an argument.
- `{{name}}` is replaced when the Thing expands, also inside quoted strings: `"{{path}}/temp"`.
- Reserved: `{{thing}}` (instance name), `{{parent}}`, `{{path}}` (topic prefix such as
  `Oven/inlet`).
- Single braces `{x}` stay runtime action variables and are never substituted.
- Keep secrets in `GET SECRET` inside clauses, never in params: params are published.

## Names and references

- A child is named `<root>_<instance>_<clause>`: `Oven_inlet_Overheat`.
- Inside a Thing, refer to a sibling clause by its short name (`CALL ACTION Normalize`,
  `USES LLM CONNECTOR Brain`); the broker rewrites it. Topic strings are never rewritten.

## Owned children

A child runs like any entity, but it can only be changed through its Thing. Never call
`add_action`, `broker__create_lot` or a remove tool on a name like `Oven_inlet_Overheat`:
change the `Overheat` clause and redeploy the Thing. `disable_action`, `disable_connector` and
`disable_agent` (and `enable_*`) do work on a child.

## Deploy

`add_thing` (command `-addThing`) adds or updates every Thing in the source as one unit;
`-addThing --dryRun` shows the expanded children without changing anything. A DEFINE AGENT
cannot deploy a Thing: draft it and give it to the user.

## Common mistakes

| WRONG | RIGHT |
| --- | --- |
| `IF {temp} > {limit} THEN` for a param | `IF {temp} > {{limit}} THEN` |
| `DEFINE ACTION` inside a Thing | `WITH ACTION` |
| trigger indented under `WITH ACTION` | trigger at the column of `WITH ACTION` |
| `DEFINE THING Oven OF Sensor` where Sensor is a root | `DEFINE THING TEMPLATE Sensor` |
| `WITH THING inlet-1 OF TempSensor` | `WITH THING inlet1 OF TempSensor` |
| `add_action` on `Oven_inlet_Overheat` | edit the clause, redeploy the Thing |
| `WITH PARAM apiKey "sk-…"` | `GET SECRET "API_KEY"` in the clause body |

Next: `lot-core`, `lot-action`, `lot-model`, `lot-agent` · Full reference: `lot-things-reference`
