---
title: "FT.HYBRID"
description: "Searches an index by text and by vector together, and fuses the two rankings into one, as Redis 8.10 does."
version: "1.3"
command: "FT.HYBRID"
syntax: "FT.HYBRID index SEARCH query [SCORER name] [YIELD_SCORE_AS name] VSIM @field $param [KNN count K k [EF_RUNTIME n] [SHARD_K_RATIO r] | RANGE count RADIUS r [EPSILON e]] [FILTER filter] [YIELD_SCORE_AS name] [COMBINE RRF count [CONSTANT c] [WINDOW w] [YIELD_SCORE_AS name] | COMBINE LINEAR count [ALPHA a BETA b] [WINDOW w] [YIELD_SCORE_AS name]] [LIMIT offset num] [SORTBY nargs @field [ASC|DESC] ... | NOSORT] [PARAMS n k v ...] [TIMEOUT ms] [FORMAT fmt] [LOAD count @field [AS name] ... | LOAD *] [GROUPBY ... [REDUCE ...]] [APPLY expr AS name] [FILTER expr]"
group: "vector-search"
since: "1.1.0"
arity: -1
flags: []
acl_categories: ["read", "search", "slow"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
FT.HYBRID index SEARCH query [SCORER name] [YIELD_SCORE_AS name] VSIM @field $param [KNN count K k [EF_RUNTIME n] [SHARD_K_RATIO r] | RANGE count RADIUS r [EPSILON e]] [FILTER filter] [YIELD_SCORE_AS name] [COMBINE RRF count [CONSTANT c] [WINDOW w] [YIELD_SCORE_AS name] | COMBINE LINEAR count [ALPHA a BETA b] [WINDOW w] [YIELD_SCORE_AS name]] [LIMIT offset num] [SORTBY nargs @field [ASC|DESC] ... | NOSORT] [PARAMS n k v ...] [TIMEOUT ms] [FORMAT fmt] [LOAD count @field [AS name] ... | LOAD *] [GROUPBY ... [REDUCE ...]] [APPLY expr AS name] [FILTER expr]
```

**Available since:** 1.1.0 · **ACL categories:** `@read`, `@search`, `@slow`
<!-- generated: end -->
Searches an index by text and by vector together, and fuses the two rankings into one, as Redis 8.10 does. [Hybrid search with `FT.HYBRID`](../guides/hybrid-and-geo-search.md#hybrid-search-with-fthybrid) walks through it.

## Options

| Option | Effect |
|---|---|
| `SEARCH query` | The text query, any query [`FT.SEARCH`](ft.search.md) takes. |
| `SCORER name` | How the text query scores: `BM25STD` by default. In capitals, as in Redis. |
| `VSIM @field $param` | The vector field, and the parameter that holds the query vector. |
| `KNN count K k [EF_RUNTIME n]` | The `k` nearest documents (10 by default); `count` is the number of words that follow. |
| `RANGE count RADIUS r [EPSILON e]` | Every document within distance `r`, instead of `KNN`. |
| `FILTER query` (in the `VSIM` clause) | Only the documents this query matches are candidates for the vector side. |
| `YIELD_SCORE_AS name` | In the `SEARCH`, `VSIM` or `COMBINE` clause: the text score, vector similarity or fused score, under a name the steps and `LOAD` can use. |
| `COMBINE RRF count [CONSTANT c] [WINDOW w]` | Fuse by rank, the default: each document scores the sum of 1 / (`c` + rank) over the lists it is in. `CONSTANT` 60, `WINDOW` 20. |
| `COMBINE LINEAR count [ALPHA a BETA b] [WINDOW w]` | Fuse by score: `a` × text score + `b` × vector similarity, the raw scores, not scaled. `ALPHA` 0.3, `BETA` 0.7. |
| `LOAD`, `APPLY`, `FILTER`, `GROUPBY ... REDUCE`, `SORTBY`, `NOSORT`, `LIMIT` | [`FT.AGGREGATE`](ft.aggregate.md)'s steps, on the fused rows. |
| `PARAMS n name value ...` | The query vector, and any other `$name` of the queries. |
| `TIMEOUT ms` | Bounds both queries and the steps; without it, [`search-timeout`](../reference/configuration.md#search-timeout). |
| `FORMAT fmt` | Taken, as Redis takes it. |

`WINDOW` is how many documents of each list take part in the fusion. The vector similarity is 1 − d/2 for a `COSINE` field, 1 / (1 + d) for `L2` and (1 + d) / 2 for `IP`, d being the distance. Both queries are read in the default dialect ([`search-default-dialect`](../reference/configuration.md#search-default-dialect)).

The expressions of the `APPLY` and `FILTER` steps are read as `FT.AGGREGATE` reads them: see [Expressions](../guides/search.md#expressions). The NUMERIC fields and scores of the rows are numbers in the steps, written as `FT.AGGREGATE` writes them.

A TAG clause in `SEARCH` or in a `FILTER` reads escaped and quoted characters as `FT.SEARCH` does: see [Tag filters](../guides/search.md#tag-filters).

## Reply

Redis 8.10's: `total_results`, the number of rows the steps leave before `LIMIT`; `results`, each row with `__key` and `__score` or, with `LOAD`, only the fields loaded (`@__key` and `@__score` among them if named); `warnings`, one for each part a `TIMEOUT` cut short under `ON_TIMEOUT return`; and `execution_time`, in milliseconds. Over RESP3 it is a map. Numbers are written as `FT.AGGREGATE` writes them. A client answered in valkey-search's shape (see [`search-resp3-reply`](../reference/configuration.md#search-resp3-reply)) gets the count, then each row as a flat array.

`LOAD` of a JSON path loads nothing: on a JSON index, load the fields by their schema names.

Until 1.2.2, the reply was a count, then keys and fields with `text_score`, `vsim_score` and `hybrid_score`, and `LINEAR` scaled the scores to 0..1 first; see [Upgrading from 1.2](../guides/hybrid-and-geo-search.md#upgrading-from-12).

## Errors

- `SEARCH_INDEX_NOT_FOUND Index not found: <index>`.
- `SEARCH_PARSE_ARGS DIALECT is not supported in FT.HYBRID or any of its subqueries. ...`: `DIALECT` given.
- `SEARCH_PARSE_ARGS EXPLAINSCORE: Unknown argument`, and the same for `WITHCURSOR`: Redis options KiviDB does not take.
- `SEARCH_QUERY_BAD No such scorer <name>`: an unknown scorer, or one not in capitals.
- `SEARCH_PARSE_ARGS ALPHA: Could not convert argument to expected type`: `ALPHA`, `BETA` or `CONSTANT` not a finite number.
- `SEARCH_PARAM_NOT_FOUND Parameter not found ...`: the vector parameter is not in `PARAMS`.
- `SEARCH_SYNTAX Expected a VECTOR field ...`: the `VSIM` field is not a vector field.
- `SEARCH_TIMEOUT Timeout limit was reached`: out of time under `ON_TIMEOUT fail`.
- `FT.HYBRID is not supported across a cluster's masters yet`: a cluster of more than one master.

## Examples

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
> FT.HYBRID products SEARCH usb VSIM @embedding $q PARAMS 2 q <3 floats> LOAD 2 @name @price SORTBY 2 @price ASC LIMIT 0 2
1) "total_results"
2) (integer) 4
3) "results"
4) 1) 1) "name"
      2) "USB-C cable, 2 m"
      3) "price"
      4) "12"
   2) 1) "name"
      2) "Desk lamp with USB port"
      3) "price"
      4) "35"
5) "warnings"
6) (empty array)
7) "execution_time"
8) "0.026268"
> FT.HYBRID products SEARCH "@category:{electronics}" SCORER TFIDF YIELD_SCORE_AS ts VSIM @embedding $q KNN 4 K 1 EF_RUNTIME 100 YIELD_SCORE_AS vs COMBINE LINEAR 4 ALPHA 0.5 BETA 0.5 PARAMS 2 q <3 floats> LOAD 3 @name @ts @vs
1) "total_results"
2) (integer) 3
3) "results"
4) 1) 1) "ts"
      2) "1"
      3) "name"
      4) "USB-C cable, 2 m"
   2) 1) "ts"
      2) "1"
      3) "name"
      4) "Wireless keyboard"
   3) 1) "name"
      2) "Desk lamp with USB port"
      3) "vs"
      4) "0.999999970198"
...
> FT.HYBRID products SEARCH usb VSIM @embedding $q PARAMS 2 q <3 floats> DIALECT 2
(error) SEARCH_PARSE_ARGS DIALECT is not supported in FT.HYBRID or any of its subqueries. Please check the documentation on search-default-dialect configuration.
```

(`<3 floats>` stands for the 12 bytes of a query vector, sent as a binary value. The first and second examples use the query vector 0.1, 0.85, 0.25; the third 0.7, 0.3, 0.4.)
