---
title: "Migrating from Redis"
description: "Move an application and its data from Redis to KiviDB: the build, the port, the configuration, the three ways to move the data, and what to check."
version: "1.3"
weight: 100
---

KiviDB speaks Redis's protocol, RESP2 and RESP3, so Redis clients connect to it unchanged. What does change, in the order you will meet it:

## 1. Choose the build

The default build has no Lua. If the application runs scripts, as most job queues do (BullMQ and Sidekiq among them), use the `lua` build, or `full` for Lua and TLS (also the `kividb-full` apt and dnf packages): see [Choose a build](../get-started/builds.md). To find out whether it does, look on Redis for `cmdstat_eval`, `cmdstat_evalsha` and `cmdstat_fcall` in `INFO commandstats`.

Scripts run on Lua 5.4, where Redis runs Lua 5.1. Most move over unchanged, and `string.format('%d', x)` takes an `x` with a fraction as on Redis. One thing to look for: a number divided with `/` is a float, written `5.0` and not `5`, so a key or a value built with `..` or `tostring` from a division differs. Wrap the division in `math.floor(...)` or format it with `string.format('%d', ...)`. See [Scripting](scripting.md#differences-from-redis).

A build without Lua answers the scripting commands with an error that names the build to use, rather than ignoring them. One without TLS does not start with `--tls-port`.

## 2. The port and the network

- **KiviDB listens on 6380**, not 6379, so that the two can run on one machine while you move. `--port 6379` takes Redis's place.
- **KiviDB listens on IPv4 and IPv6** by default, as Redis does: [`bind`](../reference/configuration.md#bind) is `* -::*`, and takes the same lists as Redis's (`bind 127.0.0.1 -::1`, with `-` for an address the host may not have).
- **Protected mode** is on: without a password, and without `--bind`, only clients on the same machine (`127.0.0.1`, `::1`) are accepted. Set [`requirepass`](../reference/configuration.md#requirepass), or users, before it is reached over the network. The Docker image starts with `--protected-mode no`; arguments given to `docker run` replace that. See [Security](security.md).

## 3. The configuration

KiviDB reads a configuration file like Redis's, `name value` a line, from `--configfile` (by default `/etc/kividb/kividb.conf`). Most settings have Redis's names. [Configuration](../reference/configuration.md) lists every one, and says whether the file takes it.

**A `redis.conf` can be carried over; read the warnings it gives.** Redis settings for machinery KiviDB does not have (`io-threads`, `hz`, `tcp-backlog`, `lazyfree-lazy-eviction`, …) are accepted with a warning in the log, one a line, and do nothing:

```
[WARN] redis.conf: line 1: 'io-threads' is accepted but has no effect: KiviDB has no such setting
```

`timeout`, `tcp-keepalive`, `replica-serve-stale-data`, `lazyfree-lazy-user-del` and `rdbcompression` are in effect, as in Redis. A line that is neither KiviDB's nor Redis's, a misspelt name among them, stops the server, with the line's number. So do `include`, `loadmodule`, `rename-command`, a `cluster-*` setting KiviDB does not have, and a `dbfilename` other than `dump.rdb` or `dump.kdb`. Before 1.2, some Redis settings that `CONFIG SET` took stopped the server in the file.

| Redis setting | In KiviDB |
|---|---|
| `io-threads` | No effect: commands run on every core. [`threads`](../reference/configuration.md#threads) sets how many: the CPUs available to the process minus 2, all of them below 4. |
| `daemonize` | `no` is accepted quietly; `yes` is accepted with a warning and has no effect: KiviDB runs in the foreground. Use systemd, Docker or a process supervisor. |
| `save 3600 1` | No effect: there is no snapshot on a schedule. Use the append-only file, or `BGSAVE`. |
| `dbfilename`, `appendfilename` | `dump.kdb` and `appendonly.aof`; `CONFIG GET dbfilename` answers `dump.kdb`, and `CONFIG GET dir` says where to find it. |
| `maxclients` | Enforced, as in Redis, within the open-file limit: see [`maxclients`](../reference/configuration.md#maxclients). |
| `lazyfree-lazy-expire` | Picks whether an expired key reaches replicas and the append-only file as `UNLINK` (`yes`) or `DEL` (`no`). The other `lazyfree-*` settings have no effect. All take only `yes` or `no`, as in Redis: another value stops the server. |
| `latency-tracking`, `latency-tracking-info-percentiles` | As in Redis: whether `INFO latencystats` reports, and which percentiles. |
| `client-output-buffer-limit` | In effect. A replica has no soft limit by default; its hard limit is the same setting as `repl-replica-max-backlog-bytes`, and the last line that sets it wins. A carried-over `client-output-buffer-limit replica 256mb 64mb 60` turns the 64 MB soft limit on and puts the hard limit at 256 MB. Leave it out to keep KiviDB's defaults. |
| `appendfsync` | As in Redis since 1.2.1: `always` syncs each write before it is acknowledged, `everysec`, the default, once a second. `no` syncs once a second too. In 1.2.0, `always` was accepted with a warning and the file was synced once a second. |
| `loadmodule` | Not supported: the server does not start. Search, JSON, time series, vector sets, Bloom filters, Cuckoo filters, Count-min sketches, Top-K and t-digests are built in. |
| `rename-command` | Not supported: the server does not start. Use ACL rules. |
| Sentinel | Keep your Redis Sentinels: they manage KiviDB nodes. Start each node from a configuration file (`--configfile`), so the role Sentinel gives it survives a restart; see [Sentinel](sentinel.md). Or use a cluster, which fails over on its own. |

## 4. Move the data

Three ways, from the simplest to the one with the least downtime.

**Copy the snapshot.** Stop writes to Redis, run `SAVE` there, and put its `dump.rdb` in KiviDB's working directory, [`dir`](../reference/configuration.md#dir). KiviDB loads it at startup when there is no `dump.kdb`, and writes `dump.kdb` from then on.

**Load it from elsewhere.** `kividb --preload-file rdb:/path/to/dump.rdb` loads that file instead of the working directory's. A server that cannot load it does not start, rather than starting empty.

**Replicate from Redis.** Make KiviDB a replica of the Redis server:

```
> REPLICAOF redis.internal 6379
OK
```

with [`masterauth`](../reference/configuration.md#masterauth) if Redis has a password. It copies Redis's dataset, then follows its writes. Redis makes a snapshot first, and since 1.3.1 KiviDB waits for it however long that takes: Redis and Valkey send an empty line every second meanwhile, and [`repl-timeout`](../reference/configuration.md#repl-timeout) counts from the last one. Once the initial copy is complete, cut over in this order:

1. Stop every application writer to Redis, including background jobs, and keep them stopped until the switch is complete.
2. Check `INFO replication` on KiviDB: `master_link_status` must be `up` and `master_sync_in_progress` must be `0`. Record `master_repl_offset` from Redis's `INFO replication`, then wait for KiviDB's `slave_repl_offset` to reach at least that value. Compare `DBSIZE` and sample keys and their TTLs as additional checks; these do not replace the offset check.
3. Promote KiviDB with [`REPLICAOF NO ONE`](../commands/replicaof.md) and confirm that [`ROLE`](../commands/role.md) reports `master`.
4. Point the application and background jobs at KiviDB, then resume writes there. Keep the old Redis server fenced from application writes so old connections cannot write to it.

Switching clients before promotion exposes their writes to `READONLY` errors. A timed `CLIENT PAUSE ... WRITE` on Redis is only a temporary fence: if it expires before promotion, pause again and repeat the catch-up check. Prevent old writers from using Redis after the pause expires.

What comes across, from Redis 6.2 to 8.12, and from Valkey 7.2 to 9.1:

- strings, lists, sets, sorted sets, hashes and streams, with their times to live, and the times to live of hash fields (Redis 7.4 and later). Files, full syncs and `DUMP` payloads (`RESTORE`, `MIGRATE`) are read up to Redis 8.12's, RDB 17; a newer one is refused with `ERR DUMP payload version or checksum are wrong`;
- JSON documents, and function libraries;
- Bloom filters, Cuckoo filters, Count-min sketches and Top-K sketches, which load and answer as they did on Redis, from an RDB file, a full sync, `RESTORE` and `MIGRATE`; a Count-min sketch made with a `CELL_SIZE` other than 4 is refused;
- Valkey's files, full syncs and `DUMP` payloads, including Valkey 9's format (a `VALKEY080` header) and its hashes with field TTLs. Valkey 9.2's format (RDB 81) is refused;
- Dragonfly's and KeyDB's files and `DUMP` payloads, hash field TTLs included.
- HyperLogLogs, sparse and dense (below).

What does not:

- **search indexes**: KiviDB builds its own. Run `FT.CREATE` again after the move, and `FT.DICTADD`; it indexes the keys already there;
- **a roaring bitmap and a set whose members have TTLs** (Redis 8.12): refused, naming the key, since KiviDB has neither. A roaring bitmap is `TYPE bitmap`, written while `bitmap-default-roaring` is `yes`; a set with member TTLs comes from `SPEXPIRE`:

  ```
  ERR Bad data format: the key is a Redis 8.12 roaring bitmap (TYPE bitmap, RDB type 33), which KiviDB does not have
  ```

  Before moving, rewrite a roaring bitmap as a plain one, and copy such a set into a new key with `SMEMBERS` and `SADD`;
- **t-digests**: refused, naming the key. Add the values again;
- **time series and vector sets**: a snapshot with any is refused, all of it, rather than loaded in part. A replica of a Redis master that has such keys copies nothing, and tries again until they are gone. Delete them on Redis before the copy, or move the other keys with [`MIGRATE`](../commands/migrate.md), and create these again on KiviDB, from the application or from what Redis returns for them.

HyperLogLogs come across, sparse and dense, and are counted as Redis counts them; a `PFADD` to one copied from Redis writes it back dense, in Redis's form. KiviDB's own, those made by `PFADD` here, are hashed differently until [`hll-write-format`](../reference/configuration.md#hll-write-format) is `redis`: set it, on every node, once nothing older than 1.2 reads them. The two kinds cannot be merged or counted together: `PFMERGE` and a `PFCOUNT` of several keys refuse the mix, `ERR Cannot merge HyperLogLogs with different hash formats.`.

`MIGRATE` from Redis to KiviDB works for strings, lists, sets, sorted sets, hashes, streams, HyperLogLogs and the probabilistic types, so a few keys can be moved from a running Redis without a snapshot:

```
redis> MIGRATE kividb.internal 6380 "" 0 5000 KEYS user:1 user:2
OK
```

**A Redis 7 or later data directory.** Redis 7 and later, and Valkey, keep the append-only file in a folder, `appendonlydir/`, beside `dump.rdb`. KiviDB reads `dump.rdb` and does not read the folder, so a Redis run with `appendonly yes` and `save ""` leaves no snapshot to read, and one killed between two saves leaves a snapshot older than the folder. A KiviDB started on such a directory with no `dump.kdb` refuses to start (exit status 1), names the folder and changes nothing, unless the folder holds no data or `dump.rdb` holds all of it. To go on: (a) in Redis, run `SAVE`, stop it cleanly (`SHUTDOWN`), move `appendonlydir` out of the data directory and start KiviDB again: it loads `dump.rdb`, and `dump.kdb` from its first save on; (b) start KiviDB on an empty directory with `REPLICAOF` to the running Redis; (c) to start without that data, move the folder away. If you copied the directory without keeping the files' times (`cp -r` without `-p`), KiviDB cannot tell that `dump.rdb` is current and refuses: copy with `cp -a` or `rsync -a`, or take (a) or (c). The same goes for the folder that `appenddirname` names, and for the `appendonly.aof` of Redis 6 and earlier when it begins with an RDB preamble. See [Persistence](persistence.md#a-directory-redis-wrote).

## 5. Persistence

Turn on the append-only file, `--aof` or `appendonly yes`, for writes to survive a crash: without it, data is on disk only after `SAVE` or `BGSAVE`, and at a clean shutdown. With it, as in Redis, a write is acknowledged once its record is in the file, so a process that is killed keeps every acknowledged write; a clean shutdown keeps everything, and a machine that loses power keeps all but the last second, as Redis with `appendfsync everysec`, or every acknowledged write with `appendfsync always`. See [Persistence](persistence.md).

## 6. Replication and clusters

Replicas are set up as in Redis, with `REPLICAOF`; see [Replication](replication.md). A promoted replica keeps its old master's stream, so the other replicas carry on from it.

A cluster supports Redis Cluster's slots, redirections and management commands, and `redis-cli --cluster` drives it. Its nodes use KiviDB's own RESP-based cluster bus, which is incompatible with Redis's binary bus protocol. A cluster can contain only KiviDB nodes. See [Cluster](cluster.md).

## 7. Check the application

1. Run its tests against KiviDB. A command KiviDB does not have answers `ERR unknown command`.
2. Look for what 1.2 and 1.3 made Redis's, if the application was written against an earlier KiviDB: [Upgrading](../get-started/upgrading.md) lists it. Search scores (`WITHSCORES`, the order of results) are Redis 8.10's, with stemming; `VSIM` scores are Redis's, from 0 to 1; keyspace notifications have Redis's event names; [`COMMAND DOCS`](../commands/command-docs.md) answers as Redis does.
3. Look up the commands it relies on in [Commands](../commands/index.md): each page says where KiviDB differs, and its known issues. The scripting differences are in [Scripting](scripting.md#differences-from-redis).
4. Measure with your own load. Published benchmarks are one setup.

Something here that does not fit your setup? [Open an issue](https://github.com/kividbio/kividb/issues).
