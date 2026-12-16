---
title: "TS.MGET"
description: "Returns the newest sample of every time series whose labels match the FILTER (see TS.MRANGE for conditions)."
version: "1.3"
command: "TS.MGET"
syntax: "TS.MGET [LATEST] [WITHLABELS | SELECTED_LABELS label ...] FILTER <filters>"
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
TS.MGET [LATEST] [WITHLABELS | SELECTED_LABELS label ...] FILTER <filters>
```

**Available since:** 1.1.0 · **ACL categories:** `@read`, `@slow`, `@timeseries`
<!-- generated: end -->
Returns the newest sample of every time series whose labels match the `FILTER` (see [`TS.MRANGE`](ts.mrange.md) for conditions). `WITHLABELS` or `SELECTED_LABELS` adds the labels.

Under RESP2 a value is written as RedisTimeSeries writes it: a value below 1, a value from 2^56, and a value from 2^52 that ends in a zero come with an exponent (`1E-1`, `1E21`, `5.72150878466141E15`), and an infinite sum is `Infinity`. Whole numbers and other values are as before (`23`, `22.5`). Under RESP3 the value is a double, as before. Before 1.3, RESP2 gave `0.1`, `1000000000000000000000` and `inf`.

## Reply

- An array with, per series: its key, its labels (empty unless asked for), and its newest sample.

## Examples

```
> TS.MGET FILTER kind=temp
1) 1) "temp:1"
   2) (empty array)
   3) 1) (integer) 5000
      2) 24
2) 1) "temp:2"
   2) (empty array)
   3) 1) (integer) 5000
      2) 17
```

With `WITHLABELS`, each series' labels come in the order they were given when it was made; before 1.3 the order could differ from one server process to the next.
