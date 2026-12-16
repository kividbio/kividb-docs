---
title: "TOPK.RESERVE"
description: "Makes an empty Top-K sketch at key, which keeps the topk items added most often."
version: "1.3"
command: "TOPK.RESERVE"
syntax: "TOPK.RESERVE key topk [width depth decay]"
group: "top-k"
since: "1.3.0"
arity: -3
flags: ["fast", "write"]
acl_categories: ["fast", "topk", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
TOPK.RESERVE key topk [width depth decay]
```

**Available since:** 1.3.0 · **ACL categories:** `@fast`, `@topk`, `@write`
<!-- generated: end -->
Makes an empty Top-K sketch at `key`, which keeps the `topk` items added most often. It counts items in a table of `depth` rows of `width` buckets (a HeavyKeeper sketch) and keeps the `topk` largest in a list. See [Top-K](../guides/probabilistic.md#top-k).

## Arguments

| Argument | Meaning |
|---|---|
| `topk` | How many items to keep: 1 to 65,536. |
| `width` | Buckets in a row. Default 8. A wider table tells more items apart. |
| `depth` | Rows. Default 7. |
| `decay` | How strongly a bucket held by one item gives way to another item: above 0 and at most 1. Default 0.9. Each time another item lands in a bucket, the item holding it loses a count with probability `decay` raised to its count, so frequent items hold their buckets and rare ones are pushed out. With `1` nothing is left to chance. |

`width`, `depth` and `decay` are given together or not at all. The defaults suit a small `topk`; for a larger one, or many distinct items, make the table wider: a few times `topk` is a place to start (see [Top-K](../guides/probabilistic.md#top-k)).

A sketch has at most 67,108,864 buckets (512 MiB) and 65,536 rows.

## Reply

- `OK`.

## Errors

- `TopK: key already exists`, if `key` holds a value of any type.
- `TopK: invalid k`, `TopK: invalid width`, `TopK: invalid depth` and `TopK: invalid decay value. must be '<= 1' & '> 0'`.
- `TopK: sketch is too large (at most k 65536, 67108864 buckets and 65536 rows)`.
- The arity error of any command, for `width`, `depth` and `decay` given in part.
- `OOM`, if the sketch does not fit under `maxmemory` after eviction.

## Examples

```
> TOPK.RESERVE trending 3
OK
> TOPK.INFO trending
1) k
2) (integer) 3
3) width
4) (integer) 8
5) depth
6) (integer) 7
7) decay
8) "0.9"
> TOPK.RESERVE trending 5
(error) TopK: key already exists
> TOPK.RESERVE wide 5 2000 5 0.9
OK
> TOPK.INFO wide
1) k
2) (integer) 5
3) width
4) (integer) 2000
5) depth
6) (integer) 5
7) decay
8) "0.9"
> TOPK.RESERVE bad 0
(error) TopK: invalid k
> TOPK.RESERVE bad 5 100 4 1.5
(error) TopK: invalid decay value. must be '<= 1' & '> 0'
> TOPK.RESERVE bad 100000
(error) TopK: sketch is too large (at most k 65536, 67108864 buckets and 65536 rows)
```

## Differences from Redis

Replies and errors are Redis 8.10's. With a `decay` of 1 every answer is Redis's. With a `decay` below 1, which bucket loses a count is left to chance: KiviDB draws it from a generator each sketch keeps and saves with it, so a replica, a replay of the append-only file and a restart end with the same sketch the primary has. The items found are as good as Redis's (the same heavy hitters, within the same error), but the counts are not bit for bit Redis's.
