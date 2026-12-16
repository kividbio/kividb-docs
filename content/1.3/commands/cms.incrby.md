---
title: "CMS.INCRBY"
description: "Adds to the counts of items in the Count-min sketch at key: each item is increased by the increment after it."
version: "1.3"
command: "CMS.INCRBY"
syntax: "CMS.INCRBY key item increment [item increment ...]"
group: "count-min-sketch"
since: "1.3.0"
arity: -4
flags: ["write"]
acl_categories: ["cms", "slow", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CMS.INCRBY key item increment [item increment ...]
```

**Available since:** 1.3.0 · **ACL categories:** `@cms`, `@slow`, `@write`
<!-- generated: end -->
Adds to the counts of items in the Count-min sketch at `key`: each `item` is increased by the `increment` after it.

## Arguments

Pairs of an item and an increment, a non-negative integer. A counter stops at 2^32 - 1 and does not wrap.

## Reply

An array with one element for each item: its count after the increment, which is the smallest of its counters. An item whose count reaches 2^32 - 1 is answered `CMS: INCRBY overflow` instead, and its counters stay at the limit.

A command may visit at most 250,000 counters (items times depth: some 35,000 items for a sketch of depth 7). A command over the limit is refused before it starts with `CMS: command reached the per-command limit; send fewer items per command` and changes nothing. Replication and the append-only file are not held to it.

## Errors

- `CMS: key does not exist`.
- `CMS: Number cannot be negative` and `CMS: Cannot parse number`, for an increment that is negative or not an integer.
- The arity error of any command, for an item without an increment.
- `WRONGTYPE`, if `key` holds a value of another type.
- `OOM`, if the sketch has to be copied because a snapshot or a copy shares it, and the copy does not fit under `maxmemory` after eviction.

## Examples

```
> CMS.INITBYDIM hits 2000 5
OK
> CMS.INCRBY hits /home 3 /about 1
1) (integer) 3
2) (integer) 1
> CMS.INCRBY hits /home 2
1) (integer) 5
> CMS.QUERY hits /home /about /other
1) (integer) 5
2) (integer) 1
3) (integer) 0
> CMS.INFO hits
1) width
2) (integer) 2000
3) depth
4) (integer) 5
5) count
6) (integer) 6
> CMS.INCRBY hits /home -1
(error) CMS: Number cannot be negative
> CMS.INCRBY hits big 4294967295
1) (error) CMS: INCRBY overflow
> CMS.INCRBY hits big 1
1) (error) CMS: INCRBY overflow
> CMS.QUERY hits big
1) (integer) 4294967295
> CMS.INCRBY nokey a 1
(error) CMS: key does not exist
```
