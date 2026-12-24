---
title: "FT.AGGREGATE"
description: "Runs a query and transforms its results: groups them, reduces each group, computes new fields, filters and sorts."
version: "1.3"
command: "FT.AGGREGATE"
syntax: "FT.AGGREGATE index query [LOAD n @field … | LOAD *] [ADDSCORES] [GROUPBY n @prop ... REDUCE fn n arg ... [AS name] …] [APPLY expr AS name] [FILTER expr] [SORTBY n @prop [ASC|DESC] … [MAX n]] [LIMIT offset count] [TIMEOUT ms] [WITHCURSOR [COUNT n] [MAXIDLE ms]] [PARAMS …]"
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
FT.AGGREGATE index query [LOAD n @field … | LOAD *] [ADDSCORES] [GROUPBY n @prop ... REDUCE fn n arg ... [AS name] …] [APPLY expr AS name] [FILTER expr] [SORTBY n @prop [ASC|DESC] … [MAX n]] [LIMIT offset count] [TIMEOUT ms] [WITHCURSOR [COUNT n] [MAXIDLE ms]] [PARAMS …]
```

**Available since:** 1.1.0 · **ACL categories:** `@read`, `@search`, `@slow`
<!-- generated: end -->
Runs a query and transforms its results: groups them, reduces each group, computes new fields, filters and sorts.

## Steps

They run in the order given.

| Step | Effect |
|---|---|
| `LOAD n @field ...`, `LOAD *` | Bring document fields into the rows. |
| `GROUPBY n @prop ... REDUCE fn n arg ... [AS name]` | One row per group, with reducers' values. |
| `APPLY expr AS name` | A new field from an expression, such as `@price * 2`. |
| `FILTER expr` | Keep the rows for which `expr` holds. |
| `SORTBY n @prop [ASC \| DESC] ... [MAX n]` | Sort. |
| `LIMIT offset count` | A page of rows. |
| `ADDSCORES` | Start each row with its score, `__score`, which the steps can use as `@__score`. `SCORER name` picks how it is scored. |
| `VERBATIM`, `LANGUAGE lang`, `INFIELDS n field ...` | As for [`FT.SEARCH`](ft.search.md). |
| `DIALECT n` | How the query is read: see [Query dialect](../guides/search.md#query-dialect). Without it, [`search-default-dialect`](../reference/configuration.md#search-default-dialect), 1 by default. |
| `TIMEOUT ms` | Cut the aggregation short after this long, as for [`FT.SEARCH`](ft.search.md); every `FT.CURSOR READ` page of one cut short carries the warning. |
| `WITHCURSOR [COUNT n] [MAXIDLE ms]` | Return the first `n` rows and a cursor for [`FT.CURSOR READ`](ft.cursor-read.md). |

The reducers are `COUNT`, `COUNT_DISTINCT`, `COUNT_DISTINCTISH`, `SUM`, `AVG`, `MIN`, `MAX`, `STDDEV`, `QUANTILE`, `TOLIST` (the distinct values), `FIRST_VALUE [BY @prop [ASC \| DESC]]`, `RANDOM_SAMPLE`, and `COLLECT` (Redis 8.8: the group's documents, with `FIELDS * | n @field ...`, and `SORTBY`, `LIMIT` and `DISTINCT` inside the group). `QUANTILE q` is the value at rank ceil(q·n) of the group's n values; `AVG` and `SUM` count only the values that are numbers.

Since 1.3.1, a `LIMIT` just before or just after `SORTBY`, and `SORTBY`'s `MAX`, page the sorted rows, the last one given counting (`MAX 0` is no limit). A `FILTER` after the sort takes the rows it drops off the total. Any other step runs where it is written, so `SORTBY ... FILTER ... LIMIT` pages what the filter left: Redis pages first, and filters the page. Each chunk of a `WITHCURSOR` reply reports its own rows.

## Rows and numbers

Computed values are written as Redis 8.10 writes them: an integer when the number is one (`"4"`, `"30.5"`), else with 12 significant digits; `nan`, `inf` or `-inf` when there is no number, such as a division by zero or a sum over a field no document has. A group's columns come in the order the `GROUPBY` and its `REDUCE`s name them.

Without `SORTBY`, rows come in the order of the documents' numbers in the index: the order they were last written in, not of their keys. Groups whose reducers are all `COUNT`, `COUNT_DISTINCT`, `MIN` or `MAX` are read as the documents stream past, and come in no fixed order; sort them if the order matters.

The total, the reply's first element, is the number of groups for a grouped aggregation, and for a `SORTBY` without `GROUPBY` the number of rows that reached the sort. A KNN clause in the query (`*=>[KNN 10 @v $q AS d]`) keeps the nearest `k` of the documents the filter leaves, and puts the distance first in each row under its `AS` name.

With `ADDSCORES`, every row starts with `__score`, whatever the command loads, sorts by or computes, as in Redis 8.10. A `GROUPBY`'s rows have none: a group has no score of its own.

Until 1.2.2, numbers were written with six decimals (`"30.500000"`) and a group's columns came sorted by name.

`FILTER` and `APPLY` take an expression, read whole or refused with an error, and one argument each: see [Expressions](../guides/search.md#expressions). A word that is no clause or option of `FT.AGGREGATE` is an error (`Unknown argument`).

A TAG clause in the query reads escaped and quoted characters as `FT.SEARCH` does: see [Tag filters](../guides/search.md#tag-filters). Since 1.3.1 an escaped or quoted character is a character of the tag.

## Errors

- `SEARCH_INDEX_NOT_FOUND Index not found: <index>`: no such index.

## Examples

```
> FT.AGGREGATE products * GROUPBY 1 @category REDUCE COUNT 0 AS n REDUCE AVG 1 @price AS avg_price
1) (integer) 2
2) 1) "category"
   2) "electronics"
   3) "n"
   4) "2"
   5) "avg_price"
   6) "30.5"
3) 1) "category"
   2) "furniture"
   3) "n"
   4) "2"
   5) "avg_price"
   6) "142.5"
> FT.AGGREGATE products * LOAD 2 @name @price APPLY "@price * 2" AS double FILTER "@double > 50" SORTBY 2 @double ASC
1) (integer) 3
2) 1) "name"
   2) "Desk lamp with USB port"
   3) "price"
   4) "35"
   5) "double"
   6) "70"
...
> FT.AGGREGATE products usb ADDSCORES LOAD 1 @name
1) (integer) 2
2) 1) "__score"
   2) "0.568023189094"
   3) "name"
   4) "USB-C cable, 2 m"
3) 1) "__score"
   2) "0.633354930771"
   3) "name"
   4) "Desk lamp with USB port"
> FT.AGGREGATE products * GROUPBY 0 REDUCE QUANTILE 2 @price 0.5 AS median REDUCE STDDEV 1 @price AS sd REDUCE SUM 1 @nope AS s
1) (integer) 1
2) 1) "median"
   2) "35"
   3) "sd"
   4) "110.062103681"
   5) "s"
   6) "nan"
> FT.AGGREGATE products * LOAD 1 @price APPLY "@price / 3" AS third APPLY "@price / 0" AS x SORTBY 2 @price ASC LIMIT 0 1
1) (integer) 4
2) 1) "price"
   2) "12"
   3) "third"
   4) "4"
   5) "x"
   6) "inf"
> FT.AGGREGATE products "*=>[KNN 2 @embedding $q AS d]" PARAMS 2 q <3 floats> LOAD 1 @name SORTBY 2 @d ASC DIALECT 2
1) (integer) 2
2) 1) "d"
   2) "0.00225132703781"
   3) "name"
   4) "USB-C cable, 2 m"
3) 1) "d"
   2) "0.00945830345154"
   3) "name"
   4) "Wireless keyboard"
> FT.AGGREGATE nope *
(error) SEARCH_INDEX_NOT_FOUND Index not found: nope
```

(`<3 floats>` stands for the 12 bytes of a query vector, sent as a binary value.)
