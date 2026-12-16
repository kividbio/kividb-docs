---
title: "CLUSTER MIGRATION"
description: "Moves whole slot ranges to this node from the master that owns them, in the background: Redis 8.4's atomic slot migration."
version: "1.3"
command: "CLUSTER MIGRATION"
syntax: "CLUSTER MIGRATION IMPORT start-slot end-slot [start-slot end-slot ...]\nCLUSTER MIGRATION STATUS [ID task-id | ALL]\nCLUSTER MIGRATION CANCEL <ID task-id | ALL>"
group: "cluster"
since: "1.1.0"
history: []
container: "CLUSTER"
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CLUSTER MIGRATION IMPORT start-slot end-slot [start-slot end-slot ...]
CLUSTER MIGRATION STATUS [ID task-id | ALL]
CLUSTER MIGRATION CANCEL <ID task-id | ALL>
```

**Available since:** 1.1.0
<!-- generated: end -->
Moves whole slot ranges to this node from the master that owns them, in the background: Redis 8.4's atomic slot migration. Run on the node that is to receive them.

| Form | Effect |
|---|---|
| `IMPORT start-slot end-slot ...` | Starts a task for the ranges, which must all belong to one other master. Returns the task's ID at once. |
| `STATUS [ID task-id \| ALL]` | The tasks this node knows of, as destination (`operation` `import`) or source (`migrate`). |
| `CANCEL <ID task-id \| ALL>` | Cancels them, and returns how many. The source keeps the slots and the destination drops what it had received. |

The source sends a snapshot of the slots' keys, then the writes that arrive for them meanwhile. When the destination is less than `cluster-slot-migration-handoff-max-lag-bytes` behind, the source pauses writes, sends the rest, and the destination takes the slots. Clients get no `ASK` and no `TRYAGAIN`; only, at the end, the `MOVED` that says where the slots are now. Every acknowledged write is kept, and none is applied twice.

During the handoff every write to the source waits, not only those for the slots that move: `write_pause_ms` in `STATUS` says how long. If the pause would last longer than `cluster-slot-migration-write-pause-timeout`, the attempt is abandoned and tried again.

The source sends the keys in rounds, each of at most 1,024 keys or 4 ms of work, and serves its other clients between rounds. `capture_pause_ms` in `STATUS` is the longest time one round held writes, and `write_pause_ms` the time writes were held for the hand-over. The destination takes the slots only once its own append-only file and its replicas hold what it received, for up to half of `cluster-slot-migration-write-pause-timeout` (at least 100 ms, at most 2 s); if they are not caught up by then, the attempt is given up, `takeover_refused` on the destination says why, and the source takes writes again. A slot that is being moved key by key (`CLUSTER SETSLOT ... MIGRATING` or `IMPORTING`) is not moved by this command, and the other way round. While the source hands slots over, and for three heartbeats after, [`CLUSTER BUMPEPOCH`](cluster-bumpepoch.md) on it is refused.

Moving 1 GB held in one slot, the longest time the source held a write was 4 ms for hashes, sets, sorted sets and lists, and 119 ms for strings. See [Cluster](../guides/cluster.md#how-long-writes-wait).

## Reply

- `IMPORT`: the task ID; `ERR I already own slot slot`.
- `STATUS`: per task, `id`, `slots`, `source`, `dest`, `operation`, `state` (`in_progress`, `completed`, `failed` or `canceled`), `last_error`, `retries`, `create_time`, `start_time`, `end_time`, `write_pause_ms`, `capture_pause_ms` and, on the destination, `takeover_refused` (empty when the last takeover was not refused).
- `STATUS ID task-id` with an ID that is not known: an empty array. `CANCEL ALL` with no task: `0`.
- `ERR Invalid or out of range slot` for a slot outside 0 to 16383.
- `CANCEL`: the number of tasks cancelled.

## Examples

```
> CLUSTER MIGRATION IMPORT 8192 8291
"87cf25c0e5b2e4c8819830e481a53825c07f6e48"
> CLUSTER MIGRATION STATUS
1)  1) "id"
    2) "87cf25c0e5b2e4c8819830e481a53825c07f6e48"
    3) "slots"
    4) "8192-8291"
    5) "source"
    6) "2e3eefa800e802047f92cb529ac5d1424daebb27"
    7) "dest"
    8) "b2744aeada9b56dd000f101f31447a33a15c9b08"
    9) "operation"
   10) "import"
   11) "state"
   12) "completed"
   ...
```
