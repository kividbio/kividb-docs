---
title: "CMS.INITBYDIM"
description: "Makes an empty Count-min sketch at key, depth rows of width counters."
version: "1.3"
command: "CMS.INITBYDIM"
syntax: "CMS.INITBYDIM key width depth"
group: "count-min-sketch"
since: "1.3.0"
arity: 4
flags: ["fast", "write"]
acl_categories: ["cms", "fast", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CMS.INITBYDIM key width depth
```

**Available since:** 1.3.0 · **ACL categories:** `@cms`, `@fast`, `@write`
<!-- generated: end -->
Makes an empty Count-min sketch at `key`, `depth` rows of `width` counters. A sketch counts how often each item was added, in a fixed amount of memory; its counts can be too high, never too low. See [Count-min sketches](../guides/probabilistic.md#count-min-sketches).

An item is hashed once for every row and counted in that row's counter; its count is the smallest of its counters. Wider rows make fewer items share a counter, so counts are closer; more rows make it less likely that all of an item's counters are shared. The sketch takes `width × depth × 4` bytes.

## Arguments

| Argument | Meaning |
|---|---|
| `width` | Counters in a row. A positive integer. |
| `depth` | Rows. A positive integer. |

A sketch has at most 134,217,728 counters (512 MiB) in all and 65,536 rows.

## Reply

- `OK`.

## Errors

- `CMS: key already exists`, if `key` holds a value of any type.
- `CMS: invalid width` and `CMS: invalid depth`, for a number that is not positive or not a number.
- `CMS: sketch is too large (at most 134217728 counters and 65536 rows)`.
- `OOM`, if the sketch does not fit under `maxmemory` after eviction.

## Examples

```
> CMS.INITBYDIM hits 2000 5
OK
> CMS.INFO hits
1) width
2) (integer) 2000
3) depth
4) (integer) 5
5) count
6) (integer) 0
> CMS.INITBYDIM hits 10 2
(error) CMS: key already exists
> CMS.INITBYDIM bad 0 5
(error) CMS: invalid width
> CMS.INITBYDIM huge 100000000 5
(error) CMS: sketch is too large (at most 134217728 counters and 65536 rows)
> MEMORY USAGE hits
(integer) 40248
```

## Differences from Redis

Replies and errors are Redis 8.10's. A sketch has size limits Redis does not have.
