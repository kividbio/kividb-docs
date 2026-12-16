---
title: "ZUNIONSTORE"
description: "Stores what ZUNION would return at destination, replacing whatever was there."
version: "1.3"
command: "ZUNIONSTORE"
syntax: "ZUNIONSTORE destination numkeys key [key ...] [WEIGHTS ...] [AGGREGATE SUM|MIN|MAX|COUNT]"
group: "sorted-set"
since: "1.1.0"
arity: -4
flags: ["movablekeys", "write"]
acl_categories: ["slow", "sortedset", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
ZUNIONSTORE destination numkeys key [key ...] [WEIGHTS ...] [AGGREGATE SUM|MIN|MAX|COUNT]
```

**Available since:** 1.1.0 · **ACL categories:** `@slow`, `@sortedset`, `@write`
<!-- generated: end -->
Stores what [`ZUNION`](zunion.md) would return at `destination`, replacing whatever was there.

## Reply

- The number of members stored.

## Examples

```
> ZADD s1 1 a 2 b 3 c
(integer) 3
> ZADD s2 10 b 20 c 30 d
(integer) 3
> ZUNIONSTORE out2 2 s1 s2 AGGREGATE MIN
(integer) 4
```

Weights are read as Redis 8.10 reads them: a number past the range of a double is infinite (`2e308` is `inf`), one too small for a double and not for a `long double` (`1e-400`) is refused with `ERR weight value is not a float`, a hexadecimal number is taken exactly (`0x10` is 16), and `-0` is kept as `0`. Before 1.3, `1e-400` was stored as 0 and `2e308` was refused.

```
> ZADD w1 1 a
(integer) 1
> ZUNIONSTORE wo 1 w1 WEIGHTS 2e308
(integer) 1
> ZRANGE wo 0 -1 WITHSCORES
1) "a"
2) "inf"
> ZUNIONSTORE wo 1 w1 WEIGHTS 1e-400
(error) ERR weight value is not a float
```
