---
title: "BF.LOADCHUNK"
description: "Loads a piece that BF.SCANDUMP gave, to restore a Bloom filter at key piece by piece."
version: "1.3"
command: "BF.LOADCHUNK"
syntax: "BF.LOADCHUNK key iterator data"
group: "bloom-filter"
since: "1.3.0"
arity: 4
flags: ["write"]
acl_categories: ["bloom", "slow", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
BF.LOADCHUNK key iterator data
```

**Available since:** 1.3.0 · **ACL categories:** `@bloom`, `@slow`, `@write`
<!-- generated: end -->
Loads a piece that [`BF.SCANDUMP`](bf.scandump.md) gave, to restore a Bloom filter at `key` piece by piece.

## Arguments

`iterator` is the iterator `BF.SCANDUMP` returned together with the piece, and `data` the piece. Pieces are loaded in the order they came. The first one, with iterator `1`, is the header, and makes the filter; the others fill its layers.

## Reply

- `OK`.

## Errors

- `ERR received bad data`: the header or piece is not one a filter could have given, or a header named a key that already holds a filter. A header describing a layer Redis could not have made (no capacity, a number of hashes that does not follow from its bits per item, unknown flags) is refused.
- `ERR not found`, for a piece with no filter made by its header first.
- `ERR invalid offset - no link found` and `ERR invalid chunk - Too big for current filter`, for a piece that does not fit where it says.
- `ERR filter is too large`, for a header that describes more than 2,048 layers or 600,000 hashes, or a layer over 4 GiB. A header is not held to `bloom-max-filter-bytes`: a filter Redis made loads.
- `WRONGTYPE`, for a key of another type.
- `OOM`, if the filter does not fit under `maxmemory` after eviction.

## Examples

```
> BF.LOADCHUNK dst 1 abc
(error) ERR received bad data
> BF.LOADCHUNK dst 73 abc
(error) ERR not found
> BF.RESERVE src 0.01 50
OK
> BF.LOADCHUNK src 1 abc
(error) ERR received bad data
```

Copying a whole filter is shown under [`BF.SCANDUMP`](bf.scandump.md).

## Differences from Redis

The header and pieces are Redis's. A filter written by RedisBloom before 2.0 (32-bit hashes) is not loaded.
