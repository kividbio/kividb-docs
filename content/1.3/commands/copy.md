---
title: "COPY"
description: "Copies the value at source to destination, with its expiry."
version: "1.3"
command: "COPY"
syntax: "COPY source destination [DB destination-db] [REPLACE]"
group: "generic"
since: "1.1.0"
arity: -3
flags: ["write"]
acl_categories: ["keyspace", "slow", "write"]
history: [{"release": "1.2.1", "change": "acl categories: removed generic"}]
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
COPY source destination [DB destination-db] [REPLACE]
```

**Available since:** 1.1.0 · **ACL categories:** `@keyspace`, `@slow`, `@write`

**History:**

- 1.2.1: acl categories: removed generic
<!-- generated: end -->
Copies the value at `source` to `destination`, with its expiry. `source` is left as it is.

## Options

| Option | Effect |
|---|---|
| `DB destination-db` | Copy into another database. |
| `REPLACE` | Replace `destination` if it exists. |

## Reply

- `1` if the value was copied.
- `0` if `source` does not exist, or `destination` exists and `REPLACE` was not given.

## Examples

```
> SET src v EX 100
OK
> COPY src dst
(integer) 1
> TTL dst
(integer) 100
> COPY src dst
(integer) 0
> COPY src dst REPLACE
(integer) 1
> COPY src other DB 1
(integer) 1
```

## Number arguments

The number after `DB` is read as Redis reads an integer, since 1.3: `+5`, `007`, `-0`, a number with a space around it and `1.0` are refused with `ERR value is not an integer or out of range`, and the command does nothing. Before 1.3, some of these were taken as numbers.

```
> COPY k k2 DB +1
(error) ERR value is not an integer or out of range
```

## In a cluster

In cluster mode there is only database 0: `COPY ... DB n` with another database is refused, as in Redis (`ERR DB index is out of range`), since 1.3.

```
> COPY {t}a {t}b DB 1
(error) ERR DB index is out of range
```
