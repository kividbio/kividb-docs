---
title: "TS.MRANGE"
description: "Runs TS.RANGE over every time series whose labels match the FILTER, and returns each with its samples."
version: "1.3"
command: "TS.MRANGE"
syntax: "TS.MRANGE fromTimestamp toTimestamp [LATEST] [FILTER_BY_TS ts ...] [FILTER_BY_VALUE min max] [WITHLABELS | SELECTED_LABELS label ...] [COUNT count] [[ALIGN value] AGGREGATION agg[,agg ...] bucketDuration] [EXCLUDEEMPTY] FILTER <filters> [GROUPBY label REDUCE reducer]"
group: "time-series"
since: "1.1.0"
arity: -1
flags: []
acl_categories: ["read", "slow", "timeseries"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
TS.MRANGE fromTimestamp toTimestamp [LATEST] [FILTER_BY_TS ts ...] [FILTER_BY_VALUE min max] [WITHLABELS | SELECTED_LABELS label ...] [COUNT count] [[ALIGN value] AGGREGATION agg[,agg ...] bucketDuration] [EXCLUDEEMPTY] FILTER <filters> [GROUPBY label REDUCE reducer]
```

**Available since:** 1.1.0 · **ACL categories:** `@read`, `@slow`, `@timeseries`
<!-- generated: end -->
Runs [`TS.RANGE`](ts.range.md) over every time series whose labels match the `FILTER`, and returns each with its samples. It takes `TS.RANGE`'s options, and also:

| Option | Effect |
|---|---|
| `WITHLABELS` | Give each series' labels. |
| `SELECTED_LABELS label ...` | Give only these labels. |
| `GROUPBY label REDUCE reducer` | Merge the series that share a value of `label` into one, with `reducer` (`sum`, `min`, `max`, `avg`, `count` and the others). |
| `EXCLUDEEMPTY` | Leave out series with no samples in the range (Redis 8.10). |

`FILTER` takes one or more label conditions:

| Condition | Matches series where |
|---|---|
| `l=v` | label `l` is `v` |
| `l!=v` | label `l` is not `v`, or is absent |
| `l=` | label `l` is absent |
| `l!=` | label `l` is present |
| `l=(v1,v2)` | label `l` is one of these |
| `l!=(v1,v2)` | label `l` is none of these, or is absent |

Under RESP2 a value is written as RedisTimeSeries writes it: a value below 1, a value from 2^56, and a value from 2^52 that ends in a zero come with an exponent (`1E-1`, `1E21`, `5.72150878466141E15`), and an infinite sum is `Infinity`. Whole numbers and other values are as before (`23`, `22.5`). Under RESP3 the value is a double, as before. Before 1.3, RESP2 gave `0.1`, `1000000000000000000000` and `inf`.

## Reply

- An array with, per series: its key, its labels (empty unless asked for), and its samples.
- `ERR FILTER is required for TS.MRANGE/MREVRANGE` without a `FILTER`.
- `ERR wrong number of arguments for TS.MRANGE/MREVRANGE` with fewer than four arguments.

## Examples

```
> TS.CREATE temp:1 LABELS kind temp room kitchen
OK
> TS.CREATE temp:2 LABELS kind temp room hall
OK
> TS.MADD temp:1 1000 21 temp:1 4000 23 temp:2 3000 16
1) (integer) 1000
2) (integer) 4000
3) (integer) 3000
> TS.MRANGE - + AGGREGATION max 10000 FILTER kind=temp GROUPBY kind REDUCE max
1) 1) "kind=temp"
   2) (empty array)
   3) 1) 1) (integer) 0
         2) 23
```

With `WITHLABELS`, each series' labels come in the order they were given when it was made; before 1.3 the order could differ from one server process to the next.
