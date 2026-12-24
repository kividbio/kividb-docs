---
title: "Memory"
description: "How KiviDB keeps keys in memory and counts it, how to cap it, how keys are evicted at the cap, and what deleting data gives back."
version: "1.3"
weight: 140
---

KiviDB keeps every key in memory. This page is about how much it uses, how to cap it, what happens at the cap, and what comes back when data is deleted.

## What a key takes

A key is one block of memory: a 12-byte header, the key's name, and, for a string of up to about 4 KB, the value itself. The table of keys holds an 8-byte reference to the block. What else a key needs is in the same block:

- **A time to live** takes 12 bytes more in the block, and a place in its shard's list of keys with one. A key without one pays nothing for it.
- **When it was last used, or how often**, for the LRU and LFU [eviction policies](#at-the-limit), is a 32-bit word in the header, there whatever the policy. An eviction policy costs no memory.
- **A longer string, or a list, hash, set, sorted set, stream or other value**, is kept apart, and the block holds a reference to it. Small collections are packed ([below](#collections)).

Blocks of up to 4 KB are kept in slabs of KiviDB's own, of 64 KB each, every slab holding blocks of one size: sizes 16 bytes apart up to 512 bytes, 32 apart up to 2 KB, and 64 apart up to 4 KB. A block counts, in `used_memory`, at the size of its slab's blocks, which is the memory it takes.

Measured on Linux, with keys named `key:0`, `key:1`, … and values of 100 bytes, against an empty server:

| | `used_memory` a key | `used_memory_rss` a key |
|---|---|---|
| 1 million keys | 146 bytes | 149 bytes |
| 1 million keys with a time to live | 171 bytes | 174 bytes |
| 1 million keys, under `allkeys-lru` or `allkeys-lfu` | 146 bytes | 149 bytes |
| 10 million keys | 143 bytes | 146 bytes |
| 1.1.3, 1 million keys | 193 bytes | 215 bytes |
| 1.1.3, 1 million keys with a time to live | 279 bytes | 301 bytes |

In 1.1, a key's value was allocated apart from its name, a time to live was an entry in a table of its own, and the LRU, LFU and LRM policies kept a record of each key's use in a third, about 53 bytes a key more. So the same `maxmemory` holds more keys in 1.2 than in 1.1.

A string written again within its block's size (`SET` of a value of about the same length, `INCR`, `APPEND`, `SETRANGE`) is written in place, in the block it is in, unless something else holds the key at that moment, such as a snapshot being taken.

[`MEMORY USAGE`](../commands/memory-usage.md) gives an estimate for one key, in the way Redis counts, not a measurement of KiviDB's layout.

```
> SET key:1 hello
OK
> MEMORY USAGE key:1
(integer) 32
```

## What is counted

`used_memory`, in `INFO memory`, is every byte the server has allocated: keys and values, client buffers, search indexes, and Lua. [`maxmemory`](../reference/configuration.md#maxmemory) is compared with that figure, less what the server keeps for its replicas: the replication backlog, the append-only file's queue and the buffers of the replication hub (`mem_total_replication_buffers`) are not counted against the limit, up to a cap of one eighth of `maxmemory` (at least 64 MB, and half of `maxmemory` under 128 MB). A master with replicas that fall behind does not evict keys to make room for what it queues for them. [Replication](replication.md#a-replica-that-falls-behind) has the rest. A command or script that is already running is checked once, when it starts, so a script that writes a lot is not stopped in the middle.

`used_memory_rss` is what the operating system gives the process: what `top` and a container's memory limit see. It is higher than `used_memory`, since memory that was freed is not always given back at once (below).

`mem_fragmentation_ratio` is `used_memory_rss` over `used_memory`, as in Redis, and `mem_fragmentation_bytes` their difference. On a server with little data it is high, since the program's own memory counts in `used_memory_rss`: an empty server's is several times `used_memory`. [`MEMORY DOCTOR`](../commands/memory-doctor.md) warns of fragmentation when the ratio is above 1.4 and the difference above 10 MB. `used_memory_peak` is the most `used_memory` has been, and `used_memory_startup` what the server used once started, before any data. Before 1.2, `mem_fragmentation_ratio` was the process's virtual size over its resident size on Linux, much higher, and `MEMORY DOCTOR` always warned because of it.

## Setting a limit

```
> CONFIG SET maxmemory 2gb
OK
```

or `--maxmemory 2gb` at startup. `0`, the default, is no limit: the server grows until the machine, or the container, runs out. In a container, set `maxmemory` below the container's limit, with room for what `used_memory_rss` adds.

At the limit, the process holds little more than `maxmemory`. Within an eighth of the limit, a slab is used again as soon as a 64th of it is free, so that the room evicted keys leave is filled by the keys that replace them; further from the limit, it waits until a quarter of it is free. With a 256 MB limit under `allkeys-lru`, and a million values of 1 KB written, `used_memory` ended at the limit and `used_memory_rss` 6.5% above it. Before 1.2, the slabs settled between three quarters full and full at the limit, and the process held well over its `maxmemory`: one test of a 1 GB limit peaked 17.6% over it.

## At the limit

What happens is [`maxmemory-policy`](../reference/configuration.md#maxmemory-policy).

With `noeviction`, the default, a command that would add data is refused:

```
> SET page:1 "<html>..."
(error) OOM command not allowed when used memory > 'maxmemory'.
```

Reads go on, and so do commands that free memory: `DEL`, `UNLINK`, `EXPIRE`, the `POP` and `REM` commands, `FLUSHALL`. A script that starts while the server is over the limit is refused, unless it is flagged `allow-oom`.

With an eviction policy, the client whose command finds the server over the limit first deletes keys until it is under it, then runs the command:

| Policy | Deletes |
|---|---|
| `allkeys-lru` | The key used least recently. |
| `allkeys-lfu` | The key used least often. |
| `allkeys-lrm` | The key modified least recently. |
| `allkeys-random` | Any key. |
| `volatile-lru`, `volatile-lfu`, `volatile-lrm`, `volatile-random` | The same, among keys with a time to live. |
| `volatile-ttl` | The key with a time to live nearest to expiring. |

The choice is approximate, as in Redis: each time, [`maxmemory-samples`](../reference/configuration.md#maxmemory-samples) keys (5) are looked at, each picked at random from all the keys, and the one the policy wants least goes. The four it wanted least after that one are kept, and looked at again, as they are by then, with the next sample, so that a key the policy does not want does not stay only because it was not picked again. More samples choose better, and cost more. For the LFU policies, [`lfu-log-factor`](../reference/configuration.md#lfu-log-factor) and [`lfu-decay-time`](../reference/configuration.md#lfu-decay-time) set how use is counted and forgotten.

A key's use is noted by the command that finds it, as it finds it. Commands that look at a key without using it, `OBJECT`, `TYPE`, `TTL`, `EXISTS`, do not count. A key written over keeps its count. So does a key a command leaves where it is: `GETDEL` of a key of another type (`WRONGTYPE`), `MOVE` to a database that already has the key, `RENAME` of a key to itself; each counts as a use. A key `MOVE` does move keeps its count and its idle time, as in Redis. A key past its time to live is not counted as used by any command: it is gone. Changing `maxmemory-policy` between an LRU and an LFU policy starts every key afresh.

Before 1.2, the keys looked at were a run of neighbouring places from a random one, and some places came up far more often than others: under `allkeys-lfu`, with 20,000 keys read again and again and 300,000 written once into 64 MB, a quarter of the keys that were read went. In 1.2 the same test keeps 96% of them, as Redis 8.10 does.

An evicted key is deleted on the replicas and in the append-only file too, and counted in `evicted_keys` in `INFO stats`. A `volatile-*` policy with no keys with a time to live left has nothing to delete, and refuses writes like `noeviction`.

A replica never evicts, and never refuses its master's writes, whatever its own `maxmemory` says: give it at least the memory of its master. A write that a master refused because the limit was passed with replicas behind is counted in `oom_refused_queues_behind` in `INFO stats`.

## What deleting gives back

A deleted key's memory goes back to its slab, or to the allocator, and `used_memory` falls at once. For `used_memory_rss` to fall too, the memory has to go back to the system, and two things see to that.

**Tables shrink.** About once a second, a shard's table of keys that is less than four ninths full is shrunk to fit what is left in it, whether the keys went by `DEL`, expiry, eviction, or a slot moved to another node.

**Active defrag.** A slab that has emptied goes back to the system at once. One that deletes have left sparse is emptied by [active defrag](../reference/configuration.md#activedefrag): a thread of its own moves the keys still in it to fuller slabs, a few at a time, and the slab goes back. It starts while the slabs waste more than [`active-defrag-threshold-lower`](../reference/configuration.md#active-defrag-threshold-lower) (20%) of what they hold, and more than [`active-defrag-ignore-bytes`](../reference/configuration.md#active-defrag-ignore-bytes) (64 MB), and stops when the waste is under half of both. Three more settings start it on the waste of single slabs: [`active-defrag-slab-waste-percent`](../reference/configuration.md#active-defrag-slab-waste-percent) (10) with [`active-defrag-slab-waste-bytes`](../reference/configuration.md#active-defrag-slab-waste-bytes) (16 MB), and [`active-defrag-full-slab-free-percent`](../reference/configuration.md#active-defrag-full-slab-free-percent) (12), so that slabs that are nearly full but hold free blocks are taken too. It uses at most [`active-defrag-cycle-max`](../reference/configuration.md#active-defrag-cycle-max) (10%) of one core, and holds a shard for some microseconds at a time. A key that a command or a snapshot is using at that moment is left where it is.

It is on by default (Redis's is off). Nothing is freed later because of it: a key is freed when it is deleted; active defrag only moves keys that are still wanted. In a test of 5 million keys of 100 bytes with half of them deleted at random, while a client read 80,000 and wrote 20,000 keys a second, RSS fell by 343 MB, the memory was given back in 12.3 s (18.6 s in 1.2.2), and compaction took 6 s (20 s in 1.2.2); the 99th percentile of a read during compaction was 0.47 ms.

`INFO memory` reports it:

```
active_defrag_running:0
active_defrag_hits:1371083
active_defrag_misses:0
value_slab_bytes:322633728
value_slab_live_bytes:320134400
```

`active_defrag_hits` counts the blocks moved, `active_defrag_misses` those left where they were, and `value_slab_bytes` and `value_slab_live_bytes` how much the slabs take and how much of it holds keys. `value_slab_full_free_bytes` is the free room in slabs that are nearly full, `active_defrag_passes` the passes made, `active_defrag_slabs_emptied` the slabs they emptied and `active_defrag_last_pass_ms` the time of the last pass.

Values kept apart, strings over about 4 KB and the elements of lists, hashes, sets and sorted sets, are kept by the system allocator, and what they free is given back as it allows. `FLUSHALL` and `FLUSHDB` give everything back; `FLUSHALL ASYNC` frees in the background. [`MEMORY PURGE`](../commands/memory-purge.md) asks the allocator to give back what it can.

On Windows, slabs that empty are kept for reuse rather than given back.

Known limits: after light churn, 10 to 20% of the keys deleted and written again, `used_memory_rss` settles 13 to 16% above what it was after loading, and stays there: the free blocks are in slabs that are still three quarters full or more, which active defrag does not take. With values of 1 KB, active defrag can also raise `used_memory_rss` for a while during heavy churn, by up to about a quarter, before it settles. Values of about 3.8 to 4 KB take up to about 200 bytes a key (5%) more than in 1.1.3, which `used_memory` does not show, and values over about 4 KB, which the system allocator keeps, are written about 8% slower than in 1.1.3.

### Resident memory

`used_memory` counts what the server allocated; `used_memory_rss` is what the system sees, and it can stay above after a burst of work. Two settings bear on it:

- [`disable-thp`](../reference/configuration.md#disable-thp) (`yes` by default) keeps transparent huge pages off the process's memory, except for the blocks of vector indexes, which ask for them. A huge page is resident whole however little of it is in use, and a host set to `always` backs every mapping with them. The server logs at start-up what it did and why. It is read at start-up. With 200,000 values of 4 KB, `used_memory_rss` is 1.02 to 1.03 times `used_memory` on a host set to `madvise` and on one set to `always`.
- [`allocator-give-back`](../reference/configuration.md#allocator-give-back) (`yes`, on the builds with Lua) has each worker thread hand the free pages of the allocator back to the system once the rate of commands and new connections has fallen and stayed low, when RSS is well above what is allocated. RSS then falls after a burst of connections without a command to prompt it. [`MEMORY PURGE`](../commands/memory-purge.md) has every worker do it at once. Since 1.3.1, memory freed right after a hand-back goes back at the next one: the gap left between RSS and what is allocated is measured a quarter of a second later, and only if the server stayed quiet meanwhile. When a burst of connections arrives in that moment, what it frees is counted for the hand-back that follows, and RSS comes down without a `MEMORY PURGE`.

Memory held for each connection is small, about 4 KiB for an idle one.

## Large values on the wire

A `GET` of a value of 64 KB or more is written from the value itself: the reply is not built in memory first, and the value's shard is not locked while it is copied. In LMCache's own benchmark (8 connections, loopback, a c7i.8xlarge) 32 MB `GET`s from a server on one core go from 0.84 to 5.5 GB/s, on four cores from 3.0 to 18. The client is sent the value as it was when the command ran, whatever is done to the key meanwhile. A connection writes such a reply before it runs its next command, so a pipeline of them holds one value at a time; other clients of the thread are served between two writes of at most 1 MB (4 MB on a server with one worker). The reply is built in memory in a script or in `MULTI`, for the other commands that reply with values, and where `client-output-buffer-limit` sets a limit for the client's class (`normal` has none by default).

A `SET` of a value of 1 MB or more (128 KB on the Tokio I/O model) is read into the memory the key keeps. The value goes from the socket to its place, without the connection's buffer and a second copy between: in the same benchmark 32 MB `SET`s to a server on one core go from 1.0 to 2.2 GB/s, on four cores from 3.5 to 8.5. A length that is only declared reserves 32 MB at most, and takes none of it before the bytes come. In `MULTI`, and for other commands, a large argument is read into the connection's buffer. Over TLS what is written is handed to the socket whole.

`omem` in `CLIENT LIST` and `mem_clients_normal` in `INFO` count a value sent in place for each client being sent it, though they share it: their sum can be more than the memory in use. `used_memory` and `mem_clients_normal` show the room reserved for a large value on its way in a `SET`, 32 MB at most before that much has come; `maxmemory` does not count what has not come.

## Freeing large values

[`UNLINK`](../commands/unlink.md), `FLUSHALL ASYNC` and `FLUSHDB ASYNC` free large collections in the background, on a thread of their own, so that the command replies at once: a list, set, hash or sorted set of more than 64 elements, or a big stream. A string is freed in the command, whatever its size, and so is everything [`DEL`](../commands/del.md) deletes: `lazyfree-lazy-user-del` is `no`, and setting it changes nothing.

## Collections

A small hash, set, sorted set or list is kept in one block, packed, and a large one in a pool of slabs for collections, one block for each member; 1.3 does not keep a table with two allocations for every field. [`OBJECT ENCODING`](../commands/object-encoding.md) says which form a value is in, and moves as Redis's does:

| Type | Forms | Limits (settings) |
|---|---|---|
| Hash | `listpack`, `listpackex` (with field time to live), `hashtable` | 512 fields and 64 bytes ([`hash-max-listpack-entries`, `hash-max-listpack-value`](../reference/configuration.md#hash-max-listpack-entries)) |
| Set | `intset`, `listpack`, `hashtable` | 512 integers, then 128 members of 64 bytes ([`set-max-intset-entries`, `set-max-listpack-entries`, `set-max-listpack-value`](../reference/configuration.md#set-max-intset-entries)) |
| Sorted set | `listpack`, `skiplist` | [`zset-max-listpack-entries`, `zset-max-listpack-value`](../reference/configuration.md#zset-max-listpack-entries) |
| List | `listpack` (one chunk), `quicklist` | A chunk holds 64 elements; `list-max-listpack-size` and `list-max-ziplist-size` are accepted and change nothing |

A value moves to the large form when a write would pass a limit, and never back. A lowered limit applies to a value at its next write. `HSCAN`, `SSCAN` and `ZSCAN` return a packed value whole, in order, with cursor 0, whatever `COUNT` says, as Redis does for a listpack. The `*-ziplist-*` names are the same settings. A list is counted in chunks, and its `OBJECT ENCODING` differs from Redis's for a list of 65 to about 240 small elements, where Redis says `listpack` and KiviDB `quicklist`.

The values of the release gate, bytes a member, 1.2.2 to 1.3.0: a set of integers 47.4 to 3.51, a hash 167 to 66, a list 192 to 9.09, a sorted set 132 to 19, and a stream, bytes an entry, 478 to 14.9. In a test with hashes of 100 fields, 1.3.0 takes 169 MiB against 252 MiB for 1.2.2 and 142 MiB for Redis; lists 110 against 151 MiB; sorted sets 193 against 217 MiB. Values in the slabs go up to 26,208 bytes in blocks that waste at most 2.5% of their size. The numbers depend on the shapes of the keys and members: measure your own data with `MEMORY USAGE` and `INFO memory`.

[`MEMORY USAGE`](../commands/memory-usage.md) of a hash, set or sorted set is exact and immediate, whatever `SAMPLES` says. Of a stream and of a JSON value it counts what the value holds: a JSON document takes 8 to 16 times less memory than in 1.2.

## Limits on clients

- A request may be up to 1 GB, and a string value up to 512 MB.
- Before it has logged in, a client may send no more than 10 arguments of 16 KB each.
- At most [`maxclients`](../reference/configuration.md#maxclients) clients (10000) are connected at once.
- [`client-output-buffer-limit`](../reference/configuration.md#client-output-buffer-limit) caps what waits for a client, by class: `normal` is not limited, `replica` is 256 MB, and `pubsub` is 32 MB, or 8 MB for 60 seconds. A client over its limit is disconnected, and counted in `INFO` (`client_output_buffer_limit_disconnections`).
- A replica that falls behind is disconnected beyond [`repl-replica-max-backlog-bytes`](../reference/configuration.md#repl-replica-max-backlog-bytes); setting `client-output-buffer-limit replica` sets it.
- A client whose query buffer passes [`client-query-buffer-limit`](../reference/configuration.md#client-query-buffer-limit) is disconnected, and counted in `client_query_buffer_limit_disconnections`.
- `maxmemory-clients` is accepted and not enforced (`evicted_clients` stays 0), and `CLIENT NO-EVICT` changes nothing.
