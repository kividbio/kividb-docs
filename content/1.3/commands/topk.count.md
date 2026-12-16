---
title: "TOPK.COUNT"
description: "Gives the count the Top-K sketch at key holds for each item, from its buckets."
version: "1.3"
command: "TOPK.COUNT"
syntax: "TOPK.COUNT key item [item ...]"
group: "top-k"
since: "1.3.0"
arity: -3
flags: ["readonly"]
acl_categories: ["read", "slow", "topk"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
TOPK.COUNT key item [item ...]
```

**Available since:** 1.3.0 · **ACL categories:** `@read`, `@slow`, `@topk`
<!-- generated: end -->
Gives the count the Top-K sketch at `key` holds for each item, from its buckets.

## Reply

An array with one integer for each item. The count is the largest of the item's buckets that the item holds; it is an estimate, and can be low for an item whose buckets were taken by others. As in Redis, it is `0` for an item that is in the list when its buckets count less than the least item kept, and `0` for an item that was never counted. Use [`TOPK.LIST`](topk.list.md) with `WITHCOUNT` for the counts of the items kept. A command may cost at most 8,000,000 steps, an item costing the sketch's depth plus one plus a sixteenth of `k`; a larger one is refused before it starts with `TopK: command reached the per-command limit; send fewer items per command`.

## Errors

- `TopK: key does not exist`.
- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

```
> TOPK.RESERVE trending 3
OK
> TOPK.ADD trending a b c a a b d
1) (nil)
2) (nil)
3) (nil)
4) (nil)
5) (nil)
6) (nil)
7) "c"
> TOPK.COUNT trending a b c d z
1) (integer) 3
2) (integer) 2
3) (integer) 1
4) (integer) 1
5) (integer) 0
```
