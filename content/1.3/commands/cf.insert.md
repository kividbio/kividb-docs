---
title: "CF.INSERT"
description: "Adds items to the Cuckoo filter at key, as CF.ADD does, and can make the filter first with the capacity given."
version: "1.3"
command: "CF.INSERT"
syntax: "CF.INSERT key [CAPACITY capacity] [NOCREATE] ITEMS item [item ...]"
group: "cuckoo-filter"
since: "1.3.0"
arity: -4
flags: ["write"]
acl_categories: ["cuckoo", "slow", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CF.INSERT key [CAPACITY capacity] [NOCREATE] ITEMS item [item ...]
```

**Available since:** 1.3.0 · **ACL categories:** `@cuckoo`, `@slow`, `@write`
<!-- generated: end -->
Adds items to the Cuckoo filter at `key`, as [`CF.ADD`](cf.add.md) does, and can make the filter first with the capacity given.

## Syntax

```
CF.INSERT key [CAPACITY capacity] [NOCREATE] ITEMS item [item ...]
```

## Options

| Option | Effect |
|---|---|
| `CAPACITY capacity` | The capacity of a filter made by this command: at least twice [`cf-bucket-size`](../reference/configuration.md#cf-bucket-size), at most 2^30. Default [`cf-initial-size`](../reference/configuration.md#cf-initial-size). Ignored for a filter that exists. |
| `NOCREATE` | Do not make the filter: if `key` does not exist the command is refused with `ERR not found`. |
| `ITEMS item ...` | The items to add, at least one. Everything after `ITEMS` is an item, whatever it is called. |

Keywords are read by their first letter, case ignored, as Redis reads them: `C` and `CAP` are both `CAPACITY`, and `N` is `NOCREATE`. The other filter parameters come from the `cf-*` settings; to choose them, make the filter with [`CF.RESERVE`](cf.reserve.md).

## Reply

An array with one element for each item: `1` if the item was added, or `-1` if the filter had no room for it (it cannot grow or has reached its limits). Each item is tried on its own: one that does not fit does not stop the items after it, as the last example shows.

A command of very many items is refused as a whole with `ERR command reached the per-command limit for Cuckoo filters; send fewer items per command`, and does nothing. The limit is 8,000,000 steps, counting for each item its buckets in every sub-filter and the pushes an add may make. Replication and the append-only file are not held to it.

## Errors

- `ERR not found`, for `NOCREATE` and a key that does not exist.
- `Capacity must be in the range [cf-bucket-size * 2, 1073741824]`.
- `Unknown argument received`, for a word that is not an option before `ITEMS`.
- The arity error of any command, if there is no item after `ITEMS`.
- `WRONGTYPE`, `ERR filter is too large` and `OOM`, as for [`CF.ADD`](cf.add.md).

## Examples

```
> CF.INSERT jobs CAPACITY 500 ITEMS a b c
1) (integer) 1
2) (integer) 1
3) (integer) 1
> CF.INFO jobs
1) Size
2) (integer) 568
3) Number of buckets
4) (integer) 256
5) Number of filters
6) (integer) 1
7) Number of items inserted
8) (integer) 3
9) Number of items deleted
10) (integer) 0
11) Bucket size
12) (integer) 2
13) Expansion rate
14) (integer) 1
15) Max iterations
16) (integer) 20
> CF.INSERT jobs ITEMS a d
1) (integer) 1
2) (integer) 1
> CF.INSERT nothere NOCREATE ITEMS a
(error) ERR not found
> CF.INSERT bad CAPACITY 1 ITEMS a
(error) Capacity must be in the range [cf-bucket-size * 2, 1073741824]
> CF.INSERT bad FOO ITEMS a
(error) Unknown argument received
> CF.RESERVE fixed 4 BUCKETSIZE 2 EXPANSION 0
OK
> CF.INSERT fixed ITEMS a b c d e f g h
1) (integer) 1
2) (integer) 1
3) (integer) 1
4) (integer) -1
5) (integer) -1
6) (integer) 1
7) (integer) -1
8) (integer) -1
```
