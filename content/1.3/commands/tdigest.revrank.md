---
title: "TDIGEST.REVRANK"
description: "Gives, for each value, how many of the t-digest's values are above it: its rank counting from the largest."
version: "1.3"
command: "TDIGEST.REVRANK"
syntax: "TDIGEST.REVRANK key value [value ...]"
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
TDIGEST.REVRANK key value [value ...]
```

**Available since:** 1.3.0 · **ACL categories:** `@fast`, `@read`, `@tdigest`
<!-- generated: end -->
Gives, for each value, how many of the t-digest's values are above it: its rank counting from the largest.

## Reply

An array with one integer for each value:

- The estimated number of values above it, counting half of those equal to it.
- `-1` for a value above the largest added.
- The count of all values for a value below the smallest.
- `-2` for every value if the digest is empty.

The per-command limit is that of [`TDIGEST.RANK`](tdigest.rank.md), which counts from the smallest. [`TDIGEST.BYREVRANK`](tdigest.byrevrank.md) is the inverse.

## Errors

- `ERR T-Digest: key does not exist`.
- `ERR T-Digest: error parsing value`, for a value that is not a number.
- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

```
> TDIGEST.CREATE latency
OK
> TDIGEST.ADD latency 10 20 30 40 50 60 70 80 90 100
OK
> TDIGEST.REVRANK latency 5 55 100 200
1) (integer) 10
2) (integer) 5
3) (integer) 0
4) (integer) -1
```
