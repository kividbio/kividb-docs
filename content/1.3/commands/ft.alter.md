---
title: "FT.ALTER"
description: "Adds fields to an index."
version: "1.3"
command: "FT.ALTER"
syntax: "FT.ALTER index [SKIPINITIALSCAN] SCHEMA ADD field type [options ...]"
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
FT.ALTER index [SKIPINITIALSCAN] SCHEMA ADD field type [options ...]
```

**Available since:** 1.1.0 · **ACL categories:** `@search`, `@slow`, `@write`
<!-- generated: end -->
Adds fields to an index. TEXT, TAG, NUMERIC, GEO and GEOSHAPE fields take effect at once, for the keys already there and those written later. A VECTOR field gets an index of its own, filled from the existing keys unless `SKIPINITIALSCAN` is given.

A `GEO` or `GEOSHAPE` field is known from 1.3.0 on: add one only once every node runs 1.3 (see [Mixed versions](../guides/hybrid-and-geo-search.md#mixed-versions)).

## Reply

`OK`.

## Errors

- `Duplicate field in schema - <field>`: the index has a field of that name.
- `SEARCH_INDEX_NOT_FOUND Index not found: <index>`: no such index.

## Examples

```
> FT.ALTER products SCHEMA ADD stock NUMERIC
OK
> HSET product:1 stock 5
(integer) 1
> FT.SEARCH products "@stock:[1 10]" NOCONTENT
1) (integer) 1
2) "product:1"
> FT.ALTER products SCHEMA ADD stock NUMERIC
(error) Duplicate field in schema - stock
```
