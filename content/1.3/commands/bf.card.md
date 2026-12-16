---
title: "BF.CARD"
description: "Gives the number of items added to the Bloom filter at key."
version: "1.3"
command: "BF.CARD"
syntax: "BF.CARD key"
group: "bloom-filter"
since: "1.3.0"
arity: 2
flags: ["fast", "readonly"]
acl_categories: ["bloom", "fast", "read"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
BF.CARD key
```

**Available since:** 1.3.0 · **ACL categories:** `@bloom`, `@fast`, `@read`
<!-- generated: end -->
Gives the number of items added to the Bloom filter at `key`.

The count is of the items that were added, not of distinct items: an item for which `BF.ADD` answered `0` because the filter said it was there was not added and is not counted. It is the `Number of items inserted` of [`BF.INFO`](bf.info.md).

## Reply

- An integer, `0` if `key` does not exist.

## Errors

- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

```
> BF.CARD seen
(integer) 0
> BF.MADD seen a b c
1) (integer) 1
2) (integer) 1
3) (integer) 1
> BF.ADD seen a
(integer) 0
> BF.CARD seen
(integer) 3
```
