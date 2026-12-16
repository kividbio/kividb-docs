---
title: "ZINCRBY"
description: "Adds increment to the score of member in the sorted set at key."
version: "1.3"
command: "ZINCRBY"
syntax: "ZINCRBY key increment member"
group: "sorted-set"
since: "1.1.0"
arity: 4
flags: ["fast", "write"]
acl_categories: ["fast", "sortedset", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
ZINCRBY key increment member
```

**Available since:** 1.1.0 · **ACL categories:** `@fast`, `@sortedset`, `@write`
<!-- generated: end -->
Adds `increment` to the score of `member` in the sorted set at `key`. A nonexistent member is added with `increment` as its score.

## Reply

- The new score, as a bulk string.

## Examples

```
> ZADD z 2 b
(integer) 1
> ZINCRBY z 2.5 b
"4.5"
> ZINCRBY z 1 new
"1"
```

Increments and scores are read as Redis 8.10 reads them: a number past the range of a double is infinite (`2e308` is `inf`), one too small for a double and not for a `long double` (`1e-400`) is refused with `ERR value is not a valid float`, a hexadecimal number is taken exactly (`0x10` is 16), and a new member's increment of `-0` replies `-0` while its score is kept as `0`. Before 1.3, `1e-400` was stored as 0 and `2e308` was refused.

```
> ZINCRBY z -0 fresh
"-0"
> ZSCORE z fresh
"0"
```
