---
title: "Cluster"
description: "Spread a KiviDB dataset over several servers: creating a cluster, how keys are placed and found, moving slots, and failover."
version: "1.3"
weight: 130
---

A cluster spreads the keyspace over several masters, each with replicas of its own. It holds more than one server can, takes writes on every master, and replaces a master that fails with one of its replicas, on its own.

KiviDB supports Redis Cluster's 16384 slots, redirections and `CLUSTER` commands. Cluster clients and `redis-cli --cluster` work with it unchanged.

Nodes communicate over KiviDB's own RESP-based cluster bus, which is incompatible with Redis's binary bus protocol. A cluster can contain only KiviDB nodes; Redis nodes cannot join it.

## How keys are placed

Every key is in one of 16384 slots, the CRC16 of the key modulo 16384, and every slot is owned by one master. [`CLUSTER KEYSLOT`](../commands/cluster-keyslot.md) gives a key's.

A command sent to a master that does not own its key's slot is answered with `MOVED slot host:port`: the master that does. A cluster client remembers which master owns which slots, from [`CLUSTER SLOTS`](../commands/cluster-slots.md) or [`CLUSTER SHARDS`](../commands/cluster-shards.md), and sends each command to the right one; `redis-cli -c` follows the redirections.

A command with several keys works only if they are in the same slot; otherwise it gets `CROSSSLOT`. A key with a `{...}` in it is placed by what is between the braces only, its hash tag, so keys that share one share a slot:

```
> CLUSTER KEYSLOT {user:1}:cart
(integer) 10778
> CLUSTER KEYSLOT {user:1}:orders
(integer) 10778
> MSET {user:1}:cart 3 {user:1}:orders 7
OK
> MSET a 1 b 2
(error) CROSSSLOT Keys in request don't hash to the same slot
```

A cluster node has one database, `0`: [`SELECT`](../commands/select.md) of any other is refused, and so are `MOVE`, `SWAPDB` and `COPY ... DB n`. A node that holds keys outside database 0 does not start as a cluster node ([Persistence](persistence.md#the-clusters-nodesconf)).

The `CLUSTER` commands that describe the cluster, [`CLUSTER SLOTS`](../commands/cluster-slots.md), `CLUSTER SHARDS` and `CLUSTER NODES`, are refused on a server that is not in cluster mode, with `ERR This instance has cluster support disabled`. A cluster node also keeps each key in the part of its store that belongs to its slot, so the commands that look at one slot, `CLUSTER GETKEYSINSLOT` and `CLUSTER COUNTKEYSINSLOT`, read that part alone and do not walk the node's keys.

## Creating a cluster

Start each node with [`cluster-enabled yes`](../reference/configuration.md#cluster-enabled). The nodes must reach each other on the client port and on the bus port, the client port plus 10000, or the port [`cluster-port`](../reference/configuration.md#cluster-port) names. The bus listens on every address the node is bound to, IPv6 included, with the default [`bind`](../reference/configuration.md#bind) `* -::*`.

A node that is to be reached from other machines needs a password, or it refuses them ([`protected-mode`](../reference/configuration.md#protected-mode)). Give every node the same [`requirepass`](../reference/configuration.md#requirepass) and [`masterauth`](../reference/configuration.md#masterauth), so that replicas can log in to their masters:

```
kividb --cluster-enabled yes --requirepass s3cret --masterauth s3cret
```

Then join them, and share the slots out, with `redis-cli` from Redis 7 or 8. Six nodes make three masters with a replica each:

```
redis-cli -a s3cret --cluster create \
  10.0.0.1:6380 10.0.0.2:6380 10.0.0.3:6380 \
  10.0.0.4:6380 10.0.0.5:6380 10.0.0.6:6380 \
  --cluster-replicas 1
```

```
redis-cli -a s3cret --cluster check 10.0.0.1:6380
...
[OK] All nodes agree about slots configuration.
>>> Check for open slots...
>>> Check slots coverage...
[OK] All 16384 slots covered.
```

By hand, the same is [`CLUSTER MEET`](../commands/cluster-meet.md) from one node to each other one, [`CLUSTER ADDSLOTSRANGE`](../commands/cluster-addslotsrange.md) on each master, and [`CLUSTER REPLICATE`](../commands/cluster-replicate.md) on each replica.

Each node keeps its ID, the other nodes, and who owns which slot in [`nodes.conf`](../reference/configuration.md#cluster-config-file), in its working directory, and finds the cluster again from it when it restarts. Keep that file with the node's data.

### What a node keeps on disk

Besides `nodes.conf`, a node keeps `nodes.conf.came-at`, `nodes.conf.not-held` and `nodes.conf.handovers`, which hold what it must not forget across a restart: when each slot came to its owner, the slots it does not hold, and the slot migrations whose hand-over is under way. A node that finds `nodes.conf` empty or cut short does not start. [Persistence](persistence.md#the-clusters-nodesconf) has the details. The shard a node is in has an ID, the same on a master and its replicas and kept when a replica takes over: [`CLUSTER MYSHARDID`](../commands/cluster-myshardid.md) gives it, and `nodes.conf` records it as `shard-id=`.

### Behind NAT, in containers, in Kubernetes

A node tells the others, and clients, the address they see it connect from. Where that is not the address to reach it at, set [`cluster-announce-ip`](../reference/configuration.md#cluster-announce-ip) (or [`cluster-announce-hostname`](../reference/configuration.md#cluster-announce-hostname) with [`cluster-preferred-endpoint-type hostname`](../reference/configuration.md#cluster-preferred-endpoint-type)), [`cluster-announce-port`](../reference/configuration.md#cluster-announce-port) and [`cluster-announce-bus-port`](../reference/configuration.md#cluster-announce-bus-port).

Where clients reach a node on another port than the other nodes do, a Kubernetes NodePort or a load balancer that maps ports, set [`cluster-announce-client-port`](../reference/configuration.md#cluster-announce-client-port): it is the port given to clients, in `MOVED`, `ASK` and `CLUSTER SLOTS`, while the nodes keep using the client port between themselves. It can be changed while the node runs. So can `cluster-announce-ip`, `cluster-announce-port`, `cluster-announce-bus-port` and `cluster-require-full-coverage`, with `CONFIG SET`; `cluster-node-timeout` and `cluster-port` are read at start-up only.

Where clients reach a node at another address than the other nodes do, set [`cluster-announce-client-ipv4`](../reference/configuration.md#cluster-announce-client-ipv4) and [`cluster-announce-client-ipv6`](../reference/configuration.md#cluster-announce-client-ipv6): a client connected over IPv6 is given the node's `ipv6` address, any other client its `ipv4` one, and the node's own address where the one for its family is not set. `MOVED`, `ASK`, `CLUSTER SLOTS`, `CLUSTER SHARDS`, `CLUSTER NODES` and `CLUSTER REPLICAS` use them; the bus keeps `cluster-announce-ip`. They can be set with `CONFIG SET`, an empty value unsets them, and a value that is not an address of its kind is refused (`Invalid IPv4 address`). For example, with `cluster-announce-client-ipv4 192.0.2.7` on one node, that node's own line in `CLUSTER SLOTS` shows `192.0.2.7`, and the other nodes' lines still show the address the nodes use. The setting reaches the other nodes in the node's next heartbeats and is not saved in `nodes.conf`.

### Securing the bus

Anything that can reach a node's bus port can join the cluster, as in Redis. Keep the bus on a private network, or give every node the same [`cluster-bus-secret`](../reference/configuration.md#cluster-bus-secret): a node then has to prove it knows the secret before anything it sends on the bus is read. [`cluster-bus-port-protected-mode yes`](../reference/configuration.md#cluster-bus-port-protected-mode) refuses to start a node without one. With TLS builds, [`tls-cluster`](../reference/configuration.md#tls-cluster) encrypts the bus and replication.

## Adding a master and moving slots

A new node joins with `redis-cli --cluster add-node`, and owns no slots until some are moved to it:

```
redis-cli -a s3cret --cluster add-node 10.0.0.7:6380 10.0.0.1:6380
redis-cli -a s3cret --cluster reshard 10.0.0.1:6380 \
  --cluster-from <source id> --cluster-to <new id> --cluster-slots 1000 --cluster-yes
```

There are two ways a slot moves, and `redis-cli` from Redis 8.4 on uses the first where the server has it, as KiviDB does:

- **Atomic slot migration**, [`CLUSTER MIGRATION IMPORT`](../commands/cluster-migration.md), sent to the node that is to receive the slots. The source sends a copy of the slots' keys in rounds, of at most 1,024 keys or 4 ms of work each, so that it serves its other clients between them; then it sends the writes that arrive for the slots, pauses writes for a moment, and hands the slots over. Clients see no `ASK`, only a `MOVED` at the end, and every acknowledged write is kept. Time series keep their compaction rules, since both ends of a rule move together; from a 1.2.0 source, as in a rolling upgrade, the moved series lose their rules, and you make them again with [`TS.CREATERULE`](../commands/ts.createrule.md).
- **Key by key**, the classic way: [`CLUSTER SETSLOT`](../commands/cluster-setslot.md) `IMPORTING` and `MIGRATING`, [`MIGRATE`](../commands/migrate.md) of the keys in batches, then `SETSLOT ... NODE`. Meanwhile, a key that has moved is answered with `ASK`, and a client retries it on the new node after [`ASKING`](../commands/asking.md).

While a `MIGRATE` moves keys, a write to one of them waits until it is done, as in Redis, and a transaction (`MULTI`/`EXEC`) that names one gets `TRYAGAIN`, which clients retry. Before 1.2, a write to a key being moved made the `MIGRATE` answer `TRYAGAIN`, so `redis-cli --cluster reshard` stopped under writes. A reshard that stopped halfway for another reason is finished with `redis-cli --cluster fix`, which since 1.2 leaves no key on a node that does not own its slot.

`redis-cli --cluster reshard` does not walk every key of a node for each batch it moves: `CLUSTER GETKEYSINSLOT`, `CLUSTER COUNTKEYSINSLOT` and the check of `CLUSTER SETSLOT` for an empty slot read the one part of the store that holds the slot. In 1.2, on a node with millions of keys, each of those calls took hundreds of milliseconds under write load and a reshard moved a few slots a minute. A `redis-cli --cluster reshard` of 1,000 slots between 3 masters with 3,000,000 keys takes 27.2 to 27.8 s on an Azure `Standard_D4s_v5`, with every `nodes.conf` save written to disk.

### How long writes wait

In an atomic slot migration, the source holds writes to the moving slots only for the last step. In a test that moved 1 GB held in a single slot, the longest time the source held a write was, by type: hashes 68 ms before 1.3.0, 4 ms now; sets 23 to 4 ms; sorted sets 52 to 4 ms; packed lists 36 to 4 ms; other lists 21 to 4 ms; strings 662 to 119 ms. The source's resident memory peaked within 80 MB of its size before the move. `CLUSTER MIGRATION STATUS` shows both on each side as `capture_pause_ms` (the longest time one round of the copy took while it held writes) and `write_pause_ms` (the time writes were held for the hand-over). A destination waits, before it takes the slots, until its own append-only file and its replicas hold what it received, for half of [`cluster-slot-migration-write-pause-timeout`](../reference/configuration.md#cluster-slot-migration-write-pause-timeout), at least 100 ms and at most 2 s; if they are not caught up by then, it gives the attempt up and says why in `takeover_refused`, and the source takes writes again.

A write checks, once it holds its keys, whether they have left the node, and if they have it is answered `ASK` or `MOVED` instead of running. The same holds for `EXEC` and for scripts, and for every way a slot leaves a node. This is since 1.2.1. In 1.2.0, under heavy CPU load, a write that was routed to the source node just before its key moved could still run there after the move. With `MIGRATE`, the reshard then stopped on `BUSYKEY`, and finishing it could drop the writes made to that copy. With atomic slot migration, the write was deleted along with the slot. Also since 1.2.1, a hash whose field is about to expire does not make `MIGRATE` answer `TRYAGAIN` when nothing writes to it. A drained node does not delete the keys it moved from its new copy of them, keys written to a slot that came back are not deleted with its old keys, and writes do not stay paused after a handoff.

A failover and an atomic slot migration's handover exclude each other since 1.2.1. In 1.2.0, a `CLUSTER FAILOVER` of the source's replica while `CLUSTER MIGRATION IMPORT` ran dropped the writes the new master acknowledged to the moving slots. Now the source hands slots over only while it is still the master it was when the migration began, and otherwise gives the attempt up; the destination then imports the slots again, from their owner. During a handover, and for 3 seconds after one, `CLUSTER FAILOVER` sent to a replica of the source replies `OK` but does not happen, and `CLUSTER BUMPEPOCH` is refused for 3 heartbeats: the source and the replica log why (`Manual failover requested by ... refused`). Ask again a few seconds later. `CLUSTER FAILOVER TAKEOVER`, which asks no other node, is not held back.

The atomic migration and the key-by-key way exclude each other: a slot with a `CLUSTER SETSLOT ... MIGRATING` or `IMPORTING` is not moved by `CLUSTER MIGRATION IMPORT`, and the other way round. [`CLUSTER MIGRATION STATUS`](../commands/cluster-migration.md) shows how a migration is going, and how long writes were paused for it.

### Slots a node holds keys of and does not serve

A replica that is promoted after its master crashed right after a hand-over can hold keys of slots that have moved away for good. It never serves them (clients get `MOVED`), but they stay in memory, in `DBSIZE`, in snapshots and in full syncs. A node logs a warning when it starts, after a promotion and when the slots it serves change, and `INFO cluster` shows `cluster_orphan_slots` and `cluster_orphan_keys`. [`CLUSTER ORPHANSLOTS`](../commands/cluster-orphanslots.md) lists the slots with their owners, and [`CLUSTER DROPORPHANS`](../commands/cluster-droporphans.md) deletes the keys, once the owner of the slots is known to hold the data: it asks each owner which of the keys it has, and deletes those only. The others are kept and reported by `CLUSTER DROPORPHANS STATUS`. Nothing deletes orphan keys on its own.

## Failover

A node that does not hear from another for [`cluster-node-timeout`](../reference/configuration.md#cluster-node-timeout) milliseconds (15 seconds by default) suspects it; when a majority of masters suspect a master, it is marked `fail`, and its replicas stand for election. The one that wins takes the master's slots, the clients are redirected to it, and the cluster is `ok` again. When the old master comes back, it finds its slots taken, and becomes a replica of the node that took them.

To move a master's role to its replica without a failure, for maintenance, send [`CLUSTER FAILOVER`](../commands/cluster-failover.md) to the replica: the master stops writes, the replica catches up, and they swap, without losing a write. The master holds writes for up to 10 seconds; the replica has 5 of them to catch up and win its election, as in Redis, and otherwise gives the failover up (`Manual failover abandoned` in its log), and the master takes writes again. Before 1.2, the master held writes for 5 seconds only, and a replica whose election was slower took over all the same, losing the writes the master had acknowledged meanwhile. While the master hands slots over in an atomic slot migration, and for 3 seconds after, the failover is refused although the replica replies `OK`: see [Moving slots](#adding-a-master-and-moving-slots).

While a slot has no master that works, the cluster's state is `fail`, and every node refuses keyed commands with `CLUSTERDOWN`. With [`cluster-require-full-coverage no`](../reference/configuration.md#cluster-require-full-coverage), nodes go on serving the slots that do have one.

Replication in a cluster is what it is between standalone servers, asynchronous: a write a master acknowledged and had not yet sent to its replica is not on the replica that takes its place. See [Replication](replication.md).

`CLUSTER INFO` on a replica shows `cluster_slots_not_held` and `cluster_slots_not_held_ranges` for the slots of its master that it does not hold yet: elected, it would not take them over.

A master that is overloaded, not down, and is told the others have marked it `fail`, stops taking writes to its slots (`CLUSTERDOWN`) until it knows it still owns them, or that its replica took them over. So does a master whose `CLUSTER FAILOVER` was given up, once its 10 seconds are over. Before 1.2, such a master could go on acknowledging writes for a second or two after its replica was elected, and those writes were dropped. A master with no replica that works serves on, since no one can take its slots.

A master refuses its vote to a replica that claims slots at an older epoch than they came to its master at, which it knows from `nodes.conf.came-at`, and to one that claims slots whose owner is newer: it answers with an `UPDATE` for the newer owner, and the replica stands again without them. A replica that had not heard of a hand-over or a failover cannot be elected for slots that have moved. `CLUSTER FAILOVER TAKEOVER` takes the master's slots without asking the other masters, whatever the replica holds of them: use `FORCE` where the vote should decide.

The replicas stand in order of how up to date they are: the one that has the most of the master's writes stands first, and the others wait, so it is the one elected. A replica that had been out of touch with its master for longer than [`cluster-replica-validity-factor`](../reference/configuration.md#cluster-replica-validity-factor) node timeouts does not stand at all, since its data may be old; `0` lets it. The time counts from when it was last in step with its master, as in Redis, so a replica restarted while its master is down does not take over. A replica in the middle of a full copy never stands. Before 1.2, replicas were not ranked, and one that was behind, or still loading, could win.

### A master back without its data

A master that is killed outright, with the append-only file off, has no snapshot from a clean shutdown to start from, and can come back, under its old ID from `nodes.conf` and inside `cluster-node-timeout`, with nothing. A master that starts with neither an append-only file nor a snapshot from a clean shutdown, and has replicas, serves none of its slots: keyed commands get `CLUSTERDOWN`, `CLUSTER INFO` says `cluster_state:fail`, and `INFO replication` on it says `master_lost_dataset:1`. It logs:

```
[WARN] Cluster: This master came back without its dataset (0 keys loaded; no AOF, and no snapshot from a clean shutdown). It serves none of its slots until a replica that holds them takes over, or its replicas answer that they hold nothing either
```

It answers its replicas' `PSYNC` with `+LOSTDATA <node id>`. A replica that holds the data takes over, by an election as with [`CLUSTER FAILOVER FORCE`](../commands/cluster-failover.md), and the old master becomes its replica:

```
[WARN] Cluster: Taking over from master 9b18d365...: the master lost its dataset in a restart, and this replica holds 100 keys of it
[INFO] Cluster: Won election at epoch 4 (3 votes, quorum 2)
```

A replica that holds nothing says so, and once every replica has, the master serves what it has: a whole cluster restarted with no persistence comes back without failovers. The master also serves once every replica has failed, or when no replica that knows `+LOSTDATA` (1.1.2 and earlier) has asked within `max(30 s, 6 × cluster-node-timeout)`.

And a replica does not drop its data for the master it was following until a moment ago (within [`repl-timeout`](../reference/configuration.md#repl-timeout)) when that master comes back under a replication ID that does not continue its stream and with fewer than [`replica-full-sync-guard-ratio`](../reference/configuration.md#replica-full-sync-guard-ratio) percent of its keys, whatever [`replica-full-sync-guard`](../reference/configuration.md#replica-full-sync-guard) says: it takes over instead.

A node's clean stop, `SHUTDOWN` or `SIGTERM`, leaves `dump.kdb.clean` beside the final snapshot, to say it is whole; with it, or with the append-only file on, a restart goes on as before. Run masters with `appendonly yes` where they may be killed.

That is since 1.1.3. Before it, such a master served its slots empty, and nobody failed it over: its replica refused the empty dataset only until clients had written a key to the master, and then dropped every key it held. Because replicas of 1.1.2 and earlier do not understand `+LOSTDATA`, upgrade every master's replicas before the master: see [Upgrading](replication.md#upgrading).

## Reading from replicas

A client can send reads to a master's replicas, after [`READONLY`](../commands/readonly.md) on the connection; writes are still redirected to the master. What a replica returns can be a little behind. Cluster clients have an option for it (`read_from_replicas`, `scaleReads`, `ReadFrom`).

## Removing a node

Move its slots away, with `reshard`, then `redis-cli --cluster del-node`, or [`CLUSTER FORGET`](../commands/cluster-forget.md) of its ID on every node within 60 seconds. A forgotten node keeps its own idea of the cluster: [`CLUSTER RESET`](../commands/cluster-reset.md) it before using it again.

## Changes in 1.3.1

- **A takeover keeps the slots**, whatever order the heartbeats of the shard's earlier master come in. A replica that takes its master's slots over at a config epoch the master had taken unannounced keeps them, and the master, once back, follows it. A heartbeat the master sent before it did so, and that comes after the one that says it is a replica, is taken by no node as a takeover of its own.
- **A master's claim for its replicas' full syncs follows its latest config epoch.** When a master's config epoch moves twice in a moment, its claims reach the replication hub in the order their epochs were read, so a replica that syncs in full later claims its master's slots at the epoch the master's heartbeats claim, and the other masters grant it their votes.
- **A search counts each document once while slots move.** Each master's part of `FT.SEARCH` (KNN too), `FT.AGGREGATE` (cursors too), `FT.TAGVALS` and `FT.INFO` comes with the slots that master served while the part was read. When slots move from one master to another meanwhile (`CLUSTER MIGRATION`, a failover), and two masters or none answered for one, the node that merges the parts waits, asleep, until both know who has it, and runs the search again, so that totals, pages and groups hold each document once. It does so twice at most, and for at most 3 seconds or the query's `TIMEOUT`; after that it answers with what it has, and logs a warning. A search that no moving slot touches is run once. Beside masters of an earlier release, or where `masteruser` may not run `CLUSTER`, the parts are merged as they come, so finish the upgrade before you move slots.
- **Masters that search at the same time do not wait for each other.** The master that is sent a `FT.SEARCH`, `FT.AGGREGATE`, `FT.TAGVALS` or `FT.INFO` asks the others first, on threads kept for that, while the client's command waits asleep and holds no thread that serves clients and none of the locks that transactions, scripts and writes of several keys take. Each master is asked at most 16 things at a time by another (`--threads`, if that is more); further searches wait in order, and one whose `TIMEOUT` runs out before its turn, or that waited ten seconds for a master that answers nobody, gets an error that says so. `FT.CREATE`, `FT.ALTER`, `FT.DROPINDEX`, and the alias, synonym and dictionary commands are sent to each of the other masters in the order they ran, one at a time, and answer an error when a master has not replied for 5 seconds.
- **A master that starts serves its slots once it knows that they are its own.** It asks every node it knows as its cluster bus starts, and a node of this version answers whether the slots are still its own: once all have said so, a few milliseconds after a start with every node up, it serves them. A node that the others hold failed is left out. With a node that does not answer, or one of an earlier version, it waits two seconds from when enough masters have answered, as Redis does after every start; it waits for those masters as long as it takes, or two node timeouts with `cluster-require-full-coverage no`. Until then it answers commands on its keys, searches and writes that name no key (`FLUSHALL`, `FUNCTION LOAD`) with `CLUSTERDOWN The cluster is down`, and `cluster_state` is `fail`. If another node says that one of its replicas took over, it waits until it has heard that replica. If that node is up, run `CLUSTER FAILOVER TAKEOVER` on it; only if it is gone for good, remove it with `CLUSTER FORGET` on every node, or run `CLUSTER BUMPEPOCH` here to serve what this node holds. A cluster of one node does not wait. In a rolling upgrade, fail each master over to a replica first: a master restarted in place answers `CLUSTERDOWN` for two seconds while a node of an earlier version is in the cluster.
- **A search is not answered from a node that may hold a part of its documents.** A cluster master that starts without the dataset it had (no append-only file, and no snapshot from a clean shutdown) answers `FT.SEARCH`, `FT.AGGREGATE`, `FT.HYBRID`, `FT.PROFILE`, `FT.TAGVALS` and `FT.INFO` with `CLUSTERDOWN`, as it answers its keys, until a replica has taken over or its replicas say that they hold nothing either; so does a master marked failed until it has made sure that it owns its slots, and a replica that has not received its master's data. Retry the search.
- **Searches are answered after a failover.** A master that is marked failed and owns no slot, its replica having taken them over, is not asked for a part. `FT.TAGVALS` gives the tags of the documents in the slots each master serves.
