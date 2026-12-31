---
title: "KiviDB 1.3"
description: "KiviDB 1.3: install it, what changed since 1.2, every command and setting, and guides."
version: "1.3"
weight: 0
---

These pages document KiviDB 1.3: 1.3.0, released on 16 December 2026, and its patch releases 1.3.1, released on 27 December 2026, 1.3.2, released on 30 December 2026, and 1.3.3, released on 1 January 2027. 1.3.3 is the current release: use it. Read [Upgrading](get-started/upgrading.md) first if you run an earlier 1.3 release, 1.2 or 1.1: it says what to update before the servers (the Kubernetes operator, to 0.7.2 or later), the order to upgrade in, and what you will notice. A page says what 1.3.0, 1.3.1 or 1.3.3 added or changed where it did.

1.3 is mostly about memory, scripts, search and being a better Redis:

- **Memory.** Collections are stored packed (small hashes take less than half the memory, small sets a half to a twelfth, small sorted sets a quarter to a sixth), JSON documents take an eighth to a sixteenth, snapshots can be compressed, and `maxmemory` counts the data only. See [Memory](guides/memory.md) and [Persistence](guides/persistence.md).
- **Scripts.** A script that keeps to its keys runs beside other commands and other scripts, by hash tag ([Scripts in parallel](guides/parallel-scripts.md)), and its errors read as Redis's do.
- **Search and vectors.** `GEO` and `GEOSHAPE` fields, `FILTER`, `INFIELDS`, `FT.HYBRID` in Redis 8.10's shape, Redis-compatible scores and dialects, and `Q8` and `BIN` vector sets over an HNSW graph. See [Search](guides/search.md), [Hybrid and geo search](guides/hybrid-and-geo-search.md) and [Vector sets](guides/vector-sets.md).
- **New data types**, built in as Redis 8 has them: Bloom and Cuckoo filters, Count-min sketches, Top-K and t-digests ([Probabilistic data types](guides/probabilistic.md)).
- **Replication and clusters.** Atomic slot migration holds writes a few milliseconds at a time, a shard keeps its id across a failover, and `cluster-announce-client-ipv4` and `-ipv6` are new ([Cluster](guides/cluster.md), [Replication](guides/replication.md)).
- **Running it.** Redis Sentinel manages KiviDB ([Sentinel](guides/sentinel.md)); `INFO` has the fields redis_exporter reads, with a Grafana dashboard ([Monitoring](guides/monitoring.md)); `kividb --ping` is a health check that needs no shell; the images are distroless; `kividb-full` packages are in the apt and dnf repositories.
- **Redis compatibility.** `RESTORE` and `MIGRATE` take payloads from Redis 8.12, and integer arguments, replies and errors follow Redis 8.10 in many more places ([Migrating from Redis](guides/migrating-from-redis.md)).

## Get started

- [Install KiviDB](get-started/install.md): the apt and dnf repositories, Docker, release binaries, Homebrew, Cargo, Linux packages, or from source.
- [Quick start](get-started/quick-start.md): connect and store some data.
- [Choose a build](get-started/builds.md): the default build, or one with Lua scripting, TLS, or both.
- [Client libraries](get-started/clients.md).
- [Upgrading](get-started/upgrading.md): from an earlier 1.3 release, 1.2 or 1.1 to 1.3.3: the order to upgrade in, going back, what you will notice, and known issues.

## Reference

- [What changed](changes.md): the commands and settings 1.3.0 and 1.3.1 add, remove and change.
- [Commands](commands/index.md): every command, by group.
- [Configuration](reference/configuration.md): every setting, its default, how it is given, and what it does.
- [Errors and warnings](reference/errors.md), [JSON paths](reference/json-paths.md), [Search queries](reference/search-queries.md).

## Guides

Using KiviDB:

- [Data types](guides/data-types.md): what a key can hold.
- [Probabilistic data types](guides/probabilistic.md): Bloom and Cuckoo filters, Count-min sketches, Top-K and t-digests.
- [Keys and expiry](guides/expiration.md): times to live, and when expired keys go.
- [Transactions](guides/transactions.md): `MULTI`, `EXEC`, `WATCH`, and what is atomic.
- [Pub/Sub and keyspace notifications](guides/pub-sub.md).
- [Client-side caching](guides/client-side-caching.md).
- [Search](guides/search.md): text, tags, numbers, geo and vectors.
- [Hybrid and geo search](guides/hybrid-and-geo-search.md): `FT.HYBRID`, `GEO` and `GEOSHAPE`.
- [Vector sets](guides/vector-sets.md): `VADD`, `VSIM` and quantized vectors.
- [Scripting](guides/scripting.md): Lua scripts and functions.
- [Scripts in parallel](guides/parallel-scripts.md): hash tags, `lua-parallel-scripts`, and what runs beside what.

Running KiviDB:

- [Migrating from Redis](guides/migrating-from-redis.md).
- [Persistence](guides/persistence.md): snapshots, compression, the append-only file, backups.
- [Replication](guides/replication.md).
- [Cluster](guides/cluster.md).
- [Sentinel](guides/sentinel.md): automatic failover with Redis Sentinel.
- [Memory](guides/memory.md): limits, eviction, what deletes give back.
- [Security](guides/security.md).
- [Monitoring](guides/monitoring.md): `INFO`, Prometheus and Grafana.
- [Docker and Kubernetes](guides/containers.md).
