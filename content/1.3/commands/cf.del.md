---
title: "CF.DEL"
description: "Deletes one copy of item from the Cuckoo filter at key."
version: "1.3"
command: "CF.DEL"
syntax: "CF.DEL key item"
group: "cuckoo-filter"
since: "1.3.0"
arity: 3
flags: ["write"]
acl_categories: ["cuckoo", "slow", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CF.DEL key item
```

**Available since:** 1.3.0 · **ACL categories:** `@cuckoo`, `@slow`, `@write`
<!-- generated: end -->
Deletes one copy of `item` from the Cuckoo filter at `key`. Only delete an item that was added: a delete of an item that was not removes a fingerprint another item may own, and that item then reads as absent.

A filter does not shrink when items are deleted. When the deletes pass a tenth of the items, the filter compacts itself: fingerprints of the newer sub-filters are moved into the older ones and the sub-filters it empties are freed (see [`CF.COMPACT`](cf.compact.md)).

## Reply

- `1` if a copy was deleted.
- `0` if the item was not in the filter.

## Errors

- `Not found`, if `key` does not exist.
- `WRONGTYPE`, if `key` holds a value of another type.
- `OOM`, for a delete that must copy sub-filters a snapshot or a copy still shares, if they do not fit under `maxmemory` after eviction. A delete of a filter that is not shared frees memory and always runs.

## Examples

```
> CF.ADD cart apple
(integer) 1
> CF.ADD cart apple
(integer) 1
> CF.DEL cart apple
(integer) 1
> CF.COUNT cart apple
(integer) 1
> CF.DEL cart apple
(integer) 1
> CF.DEL cart apple
(integer) 0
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
10) (integer) 2
11) Bucket size
12) (integer) 2
13) Expansion rate
14) (integer) 1
15) Max iterations
16) (integer) 20
> CF.DEL nokey apple
(error) Not found
```
