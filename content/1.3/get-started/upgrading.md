---
title: "Upgrading"
description: "Upgrading to KiviDB 1.3 from 1.2.x or 1.1, and from an earlier 1.3 release: the order to upgrade in, what applications, clients and operators will notice, and going back."
version: "1.3"
weight: 50
---

This page is for those who run KiviDB 1.1, 1.2 or an earlier 1.3 release and move to 1.3.3, the newest 1.3 release.

- From 1.3.2: read [Upgrading from 1.3.2 to 1.3.3](#upgrading-from-132-to-133).
- From 1.3.1: read that section and [Upgrading from 1.3.1 to 1.3.2](#upgrading-from-131-to-132).
- From 1.3.0: read those two sections and [Upgrading from 1.3.0 to 1.3.1](#upgrading-from-130-to-131).
- From 1.2.x: read this page from [In short](#in-short), and then the 1.3.1, 1.3.2 and 1.3.3 sections. Upgrade straight to 1.3.3, from any 1.2 release.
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

## Upgrading from 1.3.2 to 1.3.3

1.3.3 is a patch release of 1.3.0 for clients: it answers as Redis and Valkey do in places where client libraries and their test suites look closely. Files, replication and settings are those of 1.3.2.

What applications and clients notice:

- **`CLIENT TRACKING ON REDIRECT <id>` takes the connection's own id.** One RESP2 connection can track, redirect the invalidations to itself and subscribe to `__redis__:invalidate`, as the client-side cache of cashews does. 1.3.2 refused it with `ERR A client can't redirect its own tracking invalidation messages to itself`. See [Client-side caching](../guides/client-side-caching.md) and [`CLIENT TRACKING`](../commands/client-tracking.md).
- **[`CLIENT KILL`](../commands/client-kill.md) answers once the killed connections have ended (Linux).** Whoever reads the answer finds the connection closed, as with Redis, so a client such as phpredis, which looks at its socket before it uses it, sees at once that it has to connect again. The connection that sends the `CLIENT KILL`, and a replica's link, end after the answer.
- **[`GEOSEARCH`](../commands/geosearch.md) and [`GEOSEARCHSTORE`](../commands/geosearchstore.md) take `BYPOLYGON`**, as Valkey 9 does: the members inside a polygon of three corners or more.
- **[`VADD`](../commands/vadd.md) of an element that is in the set keeps its attributes**, as in Redis, unless `SETATTR` gives others. Code that counts on `VADD` to clear them has to send `SETATTR ""`. Read [the note below](#before-you-upgrade-to-133) if your application sends `VADD` again for elements with attributes.
- **ACL rules may name the empty key or channel**: `~`, `%R~`, `%W~` and `&` match the empty name only, where 1.3.2 refused them as a syntax error. [`ACL CAT <category>`](../commands/acl-cat.md) lists the commands in lower case, as Redis does: code that compares the names has to read them so.
- **A [`SLOWLOG GET`](../commands/slowlog-get.md) entry has eight elements**, as in Redis 8.10: the CPU time comes after the argument count, and is `0`, since it is not measured. Code that reads an entry by position gets one element more than before. The `CONFIG SET` that turns the slow log on is logged, as in Redis, when its time reaches the new `slowlog-log-slower-than`.
- **[`GEOPOS`](../commands/geopos.md) answers a null array for a member that is not there**, over RESP2 (`*-1`), as Redis does.
- **`INFO all` and `INFO everything` count [`keysizes`](../commands/info.md) each time** in a small keyspace (hash tables of up to 32,768 buckets in all). A larger keyspace gets a count up to 10 seconds old, as before.

Upgrade first if you use client-side caching over RESP2, `CLIENT KILL`, or `VADD` with attributes, or if a client of yours failed on one of the replies above. For everyone else on 1.3.2 it can wait. On an earlier release, upgrade for what 1.3.2 fixed, and read its section below first.

### Before you upgrade to 1.3.3

Upgrade replicas before their master. Going back to 1.3.2 works on the same files, with three things to look at first:

- **`VADD` of an element that has attributes, without `SETATTR`.** The command goes to replicas and the append-only file as it was sent; 1.3.2 clears the attributes and 1.3.3 keeps them. While a master and its replica run different releases, such a `VADD` leaves the two with different attributes, and an append-only file written by one release and replayed by the other gives the other's result. Either give the attributes in each `VADD` (`SETATTR`), which both releases treat alike, or hold these commands back during the upgrade. With the append-only file on, run `BGREWRITEAOF` on each server once it has the last of them, and see `aof_rewrite_in_progress:0` and `aof_last_bgrewrite_status:ok` in `INFO persistence` before you change the release, in either direction.
- **[`GEOSEARCHSTORE`](../commands/geosearchstore.md) with `BYPOLYGON`** goes to replicas and the append-only file as it was sent, and 1.3.2 refuses it: there, the destination key is not written. Send none before every replica runs 1.3.3. With the append-only file on, run `BGREWRITEAOF` on each server once it has the last of them, and see `aof_rewrite_in_progress:0` and `aof_last_bgrewrite_status:ok` in `INFO persistence` before you go back.
- **ACL rules with an empty pattern** (`~`, `%R~`, `%W~`, `%RW~` or `&`). 1.3.2 refuses them, and does not start with an ACL file that has an error. Before you go back, take them out of the ACL file, or out of the `user` lines of the configuration file.

From 1.3.1 or earlier, **if a server crashed and data is absent since**, copy its files before you stop it, as [described for 1.3.2](#before-you-upgrade-to-132): start 1.3.3 on the copy.

## Upgrading from 1.3.1 to 1.3.2

1.3.2 is a patch release of 1.3.0 with four fixes in what a server and its replicas have after a restart. Nothing else changes from 1.3.1: no command, setting, reply or file format.

- **After a crash, a server has everything its append-only file holds**, also when databases were swapped or keys moved before a [`FLUSHDB`](../commands/flushdb.md). The usual case is a dataset that is replaced as a whole: fill a spare database, [`SWAPDB`](../commands/swapdb.md) it into place, `FLUSHDB` the old one. Function libraries loaded before a flush are there too.
- **A replica goes on from the point its master saved only with the very dataset that point was saved for.** If the dataset differs in a single byte, the replica gets a full copy.
- **With the Tokio I/O model, a restarted master tells its replicas of every key and field that expired while it was down.**
- **Time series are found by their labels after a restart**, those made before it beside those made since: [`TS.QUERYINDEX`](../commands/ts.queryindex.md), [`TS.MGET`](../commands/ts.mget.md), [`TS.MRANGE`](../commands/ts.mrange.md) and the other commands that select by label.

Everyone on 1.1, 1.2 and 1.3 should upgrade, and first of all those who run with `appendonly yes` and use more than one database, `SWAPDB`, `MOVE` or `COPY ... DB`; who load functions and flush databases; who run replicas; or who select time series by their labels.

### Before you upgrade to 1.3.2

**If a server crashed on an earlier release and data is absent since, copy its files first, before you stop it.** The records are in the append-only file until it is rewritten, and a clean stop rewrites it as well. A snapshot of the volume is the simplest copy. Without one, with the server running:

1. Send `CONFIG SET auto-aof-rewrite-percentage 0`, and run no `SAVE`, `BGSAVE` or `BGREWRITEAOF` and connect no replica from now on: each of them can start a rewrite. Note whether `INFO persistence` shows a rewrite running already (`aof_rewrite_in_progress:1` or `rdb_bgsave_in_progress:1`).
2. Copy the files at once, in this order, those of them that are there, to a new directory: `appendonly.aof.prev`, `appendonly.aof`, `dump.kdb.gen`, `dump.kdb`.
3. Check that `dump.kdb.gen` is still the same as in the copy (or still not there), and that `INFO persistence` shows `aof_rewrite_in_progress:0` and `rdb_bgsave_in_progress:0`. If so, and none was running before step 2 either, the copy is complete. If not, a rewrite ran during the copy. **Keep this copy: it may be the only one that has the records.** Try it first, and make another one in a new directory once both are 0. Only a snapshot of the volume is sure to be whole in that case.
4. Start 1.3.3 in the directory of the copy, **as a standalone server**: with the `databases` setting of the old one if it is not 16, but without its `replicaof` and cluster settings, since a master's full copy would replace the dataset. Give it another port and **`--appendonly yes`**: without it, the log is not read. Look for your data there. The copy also has what was written up to then since the crash.
5. To go on with that dataset, keep clients from writing to the old server, wait until its `appendonly.aof` has not grown for a few seconds and `INFO persistence` shows `aof_last_write_status:ok`, and do steps 2 to 4 once more in a new directory, for the last writes. If step 3 now shows that a rewrite ran, that copy may be without the records: use the first one, which has them but not the writes made after it, and bring those over from the old server, which is still running. Then point clients and replicas to the new server; it needs `appendonly yes` from then on as well.

Stop the old server only after that, and keep its directory and the copies until you have checked the data. A server that is stopped and upgraded in its own directory starts without that data.

**Otherwise, stop the server cleanly.** `SHUTDOWN` and `SIGTERM` save the dataset first, and 1.3.3 starts from that. Upgrade replicas before their master.

**If a master crashed right after a rewrite of its append-only file and a replica came back without a full copy**, give that replica one, with the master up, [as described below](#give-replicas-a-full-copy-first-if-one-of-these-happened).

Going back to 1.3.1 works on the same files.

## Upgrading from 1.3.0 to 1.3.1

1.3.1 is a patch release of 1.3.0. It has fixes, and speed for loads made of Lua scripts such as BullMQ.

### What is in it

**Replication, clusters and persistence**

- Role changes inside `MULTI`/`EXEC` while a full sync or a save runs on the node. `EXEC` answers at once. A promotion (`REPLICAOF NO ONE`, as Sentinel sends it, or `CLUSTER RESET`) answers `OK`, and the node completes it when the full sync or the save is done. `REPLICAOF host port`, `CLUSTER REPLICATE` and `CLUSTER FAILOVER TAKEOVER` answer an error at such a moment and leave the node as it was ([Replication](../guides/replication.md#promoting-a-replica)).
- A cluster master that starts serves its slots once it knows that they are its own. It asks the other nodes first, which takes a few milliseconds when they answer ([Cluster](../guides/cluster.md#changes-in-131)).
- A cluster takeover keeps the slots, whatever order the heartbeats of the shard's earlier master come in.
- Searches in a cluster return each document once, and every document, while slots move and after a master restarts without its data. Searches from several nodes at once do not wait for each other.
- Full syncs from a live Redis or Valkey succeed however long the source takes to write its snapshot.
- [`replica-announce-ip`](../reference/configuration.md#replica-announce-ip) takes effect, so Sentinel reaches replicas behind NAT or port mapping.
- An AOF rewrite keeps a complete log on disk at every step, whenever the power goes ([Persistence](../guides/persistence.md#the-checkpoints-turn-over)).
- Every write a promoted replica takes reaches the other replicas. See [Give replicas a full copy first](#give-replicas-a-full-copy-first-if-one-of-these-happened) for groups that have had a failover.
- A master that frees its replication backlog takes a new replication ID, and a replica keeps its backlog for as long as it is a replica ([Replication](../guides/replication.md#after-a-promotion)).
- A start on a Redis data directory refuses when it would not read the data. Redis 7 and later keep the append-only file in `appendonlydir/`, which KiviDB does not read. The message names the folder and says how to go on ([Migrating from Redis](../guides/migrating-from-redis.md#4-move-the-data), [Persistence](../guides/persistence.md#a-directory-redis-wrote)).
- A replica serves its clients while it saves, and `SORT ... STORE` reaches replicas and the AOF as the list it stored.
- Time series compaction rules from 1.1 are linked when a node starts as a master or is promoted.
- A node that starts from a checkpoint's old log indexes the documents of every index the log creates: `FT.SEARCH` finds each document once, and `FT.INFO` counts it.

**Commands**

- A hash given its first field TTL keeps every field for `DUMP`, `MIGRATE` (cluster slot migration included), `HGETDEL` and `RENAMENX` that run at that moment.
- [`client-query-buffer-limit`](../reference/configuration.md#client-query-buffer-limit) holds every client, as in Redis.
- Compressed values are decoded into memory as their data arrives, in `RESTORE`, RDB files and full syncs.
- TAG filters take escaped and quoted characters as they are, so `@country:{US\*}` finds the tag `US*` ([Tag filters](../guides/search.md#tag-filters)). Spring AI's Redis vector store tests pass.
- Expressions of `FT.AGGREGATE` and `FT.HYBRID` are read as Redis reads them ([Expressions](../guides/search.md#expressions)).
- Replies closer to Redis: `VSIM` over RESP3, `VADD` with infinite components, ACL `%R~p` with `%W~p`, `FT.AGGREGATE` with `LIMIT` and `MAX` beside `SORTBY`, `SKIPINITIALSCAN`, yielded distances, and others the [changelog](https://github.com/kividbio/kividb/blob/v1.3.1/CHANGELOG.md) lists.

**Scripts and speed**

- BullMQ and other script loads run faster. `cjson.encode` and `cmsgpack.unpack` take a fraction of the time, scripts on different hash tags wait for each other less often, and [`lua-connection-affinity`](../reference/configuration.md#lua-connection-affinity), on by default, keeps the connections of a busy tag on one thread ([Scripts in parallel](../guides/parallel-scripts.md#connections-of-a-busy-tag)).
- Hundreds of busy connections are served in turn where io_uring is not allowed, as under Docker's default settings. With one worker thread and 500 connections at full load, the p99 of `GET` falls from 67 ms to 4 ms, and pipelined loads run faster ([Containers](../guides/containers.md#hundreds-of-busy-connections-on-the-tokio-loop)).
- Large values are read and written in place. A `GET` of 64 KB or more is sent from the value itself, and a large `SET` is read into the block the key keeps. Small requests beside them wait much less ([Memory](../guides/memory.md#large-values-on-the-wire)).
- Vectors are indexed beside KNN searches. A client that writes vectors does not wait behind the clients that search ([Search](../guides/search.md#changes-in-131)).
- Scripts can say `server.call(...)`, Valkey's name for `redis.call(...)`.
- Library tables and globals are read-only in scripts, as in Redis 7 and later.

The [changelog](https://github.com/kividbio/kividb/blob/v1.3.1/CHANGELOG.md) has the details.

### Who should upgrade

Everyone on 1.3.0 and earlier, and first of all:

- everyone who runs replicas: clusters, Sentinel, and replicas promoted by hand;
- servers whose Lua scripts come from several applications;
- applications that give hashes field TTLs on a server that also runs `DUMP`, `MIGRATE`, slot migrations, `HGETDEL` or `RENAMENX`;
- anyone who uses `SORT ... STORE` with replicas or an AOF;
- anyone who runs BullMQ;
- anyone with time series data that came from 1.1.

### Before you upgrade

**Order.** Upgrade replicas before their master. Upgrade each replica and wait until it has synced (`master_link_status:up` in `INFO replication`), then fail over to an upgraded replica and upgrade the old master last. In a cluster, do the same shard by shard, and wait after each restart until `CLUSTER INFO` says `cluster_state:ok`. Coming from 1.2.x, the notes of 1.3.0 apply as well.

#### Give replicas a full copy first, if one of these happened

On 1.3.0 or earlier, a replica can lack writes for good in two cases:

- **A replica was promoted** (by a failover or `REPLICAOF NO ONE`) while clients were writing. The other replicas can lack the first writes that the new master took, and so can the old master once it follows the new one.
- **The append-only file is off, and the master had no replica attached for more than an hour** ([`repl-backlog-ttl`](../reference/configuration.md#repl-backlog-ttl)). If a replica then attached and another one came back after it, the one that came back can lack what was written while it was away.

Such a replica shows no sign of it: the link is up and the offsets are equal. 1.3.1 closes both cases. The upgrade does not add the writes a replica lacks; a full copy does.

**Do this before you fail over to a replica**, since a replica that is promoted passes on what it has. Do it for every replica of the group, one at a time, with the master up:

- **Standalone or with Sentinel:** upgrade the replica to 1.3.1 and start it. Then send both commands in one go, on one connection to the replica:

      REPLICAOF NO ONE
      REPLICAOF <master host> <master port>

  Clients of the replica get `LOADING` while it loads. The configuration file is not changed: a `replicaof` line that names this master stays right, and no `CONFIG REWRITE` is needed.
- **In a cluster:** one stop does both. Take the replica out of your read traffic, since after the start it answers reads as if it had no keys until the copy is in. Stop it, delete `dump.*` and `appendonly*` in its data directory, **keep `nodes.conf*`**, and start it with 1.3.1.
- **With the KiviDB operator:** delete the replica's volume claim and its pod together, never the master's (`kubectl get pods -L kividb.io/role` shows which is which): `kubectl delete pvc data-<pod> --wait=false`, then `kubectl delete pod <pod>`. The pod comes back empty, and the operator puts it behind the master again.

Go on to the next replica once `INFO replication` says `master_link_status:up`. Then fail over to an upgraded replica and upgrade the old master. The old master needs no full copy after that: it had every write, and 1.3.1 sends it the ones that follow. A restart alone, or `REPLICAOF` or `CLUSTER REPLICATE` to the same master, does not make a full copy.

#### Check your scripts

A script that assigns to a global or to a library table gets an error, `Attempt to modify a readonly table`: `KEYS = {...}`, `string.format = ...`, `rawset(_G, ...)`. Keep your own versions in locals or in a table of your own. `KEYS[1] = ...` changes the script's own table and works. See [Scripting](../guides/scripting.md#differences-from-redis).

#### Check your configuration

- [`replica-announce-ip`](../reference/configuration.md#replica-announce-ip): an address already in a configuration file takes effect with this version. Make sure that it is the right one before you upgrade, since Sentinel and clients will use it.
- [`client-query-buffer-limit`](../reference/configuration.md#client-query-buffer-limit): a client that sends one argument larger than the limit (1 GB unless you set it), or that queues more than the limit inside `MULTI`, is disconnected with no error reply. If you set a low limit, check it against your largest values.
- [`repl-timeout`](../reference/configuration.md#repl-timeout) (60 seconds unless you set it) also covers a replica that receives a full sync: one that takes no part of the data for that long is disconnected. A slow replica that keeps taking data stays connected.
- [`repl-backlog-ttl`](../reference/configuration.md#repl-backlog-ttl) (an hour unless you set it): a master that has had no replica for that long frees its backlog and takes a new replication ID, and a replica that was away for longer takes a full copy when it comes back.
- [`lua-connection-affinity`](../reference/configuration.md#lua-connection-affinity) is `yes` by default. It acts only in a build with Lua, on io_uring; `no` turns it off.
- ACL users with both `%R~p` and `%W~p` for one pattern may run commands that read and write a key of that pattern, as in Redis. Look through your users if you relied on the two being apart.

#### Copies of the data directory

During an AOF rewrite the log is called `appendonly.aof.prev` for a time, until the new `appendonly.aof` takes its place. A backup that copies the files of a running server must take `appendonly.aof.prev` as well, when it is there, together with `dump.kdb` and `appendonly.aof`. A server that finds a new log without the old one it follows does not start, and its message says how to go on. See [Persistence](../guides/persistence.md#the-checkpoints-turn-over).

A start on a directory that Redis wrote refuses when it would not read the data: if it holds `appendonlydir/` and no `dump.kdb`, see [Persistence](../guides/persistence.md#a-directory-redis-wrote).

#### Restarts in a cluster

A master that starts answers `CLUSTERDOWN` until the other nodes have told it that no replica took its place. That takes a few milliseconds when they answer, and about 2 seconds when one of them is down or runs an earlier version, as during this upgrade. When most masters are down it waits until enough of them are back; with `cluster-require-full-coverage no` it waits for two node timeouts at most. Commands that write without naming a key (`FLUSHALL`, `FUNCTION LOAD`, `FT.CREATE`) wait for it too, with the same answer. If a replica took its place and is gone for good, the log names it and says what to do. See [Cluster](../guides/cluster.md#changes-in-131).

#### Check your clients

- **`VSIM` over RESP3** answers `WITHSCORES` and `WITHATTRIBS` with a map: scores are doubles, and an element without attributes has a null. Client libraries written for Redis read it. Code of your own that reads 1.3.0's flat array needs a change. RESP2 replies are the same as in 1.3.0.
- **`VADD` refuses a vector with an infinite component.**
- **TAG filters** read an escaped or quoted character as a character of the tag, as Redis does: `{US\*}` and `{"US*"}` find the tag `US*`, and `{US*}` finds the tags that start with `US`. In a tag given as a parameter, a backslash before punctuation or a space is an escape: `PARAMS 2 c "US\*"` is the tag `US*`. If your tags hold backslashes, write `\\` for each. A client that builds a clause from text it was given escapes every character that is not a letter, a digit or `_`, or passes the tag as a parameter. See [Tag filters](../guides/search.md#tag-filters).
- **`FT.AGGREGATE`:** a `LIMIT` just before a `SORTBY` pages the sorted rows, `MAX 0` is no limit, and the total leaves out the rows a later `FILTER` drops.
- **Expressions of `FT.AGGREGATE` and `FT.HYBRID`** (`FILTER`, `APPLY`) are read whole or refused with an error: a string that is not closed, a character that is no part of an expression, an unknown function, or more than 64 levels or 1,024 parts. Strings are in `"..."` or `'...'`, and `\"` in one is a quote. Run the expressions your application sends once against 1.3.1 before you upgrade.
- **Comparisons in expressions** follow Redis: two texts compare as texts, and as numbers only when one side is a number. `@code == "100"` finds `100` and not `1e2`; write `@code == 100` to compare numbers. Two TEXT fields that hold numbers are two texts: write `@qty * 1 < @max * 1`.
- **`FT.AGGREGATE` refuses words it does not know.** An expression is one argument. `INKEYS` and `INFIELDS`, which `FT.AGGREGATE` does not have here, are errors.
- **Index filters.** An index made by an earlier release keeps the meaning its `FILTER` had. To have it read by the new rules, drop the index and create it again. An index made on 1.3.1 can have a `FILTER` that 1.3.0 does not read: a replica on 1.3.0 goes on without that index, and 1.3.0 does not start on a snapshot that holds it. Create such indexes after the whole upgrade, and keep a snapshot from before the upgrade if you may go back.
- **`SMOVE`** announces the emptied source (`del`) before the destination's `sadd`.

#### `SORT ... STORE`

1.3.1 sends the stored list to replicas and to the append-only file, where earlier versions send the `SORT` itself. While a master runs an earlier version, a replica on 1.3.1 runs each `SORT` as it comes. Once the master is upgraded, run again the `SORT ... STORE` commands whose results you keep, so that replicas hold the master's list. A very large result counts by its size towards `client-output-buffer-limit replica`.

#### Searches in a cluster

- While some nodes run 1.3.0, a search that runs as slots move can still return a document twice or count it twice. Finish the upgrade before you move slots.
- A search answers `CLUSTERDOWN` while a node may hold only part of its documents, for instance after a master came back without its data. Retry it.
- `FT.CREATE`, `FT.ALTER` and `FT.DROPINDEX` answer an error when a master has not replied for 5 seconds.

#### Time series from 1.1

1.3.0 asked for [`TS.CREATERULE`](../commands/ts.createrule.md) to be run again for each compaction rule of a series written by 1.1. 1.3.1 links those rules itself, so upgrading from 1.1 there is nothing to run by hand. A rule run again on 1.3.0 is kept as it is. 1.3.1 links rules only in a dataset where no series names its source: if you ran `TS.CREATERULE` again on 1.3.0 for some rules and not others, run it for the rest. Buckets that closed while a rule was not linked are not computed afterwards.

### Running BullMQ

- **Put each queue name in braces**, such as `{emails}`. Queues then run in parallel. Without braces their scripts run one at a time.
- **Use a build with Lua on io_uring.** [`lua-connection-affinity`](../reference/configuration.md#lua-connection-affinity) is `yes` by default: the connections that send BullMQ's scripts move to the thread of their queue, and busy queues are spread over the threads. It does nothing on Tokio, which is what runs under Docker's default settings: see [Containers](../guides/containers.md#io_uring). See [Scripts in parallel](../guides/parallel-scripts.md#connections-of-a-busy-tag).

### Hundreds of connections on few worker threads

Where io_uring is not allowed, every busy connection now has its turn. With two worker threads and 2,000 connections that each wait for one reply at a time, this costs up to 10 % of the requests a second, and the p99 is four to five times lower. If you run such a load and need the rate, give the server more worker threads (`--threads`) or allow io_uring. The figures are in [Containers](../guides/containers.md#hundreds-of-busy-connections-on-the-tokio-loop).

### Vectors written while clients search

Indexing takes CPU time that searches would otherwise have. While clients write vectors, searches on a server whose CPUs are all busy get slower; with no writes, or with writes to a `FLAT` index in transactions, their speed is the same as in 1.3.0. The figures for both are in [Search](../guides/search.md#changes-in-131). `FT.AGGREGATE`, `FT.HYBRID`, `VSIM` and searches across a cluster run where they ran in 1.3.0.

## Going back to 1.2.x

- **Snapshots.** The files 1.3.0 writes by default are the ones 1.2.x reads. [`rdbcompression`](../reference/configuration.md#rdbcompression) is `no` until you set it.
- **Compressed snapshots.** With `rdbcompression yes`, `dump.kdb`, the append-only file's base and a backup's BASE start with `KIVIDBZ1`, which 1.2.2 and earlier refuse (`bad magic`), and do not start on, changing nothing on disk. The way back: `CONFIG SET rdbcompression no` and `SAVE` (or `BGREWRITEAOF` with the append-only file on), or convert a file with `kividb kdb-decompress dump.kdb dump-plain.kdb`. Replication across versions keeps working either way: a 1.3 master sends a 1.2.x replica the plain image. The default is planned to become `yes` in a later release.
- **New types.** A snapshot or append-only checkpoint that holds a Bloom filter, Cuckoo filter, Count-min sketch, Top-K sketch or t-digest, a time series made with `IGNORE`, an index with a `GEO` or `GEOSHAPE` field, or a `Q8` or `BIN` vector set cannot be read by 1.2.x: it refuses the file and does not start. Delete those first (`DUMP` moves the probabilistic types to Redis, t-digests aside), or keep a backup from before the upgrade.
- **Append-only file.** After a checkpoint of 1.3.0, the new log opens with `KIVIDB.AOF-OLD-LOG-END`. A 1.2.x server passes over it with a warning (`unknown command 'KIVIDB.AOF-OLD-LOG-END'`) and loads every write, but a node stopped cleanly on a log that holds only that record does not go on from its saved replication point: a replica asks for a full sync. A `SAVE` or `BGREWRITEAOF` under 1.2.x writes a log without the record.

## Upgrading from 1.1 to 1.2

KiviDB 1.1 gets no further release. From 1.1, upgrade to 1.3.0 in one step, and read the [1.2 upgrading page](../../1.2/get-started/upgrading.md#upgrading-from-11-to-12) as well: it lists what 1.2 changed (the append-only file, shutdown and replication, scripts, search, memory, and the removal of `GEODELBYMEMBER`), and all of it applies to a server that comes from 1.1. The order is the same: replicas first, then their master.

## Known issues in 1.3

Fixed in 1.3.3:

- **`CLIENT TRACKING ... REDIRECT` refused the client's own id**, so one RESP2 connection could not track and take its invalidations itself.
- **`CLIENT KILL` answered before the killed connection had ended**, so a client that looks at its socket before it uses it could still find the connection open.
- **`GEOSEARCH` and `GEOSEARCHSTORE` did not take `BYPOLYGON`**, which Valkey 9 has.
- **`VADD` of an element that was in the set removed its attributes.**
- **ACL rules `~`, `%R~`, `%W~` and `&` with nothing after them were refused**, and `ACL CAT <category>` named commands in upper case.
- **A `SLOWLOG GET` entry had seven elements, and `GEOPOS` answered a null bulk string for a member that was not there** over RESP2.
- **`INFO all` could give a count of `keysizes` up to 10 seconds old for a small keyspace.**

Fixed in 1.3.2:

- **After a crash, a server with an append-only file could come back without keys that `SWAPDB`, `MOVE`, `COPY ... DB` or a script had put in another database before a `FLUSHDB`**, and without function libraries loaded before a flush.
- **A replica could go on from a saved point with a dataset that point was not saved for**, after its master crashed right after a rewrite of its append-only file. In 1.3.2 it gets a full copy.
- **Time series made before a restart were not found by their labels after it.** They could be read by their keys.

Fixed in 1.3.1:

- **`repl-timeout` did not apply to a replica receiving a full sync** ([kividb#1176](https://github.com/kividbio/kividb/issues/1176)). A replica whose connection took no bytes in the middle of a full sync was disconnected when its connection closed, which could take minutes after the replica's host had gone. In 1.3.1 the master disconnects a replica that takes no part of the payload for `repl-timeout`.
- **`replica-announce-ip` was accepted and not used during replication** ([kividb#1157](https://github.com/kividbio/kividb/issues/1157)). In 1.3.1 it is sent to the master and listed in `INFO replication` and `ROLE`.
- **`TS.CREATERULE` had to be run again for each compaction rule of a series written by 1.1.** In 1.3.1 the rules are linked when a node starts as a master, or is promoted.
- **A hash given its first field TTL could be read without some of its fields** by `DUMP`, `MIGRATE`, `HGETDEL` and `RENAMENX` that ran at that moment.

Known in 1.3.0, 1.3.1, 1.3.2 and 1.3.3:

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
