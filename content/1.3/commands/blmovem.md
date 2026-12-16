---
title: "BLMOVEM"
description: "LMOVEM that waits until source has an element, or, with EXACTLY, enough of them, or until timeout seconds have passed."
version: "1.3"
command: "BLMOVEM"
syntax: "BLMOVEM source destination LEFT|RIGHT LEFT|RIGHT timeout [<COUNT count | EXACTLY count> <OBO | BULK>]"
group: "list"
since: "1.1.0"
arity: -2
flags: ["blocking", "write"]
acl_categories: ["blocking", "list", "slow", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
BLMOVEM source destination LEFT|RIGHT LEFT|RIGHT timeout [<COUNT count | EXACTLY count> <OBO | BULK>]
```

**Available since:** 1.1.0 · **ACL categories:** `@blocking`, `@list`, `@slow`, `@write`
<!-- generated: end -->
[`LMOVEM`](lmovem.md) that waits until `source` has an element, or, with `EXACTLY`, enough of them, or until `timeout` seconds have passed.

## Reply

- An array of the elements moved.
- `nil` if the timeout passed.

## Examples

```
> BLMOVEM empty dst LEFT RIGHT 0.1
(nil)
```

## Timeouts

A positive timeout too small for a double, such as `1e-343`, waits 1 millisecond and answers nil, as in Redis, which reads the timeout as a `long double`; down to about `1e-4951`. A decimal no `long double` holds (`1e-5000`, `1e5000`) is `ERR timeout is not a float or out of range`, `inf` and `2e308` are `ERR timeout is out of range`, and `0` waits for ever. A negative timeout of any size is `ERR timeout is negative`. Before 1.3, `1e-343` was read as 0 and waited for ever.

```
> BLMOVEM a b LEFT RIGHT 1e-343
(nil)
```
