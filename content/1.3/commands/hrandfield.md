---
title: "HRANDFIELD"
description: "Returns fields of the hash at key, picked at random."
version: "1.3"
command: "HRANDFIELD"
syntax: "HRANDFIELD key [count [WITHVALUES]]"
group: "hash"
since: "1.1.0"
arity: -2
flags: ["readonly"]
acl_categories: ["hash", "read", "slow"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
HRANDFIELD key [count [WITHVALUES]]
```

**Available since:** 1.1.0 · **ACL categories:** `@hash`, `@read`, `@slow`
<!-- generated: end -->
Returns fields of the hash at `key`, picked at random.

## Options

| Option | Effect |
|---|---|
| `count` | Return up to `count` different fields; a negative `count` returns exactly `-count` fields, which may repeat. |
| `WITHVALUES` | Return each field with its value. |

A `count` whose output would pass the reply limit is refused with an error, as in Redis. `HRANDFIELD` with a positive `count` of at least the size of the hash returns it whole.

## Reply

- Without `count`: a field name, or `nil` if the key does not exist.
- With `count`: an array, empty if the key does not exist.

## Examples

```
> HSET h a 1 b 2 c 3
(integer) 3
> HRANDFIELD h
"b"
> HRANDFIELD h -5
1) "b"
2) "b"
3) "a"
4) "c"
5) "a"
> HRANDFIELD h 2 WITHVALUES
1) "b"
2) "2"
3) "c"
4) "3"
```

## Repeated picks

With a negative `count`, up to as many picks as the key has elements are made under the key's read lock, and more picks than that from a copy of the elements, made once the lock is released, so writers wait only for the copy. The reply is checked as it grows against the hard [`client-output-buffer-limit`](../reference/configuration.md#client-output-buffer-limit) of normal clients, or 512 MB when that is 0, and a reply that would pass it is refused with `ERR the reply would be larger than <bytes> bytes`. Inside a script or `MULTI` the same ceiling applies to each command's reply. Replies within it are the same as Redis's.

```
> CONFIG SET client-output-buffer-limit "normal 1mb 0 0"
OK
> HRANDFIELD rh -10000000
(error) ERR the reply would be larger than 1048576 bytes
```
