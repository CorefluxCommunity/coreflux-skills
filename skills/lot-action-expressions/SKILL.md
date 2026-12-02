---
name: lot-action-expressions
description: "Expressions inside a LoT action - arithmetic, AS casts, string and math methods, JSON members, FILTER / REPLACE / TRIM, TIMESTAMP and RANDOM."
---

# Expressions in actions

## Arithmetic

`+`, `-`, `*`, `/`, `%`, with parentheses: `SET "f" WITH {c} * 1.8 + 32`.

- Two INTs divide as integers: `10 / 4` is `2`. Write `10.0 / 4`, or read a value `AS DOUBLE`.
- `+` joins text when either side is a STRING, and adds otherwise: payload `4` gives
  `PAYLOAD + 1` = `5` but `PAYLOAD + "1"` = `41`.
- Text that is not a number raises an error in math (`Cannot use 'abc' in math`).
- A NULL in math raises an error; it is never read as 0.

## Casts with AS

`AS INT`, `AS DOUBLE`, `AS BOOL`, `AS STRING`, `AS TIMESTAMP`, `AS OBJECT`, `AS ARRAY`.

```
SET "temp" WITH PAYLOAD AS DOUBLE
SET "count" WITH GET TOPIC "state/count" AS INT
```

- Outside `TRY`, a value that does not convert becomes `0`, `0.0` or `false`.
- Inside `TRY`, or in an action with `ON ERROR`, it raises an error instead.
- A fraction truncates toward zero: `"3.9" AS INT` is `3`.
- `SET "x" WITH NULL` clears a variable. Never write `NULL AS INT`.

## JSON members

```
SET "temp" WITH PAYLOAD.temperature AS DOUBLE
SET "id" WITH PAYLOAD.devices[0].id AS STRING
SET report AS OBJECT = {}
SET report.unit = "celsius"
SET report.temp WITH {temp}
SET "has" WITH report.HAS("unit")
SET "n" WITH report.KEYS.LENGTH
DELETE report.unit
```

- A missing key reads as NULL. `PAYLOAD` is read-only.
- A key spelled like a method, or with a `-`, is quoted: `PAYLOAD."MAX"`, `PAYLOAD."temp-1"`.
- There is no JSON literal with values (`{ "k": {v} }`). Build an object member by member, or
  use `PUBLISH MODEL` (see `lot-action-integrations`).

## String methods

Write the method name in UPPERCASE after a dot. Zero-argument methods have no parentheses.

| Method | Result |
| --- | --- |
| `{s}.UPPER`, `{s}.LOWER`, `{s}.TRIM` | STRING |
| `{s}.LENGTH` | INT |
| `{s}.REPLACE("a", "b")` | STRING, every match replaced |
| `{s}.CONTAINS("x")`, `{s}.STARTS_WITH("x")`, `{s}.ENDS_WITH("x")` | BOOL |
| `{s}.SPLIT(",")` | ARRAY of STRING |
| `{s}.SLICE(0, 3)` | STRING, end excluded |
| `{s}.MATCH("^[0-9]+$")` | BOOL |
| `{s}.EXTRACT("[0-9]+")` | first match, or `""` |

- Methods chain: `{name}.TRIM.UPPER.SLICE(0, 2)`.
- The receiver is `{x}`, `PAYLOAD`, a member (`PAYLOAD.name.UPPER`), a literal or `( … )`.
- `GET TOPIC "t".TRIM` trims the topic name; write `(GET TOPIC "t").TRIM`.
- A lowercase name after a dot is a member: `{x}.trim` reads the key `trim`.

## Math methods and functions

| Method | Example |
| --- | --- |
| `.ABS`, `.CEIL`, `.FLOOR` | `{temp}.ABS` |
| `.ROUND`, `.ROUND(n)` | `{temp}.ROUND(2)` |
| `.CLAMP(min, max)` | `{temp}.CLAMP(0.0, 100.0)` |
| `.SQRT`, `.POW(n)`, `.LOG`, `.LOG10` | `{x}.POW(2)` |
| `.SIN`, `.COS`, `.TAN` (radians) | `{angle}.SIN` |
| `.SIN_DEG`, `.COS_DEG`, `.TAN_DEG` (degrees) | `{deg}.SIN_DEG` |

Functions: `MIN(a, b, …)`, `MAX(a, b, …)`, `ATAN2(y, x)`, `ATAN2_DEG(y, x)`.
Round a sum with parentheses: `({a} + {b}).ROUND(1)`.

## FILTER, REPLACE, TRIM

```
SET "digits" WITH FILTER PAYLOAD USING REGEX "[0-9]+"
SET "clean" WITH REPLACE "\n" WITH " " IN PAYLOAD
SET "text" WITH PAYLOAD TRIM
SET "result" WITH FILTER PAYLOAD USING REGEX "[0-9]+" AND THEN TRIM
```

`TRIM` follows its value (`TRIM PAYLOAD` is wrong). The chain keyword is `AND THEN`.

## Comparisons

`==`, `!=`, `>`, `<`, `>=`, `<=`, `AND`, `OR`, `NOT`, `CONTAINS`, `MATCHES REGEX "pattern"`,
`NOT MATCHES REGEX "pattern"`. `{x} EQUALS NULL` and `{x} EQUALS EMPTY` test for missing values.
Do not compare a number with `TRUE` / `FALSE`.

## TIMESTAMP

```
SET "now" WITH TIMESTAMP "ISO"        // 2026-01-31T14:05:09.123Z
SET "utc" WITH TIMESTAMP "UTC"        // 2026-01-31 14:05:09
SET "unix" WITH TIMESTAMP "UNIX"      // seconds since epoch
SET "ms" WITH TIMESTAMP "UNIX-MS"     // milliseconds since epoch
SET "day" WITH TIMESTAMP "yyyy-MM-dd" // any other text is a date format
```

All times are UTC. On a TIMESTAMP value: `.YEAR`, `.DAY_OF_WEEK` (1 = Monday),
`.FORMAT("yyyy-MM-dd HH:mm")`, `.TO.INT` (Unix milliseconds).

## RANDOM

```
SET "id" WITH RANDOM UUID
SET "roll" WITH RANDOM INT BETWEEN 1 AND 6
SET "val" WITH RANDOM DOUBLE BETWEEN 0.0 AND 1.0
```

Next: `lot-action`, `lot-strings-topics`, `lot-action-integrations` · Full reference: `lot-actions-reference` (sections "Expressions", "String methods", "Math methods")
