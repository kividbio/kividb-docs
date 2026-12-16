---
title: "VLINKS"
description: "Returns an element's neighbours, level by level: the elements it links to in the set's HNSW graph."
version: "1.3"
command: "VLINKS"
syntax: "VLINKS key element [WITHSCORES]"
group: "vector-set"
since: "1.1.0"
arity: -2
flags: ["readonly"]
acl_categories: ["read", "slow", "vector"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
VLINKS key element [WITHSCORES]
```

**Available since:** 1.1.0 · **ACL categories:** `@read`, `@slow`, `@vector`
<!-- generated: end -->
Returns an element's neighbours, level by level: the elements it links to in the set's HNSW graph. A set with no graph (fewer than 4,096 elements, or one still being built) answers with one level, the element's nearest `2·M` elements, found by comparing vectors. See [Vector sets](../guides/vector-sets.md#large-sets-the-hnsw-graph).

`WITHSCORES` gives each neighbour's similarity, scored as [`VSIM`](vsim.md#scores) scores it, at full precision: strings of up to 17 significant digits, or, over RESP3, a map from each neighbour to a double. Nothing may follow `WITHSCORES`.

Until 1.2.2, the scores were written with six decimals.

## Reply

- An array of levels, each an array of elements, or with `WITHSCORES` of elements and scores.
- `nil` if the key or the element does not exist.
- `WRONGTYPE` if the key holds another type.

## Errors

- `ERR wrong number of arguments for 'vlinks' command`: anything after `WITHSCORES`.

## Examples

```
> VLINKS points a
1) 1) "b"
   2) "c"
> VLINKS points a WITHSCORES
1) 1) "b"
   2) "0.996941864490509"
   3) "c"
   4) "0.5"
> VLINKS points nope
(nil)
> VLINKS points a WITHSCORES FOO
(error) ERR wrong number of arguments for 'vlinks' command
```
