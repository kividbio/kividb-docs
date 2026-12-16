---
title: "CLUSTER DROPORPHANS"
description: "Deletes the keys a master holds of slots it does not serve, once the slots' owner says it has them."
version: "1.3"
command: "CLUSTER DROPORPHANS"
syntax: "CLUSTER DROPORPHANS [SLOT slot [slot ...] | SLOTSRANGE start end [start end ...]]\nCLUSTER DROPORPHANS STATUS"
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
CLUSTER DROPORPHANS [SLOT slot [slot ...] | SLOTSRANGE start end [start end ...]]
CLUSTER DROPORPHANS STATUS
```

**Available since:** 1.3.0
<!-- generated: end -->
Deletes the keys a master holds of slots it does not serve, once the slots' owner says it has them.

A master can hold keys of slots that have moved away for good, for example a replica promoted after its master crashed right after an atomic slot migration. Clients never get those keys (they are sent to the owner with `MOVED`), but they stay in memory, in `DBSIZE`, in snapshots and in full syncs. [`CLUSTER ORPHANSLOTS`](cluster-orphanslots.md) lists them. Nothing deletes them on its own.

## Arguments

| Form | Effect |
|---|---|
| no argument | Every slot `CLUSTER ORPHANSLOTS` lists. |
| `SLOT slot [slot ...]` | These slots. |
| `SLOTSRANGE start end [start end ...]` | These ranges of slots, ends included. |
| `STATUS` | Shows how the last run went. |

## How it works

The command replies at once with the number of keys it is to look at, and does the rest in the background. It asks the owner of each slot, directly, whether it owns the slot and is not moving it; then, in batches of up to 128 keys, which of the keys it has. It deletes only the keys the owner has, through the write path, so the deletions reach the node's replicas and its append-only file. The keys the owner does not have are kept, because they may be the only copy, and reported.

A run stops, keeping the keys it has not reached, if an owner cannot be asked or answers as another node, stops owning a slot, or starts moving it. Only one run goes at a time. A slot that comes to this node while the run goes on keeps every key it still has. While a run goes on, `CLUSTER ORPHANSLOTS` and `INFO cluster` leave its slots out.

## Reply

- An integer: the number of keys it is going to look at.
- With `STATUS`, an array of `state` (`running`, `done` or `stopped`), `slots` (the slots looked at), `deleted`, `kept` (the keys their owner does not have) and `reason`, which says why a run stopped. The status is kept in memory: it is empty before the first run and after a restart.

## Errors

The command refuses, before it starts, and names the slot and why:

- on a server that is not a cluster node (`ERR This instance has cluster support disabled`, without a slot);
- on a replica;
- for a slot this node owns, imports or migrates;
- for a slot in an atomic slot migration, running or ended in the last few seconds, or whose keys are already being deleted;
- while an atomic migration away from this node is handing slots over, or ended in the last few seconds;
- unless the slot's owner is another master that this node sees as up.

```
> CLUSTER DROPORPHANS SLOT 0
(error) ERR slot 0 is this node's own
> CLUSTER DROPORPHANS SLOT 99999
(error) ERR Invalid slot 99999, must be between 0 and 16383
```

An owner that cannot be asked, or that is too old to answer, stops the run before it deletes anything. There is no option to skip a check.

## Examples

A master holds 55 keys of slots another master owns. Of those, the owner has 50 and not 5:

```
> CLUSTER ORPHANSLOTS
1) 1) (integer) 26
   2) (integer) 26
   3) (integer) 1
   4) "a6dfc92a09d7ae9973b8f92561dcc52459710415"
...
> CLUSTER DROPORPHANS SLOT 1 2 3
(integer) 0
> CLUSTER DROPORPHANS
(integer) 55
> CLUSTER DROPORPHANS STATUS
1) "state"
2) "done"
3) "slots"
4) (integer) 55
5) "deleted"
6) (integer) 50
7) "kept"
8) (integer) 5
9) "reason"
10) ""
> DBSIZE
(integer) 5
```

The five keys that are left are listed by `CLUSTER ORPHANSLOTS` again. The log says the same: `CLUSTER DROPORPHANS done: 50 key(s) deleted, 5 kept as their owner does not have them`.

The command is in `@admin`, `@dangerous` and `@slow`, and scripts cannot run it. See [Cluster](../guides/cluster.md#slots-a-node-holds-keys-of-and-does-not-serve) and [`INFO`](info.md) (`cluster_orphan_slots`, `cluster_orphan_keys`).
