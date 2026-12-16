---
title: "CF.DEBUG"
description: "Describes the Cuckoo filter at key in one line, for inspection."
version: "1.3"
command: "CF.DEBUG"
syntax: "CF.DEBUG key"
group: "cuckoo-filter"
since: "1.3.0"
arity: 2
flags: ["readonly"]
acl_categories: ["cuckoo", "read", "slow"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CF.DEBUG key
```

**Available since:** 1.3.0 · **ACL categories:** `@cuckoo`, `@read`, `@slow`
<!-- generated: end -->
Describes the Cuckoo filter at `key` in one line, for inspection. [`CF.INFO`](cf.info.md) gives the same and more as a map.

## Reply

- A string of the filter's parameters: `bktsize`, `buckets` (of the first sub-filter), `items`, `deletes`, `filters`, `max_iterations` and `expansion`.

## Errors

- `ERR not found`, if `key` does not exist.
- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

```
> CF.RESERVE cart 1000
OK
> CF.ADD cart apple
(integer) 1
> CF.DEBUG cart
"bktsize:2 buckets:512 items:1 deletes:0 filters:1 max_iterations:20 expansion:1"
```
