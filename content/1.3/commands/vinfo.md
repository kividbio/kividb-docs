---
title: "VINFO"
description: "Returns facts about the vector set at key, under Redis 8's names:"
version: "1.3"
command: "VINFO"
syntax: "VINFO key"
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
VINFO key
```

**Available since:** 1.1.0 · **ACL categories:** `@read`, `@slow`, `@vector`
<!-- generated: end -->
Returns facts about the vector set at `key`, under Redis 8's names:

| Field | |
|---|---|
| `quant-type` | How vectors are kept: `f32`, `int8` (`Q8`) or `bin` (`BIN`). |
| `hnsw-m` | The links each element keeps in the graph. |
| `vector-dim` | The dimension of the vectors. |
| `projection-input-dim` | Always 0: `REDUCE` is refused. |
| `size`, `vector-count` | The number of elements. |
| `max-level` | The highest level of the graph; 0 without one. |
| `attributes-count` | The elements that have attributes. |
| `vset-uid`, `hnsw-max-node-uid` | Identifiers of the set and of its graph's last node. |
| `index-type` | `FLAT`, every vector read for each query, or `HNSW`, the graph walked. |
| `graph-state` | `none`, `building`, `ready` or `failed`. |

A set gets a graph from 4,096 elements on, built in the background; until it is `ready`, [`VSIM`](vsim.md) reads every vector. See [Vector sets](../guides/vector-sets.md#large-sets-the-hnsw-graph).

The names are simple strings; over RESP3 the reply is a map. Until 1.2.2 the reply had only `vector-dim`, `vector-count`, `quant-type` (always `f32`), `index-type` and `max-level`.

## Reply

- The fields and their values.
- `nil` if the key does not exist.
- `WRONGTYPE` if the key holds another type.

## Examples

```
> VINFO points
 1) quant-type
 2) f32
 3) hnsw-m
 4) (integer) 16
 5) vector-dim
 6) (integer) 3
 7) projection-input-dim
 8) (integer) 0
 9) size
10) (integer) 3
11) max-level
12) (integer) 0
13) attributes-count
14) (integer) 1
15) vset-uid
16) (integer) 6
17) hnsw-max-node-uid
18) (integer) 0
19) vector-count
20) (integer) 3
21) index-type
22) FLAT
23) graph-state
24) none
```
