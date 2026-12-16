---
title: "TDIGEST.ADD"
description: "Adds numbers to the t-digest at key."
version: "1.3"
command: "TDIGEST.ADD"
syntax: "TDIGEST.ADD key value [value ...]"
group: "t-digest"
since: "1.3.0"
arity: -3
flags: ["write"]
acl_categories: ["slow", "tdigest", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
TDIGEST.ADD key value [value ...]
```

**Available since:** 1.3.0 · **ACL categories:** `@slow`, `@tdigest`, `@write`
<!-- generated: end -->
Adds numbers to the t-digest at `key`.

Every value is read before any is added, so a command with a value that is not a finite number adds none of them. A value is a finite number: `inf`, `-inf` and `nan` are refused.

## Reply

- `OK`.

## Errors

- `ERR T-Digest: key does not exist`.
- `ERR T-Digest: error parsing val parameter`, for a value that is not a number.
- `ERR T-Digest: val parameter needs to be a finite number`, for `inf` and `-inf`.
- `WRONGTYPE`, if `key` holds a value of another type.
- `OOM`, if the digest has to be copied because a snapshot or a copy shares it, and the copy does not fit under `maxmemory` after eviction.

## Examples

```
> TDIGEST.CREATE latency
OK
> TDIGEST.ADD latency 12 15 9.5 40 200
OK
> TDIGEST.INFO latency
1) Compression
2) (integer) 100
3) Capacity
4) (integer) 610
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
18) (integer) 9840
> TDIGEST.ADD latency 1 abc
(error) ERR T-Digest: error parsing val parameter
> TDIGEST.ADD latency 1 inf
(error) ERR T-Digest: val parameter needs to be a finite number
> TDIGEST.INFO latency
1) Compression
2) (integer) 100
3) Capacity
4) (integer) 610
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
18) (integer) 9840
```

The two refused commands left the digest as it was, with five observations.
