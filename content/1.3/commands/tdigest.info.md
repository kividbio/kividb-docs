---
title: "TDIGEST.INFO"
description: "Describes the t-digest at key."
version: "1.3"
command: "TDIGEST.INFO"
syntax: "TDIGEST.INFO key"
group: "t-digest"
since: "1.3.0"
arity: 2
flags: ["fast", "readonly"]
acl_categories: ["fast", "read", "tdigest"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
TDIGEST.INFO key
```

**Available since:** 1.3.0 · **ACL categories:** `@fast`, `@read`, `@tdigest`
<!-- generated: end -->
Describes the t-digest at `key`.

## Reply

A map of nine fields, as an array of name and value in RESP2:

| Field | Value |
|---|---|
| `Compression` | The compression the digest was made with. |
| `Capacity` | The most centroids it keeps: `6 × compression + 10`. |
| `Merged nodes` | Centroids that have been merged into the sorted summary. |
| `Unmerged nodes` | Values added since, kept as they came until the digest is next compressed. |
| `Merged weight` | The number of values in the merged nodes. |
| `Unmerged weight` | The number of values in the unmerged nodes. |
| `Observations` | The number of values added in all. |
| `Total compressions` | How often the digest has been compressed. |
| `Memory usage` | Bytes, as Redis reckons them from the capacity. [`MEMORY USAGE`](memory-usage.md) gives what the key takes here. |

A query never changes a digest, where Redis merges the unmerged nodes first. A replica sees no queries, so this keeps it the same, byte for byte, as its primary. The node counts, their weights and the count of compressions can therefore differ from Redis's for the same values.

## Errors

- `ERR T-Digest: key does not exist`.
- `WRONGTYPE`, if `key` holds a value of another type.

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
> MEMORY USAGE latency
(integer) 344
```

In RESP3 the reply is a map:

```
> TDIGEST.INFO latency
1# Compression => (integer) 100
2# Capacity => (integer) 610
3# Merged nodes => (integer) 0
4# Unmerged nodes => (integer) 5
5# Merged weight => (integer) 0
6# Unmerged weight => (integer) 5
7# Observations => (integer) 5
8# Total compressions => (integer) 0
9# Memory usage => (integer) 9840
> TDIGEST.QUANTILE latency 0.5
1) (double) 15
```
