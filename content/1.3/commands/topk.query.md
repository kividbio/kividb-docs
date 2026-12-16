---
title: "TOPK.QUERY"
description: "Tells whether each item is among the k items the Top-K sketch at key keeps."
version: "1.3"
command: "TOPK.QUERY"
syntax: "TOPK.QUERY key item [item ...]"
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
TOPK.QUERY key item [item ...]
```

**Available since:** 1.3.0 · **ACL categories:** `@read`, `@slow`, `@topk`
<!-- generated: end -->
Tells whether each item is among the `k` items the Top-K sketch at `key` keeps.

## Reply

An array with one element for each item: `1` if it is in the list, `0` if not (`#t` and `#f` in RESP3). An item that is not in the list is not necessarily rare: it can be one that was pushed out. A command may cost at most 8,000,000 steps, an item costing one plus a sixteenth of `k`; a larger one is refused before it starts with `TopK: command reached the per-command limit; send fewer items per command`.

## Errors

- `TopK: key does not exist`.
- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

```
> TOPK.RESERVE trending 2
OK
> TOPK.ADD trending a a a b b c
1) (nil)
2) (nil)
3) (nil)
4) (nil)
5) (nil)
6) (nil)
> TOPK.QUERY trending a b c z
1) (integer) 1
2) (integer) 1
3) (integer) 0
4) (integer) 0
> TOPK.QUERY nokey a
(error) TopK: key does not exist
```
