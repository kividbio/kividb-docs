---
title: "FT.CONFIG SET"
description: "Sets a setting."
version: "1.3"
command: "FT.CONFIG SET"
syntax: "FT.CONFIG SET option value"
group: "vector-search"
since: "1.1.0"
history: []
container: "FT.CONFIG"
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
FT.CONFIG SET option value
```

**Available since:** 1.1.0
<!-- generated: end -->
Sets a setting. An unknown name, or a value of another kind than the setting takes, is an error.

These are acted on; the others are kept and reported:

| Setting | |
|---|---|
| `CURSOR_MAX_IDLE` | The longest a cursor may sit unread, in milliseconds. |
| `MAXSEARCHRESULTS` | The largest `LIMIT` an `FT.SEARCH` may ask for. |
| `TIMEOUT` | The time limit of a query that names none, in milliseconds; `0`, the default, is none. One value with [`search-timeout`](../reference/configuration.md#search-timeout). |
| `ON_TIMEOUT` | What a query that runs out of time replies: `return` (the default) what it found, with a warning, or `fail` an error. `return-strict` and `return_strict` are taken, kept and reported as they were written (`FT.CONFIG GET` shows `return-strict`), and act as `return`. One value with [`search-on-timeout`](../reference/configuration.md#search-on-timeout). |
| `DEFAULT_DIALECT` | The dialect of a query that names none, 1 to 4: 1 by default. One value with [`search-default-dialect`](../reference/configuration.md#search-default-dialect). |
| `DEFAULT_SCORER` | The scorer of a query that names none: `BM25STD` by default. |
| `MINSTEMLEN` | The shortest word that is stemmed, in bytes: 4 by default, at least 2. One value with [`search-min-stem-len`](../reference/configuration.md#search-min-stem-len). |
| `BM25STD_TANH_FACTOR` | The factor of the `BM25STD.TANH` scorer. |

Settings changed here are not kept across a restart; those that are also server settings can be given in the configuration file, by those names.

## Errors

- `Invalid option`: no setting of that name.
- `Bad arguments for <name>: Could not convert argument to expected type`: a value of another kind than the setting takes, or out of range.
- `Minimum stem length cannot be lower than 2`: `MINSTEMLEN` below 2.

## Examples

```
> FT.CONFIG SET MAXSEARCHRESULTS 1000
OK
> FT.CONFIG SET DEFAULT_DIALECT 2
OK
> CONFIG GET search-default-dialect
1) "search-default-dialect"
2) "2"
> FT.CONFIG SET DEFAULT_DIALECT 5
(error) Bad arguments for DEFAULT_DIALECT: Could not convert argument to expected type
> FT.CONFIG SET NOPE 1
(error) Invalid option
> FT.CONFIG SET MINSTEMLEN 1
(error) Minimum stem length cannot be lower than 2
```
