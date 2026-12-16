---
title: "Hybrid and geo search"
description: "Fuse text and vector rankings with FT.HYBRID, and search by place and shape with GEO and GEOSHAPE fields, new in KiviDB 1.3."
version: "1.3"
weight: 61
---

This guide goes further into three parts of [Search](search.md): [`FT.HYBRID`](../commands/ft.hybrid.md), which runs a text query and a vector query together and fuses their rankings; `GEO` fields, which hold points and are searched by distance; and `GEOSHAPE` fields, which hold points and polygons and are searched by how shapes meet. `GEO` and `GEOSHAPE` fields are new in 1.3.0, and `FT.HYBRID` answers in Redis 8.10's shape since 1.3.0.

## Hybrid search with `FT.HYBRID`

A text query finds documents by their words; a vector query by what they mean, as an embedding model sees it. Each misses what the other finds: a product named by a code the embedding does not know, or a description that says the same thing in other words. `FT.HYBRID` runs both on one index and merges the two lists into one ranking, as Redis 8.10 does, in one round trip.

The examples use this index:

```
> HSET product:1 name "USB-C cable, 2 m" category electronics price 12 embedding <3 floats>
(integer) 4
> HSET product:2 name "Wireless keyboard" category electronics price 49 embedding <3 floats>
(integer) 4
> HSET product:3 name "Oak desk" category furniture price 250 embedding <3 floats>
(integer) 4
> HSET product:4 name "Desk lamp with USB port" category furniture price 35 embedding <3 floats>
(integer) 4
> FT.CREATE products ON HASH PREFIX 1 product: SCHEMA name TEXT category TAG price NUMERIC SORTABLE embedding VECTOR HNSW 6 TYPE FLOAT32 DIM 3 DISTANCE_METRIC COSINE
OK
```

(`<3 floats>` stands for a vector's 12 bytes, three little-endian 32-bit floats, which a client library sends as a binary value. In the queries below, `$q` is the query's embedding, passed the same way in `PARAMS`.)

### The two queries

```
FT.HYBRID index SEARCH <text query> [SCORER name] [YIELD_SCORE_AS name]
                VSIM @<vector field> $<param> [KNN ... | RANGE ...] [FILTER <query>] [YIELD_SCORE_AS name]
                [COMBINE RRF ... | COMBINE LINEAR ...]
                [steps: LOAD, APPLY, FILTER, GROUPBY, SORTBY, LIMIT] [PARAMS ...] [TIMEOUT ms]
```

- **`SEARCH`** takes any query `FT.SEARCH` takes, words, tags, ranges, places. Its documents are ranked by `SCORER`, `BM25STD` by default, as `FT.SEARCH` ranks them. The name must be in capitals (`No such scorer tfidf` otherwise), as in Redis.
- **`VSIM`** takes the nearest documents to the vector: `KNN 2 K 10` (the default `K` is 10) with `EF_RUNTIME n` for an HNSW field (`KNN 4 K 10 EF_RUNTIME 100`: the count is of the words that follow), or `RANGE 2 RADIUS 0.2` for every document within a distance, with `EPSILON`. `FILTER <query>` after it limits the vector side to the documents a query matches.
- Each side's list is cut to `WINDOW` documents (20 by default) before they are fused.

Both queries are read in the default dialect ([`search-default-dialect`](../reference/configuration.md#search-default-dialect)); `DIALECT` is refused, as Redis refuses it.

### Fusing: RRF and LINEAR

`COMBINE RRF` (the default) scores each document by its ranks: the sum, over the lists it is in, of 1 / (`CONSTANT` + rank), `CONSTANT` being 60 unless given. A document first in one list and second in the other beats one first in only one.

```
> FT.HYBRID products SEARCH usb VSIM @embedding $q PARAMS 2 q <3 floats>
1) "total_results"
2) (integer) 4
3) "results"
4) 1) 1) "__key"
      2) "product:1"
      3) "__score"
      4) "0.032522474881"
   2) 1) "__key"
      2) "product:4"
      3) "__score"
      4) "0.032266458496"
   3) 1) "__key"
      2) "product:2"
      3) "__score"
      4) "0.0161290322581"
   4) 1) "__key"
      2) "product:3"
      3) "__score"
      4) "0.015625"
5) "warnings"
6) (empty array)
7) "execution_time"
8) "0.068878"
```

`usb` is in `product:4` (ranked first by the text query) and `product:1` (second); the query vector is nearest to `product:1`, then `product:2`, `product:4` and `product:3`. So `product:1` scores 1/62 + 1/61, `product:4` 1/61 + 1/63, and `product:2`, which only the vector query found, 1/62. `WINDOW 2` keeps the first two of each list, which leaves `product:4` with its text rank alone:

```
> FT.HYBRID products SEARCH usb VSIM @embedding $q COMBINE RRF 4 CONSTANT 60 WINDOW 2 PARAMS 2 q <3 floats> LOAD 2 @__key @__score
1) "total_results"
2) (integer) 3
3) "results"
4) 1) 1) "__key"
      2) "product:1"
      3) "__score"
      4) "0.032522474881"
   2) 1) "__key"
      2) "product:4"
      3) "__score"
      4) "0.016393442623"
   3) 1) "__key"
      2) "product:2"
      3) "__score"
      4) "0.0161290322581"
...
```

`COMBINE LINEAR` adds the scores themselves, weighted: `ALPHA` times the text score plus `BETA` times the vector similarity (0.3 and 0.7 unless given; both must be finite numbers). The similarity is what Redis yields for the field's metric: 1 - d/2 for `COSINE`, 1 / (1 + d) for `L2`, (1 + d) / 2 for `IP`. The text scores are not scaled first, so with `BM25STD` they can outweigh the similarity, which is at most 1: pick `ALPHA` and `BETA` for the scorer in use. `YIELD_SCORE_AS` in a clause gives that score a name to load:

```
> FT.HYBRID products SEARCH usb YIELD_SCORE_AS text VSIM @embedding $q YIELD_SCORE_AS vector COMBINE LINEAR 6 ALPHA 0.3 BETA 0.7 YIELD_SCORE_AS fused PARAMS 2 q <3 floats> LOAD 4 @name @text @vector @fused
1) "total_results"
2) (integer) 4
3) "results"
4) 1) 1) "text"
      2) "0.568023189094"
      3) "name"
      4) "USB-C cable, 2 m"
      5) "vector"
      6) "0.998874336481"
      7) "fused"
      8) "0.869618992265"
   2) 1) "text"
      2) "0.633354930771"
      3) "name"
      4) "Desk lamp with USB port"
      5) "vector"
      6) "0.777050882578"
      7) "fused"
      8) "0.733942097036"
   3) 1) "name"
      2) "Wireless keyboard"
      3) "vector"
      4) "0.995270848274"
      5) "fused"
      6) "0.696689593792"
   4) 1) "name"
      2) "Oak desk"
      3) "vector"
      4) "0.623105496168"
      5) "fused"
      6) "0.436173847318"
...
```

A document only one query found has no score from the other: `product:2` has no `text`. Numbers are written as `FT.AGGREGATE` writes them: an integer when the number is one, else 12 significant digits.

### Narrowing each side

`FILTER` in the `VSIM` clause narrows the vector query alone; the text query is narrowed by its own words. Here the vector side keeps the nearest furniture, while `usb` still finds the cable:

```
> FT.HYBRID products SEARCH usb VSIM @embedding $q KNN 2 K 1 FILTER "@category:{furniture}" PARAMS 2 q <3 floats> LOAD 1 @name
1) "total_results"
2) (integer) 2
3) "results"
4) 1) 1) "name"
      2) "Desk lamp with USB port"
   2) 1) "name"
      2) "USB-C cable, 2 m"
...
```

`RANGE` takes every document within a distance instead of the nearest `K`; a document outside it has no vector score:

```
> FT.HYBRID products SEARCH desk VSIM @embedding $q RANGE 2 RADIUS 0.05 YIELD_SCORE_AS vs PARAMS 2 q <3 floats> LOAD 2 @name @vs
1) "total_results"
2) (integer) 4
3) "results"
4) 1) 1) "name"
      2) "USB-C cable, 2 m"
      3) "vs"
      4) "0.998874336481"
   2) 1) "name"
      2) "Oak desk"
   3) 1) "name"
      2) "Wireless keyboard"
      3) "vs"
      4) "0.995270848274"
   4) 1) "name"
      2) "Desk lamp with USB port"
...
```

### Steps after the fusion

`LOAD`, `APPLY`, `FILTER`, `GROUPBY` with `REDUCE`, `SORTBY` and `LIMIT` run on the fused rows, as [`FT.AGGREGATE`](../commands/ft.aggregate.md)'s steps run on its rows, and `total_results` counts what they leave, before `LIMIT`:

```
> FT.HYBRID products SEARCH usb VSIM @embedding $q PARAMS 2 q <3 floats> LOAD 2 @name @price APPLY "@price * 2" AS double FILTER "@double < 50"
1) "total_results"
2) (integer) 1
3) "results"
4) 1) 1) "name"
      2) "USB-C cable, 2 m"
      3) "price"
      4) "12"
      5) "double"
      6) "24"
...
> FT.HYBRID products SEARCH usb VSIM @embedding $q PARAMS 2 q <3 floats> LOAD 2 @name @category GROUPBY 1 @category REDUCE COUNT 0 AS n
1) "total_results"
2) (integer) 2
3) "results"
4) 1) 1) "category"
      2) "electronics"
      3) "n"
      4) "2"
   2) 1) "category"
      2) "furniture"
      3) "n"
      4) "2"
...
```

With `LOAD`, a row holds only what is loaded: `@__key` for the key, `@__score` for the fused score. `LOAD *` loads every field; a JSON path (`$.name`) loads nothing, so on a JSON index load the fields by their schema names. `SORTBY` orders by a loaded field instead of the fused score, and `NOSORT` keeps the fused order without sorting.

### The reply

The reply is Redis 8.10's, which redis-py and RedisVL's `HybridQuery` read: `total_results`, `results` (one entry a row, `__key` and `__score` unless `LOAD` says otherwise), `warnings` (one for each part a `TIMEOUT` cut short, under `ON_TIMEOUT return`: `Timeout limit was reached (SEARCH)`, `(VSIM)`) and `execution_time` in milliseconds. Over RESP3 it is a map:

```
> HELLO 3
...
> FT.HYBRID products SEARCH usb VSIM @embedding $q PARAMS 2 q <3 floats> LIMIT 0 2
1# total_results => (integer) 4
2# results => 1) 1# "__key" => "product:1"
       2# "__score" => "0.032522474881"
    2) 1# "__key" => "product:4"
       2# "__score" => "0.032266458496"
3# warnings => (empty array)
4# execution_time => (double) 0.06771999999999999
```

A valkey-glide client is answered in valkey-search's shape instead: the count, then each row as a flat array, with no `warnings` or `execution_time` ([Replies over RESP3](search.md#replies-over-resp3)).

`TIMEOUT` (or [`search-timeout`](../reference/configuration.md#search-timeout)) bounds both queries and the steps; under `ON_TIMEOUT fail`, running out is the error `SEARCH_TIMEOUT Timeout limit was reached`. `FT.PROFILE products HYBRID QUERY ...` runs an `FT.HYBRID` and returns its reply with a profile.

### Errors

| Reply | Cause |
|---|---|
| `SEARCH_PARSE_ARGS DIALECT is not supported in FT.HYBRID or any of its subqueries. ...` | `DIALECT` given: both queries are read in the default dialect. |
| `SEARCH_PARSE_ARGS EXPLAINSCORE: Unknown argument`, `SEARCH_PARSE_ARGS WITHCURSOR: Unknown argument` | Options of Redis 8.10's `FT.HYBRID` that KiviDB does not take. |
| `SEARCH_QUERY_BAD No such scorer <name>` | A scorer there is none of, or not in capitals. |
| `SEARCH_PARSE_ARGS ALPHA: Could not convert argument to expected type` | `ALPHA`, `BETA` or `CONSTANT` is not a finite number. |
| `SEARCH_PARAM_NOT_FOUND Parameter not found ...` | The `VSIM` clause names a parameter `PARAMS` does not give. |
| `SEARCH_SYNTAX Expected a VECTOR field ...` | The `VSIM` field is not a vector field of the index. |
| `SEARCH_INDEX_NOT_FOUND Index not found: <name>` | No such index, whatever follows its name. |
| `FT.HYBRID is not supported across a cluster's masters yet` | A cluster of more than one master: one node's answer would be only part of the cluster's. A cluster of one master answers it. |

### Upgrading from 1.2

1.2.0 to 1.2.2 answered `FT.HYBRID` in a shape of their own, and code that reads it must change:

- The reply was a count, then keys and fields. It is now `total_results`, `results`, `warnings` and `execution_time` (a map under RESP3).
- With `LOAD`, a row has only the fields loaded: no key, unless `LOAD @__key`.
- Rows have no `text_score`, `vsim_score` or `hybrid_score` unless named with `YIELD_SCORE_AS` in the `SEARCH`, `VSIM` or `COMBINE` clause.
- `LINEAR` adds the raw text score and the vector similarity, weighted, with no min-max scaling, so fused scores and their order differ.
- `total_results` counts the results before `LIMIT`.
- `SCORER`, `FILTER` in the `VSIM` clause, `RANGE`, `TIMEOUT` and `FORMAT` are taken, where 1.2 refused `SCORER` (which every RedisVL `HybridQuery` sends) and took no `TIMEOUT`; `DIALECT` is refused.
- In a cluster of more than one master `FT.HYBRID` is refused, where 1.2 answered from the one node's slots.

## Places: `GEO` fields

A `GEO` field holds a point. In a hash it is a string, `"lon,lat"`; in a JSON document a string of that form, or an array of them, and a document matches when any of its points does.

```
> FT.CREATE stores ON HASH PREFIX 1 store: SCHEMA name TEXT loc GEO
OK
> HSET store:1 name "Louvre shop" loc "2.3376,48.8606"
(integer) 2
> HSET store:2 name "Berlin shop" loc "13.4050,52.5200"
(integer) 2
> FT.SEARCH stores "@loc:[2.35 48.85 10 km]" RETURN 1 name
1) (integer) 1
2) "store:1"
3) 1) "name"
   2) "Louvre shop"
```

`@field:[lon lat radius unit]` matches the documents within `radius` of the point, the unit being `m`, `km`, `mi` or `ft`. `GEOFILTER field lon lat radius unit` on `FT.SEARCH` is the same clause, and several `GEOFILTER`s narrow the query together:

```
> FT.SEARCH stores "*" GEOFILTER loc 2.35 48.85 10 km NOCONTENT
1) (integer) 1
2) "store:1"
```

A point is found as [`GEOSEARCH ... BYRADIUS`](../commands/geosearch.md) finds a member of a geo key: the cells around the centre are read off the index, and each point is measured by the centre of its geohash's cell. A geo clause scores nothing, works in every dialect, combines with the other clauses, and filters a KNN query or an aggregation:

```
> FT.AGGREGATE stores "@loc:[2.35 48.85 1000 km]" LOAD 1 @name
1) (integer) 2
2) 1) "name"
   2) "Louvre shop"
3) 1) "name"
   2) "Berlin shop"
> FT.EXPLAIN stores "@loc:[2.35 48.85 10 km]"
GEO loc:{2.350000,48.850000 --> 10.000000 km}
```

On JSON, an array of points:

```
> FT.CREATE jstores ON JSON PREFIX 1 js: SCHEMA $.name AS name TEXT $.locs AS locs GEO
OK
> JSON.SET js:1 $ "{\"name\":\"chain\",\"locs\":[\"2.3376,48.8606\",\"13.405,52.52\"]}"
OK
> FT.SEARCH jstores "@locs:[13.4 52.5 5 km]" NOCONTENT
1) (integer) 1
2) "js:1"
```

### A value that is no point

A document whose `GEO` field holds no point is left out of the index, every field of it, and each such write is counted in [`FT.INFO`](../commands/ft.info.md)'s `hash_indexing_failures`, with the last error and key under `Index Errors`; `refused_docs` and `refused_docs_bytes` count what is left out. The key itself is kept.

```
> HSET store:3 name "Broken" loc "somewhere"
(integer) 2
> FT.INFO stores
...
 9) "num_docs"
10) (integer) 2
...
23) "refused_docs"
24) (integer) 1
25) "refused_docs_bytes"
26) (integer) 209
...
31) "hash_indexing_failures"
32) (integer) 1
33) "Index Errors"
34) 1) "indexing failures"
    2) (integer) 1
    3) "last indexing error"
    4) "SEARCH_PARSE_ARGS Invalid geo string: missing separator"
    5) "last indexing error key"
    6) "store:3"
...
> EXISTS store:3
(integer) 1
```

### Errors

```
> FT.SEARCH stores "@loc:[200 48.85 10 km]" NOCONTENT
(error) Invalid GeoFilter lat/lon
> FT.SEARCH stores "@loc:[2.35 48.85 10 parsecs]" NOCONTENT
(error) Invalid GeoFilter unit
> FT.SEARCH stores "*" GEOFILTER loc 2.35 48.85 10 parsecs NOCONTENT
(error) Unknown distance unit parsecs
> FT.SEARCH stores "*" SORTBY loc NOCONTENT
(error) SORTBY on GEO field `loc` is not supported
```

`SORTBY` on a `GEO` field is refused; Redis sorts by the geohash. To sort by distance, run the query as an aggregation and compute the distance with `APPLY geodistance(...)`.

## Shapes: `GEOSHAPE` fields

A `GEOSHAPE` field holds a shape in WKT, as in Redis 8.10: `POINT(x y)` or `POLYGON((x y, ...), (hole), ...)`, a polygon's first ring its outline and the others its holes. Other WKT types (`LINESTRING`, `MULTI...`) are not shapes here. The coordinate system follows the type: `GEOSHAPE FLAT`, the plane, or `GEOSHAPE SPHERICAL`, the default, `lon lat` in degrees on a sphere. The field takes `SORTABLE`, `NOINDEX` and `INDEXMISSING`, on HASH and JSON.

A query asks how each document's shape meets a shape given as a parameter, from `DIALECT 2` on:

| Clause | Matches documents whose shape |
|---|---|
| `@field:[WITHIN $s]` | lies within `$s` |
| `@field:[CONTAINS $s]` | contains `$s` |
| `@field:[INTERSECTS $s]` | meets `$s` anywhere, edges included |
| `@field:[DISJOINT $s]` | has no point in common with `$s` (documents with no shape do not match) |

```
> FT.CREATE shapes ON HASH PREFIX 1 shape: SCHEMA name TEXT geom GEOSHAPE FLAT
OK
> HSET shape:1 name square geom "POLYGON((0 0, 10 0, 10 10, 0 10, 0 0))"
(integer) 2
> HSET shape:2 name dot geom "POINT(5 5)"
(integer) 2
> HSET shape:3 name far geom "POINT(50 50)"
(integer) 2
> FT.SEARCH shapes "@geom:[WITHIN $area]" PARAMS 2 area "POLYGON((-1 -1, 11 -1, 11 11, -1 11, -1 -1))" NOCONTENT DIALECT 2
1) (integer) 2
2) "shape:1"
3) "shape:2"
> FT.SEARCH shapes "@geom:[CONTAINS $p]" PARAMS 2 p "POINT(2 2)" NOCONTENT DIALECT 2
1) (integer) 1
2) "shape:1"
> FT.SEARCH shapes "@geom:[INTERSECTS $p]" PARAMS 2 p "POLYGON((4 4, 20 4, 20 20, 4 20, 4 4))" NOCONTENT DIALECT 2
1) (integer) 2
2) "shape:1"
3) "shape:2"
> FT.SEARCH shapes "@geom:[DISJOINT $p]" PARAMS 2 p "POLYGON((4 4, 20 4, 20 20, 4 20, 4 4))" NOCONTENT DIALECT 2
1) (integer) 1
2) "shape:3"
```

A point on an edge or a corner meets the shape but is not within it, and a shape does not contain it:

```
> FT.SEARCH shapes "@geom:[CONTAINS $p]" PARAMS 2 p "POINT(10 5)" NOCONTENT DIALECT 2
1) (integer) 0
> FT.SEARCH shapes "@geom:[INTERSECTS $p]" PARAMS 2 p "POINT(10 5)" NOCONTENT DIALECT 2
1) (integer) 1
2) "shape:1"
```

In dialect 1 (the default) a shape clause is a syntax error, as in Redis, and so is a shape written in the query rather than passed as a parameter:

```
> FT.SEARCH shapes "@geom:[WITHIN $area]" PARAMS 2 area "POLYGON((-1 -1, 11 -1, 11 11, -1 11, -1 -1))" NOCONTENT
(error) Syntax error at offset 7 near WITHIN $area]
```

On a `SPHERICAL` field, coordinates are longitude and latitude, and an edge is the shorter great-circle arc between its points:

```
> FT.CREATE world ON HASH PREFIX 1 zone: SCHEMA geom GEOSHAPE
OK
> HSET zone:paris geom "POLYGON((2.22 48.81, 2.47 48.81, 2.47 48.91, 2.22 48.91, 2.22 48.81))"
(integer) 1
> FT.SEARCH world "@geom:[CONTAINS $p]" PARAMS 2 p "POINT(2.35 48.85)" NOCONTENT DIALECT 2
1) (integer) 1
2) "zone:paris"
> FT.SEARCH world "@geom:[CONTAINS $p]" PARAMS 2 p "POINT(13.4 52.5)" NOCONTENT DIALECT 2
1) (integer) 0
```

A shape clause scores 0, combines with any other clause, and filters `FT.AGGREGATE`, `FT.HYBRID` and a KNN query as well as `FT.SEARCH`. A query has at most 16 shape clauses.

### Values that are no shape

A value that is not WKT, or not a `POINT` or `POLYGON`, or a polygon that crosses itself, has a spike, has no area, or has a hole outside it or inside another hole, leaves its document in the index without a shape in that field. The write is counted in `FT.INFO`'s `hash_indexing_failures`, with Redis's error under `Index Errors`. `POINT EMPTY` is refused too, where Redis keeps it. On JSON the field takes a string; a number, boolean, object or array leaves the whole document out of the index, as in Redis.

```
> HSET shape:4 name bad geom "LINESTRING(0 0, 1 1)"
(integer) 2
> FT.INFO shapes
...
 7) "attributes"
 8) 1) 1) "identifier"
       ...
    2) 1) "identifier"
       2) "geom"
       3) "attribute"
       4) "geom"
       5) "type"
       6) "GEOSHAPE"
       7) "coord_system"
       8) "FLAT"
 9) "num_docs"
10) (integer) 4
...
33) "postings_shape_bytes"
34) (integer) 528
35) "geoshapes_sz_mb"
36) "0.0005035400390625"
...
41) "hash_indexing_failures"
42) (integer) 1
43) "Index Errors"
44) 1) "indexing failures"
    2) (integer) 1
    3) "last indexing error"
    4) "SEARCH_VALUE_BAD Error indexing geoshape: unknown geometry type"
    5) "last indexing error key"
    6) "shape:4"
...
```

`FT.EXPLAIN` writes a shape clause as `GEOSHAPE{<predicate> <wkt>}`, the predicate being 1 for `CONTAINS`, 2 `WITHIN`, 3 `DISJOINT` and 4 `INTERSECTS`:

```
> FT.EXPLAIN shapes "@geom:[WITHIN $area]" PARAMS 2 area "POINT(1 1)" DIALECT 2
GEOSHAPE{2 POINT(1 1)}
```

### Limits and how it is done

- **Coordinates.** On a `FLAT` field a coordinate is 0 or between 1e-100 and 1e100 in magnitude, so that no product the checks form can overflow; a stored value outside that is a failure as above, and a query's shape outside it an error. `SPHERICAL` coordinates are angles and are not range checked, as in Redis. A `SPHERICAL` polygon, stored or queried, must fit within 44.5 degrees of the middle of its points (about 4,900 km): a larger stored one is a failure, a larger query shape an error. Redis takes larger ones.
- **Edges.** A point a rounding step from an edge is on it; the step grows with the coordinates. Redis measures `SPHERICAL` edges on the WGS84 ellipsoid, KiviDB as great-circle arcs: the two can decide a point within about 0.01 degree of a long edge differently. A polygon whose edge crosses the antimeridian is the narrow one there.
- **Work.** A shape has at most 32,768 points, and checking a polygon at most 16,777,216 steps. The shape clauses of one query take at most [`search-geoshape-max-steps`](../reference/configuration.md#search-geoshape-max-steps) steps together (134,217,728 by default, about a second of one worker for the costliest shapes), at `TIMEOUT 0` too, and the query is an error past that; a `TIMEOUT` ends them sooner. In `MULTI`/`EXEC` and in a script that runs alone, where every other command waits, the limit is a sixteenth of that, and `FT.HYBRID` gives each of its two queries half. What the clauses keep of their answers is at most 64 MiB a query.
- **Storage.** Each document's shape is parsed once, when it is written, and kept with the index's other postings; a query reads no WKT, and bounding boxes rule most documents out before any segment is measured. The shapes count in the index's memory (`used_memory`, `maxmemory`) and in `FT.INFO`'s `postings_shape_bytes` and `geoshapes_sz_mb`.

## Mixed versions

`GEO` and `GEOSHAPE` fields are known from 1.3.0 on. Create one only once every node runs 1.3, replicas first:

- a 1.2 node refuses a snapshot or a full sync that holds an index with such a field, whole, rather than load the field as TEXT;
- a 1.2 replica refuses the `FT.CREATE` it is sent, and answers without that index while the master has it;
- 1.2 replaying an AOF skips the refused `FT.CREATE`: the data is all there, the index is not;
- in a cluster with a 1.2 master, a query with a `GEO` clause or `GEOFILTER` is an error, not a partial reply.

Snapshots without such a field load in 1.2 as before.
