---
title: "Upgrading"
description: "Upgrading to KiviDB 1.3 from 1.2.x or 1.1, and from 1.3.0 to 1.3.1: the order to upgrade in, what applications, clients and operators will notice, and going back."
version: "1.3"
weight: 50
---

This page is for those who run KiviDB 1.2.0, 1.2.1, 1.2.2, 1.1 or 1.3.0 and move to 1.3.1, the newest 1.3 release.

- From 1.3.0: read [Upgrading from 1.3.0 to 1.3.1](#upgrading-from-130-to-131).
- From 1.2.x: read this page from [In short](#in-short), and then the 1.3.1 section. Upgrade straight to 1.3.1, from any 1.2 release.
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

## Upgrading from 1.3.0 to 1.3.1

1.3.1 is a patch release of 1.3.0. It has fixes, and speed for loads made of Lua scripts such as BullMQ. Everyone on 1.3.0 and earlier should upgrade, and first of all: clusters, and deployments whose replicas are promoted by Sentinel or by `MULTI`/`EXEC` scripts; servers whose Lua scripts come from several applications; applications that give hashes field TTLs on a server that also runs `DUMP`, `MIGRATE`, slot migrations, `HGETDEL` or `RENAMENX`; anyone who uses `SORT ... STORE` with replicas or the append-only file; anyone who runs BullMQ; anyone with time series data that came from 1.1.

**Order.** Upgrade replicas before their master. Upgrade each replica and wait until it has synced (`master_link_status:up` in `INFO replication`), then fail over to an upgraded replica and upgrade the old master last. In a cluster, do the same shard by shard, and wait after each restart until `CLUSTER INFO` says `cluster_state:ok`. Coming from 1.2.x, the notes of 1.3.0 apply as well.

**Restarts in a cluster.** PENDING-131-RESTART (the wait of a restarted master: what a client sees, how long it lasts, the log line, and `cluster-require-full-coverage no`)

**Check your scripts.** A script that assigns to a global or to a library table gets an error, `Attempt to modify a readonly table`: `KEYS = {...}`, `string.format = ...`, `rawset(_G, ...)`. Keep your own versions in locals or in a table of your own. `KEYS[1] = ...` changes the script's own table and works. See [Scripting](../guides/scripting.md#differences-from-redis).

**Check your configuration.**

- [`replica-announce-ip`](../reference/configuration.md#replica-announce-ip): an address already in a configuration file takes effect with this version. Make sure that it is the right one before you upgrade, since Sentinel and clients will use it.
- [`client-query-buffer-limit`](../reference/configuration.md#client-query-buffer-limit): a client that sends one argument larger than the limit (1 GB unless you set it), or that queues more than the limit inside `MULTI`, is disconnected, with no error reply. If you set a low limit, check it against your largest values.
- ACL users with both `%R~p` and `%W~p` for one pattern may run commands that read and write a key of that pattern, as in Redis. Look through your users if you relied on the two being apart.
- [`repl-timeout`](../reference/configuration.md#repl-timeout) also covers a replica receiving a full sync: a replica that takes no part of the payload for that long is disconnected. The default is 60 seconds.

**Check your clients.**

- `VSIM` over RESP3 answers `WITHSCORES` and `WITHATTRIBS` with a map: scores are doubles, and an element without attributes has a null. Client libraries written for Redis read it. Code of your own that reads 1.3.0's flat array needs a change. RESP2 replies are the same as in 1.3.0.
- `VADD` refuses a vector with an infinite component.
- TAG filters read an escaped or quoted character as a character of the tag, as Redis does: `{US\*}` and `{"US*"}` find the tag `US*`, and `{US*}` finds the tags that start with `US`. In a tag given as a parameter, a backslash before punctuation or a space is an escape: `PARAMS 2 c "US\*"` is the tag `US*`. If your tags hold backslashes, write `\\` for each. A client that builds a clause from text it was given escapes every character that is not a letter, a digit or `_`, or passes the tag as a parameter. See [Tag filters](../guides/search.md#tag-filters).
- `FT.AGGREGATE`: a `LIMIT` just before a `SORTBY` pages the sorted rows, `MAX 0` is no limit, and the total leaves out the rows a later `FILTER` drops.
- `SMOVE` announces the emptied source (`del`) before the destination's `sadd`.

**`SORT ... STORE`.** 1.3.1 sends the stored list to replicas and to the append-only file, where earlier versions send the `SORT` itself. While a master runs an earlier version, a replica on 1.3.1 runs each `SORT` as it comes. Once the master is upgraded, run again the `SORT ... STORE` commands whose results you keep, so that replicas hold the master's list. A very large result counts by its size towards `client-output-buffer-limit replica`.

**The append-only file.** A rewrite keeps a complete log on disk at every step, whenever the power goes. A checkpoint now moves `appendonly.aof` to `appendonly.aof.prev` and syncs the directory before the new log takes its name; the files are those 1.3.0 writes and reads. From the move to the turn-over, which takes as long as the capture of the dataset, the log is `appendonly.aof.prev` only: a copy of the data directory made then must take it with `dump.kdb`. A start on a checkpoint's new log without its old log stops, also when there is no save number (`dump.kdb.gen`) and no dump on disk, and says how to go on. See [Persistence](../guides/persistence.md#the-checkpoints-turn-over).

**Searches in a cluster.**

- While some nodes run 1.3.0, a search that runs as slots move can still return a document twice or count it twice. Finish the upgrade before you move slots.
- A search answers `CLUSTERDOWN` while a node may hold only part of its documents, for instance after a master came back without its data. Retry it.
- `FT.CREATE`, `FT.ALTER` and `FT.DROPINDEX` answer an error when a master has not replied for 5 seconds.

**Time series from 1.1.** 1.3.0 asked for [`TS.CREATERULE`](../commands/ts.createrule.md) to be run again for each compaction rule of a series written by 1.1. 1.3.1 links those rules itself, so upgrading from 1.1 there is nothing to run by hand. A rule run again on 1.3.0 is kept as it is. 1.3.1 links rules only in a dataset where no series names its source: if you ran `TS.CREATERULE` again on 1.3.0 for some rules and not others, run it for the rest. Buckets that closed while a rule was not linked are not computed afterwards.

**Running BullMQ.** Put each queue name in braces, such as `{emails}`: queues then run in parallel, and without braces their scripts run one at a time. Use a build with Lua and turn on [`lua-connection-affinity`](../reference/configuration.md#lua-connection-affinity), in the configuration file or with `CONFIG SET lua-connection-affinity yes`. Its default: PENDING-131-AFFINITY. It needs io_uring. See [Scripts in parallel](../guides/parallel-scripts.md#connections-of-a-busy-tag).

**What else is in it.** Role changes inside `MULTI`/`EXEC` while a full sync or a save runs on the node ([Replication](../guides/replication.md#promoting-a-replica)); a cluster takeover that keeps the slots; searches in a cluster that return each document once ([Cluster](../guides/cluster.md#changes-in-131)); full syncs from a live Redis or Valkey that succeed however long the source takes to write its snapshot; a replica that serves its clients while it saves; a hash given its first field TTL that keeps every field for `DUMP`, `MIGRATE` (slot migration included), `HGETDEL` and `RENAMENX` that run at that moment; compressed values decoded into memory as their data arrives, in `RESTORE`, RDB files and full syncs; `server.call(...)` in scripts; and vectors indexed beside KNN searches ([Search](../guides/search.md#changes-in-131)). TAG filters that read escaped and quoted characters as Redis does ([Search](../guides/search.md#tag-filters)); an index made since the last snapshot that has all its documents after a crash (PENDING-131-INDEX). The [changelog](https://github.com/kividbio/kividb/blob/v1.3.1/CHANGELOG.md) has the details.

**Vectors written while clients search.** PENDING-131-1209 (the figures and the behaviour with small vectors; see [Search](../guides/search.md#changes-in-131)).

## Going back to 1.2.x

- **Snapshots.** The files 1.3.0 writes by default are the ones 1.2.x reads. [`rdbcompression`](../reference/configuration.md#rdbcompression) is `no` until you set it.
- **Compressed snapshots.** With `rdbcompression yes`, `dump.kdb`, the append-only file's base and a backup's BASE start with `KIVIDBZ1`, which 1.2.2 and earlier refuse (`bad magic`), and do not start on, changing nothing on disk. The way back: `CONFIG SET rdbcompression no` and `SAVE` (or `BGREWRITEAOF` with the append-only file on), or convert a file with `kividb kdb-decompress dump.kdb dump-plain.kdb`. Replication across versions keeps working either way: a 1.3 master sends a 1.2.x replica the plain image. The default is planned to become `yes` in a later release.
- **New types.** A snapshot or append-only checkpoint that holds a Bloom filter, Cuckoo filter, Count-min sketch, Top-K sketch or t-digest, a time series made with `IGNORE`, an index with a `GEO` or `GEOSHAPE` field, or a `Q8` or `BIN` vector set cannot be read by 1.2.x: it refuses the file and does not start. Delete those first (`DUMP` moves the probabilistic types to Redis, t-digests aside), or keep a backup from before the upgrade.
- **Append-only file.** After a checkpoint of 1.3.0, the new log opens with `KIVIDB.AOF-OLD-LOG-END`. A 1.2.x server passes over it with a warning (`unknown command 'KIVIDB.AOF-OLD-LOG-END'`) and loads every write, but a node stopped cleanly on a log that holds only that record does not go on from its saved replication point: a replica asks for a full sync. A `SAVE` or `BGREWRITEAOF` under 1.2.x writes a log without the record.

## Upgrading from 1.1 to 1.2

KiviDB 1.1 gets no further release. From 1.1, upgrade to 1.3.0 in one step, and read the [1.2 upgrading page](../../1.2/get-started/upgrading.md#upgrading-from-11-to-12) as well: it lists what 1.2 changed (the append-only file, shutdown and replication, scripts, search, memory, and the removal of `GEODELBYMEMBER`), and all of it applies to a server that comes from 1.1. The order is the same: replicas first, then their master.

## Known issues in 1.3

Fixed in 1.3.1:

- **`repl-timeout` did not apply to a replica receiving a full sync** ([kividb#1176](https://github.com/kividbio/kividb/issues/1176)). A replica whose connection took no bytes in the middle of a full sync was disconnected when its connection closed, which could take minutes after the replica's host had gone. In 1.3.1 the master disconnects a replica that takes no part of the payload for `repl-timeout`.
- **`replica-announce-ip` was accepted and not used during replication** ([kividb#1157](https://github.com/kividbio/kividb/issues/1157)). In 1.3.1 it is sent to the master and listed in `INFO replication` and `ROLE`.
- **`TS.CREATERULE` had to be run again for each compaction rule of a series written by 1.1.** In 1.3.1 the rules are linked when a node starts as a master, or is promoted.
- **A hash given its first field TTL could be read without some of its fields** by `DUMP`, `MIGRATE`, `HGETDEL` and `RENAMENX` that ran at that moment.

Known in 1.3.0 and 1.3.1:

- **`FT.AGGREGATE` with `SORTBY ... FILTER ... LIMIT` pages what the filter left, where Redis pages first** ([kividb#1135](https://github.com/kividbio/kividb/issues/1135)). A `LIMIT` just before `SORTBY`, and `SORTBY ... MAX`, are fixed in 1.3.1.
- **The first million keys take more resident memory than in 1.2.2:** 160.6 bytes a key against 153.5 at 1M keys of 100 B. From 5M keys on, 1.3.0 takes the same or less.
- **`redis-cli --cluster reshard` under heavy writes** ([kividb#310](https://github.com/kividbio/kividb/issues/310)), known in 1.2: a reshard of 128 slots from a node with 2 million keys, under 100,000 writes a second, took 12 to 27 minutes, and the node's write p99 rose to about a second with the io_uring I/O model. No write was dropped. 1.3.0 keeps each key in the store shard of its slot, so `CLUSTER GETKEYSINSLOT` and `COUNTKEYSINSLOT` look at one shard, and a reshard of 1,200 slots takes 28 to 36 seconds on the release's test cluster; it was not measured again under 100,000 writes a second.
- **A cache under eviction serves fewer reads a second than Redis 8.10** ([kividb#251](https://github.com/kividbio/kividb/issues/251)), known in 1.2: 3 to 9% fewer on one thread under `allkeys-lfu` or `allkeys-lru` at its `maxmemory`, with the same hit rate and memory and a lower P99 latency, because choosing a key to evict costs more than in Redis. It was not measured again on 1.3.0.

Known in 1.2 and not in 1.3.0:

- **A power loss during a checkpoint could leave a gap in the append-only file** (kividb#277). The new log of a checkpoint now opens with a record of where the old log ended, and a restart replays the new log only when the old log matches it; otherwise the new log is kept aside and the old one is replayed to its last whole record.
- **Memory freed by dropping a large vector index stayed with the process** (kividb#300). On 1.3.0, with 40,000 JSON documents of 128-dimension vectors in an HNSW index, `FT.DROPINDEX ... DD` took `used_memory` from 97 MB to 2 MB or less, and the resident size fell from 119 MB to 21 MB within 8 seconds of idle without `MEMORY PURGE`, on the default and the full build.
- **Values of about 3.8 to 4 KB took more memory, and active defrag did not reach the free room in full slabs** (kividb#240). Values of 2 KiB to 26 KB are now kept in slabs at most 2.5% over their size, a `SET` over one writes it in place, and active defrag empties full slabs ([`active-defrag-full-slab-free-percent`](../reference/configuration.md#active-defrag-full-slab-free-percent)).

## Installing it

[Install KiviDB](install.md) has every image, binary and package.
