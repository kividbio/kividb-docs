---
title: "CLUSTER ORPHANSLOTS"
description: "Lists the slots a master holds keys of and does not serve, with the number of keys and the owner of each."
version: "1.3"
command: "CLUSTER ORPHANSLOTS"
syntax: "CLUSTER ORPHANSLOTS"
group: "cluster"
since: "1.3.0"
history: []
container: "CLUSTER"
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CLUSTER ORPHANSLOTS
```

**Available since:** 1.3.0
<!-- generated: end -->
Lists the slots a master holds keys of and does not serve, with the number of keys and the owner of each.

A master can hold keys of slots that have moved away for good: a replica promoted after its master crashed right after an atomic slot migration keeps the keys it had. Clients are sent to the owner with `MOVED`, but the keys stay in memory, in `DBSIZE`, in snapshots and in full syncs. This command lists them, and [`CLUSTER DROPORPHANS`](cluster-droporphans.md) deletes them.

## Reply

An array with one entry for each run of consecutive slots that have the same owner: `[start-slot, end-slot, key-count, owner-id]`. The owner is the one this node's slot table names, and `nil` for a slot nobody owns. The reply is empty when there are none, and on a replica. On a server that is not a cluster node it is `ERR This instance has cluster support disabled`. Slots whose keys are already being deleted, a slot that left this node and an atomic migration's hand-over, are not listed.

## Examples

A master that holds 55 keys of slots another master owns, each in a slot of its own:

```
> CLUSTER ORPHANSLOTS
1) 1) (integer) 26
   2) (integer) 26
   3) (integer) 1
   4) "a6dfc92a09d7ae9973b8f92561dcc52459710415"
2) 1) (integer) 158
   2) (integer) 158
   3) (integer) 1
   4) "a6dfc92a09d7ae9973b8f92561dcc52459710415"
...
```

On the node that owns every slot, the reply is empty:

```
> CLUSTER ORPHANSLOTS
(empty array)
```

`INFO cluster` gives the totals as `cluster_orphan_slots` and `cluster_orphan_keys`, and the node logs a warning when it starts, after a promotion and when the slots it serves change. The command goes through the keys of the node, so it takes longer the more keys a node holds; it works through a few thousand buckets each time it holds a shard, so it does not stop clients. It is in `@admin`, `@dangerous` and `@slow`, and scripts cannot run it. See [Cluster](../guides/cluster.md#slots-a-node-holds-keys-of-and-does-not-serve).
