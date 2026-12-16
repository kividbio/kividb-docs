---
title: "HINCRBYFLOAT"
description: "Adds increment, a floating-point number, to the value of field in the hash at key."
version: "1.3"
command: "HINCRBYFLOAT"
syntax: "HINCRBYFLOAT key field increment"
group: "hash"
since: "1.1.0"
arity: 4
flags: ["fast", "write"]
acl_categories: ["fast", "hash", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
HINCRBYFLOAT key field increment
```

**Available since:** 1.1.0 · **ACL categories:** `@fast`, `@hash`, `@write`
<!-- generated: end -->
Adds `increment`, a floating-point number, to the value of `field` in the hash at `key`. A nonexistent field counts as `0`.

The sum is worked out in `long double`, as for [`INCRBYFLOAT`](incrbyfloat.md): `0.1` plus `0.2` is `0.3`. The command goes to replicas and the append-only file as the value it left, as `HSETEX key KEEPTTL FIELDS 1 field value`, as Redis 8.10 sends it, so a replica or a replay does not add again, and the field keeps its time to live. Before 1.3 it was sent as typed, and a replica or an AOF replay ran the addition again.

## Reply

- The value after the increment, as a bulk string.

## Examples

```
> HINCRBYFLOAT u score 1.5
"1.5"
> HINCRBYFLOAT u score 0.25
"1.75"
> HSET hf a 0.1
(integer) 1
> HINCRBYFLOAT hf a 0.2
"0.3"
```
