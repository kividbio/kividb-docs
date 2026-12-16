---
title: "XADD"
description: "Appends an entry, a set of field-value pairs, to the stream at key."
version: "1.3"
command: "XADD"
syntax: "XADD key [NOMKSTREAM] [KEEPREF | DELREF | ACKED] [IDMPAUTO producer-id | IDMP producer-id idempotent-id] [MAXLEN|MINID [=|~] threshold [LIMIT count]] *|id field value [...]"
group: "stream"
since: "1.1.0"
arity: -5
flags: ["fast", "write"]
acl_categories: ["fast", "stream", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
XADD key [NOMKSTREAM] [KEEPREF | DELREF | ACKED] [IDMPAUTO producer-id | IDMP producer-id idempotent-id] [MAXLEN|MINID [=|~] threshold [LIMIT count]] *|id field value [...]
```

**Available since:** 1.1.0 · **ACL categories:** `@fast`, `@stream`, `@write`
<!-- generated: end -->
Appends an entry, a set of field-value pairs, to the stream at `key`. A nonexistent key is created, unless `NOMKSTREAM` is given.

Every entry has an ID, `milliseconds-sequence`, and IDs only go up. `*` lets the server pick the ID from its clock; `ms-*` picks the next sequence for that millisecond; an explicit ID must be greater than the stream's last.

## Options

| Option | Effect |
|---|---|
| `NOMKSTREAM` | Do not create the stream if it does not exist. |
| `MAXLEN [=\|~] n`, `MINID [=\|~] id` | Then trim the stream as [`XTRIM`](xtrim.md) does. |
| `LIMIT count` | With `~`, remove at most `count` entries trimming. |
| `KEEPREF`, `DELREF`, `ACKED` | What trimming does with entries consumer groups still reference, as for [`XDELEX`](xdelex.md). |
| `IDMP producer-id idempotent-id` | Add the entry once: a retry with the same producer and idempotent ID adds nothing and replies with the first entry's ID (Redis 8.6). |
| `IDMPAUTO producer-id` | The same, with the entry's content as its idempotent ID. |

A retry that `IDMP` drops is propagated, under the ID of the entry it repeats, so a replica, or a replay of the append-only file, counts it in `iids-duplicates` of [`XINFO STREAM`](xinfo-stream.md) and adds nothing; the count survives a restart. Before 1.3 a replica never counted one, and the count started again after a replay. A replica of 1.2 that gets such a retry from a 1.3 master logs a warning for it and carries on; only its count stays behind.

Inside `MULTI`/`EXEC` or a script, `*` takes the time the transaction or script began, as Redis does, so the entries of one transaction come with the same milliseconds and the next sequence numbers (`...209-0`, `...209-1`). The ID still never goes back: when that time is not past the stream's last ID, the next ID is the next sequence number after the last. Before 1.3, each `XADD` read the clock again.

How long, and how many, idempotent IDs are remembered per producer is set by `stream-idmp-duration` and `stream-idmp-maxsize`, or per stream with [`XCFGSET`](xcfgset.md).

## Reply

- The entry's ID.
- `nil` with `NOMKSTREAM` when the key does not exist.
- `ERR The ID specified in XADD is equal or smaller than the target stream top item` for an ID that is not greater than the last.

## Examples

```
> XADD s 1-1 temp 20
"1-1"
> XADD s 2-0 temp 22 hum 50
"2-0"
> XADD s 3-* temp 23
"3-0"
> XADD s 1-5 temp 1
(error) ERR The ID specified in XADD is equal or smaller than the target stream top item
> XADD i IDMP p1 req-1 * amount 10
"1792966338089-0"
> XADD i IDMP p1 req-1 * amount 10
"1792966338089-0"
> XLEN i
(integer) 1
```

In a transaction, three `XADD *` get one millisecond:

```
> MULTI
OK
> XADD tx * a 1
QUEUED
> XADD tx * a 2
QUEUED
> XADD tx * a 3
QUEUED
> EXEC
1) "1797394000209-0"
2) "1797394000209-1"
3) "1797394000209-2"
```

## Number arguments

The threshold after `MAXLEN` and the number after `LIMIT` are read as Redis reads an integer, since 1.3: `+5`, `007`, `-0`, a number with a space around it and `1.0` are refused with `ERR value is not an integer or out of range`, and the command does nothing. Before 1.3, some of these were taken as numbers.

```
> XADD xs MAXLEN +5 * a 1
(error) ERR value is not an integer or out of range
```
