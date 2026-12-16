---
title: "CF.RESERVE"
description: "Makes an empty Cuckoo filter at key."
version: "1.3"
command: "CF.RESERVE"
syntax: "CF.RESERVE key capacity [BUCKETSIZE bucketsize] [MAXITERATIONS maxiterations] [EXPANSION expansion]"
group: "cuckoo-filter"
since: "1.3.0"
arity: -3
flags: ["fast", "write"]
acl_categories: ["cuckoo", "fast", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CF.RESERVE key capacity [BUCKETSIZE bucketsize] [MAXITERATIONS maxiterations] [EXPANSION expansion]
```

**Available since:** 1.3.0 · **ACL categories:** `@cuckoo`, `@fast`, `@write`
<!-- generated: end -->
Makes an empty Cuckoo filter at `key`. A Cuckoo filter answers whether an item was added, like a Bloom filter, and can also delete items and count them. See [Cuckoo filters](../guides/probabilistic.md#cuckoo-filters).

A filter is a chain of sub-filters. The first has `capacity / bucketsize` buckets, rounded up to a power of two; a bucket holds `bucketsize` one-byte fingerprints. An item that finds both of its buckets full pushes a fingerprint out to its other bucket, up to `MAXITERATIONS` times; if that finds no room, a new sub-filter `EXPANSION` times as large as the last is added (filters made with `EXPANSION 0` never add one, and then refuse the add).

## Arguments

| Argument | Meaning |
|---|---|
| `capacity` | The number of items the first sub-filter is sized for: at least twice `BUCKETSIZE`, at most 2^30 (1,073,741,824). A filter takes about one byte for each slot, so this many items take about `capacity` bytes, rounded up to a power of two buckets. |
| `BUCKETSIZE bucketsize` | Fingerprints in a bucket, 1 to 255 (and not more than half of [`cf-initial-size`](../reference/configuration.md#cf-initial-size)). A larger bucket holds more before it has to push, and raises the false-positive rate. Default [`cf-bucket-size`](../reference/configuration.md#cf-bucket-size), 2. |
| `MAXITERATIONS maxiterations` | How often an add may push fingerprints about before it gives up on the sub-filter: 1 to 65535. Default [`cf-max-iterations`](../reference/configuration.md#cf-max-iterations), 20. |
| `EXPANSION expansion` | The growth of each new sub-filter over the last, rounded up to a power of two: 0 to 32768. `0` makes a filter that does not grow. Default [`cf-expansion-factor`](../reference/configuration.md#cf-expansion-factor), 1. |

Options are read in pairs, in any order; a word that is not an option is skipped with its value.

A filter made by a `CF.RESERVE` that took a default from a setting is sent to replicas and the append-only file with every parameter written out, so a replica or a replay with other settings makes the same filter.

## Reply

- `OK`.

## Errors

- `ERR item exists`, if `key` already holds a Cuckoo filter.
- `WRONGTYPE`, if `key` holds a value of another type, a Bloom filter or another probabilistic value included (where [`BF.RESERVE`](bf.reserve.md) on such a key is `ERR item exists`).
- `Bad capacity`, `Couldn't parse BUCKETSIZE` (or `MAXITERATIONS`, `EXPANSION`) for a value that is not a number.
- `Capacity must be in the range [2 * BUCKETSIZE, 1073741824]`.
- `BUCKETSIZE: value must be in the range [1, 255]`, `MAXITERATIONS: value must be in the range [1, 65535]` and `EXPANSION: value must be in the range [0, 32768]`. The upper bound of `BUCKETSIZE` is lower, as the error says, when `cf-initial-size` is below 510.
- `ERR filter is too large`, for a filter of more than 1 GiB in all its sub-filters.
- `OOM`, if the filter does not fit under `maxmemory` after eviction.

## Examples

```
> CF.RESERVE cart 1000
OK
> CF.RESERVE cart 1000
(error) ERR item exists
> CF.INFO cart
1) Size
2) (integer) 1080
3) Number of buckets
4) (integer) 512
5) Number of filters
6) (integer) 1
7) Number of items inserted
8) (integer) 0
9) Number of items deleted
10) (integer) 0
11) Bucket size
12) (integer) 2
13) Expansion rate
14) (integer) 1
15) Max iterations
16) (integer) 20
> CF.RESERVE wide 1000 BUCKETSIZE 4 MAXITERATIONS 50 EXPANSION 2
OK
> CF.INFO wide
1) Size
2) (integer) 1080
3) Number of buckets
4) (integer) 256
5) Number of filters
6) (integer) 1
7) Number of items inserted
8) (integer) 0
9) Number of items deleted
10) (integer) 0
11) Bucket size
12) (integer) 4
13) Expansion rate
14) (integer) 2
15) Max iterations
16) (integer) 50
> CF.RESERVE tiny 3
(error) Capacity must be in the range [2 * BUCKETSIZE, 1073741824]
> CF.RESERVE bad 100 BUCKETSIZE 0
(error) BUCKETSIZE: value must be in the range [1, 255]
> CF.RESERVE bad 100 EXPANSION 40000
(error) EXPANSION: value must be in the range [0, 32768]
```

## Differences from Redis

Replies and errors are Redis 8.10's. A filter is laid out byte for byte as Redis lays it out, and loads in Redis. A filter has size limits Redis does not have: 1 GiB in all and 99 sub-filters.
