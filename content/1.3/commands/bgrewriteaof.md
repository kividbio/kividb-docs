---
title: "BGREWRITEAOF"
description: "Rewrites the append-only file in the background, as the shortest file that rebuilds the dataset."
version: "1.3"
command: "BGREWRITEAOF"
syntax: "BGREWRITEAOF"
group: "server"
since: "1.1.0"
arity: 1
flags: ["admin"]
acl_categories: ["admin", "dangerous", "slow"]
history: [{"release": "1.2.1", "change": "acl categories: removed server"}]
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
BGREWRITEAOF
```

**Available since:** 1.1.0 · **ACL categories:** `@admin`, `@dangerous`, `@slow`

**History:**

- 1.2.1: acl categories: removed server
<!-- generated: end -->
Rewrites the append-only file in the background, as the shortest file that rebuilds the dataset.

The file is also rewritten on its own as it grows ([`auto-aof-rewrite-percentage`](../reference/configuration.md#auto-aof-rewrite-percentage)), whether it was on when the server started or turned on with `CONFIG SET appendonly yes`. Before 1.2, a file turned on with `CONFIG SET` was rewritten only by this command until the server restarted.

A rewrite saves a snapshot to `dump.kdb` as well, and moves [`LASTSAVE`](lastsave.md).

A `BGREWRITEAOF` sent while another checkpoint runs is served by one more rewrite after it, however many are sent meanwhile. Checkpoints, the snapshots and rewrites of the append-only file, run one at a time; one has the persistence files to itself until it has finished. Since 1.1.3: before it, checkpoints that overlapped could lose acknowledged writes or bring deleted keys back. See [Persistence](../guides/persistence.md).

A script cannot run it: it is refused with `ERR This Redis command is not allowed from script`, as in Redis. Before 1.2, a script could.

A new log opens with a `KIVIDB.AOF-OLD-LOG-END` record that says the old one is complete, so a start-up replays the old log before the new one only when it is whole ([Persistence](../guides/persistence.md#the-old-log-is-complete-before-the-new-one-is-replayed)). `INFO persistence` shows `aof_current_rewrite_time_sec` while the rewrite runs.

## Reply

- A status reply.
- `ERR AOF is not enabled`.
