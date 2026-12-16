---
title: "CMS.INFO"
description: "Gives the dimensions of the Count-min sketch at key, and the total of all increments."
version: "1.3"
command: "CMS.INFO"
syntax: "CMS.INFO key"
group: "count-min-sketch"
since: "1.3.0"
arity: 2
flags: ["fast", "readonly"]
acl_categories: ["cms", "fast", "read"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CMS.INFO key
```

**Available since:** 1.3.0 · **ACL categories:** `@cms`, `@fast`, `@read`
<!-- generated: end -->
Gives the dimensions of the Count-min sketch at `key`, and the total of all increments.

## Reply

A map of three fields, as an array of name and value in RESP2:

| Field | Value |
|---|---|
| `width` | Counters in a row. |
| `depth` | Rows. |
| `count` | The sum of every increment added. A 64-bit number, which wraps as Redis's does. A merge sets it to the weighted sum of its sources'. |

## Errors

- `CMS: key does not exist`.
- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

```
> CMS.INITBYPROB hits 0.001 0.01
OK
> CMS.INCRBY hits a 3 b 4
1) (integer) 3
2) (integer) 4
> CMS.INFO hits
1) width
2) (integer) 2000
3) depth
4) (integer) 7
5) count
6) (integer) 7
> CMS.INFO nokey
(error) CMS: key does not exist
```

In RESP3 the reply is a map:

```
> CMS.INFO hits
1# width => (integer) 2000
2# depth => (integer) 7
3# count => (integer) 7
```
