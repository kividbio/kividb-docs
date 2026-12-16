---
title: "SCAN"
description: "Goes through the keys of the current database a page at a time."
version: "1.3"
command: "SCAN"
syntax: "SCAN cursor [MATCH pattern] [COUNT count] [TYPE type]"
group: "generic"
since: "1.1.0"
arity: -2
flags: []
acl_categories: ["keyspace", "read", "slow"]
history: [{"release": "1.2.1", "change": "acl categories: removed generic"}]
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
SCAN cursor [MATCH pattern] [COUNT count] [TYPE type]
```

**Available since:** 1.1.0 · **ACL categories:** `@keyspace`, `@read`, `@slow`

**History:**

- 1.2.1: acl categories: removed generic
<!-- generated: end -->
Goes through the keys of the current database a page at a time. Start with cursor `0`, and call again with the cursor each reply gives, until it gives `0`.

## Options

| Option | Effect |
|---|---|
| `MATCH pattern` | Return only keys matching a glob-style pattern, as [`KEYS`](keys.md) takes. |
| `COUNT count` | How many keys to look at a call: a hint, 10 by default. |
| `TYPE type` | Return only keys of this type, as [`TYPE`](type.md) names them. |

A key that exists for the whole scan is returned at least once, whatever is added or deleted meanwhile: a cursor is a position in a stable order of key hashes.

Cursors from KiviDB 1.0.4 or earlier are not valid. A cursor is read as Redis reads one: a non-negative integer, also with a sign or leading zeros (`+0`, `00` and `-0` start a scan); `-1` is `ERR invalid cursor`.

`COUNT` is read as Redis reads an integer: `+3`, `03` and `-0` are `ERR value is not an integer or out of range`, and `COUNT 0` is `ERR syntax error`. `NOVALUES` belongs to [`HSCAN`](hscan.md): here it is `ERR NOVALUES option can only be used in HSCAN`. Before 1.3, `COUNT +3` and its like were taken as numbers.

A walk with a large `COUNT` over a big keyspace takes 30 to 40 percent less time since 1.3, and holds up the connections beside it that much less; `SCAN` does not stop other connections while a script runs beside others.

## Reply

A two-element array: the next cursor, and the keys of this page.

## Examples

```
> MSET user:1 a user:2 b order:1 c
OK
> SCAN 0 MATCH user:* COUNT 100
1) "0"
2) 1) "user:2"
   2) "user:1"
> LPUSH lst x
(integer) 1
> SCAN 0 TYPE list
1) "0"
2) 1) "lst"
> SCAN 0 COUNT 0
(error) ERR syntax error
> SCAN 0 COUNT +3
(error) ERR value is not an integer or out of range
> SCAN 0 NOVALUES
(error) ERR NOVALUES option can only be used in HSCAN
```
