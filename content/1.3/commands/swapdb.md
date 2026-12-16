---
title: "SWAPDB"
description: "Swaps the contents of two databases in one step: every key, with its value and its time to live, moves from db1 to db2 and the other way round."
version: "1.3"
command: "SWAPDB"
syntax: "SWAPDB db1 db2"
group: "generic"
since: "1.1.0"
arity: 3
flags: ["write"]
acl_categories: ["dangerous", "slow", "write"]
history: [{"release": "1.2.1", "change": "acl categories: removed server"}]
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
SWAPDB db1 db2
```

**Available since:** 1.1.0 · **ACL categories:** `@dangerous`, `@slow`, `@write`

**History:**

- 1.2.1: acl categories: removed server
<!-- generated: end -->
Swaps the contents of two databases in one step: every key, with its value and its time to live, moves from `db1` to `db2` and the other way round. Clients connected to either database see the other's keys from then on, without selecting anything. Use it to prepare a dataset in a spare database and then put it in place at once.

`db1` and `db2` are database numbers, from `0` to one less than the [`databases`](../reference/configuration.md#databases) setting (16 by default). Swapping a database with itself changes no data and replies `OK`.

A client blocked on a key, by [`BLPOP`](blpop.md) for example, is woken if the swap brings it a value it can take. A transaction [watching](watch.md) a key of one of the two databases fails at its `EXEC` if the key is in either of them, a key past its time counting as absent, as in Redis. A swap of a database with itself fails none. Since 1.2.1; in 1.2.0, every `SWAPDB` failed every watch, in every database.

## Reply

- `OK`.
- `ERR invalid DB index` for a number that is not one of the databases.

## Examples

```
> SET greeting hello
OK
> SELECT 1
OK
> SET other 1
OK
> SELECT 0
OK
> SWAPDB 0 1
OK
> KEYS *
1) "other"
> SWAPDB 0 16
(error) ERR invalid DB index
```

## In a cluster

In cluster mode there is only database 0, so `SWAPDB` is refused with `ERR SWAPDB is not allowed in cluster mode`, as in Redis, since 1.3. A cluster node also refuses to start with keys outside database 0 (`can't have keys in a DB different than DB 0 when in Cluster mode`); a node that holds some after an upgrade is started once without `cluster-enabled`, its keys are moved to database 0 with `MOVE key 0`, or deleted with `FLUSHDB`, and it is saved (`SAVE`, or `BGREWRITEAOF` with the append-only file on) before it starts as a cluster node again.

```
> SWAPDB 0 1
(error) ERR SWAPDB is not allowed in cluster mode
```
