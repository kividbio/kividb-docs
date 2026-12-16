---
title: "TDIGEST.QUANTILE"
description: "Gives the values below which given shares of the t-digest's values lie."
version: "1.3"
command: "TDIGEST.QUANTILE"
syntax: "TDIGEST.QUANTILE key quantile [quantile ...]"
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
TDIGEST.QUANTILE key quantile [quantile ...]
```

**Available since:** 1.3.0 · **ACL categories:** `@fast`, `@read`, `@tdigest`
<!-- generated: end -->
Gives the values below which given shares of the t-digest's values lie.

## Arguments

Each `quantile` is a number from 0 to 1: 0.5 asks for the median, 0.99 for the 99th percentile. 0 gives the smallest value added and 1 the largest, exactly.

## Reply

An array with one element for each quantile: the estimated value, as a bulk string in RESP2 (`nan` for an empty digest) and a double in RESP3.

A query may cost at most 4,000,000 steps (values times centroids: some 11,000 quantiles of a digest of compression 100); a larger one is refused before it starts with `ERR T-Digest: command reached the per-command limit; send fewer values per command`. A query never changes the digest.

## Errors

- `ERR T-Digest: key does not exist`.
- `ERR T-Digest: quantile should be in [0,1]` and `ERR T-Digest: error parsing quantile`.
- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

```
> TDIGEST.CREATE latency
OK
> TDIGEST.QUANTILE latency 0.5
1) "nan"
> TDIGEST.ADD latency 10 20 30 40 50 60 70 80 90 100
OK
> TDIGEST.QUANTILE latency 0 0.5 0.9 0.99 1
1) "10"
2) "60"
3) "100"
4) "100"
5) "100"
> TDIGEST.QUANTILE latency 1.5
(error) ERR T-Digest: quantile should be in [0,1]
```
