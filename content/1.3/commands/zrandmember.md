---
title: "ZRANDMEMBER"
description: "Returns members of the sorted set at key, picked at random, without removing them."
version: "1.3"
command: "ZRANDMEMBER"
syntax: "ZRANDMEMBER key [count [WITHSCORES]]"
group: "sorted-set"
since: "1.1.0"
arity: -2
flags: ["readonly"]
acl_categories: ["read", "slow", "sortedset"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
ZRANDMEMBER key [count [WITHSCORES]]
```

**Available since:** 1.1.0 · **ACL categories:** `@read`, `@slow`, `@sortedset`
<!-- generated: end -->
Returns members of the sorted set at `key`, picked at random, without removing them.

A negative `count` whose output would pass the reply limit is refused with an error, as in Redis. With a positive `count` of at least the size of the set, the whole set comes back, the highest score first.

## Reply

- Without `count`: a member, or `nil` if the key does not exist.
- With a positive `count`: up to `count` different members; a negative `count` returns exactly `-count`, which may repeat. `WITHSCORES` gives each score.

## Examples

```
> ZADD rr 1 a 2 b 3 c
(integer) 3
> ZRANDMEMBER rr 2 WITHSCORES
1) "b"
2) "2"
3) "a"
4) "1"
```

## Repeated picks

With a negative `count`, up to as many picks as the key has elements are made under the key's read lock, and more picks than that from a copy of the elements, made once the lock is released, so writers wait only for the copy. The reply is checked as it grows against the hard [`client-output-buffer-limit`](../reference/configuration.md#client-output-buffer-limit) of normal clients, or 512 MB when that is 0, and a reply that would pass it is refused with `ERR the reply would be larger than <bytes> bytes`. Inside a script or `MULTI` the same ceiling applies to each command's reply. Replies within it are the same as Redis's.

```
> CONFIG SET client-output-buffer-limit "normal 1mb 0 0"
OK
> ZRANDMEMBER rz -10000000
(error) ERR the reply would be larger than 1048576 bytes
```
