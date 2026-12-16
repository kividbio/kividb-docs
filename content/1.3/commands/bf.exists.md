---
title: "BF.EXISTS"
description: "Tells whether item may be in the Bloom filter at key."
version: "1.3"
command: "BF.EXISTS"
syntax: "BF.EXISTS key item"
group: "bloom-filter"
since: "1.3.0"
arity: 3
flags: ["readonly"]
acl_categories: ["bloom", "read", "slow"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
BF.EXISTS key item
```

**Available since:** 1.3.0 · **ACL categories:** `@bloom`, `@read`, `@slow`
<!-- generated: end -->
Tells whether `item` may be in the Bloom filter at `key`.

## Reply

- `1` if the item may have been added: it was added, or it is a false positive at the filter's error rate.
- `0` if the item was never added. This answer is certain.
- `0` if `key` does not exist, and if `key` holds a value of another type.

In RESP3 the replies are `#t` and `#f`.

## Examples

```
> BF.ADD seen alice
(integer) 1
> BF.EXISTS seen alice
(integer) 1
> BF.EXISTS seen bob
(integer) 0
> BF.EXISTS nokey alice
(integer) 0
> SET plain 1
OK
> BF.EXISTS plain alice
(integer) 0
```

## Differences from Redis

Like Redis, and unlike the other `BF.*` commands, `BF.EXISTS` answers `0` for a key of another type instead of `WRONGTYPE`.
