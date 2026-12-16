---
title: "MOVE"
description: "Moves key to database db."
version: "1.3"
command: "MOVE"
syntax: "MOVE key db"
group: "generic"
since: "1.1.0"
arity: 3
flags: ["write"]
acl_categories: ["keyspace", "slow", "write"]
history: [{"release": "1.2.1", "change": "acl categories: removed generic"}]
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
MOVE key db
```

**Available since:** 1.1.0 · **ACL categories:** `@keyspace`, `@slow`, `@write`

**History:**

- 1.2.1: acl categories: removed generic
<!-- generated: end -->
Moves `key` to database `db`.

## Reply

- `1` if the key was moved.
- `0` if the key does not exist, or `db` already has a key of that name; then nothing changes.

## Examples

```
> SET m v
OK
> MOVE m 1
(integer) 1
> MOVE m 1
(integer) 0
```

## Number arguments

The database number is read as Redis reads an integer, since 1.3: `+5`, `007`, `-0`, a number with a space around it and `1.0` are refused with `ERR value is not an integer or out of range`, and the command does nothing. Before 1.3, some of these were taken as numbers.

```
> MOVE k +1
(error) ERR value is not an integer or out of range
```

## In a cluster

In cluster mode there is only database 0, so `MOVE` is refused with `ERR MOVE is not allowed in cluster mode`, as in Redis, since 1.3. A cluster node also refuses to start with keys outside database 0 (`can't have keys in a DB different than DB 0 when in Cluster mode`); a node that holds some after an upgrade is started once without `cluster-enabled`, its keys are moved to database 0 with `MOVE key 0`, or deleted with `FLUSHDB`, and it is saved (`SAVE`, or `BGREWRITEAOF` with the append-only file on) before it starts as a cluster node again.

```
> MOVE user:7 1
(error) ERR MOVE is not allowed in cluster mode
```
