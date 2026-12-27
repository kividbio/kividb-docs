---
title: "FT.EXPLAIN"
description: "Returns how a query is understood, as Redis writes a query plan, a clause to a line:"
version: "1.3"
command: "FT.EXPLAIN"
syntax: "FT.EXPLAIN index query [PARAMS …] [VERBATIM] [LANGUAGE lang] [DIALECT n]"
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
FT.EXPLAIN index query [PARAMS …] [VERBATIM] [LANGUAGE lang] [DIALECT n]
```

**Available since:** 1.1.0 · **ACL categories:** `@read`, `@search`, `@slow`
<!-- generated: end -->
Returns how a query is understood, as Redis writes a query plan, a clause to a line:

| Clause | Written |
|---|---|
| words, a field's words | the word, with the forms it is looked for as: `+stem(expanded)` and `stem(expanded)` |
| AND, OR | `INTERSECT { ... }`, `UNION { ... }` |
| `-`, `~` | `NOT{ ... }`, `OPTIONAL{ ... }` |
| tags | `TAG:@field { ... }` |
| numeric range | `NUMERIC {lo <= @field <= hi}` |
| place | `GEO field:{lon,lat --> radius unit}` |
| shape | `GEOSHAPE{predicate wkt}`, the predicate being 1 for `CONTAINS`, 2 `WITHIN`, 3 `DISJOINT`, 4 `INTERSECTS` |
| a `PHONETIC` field's word | also `<CODE(expanded)`, its Double Metaphone code |
| vectors | `VECTOR { ... }` |
| nothing to look for (only stopwords, say) | `<empty>` |

A query that does not parse is an error. Words are shown without their stems when `VERBATIM` is given or the field is `NOSTEM`; `LANGUAGE` stems them in another language. A word shorter than [`search-min-stem-len`](../reference/configuration.md#search-min-stem-len) is still shown, and looked for, with its stems, as in Redis: that length decides which words of a document are indexed with a stem, not what a query looks for.

The query is read in the default dialect, 1 unless [`search-default-dialect`](../reference/configuration.md#search-default-dialect) says otherwise, or in the one `DIALECT` names: the plan shows how they differ. In dialect 1, `-` and `~` take the rest of the query, up to a `)`, as their operand; from dialect 2, only the clause after them. Until 1.2.2, every query was read in dialect 2.

The reply is one string, its lines ending in a newline; [`FT.EXPLAINCLI`](ft.explaincli.md) returns the lines as an array. redis-cli prints the string with its newlines as `\n`; the examples show the lines.

The query is read as `FT.SEARCH` reads it, TAG clauses included: see [Tag filters](../guides/search.md#tag-filters).

## Examples

```
> FT.EXPLAIN products "@category:{furniture} @price:[0 100]"
INTERSECT {
  TAG:@category {
    furniture
  }
  NUMERIC {0.000000 <= @price <= 100.000000}
}
> FT.EXPLAIN products cables
UNION {
  cables
  +cabl(expanded)
  cabl(expanded)
}
> FT.EXPLAIN products cables VERBATIM
cables
> FT.EXPLAIN products "-lamp desk"
NOT{
  INTERSECT {
    UNION {
      lamp
      +lamp(expanded)
    }
    UNION {
      desk
      +desk(expanded)
    }
  }
}
> FT.EXPLAIN products "-lamp desk" DIALECT 2
INTERSECT {
  NOT{
    UNION {
      lamp
      +lamp(expanded)
    }
  }
  UNION {
    desk
    +desk(expanded)
  }
}
> FT.EXPLAIN products the
<empty>
> FT.EXPLAIN places "@loc:[2.35 48.85 10 km]"
GEO loc:{2.350000,48.850000 --> 10.000000 km}
> FT.EXPLAIN places "@area:[WITHIN $s]" PARAMS 2 s "POINT(1 1)" DIALECT 2
GEOSHAPE{2 POINT(1 1)}
> FT.EXPLAIN people smith
UNION {
  smith
  <SM0(expanded)
  +smith(expanded)
}
```
