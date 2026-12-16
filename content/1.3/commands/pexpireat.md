---
title: "PEXPIREAT"
description: "Makes key expire at a Unix time, in milliseconds."
version: "1.3"
command: "PEXPIREAT"
syntax: "PEXPIREAT key unix-time-milliseconds [NX | XX | GT | LT]"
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
PEXPIREAT key unix-time-milliseconds [NX | XX | GT | LT]
```

**Available since:** 1.1.0 · **ACL categories:** `@fast`, `@keyspace`, `@write`

**History:**

- 1.2.1: acl categories: removed generic
<!-- generated: end -->
Makes `key` expire at a Unix time, in milliseconds. It takes the same `NX`, `XX`, `GT` and `LT` conditions as [`EXPIRE`](expire.md).

## Reply

- `1` if the expiry was set; `0` if the key does not exist or the condition was not met.

## Examples

```
> SET a 1
OK
> PEXPIREAT a 4102444800000
(integer) 1
> PEXPIRETIME a
(integer) 4102444800000
```

## Number arguments

The time is read as Redis reads an integer, since 1.3: `+5`, `007`, `-0`, a number with a space around it and `1.0` are refused with `ERR value is not an integer or out of range`, and the command does nothing. Before 1.3, some of these were taken as numbers.

```
> PEXPIREAT k 007
(error) ERR value is not an integer or out of range
```
