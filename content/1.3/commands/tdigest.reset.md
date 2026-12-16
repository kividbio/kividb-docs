---
title: "TDIGEST.RESET"
description: "Empties the t-digest at key, and keeps its compression."
version: "1.3"
command: "TDIGEST.RESET"
syntax: "TDIGEST.RESET key"
group: "t-digest"
since: "1.3.0"
arity: 2
flags: ["fast", "write"]
acl_categories: ["fast", "tdigest", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
TDIGEST.RESET key
```

**Available since:** 1.3.0 · **ACL categories:** `@fast`, `@tdigest`, `@write`
<!-- generated: end -->
Empties the t-digest at `key`, and keeps its compression.

## Reply

- `OK`.

## Errors

- `ERR T-Digest: key does not exist`.
- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

```
> TDIGEST.CREATE latency COMPRESSION 200
OK
> TDIGEST.ADD latency 1 2 3
OK
> TDIGEST.RESET latency
OK
> TDIGEST.INFO latency
1) Compression
2) (integer) 200
3) Capacity
4) (integer) 1210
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
18) (integer) 19440
> TDIGEST.QUANTILE latency 0.5
1) "nan"
```
