---
title: "FT.INFO"
description: "Returns an index's definition and state: its key type, prefixes and FILTER, its options (NOFREQS), its fields with their options, how many documents and terms it holds, what failed to index, and whet…"
version: "1.3"
command: "FT.INFO"
syntax: "FT.INFO index"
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
FT.INFO index
```

**Available since:** 1.1.0 · **ACL categories:** `@read`, `@search`, `@slow`
<!-- generated: end -->
Returns an index's definition and state: its key type, prefixes and `FILTER`, its options (`NOFREQS`), its fields with their options, how many documents and terms it holds, what failed to index, and whether it is still indexing. `num_docs` is kept as documents are written, so the command answers at once on a large database.

What the index holds, in bytes:

| Field | |
|---|---|
| `text_terms_bytes` | The words and stems of the TEXT fields, each kept once. |
| `text_postings_bytes` | For each word, the documents that hold it. |
| `text_docs_bytes` | For each document, its words in order. |
| `doc_ids`, `max_doc_id` | The documents numbered, and the highest number given. |
| `tag_values` | The distinct values of the TAG fields. |
| `postings_ids_bytes`, `postings_tag_bytes`, `postings_numeric_bytes` | The documents' numbers and key order, the documents of each tag, and the NUMERIC values in order. |
| `postings_shape_bytes`, `geoshapes_sz_mb` | The parsed shapes of the GEOSHAPE fields, in bytes and in MiB. |

What could not be indexed:

| Field | |
|---|---|
| `hash_indexing_failures` | Writes whose document, or a field of it, could not be indexed. |
| `Index Errors` | The count again, the last error and the key it was for, and `background indexing status`. |
| `refused_docs`, `refused_docs_bytes` | Documents left out of the index, such as those whose GEO field holds no point, and their size. |

An index with vector fields also reports, for its HNSW fields, how many vectors each holds (`hnsw_live_count`), how many are tombstones awaiting compaction, whether a compaction is running, and the vectors waiting to be linked into the graph (`hnsw_backlog`, `hnsw_backlog_bytes`); `hnsw_index_threads` and `hnsw_index_threads_active` are the helper threads [`search-index-threads`](../reference/configuration.md#search-index-threads) started and those at work. `flat_int8_indexes` counts the FLAT fields that keep an 8-bit copy for [`search-flat-int8`](../reference/configuration.md#search-flat-int8). A GEOSHAPE field shows its `coord_system`.

Over RESP3 the reply is a map. A client answered in valkey-search's shape (see [`search-resp3-reply`](../reference/configuration.md#search-resp3-reply)) gets the RESP2 layout, with a vector field's details in an `index` list, and a name that is not an index is `Index with name '<index>' not found in database 0`, over RESP2 too.

## Errors

- `SEARCH_INDEX_NOT_FOUND Index not found: <index>`: no such index.

## Examples

```
> FT.INFO products
 1) "index_name"
 2) "products"
 3) "index_options"
 4) (empty array)
 5) "index_definition"
 6) 1) "key_type"
    2) "HASH"
    3) "prefixes"
    4) 1) "product:"
    5) "default_score"
    6) "1"
 7) "attributes"
 8) 1) 1) "identifier"
       2) "name"
       3) "attribute"
       4) "name"
       5) "type"
       6) "TEXT"
       7) "WEIGHT"
       8) "1"
...
 9) "num_docs"
10) (integer) 4
11) "max_doc_id"
12) (integer) 4
...
37) "hash_indexing_failures"
38) (integer) 0
39) "Index Errors"
40) 1) "indexing failures"
    2) (integer) 0
    3) "last indexing error"
    4) "N/A"
    5) "last indexing error key"
    6) "N/A"
    7) "background indexing status"
    8) "OK"
...
49) "hnsw_live_count"
50) "4"
...
57) "hnsw_backlog"
58) "0"
59) "hnsw_backlog_bytes"
60) "0"
...
63) "hnsw_index_threads"
64) "0"
65) "hnsw_index_threads_active"
66) "0"
```

The [Hybrid and geo search](../guides/hybrid-and-geo-search.md) guide shows `FT.INFO` of indexes with failures.
