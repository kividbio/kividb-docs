---
title: "TOPK.INCRBY"
description: "Adds to the counts of items in the Top-K sketch at key: each item is counted increment times."
version: "1.3"
command: "TOPK.INCRBY"
syntax: "TOPK.INCRBY key item increment [item increment ...]"
group: "top-k"
since: "1.3.0"
arity: -4
flags: ["write"]
acl_categories: ["slow", "topk", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
TOPK.INCRBY key item increment [item increment ...]
```

**Available since:** 1.3.0 · **ACL categories:** `@slow`, `@topk`, `@write`
<!-- generated: end -->
Adds to the counts of items in the Top-K sketch at `key`: each `item` is counted `increment` times.

## Arguments

Pairs of an item and an increment, an integer from 0 to 100,000. An increment of 0 changes no count.

## Reply

An array with one element for each item, as for [`TOPK.ADD`](topk.add.md): the item pushed out of the list, or nil.

Items are taken in order. An item with an increment that is out of range or not an integer is answered with `TopK: increment must be an integer greater or equal to 0 and smaller or equal to 100,000`, and so is every item after it; the items before it were counted. The error text keeps the gap Redis's has in it.

A command may cost at most 8,000,000 steps, an item costing 64 for each row, plus its increment, plus a sixteenth of `k` (eleven increments of 100,000 at depth 7). A larger one is refused before it starts with `TopK: command reached the per-command limit; send fewer items per command`.

## Errors

- `TopK: key does not exist`.
- `WRONGTYPE`, if `key` holds a value of another type.
- The per-command limit and `OOM`, as for [`TOPK.ADD`](topk.add.md).

## Examples

```
> TOPK.RESERVE trending 3
OK
> TOPK.ADD trending a b c
1) (nil)
2) (nil)
3) (nil)
> TOPK.INCRBY trending d 10 z 1
1) "a"
2) "c"
> TOPK.LIST trending WITHCOUNT
1) "d"
2) (integer) 10
3) "b"
4) (integer) 1
5) "z"
6) (integer) 1
> TOPK.INCRBY trending a 5 b -1 c 2
1) "b"
2) (error) TopK: increment must be an integer greater or equal to 0                            and smaller or equal to 100,000
3) (error) TopK: increment must be an integer greater or equal to 0                            and smaller or equal to 100,000
> TOPK.LIST trending WITHCOUNT
1) "d"
2) (integer) 10
3) "a"
4) (integer) 6
5) "z"
6) (integer) 1
```

## Differences from Redis

A `TOPK.INCRBY` with a bad increment before its last item is answered in full here: that item and every one after it carry the error. Redis stops its reply part way, and the client waits for the rest.
