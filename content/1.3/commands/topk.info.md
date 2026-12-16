---
title: "TOPK.INFO"
description: "Gives the parameters of the Top-K sketch at key."
version: "1.3"
command: "TOPK.INFO"
syntax: "TOPK.INFO key"
group: "top-k"
since: "1.3.0"
arity: 2
flags: ["fast", "readonly"]
acl_categories: ["fast", "read", "topk"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
TOPK.INFO key
```

**Available since:** 1.3.0 · **ACL categories:** `@fast`, `@read`, `@topk`
<!-- generated: end -->
Gives the parameters of the Top-K sketch at `key`.

## Reply

A map of four fields, as an array of name and value in RESP2: `k`, `width`, `depth` and `decay`. The decay is a bulk string in RESP2 and a double in RESP3.

## Errors

- `TopK: key does not exist`.
- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

```
> TOPK.RESERVE trending 3
OK
> TOPK.INFO trending
1) k
2) (integer) 3
3) width
4) (integer) 8
5) depth
6) (integer) 7
7) decay
8) "0.9"
> MEMORY USAGE trending
(integer) 2784
```

In RESP3 the reply is a map:

```
> TOPK.INFO trending
1# k => (integer) 3
2# width => (integer) 8
3# depth => (integer) 7
4# decay => (double) 0.9
```
