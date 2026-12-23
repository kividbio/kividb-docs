---
title: "FT.PROFILE"
description: "Runs a query, SEARCH, AGGREGATE or HYBRID, and returns its result with a profile: total, parsing and lock-wait times, warnings, and the tree of iterators and result processors the query used."
version: "1.3"
command: "FT.PROFILE"
syntax: "FT.PROFILE index SEARCH|AGGREGATE|HYBRID [LIMITED] QUERY query …"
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
FT.PROFILE index SEARCH|AGGREGATE|HYBRID [LIMITED] QUERY query …
```

**Available since:** 1.1.0 · **ACL categories:** `@read`, `@search`, `@slow`
<!-- generated: end -->
Runs a query, `SEARCH`, `AGGREGATE` or `HYBRID`, and returns its result with a profile: total, parsing and lock-wait times, warnings, and the tree of iterators and result processors the query used. Use it to see why a query is slow: which clause reads how many documents, and which step of the pipeline handles them.

- After `QUERY` comes what [`FT.SEARCH`](ft.search.md), [`FT.AGGREGATE`](ft.aggregate.md) or [`FT.HYBRID`](ft.hybrid.md) takes after the index name: `FT.PROFILE products HYBRID QUERY SEARCH usb VSIM @embedding $q PARAMS 2 q ...`. Without `QUERY` it is the error `The QUERY keyword is expected`.
- Times are in milliseconds, of the query as a whole, not of each iterator.

The query is read as `FT.SEARCH` and `FT.AGGREGATE` read it, TAG clauses included: see [Tag filters](../guides/search.md#tag-filters).

## Reply

An array of the command's own reply and the profile, which is Redis 8's: `Shards`, with one profile for the node, and `Coordinator`. Under RESP3 it is a map of `Results` and `Profile`. A client answered in valkey-search's shape (see [`search-resp3-reply`](../reference/configuration.md#search-resp3-reply)) gets the reply, then `parse.time`, `total.time` and `all.count`. The profile of an `FT.HYBRID` lists no iterators.

## Examples

```
> FT.PROFILE products SEARCH QUERY "@category:{furniture}" NOCONTENT
1) 1) (integer) 2
   2) "product:3"
   3) "product:4"
2) 1) "Shards"
   2) 1) 1) "Total profile time"
         2) "0.018"
         3) "Parsing time"
         4) "0.006"
         5) "Pipeline creation time"
         6) "0"
         7) "Total GIL time"
         8) "0.011"
         9) "Warning"
         10) "None"
         11) "Iterators profile"
         12) 1) "Type"
             2) "TAG"
             3) "Term"
             4) "furniture"
             5) "Time"
             6) "0"
             7) "Number of reading operations"
             8) (integer) 2
         13) "Result processors profile"
         14) 1) 1) "Type"
                2) "Index"
                3) "Time"
                4) "0"
                5) "Results processed"
                6) (integer) 2
             2) 1) "Type"
                2) "Sorter"
                3) "Time"
                4) "0"
                5) "Results processed"
                6) (integer) 2
             3) 1) "Type"
                2) "Loader"
                3) "Time"
                4) "0"
                5) "Results processed"
                6) (integer) 2
   3) "Coordinator"
   4) (empty array)
```
