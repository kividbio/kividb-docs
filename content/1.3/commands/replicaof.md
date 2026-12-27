---
title: "REPLICAOF"
description: "Makes the server a replica of the master at host port, or, with NO ONE, a master."
version: "1.3"
command: "REPLICAOF"
syntax: "REPLICAOF host port | NO ONE"
group: "server"
since: "1.1.0"
arity: 3
flags: ["admin"]
acl_categories: ["admin", "dangerous", "slow"]
history: [{"release": "1.2.1", "change": "acl categories: removed server"}]
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
REPLICAOF host port | NO ONE
```

**Available since:** 1.1.0 · **ACL categories:** `@admin`, `@dangerous`, `@slow`

**History:**

- 1.2.1: acl categories: removed server
<!-- generated: end -->
Makes the server a replica of the master at `host port`, or, with `NO ONE`, a master. It is refused in cluster mode, where [`CLUSTER REPLICATE`](cluster-replicate.md) does it.

KiviDB does not chain replicas: give a replica's address, and the link does not come up, `ROLE` says `connect`, and the log says `this server is a replica, and KiviDB does not chain replicas`. Replicate every replica from the master. A master made a replica disconnects the replicas it had. Before 1.2, a replica accepted replicas of its own, sent them its data once and not the writes after, while their `ROLE` said `connected`.

A server made a replica keeps its data until the full copy is loaded. After a restart a replica carries on from where it was, from `dump.kdb.repl` ([Persistence](../guides/persistence.md#the-replication-point-across-a-restart)). While its link to its master is down, a replica answers most commands with `MASTERDOWN` if `replica-serve-stale-data` is `no` ([Replication](../guides/replication.md#what-a-replica-serves)). [Sentinel](../guides/sentinel.md) uses this command to fail over.

Since 1.3.1, `REPLICAOF host port` inside `MULTI`/`EXEC` answers an error (`ERR` and the reason) while a full sync is putting a dataset in place on the node, and leaves the node as it was: send it again outside the transaction, or later. `REPLICAOF NO ONE` inside `MULTI`/`EXEC` while a full sync or a save runs answers `OK` at once, and the promotion completes when the full sync or the save is done; see [Replication](../guides/replication.md#promoting-a-replica). Outside a transaction, each of these waits for the full sync or the save.

## Examples

```
> REPLICAOF NO ONE
OK
```
