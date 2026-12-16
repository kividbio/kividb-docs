---
title: "TOPK.LIST"
description: "Gives the items the Top-K sketch at key keeps, the largest count first."
version: "1.3"
command: "TOPK.LIST"
syntax: "TOPK.LIST key [WITHCOUNT]"
group: "top-k"
since: "1.3.0"
arity: -2
flags: ["readonly"]
acl_categories: ["read", "slow", "topk"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
TOPK.LIST key [WITHCOUNT]
```

**Available since:** 1.3.0 · **ACL categories:** `@read`, `@slow`, `@topk`
<!-- generated: end -->
Gives the items the Top-K sketch at `key` keeps, the largest count first.

## Arguments

`WITHCOUNT` gives each item's count after it. The keyword is case-insensitive.

## Reply

- Without `WITHCOUNT`: an array of the items.
- With it: an array of an item and its count, in turn.

Items whose count is 0 are left out, so the list is shorter than `k` until `k` items have been counted. The counts are the sketch's estimates.

## Errors

- `TopK: key does not exist`.
- `WITHCOUNT keyword expected`, for another word.
- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

```
> TOPK.RESERVE trending 3
OK
> TOPK.LIST trending
(empty array)
> TOPK.ADD trending a b c a a b d
1) (nil)
2) (nil)
3) (nil)
4) (nil)
5) (nil)
6) (nil)
7) "c"
> TOPK.LIST trending
1) "a"
2) "b"
3) "d"
> TOPK.LIST trending WITHCOUNT
1) "a"
2) (integer) 3
3) "b"
4) (integer) 2
5) "d"
6) (integer) 1
> TOPK.LIST trending BOTH
(error) WITHCOUNT keyword expected
```
