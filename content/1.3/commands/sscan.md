---
title: "SSCAN"
description: "Goes through the members of the set at key a page at a time, as SCAN goes through keys."
version: "1.3"
command: "SSCAN"
syntax: "SSCAN key cursor [MATCH pattern] [COUNT count]"
group: "set"
since: "1.1.0"
arity: -3
flags: ["readonly"]
acl_categories: ["read", "set", "slow"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
SSCAN key cursor [MATCH pattern] [COUNT count]
```

**Available since:** 1.1.0 · **ACL categories:** `@read`, `@set`, `@slow`
<!-- generated: end -->
Goes through the members of the set at `key` a page at a time, as [`SCAN`](scan.md) goes through keys. Start with cursor `0`, and call again with the cursor each reply gives, until it gives `0`.

A set of integers or a small one kept as a packed list is returned whole, with cursor `0`, whatever `COUNT` says. On a key that does not exist the reply is cursor `0` and an empty array, whatever the options say: the key is looked up before the options are read, and the first fault is the one reported. On a key that exists, `COUNT 0` is `ERR syntax error`, `COUNT +3`, `03` and `-0` are `ERR value is not an integer or out of range`, and `NOVALUES` is `ERR NOVALUES option can only be used in HSCAN`; before 1.3 a nonexistent key with `COUNT 0` was a syntax error. `SSCAN` of a large set reads only its page.

## Options

| Option | Effect |
|---|---|
| `MATCH pattern` | Return only members matching a glob-style pattern. |
| `COUNT count` | How many members to look at a call: a hint. |

## Reply

- A two-element array: the next cursor, and the members of this page.

## Examples

```
> SADD x b c d
(integer) 3
> SSCAN x 0
1) "0"
2) 1) "d"
   2) "c"
   3) "b"
> SSCAN x 0 MATCH b*
1) "0"
2) 1) "b"
```
