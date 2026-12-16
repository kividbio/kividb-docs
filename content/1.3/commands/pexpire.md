---
title: "PEXPIRE"
description: "Makes key expire after milliseconds."
version: "1.3"
command: "PEXPIRE"
syntax: "PEXPIRE key milliseconds [NX | XX | GT | LT]"
group: "generic"
since: "1.1.0"
arity: -3
flags: ["fast", "write"]
acl_categories: ["fast", "keyspace", "write"]
history: [{"release": "1.2.1", "change": "acl categories: removed generic"}]
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
PEXPIRE key milliseconds [NX | XX | GT | LT]
```

**Available since:** 1.1.0 · **ACL categories:** `@fast`, `@keyspace`, `@write`

**History:**

- 1.2.1: acl categories: removed generic
<!-- generated: end -->
Makes `key` expire after `milliseconds`. It takes the same `NX`, `XX`, `GT` and `LT` conditions as [`EXPIRE`](expire.md).

## Reply

- `1` if the expiry was set; `0` if the key does not exist or the condition was not met.

## Examples

```
> SET a 1
OK
> PEXPIRE a 5000
(integer) 1
> PTTL a
(integer) 5000
```

## Number arguments

`milliseconds` is read as Redis reads an integer, since 1.3: `+5`, `007`, `-0`, a number with a space around it and `1.0` are refused with `ERR value is not an integer or out of range`, and the command does nothing. Before 1.3, some of these were taken as numbers.

```
> PEXPIRE k 007
(error) ERR value is not an integer or out of range
```
