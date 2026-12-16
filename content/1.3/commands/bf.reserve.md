---
title: "BF.RESERVE"
description: "Makes an empty Bloom filter at key, sized for capacity items at a false-positive rate of error_rate."
version: "1.3"
command: "BF.RESERVE"
syntax: "BF.RESERVE key error_rate capacity [EXPANSION expansion] [NONSCALING]"
group: "bloom-filter"
since: "1.3.0"
arity: -4
flags: ["fast", "write"]
acl_categories: ["bloom", "fast", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
BF.RESERVE key error_rate capacity [EXPANSION expansion] [NONSCALING]
```

**Available since:** 1.3.0 · **ACL categories:** `@bloom`, `@fast`, `@write`
<!-- generated: end -->
Makes an empty Bloom filter at `key`, sized for `capacity` items at a false-positive rate of `error_rate`. A Bloom filter answers whether an item was added: never "no" for an item that was added, and "yes" for a small share of items that were not. See [Bloom filters](../guides/probabilistic.md#bloom-filters).

## Arguments

| Argument | Meaning |
|---|---|
| `error_rate` | The share of lookups for items that were never added that may answer "yes". A number above 0 and below 1. A value above 0.25 is taken as 0.25. |
| `capacity` | The number of items the first layer holds at that rate: 1 to 2^30 (1,073,741,824). |
| `EXPANSION expansion` | When a layer is full, a new one is added that holds `expansion` times as many items. 0 to 32768. Without it the filter takes [`bf-expansion-factor`](../reference/configuration.md#bf-expansion-factor), 2 unless changed. `EXPANSION 0` makes a filter that does not scale, as `NONSCALING` does. |
| `NONSCALING` | The filter never adds a layer. Once it holds `capacity` items an add is refused with `non scaling filter is full`. It cannot be combined with an `EXPANSION` other than 0. |

A filter that scales keeps its false-positive rate by giving each new layer half the error rate of the one before, so the rate over all layers stays within `error_rate`. The first layer is made for half of `error_rate`, so a filter reserved at 1% takes about 11 bits an item, and 4.8 more for every tenfold drop in the rate.

## Reply

- `OK`.

## Errors

- `ERR item exists`, if `key` already holds a Bloom filter or any other probabilistic value.
- `WRONGTYPE`, if `key` holds a value of another type.
- `ERR error rate must be in the range (0.000000, 1.000000)`, `ERR capacity must be in the range [1, 1073741824]` and `ERR expansion must be in the range [0, 32768]`.
- `ERR bad error rate`, `ERR bad capacity` and `ERR bad expansion`, for arguments that are not numbers.
- `Nonscaling filters cannot expand`, for `NONSCALING` with a non-zero `EXPANSION`.
- `ERR filter is too large`, if the filter would take more than [`bloom-max-filter-bytes`](../reference/configuration.md#bloom-max-filter-bytes) (512 MiB unless raised). See [limits](../guides/probabilistic.md#memory-and-limits).
- `OOM`, if the filter does not fit under `maxmemory` after eviction.

## Examples

```
> BF.RESERVE visitors 0.01 1000
OK
> BF.RESERVE visitors 0.01 1000
(error) ERR item exists
> BF.INFO visitors
1) Capacity
2) (integer) 1000
3) Size
4) (integer) 1480
5) Number of filters
6) (integer) 1
7) Number of items inserted
8) (integer) 0
9) Expansion rate
10) (integer) 2
> BF.RESERVE fixed 0.01 3 NONSCALING
OK
> BF.INFO fixed EXPANSION
1) (nil)
> BF.RESERVE fixed2 0.01 3 NONSCALING EXPANSION 2
(error) Nonscaling filters cannot expand
> BF.RESERVE bad 1 100
(error) ERR error rate must be in the range (0.000000, 1.000000)
> BF.RESERVE bad 0.01 0
(error) ERR capacity must be in the range [1, 1073741824]
```

A rate above 0.25 is used as 0.25, so the first layer of a filter reserved with a rate of 0.9 has the same layout as one reserved with 0.25:

```
> BF.RESERVE loose 0.9 100
OK
> BF.ADD loose a
(integer) 1
> BF.DEBUG loose
1) "size:1"
2) "bytes:56 bits:448 hashes:4 hashwidth:64 capacity:100 size:1 ratio:0.125"
```

## Differences from Redis

- Replies and errors are Redis 8.10's. A filter has Redis's layout, so one made here can be loaded by Redis and the other way round (see [`BF.SCANDUMP`](bf.scandump.md) and [`DUMP`](dump.md)).
- A filter has size limits Redis does not have: `bloom-max-filter-bytes`, and at most 65,536 hashes over all its layers.
