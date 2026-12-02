---
name: lot-rule
description: "Writing a DEFINE RULE - ALLOW / DENY on MQTT operations by user, group, client id or topic, priorities, scopes, and topic patterns."
---

# Writing a DEFINE RULE

```
DEFINE RULE <Name> WITH PRIORITY <number> FOR <Scope> [TO TOPIC "<pattern>"]
    IF <condition> THEN
        ALLOW
    ELSE
        DENY
```

- The rule name is bare: `DEFINE RULE "X"` is an error.
- `WITH PRIORITY` and `FOR <Scope>` are required.
- `TO TOPIC` is required for `Publish`, `Subscribe`, `PublishSys`, `SubscribeSys` and
  `PublishPayload`, and an error on every other scope.

## Priority: the lower number wins

| Priority | Use |
| --- | --- |
| `0`–`99` | Reserved for the broker: refused |
| `100`–`999` | Specific allow / deny rules |
| `1000`–`999999` | Broader fallback rules |
| `1000000` | The shipped allow-all rules for Publish, Subscribe and Connect |

Only the matching rules with the lowest number decide. Among those, a DENY beats an ALLOW.
If no rule matches, the broker denies.

## Scopes a user rule can change

`Publish`, `Subscribe`, `Connect`, `ModelManagementCreation`, `ActionManagementRun`, and
`PublishSys` on `$SYS` topics no built-in rule covers. `PublishPayload` checks JSON payloads
against a model. Rules on other scopes (`SystemConfiguration`, `CommandCall`, `*Remove`, …)
deploy but the locked built-in rules always decide them.

## Conditions

```
IF USER IS "admin" THEN
IF USER IN GROUP "operators" THEN
IF USER HAS "AllowedSystemConfiguration" THEN
IF CLIENTID IS "gateway-1" THEN
IF CLIENTID MATCHES REGEX "^gpay[0-9]{15}$" THEN
IF TOPIC EXISTS "devices/" + CLIENTID + "/allowed" THEN
IF GET TOPIC "devices/" + CLIENTID + "/allowed" IS "true" THEN
IF USER IS "admin" OR USER IN GROUP "operators" THEN
```

- Combine with `AND`, `OR`, `NOT`.
- `MATCHES REGEX` needs the word `REGEX`; plain `MATCHES` tests equality. Anchor with `^…$`.
- `USER HAS` flags: `AllowedSystemConfiguration`, `AllowedUserManagement`,
  `AllowedLogManagement`, `AllowedAgentRead`, `AllowedAgentApproval`, `AllowedAgentManagement`.
  Any other name is always false.
- `TOPIC EXISTS` is true only for an MQTT retained message, whatever its value. Add
  `IS "true"` to test the value.
- `TOPIC POSITION n` reads a level of the requested topic: `CLIENTID IS TOPIC POSITION 3`.

## Topic patterns

`+` matches one level, `#` the rest: `sensors/+/data`, `sensors/#`. `a/#` also matches `a`.

## Examples

```
DEFINE RULE AlertPublish WITH PRIORITY 100 FOR Publish TO TOPIC "alerts/#"
    IF USER IS "admin" OR USER IS "supervisor" THEN
        ALLOW
    ELSE
        DENY

DEFINE RULE SensorRead WITH PRIORITY 200 FOR Subscribe TO TOPIC "sensors/#"
    IF USER IN GROUP "sensor-readers" THEN
        ALLOW
    ELSE
        DENY

DEFINE RULE ActionRunners WITH PRIORITY 100 FOR ActionManagementRun
    IF USER IN GROUP "operators" THEN
        ALLOW
    ELSE
        DENY

DEFINE RULE DeviceOwnTree WITH PRIORITY 100 FOR Subscribe TO TOPIC "devices/#"
    IF CLIENTID IS TOPIC POSITION 2 THEN
        ALLOW
    ELSE
        DENY
```

## Payload checks (PublishPayload)

```
DEFINE RULE GuardTelemetry WITH PRIORITY 100 FOR PublishPayload TO TOPIC "devices/+/telemetry"
    IF PAYLOAD IS Telemetry THEN
        ALLOW
    ELSE
        DENY
        PUBLISH TOPIC "quarantine/" + (TOPIC POSITION 2) WITH PAYLOAD
```

`Telemetry` is a deployed `DEFINE MODEL` (see `lot-model`). After `DENY` only `PUBLISH TOPIC` and
`KEEP TOPIC` lines are allowed. `PAYLOAD IS` works only in `FOR PublishPayload`.

## Common mistakes

| WRONG | RIGHT |
| --- | --- |
| `DEFINE RULE "AlertPublish"` | `DEFINE RULE AlertPublish` |
| no `WITH PRIORITY` | `WITH PRIORITY 100` |
| `WITH PRIORITY 10` | `100` or higher (0–99 reserved) |
| `FOR Connect TO TOPIC "x"` | `FOR Connect` (no topic) |
| `FOR Publish` with no `TO TOPIC` | `FOR Publish TO TOPIC "alerts/#"` |
| `IF CLIENTID MATCHES "^gw"` | `IF CLIENTID MATCHES REGEX "^gw"` |
| `MATCHES REGEX "gw[0-9]+"` | `MATCHES REGEX "^gw[0-9]+$"` |
| `IF … THEN ALLOW` alone, expecting other users to fall through | it denies everyone else at that priority: write the `ELSE DENY` |
| `USER HAS "AllowedSubscribe"` | one of the six real flags |

A `Connect` DENY can lock real clients out of the broker: always show a Connect rule to the user
before deploying it. To change an existing rule, remove it first; `add_rule` refuses a name that
exists.

Next: `lot-core`, `lot-model` · Full reference: `lot-rules-reference`
