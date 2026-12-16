---
title: "TS.INFO"
description: "Returns a time series' metadata: its number of samples, memory use, first and last timestamps, retention, chunk size, duplicate policy, labels, the series it is compacted from (sourceKey, nil if none…"
version: "1.3"
command: "TS.INFO"
syntax: "TS.INFO key [DEBUG]"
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
TS.INFO key [DEBUG]
```

**Available since:** 1.1.0 · **ACL categories:** `@read`, `@slow`, `@timeseries`
<!-- generated: end -->
Returns a time series' metadata: its number of samples, memory use, first and last timestamps, retention, chunk size, duplicate policy, labels, the series it is compacted from (`sourceKey`, nil if none), and its compaction rules. `sourceKey` is new in 1.2. Since 1.3 the reply ends with `ignoreMaxTimeDiff` and `ignoreMaxValDiff`, the two numbers of the series' [`IGNORE`](ts.create.md#ignore) option (`0` and `0` when it has none). The labels come in the order they were given at `TS.CREATE` or `TS.ALTER`; before 1.3 their order could differ from one server process to the next.

## Examples

```
> TS.CREATE a
OK
> TS.INFO a
 1) "totalSamples"
 2) "0"
 3) "memoryUsage"
 4) "0"
 5) "firstTimestamp"
 6) "0"
 7) "lastTimestamp"
 8) "0"
 9) "retentionTime"
10) "0"
11) "chunkSize"
12) "4096"
13) "duplicatePolicy"
14) "last"
15) "labels"
16) (empty array)
17) "sourceKey"
18) (nil)
19) "rules"
20) (empty array)
```

A series made with `IGNORE` and labels given in a chosen order:

```
> TS.CREATE ig IGNORE 10 0.5 LABELS b 2 a 1
OK
> TS.INFO ig
...
15) "labels"
16) 1) 1) "b"
       2) "2"
    2) 1) "a"
       2) "1"
17) "sourceKey"
18) (nil)
19) "rules"
20) (empty array)
21) "ignoreMaxTimeDiff"
22) "10"
23) "ignoreMaxValDiff"
24) "0.5"
```
