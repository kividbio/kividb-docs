---
title: "TDIGEST.TRIMMED_MEAN"
description: "Gives the mean of the t-digest's values between two quantiles, which leaves out the extremes that spoil a plain mean: TDIGEST.TRIMMED_MEAN key 0.1 0.9 is the mean with the lowest tenth and the highes…"
version: "1.3"
command: "TDIGEST.TRIMMED_MEAN"
syntax: "TDIGEST.TRIMMED_MEAN key low_cut_quantile high_cut_quantile"
group: "t-digest"
since: "1.3.0"
arity: 4
flags: ["readonly"]
acl_categories: ["read", "slow", "tdigest"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
TDIGEST.TRIMMED_MEAN key low_cut_quantile high_cut_quantile
```

**Available since:** 1.3.0 · **ACL categories:** `@read`, `@slow`, `@tdigest`
<!-- generated: end -->
Gives the mean of the t-digest's values between two quantiles, which leaves out the extremes that spoil a plain mean: `TDIGEST.TRIMMED_MEAN key 0.1 0.9` is the mean with the lowest tenth and the highest tenth of the values cut away.

## Arguments

`low_cut_quantile` and `high_cut_quantile` are numbers from 0 to 1, with the low one below the high one. With `0` and `1` it is the mean of all values. The values counted are those from rank `floor(low × n)` to rank `ceil(high × n)`, as Redis takes them.

## Reply

The mean, as a bulk string in RESP2 and a double in RESP3; `nan` for an empty digest.

## Errors

- `ERR T-Digest: key does not exist`.
- `ERR T-Digest: low_cut_percentile should be lower than high_cut_percentile`.
- `ERR T-Digest: low_cut_percentile and high_cut_percentile should be in [0,1]`, and `ERR T-Digest: error parsing low_cut_percentile` (or `high_cut_percentile`) for a number that cannot be read.
- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

```
> TDIGEST.CREATE latency
OK
> TDIGEST.ADD latency 10 20 30 40 50 60 70 80 90 1000
OK
> TDIGEST.TRIMMED_MEAN latency 0 1
"145"
> TDIGEST.TRIMMED_MEAN latency 0.1 0.9
"55"
> TDIGEST.TRIMMED_MEAN latency 0.9 0.1
(error) ERR T-Digest: low_cut_percentile should be lower than high_cut_percentile
```
