---
title: "HOTKEYS START"
description: "Starts a session that tracks, per key, the metrics named: CPU (CPU time) and NET (network bytes)."
version: "1.3"
command: "HOTKEYS START"
syntax: "HOTKEYS START METRICS count [CPU] [NET] [COUNT k] [DURATION seconds] [SAMPLE ratio] [SLOTS count slot [slot ...]]"
group: "observability"
since: "1.1.0"
history: []
container: "HOTKEYS"
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
HOTKEYS START METRICS count [CPU] [NET] [COUNT k] [DURATION seconds] [SAMPLE ratio] [SLOTS count slot [slot ...]]
```

**Available since:** 1.1.0
<!-- generated: end -->
Starts a session that tracks, per key, the metrics named: `CPU` (CPU time) and `NET` (network bytes). `METRICS count` is how many metrics follow.

## Options

| Option | Effect |
|---|---|
| `COUNT k` | How many keys to report per metric. |
| `DURATION seconds` | Stop the session by itself after this long. |
| `SAMPLE ratio` | Track one command in `ratio`, to cost less. |
| `SLOTS count slot ...` | Track only keys in these hash slots. |

## Examples

```
> HOTKEYS START METRICS 2 CPU NET COUNT 3
OK
```

## Number arguments

`COUNT` is read as Redis reads an integer, since 1.3: `+5`, `007`, `-0`, a number with a space around it and `1.0` are refused with `ERR COUNT must be between 1 and 1000`, and the command does nothing. Before 1.3, some of these were taken as numbers.

```
> HOTKEYS START METRICS 1 CPU COUNT +1
(error) ERR COUNT must be between 1 and 1000
```
