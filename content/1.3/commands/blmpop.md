---
title: "BLMPOP"
description: "LMPOP that waits until one of the lists has an element, or timeout seconds have passed."
version: "1.3"
command: "BLMPOP"
syntax: "BLMPOP timeout numkeys key [key ...] LEFT|RIGHT [COUNT count]"
group: "list"
since: "1.1.0"
arity: -5
flags: ["blocking", "movablekeys", "write"]
acl_categories: ["blocking", "list", "slow", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
BLMPOP timeout numkeys key [key ...] LEFT|RIGHT [COUNT count]
```

**Available since:** 1.1.0 · **ACL categories:** `@blocking`, `@list`, `@slow`, `@write`
<!-- generated: end -->
[`LMPOP`](lmpop.md) that waits until one of the lists has an element, or `timeout` seconds have passed.

## Reply

- A two-element array: the key popped from, and the elements.
- `nil` if the timeout passed.

## Examples

```
> RPUSH b2 1 2
(integer) 2
> BLMPOP 1 2 b0 b2 LEFT COUNT 3
1) "b2"
2) 1) "1"
   2) "2"
```

## Timeouts

A positive timeout too small for a double, such as `1e-343`, waits 1 millisecond and answers nil, as in Redis, which reads the timeout as a `long double`; down to about `1e-4951`. A decimal no `long double` holds (`1e-5000`, `1e5000`) is `ERR timeout is not a float or out of range`, `inf` and `2e308` are `ERR timeout is out of range`, and `0` waits for ever. A negative timeout of any size is `ERR timeout is negative`. Before 1.3, `1e-343` was read as 0 and waited for ever.

```
> BLMPOP 1e-343 1 bq LEFT
(nil)
```
