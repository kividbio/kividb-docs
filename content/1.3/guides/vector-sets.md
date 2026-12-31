---
title: "Vector sets"
description: "Store embeddings in a vector set and find the nearest ones with VSIM: attributes and filters, Q8 and BIN quantization, and the HNSW graph KiviDB builds for large sets."
version: "1.3"
weight: 62
---

A vector set is a key that holds named elements, each with a vector and, optionally, a JSON object of attributes. [`VSIM`](../commands/vsim.md) returns the elements whose vectors are nearest to a vector or to another element, ranked by cosine similarity. The commands are Redis 8's `V*` commands, and a client that speaks them works unchanged.

A vector set needs no schema and no index to create: the first [`VADD`](../commands/vadd.md) makes the key. When the vectors belong to documents that are also searched by their words, tags or numbers, a [search index](search.md#vector-search) with a `VECTOR` field is the better fit.

## Adding elements

```
> VADD words VALUES 3 1 0 0 apple SETATTR '{"kind":"fruit","year":2020}'
(integer) 1
> VADD words VALUES 3 0.9 0.1 0 pear SETATTR '{"kind":"fruit","year":2023}'
(integer) 1
> VADD words VALUES 3 0 1 0 car SETATTR '{"kind":"vehicle","year":2021}'
(integer) 1
> VADD words FP32 <3 floats> bus
(integer) 1
> VADD words VALUES 3 0.1 0.9 0.1 bus
(integer) 0
```

`VALUES n` gives the vector as `n` numbers; `FP32` as one binary value of little-endian 32-bit floats (`<3 floats>` above, 12 bytes), which is shorter to send and to parse. `VADD` replies 1 for a new element and 0 when it replaces an element's vector. Every vector of a set has the set's dimension, fixed by the first one; a component that is not a number, such as `nan`, is refused. A set kept as 32-bit floats accepts `inf` (`VEMB` returns it), but while it holds such a vector `VSIM` on the set replies with an empty array, until `VREM` removes it; a `Q8` set refuses `inf`.

```
> VCARD words
(integer) 4
> VDIM words
(integer) 3
> VISMEMBER words apple
(integer) 1
> VEMB words pear
1) "0.8999999761581421"
2) "0.10000000149011612"
3) "0"
```

[`VEMB`](../commands/vemb.md) returns the stored vector as doubles, so a 32-bit float shows its full value. [`VRANGE`](../commands/vrange.md) lists elements in name order, [`VRANDMEMBER`](../commands/vrandmember.md) picks some at random, and [`VREM`](../commands/vrem.md) removes one; a set whose last element is removed is deleted.

## Finding the nearest

```
> VSIM words VALUES 3 1 0 0 WITHSCORES COUNT 3
1) "apple"
2) "1.000000"
3) "pear"
4) "0.996942"
5) "bus"
6) "0.554882"
> VSIM words ELE apple COUNT 2
1) "apple"
2) "pear"
```

The query is a vector (`VALUES` or `FP32`) or an element of the set (`ELE`), whose own vector is used, so the element itself comes first. `COUNT` (10 by default) caps the results. The score is the cosine similarity mapped to 0..1: 1 for the same direction, 0.5 for a right angle, 0 for the opposite. `EPSILON d` keeps only the results within distance `d`, the distance being 1 minus the score:

```
> VSIM words VALUES 3 1 0 0 WITHSCORES EPSILON 0.2
1) "apple"
2) "1.000000"
3) "pear"
4) "0.996942"
```

Results with the same score come in name order. Scores are written with six decimals, as a flat list of names and scores, over RESP3 as well:

```
> HELLO 3
...
> VSIM words VALUES 3 1 0 0 WITHSCORES COUNT 2
1) "apple"
2) "1.000000"
3) "pear"
4) "0.996942"
```

[`VLINKS`](../commands/vlinks.md) shows an element's neighbours: those it links to in the graph, or, in a set too small for one, its nearest `2·M` elements, with their scores at full precision:

```
> VLINKS words apple WITHSCORES
1) 1) "pear"
   2) "0.996941864490509"
   3) "bus"
   4) "0.5548821687698364"
   5) "car"
   6) "0.5"
```

## Attributes and filters

`SETATTR` on `VADD`, or [`VSETATTR`](../commands/vsetattr.md) later, gives an element a JSON object; [`VGETATTR`](../commands/vgetattr.md) reads it back, and `VSETATTR key element ""` removes it. A `VADD` of an element that is in the set keeps its attributes, since 1.3.3, unless it has a `SETATTR`; `SETATTR ""` there removes them.

```
> VGETATTR words apple
"{\"kind\":\"fruit\",\"year\":2020}"
> VSETATTR words bus '{"kind":"vehicle","year":2019}'
(integer) 1
```

Removing an element removes its attributes too:

```
> VREM words bus
(integer) 1
> VRANGE words - +
1) "apple"
2) "car"
3) "pear"
```

`FILTER` keeps the results whose attributes satisfy an expression: `.field` reads an attribute; the operators are `==`, `!=`, `<`, `<=`, `>`, `>=`, `and`, `or`, `not`, `in` (against a list such as `["drama", "news"]`) and arithmetic (`.year - 2000 > 22`). An element without the attribute does not match.

```
> VSIM words VALUES 3 1 0 0 FILTER '.kind == "fruit" and .year > 2021' WITHATTRIBS
1) "pear"
2) "{\"kind\":\"fruit\",\"year\":2023}"
> VSIM words VALUES 3 1 0 0 FILTER '.year >= 2020' WITHSCORES
1) "apple"
2) "1.000000"
3) "pear"
4) "0.996942"
5) "car"
6) "0.500000"
```

`WITHATTRIBS` adds each result's attributes; an element without attributes gets `{}`. On a large set, a filter that few elements pass can mean many graph steps per result: `FILTER-EF n` bounds how many candidates the search looks at, and past it the search reads the set from start to end instead, so a selective filter still gets its `COUNT` results.

## Quantization: `Q8` and `BIN`

By default each component is kept as a 32-bit float. Two options, given after the element name on the `VADD` that creates the set, keep less:

| Option | Each component | Memory for the vectors | Scores |
|---|---|---|---|
| none, or `NOQUANT` | 32-bit float | 4 bytes a dimension | exact |
| `Q8` | 8-bit integer, scaled per vector | 1 byte a dimension | close to exact |
| `BIN` | its sign, one bit | 1 bit a dimension | coarse: suited to re-ranking afterwards |

```
> VADD emb VALUES 4 1 0.5 -0.25 0 a Q8
(integer) 1
> VADD emb VALUES 4 0.9 0.6 -0.2 0.1 b
(integer) 1
> VEMB emb a
1) "1"
2) "0.5039370059967041"
3) "-0.25196850299835205"
4) "0"
> VSIM emb VALUES 4 1 0.5 -0.25 0 WITHSCORES
1) "a"
2) "1.000000"
3) "b"
4) "0.995316"
> VADD bits VALUES 4 1 -2 3 -4 a BIN
(integer) 1
> VEMB bits a
1) "1"
2) "-1"
3) "1"
4) "-1"
```

The set keeps the type it is created with, and [`VINFO`](../commands/vinfo.md) shows it as `quant-type`: `f32`, `int8` or `bin`. A later `VADD` that names another type is refused; one that names none takes the set's. `VEMB` gives a quantized vector back as the numbers it now stands for, and `VEMB ... RAW` the stored bytes with their type and norm.

```
> VINFO emb
1) quant-type
2) int8
...
> VADD emb VALUES 4 0.9 0.6 -0.2 0.1 c BIN
(error) ERR asked quantization mismatch with existing vector set
> VADD emb Q8 VALUES 4 0.9 0.6 -0.2 0.1 c
(error) ERR invalid vector specification
```

The option goes after the element name; written before `VALUES` it is read as the vector's format and refused. A set created without an option stays `f32`, and a later `VADD ... Q8` into it is taken and stored as `f32`:

```
> VADD plain VALUES 4 1 0 0 0 a
(integer) 1
> VADD plain VALUES 4 0 1 0 0 b Q8
(integer) 1
> VINFO plain
1) quant-type
2) f32
...
```

## Large sets: the HNSW graph

A set of fewer than 4,096 elements is searched by reading every vector, which at that size is as fast as a graph and exact. From 4,096 elements on, KiviDB builds an HNSW graph for the set in the background and `VSIM` walks it once it is ready; until then, and if the build fails, it keeps reading every vector, so a query always has an answer. `VINFO` shows which:

```
> VINFO films
 1) quant-type
 2) int8
 3) hnsw-m
 4) (integer) 16
 5) vector-dim
 6) (integer) 16
 7) projection-input-dim
 8) (integer) 0
 9) size
10) (integer) 4999
11) max-level
12) (integer) 3
13) attributes-count
14) (integer) 4999
15) vset-uid
16) (integer) 8
17) hnsw-max-node-uid
18) (integer) 5000
19) vector-count
20) (integer) 4999
21) index-type
22) HNSW
23) graph-state
24) ready
```

`index-type` is `FLAT` or `HNSW`, and `graph-state` is `none`, `building`, `ready` or `failed`. A set that shrinks below 2,048 elements drops its graph. The graph is not saved: after a restart, a full sync or a `RESTORE`, the set answers by reading every vector until its graph is built again.

```
> VSIM films ELE e1 COUNT 3 WITHSCORES
1) "e1"
2) "0.999729"
3) "e2892"
4) "0.886504"
5) "e2358"
6) "0.877122"
> VSIM films ELE e1 COUNT 3 FILTER '.year >= 2020 and .genre == "news"' WITHATTRIBS
1) "e2171"
2) "{\"year\":2021,\"genre\":\"news\"}"
3) "e2996"
4) "{\"year\":2021,\"genre\":\"news\"}"
5) "e2246"
6) "{\"year\":2021,\"genre\":\"news\"}"
```

(`e1` scores just under 1 against itself here because `films` is a `Q8` set.) `EF n` on `VSIM`, 1 to 1,000,000, sets how many candidates the walk keeps: more finds the true nearest more often and costs time. `M n` on the `VADD` that creates the set (16 by default) sets how many links each element keeps; a later `VADD` that names another `M` is refused, and so is one that names none in a set created with a non-default `M`.

## Memory

[`MEMORY USAGE`](../commands/memory-usage.md) on a vector set counts the bytes the set stores, its vectors at their quantized size. A `Q8` vector takes a quarter of the bytes of an `f32` one, a `BIN` vector a thirty-second.

## Errors

```
> VSIM words VALUES 2 1 0
(error) ERR Vector dimension mismatch - got 2 but set has 3
> VSIM words ELE kiwi
(error) ERR element not found in set
> VSIM words VALUES 3 1 0 0 FILTER '.kind =='
(error) ERR syntax error in FILTER expression
> VADD words VALUES 3 1 0 0 x M 8
(error) ERR asked M value mismatch with existing vector set
> VADD l2set REDUCE 2 VALUES 3 1 0 0 b
(error) ERR REDUCE is not supported by KiviDB: vectors are kept at the dimension they are given
```

`COUNT`, `EF` or `EPSILON` outside their range give `ERR invalid COUNT`, `ERR invalid EF` or `ERR invalid EPSILON`, and an option `VSIM` does not know gives `ERR syntax error in VSIM command`.

## Differences from Redis

- `REDUCE` (random projection to fewer dimensions) is refused.
- `VADD ... DISTANCE L2` or `DISTANCE IP` (also written `INNERPRODUCT`) is KiviDB's own option, for sets whose embeddings are meant for those metrics; Redis has cosine only.
- `VSIM ... WITHSCORES` writes scores with six decimals, as a flat list over RESP3 too.
- `WITHATTRIBS` gives `{}` for an element without attributes.
- Sets under 4,096 elements are searched exactly, without a graph, and the graph is rebuilt after a load rather than saved.

## Mixed versions

`Q8` and `BIN` sets are kept in a snapshot format 1.2 does not read, and are sent to replicas only that announce they can take them. Upgrade replicas first, and create quantized sets once every node runs 1.3. A 1.2 node refuses a snapshot that holds one rather than load it as something else. Sets without quantization load in 1.2 as before.

## Changes in 1.3.1

- Over RESP3, `VSIM` with `WITHSCORES` or `WITHATTRIBS` answers a map, as Redis does: the scores are doubles, and an element without attributes has a null. Over RESP2 the reply is the flat array it was.
- `VADD` refuses a vector with an infinite component (`ERR invalid vector specification`), into a plain set as into a `Q8` or `BIN` one.
