---
title: "BZPOPMIN"
description: "ZPOPMIN of one member from the first non-empty sorted set of those given."
version: "1.3"
command: "BZPOPMIN"
syntax: "BZPOPMIN key [key ...] timeout"
group: "sorted-set"
since: "1.1.0"
arity: -3
flags: ["blocking", "write"]
acl_categories: ["blocking", "slow", "sortedset", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
BZPOPMIN key [key ...] timeout
```

**Available since:** 1.1.0 · **ACL categories:** `@blocking`, `@slow`, `@sortedset`, `@write`
<!-- generated: end -->
[`ZPOPMIN`](zpopmin.md) of one member from the first non-empty sorted set of those given. If all are empty, waits until another client adds to one, or until `timeout` seconds have passed; `0` waits for ever. Clients waiting on one key are served in the order they started waiting.

## Reply

- An array of the key, the member and its score.
- `nil` if the timeout passed.

## Examples

```
> ZADD bz 1 x
(integer) 1
> BZPOPMIN bz0 bz 1
1) "bz"
2) "x"
3) "1"
```

## Timeouts

A positive timeout too small for a double, such as `1e-343`, waits 1 millisecond and answers nil, as in Redis, which reads the timeout as a `long double`; down to about `1e-4951`. A decimal no `long double` holds (`1e-5000`, `1e5000`) is `ERR timeout is not a float or out of range`, `inf` and `2e308` are `ERR timeout is out of range`, and `0` waits for ever. A negative timeout of any size is `ERR timeout is negative`. Before 1.3, `1e-343` was read as 0 and waited for ever.

```
> BZPOPMIN zq 1e-343
(nil)
```
