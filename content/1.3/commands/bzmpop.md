---
title: "BZMPOP"
description: "ZMPOP that waits until one of the sorted sets has a member, or timeout seconds have passed."
version: "1.3"
command: "BZMPOP"
syntax: "BZMPOP timeout numkeys key [key ...] MIN|MAX [COUNT count]"
group: "sorted-set"
since: "1.1.0"
arity: -5
flags: ["blocking", "movablekeys", "write"]
acl_categories: ["blocking", "slow", "sortedset", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
BZMPOP timeout numkeys key [key ...] MIN|MAX [COUNT count]
```

**Available since:** 1.1.0 · **ACL categories:** `@blocking`, `@slow`, `@sortedset`, `@write`
<!-- generated: end -->
[`ZMPOP`](zmpop.md) that waits until one of the sorted sets has a member, or `timeout` seconds have passed.

## Examples

```
> ZADD bz 1 y 2 w
(integer) 2
> BZMPOP 1 1 bz MAX COUNT 2
1) "bz"
2) 1) 1) "w"
      2) "2"
   2) 1) "y"
      2) "1"
```

## Timeouts

A positive timeout too small for a double, such as `1e-343`, waits 1 millisecond and answers nil, as in Redis, which reads the timeout as a `long double`; down to about `1e-4951`. A decimal no `long double` holds (`1e-5000`, `1e5000`) is `ERR timeout is not a float or out of range`, `inf` and `2e308` are `ERR timeout is out of range`, and `0` waits for ever. A negative timeout of any size is `ERR timeout is negative`. Before 1.3, `1e-343` was read as 0 and waited for ever.

```
> BZMPOP 1e-343 1 zq MIN
(nil)
```
