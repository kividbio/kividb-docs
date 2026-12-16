---
title: "BF.MADD"
description: "Adds each of the items to the Bloom filter at key, in order, and makes the filter first if key does not exist (with the same settings as BF.ADD)."
version: "1.3"
command: "BF.MADD"
syntax: "BF.MADD key item [item ...]"
group: "bloom-filter"
since: "1.3.0"
arity: -3
flags: ["write"]
acl_categories: ["bloom", "slow", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
BF.MADD key item [item ...]
```

**Available since:** 1.3.0 · **ACL categories:** `@bloom`, `@slow`, `@write`
<!-- generated: end -->
Adds each of the items to the Bloom filter at `key`, in order, and makes the filter first if `key` does not exist (with the same settings as [`BF.ADD`](bf.add.md)). To choose the filter's parameters, use [`BF.INSERT`](bf.insert.md).

## Reply

- An array with one element per item: `1` if it was added, `0` if the filter says it may have been there (`#t` and `#f` in RESP3).
- An element can be an error instead:
  - `ERR non scaling filter is full`: a filter made with `NONSCALING` has no room for this item. The reply ends there, so it has fewer elements than there were items, and the items after it were not added.
  - `ERR problem inserting into filter`: a filter that scales cannot add another layer. The next item is tried.
  - `ERR command reached the per-command limit for Bloom filters; send fewer items per command`: see below. This item and every one after it are answered with the error, and none was added.

## Per-command limit

A command may look at or set at most 250,000 bits in all, so that one command does not hold up the others for long. A filter of ten layers grown from the defaults takes some 20 bits for a lookup of an item that is not there and 37 for an add, which is some 6,700 adds in one command. A command that reaches the limit stops at the item that would take it over; items before it were added. Replicas and the append-only file get only the items that were added. Send fewer items per command, or several commands. Commands of ordinary size are not affected.

## Errors

- `WRONGTYPE`, if `key` holds a value of another type.
- `ERR filter is too large`, as for [`BF.ADD`](bf.add.md).
- `OOM`, if the filter or a new layer does not fit under `maxmemory` after eviction.

## Examples

```
> BF.MADD tags red green blue
1) (integer) 1
2) (integer) 1
3) (integer) 1
> BF.MADD tags red yellow
1) (integer) 0
2) (integer) 1
> BF.RESERVE fixed 0.01 3 NONSCALING
OK
> BF.MADD fixed a b c d e
1) (integer) 1
2) (integer) 1
3) (integer) 1
4) (error) ERR non scaling filter is full
> BF.CARD fixed
(integer) 3
```

The last reply has four elements for five items: the filter holds three, the fourth was refused and the fifth was not tried.
