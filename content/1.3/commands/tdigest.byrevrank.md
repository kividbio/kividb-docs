---
title: "TDIGEST.BYREVRANK"
description: "Gives, for each rank, the value at that rank counting from the largest: rank 0 is the largest value added."
version: "1.3"
command: "TDIGEST.BYREVRANK"
syntax: "TDIGEST.BYREVRANK key rank [rank ...]"
group: "t-digest"
since: "1.3.0"
arity: -3
flags: ["fast", "readonly"]
acl_categories: ["fast", "read", "tdigest"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
TDIGEST.BYREVRANK key rank [rank ...]
```

**Available since:** 1.3.0 · **ACL categories:** `@fast`, `@read`, `@tdigest`
<!-- generated: end -->
Gives, for each rank, the value at that rank counting from the largest: rank 0 is the largest value added. It is the inverse of [`TDIGEST.REVRANK`](tdigest.revrank.md).

## Reply

An array with one element for each rank: the estimated value, as a bulk string in RESP2 and a double in RESP3. `-inf` for a rank past the last, and `nan` for an empty digest. The per-command limit is that of [`TDIGEST.QUANTILE`](tdigest.quantile.md).

## Errors

- `ERR T-Digest: key does not exist`.
- `ERR T-Digest: rank needs to be non negative` and `ERR T-Digest: error parsing rank`.
- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

```
> TDIGEST.CREATE latency
OK
> TDIGEST.ADD latency 10 20 30 40 50 60 70 80 90 100
OK
> TDIGEST.BYREVRANK latency 0 4 9 10
1) "100"
2) "60"
3) "10"
4) "-inf"
```
