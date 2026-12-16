---
title: "PSYNC"
description: "Sent by a replica to its master to start or resume replication: PSYNC replication-id offset."
version: "1.3"
command: "PSYNC"
syntax: "PSYNC repl_id offset"
group: "server"
since: "1.1.0"
arity: -3
flags: ["admin"]
acl_categories: ["admin", "dangerous", "slow"]
history: [{"release": "1.2.1", "change": "acl categories: removed server"}]
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
PSYNC repl_id offset
```

**Available since:** 1.1.0 · **ACL categories:** `@admin`, `@dangerous`, `@slow`

**History:**

- 1.2.1: acl categories: removed server
<!-- generated: end -->
Sent by a replica to its master to start or resume replication: `PSYNC replication-id offset`. The master either continues from that offset, or sends a full copy of the dataset first. Not for applications.

In a cluster, a master that came back without its data answers `+LOSTDATA <node id>` to a replica that says it understands it (1.1.3 and later), so that a replica holding the data takes over rather than copy the empty dataset: see [Cluster](../guides/cluster.md#a-master-back-without-its-data). A replica answers `PSYNC` with an error, since KiviDB does not chain replicas.

A master that is stopped cleanly and started again from its append-only file resumes from the replication point it saved, and takes a new replication ID for the stream, since 1.3. The ID it had is `master_replid2`, good up to the saved offset (`second_repl_offset` is that offset plus one): a replica that stopped at that point is continued with `+CONTINUE` and the new ID, and one that is further along is sent the dataset. Without the append-only file the saved point is removed at start-up. In the log of a master with one replica, stopped and started again:

```
Replication: Loaded dataset is offset 64 of this node's stream e36df3e1... — replicas stopped cleanly with it can be continued
Replication: The stream e36df3e1... goes on as a9e46433... from offset 64
Replication: Partial resync for 127.0.0.1:59400: continuing from offset 64 (0 bytes of backlog)
```

```
> INFO replication
...
master_replid:a9e464339c1abc6892dbc80aa6abf0949a8acb70
master_replid2:e36df3e1d6dfda5577c9ccf049088766e0cfd0c2
second_repl_offset:65
master_repl_offset:64
```

A replica that a master continued after proving it holds the same dataset (`+DIGEST`, then `+CONTINUE`), and one that asked `PSYNC ? -1`, keep the ID of the new stream as their resync point, so a replica promoted later can continue its siblings, and a replica restarted does not ask for a full resync it does not need. A replica's `INFO replication` shows `master_replid`, the ID of the stream its `slave_repl_offset` counts in: all zeros until a master has answered a `PSYNC`. Operator 0.7.2 reads the old ID in `master_replid2` as the same stream; an earlier [kividb-operator](https://github.com/kividbio/kividb-operator) takes the restart for a new stream and fails over, so update it to 0.7.2 before upgrading masters to 1.3.
