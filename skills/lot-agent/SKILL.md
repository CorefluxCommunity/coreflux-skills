---
name: lot-agent
description: "Writing a DEFINE AGENT - the TYPE LLM connector it runs on, required clauses, ADD TOOL grants scoped to topics or targets, delegation, and calling it from an action with CALL AGENT."
---

# Writing a DEFINE AGENT

An agent is its own entity, not a connector. It runs on a `TYPE LLM` connector and can do
nothing until `ADD TOOL` grants a tool.

```
DEFINE CONNECTOR Gpt WITH TYPE LLM
    ADD LLM_CONFIG
        WITH PROVIDER "openai"
        WITH MODEL "gpt-5.5"
        WITH API_KEY GET SECRET "OPENAI_API_KEY"

DEFINE AGENT LineAssistant
    USES LLM CONNECTOR Gpt
    WITH DESCRIPTION "Answers questions about production line 1"
    WITH DEFAULT_USER "line1-agent"
    WITH SYSTEM_PROMPT "You watch line 1. Answer from live data and say when data is stale."
    WITH INTERACTION_TOPIC "agents/line1"
    ADD TOOL "mqtt_read"
        WITH TOPICS "lines/1/#"
    ADD TOOL "mqtt_write"
        WITH TOPICS "reports/line1/#"
        WITH LEVEL "write"
```

Deploy the LLM connector first, then the agent (`add_agent`, or `deploy_lot` with both).

## Rules

- `DEFINE AGENT <Name>`: bare name.
- `USES LLM CONNECTOR <name>` is the first body line, bare. Model, provider and key live on
  that connector, never on the agent.
- `WITH DEFAULT_USER "<user>"` is required: the broker user that runs tasks started by an
  action. The user must already exist.
- Text values are quoted; numbers are not. Indent 4 spaces; `ADD TOOL` settings 4 more.

## Main clauses

| Clause | Meaning |
| --- | --- |
| `WITH DESCRIPTION "…"` | What the agent is for |
| `WITH SYSTEM_PROMPT "…"` | Its instructions |
| `WITH INTERACTION_TOPIC "t"` | Chat over MQTT on `t/<session>/ask` and `t/<session>/response` |
| `WITH AGENTS "A, B"` | Peers it may delegate to |
| `WITH AGENT_MODE "insight"` | Read-only: no writing tool at all |
| `WITH MAX_ITERATIONS 10` | Tool calls per run |
| `WITH LONG_TERM_MEMORY "individual"` | Memory across sessions |
| `WITH SKILLS "a, b"` | Stored skills it attaches |
| `WITH HUB_VISIBLE "true"` | Show it in the Hub chat picker |

## ADD TOOL grants

| Tool | Scope |
| --- | --- |
| `mqtt_read` | `WITH TOPICS "a/#, b/+"` (required) |
| `mqtt_write` | `WITH TOPICS` (required) |
| `lot_read` | `WITH TARGET "action"` (optional) |
| `lot_write` | `WITH TARGET "action, rule"` |
| `action_run` | `WITH TARGET "<action>"` |
| `connector_run` | `WITH TARGET "<connector>.<event>"` |
| `connector_query` | `WITH TARGET "<connector>"` |
| `mcp` | `WITH TARGET "<McpConnector>.<tool>"` or `"<McpConnector>.*"` |

- A writing tool waits for a person to approve each call (`LEVEL "write_confirm"`, the default).
  Add `WITH LEVEL "write"` only for unattended writes.
- `TOPICS` only on the MQTT tools, `TARGET` only on the others, `LEVEL` only on writing tools.
- A grant is not a permission: each call is also checked against the user's ACL.
- Grant the least the task needs. See `create-agent` for designing one.

## Calling an agent from an action

```
DEFINE ACTION TriageAlert
ON TOPIC "alerts/raw/+" DO
    CALL AGENT "AlertAnalyst.execute"
        WITH (task = PAYLOAD, session_id = TOPIC POSITION 3)
        RETURN AS {verdict}
    PUBLISH TOPIC "alerts/triaged" WITH {verdict}
```

The name is one string, `"Agent.method"`: `execute` (takes `task`, optional `session_id`) or
`clear_history`. A failure comes back as JSON with `success` false.

## Common mistakes

| WRONG | RIGHT |
| --- | --- |
| `DEFINE CONNECTOR A WITH TYPE AGENT` | `DEFINE AGENT A` + `USES LLM CONNECTOR <llm>` |
| `WITH MODEL "gpt-5.5"` on the agent | on the `TYPE LLM` connector |
| no `WITH DEFAULT_USER` | `WITH DEFAULT_USER "line1-agent"` |
| `ADD TOOL "mqtt_read"` with no `TOPICS` | `WITH TOPICS "lines/1/#"` |
| `mqtt_write` without `LEVEL`, expecting unattended writes | `WITH LEVEL "write"` |
| `CALL AGENT "Planner" METHOD "execute"` | `CALL AGENT "Planner.execute"` |
| `CALL AGENT … WITH (…) RETURN AS {r}` on one line | `WITH` and `RETURN AS` on indented lines |
| deploying with `add_connector` | `add_agent` |

Next: `lot-core`, `lot-connector`, `lot-action-integrations`, `create-agent` · Full reference: `lot-agents-reference`
