---
title: "CF.EXISTS"
description: "Tells whether item may be in the Cuckoo filter at key."
version: "1.3"
command: "CF.EXISTS"
syntax: "CF.EXISTS key item"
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
CF.EXISTS key item
```

**Available since:** 1.3.0 · **ACL categories:** `@cuckoo`, `@read`, `@slow`
<!-- generated: end -->
Tells whether `item` may be in the Cuckoo filter at `key`.

## Reply

- `1` if a fingerprint of the item is in one of its buckets: it was added, or another item shares the fingerprint (a false positive).
- `0` if the item is not there: it was never added, or it was deleted. This answer is certain.
- `0` if `key` does not exist, and if `key` holds a value of another type.

In RESP3 the replies are `#t` and `#f`.

## Examples

```
> CF.ADD cart apple
(integer) 1
> CF.EXISTS cart apple
(integer) 1
> CF.EXISTS cart kiwi
(integer) 0
> CF.EXISTS nokey apple
(integer) 0
> SET plain 1
OK
> CF.EXISTS plain apple
(integer) 0
```

## Differences from Redis

Like Redis, `CF.EXISTS` answers `0` for a key of another type instead of `WRONGTYPE`.
