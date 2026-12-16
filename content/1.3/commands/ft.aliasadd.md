---
title: "FT.ALIASADD"
description: "Creates an alias for an index: a second name, usable wherever the index's name is."
version: "1.3"
command: "FT.ALIASADD"
syntax: "FT.ALIASADD alias index"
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
FT.ALIASADD alias index
```

**Available since:** 1.1.0 · **ACL categories:** `@search`, `@slow`, `@write`
<!-- generated: end -->
Creates an alias for an index: a second name, usable wherever the index's name is. Swapping an alias to a newly built index with [`FT.ALIASUPDATE`](ft.aliasupdate.md) changes what clients search without changing the clients.

## Reply

`OK`.

## Errors

- `ERR Alias already exists`: the alias points at an index already; use [`FT.ALIASUPDATE`](ft.aliasupdate.md) to move it.
- `SEARCH_INDEX_NOT_FOUND Index not found: <index>`: no such index.

## Examples

```
> FT.ALIASADD shop products
OK
> FT.SEARCH shop "@category:{furniture}" LIMIT 0 0
1) (integer) 2
> FT.ALIASADD shop products_v2
(error) ERR Alias already exists
```
