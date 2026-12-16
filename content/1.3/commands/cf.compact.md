---
title: "CF.COMPACT"
description: "Compacts the Cuckoo filter at key: moves fingerprints from newer sub-filters down into older ones, where they fit, and frees the newest sub-filters that are left empty."
version: "1.3"
command: "CF.COMPACT"
syntax: "CF.COMPACT key"
group: "cuckoo-filter"
since: "1.3.0"
arity: -1
flags: ["write"]
acl_categories: ["cuckoo", "slow", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CF.COMPACT key
```

**Available since:** 1.3.0 · **ACL categories:** `@cuckoo`, `@slow`, `@write`
<!-- generated: end -->
Compacts the Cuckoo filter at `key`: moves fingerprints from newer sub-filters down into older ones, where they fit, and frees the newest sub-filters that are left empty.

[`CF.DEL`](cf.del.md) does this itself once deletes pass a tenth of the items; call `CF.COMPACT` to do it sooner, or after many deletes in a filter that grew.

A compaction does at most 15,000,000 steps (some 25 ms; a slot of a newer sub-filter is one step, and a fingerprint in it the slots it may look at in older sub-filters). A larger filter is compacted as far as that goes, keeping its newest sub-filter, and the command still answers `OK`. The same happens on a replica and in a replay. Filters of some hundreds of thousands of fingerprints are compacted whole.

## Reply

- `OK`.

## Errors

- `Cuckoo filter was not found`, if `key` does not exist.
- `WRONGTYPE`, if `key` holds a value of another type.
- `OOM`, if what the compaction copies does not fit under `maxmemory` after eviction.

## Examples

```
> CF.RESERVE grow 4 BUCKETSIZE 2 EXPANSION 2
OK
> CF.INFO grow
1) Size
2) (integer) 164
3) Number of buckets
4) (integer) 2
5) Number of filters
6) (integer) 4
7) Number of items inserted
8) (integer) 40
9) Number of items deleted
10) (integer) 0
11) Bucket size
12) (integer) 2
13) Expansion rate
14) (integer) 2
15) Max iterations
16) (integer) 20
> CF.INFO grow
1) Size
2) (integer) 84
3) Number of buckets
4) (integer) 2
5) Number of filters
6) (integer) 2
7) Number of items inserted
8) (integer) 10
9) Number of items deleted
10) (integer) 0
11) Bucket size
12) (integer) 2
13) Expansion rate
14) (integer) 2
15) Max iterations
16) (integer) 20
> CF.COMPACT grow
OK
> CF.MEXISTS grow item35 item39 item1
1) (integer) 1
2) (integer) 1
3) (integer) 0
> CF.COMPACT nokey
(error) Cuckoo filter was not found
```

In this run the deletes passed a tenth of the items while they were made, so the filter had compacted by itself before `CF.COMPACT` was called.
