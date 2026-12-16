---
title: "LATENCY GRAPH"
description: "Draws an event's samples as a small text chart, with the highest and lowest."
version: "1.3"
command: "LATENCY GRAPH"
syntax: "LATENCY GRAPH event"
group: "observability"
since: "1.1.0"
history: []
container: "LATENCY"
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
LATENCY GRAPH event
```

**Available since:** 1.1.0
<!-- generated: end -->
Draws an event's samples as a small text chart, with the highest and lowest.

The first line gives the event, the highest and lowest sample in the chart, and the highest ever recorded for it. A rule follows, then one column for each of the event's samples, the oldest on the left, drawn from `_`, `o`, `#` and `|` to show how it compares with the highest and lowest. Under the columns, the age of each sample is written downward, in seconds (`1` over `s` is one second ago, `0` over `s` is now). The chart is the same as Redis draws.

## Reply

- The chart, as a bulk string.
- `ERR No samples for event '<event>'`: the event has none, or is no event's.

## Examples

```
> CONFIG SET latency-monitor-threshold 100
OK
> DEBUG SLEEP 0.25
OK
> DEBUG SLEEP 0.15
OK
> LATENCY GRAPH command
command - high 250 ms, low 150 ms (all time high 250 ms)
--------------------------------------------------------------------------------
#
|
|
|_

10
ss
> LATENCY GRAPH nosuch
(error) ERR No samples for event 'nosuch'
```
