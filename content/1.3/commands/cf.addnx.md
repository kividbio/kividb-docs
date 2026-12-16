---
title: "CF.ADDNX"
description: "Adds item to the Cuckoo filter at key only if the filter does not already seem to hold it."
version: "1.3"
command: "CF.ADDNX"
syntax: "CF.ADDNX key item"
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
CF.ADDNX key item
```

**Available since:** 1.3.0 · **ACL categories:** `@cuckoo`, `@slow`, `@write`
<!-- generated: end -->
Adds `item` to the Cuckoo filter at `key` only if the filter does not already seem to hold it. The check and the add are one command, so two clients cannot both add the same item. Makes the filter first if `key` does not exist, as [`CF.ADD`](cf.add.md) does.

An item the filter holds a fingerprint for is reported as present, whether it was added or only has the same fingerprint in both of its buckets as another item (a false positive), so `CF.ADDNX` can refuse an item that was never added, at the filter's false-positive rate.

## Reply

- `1` if the item was added.
- `0` if it may have been there already.

## Errors

As [`CF.ADD`](cf.add.md): `Filter is full`, `Maximum expansions reached`, `ERR filter is too large`, `WRONGTYPE` and `OOM`.

## Examples

```
> CF.ADDNX cart apple
(integer) 1
> CF.ADDNX cart apple
(integer) 0
> CF.COUNT cart apple
(integer) 1
```
