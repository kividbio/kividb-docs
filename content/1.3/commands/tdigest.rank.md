---
title: "TDIGEST.RANK"
description: "Gives, for each value, how many of the t-digest's values are below it: its rank, counting from the smallest."
version: "1.3"
command: "TDIGEST.RANK"
syntax: "TDIGEST.RANK key value [value ...]"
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
TDIGEST.RANK key value [value ...]
```

**Available since:** 1.3.0 · **ACL categories:** `@fast`, `@read`, `@tdigest`
<!-- generated: end -->
Gives, for each value, how many of the t-digest's values are below it: its rank, counting from the smallest.

## Reply

An array with one integer for each value:

- The estimated number of values below it, counting half of those equal to it.
- `-1` for a value below the smallest added.
- The count of all values for a value above the largest.
- `-2` for every value if the digest is empty.

A query may cost at most 4,000,000 steps (values times centroids); a larger one is refused before it starts with `ERR T-Digest: command reached the per-command limit; send fewer values per command`.

[`TDIGEST.REVRANK`](tdigest.revrank.md) counts from the largest, and [`TDIGEST.BYRANK`](tdigest.byrank.md) is the inverse.

## Errors

- `ERR T-Digest: key does not exist`.
- `ERR T-Digest: error parsing value`, for a value that is not a number.
- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

```
> TDIGEST.CREATE latency
OK
> TDIGEST.RANK latency 1
1) (integer) -2
> TDIGEST.ADD latency 10 20 30 40 50 60 70 80 90 100
OK
> TDIGEST.RANK latency 5 55 100 200
1) (integer) -1
2) (integer) 5
3) (integer) 9
4) (integer) 10
```
