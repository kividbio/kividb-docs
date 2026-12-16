---
title: "CF.SCANDUMP"
description: "Reads the Cuckoo filter at key in pieces, so that it can be copied, a piece at a time, with CF.LOADCHUNK, to another key or server, or to Redis."
version: "1.3"
command: "CF.SCANDUMP"
syntax: "CF.SCANDUMP key iterator"
group: "cuckoo-filter"
since: "1.3.0"
arity: 3
flags: ["readonly"]
acl_categories: ["cuckoo", "read", "slow"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CF.SCANDUMP key iterator
```

**Available since:** 1.3.0 · **ACL categories:** `@cuckoo`, `@read`, `@slow`
<!-- generated: end -->
Reads the Cuckoo filter at `key` in pieces, so that it can be copied, a piece at a time, with [`CF.LOADCHUNK`](cf.loadchunk.md), to another key or server, or to Redis. A filter can also be moved whole with [`DUMP`](dump.md) and [`RESTORE`](restore.md).

## Arguments

`iterator` is `0` for the first call, and from then on the iterator the last call returned.

## Reply

An array of the next iterator and a piece of the filter, as a binary string:

- With iterator `0`, the header, 38 bytes: the filter's parameters. The next iterator is `1`.
- Then the sub-filters' buckets in pieces of at most 16 MiB, in order. The next iterator is the position to ask for next: 1 plus the bytes given so far.
- `[0, nil]` ends it. It is also the whole reply for a filter with no items.

To copy a filter, call `CF.SCANDUMP key iterator` from iterator 0 until it returns iterator 0, and give each piece back with `CF.LOADCHUNK dest iterator data` using the iterator the call **returned**, in order.

## Errors

- `ERR not found`, if `key` does not exist.
- `Invalid position`, for an iterator that is not a number or is negative.
- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

A filter small enough to show whole, copied piece by piece:

```
> CF.RESERVE src 4 BUCKETSIZE 2
OK
> CF.ADD src a
(integer) 1
> CF.ADD src b
(integer) 1
> CF.SCANDUMP src 0
1) (integer) 1
2) "\x02\x00\x00\x00\x00\x00\x00\x00\x02\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x01\x00\x00\x00\x00\x00\x00\x00\x02\x00\x14\x00\x01\x00"
> CF.LOADCHUNK dst 1 "\x02\x00\x00\x00\x00\x00\x00\x00\x02\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x01\x00\x00\x00\x00\x00\x00\x00\x02\x00\x14\x00\x01\x00"
OK
> CF.SCANDUMP src 1
1) (integer) 5
2) "\x00\x00\xc4\x10"
> CF.LOADCHUNK dst 5 "\x00\x00\xc4\x10"
OK
> CF.SCANDUMP src 5
1) (integer) 0
2) (nil)
> CF.MEXISTS dst a b zz
1) (integer) 1
2) (integer) 1
3) (integer) 0
> CF.INFO dst
1) Size
2) (integer) 60
3) Number of buckets
4) (integer) 2
5) Number of filters
6) (integer) 1
7) Number of items inserted
8) (integer) 2
9) Number of items deleted
10) (integer) 0
11) Bucket size
12) (integer) 2
13) Expansion rate
14) (integer) 1
15) Max iterations
16) (integer) 20
> CF.RESERVE empty 100
OK
> CF.SCANDUMP empty 0
1) (integer) 0
2) (nil)
```

## Differences from Redis

The header and pieces are Redis's. A sub-filter of more than 16 MiB is given in pieces of 16 MiB, each from where the last ended, and [`CF.LOADCHUNK`](cf.loadchunk.md) puts each back there; Redis gives the same first 16 MiB for every piece of such a sub-filter. Filters with sub-filters of less than 16 MiB give Redis's pieces.
