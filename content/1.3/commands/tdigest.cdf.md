---
title: "TDIGEST.CDF"
description: "The TDIGEST.CDF command."
version: "1.3"
command: "TDIGEST.CDF"
syntax: "TDIGEST.CDF key value [value ...]"
group: "t-digest"
since: "1.3.0"
arity: -3
flags: ["fast", "readonly"]
acl_categories: ["fast", "read", "tdigest"]
history: []
# generated: end
status: "needs-text"
---

<!-- generated: start -->
## Syntax

```
TDIGEST.CDF key value [value ...]
```

**Available since:** 1.3.0 · **ACL categories:** `@fast`, `@read`, `@tdigest`
<!-- generated: end -->
Gives, for each value, the share of the t-digest's values that are below it, counting half of those equal to it: the cumulative distribution function. It is the inverse of [`TDIGEST.QUANTILE`](tdigest.quantile.md).

## Reply

An array with one element for each value: a number from 0 to 1, as a bulk string in RESP2 (`nan` for an empty digest) and a double in RESP3. A value below the smallest added gives 0 and one above the largest gives 1; the largest value itself gives a little less than 1, as half of its own weight is counted. A query may cost at most 4,000,000 steps (values times centroids); a larger one is refused before it starts with `ERR T-Digest: command reached the per-command limit; send fewer values per command`.

## Errors

- `ERR T-Digest: key does not exist`.
- `ERR T-Digest: error parsing cdf`, for a value that is not a number.
- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

```
> TDIGEST.CREATE latency
OK
> TDIGEST.CDF latency 50
1) "nan"
> TDIGEST.ADD latency 10 20 30 40 50 60 70 80 90 100
OK
> TDIGEST.CDF latency 5 55 100 200
1) "0"
2) "0.5"
3) "0.95"
4) "1"
```
