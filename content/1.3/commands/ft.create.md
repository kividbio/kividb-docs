---
title: "FT.CREATE"
description: "Creates a search index over the hashes, or JSON documents, whose keys start with the given prefixes."
version: "1.3"
command: "FT.CREATE"
syntax: "FT.CREATE index ON HASH|JSON PREFIX n prefix [...] [LANGUAGE lang] [LANGUAGE_FIELD field] [STOPWORDS n word …] [NOFREQS] [FILTER expr] SCHEMA field [AS name] type [options ...]"
group: "vector-search"
since: "1.1.0"
arity: -1
flags: ["write"]
acl_categories: ["search", "slow", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
FT.CREATE index ON HASH|JSON PREFIX n prefix [...] [LANGUAGE lang] [LANGUAGE_FIELD field] [STOPWORDS n word …] [NOFREQS] [FILTER expr] SCHEMA field [AS name] type [options ...]
```

**Available since:** 1.1.0 · **ACL categories:** `@search`, `@slow`, `@write`
<!-- generated: end -->
Creates a search index over the hashes, or JSON documents, whose keys start with the given prefixes. Existing keys are indexed before the command replies, and keys written later as they are written. With `SKIPINITIALSCAN` the existing keys are not indexed (since 1.3.1 for an index of `TEXT` fields as well): `FT.INFO` counts only the documents written since (`num_docs` is `0` at first) and a word query finds only those, but `FT.SEARCH index *` still lists every key under the prefixes, those that were there before the index too. The index is of the database it is created in.

## Options

| Option | Effect |
|---|---|
| `ON HASH \| JSON` | Index hashes, by field name, or JSON documents, by JSONPath. Hashes with field expiry are indexed too; a field past its deadline is left out. |
| `PREFIX n prefix ...` | The key prefixes to index. |
| `FILTER expr` | Index only the documents for which the expression holds, as an [`FT.AGGREGATE`](ft.aggregate.md) `FILTER` reads it ([Expressions](../guides/search.md#expressions); an index made by an earlier release keeps the meaning its `FILTER` had there), such as `@price < 100`; a document that stops matching leaves the index when written. A filter that does not parse is `Invalid filter expression`. |
| `LANGUAGE lang` | The language TEXT fields are stemmed in: English by default. See [How words match](../guides/search.md#how-words-match). |
| `LANGUAGE_FIELD field` | A document field that names the document's own language. |
| `NOFREQS` | Keep no word counts: every word scores as if it were in its document once. Saves memory where counts do not matter. |
| `SKIPINITIALSCAN` | Do not index the keys that are already there; see above. |
| `STOPWORDS n word ...` | Words left out of TEXT fields. |
| `SCHEMA field [AS name] type [options] ...` | The fields. `AS` gives a JSONPath, or a hash field, the name queries use. `SORTABLE` lets `SORTBY` use a field. |

The field types:

| Type | Holds | Options |
|---|---|---|
| `TEXT` | Words. | `WEIGHT n`; `NOSTEM`, which indexes its words as written; `PHONETIC dm:en` (or `dm:fr`, `dm:pt`, `dm:es`), which also indexes each word's Double Metaphone code, so that a query word finds words that sound like it. Another `dm:` code, such as `dm:de`, is accepted and works as `dm:en`. |
| `TAG` | Exact values, such as categories. | `SEPARATOR c` (`,` by default), `CASESENSITIVE`. |
| `NUMERIC` | Numbers. | |
| `GEO` | A point, `"lon,lat"`; on JSON, also an array of them. | |
| `GEOSHAPE` | A WKT `POINT` or `POLYGON`. | `FLAT`, or `SPHERICAL` (the default). |
| `VECTOR` | Embeddings. | `FLAT` or `HNSW`, then `TYPE`, `DIM`, `DISTANCE_METRIC` and the algorithm's options. |

See [Search queries](../reference/search-queries.md) for what each field type matches and its VECTOR options, and [Hybrid and geo search](../guides/hybrid-and-geo-search.md) for `GEO` and `GEOSHAPE`. A document whose `GEO` field holds no point is left out of the index; one whose `GEOSHAPE` field holds no shape is indexed without it. Both are counted in [`FT.INFO`](ft.info.md)'s `hash_indexing_failures`.

`FILTER`, `NOFREQS`, `PHONETIC` and the `GEO` and `GEOSHAPE` types act from 1.3.0 on; until 1.2.2 they were refused or changed nothing. An index made under 1.2 and loaded from its snapshot keeps counting words, `NOFREQS` or not. Create a `GEO` or `GEOSHAPE` field only once every node runs 1.3: see [Mixed versions](../guides/hybrid-and-geo-search.md#mixed-versions).

## Reply

`OK`.

## Errors

- `Index already exists`.
- `Invalid filter expression`: `FILTER` does not parse.
- `Invalid language`: a `LANGUAGE` Redis does not know.

A document that `SKIPINITIALSCAN` left out is in the index from its next write on, whichever of its fields the write names, and with all its fields. An [`FT.ALTER`](ft.alter.md) without `SKIPINITIALSCAN` indexes every document. After a restart, or on a replica that has synced in full, every document is in the index.

## Examples

```
> FT.CREATE products ON HASH PREFIX 1 product: SCHEMA name TEXT category TAG price NUMERIC SORTABLE embedding VECTOR HNSW 6 TYPE FLOAT32 DIM 3 DISTANCE_METRIC COSINE
OK
> FT.CREATE books ON JSON PREFIX 1 book: SCHEMA $.title AS title TEXT $.year AS year NUMERIC $.tags[*] AS tags TAG
OK
> FT.CREATE cheap ON HASH PREFIX 1 product: FILTER "@price < 100" SCHEMA name TEXT price NUMERIC
OK
> FT.SEARCH cheap * NOCONTENT
1) (integer) 3
2) "product:2"
3) "product:4"
4) "product:1"
> FT.CREATE notes ON HASH PREFIX 1 note: NOFREQS SCHEMA body TEXT
OK
> FT.CREATE places ON HASH PREFIX 1 place: SCHEMA name TEXT loc GEO area GEOSHAPE FLAT
OK
> FT.CREATE people ON HASH PREFIX 1 person: SCHEMA name TEXT PHONETIC dm:en
OK
> FT.CREATE bad ON HASH PREFIX 1 x: FILTER "@price <" SCHEMA a TEXT
(error) Invalid filter expression
> FT.CREATE products ON HASH PREFIX 1 product: SCHEMA name TEXT
(error) Index already exists
```

`FT.INFO` shows the filter under `index_definition` and `NOFREQS` under `index_options`:

```
> FT.INFO cheap
1) "index_name"
2) "cheap"
3) "index_options"
4) (empty array)
5) "index_definition"
6) 1) "key_type"
   2) "HASH"
   3) "prefixes"
   4) 1) "product:"
   5) "filter"
   6) "@price < 100"
   7) "default_score"
   8) "1"
...
> FT.INFO notes
1) "index_name"
2) "notes"
3) "index_options"
4) 1) "NOFREQS"
...
```
