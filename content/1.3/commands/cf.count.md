---
title: "CF.COUNT"
description: "Counts how many copies of item's fingerprint the Cuckoo filter at key holds in the two buckets the item can be in."
version: "1.3"
command: "CF.COUNT"
syntax: "CF.COUNT key item"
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
CF.COUNT key item
```

**Available since:** 1.3.0 · **ACL categories:** `@cuckoo`, `@read`, `@slow`
<!-- generated: end -->
Counts how many copies of `item`'s fingerprint the Cuckoo filter at `key` holds in the two buckets the item can be in.

An item added three times counts 3. The count is an upper bound for the item: other items that share the fingerprint and a bucket add to it (the false positives of the filter), and it is exact for an item that was added `n` times and has no such neighbour.

## Reply

- An integer: the number of fingerprints, `0` if the item is not there and `0` if `key` does not exist.

## Errors

- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

```
> CF.ADD cart apple
(integer) 1
> CF.ADD cart apple
(integer) 1
> CF.ADD cart pear
(integer) 1
> CF.COUNT cart apple
(integer) 2
> CF.COUNT cart pear
(integer) 1
> CF.COUNT cart kiwi
(integer) 0
```
