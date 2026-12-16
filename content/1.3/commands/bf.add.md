---
title: "BF.ADD"
description: "Adds item to the Bloom filter at key, and makes the filter first if key does not exist."
version: "1.3"
command: "BF.ADD"
syntax: "BF.ADD key item"
group: "bloom-filter"
since: "1.3.0"
arity: 3
flags: ["write"]
acl_categories: ["bloom", "slow", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
BF.ADD key item
```

**Available since:** 1.3.0 · **ACL categories:** `@bloom`, `@slow`, `@write`
<!-- generated: end -->
Adds `item` to the Bloom filter at `key`, and makes the filter first if `key` does not exist. See [Bloom filters](../guides/probabilistic.md#bloom-filters).

A filter made by `BF.ADD` takes its parameters from the settings [`bf-initial-size`](../reference/configuration.md#bf-initial-size) (100 items), [`bf-error-rate`](../reference/configuration.md#bf-error-rate) (0.01) and [`bf-expansion-factor`](../reference/configuration.md#bf-expansion-factor) (2). The command goes to replicas and the append-only file naming what it took, so a replica or a replay with other settings makes the same filter.

When the layer in use holds as many items as its capacity, the filter adds a layer (see [`BF.RESERVE`](bf.reserve.md)).

## Reply

- `1` if the item was added, `0` if the filter says it may have been there already (in RESP3, `#t` and `#f`). An item is never reported as already there unless every one of its bits was set, which is the case for items added before and for the false positives the error rate allows: an add answered `0` for an item that was never added is not stored.

## Errors

- `WRONGTYPE`, if `key` holds a value of another type. A key that holds another probabilistic type is `WRONGTYPE` too.
- `ERR non scaling filter is full`, for a filter made with `NONSCALING` that holds its capacity.
- `ERR problem inserting into filter`, for a filter that cannot add another layer because its error rate would be too small.
- `ERR filter is too large`, if the filter would pass [`bloom-max-filter-bytes`](../reference/configuration.md#bloom-max-filter-bytes) or 65,536 hashes over all its layers.
- `OOM`, if the new layer does not fit under `maxmemory` after eviction.

## Examples

```
> BF.ADD seen alice
(integer) 1
> BF.ADD seen alice
(integer) 0
> BF.EXISTS seen alice
(integer) 1
> BF.INFO seen CAPACITY
1) (integer) 100
> SET plain 1
OK
> BF.ADD plain alice
(error) WRONGTYPE Operation against a key holding the wrong kind of value
```

With `CONFIG SET bf-initial-size` a filter made by `BF.ADD` takes another capacity:

```
> CONFIG SET bf-initial-size 2000
OK
> BF.ADD roomy x
(integer) 1
> BF.INFO roomy CAPACITY
1) (integer) 2000
> CONFIG SET bf-initial-size 100
OK
```

## Differences from Redis

- Replies and errors are Redis 8.10's.
- `BF.ADD` sends no keyspace event other than `new`, when it made the key, as in Redis 8.10.
