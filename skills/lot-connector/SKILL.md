---
name: lot-connector
description: "Writing a DEFINE CONNECTOR (or DEFINE ROUTE) - the config block per type, ADD EVENT with SOURCE_TOPIC / DESTINATION_TOPIC / QUERY, connector placeholders like {payload.json.x} and {topic.N}, OT ADD MAPPING with ADD TAG, and get_connector_template."
---

# Writing a DEFINE CONNECTOR

A connector links the broker to a database, PLC, API, AI provider or another broker.
`DEFINE ROUTE` is the older spelling of `DEFINE CONNECTOR`; both deploy the same thing.

**First get the template.** Call `get_connector_template("<TYPE>")` (MCP) for the exact config
settings of a type, or `provision_data_source(route_type, name)` to fetch it. For a named
vendor API (Airtable, SAP, Salesforce, …) load `rest-api-connectors`. Remove any
`ADD METADATA` block from a template: it does not parse in a deployed connector.

## Shape

```
DEFINE CONNECTOR <Name> WITH TYPE <TYPE>
    ADD <CONFIG_BLOCK>
        WITH <SETTING> <value>
    ADD EVENT <EventName>
        WITH SOURCE_TOPIC "<topic>"
        WITH DESTINATION_TOPIC "<topic>"
        WITH QUERY "<query>"
```

- Connector, event and mapping names are bare. Values are quoted strings or numbers.
- The config block must match the type:

| Type | Config block | Pattern |
| --- | --- | --- |
| POSTGRESQL, MYSQL, MARIADB, SQLSERVER | `SQL_CONFIG` | config + `ADD EVENT` with `QUERY` |
| MONGODB, OPENSEARCH, CRATEDB, FILE_STORAGE | `MONGODB_CONFIG`, `OPENSEARCH_CONFIG`, … | config + `ADD EVENT` |
| MODBUS_TCP, SIEMENS_S7, OPCUA, ETHERNETIP, ADS | `MODBUS_CONFIG`, `S7_CONFIG`, `OPCUA_CONFIG`, … | config + `ADD MAPPING` with `ADD TAG` |
| REST_API | `REST_API_CONFIG` | config + `ADD EVENT` |
| LLM, MCP | `LLM_CONFIG`, `MCP_CONFIG` | config only |
| MQTT_BRIDGE | `SOURCE_CONFIG` + `DESTINATION_CONFIG` | + `ADD MAPPING` |
| EMAIL | `SMTP_CONFIG` | config + `ADD EVENT` |

- Credentials: `WITH PASSWORD GET SECRET "PG_PASSWORD"`, `WITH SERVER GET ENV "PG_HOST"`.

## Events

An event runs when a message arrives on `SOURCE_TOPIC`, or on a timer with `WITH EVERY 5 SECONDS`.
Results go to `DESTINATION_TOPIC`; a write-only event (an INSERT) can leave it out. A timed
event must have a `DESTINATION_TOPIC`.

```
DEFINE CONNECTOR ProductionDB WITH TYPE POSTGRESQL
    ADD SQL_CONFIG
        WITH SERVER GET ENV "PG_HOST"
        WITH PORT 5432
        WITH DATABASE "factory"
        WITH USERNAME GET ENV "PG_USER"
        WITH PASSWORD GET SECRET "PG_PASSWORD"
    ADD EVENT GetOrders
        WITH SOURCE_TOPIC "orders/query"
        WITH DESTINATION_TOPIC "orders/result"
        WITH QUERY "SELECT * FROM orders WHERE status = '{payload.json.status}'"
    ADD EVENT InsertReading
        WITH SOURCE_TOPIC "sensors/+/store"
        WITH QUERY "INSERT INTO readings (device, value) VALUES ('{topic.2}', {payload.json.value})"
```

## Connector placeholders

Inside `QUERY` and `DESTINATION_TOPIC` strings the **connector** fills single-brace
placeholders. This is different from actions, where `{x}` inside quotes is plain text.

| Placeholder | Value |
| --- | --- |
| `{payload}` | The whole message payload |
| `{payload.json.key}` | A field of a JSON payload |
| `{topic}` / `{topic.N}` | The full topic / level N (from 1) |
| `{timestamp}` | ISO 8601 time; also `{timestamp.unix}`, `{timestamp.unix_ms}` |
| `{fieldName}` | A top-level field of a JSON payload |
| `{env.NAME}` / `{secret.NAME}` | An environment variable / a secret |

- In SQL, put text placeholders in single quotes: `'{payload.json.id}'`. An unquoted one must
  be a number, `true`, `false` or `null`, or the event is refused.
- `WITH DESTINATION_TOPIC "sensors/{topic.2}/result"` sends each result next to its source.

## OT connectors: ADD MAPPING with ADD TAG

PLC points are `ADD TAG` lines inside an `ADD MAPPING`, never a `DEFINE MODEL`.

```
DEFINE CONNECTOR PLC1 WITH TYPE MODBUS_TCP
    ADD MODBUS_CONFIG
        WITH IP "192.168.1.100"
        WITH PORT 502
        WITH SLAVE_ID 1
    ADD MAPPING ReadRegisters
        WITH SOURCE_TOPIC "plc1/read"
        WITH EVERY 1 SECONDS
        ADD TAG "Temperature"
            WITH ADDRESS "0"
            WITH ADDRESS_TYPE "HOLDING_REGISTER"
            WITH DATA_TYPE "INT16"
            WITH SCALING 0.1
```

- Each tag's value is published on `<mapping SOURCE_TOPIC>/<tag name>`: `plc1/read/Temperature`.
  Leave `DESTINATION_TOPIC` off read mappings.
- A writable tag adds `WITH WRITABLE "true"`, `WITH SOURCE_TOPIC "<read topic>"` and
  `WITH DESTINATION_TOPIC "<write topic>"`: publishing to the write topic writes the PLC.
- Modbus tags need `ADDRESS_TYPE` (`HOLDING_REGISTER`, `INPUT_REGISTER`, `COIL`, `DISCRETE_INPUT`).
- To add a point, add a tag and redeploy the whole connector.

## LLM connector

```
DEFINE CONNECTOR Gpt WITH TYPE LLM
    ADD LLM_CONFIG
        WITH PROVIDER "openai"
        WITH MODEL "gpt-5.5"
        WITH API_KEY GET SECRET "OPENAI_API_KEY"
```

`PROVIDER` is `ollama` (default), `openai`, `anthropic`, `gemini` or `compatible`. An agent is
not a connector: see `lot-agent`.

## Deploy and run

- `deploy_lot` or `add_connector` deploys; deploying an existing name updates it.
- `run_connector` with `target` `<Connector>.<Event>` runs an event now and returns its result.
- Health is on `$SYS/Coreflux/Routes/<Name>/status`.

## Common mistakes

| WRONG | RIGHT |
| --- | --- |
| `DEFINE CONNECTOR "ProductionDB"` | `DEFINE CONNECTOR ProductionDB` |
| no `WITH TYPE` | `DEFINE CONNECTOR X WITH TYPE POSTGRESQL` |
| `ADD MONGODB_CONFIG` on a POSTGRESQL connector | the block for the type: `SQL_CONFIG` |
| `ADD METADATA` copied from a template | delete it |
| `WHERE id = {payload.json.id}` with a text id | `WHERE id = '{payload.json.id}'` |
| `ADD TAG` directly under `DEFINE CONNECTOR` | `ADD TAG` inside `ADD MAPPING` |
| a `DEFINE MODEL` for a PLC register | `ADD TAG` on the OT connector |
| reading tag data on `DESTINATION_TOPIC` | `<SOURCE_TOPIC>/<tag name>` |
| writable tag without `DESTINATION_TOPIC` | add the write topic as `DESTINATION_TOPIC` |
| `{topic.0}` | `{topic.1}` (1-based) |
| `DEFINE CONNECTOR A WITH TYPE AGENT` | `DEFINE AGENT A` (see `lot-agent`) |
| MCP `WITH SERVER_ARGUMENTS "mcp gateway run"` | comma-separated: `"mcp, gateway, run"` |

Next: `lot-core`, `lot-model`, `lot-agent`, `rest-api-connectors` · Full reference: `lot-connectors-reference`
