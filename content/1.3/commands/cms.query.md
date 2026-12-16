---
title: "CMS.QUERY"
description: "Gives the counts of items in the Count-min sketch at key."
version: "1.3"
command: "CMS.QUERY"
syntax: "CMS.QUERY key item [item ...]"
group: "count-min-sketch"
since: "1.3.0"
arity: -3
flags: ["readonly"]
acl_categories: ["cms", "read", "slow"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CMS.QUERY key item [item ...]
```

**Available since:** 1.3.0 · **ACL categories:** `@cms`, `@read`, `@slow`
<!-- generated: end -->
Gives the counts of items in the Count-min sketch at `key`.

An item's count is the least of its counters, so it is never below what was added to the item, and can be above it when the item shares all its counters with others. An item that was never added is `0` unless it shares every counter.

## Reply

An array with one count for each item. A command may visit at most 250,000 counters (items times depth); a larger one is refused before it starts with `CMS: command reached the per-command limit; send fewer items per command`.

## Errors

- `CMS: key does not exist`.
- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

```
> CMS.INITBYDIM hits 2000 5
OK
> CMS.INCRBY hits /home 5 /about 1
1) (integer) 5
2) (integer) 1
> CMS.QUERY hits /home /about /other
1) (integer) 5
2) (integer) 1
3) (integer) 0
> CMS.QUERY nokey /home
(error) CMS: key does not exist
```
