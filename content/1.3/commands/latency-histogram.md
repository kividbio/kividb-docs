---
title: "LATENCY HISTOGRAM"
description: "Returns, for each command named, or every command called, its number of calls and how many of them took less than each power of two of microseconds."
version: "1.3"
command: "LATENCY HISTOGRAM"
syntax: "LATENCY HISTOGRAM [command ...]"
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
LATENCY HISTOGRAM [command ...]
```

**Available since:** 1.1.0
<!-- generated: end -->
Returns, for each command named, or every command called, its number of calls and how many of them took less than each power of two of microseconds. Under RESP3 the reply is a map.

## Examples

```
> SET a 1
OK
> GET a
"1"
> LATENCY HISTOGRAM GET SET
1) "get"
2) 1) "calls"
   2) (integer) 1
   3) "histogram_usec"
   4) 1) (integer) 4
      2) (integer) 1
3) "set"
4) 1) "calls"
   2) (integer) 1
   3) "histogram_usec"
   4) 1) (integer) 128
      2) (integer) 1
> LATENCY HISTOGRAM nosuch
(empty array)
```

Each bucket's key is a power of two of microseconds, and its value the number of calls that took that long or less, so the counts only grow along the list and the last equals `calls`. Only the buckets up to the slowest call are listed. A command nobody has called, or a name that is no command's, is left out.
