---
title: "MIGRATE"
description: "Moves keys to another server: each is serialised, restored on the server at host port in database db, with its time to live, and deleted here once the other server has acknowledged it."
version: "1.3"
command: "MIGRATE"
syntax: "MIGRATE host port key|\"\" db timeout [COPY] [REPLACE] [AUTH password | AUTH2 username password] [KEYS key [key ...]]"
group: "cluster"
since: "1.1.0"
arity: -6
flags: ["movablekeys", "write"]
acl_categories: ["dangerous", "keyspace", "slow", "write"]
history: [{"release": "1.2.1", "change": "flags: added write; removed readonly; acl categories: added write; removed generic, read"}]
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
MIGRATE host port key|"" db timeout [COPY] [REPLACE] [AUTH password | AUTH2 username password] [KEYS key [key ...]]
```

**Available since:** 1.1.0 · **ACL categories:** `@dangerous`, `@keyspace`, `@slow`, `@write`

**History:**

- 1.2.1: flags: added write; removed readonly; acl categories: added write; removed generic, read
<!-- generated: end -->
Moves keys to another server: each is serialised, restored on the server at `host port` in database `db`, with its time to live, and deleted here once the other server has acknowledged it. One key is given as `key`; several are given after `KEYS`, with `""` in place of `key`. `timeout` is in milliseconds.

| Option | Effect |
|---|---|
| `COPY` | Keep the keys here. |
| `REPLACE` | Overwrite keys that exist on the other server. |
| `AUTH password` | Log in to the other server. |
| `AUTH2 username password` | Log in to the other server as `username`. |

In a cluster, this is the third step of moving a slot by hand: see [`CLUSTER SETSLOT`](cluster-setslot.md).

It deletes the keys it moves, so it is a write command, in `@write`, as in Redis: a user with read-only key rights (`%R~*`), or with `+@read` alone, gets `NOPERM`, and `min-replicas-to-write`, the out-of-memory refusal and [`aof-ack-after-write`](../reference/configuration.md#aof-ack-after-write) apply to it. That is so since 1.2.1.

A key's name is any bytes: since 1.2.1 it moves a key that is not UTF-8, which 1.2.0 skipped while answering `OK`. A 1.2.0 server refuses such a key, so `MIGRATE` to it fails, and the key stays here.

## What can be moved

`MIGRATE` sends each key as a `DUMP` payload and the other server takes it as `RESTORE` does. Between KiviDB servers every type moves, vector sets (every quantization) and time series included, and so do Bloom, Cuckoo, Count-min, Top-K and t-digest sketches, since 1.3. A time series keeps its samples, labels, retention, chunk size and duplicate policy, but not its compaction rules: run `TS.CREATERULE` again on the other server. To a KiviDB 1.3 server from Redis 8.12 or Valkey, the payload is read in each encoding 8.12 writes, a sorted set in its `btree` encoding included; see [`RESTORE`](restore.md) for the two 8.12 types it refuses (a roaring bitmap, and a set whose members have their own time to live). Before 1.3, payloads of 8.12 (RDB version 17) were refused.

## The connection

`MIGRATE` keeps its connection to the target for 10 seconds and sends the next `MIGRATE` to the same target over it, if that has the same `AUTH` or `AUTH2` and TLS setup, as Redis does: a resharding that sends one `MIGRATE` per batch of keys opens one connection, not one for each. At most 16 are kept. A connection that meets an error or a timeout is closed. A kept connection stays with the address its host name had when it opened, so if DNS moves the target, `MIGRATE`s go to the old address until the connection has been idle for 10 seconds. Before 1.3, every call opened a new connection and closed it again, and a resharding left one socket in `TIME_WAIT` on the source for every batch.

## Reply

- `OK`.
- `NOKEY` when none of the keys exist, and for `KEYS` followed by nothing.
- `ERR Target instance replied with error: BUSYKEY Target key name already exists.`, without `REPLACE`.

## Examples

```
> MIGRATE 127.0.0.1 6380 user:7 0 5000
OK
> MIGRATE 127.0.0.1 6380 "" 0 5000 KEYS m1 m2
OK
> MIGRATE 127.0.0.1 6380 "" 0 5000
OK
> MIGRATE 127.0.0.1 6380 "" 0 5000 KEYS
NOKEY
> MIGRATE 127.0.0.1 6380 nokey 0 5000
NOKEY
```

While `MIGRATE` moves keys, a write to one of them waits until it is done, as in Redis, and a transaction (`MULTI`/`EXEC`) that names one gets `TRYAGAIN`. A `MIGRATE` that answers `TRYAGAIN` itself deletes, on the destination, the copies of the keys it kept, and says so, so that a key is never left on both nodes. Before 1.2, a write to a key being moved made the `MIGRATE` answer `TRYAGAIN`, and `redis-cli --cluster reshard` stopped under writes. See [Cluster](../guides/cluster.md#adding-a-master-and-moving-slots).

In a cluster, a key `MIGRATE` is moving is held whatever its hash tag, since 1.3: from before `MIGRATE` reads it until it has deleted it here, a client's write to it waits, a script that declares it waits, and a transaction that names it gets `TRYAGAIN`. With [`lua-parallel-scripts`](../reference/configuration.md#lua-parallel-scripts), `MIGRATE` also takes the locks of its keys' hash tags until the keys are deleted (`MIGRATE ... COPY` takes the locks only), and a script that runs beside others under one of those tags is waited for first. A script that runs beside others cannot run `MIGRATE`: it fails with an error, as `KEYS` does there; a script that runs alone can. See [Parallel scripts](../guides/parallel-scripts.md#what-a-script-beside-others-may-not-do).

`MIGRATE` is a write, so [`CLIENT PAUSE`](client-pause.md) holds it, also one that was on its way when the pause was set: it is answered after the pause ends, and moves nothing before. With the pause set to 2 seconds, `MIGRATE 127.0.0.1 7503 pz 0 5000` of a key took 2002 ms and answered `OK`.

An empty key name with nothing after `timeout`, `MIGRATE host port "" db timeout`, moves the key named `""`, and its ACL key rights are checked. Before 1.3 it was a syntax error. `KEYS` with no key after it answers `NOKEY`.
