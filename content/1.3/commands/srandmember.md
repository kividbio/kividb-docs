---
title: "SRANDMEMBER"
description: "Returns members of the set at key, picked at random, without removing them."
version: "1.3"
command: "SRANDMEMBER"
syntax: "SRANDMEMBER key [count]"
group: "set"
since: "1.1.0"
arity: -2
flags: ["readonly"]
acl_categories: ["read", "set", "slow"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
SRANDMEMBER key [count]
```

**Available since:** 1.1.0 · **ACL categories:** `@read`, `@set`, `@slow`
<!-- generated: end -->
Returns members of the set at `key`, picked at random, without removing them.

## Reply

- Without `count`: a member, or `nil` if the key does not exist.
- With a positive `count`: up to `count` different members.
- With a negative `count`: exactly `-count` members, which may repeat.

## Examples

```
> SADD r 1 2 3
(integer) 3
> SRANDMEMBER r 2
1) "2"
2) "1"
> SRANDMEMBER r -5
1) "3"
2) "3"
3) "3"
4) "2"
5) "3"
```

## Number arguments

`count` is read as Redis reads an integer, since 1.3: `+5`, `007`, `-0`, a number with a space around it and `1.0` are refused with `ERR value is not an integer or out of range`, and the command does nothing. Before 1.3, some of these were taken as numbers.

```
> SRANDMEMBER ss 007
(error) ERR value is not an integer or out of range
```

## Repeated picks

With a negative `count`, up to as many picks as the key has elements are made under the key's read lock, and more picks than that from a copy of the elements, made once the lock is released, so writers wait only for the copy. The reply is checked as it grows against the hard [`client-output-buffer-limit`](../reference/configuration.md#client-output-buffer-limit) of normal clients, or 512 MB when that is 0, and a reply that would pass it is refused with `ERR the reply would be larger than <bytes> bytes`. Inside a script or `MULTI` the same ceiling applies to each command's reply. Replies within it are the same as Redis's.

```
> CONFIG SET client-output-buffer-limit "normal 1mb 0 0"
OK
> SRANDMEMBER rs -10000000
(error) ERR the reply would be larger than 1048576 bytes
```
