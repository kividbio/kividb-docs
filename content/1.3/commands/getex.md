---
title: "GETEX"
description: "Returns the string at key and, optionally, changes its expiry."
version: "1.3"
command: "GETEX"
syntax: "GETEX key [EX s | PX ms | EXAT ts | PXAT ts | PERSIST]"
group: "string"
since: "1.1.0"
arity: -2
flags: ["fast", "write"]
acl_categories: ["fast", "string", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
GETEX key [EX s | PX ms | EXAT ts | PXAT ts | PERSIST]
```

**Available since:** 1.1.0 · **ACL categories:** `@fast`, `@string`, `@write`
<!-- generated: end -->
Returns the string at `key` and, optionally, changes its expiry.

## Options

| Option | Effect |
|---|---|
| `EX seconds`, `PX milliseconds` | Expire the key after this long. |
| `EXAT unix-seconds`, `PXAT unix-milliseconds` | Expire the key at this time. |
| `PERSIST` | Remove the key's expiry. |

Without an option, `GETEX` is `GET`. Only one option can be given: two are `ERR syntax error`. A time is checked as [`SET`](set.md) checks it, `EXAT 0` and `PXAT 0` included. An `EXAT` or `PXAT` that has passed deletes the key at once, and the key's keyspace event is `del`, as in Redis. On a key that is not there, it answers `nil` whatever the time. These are since 1.2.1: 1.2.0 read the first option only and passed over the rest.

## Reply

- The value, or `nil` if the key does not exist; a nonexistent key is not created.

## Examples

```
> SET g v EX 100
OK
> GETEX g PERSIST
"v"
> TTL g
(integer) -1
> GETEX g PX 5000
"v"
> PTTL g
(integer) 5000
```

## Number arguments

The time after `EX`, `PX`, `EXAT` and `PXAT` is read as Redis reads an integer, since 1.3: `+5`, `007`, `-0`, a number with a space around it and `1.0` are refused with `ERR value is not an integer or out of range`, and the command does nothing. Before 1.3, some of these were taken as numbers.

```
> GETEX k EX +5
(error) ERR value is not an integer or out of range
```
