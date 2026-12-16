---
title: "CMS.INITBYPROB"
description: "Makes an empty Count-min sketch at key, sized from how far its counts may be too high, and how likely that is."
version: "1.3"
command: "CMS.INITBYPROB"
syntax: "CMS.INITBYPROB key error probability"
group: "count-min-sketch"
since: "1.3.0"
arity: 4
flags: ["fast", "write"]
acl_categories: ["cms", "fast", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CMS.INITBYPROB key error probability
```

**Available since:** 1.3.0 · **ACL categories:** `@cms`, `@fast`, `@write`
<!-- generated: end -->
Makes an empty Count-min sketch at `key`, sized from how far its counts may be too high, and how likely that is. See [Count-min sketches](../guides/probabilistic.md#count-min-sketches).

## Arguments

| Argument | Meaning |
|---|---|
| `error` | How far a count may exceed the truth, as a fraction of the total of all increments, above 0 and below 1. The sketch has `ceil(2 / error)` counters in a row. |
| `probability` | The chance that a count exceeds that bound, above 0 and below 1. The sketch has `ceil(log10(probability) / log10(0.5))` rows: a probability of 0.01 gives 7. |

With an `error` of 0.001 and a `probability` of 0.01, a count is within 0.1% of everything added except in one query in a hundred.

## Reply

- `OK`.

## Errors

- `CMS: key already exists`, if `key` holds a value of any type.
- `CMS: invalid overestimation value`, for an `error` out of range, and `CMS: invalid prob value` for a `probability` out of range.
- `CMS: sketch is too large (at most 134217728 counters and 65536 rows)`.
- `OOM`, if the sketch does not fit under `maxmemory` after eviction.

## Examples

```
> CMS.INITBYPROB hits 0.001 0.01
OK
> CMS.INFO hits
1) width
2) (integer) 2000
3) depth
4) (integer) 7
5) count
6) (integer) 0
> CMS.INITBYPROB bad 0 0.5
(error) CMS: invalid overestimation value
> CMS.INITBYPROB bad 0.5 1
(error) CMS: invalid prob value
```
