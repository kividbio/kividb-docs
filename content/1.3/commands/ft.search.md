---
title: "FT.SEARCH"
description: "Searches an index and returns the matching documents."
version: "1.3"
command: "FT.SEARCH"
syntax: "FT.SEARCH index query [VERBATIM] [LANGUAGE lang] [SCORER name] [PARAMS n k v ...] [RETURN n field ...] [LIMIT offset count] [TIMEOUT ms] [INFIELDS n field ...] [GEOFILTER field lon lat radius unit] [DIALECT n]"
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
FT.SEARCH index query [VERBATIM] [LANGUAGE lang] [SCORER name] [PARAMS n k v ...] [RETURN n field ...] [LIMIT offset count] [TIMEOUT ms] [INFIELDS n field ...] [GEOFILTER field lon lat radius unit] [DIALECT n]
```

**Available since:** 1.1.0 · **ACL categories:** `@read`, `@search`, `@slow`
<!-- generated: end -->
Searches an index and returns the matching documents. See [Search queries](../reference/search-queries.md) for the query language: words, tags, numeric ranges, places, shapes, vectors.

## Options

| Option | Effect |
|---|---|
| `NOCONTENT` | Return the keys alone. |
| `RETURN n field ...` | Return only these fields; `RETURN 0` returns the keys alone. |
| `LIMIT offset count` | Return `count` results from `offset` (10 by default); `LIMIT 0 0` only the count. |
| `SORTBY field [ASC \| DESC]` | Sort by a `SORTABLE` field, or a KNN distance. Not a `GEO` field. |
| `PARAMS n name value ...` | Values for `$name` in the query, such as a KNN vector or a shape. |
| `WITHSCORES` | Give each result's score. |
| `SCORER name` | How text is scored: `BM25STD` (the default), `BM25STD.TANH`, `BM25`, `TFIDF`, `TFIDF.DOCNORM`, `DISMAX`, `DOCSCORE` or `HAMMING`. The name is taken in any case here (`tfidf` works); [`FT.HYBRID`](ft.hybrid.md) takes capitals only. |
| `VERBATIM` | Look for the query's words as written, not their other forms. |
| `LANGUAGE lang` | Stem the query's words in this language, not the index's. |
| `INFIELDS n field ...` | Look for the query's words in these TEXT fields only. A name the index does not have matches nothing; `INFIELDS 0` is every field; given twice, the last counts. Tag, numeric, geo and vector clauses are not narrowed. |
| `GEOFILTER field lon lat radius unit` | Only documents within `radius` (`m`, `km`, `mi` or `ft`) of the point; several narrow together. The same as an `@field:[lon lat radius unit]` clause. |
| `TIMEOUT ms` | Cut the query short after this long; `0` is no limit. Without it, [`search-timeout`](../reference/configuration.md#search-timeout). |
| `DIALECT n` | How the query is read, 1 to 4. Without it, [`search-default-dialect`](../reference/configuration.md#search-default-dialect), 1 by default. KNN and shape clauses need 2 or more. |

Since 1.3.1, an escaped or quoted character in a TAG clause is a character of the tag, as in Redis: `@country:{US\*}` and `@country:{"US*"}` find the tag `US*`, and `@country:{US*}` the tags that start with `US`. To filter on a value that comes from elsewhere, give it as a parameter, `@country:{$c}` with `PARAMS 2 c <value>`: the value is one tag. See [Tag filters](../guides/search.md#tag-filters).

Results are ranked by score, as Redis 8.10 scores them, and by distance for KNN; results that score the same come in the order they were last written. See [Search](../guides/search.md#scores).

A query that names no `DIALECT` is read in dialect 1, as in Redis: there, `-` and `~` take the rest of the query, up to a `)`, as their operand, so `-lamp desk` means "not (lamp and desk)". Until 1.2.2 such a query was read in dialect 2, where it means "desk, not lamp". Name `DIALECT 2`, or set the default, to keep the 1.2 reading. See [Query dialect](../guides/search.md#query-dialect).

## Reply

- An array: the total number of matches, then for each result its key and its fields, as name-value pairs. An `ON JSON` index returns a document whole under `$`.
- Over RESP3, Redis 8's map: `total_results`, `results` and `warning`. A client answered in valkey-search's shape gets the RESP2 layout (see [`search-resp3-reply`](../reference/configuration.md#search-resp3-reply)).

## Errors

- `SEARCH_INDEX_NOT_FOUND Index not found: <index>`.
- `Unknown field at offset ...` for a field the schema does not have; `No such scorer <name>`; `No such language`.
- `Invalid GeoFilter lat/lon`, `Invalid GeoFilter unit` (a clause), `Unknown distance unit <unit>` (`GEOFILTER`), `SORTBY on GEO field ... is not supported`.
- `Timeout limit was reached`, when the query runs out of time and [`search-on-timeout`](../reference/configuration.md#search-on-timeout) is `fail`. With `return`, the default, the reply holds what was found, and over RESP3 its `warning` says `Timeout limit was reached`.

## Examples

```
> FT.SEARCH products "@category:{furniture}" RETURN 1 name
1) (integer) 2
2) "product:3"
3) 1) "name"
   2) "Oak desk"
4) "product:4"
5) 1) "name"
   2) "Desk lamp with USB port"
> FT.SEARCH products * SORTBY price DESC LIMIT 0 2 RETURN 1 price
1) (integer) 4
2) "product:3"
3) 1) "price"
   2) "250"
4) "product:2"
5) 1) "price"
   2) "49"
> FT.SEARCH products usb WITHSCORES NOCONTENT
1) (integer) 2
2) "product:4"
3) "0.6333549307708415"
4) "product:1"
5) "0.5680231890939452"
> FT.SEARCH products "-lamp desk" NOCONTENT
1) (integer) 3
2) "product:2"
3) "product:3"
4) "product:1"
> FT.SEARCH products "-lamp desk" NOCONTENT DIALECT 2
1) (integer) 1
2) "product:3"
> FT.SEARCH products "*=>[KNN 2 @embedding $q AS d]" PARAMS 2 q <3 floats> SORTBY d RETURN 2 name d DIALECT 2
1) (integer) 2
2) "product:1"
3) 1) "name"
   2) "USB-C cable, 2 m"
   3) "d"
   4) "0.002251327"
4) "product:2"
5) 1) "name"
   2) "Wireless keyboard"
   3) "d"
   4) "0.009458303"
> FT.SEARCH products usb INFIELDS 1 nofield NOCONTENT
1) (integer) 0
> FT.SEARCH nope *
(error) SEARCH_INDEX_NOT_FOUND Index not found: nope
```

(`<3 floats>` stands for the 12 bytes of a query vector, sent as a binary value.) More examples, with places and shapes, are in [Hybrid and geo search](../guides/hybrid-and-geo-search.md).
