---
title: "TDIGEST.MAX"
description: "Gives the largest value added to the t-digest at key."
version: "1.3"
command: "TDIGEST.MAX"
syntax: "TDIGEST.MAX key"
group: "t-digest"
since: "1.3.0"
arity: 2
flags: ["fast", "readonly"]
acl_categories: ["fast", "read", "tdigest"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
TDIGEST.MAX key
```

**Available since:** 1.3.0 · **ACL categories:** `@fast`, `@read`, `@tdigest`
<!-- generated: end -->
Gives the largest value added to the t-digest at `key`. The answer is exact: the digest keeps the extremes.

## Reply

- The value, as a bulk string in RESP2 and a double in RESP3; `nan` for an empty digest.

## Errors

- `ERR T-Digest: key does not exist`.
- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

```
> TDIGEST.CREATE latency
OK
> TDIGEST.MAX latency
"nan"
> TDIGEST.ADD latency 42 7.5 100
OK
> TDIGEST.MAX latency
"100"
```
