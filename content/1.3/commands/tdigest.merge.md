---
title: "TDIGEST.MERGE"
description: "Writes the sum of the t-digests source ... into the t-digest destination: it holds the sources' values, and its own too unless OVERRIDE is given."
version: "1.3"
command: "TDIGEST.MERGE"
syntax: "TDIGEST.MERGE destination numkeys source [source ...] [COMPRESSION compression] [OVERRIDE]"
group: "t-digest"
since: "1.3.0"
arity: -4
flags: ["movablekeys", "write"]
acl_categories: ["slow", "tdigest", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
TDIGEST.MERGE destination numkeys source [source ...] [COMPRESSION compression] [OVERRIDE]
```

**Available since:** 1.3.0 · **ACL categories:** `@slow`, `@tdigest`, `@write`
<!-- generated: end -->
Writes the sum of the t-digests `source ...` into the t-digest `destination`: it holds the sources' values, and its own too unless `OVERRIDE` is given.

## Arguments

| Argument | Meaning |
|---|---|
| `destination` | The digest to write. It is made if it does not exist. It may be one of the sources. |
| `numkeys` | The number of sources, at least 1. |
| `source` | The digests to read, as many as `numkeys`. |
| `COMPRESSION compression` | The compression of the destination. Without it the destination keeps its own, or, if it was made by this command, takes the largest of the sources'. |
| `OVERRIDE` | Empty the destination first, so that it holds only the sources' values. Without it the destination's own values are kept and the sources' are added. |

A command may read at most 600,010 centroids in all (one full digest of the largest compression, or a thousand of compression 100); a larger one is refused before it starts with `ERR T-Digest: command reached the per-command limit; send fewer values per command`. Replication and the append-only file are not held to it.

The sources are keys: ACL key patterns apply to them. The command needs read permission on its sources and write permission on its destination.

## Reply

- `OK`.

## Errors

- `ERR T-Digest: key does not exist`, for a source that does not exist.
- `ERR T-Digest: numkeys needs to be a positive integer`, `ERR T-Digest: wrong keyword` and the compression errors of [`TDIGEST.CREATE`](tdigest.create.md).
- `WRONGTYPE`, for a key of another type.
- `OOM`, if what the merge allocates does not fit under `maxmemory` after eviction.

## Examples

```
> TDIGEST.CREATE west
OK
> TDIGEST.CREATE east COMPRESSION 200
OK
> TDIGEST.ADD west 1 2 3 4 5
OK
> TDIGEST.ADD east 6 7 8 9 10
OK
> TDIGEST.MERGE all 2 west east
OK
> TDIGEST.QUANTILE all 0 0.5 1
1) "1"
2) "6"
3) "10"
> TDIGEST.INFO all
1) Compression
2) (integer) 200
3) Capacity
4) (integer) 1210
5) Merged nodes
6) (integer) 0
7) Unmerged nodes
8) (integer) 10
9) Merged weight
10) (integer) 0
11) Unmerged weight
12) (integer) 10
13) Observations
14) (integer) 10
15) Total compressions
16) (integer) 0
17) Memory usage
18) (integer) 19440
> TDIGEST.MERGE all 2 west east
OK
> TDIGEST.INFO all
1) Compression
2) (integer) 200
3) Capacity
4) (integer) 1210
5) Merged nodes
6) (integer) 0
7) Unmerged nodes
8) (integer) 20
9) Merged weight
10) (integer) 0
11) Unmerged weight
12) (integer) 20
13) Observations
14) (integer) 20
15) Total compressions
16) (integer) 0
17) Memory usage
18) (integer) 19440
> TDIGEST.MERGE all 2 west east OVERRIDE
OK
> TDIGEST.INFO all
1) Compression
2) (integer) 200
3) Capacity
4) (integer) 1210
5) Merged nodes
6) (integer) 0
7) Unmerged nodes
8) (integer) 10
9) Merged weight
10) (integer) 0
11) Unmerged weight
12) (integer) 10
13) Observations
14) (integer) 10
15) Total compressions
16) (integer) 0
17) Memory usage
18) (integer) 19440
> TDIGEST.MERGE slim 1 east COMPRESSION 50
OK
> TDIGEST.INFO slim
1) Compression
2) (integer) 50
3) Capacity
4) (integer) 310
5) Merged nodes
6) (integer) 0
7) Unmerged nodes
8) (integer) 5
9) Merged weight
10) (integer) 0
11) Unmerged weight
12) (integer) 5
13) Observations
14) (integer) 5
15) Total compressions
16) (integer) 0
17) Memory usage
18) (integer) 5040
```

## Differences from Redis

Redis needs read permission on the destination to write it; KiviDB needs write on the destination and read on the sources.
