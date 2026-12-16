---
title: "CF.ADD"
description: "Adds item to the Cuckoo filter at key, and makes the filter first if key does not exist."
version: "1.3"
command: "CF.ADD"
syntax: "CF.ADD key item"
group: "cuckoo-filter"
since: "1.3.0"
arity: 3
flags: ["write"]
acl_categories: ["cuckoo", "slow", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CF.ADD key item
```

**Available since:** 1.3.0 · **ACL categories:** `@cuckoo`, `@slow`, `@write`
<!-- generated: end -->
Adds `item` to the Cuckoo filter at `key`, and makes the filter first if `key` does not exist. An item can be added more than once, and then takes a slot each time; to add it only if it is not there, use [`CF.ADDNX`](cf.addnx.md). See [Cuckoo filters](../guides/probabilistic.md#cuckoo-filters).

A filter made by `CF.ADD` has the parameters of the settings [`cf-initial-size`](../reference/configuration.md#cf-initial-size) (1024 items), [`cf-bucket-size`](../reference/configuration.md#cf-bucket-size), [`cf-max-iterations`](../reference/configuration.md#cf-max-iterations) and [`cf-expansion-factor`](../reference/configuration.md#cf-expansion-factor). It goes to replicas and the append-only file as a [`CF.RESERVE`](cf.reserve.md) that names them all.

## Reply

- `1`, the item was added (in RESP3, `#t`).

## Errors

- `Filter is full`, for a filter that cannot grow (`EXPANSION 0`) and has no room for the item.
- `Maximum expansions reached`, for a filter that already has [`cf-max-expansions`](../reference/configuration.md#cf-max-expansions) sub-filters (32 unless changed).
- `ERR filter is too large`, for a filter that would pass 1 GiB or 99 sub-filters.
- `WRONGTYPE`, if `key` holds a value of another type.
- `OOM`, if what the add allocates does not fit under `maxmemory` after eviction. A new sub-filter is made only when no bucket of the item has a free slot.

## Examples

```
> CF.ADD cart apple
(integer) 1
> CF.ADD cart apple
(integer) 1
> CF.COUNT cart apple
(integer) 2
> CF.RESERVE fixed 4 BUCKETSIZE 2 EXPANSION 0
OK
# item0 to item3 filled the four slots
> CF.ADD fixed item4
(error) Filter is full
> CF.ADD fixed item5
(error) Filter is full
> SET plain 1
OK
> CF.ADD plain x
(error) WRONGTYPE Operation against a key holding the wrong kind of value
```

## Differences from Redis

- Replies and errors are Redis 8.10's.
- With `cf-max-expansions` 1 and a filter that does not exist, Redis makes the filter, refuses the add and keeps the filter; KiviDB refuses the add without making the filter.
