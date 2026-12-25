---
title: "Search"
description: "Index hashes and JSON documents, and query them by words, tags, numbers, places, shapes and vector similarity, with KiviDB's built-in FT commands."
version: "1.3"
weight: 60
---

KiviDB has the Redis Query Engine's commands built in, with no module to load: [`FT.CREATE`](../commands/ft.create.md) indexes hashes or JSON documents under some key prefixes, and [`FT.SEARCH`](../commands/ft.search.md), [`FT.AGGREGATE`](../commands/ft.aggregate.md) and [`FT.HYBRID`](../commands/ft.hybrid.md) query them by words, tags, numeric ranges, places, shapes and vector similarity. Clients that speak the Redis Query Engine, `redis-py`'s `search()`, RedisVL, NRedisStack, LangChain's and LlamaIndex's Redis stores, use them unchanged, and so do valkey-glide's search calls (see [Replies over RESP3](#replies-over-resp3)).

This page covers indexes, text, tags, numbers, vectors and aggregations. [Hybrid and geo search](hybrid-and-geo-search.md) covers `FT.HYBRID`, `GEO` and `GEOSHAPE` fields in depth, and [Vector sets](vector-sets.md) the `V*` commands, which keep vectors under a key with no index.

## Creating an index

```
> FT.CREATE products ON HASH PREFIX 1 product: SCHEMA name TEXT WEIGHT 2 description TEXT category TAG price NUMERIC SORTABLE store GEO embedding VECTOR HNSW 6 TYPE FLOAT32 DIM 3 DISTANCE_METRIC COSINE
OK
```

The index covers the hashes whose names start with `product:`, those there already and those written later. `ON JSON` indexes JSON documents, with JSONPath field names: `$.name AS name TEXT`.

| Type | Holds | Queried with |
|---|---|---|
| `TEXT` | Words, and their stems. `WEIGHT` makes a field count more in the score; `NOSTEM` keeps its words as written; `PHONETIC dm:en` (or `dm:fr`, `dm:pt`, `dm:es`) also finds words that sound alike; `NOINDEX` keeps it out of searches. | `wireless`, `@name:wireless`, `"noise cancelling"`, `head*` |
| `TAG` | Exact values, separated by `SEPARATOR` (`,`); matched in lower case unless `CASESENSITIVE`. | `@category:{audio}`, `@category:{audio \| video}` |
| `NUMERIC` | Numbers. | `@price:[0 100]`, `@price:[(100 +inf]` |
| `GEO` | A point, `"lon,lat"`. | `@store:[2.35 48.85 50 km]`, or `GEOFILTER` |
| `GEOSHAPE` | A WKT `POINT` or `POLYGON`, on the plane (`FLAT`) or the sphere (`SPHERICAL`, the default). | `@area:[WITHIN $shape]`, `CONTAINS`, `INTERSECTS`, `DISJOINT`, from `DIALECT 2` |
| `VECTOR` | Embeddings: `FLAT`, exact, or `HNSW`, approximate and faster; `TYPE`, `DIM`, `DISTANCE_METRIC` (`L2`, `COSINE`, `IP`); for `HNSW`, `M`, `EF_CONSTRUCTION`, `EF_RUNTIME`. | `*=>[KNN 10 @embedding $vec]` |

`GEO` and `GEOSHAPE` fields are new in 1.3.0: see [Hybrid and geo search](hybrid-and-geo-search.md#places-geo-fields) for both, and for what an older node does with an index that has one.

### Index options

Before `SCHEMA`, `FT.CREATE` takes:

- **`FILTER <expr>`**: the index holds only the documents the expression accepts, on `ON HASH` and `ON JSON` indexes alike. The expression is the one `FT.AGGREGATE` takes in `FILTER` and `APPLY`, over the document's fields. It is applied to the documents already there, to every write after, and through `FT.ALTER`, `RENAME`, `COPY`, `RESTORE`, expiry, snapshots and AOF rewrites; [`FT.INFO`](../commands/ft.info.md) shows it as `filter` under `index_definition`. An expression that does not parse is `Invalid filter expression`.
- **`NOFREQS`**: a word counts once in a document, however often it is in it, for every scorer; the document's length and the `TFIDF` norm are still the real ones. `FT.INFO` lists it under `index_options`.
- `LANGUAGE`, `LANGUAGE_FIELD` and `STOPWORDS`: see [How words match](#how-words-match).

With the products of [Searching](#searching) below, an index of those under 100:

```
> FT.CREATE cheap ON HASH PREFIX 1 product: FILTER "@price < 100" SCHEMA name TEXT price NUMERIC
OK
> FT.SEARCH cheap * RETURN 1 price
1) (integer) 2
2) "product:3"
3) 1) "price"
   2) "89"
4) "product:2"
5) 1) "price"
   2) "15"
> HSET product:1 price 99
(integer) 0
> FT.SEARCH cheap * NOCONTENT
1) (integer) 3
2) "product:3"
3) "product:1"
4) "product:2"
> HSET product:1 price 199
(integer) 0
> FT.SEARCH cheap * NOCONTENT
1) (integer) 2
2) "product:3"
3) "product:2"
> FT.CREATE bad ON HASH PREFIX 1 product: FILTER "@price <" SCHEMA name TEXT
(error) Invalid filter expression
```

Until 1.2.2, `FILTER` was refused and `NOFREQS` was accepted and changed nothing. An index made with `NOFREQS` under 1.2 and loaded from a 1.2 snapshot keeps counting frequencies, since that snapshot does not say it has the option; made again (or replayed from an AOF with no snapshot part), it has it.

## Indexing

A document is indexed as it is written: once `HSET` or `JSON.SET` returns, searches find it. `FT.CREATE` indexes the keys already there before it replies (with `SKIPINITIALSCAN` it skips them: their words are not indexed, and only documents written since are found by a word, though a `*` query still lists every key under the prefixes), and so can take a while on a large dataset.

A document leaves its indexes whatever command takes it away: `DEL`, `SET` or `SETEX` over it, a `*STORE` command that writes another type at its key, `RENAME`, expiry. A key past its time to live is no document, even before the expiry cycle deletes it, and a hash field past its own deadline is not found, matched, returned or loaded, as `HGET` does not return it, until its `HDEL` comes. A key renamed is indexed under its new name.

Indexes are kept in the snapshot, HNSW graphs included, and the rest is built again from the keys when the server starts; meanwhile commands get `LOADING`. After a crash, each HNSW graph holds every vector of the documents the snapshot and the append-only file bring back, and an index created after the last snapshot holds the documents written after it as well.

An index belongs to the database it was created in: writes in other databases do not touch it, and it is seen only from that database. [`FT._LIST`](../commands/ft._list.md) lists the selected database's indexes, and from another database the commands that name an index answer that it does not exist. Names are still one namespace across databases:

```
> FT.CREATE idx0 ON HASH PREFIX 1 doc: SCHEMA t TEXT
OK
> SELECT 1
OK
> FT._LIST
(empty array)
> FT.INFO idx0
(error) SEARCH_INDEX_NOT_FOUND Index not found: idx0
> FT.CREATE idx0 ON HASH SCHEMA t TEXT
(error) Index already exists
```

An index that does not exist is `SEARCH_INDEX_NOT_FOUND Index not found: <name>`, from every `FT.*` command, as in Redis 8. A client answered in valkey-search's shape (see [Replies over RESP3](#replies-over-resp3)) gets valkey-search's words instead: `Index with name '<name>' not found in database <n>`.

[`FT.DROPINDEX`](../commands/ft.dropindex.md) drops an index and keeps its documents; with `DD`, it deletes them too. Replicas and the append-only file get those deletions as `DEL`s, and then the drop without `DD`. A replica builds its own indexes. In a [cluster](cluster.md), each master indexes its own keys; see [Search in a cluster](#search-in-a-cluster).

## Searching

```
> HSET product:1 name "Wireless headphones" description "Over-ear, noise cancelling" category audio price 199 store "-0.1276,51.5072" embedding <3 floats>
(integer) 6
> HSET product:2 name "USB-C cable" description "Braided charging cable" category accessories price 15 store "2.3522,48.8566" embedding <3 floats>
(integer) 6
> HSET product:3 name "Bluetooth speaker" description "Wireless, waterproof" category audio price 89 store "13.405,52.52" embedding <3 floats>
(integer) 6

> FT.SEARCH products wireless RETURN 1 name
1) (integer) 2
2) "product:1"
3) 1) "name"
   2) "Wireless headphones"
4) "product:3"
5) 1) "name"
   2) "Bluetooth speaker"

> FT.SEARCH products "@category:{audio} @price:[0 100]" RETURN 1 name
1) (integer) 1
2) "product:3"
3) 1) "name"
   2) "Bluetooth speaker"
```

(`<3 floats>` stands for the vector's 12 bytes, three little-endian 32-bit floats, which a client library sends as a binary value.)

Words next to each other must all match; `|` is or, `-` is not, `~` is optional, `( )` groups. [Search queries](../reference/search-queries.md) gives the whole syntax.

`LIMIT offset count` pages through the results (10 by default), `RETURN` chooses the fields, `NOCONTENT` returns only the keys, `WITHSCORES` the scores, `HIGHLIGHT` wraps the words that matched, `SORTBY` sorts by a field. `INFIELDS n field ...` limits the query's words to some TEXT fields:

```
> FT.SEARCH products wireless INFIELDS 1 description NOCONTENT
1) (integer) 1
2) "product:3"
> FT.SEARCH products "@name:wireless" INFIELDS 1 description NOCONTENT
1) (integer) 0
```

A clause's own field is narrowed by `INFIELDS` too, as the second query shows; a name that is not a TEXT field of the index is a field with nothing in it, not an error; `INFIELDS 0` is every field, and the last `INFIELDS` given counts. Tag, numeric, geo and vector clauses are not affected. Until 1.2.2, `INFIELDS` was refused.

### Query dialect

A query that names no `DIALECT` is read in the default dialect, **1**, as in Redis. [`search-default-dialect`](../reference/configuration.md#search-default-dialect) (`CONFIG SET`, the configuration file, or `FT.CONFIG SET DEFAULT_DIALECT`) sets another, from 1 to 4. The dialects read `-` and `~` differently. In dialect 1 they take the rest of the query as their operand, up to a `)`: `-wireless speaker` is not (`wireless speaker`), and `~red apple` is an optional `red apple`. From dialect 2 on, `-wireless speaker` is `speaker` without `wireless`:

```
> FT.SEARCH products "-wireless speaker" NOCONTENT
1) (integer) 2
2) "product:1"
3) "product:2"
> FT.SEARCH products "-wireless speaker" NOCONTENT DIALECT 2
1) (integer) 0
```

`FT.EXPLAIN` shows the difference: in dialect 1 the plan of this query is `NOT{ INTERSECT { wireless speaker } }`, in dialect 2 `INTERSECT { NOT{ wireless } speaker }`. Vector (`KNN`) clauses, parameters in a query and the shape clauses of `GEOSHAPE` fields need `DIALECT 2` or later.

**Upgrading from 1.2:** 1.2 read a query that named no dialect as dialect 2. Nothing fails after the upgrade: a query with `-` or `~` answers other documents, or other scores. Clients that send `DIALECT 2` themselves (RedisVL, LangChain, ...) are not affected. To keep 1.2's reading for every query, set `search-default-dialect 2`. [`FT.HYBRID`](../commands/ft.hybrid.md) refuses `DIALECT`, as Redis does, and reads its queries in the default dialect.

### Scores

Results are ranked by score, highest first, or sorted with `SORTBY`. The scores are Redis 8.10's for the same data and query, to the last digit but for the few cases [Differences](#differences-from-the-redis-query-engine) lists. The default scorer is `BM25STD`; `SCORER` picks another for one query, and `FT.CONFIG SET DEFAULT_SCORER` for every query that names none:

| `SCORER` | |
|---|---|
| `BM25STD` | The default: BM25, over the whole document. |
| `BM25STD.TANH` | `BM25STD`, brought into 0 to 1 (`FT.CONFIG` `BM25STD_TANH_FACTOR`). |
| `BM25` | RediSearch's older BM25. |
| `TFIDF`, `TFIDF.DOCNORM` | How often the words are in the document, by how rare they are; `DOCNORM` divides by the document's length. |
| `DISMAX`, `DOCSCORE` | As in Redis. A document's own score is always 1. |
| `HAMMING` | 0: there are no payloads. |

An unknown name is the error `No such scorer <name>`. `FT.SEARCH` takes the name in any case; `FT.HYBRID` only in capitals.

```
> FT.SEARCH products wireless WITHSCORES NOCONTENT
1) (integer) 2
2) "product:1"
3) "0.6384478870813907"
4) "product:3"
5) "0.515882509365828"
> FT.SEARCH products wireless WITHSCORES NOCONTENT SCORER TFIDF
1) (integer) 2
2) "product:1"
3) "1"
4) "product:3"
5) "0.5"
```

What counts, as in Redis: a word's count is taken over the whole document (once, in an index made with `NOFREQS`); a field's `WEIGHT` counts each of its words that many times, in that count and in the document's length; a TAG value the query asks for (`@category:{audio}`) is a term, and scores; `NOT`, NUMERIC, geo and shape clauses score nothing. The number of documents and their average length are those of the documents there now, as they are written again and deleted.

Documents that score the same come in the order they were written, as in Redis, and so do rows with equal `SORTBY` values (`ASC` first written first, `DESC` the reverse, documents without the value last). A write that names a field of the index makes its document the last written; a write of other fields of the hash, and a `RENAME`, leave it where it is. Snapshots keep that order, the AOF replays it and replicas have their master's. Its limits: `HEXPIRE` of an indexed field leaves the document where it is; with KNN and `k` below the number of vectors at the same distance, which of those are returned is not decided by that order; `FT.HYBRID` does not use it; an index of vector fields only keeps the order of the keys; and a replica fed from its master's stream can order documents written at the same moment from different connections otherwise than its master.

### How words match

Text is split into words at spaces and punctuation, and lower-cased. Each word is indexed with its stem, and a query word is looked for as itself, as its stem, and as the other words with that stem, so that a word finds its other forms, as in Redis:

```
> FT.SEARCH products cables NOCONTENT
1) (integer) 1
2) "product:2"
> FT.EXPLAIN products cables
UNION {
  cables
  +cabl(expanded)
  cabl(expanded)
}
```

- The language is English, unless `FT.CREATE ... LANGUAGE <language>` names another, or a document names its own, in the field that `LANGUAGE_FIELD` gives. `FT.SEARCH` and `FT.AGGREGATE ... LANGUAGE <language>` stem a query's words in another language.
- Words are stemmed in Arabic, Danish, Dutch, English, Finnish, French, German, Greek, Hungarian, Italian, Norwegian, Portuguese, Romanian, Russian, Spanish, Swedish, Tamil and Turkish, by Snowball's stemmers. The other languages Redis knows (Chinese, Hindi, Irish, ...) are accepted, and their words are indexed and looked for as written. A language Redis does not know is `Invalid language`.
- `VERBATIM` on a query looks for its words as written; `NOSTEM` on a field indexes them as written.
- A word shorter than [`search-min-stem-len`](../reference/configuration.md#search-min-stem-len) bytes, 4 by default (`FT.CONFIG` `MINSTEMLEN`, at least 2), is not stemmed.

Stems aside, a query word matches the same word, whole: `able` does not find `cable`. `head*` matches words that start with `head`, `*phones` those that end with it, `%hedphones%` those within one letter of it (`%%...%%`, two; `%%%...%%%`, three). Common English words, `the`, `a`, `of` and the like, are not indexed; `STOPWORDS` in `FT.CREATE` gives another list, `STOPWORDS 0` none.

Synonym groups, made with [`FT.SYNUPDATE`](../commands/ft.synupdate.md), widen a word: a query word matches every word of the groups it is in, in documents written before the group as well as after. A quoted phrase is matched as written.

```
> FT.SYNUPDATE products g1 headphones earphones
OK
> FT.SEARCH products earphones RETURN 1 name
1) (integer) 1
2) "product:1"
3) 1) "name"
   2) "Wireless headphones"
```

#### Words that sound alike

A TEXT field made with `PHONETIC dm:en` (or `dm:fr`, `dm:pt`, `dm:es`) also indexes each word of 3 bytes or more (`FT.CONFIG` `MIN_PHONETIC_TERM_LEN`) under its Double Metaphone code, the codes Redis gives. A query word on such a field is looked for as the word, as its code and as its stem, so `jon` finds `John` and `Jane`, which sound alike to Double Metaphone. Any other `dm:` language code, such as `dm:de`, is accepted too and gives the same codes as `dm:en`: the one Double Metaphone is used whatever the code says. A code is no word of the document: it is not in the document's length, and it scores as Redis scores it.

```
> HSET person:1 name "John Smith"
(integer) 1
> HSET person:2 name "Jane Smyth"
(integer) 1
> HSET person:3 name "Jon Smithers"
(integer) 1
> FT.CREATE people ON HASH PREFIX 1 person: SCHEMA name TEXT PHONETIC dm:en
OK
> FT.SEARCH people jon NOCONTENT
1) (integer) 3
2) "person:3"
3) "person:1"
4) "person:2"
> FT.SEARCH people "@name:jon=>{$phonetic:false}" NOCONTENT
1) (integer) 1
2) "person:3"
> FT.EXPLAIN people jon
UNION {
  jon
  <JN(expanded)
  +jon(expanded)
}
```

`$phonetic: false` turns it off for one clause, and `$phonetic: true` on a field that is not phonetic is the error `field does not support phonetics`. Write the attributes right after `=>`, with no space between (`=>{$phonetic:false}`): a space after `=>` is a syntax error here, where Redis takes it.

**Upgrading from 1.2:** 1.2 accepted `PHONETIC` and indexed nothing for it. In 1.3 a phonetic field holds an extra term for each word of three bytes or more, indexed as the data loads (so the first start of 1.3 takes a little longer and the index a little more room), and queries on it find words that sound alike, with other scores.

### Tag filters

`@category:{audio | video}` finds the documents with one of the tags named. In the braces `|` separates the tags, spaces at the ends of a tag are trimmed, a `*` at the end of a tag makes it a prefix (`{aud*}`) and a `$` at its start names a parameter (`{$c}`, with `PARAMS`). Since 1.3.1 an escaped or quoted character is a character of the tag, as in Redis:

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

The full list of clauses is in [Search queries](../reference/search-queries.md#tags).

## Vector search

Store each document's embedding in the vector field as its floats, little-endian, and query with the query's embedding as a parameter:

```
> FT.SEARCH products "*=>[KNN 2 @embedding $v AS score]" PARAMS 2 v <3 floats> SORTBY score RETURN 2 name score DIALECT 2
1) (integer) 2
2) "product:1"
3) 1) "name"
   2) "Wireless headphones"
   3) "score"
   4) "0.008903027"
4) "product:3"
5) 1) "name"
   2) "Bluetooth speaker"
   3) "score"
   4) "0.0096001625"
```

The score is the distance: smaller is nearer. With `COSINE` it is 1 less the cosine; with `L2`, the squared distance; with `IP`, 1 less the inner product.

A filter before `=>` narrows the candidates, and the nearest of those are returned. Any clause can filter, a place included:

```
> FT.SEARCH products "@category:{audio}=>[KNN 1 @embedding $v AS score]" PARAMS 2 v <3 floats> RETURN 2 name score DIALECT 2
1) (integer) 1
2) "product:1"
3) 1) "name"
   2) "Wireless headphones"
   3) "score"
   4) "0.008903027"
> FT.SEARCH products "@store:[2.35 48.85 1000 km]=>[KNN 1 @embedding $v AS score]" PARAMS 2 v <3 floats> RETURN 2 name score DIALECT 2
1) (integer) 1
2) "product:1"
3) 1) "name"
   2) "Wireless headphones"
   3) "score"
   4) "0.008903027"
```

`@embedding:[VECTOR_RANGE 0.2 $v]` returns every document within a distance.

How it is done:

- **HNSW, no filter:** the graph is searched with `EF_RUNTIME` candidates, at least 50 (more is nearer to exact, and slower; the default `EF_RUNTIME` is 10, as in Redis, so the default answers with the recall Redis gives at about `EF_RUNTIME 50`: compare the two at the same recall). An index of fewer than 500 vectors is searched exactly.
- **With a filter:** the documents that match it are found first, from the TAG, NUMERIC and geo postings ([below](#performance)). When they are few, up to `max(2000, sqrt(12 × EF_RUNTIME × N))` of the `N` vectors in the graph, each is measured: the answer is exact. When they are more, the graph is searched keeping only the documents that match, for as many distances as measuring them all would have cost, and the rest are measured if that runs out. `HYBRID_POLICY ADHOC_BF` in the KNN clause always measures; `HYBRID_POLICY BATCHES` always searches the graph, with no limit (`BATCH_SIZE` is accepted, and changes nothing).
- **FLAT** always measures. Its vectors are in fixed blocks of slots, each on a cache line: a KNN of the whole index reads the blocks in order, and a filtered one goes from each matching document straight to its slot. A FLAT index keeps its blocks while it lives: after many deletes its memory stays at its peak, the slots given back taken by the next documents.
- **int8 first pass:** with [`search-flat-int8`](../reference/configuration.md#search-flat-int8) `yes` (off by default; x86_64 only), a FLAT field of 256 dimensions or more gets an int8 copy of its vectors, made off the write path by one thread, and a scan of 1,024 candidates or more measures a candidate exactly only when its bound could beat the k-th held. The reply is the exact scan's; the copy adds about a quarter of the vectors' memory and is shown in `FT.INFO` under `flat_int8_indexes`.
- **Documents that left the index:** a document deleted, expired or written with another vector leaves its node in the HNSW graph until the slot is used again or the graph is compacted; a search walks through such nodes and never returns them. A graph is compacted in the background once 64 of its nodes and a fifth of it have left, whatever way they left; [`FT.DEBUG COMPACT`](../commands/ft.debug-compact.md) starts it at once.
- **Deadlines:** a document whose vector field has passed its deadline is left out, and the search asks for more; it stops at the query's `TIMEOUT`.

Distances are computed with the CPU's vector instructions, AVX-512, AVX2 with FMA, or NEON, whichever the machine has, and a cosine query is scaled to unit length once per search. Every vector is kept as 32-bit floats in the index, whatever `TYPE` it was given (`FLOAT32`, `FLOAT64`, `FLOAT16`, `BFLOAT16`; `INT8` and `UINT8` are not supported), and once more, as given, in its document.

### Building HNSW indexes

A vector written to an HNSW index is put in its graph's backlog, and helper threads link it into the graph, so that one client loading documents does not build the graph on one CPU. A search measures every vector of the backlog exactly, beside what it finds in the graph, so a document is found from the moment its `HSET` is answered. The backlog holds at most 1,024 vectors and 128 Ki floats; a writer that finds it full links its vector itself. `FT.CREATE` over existing keys, a restart and a replica's full sync hand their vectors over the same way.

A small `M` leaves some documents out of reach. An HNSW search follows links from vector to vector, and a vector to which no other keeps a link is found by no unfiltered search, whatever its `EF_RUNTIME`. That is so for any HNSW graph; the rarer, the more links there are. In one test set: about 4 % of 10,000 with `M 4 EF_CONSTRUCTION 16`, 37 of 25,000 with `M 8 EF_CONSTRUCTION 64`, 1 of 25,000 with `M 16 EF_CONSTRUCTION 200`. Keep `M` at 16 or more where each document has to be found, or use a `FLAT` index, which measures them all.

How many helpers there are is [`search-index-threads`](../reference/configuration.md#search-index-threads), read at startup: a number, or `auto`, the default. `auto` starts none on a machine of fewer than 8 CPUs or under a CPU quota (a container's `--cpus`, a Kubernetes CPU limit), where each write links its own vector, as in 1.2; otherwise one fewer than the CPUs, of which (CPUs - 2) / 2 link while the server serves clients, and all while it does nothing but load. `FT.INFO` shows `hnsw_backlog`, `hnsw_backlog_bytes`, `hnsw_index_threads` (started) and `hnsw_index_threads_active` (linking now). On an Azure D8s_v5, one client loading 50,000 384-dimension documents builds the graph about 4 times as fast as 1.2.2 did.

## Aggregating

`FT.AGGREGATE` groups, computes and sorts:

```
> FT.AGGREGATE products "*" GROUPBY 1 @category REDUCE COUNT 0 AS n REDUCE AVG 1 @price AS avg_price
1) (integer) 2
2) 1) "category"
   2) "audio"
   3) "n"
   4) "2"
   5) "avg_price"
   6) "144"
3) 1) "category"
   2) "accessories"
   3) "n"
   4) "1"
   5) "avg_price"
   6) "15"
```

`GROUPBY` with `REDUCE` (`COUNT`, `COUNT_DISTINCT`, `COUNT_DISTINCTISH`, `SUM`, `AVG`, `MIN`, `MAX`, `STDDEV`, `QUANTILE`, `TOLIST`, `FIRST_VALUE`, `RANDOM_SAMPLE`, `COLLECT`), `APPLY` expressions, `FILTER`, `SORTBY`, `LIMIT`, `LOAD`, and `WITHCURSOR` to read large results a page at a time.

Numbers are written as Redis writes them: an integer when the number is one, else with 12 significant digits, and `inf`, `-inf` and `nan` where there is no number. The steps work on the full double, not on its 12 digits.

```
> FT.AGGREGATE products "*" LOAD 1 @price APPLY "@price / 3" AS third
1) (integer) 3
2) 1) "price"
   2) "199"
   3) "third"
   4) "66.3333333333"
3) 1) "price"
   2) "15"
   3) "third"
   4) "5"
4) 1) "price"
   2) "89"
   3) "third"
   4) "29.6666666667"
```

- The first element of the reply (`total_results` under RESP3) is, for a grouped aggregation, the number of groups the last `GROUPBY` made, before `LIMIT`; for one with a `SORTBY` and no `GROUPBY`, the rows that reached the sort. A client such as redis-py's `AggregateResult.total` pages by it.
- A group's columns come in the order its `GROUPBY` and `REDUCE`s name them. Rows come in the order their documents were written, and groups in the order of their first documents, except where every reducer is `COUNT`, `MIN`, `MAX` or `COUNT_DISTINCT`: those rows are read in any order, and so their groups come in any order. Add `SORTBY` for a fixed order.
- A reducer with nothing to work on, a division by zero or the square root of a negative number gives `nan`, `inf` or `-inf`; `AVG` is over the values that are numbers; `QUANTILE` is the value at rank `ceil(q × n)`.

**Upgrading from 1.2:** 1.2 wrote `2.5` as `2.500000`, gave `0` or an empty string where 1.3 gives `nan` or `inf`, sorted a group's columns by name, and reported the rows of the page as a grouped aggregation's total. A client that reads the values as numbers gets what they were, to 12 digits; one that compares the text sees the change.

A KNN clause keeps the nearest `k` documents of those the filter before it leaves, found exactly, with their distance under the clause's `AS` name for `LOAD`, `SORTBY` and `GROUPBY`; in a cluster, the nearest of every master's. A `VECTOR_RANGE` clause with `$YIELD_DISTANCE_AS: name` gives each row its distance under that name, which the steps can use: RedisVL's `SemanticRouter` averages it by route. A row shows these distances first, then `__score` and the fields `LOAD` names.

```
> FT.AGGREGATE products "*=>[KNN 2 @embedding $v AS score]" PARAMS 2 v <3 floats> LOAD 2 @name @score SORTBY 2 @score ASC DIALECT 2
1) (integer) 2
2) 1) "score"
   2) "0.00890302658081"
   3) "name"
   4) "Wireless headphones"
3) 1) "score"
   2) "0.0096001625061"
   3) "name"
   4) "Bluetooth speaker"
```

### Expressions

`FILTER` and `APPLY` of `FT.AGGREGATE` and `FT.HYBRID`, and `FILTER` of `FT.CREATE`, take an expression over a row's fields: `@status == "open" && @price * 1.2 < 100`.

A string is in double or in single quotes, and ends at the first quote of its own kind that is not escaped. The other kind is a character of it. A backslash before punctuation or a space is an escape, and before anything else a character, as in Redis:

| String | Text |
|---|---|
| `"it's"`, `'it\'s'` | `it's` |
| `"say \"hi\""`, `'say "hi"'` | `say "hi"` |
| `"a\\b"`, `"a\b"` | `a\b` |
| `"$US"`, `'US*'` | `$US`, `US*` |

`$name` is not a parameter in an expression, in a string or outside one, in Redis as here. Text from elsewhere is best matched in the query, where `PARAMS` gives it as it is (`@country:{$c}`: see [Tag filters](#tag-filters)). In an expression, put a backslash before each backslash and each quote of the text and the whole in quotes.

An expression is read whole. A string that is not closed, a character that is no part of an expression, something after its end, a function that does not exist or one with too few or too many arguments is an error, such as `Syntax error at offset 6 near '$p'`, given before any row is read; so is `AS` with no name. `@a\.b` names the field `a.b`, `^` is a power and `case` is `if`. An expression has at most 1024 parts and nests at most 64 deep, and each part is evaluated once for a row, however deep it is. The texts that `+` and `format` make in one query, over what its rows hold, come to 256 MB at most; past that the query is an error. `TIMEOUT` holds within a row whose texts are large.

`==`, `!=`, `<`, `<=`, `>` and `>=` compare two texts byte by byte, and two values of which one is a number as numbers. A NUMERIC field, a number written without quotes, and what a function, a reducer or an `APPLY` computed are numbers. Any other field, and a field that is not in the schema, is a text, also when it holds digits: with `100` and `1e2` in a TAG field, `@code == "100"` is true of the first and `@code == 100` of both, and `@code < "9"` is true of both. A text that is no number is neither below, above nor equal to one. Two TEXT fields that hold numbers are two texts: `@qty * 1 < @max * 1` compares them as numbers. In an index's `FILTER`, a comparison with a field the document does not have is false.

`FILTER` and `APPLY` take one argument (`FILTER '@t == "US"'`): sent as several, it is answered `Unknown argument`, and so is a clause that is misspelt. `INKEYS` and `INFIELDS`, which `FT.AGGREGATE` does not have here, are refused.

The `FILTER` of an index made by 1.3.0 or earlier keeps the meaning it had there: strings have no escapes, and two texts that read as numbers compare as numbers. Drop the index and create it again to have it read as above. An index whose `FILTER` cannot be read does not stop a start: the log names it, it holds no document, and the rest is loaded. A snapshot, a log or a stream can hold a `FILTER` that 1.3.0 does not read (single quotes, `^`, or a comparison or an escape it reads otherwise): 1.3.0 refuses such a snapshot, and a replica on 1.3.0 that gets the `FT.CREATE` in the stream logs a warning and goes on without that index. Upgrade replicas before their master, and keep a copy of the snapshot from before the upgrade if you may go back.

## Hybrid search

[`FT.HYBRID`](../commands/ft.hybrid.md) runs a text query and a vector query on one index and fuses their rankings, by rank (`RRF`) or by weighted score (`LINEAR`), as Redis 8.10 does. Its reply is Redis's: `total_results`, `results`, `warnings` and `execution_time`, which redis-py and RedisVL's `HybridQuery` read. [Hybrid and geo search](hybrid-and-geo-search.md#hybrid-search-with-fthybrid) shows it at work, and what changed in its reply since 1.2.

## Time limits

`TIMEOUT <ms>` on `FT.SEARCH`, `FT.AGGREGATE` or `FT.HYBRID` cuts a query short when it runs out of time. A query that names none runs to the end, unless [`search-timeout`](../reference/configuration.md#search-timeout) (`FT.CONFIG` `TIMEOUT`) is set. It is `0`, no limit, by default, where Redis's is 500 ms: a query here can read every document, and a limit nobody asked for would make a large index's counts short without a word over RESP2.

What running out means is [`search-on-timeout`](../reference/configuration.md#search-on-timeout) (`FT.CONFIG` `ON_TIMEOUT`):

- `return`, the default, and `return-strict` (`return_strict` is the same): the reply holds what was found, and its count is that partial count. Over RESP3, its `warning` says `Timeout limit was reached`; over RESP2, nothing says so.
- `fail`: the error `Timeout limit was reached`.

On an index of 300,000 documents, a fuzzy word, which reads every document:

```
> FT.SEARCH big "%comon%" LIMIT 0 0
1) (integer) 137947
> FT.SEARCH big "%comon%" LIMIT 0 0 TIMEOUT 1
1) (integer) 489
> FT.CONFIG SET ON_TIMEOUT fail
OK
> FT.SEARCH big "%comon%" LIMIT 0 0 TIMEOUT 1
(error) Timeout limit was reached
```

The time is checked in the scan of the documents, the sort of the matches and `SORTBY`, the nearest-neighbour step of a `KNN` (filtered or not), the shape clauses, and `FT.AGGREGATE`'s `GROUPBY`, `APPLY`, `FILTER` and `SORTBY`. A query that finishes, however late, is not reported as cut short; every `FT.CURSOR READ` page of an aggregation that was carries the warning. `FT.HYBRID` takes `TIMEOUT` too, for both of its queries and the steps after them, and under `return` warns for each part cut short. In a cluster, each master reports whether its part ran out of time, and the node that merges the answers applies `ON_TIMEOUT`. `search-global-timeout` is not implemented.

Until 1.2.2, `return_strict` was taken as `fail`, `return-strict` was refused, and `FT.HYBRID` took no `TIMEOUT`.

## Replies over RESP3

Over RESP3 (`HELLO 3`), `FT.SEARCH`, `FT.AGGREGATE` and its cursor, `FT.HYBRID`, `FT.INFO` and `FT._LIST` answer as Redis 8 does, with maps, unless [`search-resp3-reply`](../reference/configuration.md#search-resp3-reply) says otherwise:

| `search-resp3-reply` | Over RESP3 |
|---|---|
| `auto` (default) | Redis 8's shape, except to a valkey-glide client (one whose `CLIENT SETINFO LIB-NAME` begins with `Glide`): valkey-search's. |
| `redis` | Redis 8's shape, for every connection. |
| `valkey` | valkey-search's shape, for every connection. |

```
> HELLO 3
...
> FT.SEARCH products "@category:{audio}" RETURN 1 name
1# attributes => (empty array)
2# format => STRING
3# results => 1) 1# id => "product:3"
       2# extra_attributes => 1# "name" => "Bluetooth speaker"
       3# values => (empty array)
    2) 1# id => "product:1"
       2# extra_attributes => 1# "name" => "Wireless headphones"
       3# values => (empty array)
4# total_results => (integer) 2
5# warning => (empty array)
> CLIENT SETINFO LIB-NAME GlideRs
OK
> FT.SEARCH products "@category:{audio}" RETURN 1 name
1) (integer) 2
2) "product:3"
3) 1) "name"
   2) "Bluetooth speaker"
4) "product:1"
5) 1) "name"
   2) "Wireless headphones"
```

(`product:1` comes last here because it was written last, by the `HSET` of the `FILTER` example.)

valkey-search answers a RESP3 connection with the arrays of RESP2, and valkey-glide reads only those; so in the valkey shape `FT.SEARCH`, `FT.AGGREGATE`, `FT.CURSOR READ`, `FT._LIST` and `FT.INFO` have the RESP2 layout, `FT.HYBRID` is the count then each row as a flat array, `FT.INFO` lists a vector field's dimensions, metric, type and algorithm in an `index` list, and `FT.PROFILE` is the search's reply then a flat list of `parse.time`, `total.time` and `all.count`. The timeout warning is not in that shape, and a KNN `WITHSCORES` gives the distance where valkey-search gives 0. An index that does not exist is named in valkey-search's words to such a client, over RESP2 too.

In Redis's shape the fixed names (`attributes`, `results`, `id`, `total_results`, ...) are simple strings, as Redis writes them; field names and values, which come from the data, are bulk strings. `FT._LIST` and `FT.TAGVALS` answer a set, and `FT.SYNDUMP` a map from each word to its groups, as in Redis 8.10. RESP2 replies are the same whatever the setting, and so are a script's: a script reads RESP2 shapes unless it calls `redis.setresp(3)`. The setting belongs to the node: in a cluster, set every node alike.

## Search in a cluster

In a [cluster](cluster.md), each master indexes its own keys, `FT.CREATE` and `FT.DROPINDEX` reach every master, and `FT.SEARCH` and `FT.AGGREGATE` ask every master and merge their answers. The node that is asked tells the others which dialect it read the query in, and keeps its connections to them open for the next searches. `FT.SPELLCHECK`, `FT.PROFILE` and `FT.SYNDUMP` answer from the node they are sent to.

`FT.HYBRID` is refused in a cluster of more than one master (`FT.HYBRID is not supported across a cluster's masters yet`): one node's answer would be only part of the cluster's. A cluster of one master answers it.

While a cluster is upgraded, 1.2 and 1.3 masters work together for `FT.SEARCH` and `FT.AGGREGATE`; a query with a `GEO` clause or `GEOFILTER` is an error while a master runs 1.2, since that master refuses its part, rather than a partial reply.

## Performance

Words are found through the index: a word, its stem, a prefix, suffix or infix, and `AND`, `OR` and `NOT` of them, are answered from the documents the index lists for each word, without reading a document. A phrase is checked in each candidate, and a fuzzy word reads every document.

TAG, NUMERIC and `GEO` fields are indexed too: each index numbers its documents, and keeps, for each tag, the documents that hold it, and each NUMERIC field's values in order (a `GEO` field's points as their geohashes, read as a NUMERIC field's values are). A query made of these clauses, with `AND`, `OR`, `NOT`, `*` and `~`, is a set of documents found without reading any. An `AND` starts from its smallest clause and tries the documents left against the larger ones, and stops at the first empty clause; a NUMERIC range that takes in more than a quarter of the documents is read off the values in document order. A TEXT clause narrows the set to its candidates, which are checked; a clause the postings cannot answer falls back to reading every document.

Such a query, with no words to score, reads only the documents of the page it returns, and `FT.SEARCH` without `WITHSCORES` does not score them. Its count is the size of the set, also when keys have a time to live. Gorse's queries (two tags and a numeric range, `SORTBY` a score) over 4,000,000 documents take about 0.7 ms of server time on an Azure D8s_v5. A query with words to score, a vector clause, or `SORTBY` a TAG or TEXT field still reads every match.

An `FT.AGGREGATE` whose first step is a `GROUPBY` with `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `COUNT_DISTINCT` or `COUNT_DISTINCTISH` puts each hash into its group as it reads it, without making a row of it: over 2,000,000 hashes, `GROUPBY 1 @communityNumber REDUCE COUNT 0` takes 0.9 s, where 1.2.2 took 3.5 s.

Queries do not hold writes up: a write that finds the index busy is queued, and the next query applies the queue before it reads, so it sees every write that returned before it began. `FT.INFO` and `FT.SPELLCHECK` know how many documents an index holds without reading the database.

This costs memory: about 100 bytes a document, for its number and its place in key order, 33 to 37 bytes for each TAG or NUMERIC field it has, plus the text of each distinct tag; a TEXT word or tag that one document holds is kept with that document rather than in a list of its own. [`FT.INFO`](../commands/ft.info.md) reports what each part holds. `FT.DEBUG POSTINGS <index> OFF` and `FT.DEBUG PAGE <index> OFF` turn the postings, or the page reads, off for one index, to compare.

## Upgrading from 1.2

What a search application may notice after moving from 1.2.x to 1.3.0:

- A query that names no `DIALECT` is read in dialect 1, not 2 ([Query dialect](#query-dialect)).
- `FT.AGGREGATE` and `FT.HYBRID` write numbers as Redis does, and a grouped aggregation's total is its number of groups ([Aggregating](#aggregating)).
- `FT.HYBRID` answers in Redis 8.10's shape, and its `LINEAR` fusion adds the raw scores ([Hybrid and geo search](hybrid-and-geo-search.md#upgrading-from-12)).
- `PHONETIC` and `NOFREQS` are in effect ([Words that sound alike](#words-that-sound-alike), [Index options](#index-options)).
- `ON_TIMEOUT return-strict` replies with what was found.
- Over RESP3, `FT._LIST` and `FT.TAGVALS` answer a set and `FT.SYNDUMP` a map; a valkey-glide client is answered in valkey-search's shape.
- Create `GEO` and `GEOSHAPE` fields only once every node, replicas first, runs 1.3: a 1.2 node refuses a snapshot, a full sync or an `FT.CREATE` with one.

## Differences from the Redis Query Engine

- Accepted, and doing nothing: `SLOP` and `INORDER`, `SUMMARIZE` (fields come back whole), `INITIAL_CAP`, `BATCH_SIZE`, `SHARD_K_RATIO` on one node.
- Refused: `SVS-VAMANA` vectors, `INT8` and `UINT8` vector types, `SORTBY` on a `GEO` field, and on `FT.HYBRID`, `EXPLAINSCORE`, `WITHCURSOR` and JSON paths in `LOAD` (a path loads nothing).
- `search-timeout` is 0, no limit, where Redis's is 500 ms.
- A few scores differ from Redis's in the last digit (some queries of three words), and fuzzy terms and `TFIDF` of three words or more with a stem can score otherwise.
- In dialect 1, a field modifier applies to the first word after it (Redis: to all the bare words after it); `=>{$weight: ...}` on a clause is accepted and does not weigh it; attributes are refused with a space after `=>`.
- `FT.AGGREGATE` with a `GROUPBY` and no `LIMIT` returns every group (Redis, 10); `COUNT_DISTINCTISH` and `QUANTILE` are exact.
- Without `RETURN`, `FT.SEARCH` gives a hash's fields in the order of their names.
- `FT.SPELLCHECK` scores a suggestion by the documents that hold it.
- A TAG filter reads escapes and quotes as Redis does (from 1.3.1): see [Tag filters](#tag-filters).
- In expressions, a text that is not a number is 0 in arithmetic and on no side of a number in `<` and `>` (Redis refuses both); the text `0` is false as a condition (Redis: true); the escapes of a string are read once (Redis reads `"a\\*"` as `a*`); `"price $5"` finds a document that holds `price $5` (Redis, from dialect 2 on, looks for the word `$5`): see [Expressions](#expressions).
- `GEOSHAPE` differences (spherical edges, size limits, `POINT EMPTY`): see [Hybrid and geo search](hybrid-and-geo-search.md#shapes-geoshape-fields).
- In a cluster, `FT.HYBRID` is refused across masters, and `FT.SPELLCHECK`, `FT.PROFILE` and `FT.SYNDUMP` answer from one node.

## Changes in 1.3.1

- **`SKIPINITIALSCAN` on an index of `TEXT` fields** does not return the documents that were there before it, and `FT.TAGVALS` does not give their tags. The first write to one, whichever fields it names, indexes the whole document, and so does an `FT.ALTER` without `SKIPINITIALSCAN`.
- **A distance is yielded by every `VECTOR_RANGE` clause with a `$YIELD_DISTANCE_AS`**, under a `|` or a `~`, beside another clause and beside a `KNN` clause. Of several clauses with one name, the `KNN` clause's distance is shown, or the first that matched.
- **TAG filters** take an escaped or quoted character as a character of the tag, as Redis does, so `@category:{audio\*}` finds the tag `audio*`: see [Tag filters](#tag-filters). A client that builds a filter from text it was given escapes every character that is not a letter, a digit or `_`, or passes the tag as a parameter.
- **A node that starts from a checkpoint's old log indexes the documents of every index the log creates.** A checkpoint moves the log to `appendonly.aof.prev` and starts a new one; killed before its snapshot is in place, the node replays the old log at its next start, and then the new one. Every index there is after that is filled from the documents, also when nothing was written to the new log: `FT.SEARCH` finds each document once, and `FT.INFO` counts it.
- **Expressions** of `FT.AGGREGATE` and `FT.HYBRID` are read as Redis reads them: see [Expressions](#expressions). `COUNT` and `COUNT_DISTINCT` give numbers to the steps after them, and the NUMERIC fields and scores of `FT.HYBRID` are numbers in its steps. A `$name` in a quoted phrase of a text query is text, not a parameter.
- **A small `M` leaves some documents out of reach** of an unfiltered HNSW search: see [Building HNSW indexes](#building-hnsw-indexes).
- **`FT.AGGREGATE`**: a `LIMIT` just before a `SORTBY` pages the sorted rows, as one after it does; of a `LIMIT` and a `MAX` the last given counts; `MAX 0` is no limit; and a `FILTER` after the sort takes the rows it drops off the total. A `SORTBY ... FILTER ... LIMIT` still pages what the filter left, where Redis pages first.
- **Vectors written while KNN searches keep the server busy do not wait behind them.** While vectors are being written and KNN `FT.SEARCH`es of 0.3 ms or more on average keep the workers busy, the searches and the links of the written vectors run on threads of their own, as many as `--threads`; every search measures a written vector from the moment its write is answered. While searches wait, the links have a third of those threads' time, and a client that writes as fast as it is answered is held to their pace. With 1,536 dimensions and 4 workers, unfiltered or with a filter that lets in a tenth: one writer at 500 writes a second beside 32 searchers completes them where it completed 141 and 20 (Redis 8.12: 318 and 46), with 29 and 30% fewer searches; one writer with no pace makes 567 to 660 writes a second (before: 22 to 285), with 25 to 38% fewer searches. Many writers beside few searchers lose writes and the searches gain: 8 writers beside 8 unfiltered searchers make 555 writes a second for 1,358, and the searches go from 1,540 a second to 3,628. Shorter searches (128 and 384 dimensions unfiltered, a filter that lets in 100 documents) and the links beside them stay on the workers, and with no vector written, or with vectors written only to FLAT indexes in transactions, nothing changes. The writes of a transaction are linked once it has ended, and every search measures them meanwhile. The slow log's time for such a search or write includes what it waited. `FT.AGGREGATE`, `FT.HYBRID`, `VSIM` and searches across a cluster run where they ran in 1.3.0. The figures come from `scripts/perf/knn-writes.sh` on an Azure D8s_v5, the server on 4 vCPUs.
- **In a cluster**, a search counts each document once while slots move, and is not answered from a node that may hold only part of its documents: see [Cluster](cluster.md#changes-in-131).
