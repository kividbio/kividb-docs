---
title: "Search queries"
description: "The query language of FT.SEARCH, FT.AGGREGATE and FT.HYBRID: words, prefixes, tags, numeric ranges, places, shapes, vectors, and how to combine them."
version: "1.3"
weight: 40
---

[`FT.SEARCH`](../commands/ft.search.md), [`FT.AGGREGATE`](../commands/ft.aggregate.md) and [`FT.HYBRID`](../commands/ft.hybrid.md) take a query in RediSearch's language. The examples on this page use this index:

```
> HSET product:1 name "USB-C cable, 2 m" category electronics price 12 embedding <3 floats>
> HSET product:2 name "Wireless keyboard" category electronics price 49 embedding <3 floats>
> HSET product:3 name "Oak desk" category furniture price 250 embedding <3 floats>
> HSET product:4 name "Desk lamp with USB port" category furniture price 35 embedding <3 floats>
> FT.CREATE products ON HASH PREFIX 1 product: SCHEMA name TEXT category TAG price NUMERIC SORTABLE embedding VECTOR HNSW 6 TYPE FLOAT32 DIM 3 DISTANCE_METRIC COSINE
OK
```

(`<3 floats>` stands for a vector's 12 bytes, three little-endian 32-bit floats, sent as a binary value.)

## Dialects

A query is read in a dialect, as in Redis: the one `DIALECT n` names, else the default, 1 unless [`search-default-dialect`](configuration.md#search-default-dialect) says otherwise. The dialects differ in how far `-` and `~` reach:

| Query | Dialect 1 | Dialect 2 and later |
|---|---|---|
| `-lamp desk` | not (`lamp` and `desk`): the rest of the query, up to a `)` | `desk`, without `lamp` |
| `~lamp desk` | `lamp desk` optional | `desk`, `lamp` optional |

KNN clauses and `GEOSHAPE` clauses need dialect 2 or later; clients that use them (RedisVL, LangChain) send `DIALECT 2` with every query. [`FT.HYBRID`](../commands/ft.hybrid.md) takes no `DIALECT`. Until 1.2.2 every query was read as dialect 2; see [Query dialect](../guides/search.md#query-dialect).

```
> FT.SEARCH products "-lamp desk" NOCONTENT
1) (integer) 3
2) "product:1"
3) "product:2"
4) "product:3"
> FT.SEARCH products "-lamp desk" NOCONTENT DIALECT 2
1) (integer) 1
2) "product:3"
```

## Text

A TEXT field is split into words. A query word matches documents that have that word, in any case, or another form of it: each word is indexed with its stem, as in Redis, so `desks` finds `desk`. Results are ranked by score, `BM25STD` unless `SCORER` names another; see [Search](../guides/search.md#scores).

| Query | Matches |
|---|---|
| `desk` | the word in any TEXT field |
| `@name:usb` | the word in the `name` field; `@name\|description:usb` in either |
| `cab*` | words that start with `cab` |
| `%cabxe%` | words one letter different from `cabxe`, such as `cable`; `%%caxxe%%` allows two letters |
| `desks` | `desks`, and the words with its stem, `desk` among them; with `VERBATIM` on the query, or `NOSTEM` on the field, only `desks` |
| `"desk lamp"` | the words next to each other, in that order |

A query word is a whole word, or a form of it: `@name:cab` does not find "cable"; `@name:cab*` does. Words are stemmed in English unless the index, the document or the query (`LANGUAGE`) names another language; see [How words match](../guides/search.md#how-words-match).

```
> FT.SEARCH products desk RETURN 1 name
1) (integer) 2
2) "product:3"
3) 1) "name"
   2) "Oak desk"
4) "product:4"
5) 1) "name"
   2) "Desk lamp with USB port"
> FT.SEARCH products desks NOCONTENT VERBATIM
1) (integer) 0
> FT.SEARCH products %cabxe% NOCONTENT
1) (integer) 1
2) "product:1"
```

`INFIELDS n field ...` on `FT.SEARCH` or `FT.AGGREGATE` narrows the text clauses to the fields named, a clause's own field included: `@body:apple` with `INFIELDS 1 title` matches nothing. A name that is not a TEXT field of the index is a field with nothing in it, not an error.

```
> HSET doc:1 title "red apple" body "green pear"
(integer) 2
> HSET doc:2 title "green pear" body "red apple"
(integer) 2
> FT.CREATE docs ON HASH PREFIX 1 doc: SCHEMA title TEXT body TEXT
OK
> FT.SEARCH docs apple INFIELDS 1 title NOCONTENT
1) (integer) 1
2) "doc:1"
> FT.SEARCH docs "@body:apple" INFIELDS 1 title NOCONTENT
1) (integer) 0
```

### Words that sound alike

On a TEXT field created with `PHONETIC dm:en` (or `dm:fr`, `dm:pt`, `dm:es`), a query word also finds the words with its Double Metaphone code: `smith` finds "Smyth". A `dm:` code for another language, such as `dm:de`, is accepted and works as `dm:en`. Words shorter than three bytes get no code. `=>{$phonetic:false}` after a clause turns it off for that clause; `$phonetic:true` on a field without `PHONETIC` is the error `field does not support phonetics`. Write no space after `=>`.

```
> HSET person:1 name "John Smith"
(integer) 1
> HSET person:2 name "Jon Smyth"
(integer) 1
> FT.CREATE people ON HASH PREFIX 1 person: SCHEMA name TEXT PHONETIC dm:en
OK
> FT.SEARCH people smith NOCONTENT
1) (integer) 2
2) "person:1"
3) "person:2"
> FT.SEARCH people "@name:smith=>{$phonetic:false}" NOCONTENT DIALECT 2
1) (integer) 1
2) "person:1"
```

## Tags

A TAG field holds exact values, separated by commas. `@field:{value}` matches a value, in any case; `@field:{a|b}` any of several. In the braces a `*` at the end of a tag makes it a prefix, and a `$` at its start names a parameter.

Since 1.3.1 an escaped or quoted character is a character of the tag, as in Redis:

| Clause | Finds |
|---|---|
| `{US*}`, `{"US"*}` | the tags that start with `US` |
| `{US\*}`, `{"US*"}` | the tag `US*` |
| `{US\**}` | the tags that start with `US*` |
| `{\$US}`, `{"$US"}` | the tag `$US` (`{$US}` names a parameter) |
| `{\*}` | the tag `*` |
| `{US\ }` | the tag `US `, with its space |
| `{US \| BG}` | the tags `US` and `BG`; spaces at the ends of a tag are trimmed |

In quotes, and in a tag given as a parameter, a backslash before punctuation or a space is an escape, and before anything else it is a character: with `PARAMS 2 c "US\*"`, `{$c}` finds the tag `US*`, and `{"a\b"}` finds `a\b`. A parameter's value is one tag: a `*`, a `$`, a `|` or a `}` in it is a character of the tag. The same holds in `FT.SEARCH`, `FT.AGGREGATE`, `FT.HYBRID`, `FT.PROFILE` and `FT.EXPLAIN`, on `HASH` and `JSON` indexes and in every dialect.

A client that puts text from elsewhere into a clause escapes every character that is not a letter, a digit or `_`, or, better, gives the tag as a parameter: `@category:{$c}` with `PARAMS 2 c <tag>`.

```
> FT.SEARCH products @category:{furniture} RETURN 1 name
1) (integer) 2
2) "product:3"
...
```

## Numbers

`@field:[min max]` matches a NUMERIC field from `min` to `max`, both included. `(` before a bound excludes it; `-inf` and `+inf` are open ends.

```
> FT.SEARCH products "@price:[10 40]" RETURN 1 name
1) (integer) 2
2) "product:1"
...
4) "product:4"
...
> FT.SEARCH products "@price:[(35 +inf]" RETURN 1 name
1) (integer) 2
2) "product:2"
...
4) "product:3"
...
```

## Places

`@field:[lon lat radius unit]` matches a `GEO` field's documents within `radius` of the point, the unit being `m`, `km`, `mi` or `ft`. `GEOFILTER field lon lat radius unit` on `FT.SEARCH` is the same clause. It works in every dialect and scores nothing. See [Places: `GEO` fields](../guides/hybrid-and-geo-search.md#places-geo-fields).

```
> FT.SEARCH stores "@loc:[2.35 48.85 10 km]" RETURN 1 name
1) (integer) 1
2) "store:1"
3) 1) "name"
   2) "Louvre shop"
```

## Shapes

`@field:[WITHIN $s]`, `[CONTAINS $s]`, `[INTERSECTS $s]` and `[DISJOINT $s]` match a `GEOSHAPE` field's documents by how their shape meets the shape in parameter `s`, a WKT `POINT` or `POLYGON`. They need `DIALECT 2` or later, and score 0. See [Shapes: `GEOSHAPE` fields](../guides/hybrid-and-geo-search.md#shapes-geoshape-fields).

```
> FT.SEARCH shapes "@geom:[WITHIN $area]" PARAMS 2 area "POLYGON((-1 -1, 11 -1, 11 11, -1 11, -1 -1))" NOCONTENT DIALECT 2
1) (integer) 2
2) "shape:1"
3) "shape:2"
```

## Combining

| Query | Matches |
|---|---|
| `a b` | both (`AND`) |
| `a \| b` | either (`OR`) |
| `-a` | not `a` |
| `~a` | `a` optional: documents with it rank higher |
| `(...)` | groups |
| `*` | every document |

How far `-` and `~` reach depends on the dialect: see [Dialects](#dialects).

```
> FT.SEARCH products "(@category:{electronics} @price:[0 20])" RETURN 1 name
1) (integer) 1
2) "product:1"
3) 1) "name"
   2) "USB-C cable, 2 m"
> FT.SEARCH products "-@category:{furniture}" RETURN 1 name
1) (integer) 2
...
> FT.SEARCH products "desk ~lamp" NOCONTENT
1) (integer) 2
2) "product:4"
3) "product:3"
```

## Vectors

A VECTOR field is searched for its nearest neighbours to a vector passed as a parameter: `=>[KNN k @field $param AS name]`, with `DIALECT 2`. The vector is a blob of `DIM` little-endian elements of the field's `TYPE`. `AS name` returns each result's distance under that name; a smaller distance is nearer.

```
> FT.SEARCH products "*=>[KNN 2 @embedding $q AS score]" PARAMS 2 q <3 floats> RETURN 2 name score SORTBY score DIALECT 2
1) (integer) 2
2) "product:1"
3) 1) "name"
   2) "USB-C cable, 2 m"
   3) "score"
   4) "0.002251327"
4) "product:2"
5) 1) "name"
   2) "Wireless keyboard"
   3) "score"
   4) "0.009458303"
```

A query before `=>` filters first: the neighbours are found among the documents it matches. `HYBRID_POLICY ADHOC_BF` or `HYBRID_POLICY BATCHES` inside the brackets picks how; see [Vector search](../guides/search.md#vector-search).

```
> FT.SEARCH products "(@category:{furniture})=>[KNN 1 @embedding $q AS score]" PARAMS 2 q <3 floats> RETURN 2 name score DIALECT 2
1) (integer) 1
2) "product:4"
3) 1) "name"
   2) "Desk lamp with USB port"
   3) "score"
   4) "0.44589823"
```

To rank by words and by vector together, fusing the two, use [`FT.HYBRID`](../commands/ft.hybrid.md).

### Vector field options

| Algorithm | Options | |
|---|---|---|
| `FLAT` | `TYPE`, `DIM`, `DISTANCE_METRIC` | Exact: every vector is compared. Good up to tens of thousands of vectors. |
| `HNSW` | the same, and `M`, `EF_CONSTRUCTION` | Approximate, through a graph, and much faster on large sets. |

`TYPE` is `FLOAT32`, `FLOAT64`, `FLOAT16` or `BFLOAT16`; KiviDB keeps every vector as 32-bit floats, so a 16-bit field takes as much memory as a `FLOAT32` one. `INT8` and `UINT8` are not supported. `DISTANCE_METRIC` is `L2`, `COSINE` or `IP`. An index can have several VECTOR fields, each with its own dimension and metric. [`search-flat-int8`](configuration.md#search-flat-int8) gives large `FLAT` fields an 8-bit copy for a faster first pass.

An HNSW index keeps deleted vectors as tombstones, and rebuilds itself in the background once they are over a fifth of it; [`FT.DEBUG COMPACT`](../commands/ft.debug-compact.md) starts that by hand. A deleted vector's place is taken by the next vector inserted.

## JSON documents

An index `ON JSON` names each field by a JSONPath, and `AS` gives it the name queries use. A string is a TEXT or TAG value, an array of strings several, a boolean the tag `true` or `false`, a number a NUMERIC value, an array of numbers a vector, and a `"lon,lat"` string, or an array of them, a `GEO` value.

```
> JSON.SET book:1 $ '{"title":"Dune","year":1965,"tags":["scifi","classic"]}'
OK
> FT.CREATE books ON JSON PREFIX 1 book: SCHEMA $.title AS title TEXT $.year AS year NUMERIC $.tags[*] AS tags TAG
OK
> FT.SEARCH books @tags:{scifi}
1) (integer) 1
2) "book:1"
3) 1) "$"
   2) "{\"title\":\"Dune\",\"year\":1965,\"tags\":[\"scifi\",\"classic\"]}"
```

## Synonyms

A query word matches every word of the synonym groups, made with [`FT.SYNUPDATE`](../commands/ft.synupdate.md), that it is in, alone or in a field (`@name:light`), in documents written before the group as well as after. Only the word's own groups count: a word in a group with `lamp` does not reach the other groups `lamp` is in. A quoted phrase, and a word with `*` or `%`, is matched as written.

```
> FT.SYNUPDATE products g1 lamp light
OK
> FT.SEARCH products "desk light" NOCONTENT
1) (integer) 1
2) "product:4"
> FT.SEARCH products "\"desk light\"" NOCONTENT
1) (integer) 0
```
