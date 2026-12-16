---
title: "Upgrading"
description: "Upgrading to KiviDB 1.3.0 from 1.2.x or 1.1: the order to upgrade in, what applications, clients and operators will notice, and going back."
version: "1.3"
weight: 50
---

This page is for those who run KiviDB 1.2.0, 1.2.1, 1.2.2 or 1.1 and move to 1.3.0.

- From 1.2.x: read this page from [In short](#in-short). Upgrade straight to 1.3.0, from any 1.2 release.
- From 1.1: read [Upgrading from 1.1 to 1.2](#upgrading-from-11-to-12) first, then this page. There is no need to stop at a 1.2 release.

## In short

1. **Update the Kubernetes operator to 0.7.2 before you upgrade masters.** A master that resumes from its saved replication point takes a new replication ID in 1.3.0. Operator 0.7.2 reads the old ID, which a master keeps in `master_replid2`, as the same stream; an earlier operator takes the restart for a new stream and fails over.
2. **Upgrade the replicas first, then their master.** In a cluster, shard by shard. A 1.3.0 master sends commands and snapshot records that a 1.2.x replica cannot apply (`BF.*`, `CF.*`, `CMS.*`, `TOPK.*`, `TDIGEST.*`, time series `IGNORE`, and `FT.CREATE` with a `GEO` or `GEOSHAPE` field), and a master that holds a `Q8` or `BIN` vector set refuses a full sync to a 1.2.x replica. A 1.3.0 replica of a 1.2.x master is fine.
3. **Cover IPv6 in your firewall, or set `bind`.** The default [`bind`](../reference/configuration.md#bind) is `* -::*` ([below](#the-default-bind)).
4. **Look at what clients read:** script error text, `FT.HYBRID` replies, `FT.AGGREGATE` numbers, and search queries that name no `DIALECT` ([below](#what-you-will-notice)).
5. Decide whether you want [compressed snapshots](#going-back-to-12x): they are off, and nothing changes on upgrade unless you turn them on.

## What you will notice

### The default bind

[`bind`](../reference/configuration.md#bind) defaults to `* -::*`: every IPv4 address, and every IPv6 address where the host has IPv6. Until 1.2.2 the default was `0.0.0.0`, IPv4 only. A server started without `bind` now also takes connections over IPv6, so a firewall that covers only IPv4 leaves the IPv6 port open: cover both, or set `bind 0.0.0.0` for IPv4 only. Protected mode applies over both families: with no password and no `bind` set, only loopback clients (`127.0.0.1` and `::1`) are served. A host without IPv6 starts with the default, IPv4 only, with one line in the log. An IPv6 address in `bind` listens on IPv6 only, as in Redis: `bind ::` takes IPv6 clients only, and `bind * ::*` takes both.

### Debug commands, huge pages and idle clients

- `DEBUG` is refused unless [`enable-debug-command`](../reference/configuration.md#enable-debug-command) is set, as in Redis 7 and later.
- Transparent huge pages are off for the process, except for the blocks of vector indexes ([`disable-thp`](../reference/configuration.md#disable-thp) `yes`).
- [`timeout`](../reference/configuration.md#timeout) closes idle clients and [`tcp-keepalive`](../reference/configuration.md#tcp-keepalive) turns on TCP keepalive; both were accepted and ignored before. The defaults, `timeout 0` (off) and `tcp-keepalive 300`, are Redis 8.10's. A configuration that already sets them now takes effect.
- [`replica-serve-stale-data no`](../reference/configuration.md#replica-serve-stale-data) makes a replica whose link to its master is down answer `-MASTERDOWN`. `kividb --ping` takes that answer for a server that is up.
- [`client-output-buffer-limit`](../reference/configuration.md#client-output-buffer-limit) is in effect.
- A server that reads `/etc/kividb/kividb.conf` only because it is the default path, started without `--configfile`, logs a warning at startup and refuses [`CONFIG REWRITE`](../commands/config-rewrite.md). Add `--configfile /etc/kividb/kividb.conf` to its command line if it rewrites that file; the packaged systemd unit already passes it.

### Scripts

- A script whose `KEYS` carry several hash tags is held to them. With [`lua-parallel-scripts`](../reference/configuration.md#lua-parallel-scripts) `yes`, the default, it runs beside other commands, and a key it touches that carries none of its tags is refused (`... outside the hash tags 'a', 'b' of its KEYS`). Up to 1.2.2 it ran alone and could touch any key. The refusal comes at the call that touches the key, so writes the script made before it stay. Give such a key one of the script's tags, declare a key without a tag so that the script runs alone, or set `lua-parallel-scripts no`. [Scripts in parallel](../guides/parallel-scripts.md) explains it.
- An error reply from a script begins with `ERR` and names the line it happened on, as Redis's does. Code that matches the text of script errors needs a look.

### Search

- A query that names no `DIALECT` is read in dialect 1, the default dialect, as in Redis. 1.2.x read it as dialect 2, and the two read `-` and `~` differently: `-red apple` is `apple` without `red` in dialect 2, and not (`red apple`) in dialect 1. Nothing fails: a query answers with other documents or scores. Clients that send `DIALECT 2` (RedisVL, LangChain) see no change. `search-default-dialect 2` keeps the 1.2 reading. [Search queries](../reference/search-queries.md) says how each dialect reads a query.
- `FT.AGGREGATE` and `FT.HYBRID` write numbers as Redis does: `2.500000` is `2.5`, `0.1 + 0.2` is `0.3`, a reducer with nothing to work on gives `nan`, `inf` or `-inf`, and a group's columns come in the order its `GROUPBY` names them. A client that compares the text sees the change; one that reads numbers gets the same values to 12 digits. A cluster of 1.2 and 1.3 nodes keeps working.
- [`FT.HYBRID`](../commands/ft.hybrid.md) answers in Redis 8.10's shape: `total_results`, `results`, `warnings` and `execution_time`, a map under RESP3. redis-py and RedisVL read it; code that read the array 1.2.x sent must change. Scores are named with `YIELD_SCORE_AS`, and a cluster of more than one master refuses the command.
- Scores agree with Redis 8.10's, and a `PHONETIC` field finds words that sound alike. A threshold set on 1.2.x's scores needs a new look. An index made with `NOFREQS` before 1.3.0 keeps counting frequencies when it loads from a snapshot: make it again to have the option in force everywhere.
- A `GEO` or `GEOSHAPE` field is known only from 1.3.0. Create one once every node runs 1.3.0, replicas first: an earlier version refuses a snapshot or a full sync that holds an index with one, whole, and refuses the `FT.CREATE` it is sent or replays. In a cluster with an earlier master, a query with a `GEO` clause or `GEOFILTER` is an error.
- `FT._LIST` and `FT.TAGVALS` answer a set, and `FT.SYNDUMP` a map, under RESP3.
- A vector set made with `Q8` or `BIN` now stores its vectors quantized, in a snapshot record 1.2 does not read. Create such sets once every node runs 1.3.0: 1.2 refuses a snapshot that holds one, a `RESTORE` or `MIGRATE` of one to 1.2 is refused with `ERR Bad data format` and the key stays on the source, and `CLUSTER MIGRATION` cannot move a slot that holds one to a 1.2 node. See [Vector sets](../guides/vector-sets.md#mixed-versions).

### Clusters

- Each master keeps `<cluster-config-file>.came-at` beside `nodes.conf`, and votes only for a replica whose slots came to its master no later than the replica says. A node that starts without the file takes each slot to have come at its owner's config epoch.
- [`CLUSTER FAILOVER TAKEOVER`](../commands/cluster-failover.md) takes the master's slots without asking the other masters, whatever the replica holds of them: use `FORCE` where the vote should decide.
- `nodes.conf` keeps each node's shard id after its hostname, as Redis writes it. An earlier release reading the file takes `<hostname>,shard-id=<id>` for the hostname until each peer's next heartbeat.
- A cluster node that holds keys outside database 0 does not start (`can't have keys in a DB different than DB 0 when in Cluster mode`), and its data on disk is kept. Start it once without `cluster-enabled`, move those keys into database 0 (`SELECT n`, `MOVE key 0`) or delete them, `SAVE` (or `BGREWRITEAOF` with the append-only file on), and start it as a cluster node again. `MOVE`, `SWAPDB` and `COPY ... DB n` are refused in cluster mode.
- A cluster node keeps each key in the store shard of its slot. [Cluster](../guides/cluster.md) covers atomic slot migration in rounds and the orphan-slot commands.

### JSON

- [`JSON.NUMINCRBY`](../commands/json.numincrby.md) and `JSON.NUMMULTBY` through a legacy path (`.a`, `..x`) change every number the path matches, as RedisJSON does, not only the first. The command goes to replicas and the append-only file as it was sent, so where a legacy path matches more than one number, a 1.2.x replica ends up with another document, and an append-only file written by 1.2.x changes every match when 1.3.0 replays it. Upgrade replicas first, and run `BGREWRITEAOF` before the upgrade if the append-only file holds such commands.

### Time series, streams and the append-only file

- A sample time of `-0` is refused by `TS.ADD`, `TS.MADD`, `TS.INCRBY` and `TS.DECRBY`.
- Time series that came from 1.1: run [`TS.CREATERULE`](../commands/ts.createrule.md) again for each compaction rule, on the master. 1.1 keeps a rule on its source alone; a series written by 1.1 shows `rules []` in `TS.INFO`, and its destination gets new buckets once the rule is made again. Buckets that close before that are not computed afterwards.
- A master propagates an `XADD ... IDMP` that was a duplicate. A 1.2.x replica refuses it, logs one warning for each and goes on; only its `iids-duplicates` count stays behind.
- The append-only file's new log opens with a record of where the old log ended; see [going back](#going-back-to-12x).

## Going back to 1.2.x

- **Snapshots.** The files 1.3.0 writes by default are the ones 1.2.x reads. [`rdbcompression`](../reference/configuration.md#rdbcompression) is `no` until you set it.
- **Compressed snapshots.** With `rdbcompression yes`, `dump.kdb`, the append-only file's base and a backup's BASE start with `KIVIDBZ1`, which 1.2.2 and earlier refuse (`bad magic`), and do not start on, changing nothing on disk. The way back: `CONFIG SET rdbcompression no` and `SAVE` (or `BGREWRITEAOF` with the append-only file on), or convert a file with `kividb kdb-decompress dump.kdb dump-plain.kdb`. Replication across versions keeps working either way: a 1.3 master sends a 1.2.x replica the plain image. The default is planned to become `yes` in a later release.
- **New types.** A snapshot or append-only checkpoint that holds a Bloom filter, Cuckoo filter, Count-min sketch, Top-K sketch or t-digest, a time series made with `IGNORE`, an index with a `GEO` or `GEOSHAPE` field, or a `Q8` or `BIN` vector set cannot be read by 1.2.x: it refuses the file and does not start. Delete those first (`DUMP` moves the probabilistic types to Redis, t-digests aside), or keep a backup from before the upgrade.
- **Append-only file.** After a checkpoint of 1.3.0, the new log opens with `KIVIDB.AOF-OLD-LOG-END`. A 1.2.x server passes over it with a warning (`unknown command 'KIVIDB.AOF-OLD-LOG-END'`) and loads every write, but a node stopped cleanly on a log that holds only that record does not go on from its saved replication point: a replica asks for a full sync. A `SAVE` or `BGREWRITEAOF` under 1.2.x writes a log without the record.

## Upgrading from 1.1 to 1.2

KiviDB 1.1 gets no further release. From 1.1, upgrade to 1.3.0 in one step, and read the [1.2 upgrading page](../../1.2/get-started/upgrading.md#upgrading-from-11-to-12) as well: it lists what 1.2 changed (the append-only file, shutdown and replication, scripts, search, memory, and the removal of `GEODELBYMEMBER`), and all of it applies to a server that comes from 1.1. The order is the same: replicas first, then their master.

## Known issues in 1.3.0

- **`repl-timeout` applies to a replica that is online** ([kividb#1176](https://github.com/kividbio/kividb/issues/1176)). A replica whose connection takes no bytes in the middle of a full sync is disconnected when its connection closes, which can take minutes after the replica's host has gone. `CLIENT KILL ADDR` on the replica (`state=send_bulk` in `INFO replication`) disconnects it at once.
- **`replica-announce-ip` is accepted and not used during replication** ([kividb#1157](https://github.com/kividbio/kividb/issues/1157)).
- **`FT.AGGREGATE` with `LIMIT` before `SORTBY`, or `SORTBY ... MAX` before `FILTER`, orders its steps differently from Redis** ([kividb#1135](https://github.com/kividbio/kividb/issues/1135)).
- **The first million keys take more resident memory than in 1.2.2:** 160.6 bytes a key against 153.5 at 1M keys of 100 B. From 5M keys on, 1.3.0 takes the same or less.
- **`redis-cli --cluster reshard` under heavy writes** ([kividb#310](https://github.com/kividbio/kividb/issues/310)), known in 1.2: a reshard of 128 slots from a node with 2 million keys, under 100,000 writes a second, took 12 to 27 minutes, and the node's write p99 rose to about a second with the io_uring I/O model. No write was dropped. 1.3.0 keeps each key in the store shard of its slot, so `CLUSTER GETKEYSINSLOT` and `COUNTKEYSINSLOT` look at one shard, and a reshard of 1,200 slots takes 28 to 36 seconds on the release's test cluster; it was not measured again under 100,000 writes a second.
- **A cache under eviction serves fewer reads a second than Redis 8.10** ([kividb#251](https://github.com/kividbio/kividb/issues/251)), known in 1.2: 3 to 9% fewer on one thread under `allkeys-lfu` or `allkeys-lru` at its `maxmemory`, with the same hit rate and memory and a lower P99 latency, because choosing a key to evict costs more than in Redis. It was not measured again on 1.3.0.

Known in 1.2 and not in 1.3.0:

- **A power loss during a checkpoint could leave a gap in the append-only file** (kividb#277). The new log of a checkpoint now opens with a record of where the old log ended, and a restart replays the new log only when the old log matches it; otherwise the new log is kept aside and the old one is replayed to its last whole record.
- **Memory freed by dropping a large vector index stayed with the process** (kividb#300). On 1.3.0, with 40,000 JSON documents of 128-dimension vectors in an HNSW index, `FT.DROPINDEX ... DD` took `used_memory` from 97 MB to 2 MB or less, and the resident size fell from 119 MB to 21 MB within 8 seconds of idle without `MEMORY PURGE`, on the default and the full build.
- **Values of about 3.8 to 4 KB took more memory, and active defrag did not reach the free room in full slabs** (kividb#240). Values of 2 KiB to 26 KB are now kept in slabs at most 2.5% over their size, a `SET` over one writes it in place, and active defrag empties full slabs ([`active-defrag-full-slab-free-percent`](../reference/configuration.md#active-defrag-full-slab-free-percent)).

## Installing it

[Install KiviDB](install.md) has every image, binary and package.
