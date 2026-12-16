---
title: "TDIGEST.CREATE"
description: "Makes an empty t-digest at key."
version: "1.3"
command: "TDIGEST.CREATE"
syntax: "TDIGEST.CREATE key [COMPRESSION compression]"
group: "t-digest"
since: "1.3.0"
arity: -2
flags: ["fast", "write"]
acl_categories: ["fast", "tdigest", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
TDIGEST.CREATE key [COMPRESSION compression]
```

**Available since:** 1.3.0 · **ACL categories:** `@fast`, `@tdigest`, `@write`
<!-- generated: end -->
Makes an empty t-digest at `key`. A t-digest summarizes a stream of numbers in bounded memory, so that quantiles (the median, the 99th percentile), ranks and the share of values below a number can be read from it, to a precision that is highest near the ends of the distribution. See [t-digests](../guides/probabilistic.md#t-digests).

## Arguments

| Argument | Meaning |
|---|---|
| `COMPRESSION compression` | The trade between precision and memory: a positive integer, up to 100,000. A digest keeps at most `6 × compression + 10` centroids (summaries of nearby values). Default 100. A compression below 5 sizes the centroids as 5 does. |

## Reply

- `OK`.

## Errors

- `ERR T-Digest: key already exists`, if `key` holds a t-digest.
- `WRONGTYPE`, if `key` holds a value of another type.
- `ERR T-Digest: compression parameter needs to be a positive integer` and `ERR T-Digest: error parsing compression parameter`.
- `ERR T-Digest: compression parameter is too large (at most 100000)`. Redis takes larger values.
- `OOM`, if the digest does not fit under `maxmemory` after eviction.

## Examples

```
> TDIGEST.CREATE latency
OK
> TDIGEST.CREATE latency
(error) ERR T-Digest: key already exists
> TDIGEST.CREATE precise COMPRESSION 500
OK
> TDIGEST.INFO precise
1) Compression
2) (integer) 500
3) Capacity
4) (integer) 3010
5) Merged nodes
6) (integer) 0
7) Unmerged nodes
8) (integer) 0
9) Merged weight
10) (integer) 0
11) Unmerged weight
12) (integer) 0
13) Observations
14) (integer) 0
15) Total compressions
16) (integer) 0
17) Memory usage
18) (integer) 48240
> TDIGEST.CREATE bad COMPRESSION 0
(error) ERR T-Digest: compression parameter needs to be a positive integer
> TDIGEST.CREATE bad COMPRESSION 100001
(error) ERR T-Digest: compression parameter is too large (at most 100000)
```
