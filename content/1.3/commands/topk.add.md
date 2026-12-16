---
title: "TOPK.ADD"
description: "Adds items to the Top-K sketch at key, counting each once, in order."
version: "1.3"
command: "TOPK.ADD"
syntax: "TOPK.ADD key item [item ...]"
group: "top-k"
since: "1.3.0"
arity: -3
flags: ["write"]
acl_categories: ["slow", "topk", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
TOPK.ADD key item [item ...]
```

**Available since:** 1.3.0 · **ACL categories:** `@slow`, `@topk`, `@write`
<!-- generated: end -->
Adds items to the Top-K sketch at `key`, counting each once, in order.

## Reply

An array with one element for each item: the item that this one pushed out of the list of the `k` largest, or nil if none was pushed out. A command may cost at most 8,000,000 steps, an item costing 64 for each row of the sketch, plus 1, plus a sixteenth of `k` (some 17,000 items at the default size); a larger one is refused before it starts with `TopK: command reached the per-command limit; send fewer items per command`. Replication and the append-only file are not held to it.

## Errors

- `TopK: key does not exist`.
- `WRONGTYPE`, if `key` holds a value of another type.
- `TopK: command reached the per-command limit; send fewer items per command`.
- `OOM`, if the sketch has to be copied because a snapshot or a copy shares it, and the copy does not fit under `maxmemory` after eviction.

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
> TOPK.LIST trending WITHCOUNT
1) "a"
2) (integer) 3
3) "b"
4) (integer) 2
5) "d"
6) (integer) 1
> TOPK.ADD nokey a
(error) TopK: key does not exist
```

The last of the seven items, `d`, pushed `c` out of the list: `a` and `b` had been counted more often. Items are binary-safe; Redis cuts an item in a reply at its first zero byte, KiviDB does not.
