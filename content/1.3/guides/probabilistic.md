---
title: "Probabilistic data types"
description: "Bloom and Cuckoo filters, Count-min sketches, Top-K and t-digests: answers within a known error, in memory that does not grow with the data."
version: "1.3"
weight: 65
---

Some questions are cheap to answer approximately and expensive to answer exactly: have I seen this item before, how often did this one occur, what are the ten most frequent, what is the 99th percentile of this stream. A probabilistic data type answers them in memory that stays small however much data goes through it, and in return it is sometimes mistaken, in a way you can bound.

KiviDB has five of them built in, as Redis 8 has, with no module to load. They are the types of the former RedisBloom, and their commands, replies and errors are Redis 8.10's:

| Type | Question it answers | Commands | `TYPE` | ACL category |
|---|---|---|---|---|
| [Bloom filter](#bloom-filters) | Has this item been added? | [`BF.*`](../commands/bf.add.md) | `MBbloom--` | `@bloom` |
| [Cuckoo filter](#cuckoo-filters) | Has this item been added? Also: remove it, count it. | [`CF.*`](../commands/cf.add.md) | `MBbloomCF` | `@cuckoo` |
| [Count-min sketch](#count-min-sketches) | How many times was this item added? | [`CMS.*`](../commands/cms.incrby.md) | `CMSk-TYPE` | `@cms` |
| [Top-K](#top-k) | Which items were added most often? | [`TOPK.*`](../commands/topk.add.md) | `TopK-TYPE` | `@topk` |
| [t-digest](#t-digests) | What is the median, the 99th percentile, the rank of a value? | [`TDIGEST.*`](../commands/tdigest.add.md) | `TDIS-TYPE` | `@tdigest` |

A value of these types is an ordinary key: it has a time to live, can be renamed, copied, deleted, dumped and replicated, and a command for another type than the key holds answers `WRONGTYPE`. [`MODULE LIST`](../commands/module-list.md) reports Redis 8's `bf` module.

## Choosing a type

| You need | Use | Why |
|---|---|---|
| "Seen before?" for a stream you only add to, in the least memory | Bloom filter | About 11 bits an item at a 1% rate; no deletes. |
| "Seen before?" and you must also delete items, or count how often one was added | Cuckoo filter | Deletes and counts, in more memory than a Bloom filter at the same rate. |
| A count for each of a very large number of items | Count-min sketch | One table of counters, which never counts too low. |
| The `k` most frequent items, and how often | Top-K | Keeps the items themselves, not only counts. |
| Quantiles, ranks or a cumulative share of a stream of numbers | t-digest | A few thousand bytes, most precise at the ends. |
| An exact answer | A set, hash or sorted set | These types trade accuracy for memory; if you can afford the memory, do not use them. |
| How many different items were there | A HyperLogLog ([`PFADD`](../commands/pfadd.md)) | At most 12 KB, whatever the count. |

Filters and sketches err on one side only: a Bloom or Cuckoo filter never says "no" for an item that is in it, and a Count-min sketch never counts below the truth. Top-K and t-digests give estimates within a margin that depends on how you size them. None of them is exact, so do not use one where a mistaken answer costs money or lets in a user who should not be let in.

## Bloom filters

A Bloom filter is a table of bits. Adding an item sets a few of them, chosen by hashing the item; asking about an item looks at the same bits. If any is not set, the item was never added: that answer is certain. If all are set, the item was probably added: it might be that other items set those bits, and the share of items that were never added that get a "yes" is the filter's false-positive rate.

```
> BF.RESERVE visitors 0.01 1000
OK
> BF.ADD visitors alice
(integer) 1
> BF.MADD visitors bob carol alice
1) (integer) 1
2) (integer) 1
3) (integer) 0
> BF.EXISTS visitors alice
(integer) 1
> BF.EXISTS visitors zed
(integer) 0
```

### Sizing

[`BF.RESERVE`](../commands/bf.reserve.md) takes the error rate and the number of items to expect. The filter's first layer takes about 11 bits an item at 1%, and 4.8 more for each tenfold lower rate. In a test with 200,000 items added to a filter reserved for 200,000 at 1%, `MEMORY USAGE` was 275,968 bytes, and 20,000 lookups of items that had not been added got 87 false "yes" answers, 0.43%.

### Growing

A filter keeps accepting items past its capacity: it adds a layer that holds [`EXPANSION`](../commands/bf.reserve.md) times as many items (2 unless changed), made for half the error rate of the layer before, so that the rate over all layers stays within what was asked. A lookup then looks in every layer, so a filter that has grown many times is slower and bigger than one made at the right size. In the same test, adding three times the capacity more (796,175 items in all) made a filter of three layers of 2,290,984 bytes that gave 0.70% false "yes" answers. Reserve for the number of items you expect; use `NONSCALING` to make a filter that refuses instead of growing.

A filter made implicitly, by [`BF.ADD`](../commands/bf.add.md), `BF.MADD` or `BF.INSERT` on a key that does not exist, takes the settings [`bf-initial-size`](../reference/configuration.md#bf-initial-size) (100), [`bf-error-rate`](../reference/configuration.md#bf-error-rate) (0.01) and [`bf-expansion-factor`](../reference/configuration.md#bf-expansion-factor) (2). A filter that holds a million items from a capacity of 100 has grown ten layers and looks in all of them: reserve the filters you care about.

### Commands

| Command | Does |
|---|---|
| [`BF.RESERVE`](../commands/bf.reserve.md) | Makes an empty filter of a given rate and capacity. |
| [`BF.ADD`](../commands/bf.add.md), [`BF.MADD`](../commands/bf.madd.md), [`BF.INSERT`](../commands/bf.insert.md) | Add one item, many, or many to a filter made on the way with chosen parameters. |
| [`BF.EXISTS`](../commands/bf.exists.md), [`BF.MEXISTS`](../commands/bf.mexists.md) | Ask about one item or many. |
| [`BF.CARD`](../commands/bf.card.md), [`BF.INFO`](../commands/bf.info.md), [`BF.DEBUG`](../commands/bf.debug.md) | The number of items added, the parameters, each layer. |
| [`BF.SCANDUMP`](../commands/bf.scandump.md), [`BF.LOADCHUNK`](../commands/bf.loadchunk.md) | Copy a filter piece by piece. |

`BF.CARD` counts the items that were added, which is not the number of distinct items you offered: an item that the filter reported as already there is not added again, and so is not counted.

## Cuckoo filters

A Cuckoo filter keeps a small fingerprint of each item in one of two buckets that the item hashes to. That makes it possible to do what a Bloom filter cannot: delete an item (remove its fingerprint) and count how many copies were added. It is a fixed size: when both buckets of a new item are full, it moves fingerprints about (up to `MAXITERATIONS` times) to make room, and when that fails the filter adds a sub-filter, up to [`cf-max-expansions`](../reference/configuration.md#cf-max-expansions) of them, or, with `EXPANSION 0`, refuses.

```
> CF.RESERVE cart 1000
OK
> CF.ADD cart apple
(integer) 1
> CF.ADD cart apple
(integer) 1
> CF.ADDNX cart pear
(integer) 1
> CF.ADDNX cart pear
(integer) 0
> CF.COUNT cart apple
(integer) 2
> CF.DEL cart apple
(integer) 1
> CF.EXISTS cart apple
(integer) 1
> CF.DEL cart apple
(integer) 1
> CF.EXISTS cart apple
(integer) 0
```

Use it when you have to forget items: a set of users who may enter, a cache of keys that exist. Only delete an item you added: deleting another removes a fingerprint some other item may own.

| Command | Does |
|---|---|
| [`CF.RESERVE`](../commands/cf.reserve.md) | Makes an empty filter. |
| [`CF.ADD`](../commands/cf.add.md), [`CF.ADDNX`](../commands/cf.addnx.md), [`CF.INSERT`](../commands/cf.insert.md), [`CF.INSERTNX`](../commands/cf.insertnx.md) | Add items, always or only if absent, one or many. |
| [`CF.EXISTS`](../commands/cf.exists.md), [`CF.MEXISTS`](../commands/cf.mexists.md), [`CF.COUNT`](../commands/cf.count.md) | Ask whether, and how many. |
| [`CF.DEL`](../commands/cf.del.md), [`CF.COMPACT`](../commands/cf.compact.md) | Delete an item; shrink a filter that grew. |
| [`CF.INFO`](../commands/cf.info.md), [`CF.DEBUG`](../commands/cf.debug.md) | Parameters and counts. |
| [`CF.SCANDUMP`](../commands/cf.scandump.md), [`CF.LOADCHUNK`](../commands/cf.loadchunk.md) | Copy a filter piece by piece. |

### Sizing

[`CF.RESERVE`](../commands/cf.reserve.md) takes the capacity and, optionally, the bucket size. Each slot is one byte: a filter reserved for 1,000 items has 512 buckets of two slots, and takes 1,080 bytes in `CF.INFO`. A larger bucket holds more before it has to move fingerprints, and raises the false-positive rate. A filter does not fill all its slots: in a test, a filter reserved for 200,000 items had 262,144 slots in its first sub-filter, and with 200,000 items added a second sub-filter was added, so that it took 524,536 bytes (about 21 bits an item); no add was refused, and 1.1% of 20,000 lookups of items that had not been added got a false "yes". Reserve more capacity than the items you expect, or a larger `BUCKETSIZE`, if you want to stay in the first sub-filter. A Cuckoo filter takes more memory than a Bloom filter for the same rate, in return for deletes.

When deletes pass a tenth of the items the filter compacts itself (see [`CF.COMPACT`](../commands/cf.compact.md)).

## Count-min sketches

A Count-min sketch is `depth` rows of `width` counters. Adding to an item increases one counter in each row, chosen by a hash of the item in that row; its count is the smallest of those counters. Other items that land on the same counters only add to them, so the count is never below the truth, and can be above it.

```
> CMS.INITBYPROB pages 0.001 0.01
OK
> CMS.INFO pages
1) width
2) (integer) 2000
3) depth
4) (integer) 7
5) count
6) (integer) 0
> CMS.INCRBY pages /home 120 /about 7 /pricing 31
1) (integer) 120
2) (integer) 7
3) (integer) 31
> CMS.QUERY pages /home /about /nothing
1) (integer) 120
2) (integer) 7
3) (integer) 0
```

### Sizing

[`CMS.INITBYPROB`](../commands/cms.initbyprob.md) sizes the table for an `error` (a share of the total of all increments) and a `probability` that a count is more than that error above the truth: `width` is `ceil(2 / error)`, `depth` is `ceil(log10(probability) / log10(0.5))`. An error of 0.001 and a probability of 0.01 give 2,000 counters in a row and 7 rows, 56,000 bytes (`MEMORY USAGE` said 56,248); the table does not grow with the number of items, only the error does if you add far more than you planned for. [`CMS.INITBYDIM`](../commands/cms.initbydim.md) gives the dimensions directly.

In a test of a 2,000 by 5 sketch with 100,000 increments over 43,188 different items, the counts of 2,000 of them were above the truth by a median of 36 (at most 57), against a bound of 100 for the sketch's `error` of 0.001; with a skewed stream (346 different items, the commonest added 56,617 times), the five most frequent were counted exactly. A sketch tells heavy items well and rare ones badly: if you need to find the heavy items, use [Top-K](#top-k).

### Merging

Sketches of the same width and depth add: [`CMS.MERGE`](../commands/cms.merge.md) writes the weighted sum of sources into a destination, so each node, shard or hour can keep its own sketch and a total is made when it is asked for. A negative weight subtracts, as long as no counter goes below zero.

```
> CMS.INITBYDIM mon 100 4
OK
> CMS.INITBYDIM tue 100 4
OK
> CMS.INITBYDIM week 100 4
OK
> CMS.INCRBY mon a 10 b 1
1) (integer) 10
2) (integer) 1
> CMS.INCRBY tue a 5 c 7
1) (integer) 5
2) (integer) 7
> CMS.MERGE week 2 mon tue
OK
> CMS.QUERY week a b c
1) (integer) 15
2) (integer) 1
3) (integer) 7
```

A counter stops at 2^32 - 1 and does not wrap; [`CMS.INCRBY`](../commands/cms.incrby.md) answers `CMS: INCRBY overflow` for an item that reaches it.

## Top-K

A Top-K sketch finds the `k` items that were added most often, and keeps the items themselves, which a Count-min sketch does not. It is a table of buckets, each holding the fingerprint of one item and a count, and a list of the `k` largest. An item that lands in another item's bucket makes that item lose a count, with a probability that falls as its count grows (the `decay`), so heavy items hold their buckets and light ones are pushed out.

```
> TOPK.RESERVE trending 3
OK
> TOPK.ADD trending a b c a a b d
1) (nil)
2) (nil)
3) (nil)
4) (nil)
5) (nil)
6) (nil)
7) "c"
> TOPK.LIST trending WITHCOUNT
1) "a"
2) (integer) 3
3) "b"
4) (integer) 2
5) "d"
6) (integer) 1
> TOPK.QUERY trending a c d
1) (integer) 1
2) (integer) 0
3) (integer) 1
> TOPK.COUNT trending a c d
1) (integer) 3
2) (integer) 1
3) (integer) 1
```

[`TOPK.ADD`](../commands/topk.add.md) answers, for each item, the item it pushed out of the list, or nil. In this example `d` pushed `c` out: `a` and `b` had been counted more often.

### Sizing

`TOPK.RESERVE key k` makes a table of 8 buckets by 7 rows, which is 56 buckets: enough for a few items. For more distinct items, give a wider table: `TOPK.RESERVE key k width depth decay`. In a test of a stream of 200,000 items of a Zipf distribution over 16,846 different items, for the ten most frequent:

| Table | Of the true top 10 found | Memory |
|---|---|---|
| 8 wide by 7 deep (the default) | 8 | 3,134 bytes |
| 200 by 5 | 10, with exact counts | 10,684 bytes |
| 2,000 by 5 | 10, with exact counts | 82,684 bytes |

A table a few times as wide as the number of items you want to find, and wider for streams with many items of nearly the same count, is a place to start. Test it on a sample of your own stream: the sketch cannot tell you what it missed.

With a `decay` of 1 nothing is left to chance. With a decay below 1, which bucket loses a count is chosen at random, and KiviDB draws it from a generator each sketch keeps and saves with it: a replica, an append-only file replay and a restart end with the same sketch the primary has. A sketch restored from a [`DUMP`](../commands/dump.md) payload, which has no place for the generator, starts it again; from then on it makes choices as good as the original's, not the same ones.

## t-digests

A t-digest summarizes a stream of numbers as a few hundred centroids, each the mean and the count of a run of nearby values, and is most precise near the ends of the distribution, where percentiles like 0.99 and 0.001 live. Use it for latencies, sizes, prices: anything where you want a percentile of data that does not fit.

```
> TDIGEST.CREATE latency
OK
> TDIGEST.ADD latency 12 15 9.5 40 200 31 22 18 25 14
OK
> TDIGEST.QUANTILE latency 0.5 0.9
1) "22"
2) "200"
> TDIGEST.CDF latency 20
1) "0.5"
> TDIGEST.MIN latency
"9.5"
> TDIGEST.MAX latency
"200"
> TDIGEST.TRIMMED_MEAN latency 0.1 0.9
"22.125"
```

| Command | Gives |
|---|---|
| [`TDIGEST.QUANTILE`](../commands/tdigest.quantile.md), [`TDIGEST.CDF`](../commands/tdigest.cdf.md) | The value at a quantile; the share below a value. |
| [`TDIGEST.RANK`](../commands/tdigest.rank.md), [`TDIGEST.REVRANK`](../commands/tdigest.revrank.md), [`TDIGEST.BYRANK`](../commands/tdigest.byrank.md), [`TDIGEST.BYREVRANK`](../commands/tdigest.byrevrank.md) | How many values are below or above one; the value at a rank. |
| [`TDIGEST.MIN`](../commands/tdigest.min.md), [`TDIGEST.MAX`](../commands/tdigest.max.md), [`TDIGEST.TRIMMED_MEAN`](../commands/tdigest.trimmed_mean.md) | The extremes (exact); the mean without the extremes. |
| [`TDIGEST.MERGE`](../commands/tdigest.merge.md), [`TDIGEST.RESET`](../commands/tdigest.reset.md) | Combine digests; empty one. |

### Compression

[`TDIGEST.CREATE`](../commands/tdigest.create.md) takes a `COMPRESSION` (100 by default, up to 100,000): a digest keeps at most `6 × compression + 10` centroids. In a test with 200,000 lognormal values at compression 100, the digest took 30,216 bytes (`MEMORY USAGE`), and its estimates were off from the true values by 0.9% at quantile 0.01, 0.2% at 0.5 and 0.9, 2.6% at 0.99 and 12.8% at 0.999 (the true value there was 439.5 and the digest said 495.6). The error is relative to the spread of the data around that quantile: it grows toward the very ends, and shrinks with a higher compression. Raise the compression if you read the extreme quantiles, and verify it on a sample of your data.

The digest is the published merging t-digest (Dunning and Ertl), written from the paper. Its answers are approximations within the same bounds as Redis's, not bit for bit the same; where each value is its own centroid (few enough values), the answers are Redis's. A query never changes a digest, so a replica, which sees no queries, keeps exactly the primary's digest. [`TDIGEST.INFO`](../commands/tdigest.info.md)'s node counts can differ from Redis's for that reason.

Digests of several sources are combined with [`TDIGEST.MERGE`](../commands/tdigest.merge.md): keep one per host and merge them when the percentile is asked for.

## Memory and limits

These types have size limits that Redis does not, so that one command cannot take the server's memory or time:

| Type | Limit |
|---|---|
| Bloom filter | [`bloom-max-filter-bytes`](../reference/configuration.md#bloom-max-filter-bytes) (512 MiB by default) for a filter that a client's commands make or grow, and 65,536 hashes in all its layers. A filter is never made, grown or loaded with more than 2,048 layers or 600,000 hashes in all, or a layer over 4 GiB. |
| Cuckoo filter | 1 GiB in all, and 99 sub-filters. |
| Count-min sketch | 134,217,728 counters (512 MiB) and 65,536 rows. |
| Top-K | `k` at most 65,536; 67,108,864 buckets (512 MiB); 65,536 rows. |
| t-digest | A compression of at most 100,000. |

A command over a size limit is refused with an error that names it (`ERR filter is too large`, `CMS: sketch is too large (at most 134217728 counters and 65536 rows)`). `bloom-max-filter-bytes` can be raised with [`CONFIG SET`](../commands/config-set.md); the others are fixed. Replication, the append-only file, snapshots, RDB files and [`RESTORE`](../commands/restore.md) are held only to the fixed limits, so a replica or a restart with a lower `bloom-max-filter-bytes` keeps every filter, and a filter that Redis grew past the limits for clients still loads.

A command that takes many items has a per-command limit, so that none holds up the others for more than some tens of milliseconds. It is checked before the command starts (for the Bloom commands, as the command goes), and a command over it is refused with an error that says to send fewer items:

| Command | Limit |
|---|---|
| `BF.MADD`, `BF.INSERT`, `BF.MEXISTS` | 250,000 bits looked at or set in all (some 6,700 adds, or 12,000 lookups of items that are not there, on a filter of ten layers). The command stops at the item that would pass it, and the reply ends with an error for it. |
| `CF.INSERT`, `CF.INSERTNX`, `CF.MEXISTS` | 8,000,000 steps. |
| `CMS.INCRBY`, `CMS.QUERY` | 250,000 counters (items times depth). |
| `CMS.MERGE` | 8,388,608 counters read (sources times width times depth). |
| `TOPK.ADD`, `TOPK.INCRBY`, `TOPK.QUERY`, `TOPK.COUNT` | 8,000,000 steps. |
| `TDIGEST.QUANTILE` and the other queries of many values | 4,000,000 steps (values times centroids). |
| `TDIGEST.MERGE` | 600,010 centroids read. |

Replication and the append-only file are not held to these. A write sends them only the items it took.

Under [`maxmemory`](../reference/configuration.md#maxmemory), a client's command that would allocate more than is left evicts keys first, under the policy, and is refused with `OOM` only if that is not enough; commands from a primary or the append-only file are never refused. Inside a script or a transaction, a command that sizes what it makes from its arguments (`BF.RESERVE`, `CF.RESERVE`, `CMS.INITBYDIM` and the like) makes no room: it runs if what it allocates fits and is refused with `OOM` if not. See [Memory](memory.md).

[`COPY`](../commands/copy.md) copies these values, which Redis refuses to do. A copy, a snapshot being written and a `DUMP` share a value's bytes until one of them is written to, and only then are they copied. `MEMORY USAGE` gives what a key takes; the `Size` of `BF.INFO` and `CF.INFO` and the `Memory usage` of `TDIGEST.INFO` are what Redis would report.

## Replication and persistence

The write commands go to replicas and the append-only file as they were given, except that a filter made with a default from a setting is sent with the value it took: a `BF.ADD` that made a filter goes as a `BF.INSERT` naming its capacity, error rate and expansion, a Cuckoo filter as a `CF.RESERVE` naming every parameter. So a replica or a replay with other `bf-*` or `cf-*` settings still makes the same filter. A Top-K sketch's chances come from a generator it saves, and a t-digest does not change on a query: a replica ends with exactly the primary's data.

Snapshots and the append-only file keep all five types. They are kept under a new kind of record, so two things follow:

- **There is no downgrade once one exists.** A snapshot or append-only checkpoint with a Bloom filter, Count-min sketch, Top-K sketch, Cuckoo filter or t-digest in it cannot be read by 1.2.2 or earlier: they refuse it and do not start, and change nothing on disk. Delete the keys, or move them off with [`DUMP`](../commands/dump.md) (which Redis restores, except for t-digests), before going back.
- **Upgrade replicas before their primary.** A primary sends `BF.*`, `CF.*`, `CMS.*`, `TOPK.*` and `TDIGEST.*` commands, and in a full sync the new record, and a replica of an earlier release can apply neither.

See [Persistence](persistence.md) and [Replication](replication.md). In cluster mode a filter or sketch is a key like any other and moves with its slot; the sources of [`CMS.MERGE`](../commands/cms.merge.md) and [`TDIGEST.MERGE`](../commands/tdigest.merge.md) are keys, and must be in the destination's slot. Only `new` is sent as a keyspace event by these commands, for a key they made, as in Redis 8.10.

## Moving data

| From or to | Bloom | Cuckoo | Count-min | Top-K | t-digest |
|---|---|---|---|---|---|
| [`DUMP`](../commands/dump.md) payload, to Redis | Redis restores it | Redis restores it | Redis restores it | Redis restores it | KiviDB only |
| `DUMP` payload, from Redis | Loads | Loads | Loads | Loads | Refused |
| RDB file or full sync from Redis 8 | Loads | Loads | Loads | Loads | Refused |
| `SCANDUMP` and `LOADCHUNK` | Redis's pieces | Redis's pieces | none | none | none |

`DUMP` payloads carry RDB version 9, so every Redis since 6.0 can restore them. Bloom filters from Redis Stack 6.2 to 7.4 load as well. A Bloom filter made before RedisBloom 2.0 (32-bit hashes) is not loaded. What a header, snapshot or payload says about a filter is checked before it is used: one that Redis could not have made is refused. A t-digest is dumped in KiviDB's own format: Redis's payloads and RDB values of t-digests are refused, and Redis cannot restore KiviDB's. [`MIGRATE`](../commands/migrate.md) and the move of a slot between KiviDB nodes use `DUMP`, and work for all five. Dragonfly's Bloom, Cuckoo, count-min and Top-K keys are refused by name. See [Migrating from Redis](migrating-from-redis.md) for the other types and the details of what each source loads.

To copy a filter to another server a piece at a time, use [`BF.SCANDUMP`](../commands/bf.scandump.md) and [`BF.LOADCHUNK`](../commands/bf.loadchunk.md), or the `CF` pair: each call gives at most 16 MB.

## Differences from Redis

- `COPY` copies a filter, sketch or digest. Redis refuses.
- The size and per-command limits above.
- A Top-K sketch with a decay below 1 draws its chances from KiviDB's own generator, so its answers are as good as Redis's but not bit for bit the same; items are binary-safe, where Redis cuts them at a zero byte in a reply.
- A t-digest's answers are approximations within the same bounds as Redis's, not bit for bit the same; a query never changes it; and `DUMP` writes KiviDB's own format.
- `CMS.MERGE` and `TDIGEST.MERGE` name their sources as keys, so ACL key patterns and cluster slots cover them, and they need read permission on the sources and write permission on the destination.
- A Cuckoo filter compaction stops at a limit of its own (a large filter compacts in part), and `CF.SCANDUMP` gives a sub-filter over 16 MiB in pieces that follow on.
- `TOPK.INCRBY` with a bad increment before its last item is answered in full, each item from it with the error; Redis stops its reply part way.
- With `cf-max-expansions` 1, an add to a filter that does not exist is refused without making the filter.
- Everything else, replies, errors and the order arguments are checked in, is Redis 8.10's, in RESP2 and RESP3.
