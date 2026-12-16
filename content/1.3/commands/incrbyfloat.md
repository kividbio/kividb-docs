---
title: "INCRBYFLOAT"
description: "Adds increment, a floating-point number, to the number stored at key."
version: "1.3"
command: "INCRBYFLOAT"
syntax: "INCRBYFLOAT key increment"
group: "string"
since: "1.1.0"
arity: 3
flags: ["fast", "write"]
acl_categories: ["fast", "string", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
INCRBYFLOAT key increment
```

**Available since:** 1.1.0 · **ACL categories:** `@fast`, `@string`, `@write`
<!-- generated: end -->
Adds `increment`, a floating-point number, to the number stored at `key`. A key that does not exist counts as `0`. Exponents are accepted (`5.0e3`). The result is stored as a string, without trailing zeros.

The sum is worked out as Redis works it out on x86-64: both numbers are read as 80-bit `long double`, added in that format, and the sum is written with 17 places, the zeros at the end left out. So `0.1` plus `0.2` is `0.3`, not `0.30000000000000004`, and the stored value, and what replicas and the append-only file get, are Redis 8.10's digit for digit. Numbers that only a `long double` holds (`1e400`) and hexadecimal ones (`0x10`) are read as Redis reads them: `INCRBYFLOAT k 1e400` is not an error, it replies with the number written out in full, over 400 digits long, and a key that holds it can be added to again. An increment beyond what a `long double` holds (`1e5000`) is `ERR value is not a valid float`, and a sum past its range `ERR increment would produce NaN or Infinity`. Before 1.3 the addition was done in a `double`.

## Reply

- The value after the increment, as a bulk string.
- `ERR value is not a valid float` if the value is not a number.
- `ERR increment would produce NaN or Infinity` if the result is not finite.

## Examples

```
> INCRBYFLOAT f 10.5
"10.5"
> INCRBYFLOAT f 0.1
"10.6"
> SET x 5.0e3
OK
> INCRBYFLOAT x 2.0e2
"5200"
> INCRBYFLOAT x inf
(error) ERR increment would produce NaN or Infinity
> SET s 0.1
OK
> INCRBYFLOAT s 0.2
"0.3"
```
