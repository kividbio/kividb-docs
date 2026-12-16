---
title: "HSCAN"
description: "Goes through the fields of the hash at key a page at a time, as SCAN goes through keys."
version: "1.3"
command: "HSCAN"
syntax: "HSCAN key cursor [MATCH pattern] [COUNT count] [NOVALUES]"
group: "hash"
since: "1.1.0"
arity: -3
flags: ["readonly"]
acl_categories: ["hash", "read", "slow"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
HSCAN key cursor [MATCH pattern] [COUNT count] [NOVALUES]
```

**Available since:** 1.1.0 · **ACL categories:** `@hash`, `@read`, `@slow`
<!-- generated: end -->
Goes through the fields of the hash at `key` a page at a time, as [`SCAN`](scan.md) goes through keys. Start with cursor `0` and call again with the cursor each reply gives, until it gives `0`.

A hash small enough to be kept as a packed list is returned whole, with cursor `0`, whatever `COUNT` says. On a key that does not exist the reply is cursor `0` and an empty array, whatever the options say: the key is looked up before the options are read, and the first fault is the one reported. On a key that exists, `COUNT 0` is `ERR syntax error` and `COUNT +3`, `03` and `-0` are `ERR value is not an integer or out of range`; before 1.3 a nonexistent key with `COUNT 0` was a syntax error. `HSCAN` of a large hash reads only its page.

## Options

| Option | Effect |
|---|---|
| `MATCH pattern` | Return only fields matching a glob-style pattern. |
| `COUNT count` | How many fields to look at a call: a hint. |
| `NOVALUES` | Return field names only. |

## Reply

- A two-element array: the next cursor, and a flat array of fields and values (or fields only, with `NOVALUES`).

## Examples

```
> HSET h a 1 b 2 c 3
(integer) 3
> HSCAN h 0
1) "0"
2) 1) "a"
   2) "1"
   3) "b"
   4) "2"
   5) "c"
   6) "3"
> HSCAN h 0 MATCH a* NOVALUES
1) "0"
2) 1) "a"
```
