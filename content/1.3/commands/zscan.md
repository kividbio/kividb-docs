---
title: "ZSCAN"
description: "Goes through the members of the sorted set at key a page at a time, as SCAN goes through keys."
version: "1.3"
command: "ZSCAN"
syntax: "ZSCAN key cursor [MATCH pattern] [COUNT count] [NOSCORES]"
group: "sorted-set"
since: "1.1.0"
arity: -3
flags: ["readonly"]
acl_categories: ["read", "slow", "sortedset"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
ZSCAN key cursor [MATCH pattern] [COUNT count] [NOSCORES]
```

**Available since:** 1.1.0 · **ACL categories:** `@read`, `@slow`, `@sortedset`
<!-- generated: end -->
Goes through the members of the sorted set at `key` a page at a time, as [`SCAN`](scan.md) goes through keys. `MATCH pattern` filters members; `NOSCORES` leaves out the scores.

On a key that does not exist the reply is cursor `0` and an empty array, whatever the options say, so `ZSCAN key 0 MATCH * COUNT 0` on an empty set is an empty scan and not an error (Sidekiq-style code that sizes `COUNT` by `ZCARD` relies on it). The command reads the cursor, then looks the key up (`WRONGTYPE` for another type), and only then reads the options, the first fault being the one reported. On a key that exists, `COUNT 0` is `ERR syntax error`, and `COUNT` is read as Redis reads an integer: `+3`, `03` and `-0` are `ERR value is not an integer or out of range`. `NOVALUES` is for [`HSCAN`](hscan.md) only. Before 1.3, `ZSCAN` read the options first, so a key that does not exist answered `ERR syntax error`. A page is found from the cursor without copying the sorted set, which makes `ZSCAN` of a large one faster.

## Reply

- A two-element array: the next cursor, and member, score, member, score, and so on.

## Examples

```
> ZADD rr 1 a 2 b 3 c
(integer) 3
> ZSCAN rr 0
1) "0"
2) 1) "a"
   2) "1"
   3) "b"
   4) "2"
   5) "c"
   6) "3"
> ZSCAN rr 0 NOSCORES MATCH a*
1) "0"
2) 1) "a"
> ZSCAN nozset 0 MATCH * COUNT 0
1) "0"
2) (empty array)
> ZSCAN rr 0 COUNT 0
(error) ERR syntax error
> ZSCAN rr 0 COUNT +3
(error) ERR value is not an integer or out of range
```
