---
title: "TS.GET"
description: "Returns the newest sample of the time series at key."
version: "1.3"
command: "TS.GET"
syntax: "TS.GET key [LATEST]"
group: "time-series"
since: "1.1.0"
arity: -2
flags: ["readonly"]
acl_categories: ["read", "slow", "timeseries"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
TS.GET key [LATEST]
```

**Available since:** 1.1.0 · **ACL categories:** `@read`, `@slow`, `@timeseries`
<!-- generated: end -->
Returns the newest sample of the time series at `key`.

Under RESP2 a value is written as RedisTimeSeries writes it: a value below 1, a value from 2^56, and a value from 2^52 that ends in a zero come with an exponent (`1E-1`, `1E21`, `5.72150878466141E15`), and an infinite sum is `Infinity`. Whole numbers and other values are as before (`23`, `22.5`). Under RESP3 the value is a double, as before. Before 1.3, RESP2 gave `0.1`, `1000000000000000000000` and `inf`.

## Reply

- An array of the timestamp and the value.
- An empty array for a series with no samples; `nil` if the key does not exist.

## Examples

```
> TS.GET temp:1
1) (integer) 4000
2) 23
```

Values under RESP2 (`1E-1` is 0.1):

```
> TS.ADD tv 1 0.1
(integer) 1
> TS.GET tv
1) (integer) 1
2) 1E-1
> TS.ADD tv 2 1e21
(integer) 2
> TS.GET tv
1) (integer) 2
2) 1E21
```
