---
title: "CF.LOADCHUNK"
description: "Loads a piece that CF.SCANDUMP gave, to restore a Cuckoo filter at key piece by piece."
version: "1.3"
command: "CF.LOADCHUNK"
syntax: "CF.LOADCHUNK key iterator data"
group: "cuckoo-filter"
since: "1.3.0"
arity: 4
flags: ["write"]
acl_categories: ["cuckoo", "slow", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CF.LOADCHUNK key iterator data
```

**Available since:** 1.3.0 · **ACL categories:** `@cuckoo`, `@slow`, `@write`
<!-- generated: end -->
Loads a piece that [`CF.SCANDUMP`](cf.scandump.md) gave, to restore a Cuckoo filter at `key` piece by piece.

## Arguments

`iterator` is the iterator `CF.SCANDUMP` returned together with the piece, and `data` the piece. Pieces are loaded in the order they came. The first, with iterator `1`, is the header, and makes the filter; the others fill its sub-filters.

## Reply

- `OK`.

## Errors

- `Invalid header`, for a header that is not one a filter could have given, and `Couldn't create filter!` for one that describes a filter that cannot be made.
- `ERR item exists`, if the key already holds a filter and the piece is a header.
- `ERR not found`, for a data piece when the filter was not made by its header first.
- `Invalid position`, for an iterator that is `0` or not a number.
- `ERR filter is too large`, for a header that describes more than 1 GiB or 99 sub-filters.
- `WRONGTYPE`, if `key` holds a value of another type.
- `OOM`, if the filter does not fit under `maxmemory` after eviction.

## Examples

```
> CF.LOADCHUNK dst 1 abc
(error) Invalid header
> CF.LOADCHUNK nokey 5 abc
(error) ERR not found
> CF.LOADCHUNK dst 0 abc
(error) Invalid position
```

Copying a whole filter is shown under [`CF.SCANDUMP`](cf.scandump.md).

## Differences from Redis

The header and pieces are Redis's, and a filter dumped by Redis loads here.
