---
title: "CMS.MERGE"
description: "Sets the Count-min sketch destination to the sum of the sketches source ..., each counter weighted."
version: "1.3"
command: "CMS.MERGE"
syntax: "CMS.MERGE destination numKeys source [source ...] [WEIGHTS weight [weight ...]]"
group: "count-min-sketch"
since: "1.3.0"
arity: -4
flags: ["movablekeys", "write"]
acl_categories: ["cms", "slow", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CMS.MERGE destination numKeys source [source ...] [WEIGHTS weight [weight ...]]
```

**Available since:** 1.3.0 · **ACL categories:** `@cms`, `@slow`, `@write`
<!-- generated: end -->
Sets the Count-min sketch `destination` to the sum of the sketches `source ...`, each counter weighted. The destination is overwritten, not added to; make it first with [`CMS.INITBYDIM`](cms.initbydim.md) or [`CMS.INITBYPROB`](cms.initbyprob.md) with the width and depth the sources have.

## Arguments

| Argument | Meaning |
|---|---|
| `destination` | The sketch to write. It must exist, and have the width and depth of every source. |
| `numKeys` | The number of sources, at least 1. |
| `source` | The sketches to read, as many as `numKeys`. The destination may be one of them. |
| `WEIGHTS weight ...` | One integer for each source, which its counters are multiplied by. Without it every weight is 1. A weight may be negative. |

Counters are added as 64-bit integers and checked at the end. If a counter would be below 0 or above 2^32 - 1, the command answers `CMS: MERGE overflow` and changes nothing.

A command reads at most 8,388,608 counters (sources times width times depth). A larger one is refused before it starts with `CMS: command reached the per-command limit; send fewer items per command`.

The sources are keys: ACL key patterns apply to them, and in cluster mode they must be in the destination's slot. The command needs read permission on its sources and write permission on its destination.

## Reply

- `OK`.

## Errors

- `CMS: key does not exist`, for a destination or source that does not exist.
- `CMS: width/depth is not equal`.
- `CMS: wrong number of keys`, `CMS: wrong number of keys/weights`, `CMS: Number of keys must be positive` and `CMS: invalid weight value`.
- `CMS: MERGE overflow`.
- `WRONGTYPE`, for a key of another type.
- `OOM`, if the destination has to be copied because a snapshot or a copy shares it, and the copy does not fit under `maxmemory` after eviction.

## Examples

```
> CMS.INITBYDIM a 100 4
OK
> CMS.INITBYDIM b 100 4
OK
> CMS.INITBYDIM total 100 4
OK
> CMS.INCRBY a x 10 y 1
1) (integer) 10
2) (integer) 1
> CMS.INCRBY b x 5 z 7
1) (integer) 5
2) (integer) 7
> CMS.MERGE total 2 a b
OK
> CMS.QUERY total x y z
1) (integer) 15
2) (integer) 1
3) (integer) 7
> CMS.MERGE total 2 a b WEIGHTS 2 3
OK
> CMS.QUERY total x y z
1) (integer) 35
2) (integer) 2
3) (integer) 21
> CMS.MERGE total 2 a b WEIGHTS 1 -1
(error) CMS: MERGE overflow
> CMS.MERGE total 1 nosrc
(error) CMS: key does not exist
> CMS.INITBYDIM narrow 50 4
OK
> CMS.MERGE total 1 narrow
(error) CMS: width/depth is not equal
> CMS.INFO total
1) width
2) (integer) 100
3) depth
4) (integer) 4
5) count
6) (integer) 58
```

## Differences from Redis

Redis's `COMMAND INFO` names only the destination as a key. KiviDB names the sources too, so ACL patterns and cluster slots cover them. Redis checks write or read permission on the destination only; KiviDB needs read on the sources and write on the destination.
