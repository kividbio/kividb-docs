---
title: "BF.DEBUG"
description: "Describes the layers of the Bloom filter at key, for inspection."
version: "1.3"
command: "BF.DEBUG"
syntax: "BF.DEBUG key"
group: "bloom-filter"
since: "1.3.0"
arity: 2
flags: ["readonly"]
acl_categories: ["bloom", "read", "slow"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
BF.DEBUG key
```

**Available since:** 1.3.0 · **ACL categories:** `@bloom`, `@read`, `@slow`
<!-- generated: end -->
Describes the layers of the Bloom filter at `key`, for inspection.

## Reply

An array of strings: first `size:` and the number of items added, then one string for each layer, oldest first: its `bytes`, its `bits`, the number of `hashes` an item takes, the `hashwidth` (64 for every filter made since RedisBloom 2), the layer's `capacity`, the items in it (`size`), and its `ratio`, the error rate the layer was made for. The first layer is made for half the rate asked for, and each later layer for half the rate of the one before.

## Errors

- `ERR not found`, if `key` does not exist.
- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

```
> BF.RESERVE grow 0.01 2 EXPANSION 4
OK
> BF.MADD grow a b c d e f g
1) (integer) 1
2) (integer) 1
3) (integer) 1
4) (integer) 1
5) (integer) 1
6) (integer) 1
7) (integer) 1
> BF.DEBUG grow
1) "size:7"
2) "bytes:8 bits:64 hashes:8 hashwidth:64 capacity:2 size:2 ratio:0.005"
3) "bytes:16 bits:128 hashes:9 hashwidth:64 capacity:8 size:5 ratio:0.0025"
```
