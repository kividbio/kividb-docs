---
title: "CF.INFO"
description: "Describes the Cuckoo filter at key."
version: "1.3"
command: "CF.INFO"
syntax: "CF.INFO key"
group: "cuckoo-filter"
since: "1.3.0"
arity: 2
flags: ["fast", "readonly"]
acl_categories: ["cuckoo", "fast", "read"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CF.INFO key
```

**Available since:** 1.3.0 · **ACL categories:** `@cuckoo`, `@fast`, `@read`
<!-- generated: end -->
Describes the Cuckoo filter at `key`.

## Reply

A map of eight fields, as an array of name and value in RESP2:

| Field | Value |
|---|---|
| `Size` | Bytes of the filter's sub-filters, as Redis counts them. [`MEMORY USAGE`](memory-usage.md) gives what the key takes here. |
| `Number of buckets` | Buckets in the first sub-filter. |
| `Number of filters` | Sub-filters. |
| `Number of items inserted` | Items in the filter: those added less those deleted. |
| `Number of items deleted` | Deletes since the filter was made or last compacted. |
| `Bucket size` | Fingerprints in a bucket. |
| `Expansion rate` | Growth of each new sub-filter; 0 for a filter that does not grow. |
| `Max iterations` | Pushes an add may make before it gives up on a sub-filter. |

## Errors

- `ERR not found`, if `key` does not exist.
- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

```
> CF.RESERVE cart 1000
OK
> CF.ADD cart apple
(integer) 1
> CF.INFO cart
1) Size
2) (integer) 1080
3) Number of buckets
4) (integer) 512
5) Number of filters
6) (integer) 1
7) Number of items inserted
8) (integer) 1
9) Number of items deleted
10) (integer) 0
11) Bucket size
12) (integer) 2
13) Expansion rate
14) (integer) 1
15) Max iterations
16) (integer) 20
> MEMORY USAGE cart
(integer) 1256
```

In RESP3 the reply is a map:

```
> CF.INFO cart
1# Size => (integer) 1080
2# Number of buckets => (integer) 512
3# Number of filters => (integer) 1
4# Number of items inserted => (integer) 1
5# Number of items deleted => (integer) 0
6# Bucket size => (integer) 2
7# Expansion rate => (integer) 1
8# Max iterations => (integer) 20
```
