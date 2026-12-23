---
title: "VSIM"
description: "Returns the elements of the vector set at key most similar to a vector, most similar first."
version: "1.3"
command: "VSIM"
syntax: "VSIM key (ELE | FP32 | VALUES num) vector [WITHSCORES] [WITHATTRIBS] [COUNT num] [EPSILON delta] [EF n] [FILTER expr] [FILTER-EF n] [NOTHREAD] [TRUTH]"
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
VSIM key (ELE | FP32 | VALUES num) vector [WITHSCORES] [WITHATTRIBS] [COUNT num] [EPSILON delta] [EF n] [FILTER expr] [FILTER-EF n] [NOTHREAD] [TRUTH]
```

**Available since:** 1.1.0 · **ACL categories:** `@read`, `@slow`, `@vector`
<!-- generated: end -->
Returns the elements of the vector set at `key` most similar to a vector, most similar first. See [Vector sets](../guides/vector-sets.md).

## Options

| Option | Effect |
|---|---|
| `ELE element` | Use an element's vector. |
| `VALUES n x1 ... xn`, `FP32 blob` | Use this vector. |
| `COUNT n` | Return at most `n` elements (10 by default). |
| `WITHSCORES` | Give each element's similarity, from `0` to `1`: `1` is identical. |
| `WITHATTRIBS` | Give each element's attributes; `{}` for one without. |
| `EPSILON d` | Only elements within distance `d`, the distance being 1 minus the score. |
| `EF n` | How many candidates the graph walk keeps, 1 to 1,000,000: more is slower and finds the true nearest more often. |
| `FILTER expr` | Only the elements whose attributes pass `expr`. |
| `FILTER-EF n` | How many candidates a filtered walk looks at before it reads the set from start to end instead. |
| `NOTHREAD`, `TRUTH` | Accepted. |

A set of fewer than 4,096 elements, or one whose graph is not ready, is searched by reading every vector, so the results are exact. A larger set is searched by walking its HNSW graph. Elements with the same score come in name order.

`FILTER` takes an expression over an element's JSON attributes, each named with a leading dot: comparisons (`.size > 2`, `.color == "red"`), `and`, `or`, `not`, arithmetic, `**`, and `in` for a value in an array (`"a" in .tags`, `.year in [2024, 2025]`). An element without an attribute the expression reads does not pass.

## Reply

An array of elements; with `WITHSCORES` or `WITHATTRIBS`, each followed by its score or attributes. Over RESP2 the scores are strings with six decimals, in one flat array, and an element without attributes has `{}`. Since 1.3.1, over RESP3 the reply is Redis's: a map from each element to its score (a double), to its attributes (null if it has none), or to an array of the two. 1.3.0 sent the flat array over RESP3 too, which client libraries written for Redis, such as redis-py 8.1, do not read.

## Errors

- `ERR element not found in set`: an `ELE` that does not exist.
- `ERR Vector dimension mismatch - got 2 but set has 3`: a vector of another size than the set's.
- `ERR syntax error in FILTER expression`: a `FILTER` that is not an expression.
- `ERR invalid COUNT`, `ERR invalid EF`, `ERR invalid EPSILON`: a value out of range.
- `ERR syntax error in VSIM command`: an option it does not know.

Until 1.2.2, an `ELE` that did not exist was `ERR element not found in vector set`.

## Examples

```
> VSIM points VALUES 3 1 0 0 WITHSCORES COUNT 2
1) "a"
2) "1.000000"
3) "b"
4) "0.996942"
> VSIM points ELE c WITHATTRIBS COUNT 1
1) "c"
2) "{\"color\":\"red\",\"size\":3}"
> VSIM points VALUES 3 1 0 0 FILTER '.color == "red"'
1) "c"
> VSIM points ELE nope
(error) ERR element not found in set
> VSIM points VALUES 3 1 0 0 EF 1000001
(error) ERR invalid EF
```

## Scores

With the default `COSINE` distance, `WITHSCORES` gives `(1 + cosine) / 2`, as Redis does: identical vectors score `1`, vectors at right angles `0.5`, and opposite ones `0`. A set made with `DISTANCE L2` scores 1 / (1 + d²), d being the Euclidean distance; one made with `DISTANCE IP` scores by the inner product.
