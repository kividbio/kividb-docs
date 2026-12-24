---
title: "Parallel scripts"
description: "How KiviDB runs Lua scripts beside each other: the lua-parallel-scripts setting, hash tags and key locks, what a script may not do, and the INFO counters that show which way each one ran."
version: "1.3"
weight: 71
---

In Redis one script runs at a time. KiviDB runs scripts beside each other when it can tell they cannot touch the same keys, and one at a time when it cannot. A script is one step either way: no other command sees it half done. This page is about when a script runs beside others; for the language, see [Scripting](scripting.md).

## The setting

[`lua-parallel-scripts`](../reference/configuration.md#lua-parallel-scripts) has three values. `true` and `false` are accepted as `yes` and `no`.

| Value | A script runs beside others when |
|---|---|
| `yes` (default) | its `KEYS` all carry a hash tag, or all lack one and the script keeps to its keys (below) |
| `tags` | its `KEYS` all carry a hash tag. This is how 1.2.2 behaves |
| `no` | never: every script runs alone, as in Redis |

```
> CONFIG SET lua-parallel-scripts tags
OK
> CONFIG SET lua-parallel-scripts maybe
(error) ERR CONFIG SET failed (possibly related to argument 'lua-parallel-scripts') - argument must be 'yes', 'tags' or 'no'
```

## Scripts with hash tags

A script whose `KEYS` all carry the same hash tag, `{queue:emails}:jobs` and `{queue:emails}:wait`, holds that tag while it runs. Scripts on other tags run at the same time; another script on the same tag waits for its turn.

Such a script may use keys it did not name in `KEYS`, as BullMQ does, if they carry the same tag. A key with another tag, or none, is refused, and so is a command that looks at keys the script does not name:

```
> EVAL "return redis.call('SET', 'other', 1)" 1 {t}a
(error) ERR Script attempted to access the key 'other', which is outside the hash tag 't' of its KEYS (lua-parallel-scripts)
> EVAL "return redis.call('DBSIZE')" 1 {t}a
(error) ERR Script attempted to run 'dbsize', which looks at keys it does not name, while running under the hash tag 't' of its KEYS (lua-parallel-scripts)
```

A script whose `KEYS` carry several tags holds all of them, and is held to them:

```
> EVAL "return redis.call('GET', '{c}x')" 2 {a}1 {b}1
(error) ERR Script attempted to access the key '{c}x', which is outside the hash tags 'a', 'b' of its KEYS (lua-parallel-scripts)
```

For a job queue, give every key of the queue one tag: BullMQ's `prefix` option set to `{orders}` puts all of one queue's keys under it, and different queues then run beside each other.

## Scripts without tags

With `yes`, a script whose `KEYS` have no hash tag also runs beside others, under a lock on each key it names, if its source keeps to its keys:

- every `redis.call` and `redis.pcall` names its command with a string literal, from the commands scripts may run;
- the keys it gives are `KEYS[1]`, `KEYS[2]` and so on;
- it only reads `KEYS` and `redis`, and does not use `_G`, `_ENV`, `loadstring`, `setmetatable` and the like.

A lock-release script is one:

```
> EVAL "if redis.call('GET', KEYS[1]) == ARGV[1] then return redis.call('DEL', KEYS[1]) else return 0 end" 1 lock:a token
(integer) 0
```

A script that builds a key name, `KEYS[1] .. ':log'`, does not keep to its keys and runs alone.

How a script is placed is decided from how it ran before:

- the first time it runs, it runs alone, and the server records how long it took;
- a script seen to take under 1 millisecond runs beside others; one that takes more than 5 milliseconds runs alone;
- queued scripts on one key or tag run by the turn holder, one after another, without waking each client in turn.

A command takes the lock of each tagged key it touches, whatever the setting. The locks on keys without a tag are switched on the first time a keep-to-keys script runs, and off after a minute with none.

## What always runs alone

| Case | Why |
|---|---|
| a function called with `FCALL` or `FCALL_RO` | a function may build any key |
| a script inside `MULTI` | the transaction already holds the server |
| a script with no keys | nothing says what it touches |
| a script whose `KEYS` have no tag and that does not keep to its keys | BullMQ's and Sidekiq's scripts build key names |
| the first run of a script | its cost is not known yet |

## What a script beside others may not do

A script that runs beside others is refused a command that looks at all the keys, or at state shared by every connection:

`KEYS`, `SCAN`, `DBSIZE`, `RANDOMKEY`, `FLUSHALL`, `FLUSHDB`, `SWAPDB`, `INFO` without a section (and `INFO keyspace`, `default`, `all`, `everything`), `MEMORY STATS`, `MEMORY DOCTOR`, `FT.*` searches, `TS.MGET`, `TS.MRANGE`, `TS.MREVRANGE`, `TS.QUERYINDEX`, `TS.QUERYLABELS`, `CLUSTER COUNTKEYSINSLOT`, `CLUSTER GETKEYSINSLOT`, `CLUSTER SLOT-STATS`, `FT.DROPINDEX ... DD`, `DEBUG POPULATE` and `MIGRATE`. It may not be the first to `SELECT` a database other than 0. The script that needs one of these runs alone: give it no keys, or run with `lua-parallel-scripts no`.

## Seeing how scripts ran

`INFO stats` counts each way a script ran. `CONFIG RESETSTAT` zeroes the counters. A build without Lua has none.

| Field | Counts |
|---|---|
| `scripts_run_beside_others` | scripts that ran beside others |
| `scripts_run_alone_parallel_off` | scripts alone because the setting is `no` |
| `scripts_run_alone_in_transaction` | scripts alone inside `MULTI` |
| `scripts_run_alone_function` | functions |
| `scripts_run_alone_no_keys` | scripts with no keys |
| `scripts_run_alone_no_tag` | scripts whose keys have no tag and that were not placed beside others |
| `scripts_run_alone_not_quick` | scripts alone because they were not seen to be quick |
| `scripts_run_by_turn_holder` | scripts run by the turn holder of their key or tag |
| `scripts_connections_moved` | not a script: a connection moved to the thread that serves its scripts' hash tag, or back ([below](#connections-of-a-busy-tag)) |
| `scripts_alone_runs`, `scripts_in_alone_runs` | runs of quick scripts that ran alone, and the scripts in them |
| `untagged_key_locks`, `_on`, `_off`, `_off_later` | the locks on untagged keys, and how often they were switched on and off |

A run of the lock-release script four times, a two-key script on `{queue}` three times, a script with no keys and a script that builds a key name:

```
> CONFIG RESETSTAT
OK
> INFO stats
...
scripts_run_beside_others:5
scripts_run_alone_parallel_off:0
scripts_run_alone_in_transaction:0
scripts_run_alone_function:0
scripts_run_alone_no_keys:1
scripts_run_alone_no_tag:3
scripts_run_alone_not_quick:1
scripts_run_by_turn_holder:0
untagged_key_locks:1
untagged_key_locks_on:1
untagged_key_locks_off:0
untagged_key_locks_off_later:0
...
```

With `tags`, the lock-release script and the key-building one both count as `scripts_run_alone_no_tag`; with `no`, all of them count as `scripts_run_alone_parallel_off`.

## Connections of a busy tag

On io_uring each connection is served by one worker thread, the one with the fewest connections when it was accepted. Scripts on one hash tag (or one key) run one at a time whatever threads their connections are on, so with those connections on several threads the tag's values go from one CPU's cache to another's, and most replies are handed from the thread that ran the script to the connection's own. Which connections will be busy is not known when they are accepted, either: two busy queues can be on one thread while another has nothing to do.

With [`lua-connection-affinity`](../reference/configuration.md#lua-connection-affinity) `yes` (new in 1.3.1, and the default), in a build with Lua on io_uring, a tag whose scripts take a tenth of a CPU or more is given a thread. If several connections send them, that is the thread with the fewest such tags, and the connections move there. If one does, as with one BullMQ worker process for each queue, it is the thread the connection is on.

The busy tags are kept spread over the threads: when a thread with two or more has little time left (it is busy for three quarters of it or more) and another has a good deal less to do, or two busy tags fewer, for half a second, one of them goes there with its connections. So eight busy queues end up two on each of four threads, wherever their connections were accepted. A tag that has gone from one thread to another stays for ten seconds at least, and twice as long each time after.

A connection moves when

- its last 64 scripts were all on that tag, took 8 microseconds or more on average, and it sent little else meanwhile;
- each read of its socket brought two scripts or more, on average, or scripts that took 45 microseconds or more together;
- every request that has arrived has been answered; and
- it is in no transaction, watches no key, has no subscription, is not in `MONITOR`, has `CLIENT TRACKING` off and replies on.

BullMQ sends its scripts so: a worker with some concurrency, or a producer that adds many jobs, has many under way on one connection. A connection that sends a short script only when the one before it is answered stays where it is: one thread would do the reads and writes of all of them one after the other, and that takes longer than handing short scripts between threads does. So does one that runs scripts of several tags in turn, or scripts shorter than 8 microseconds, or mostly plain commands.

A connection that has moved keeps everything else: its id, name, user, database, protocol, flags and counters. It moves to another thread once in ten seconds at most, and back from it once: when its last 512 scripts were short and nearly all sent one at a time (unless it is the only one of its tag), or when its tag is left to several threads. Connections over TLS do not move. In a build without Lua, and on Tokio (`--io-model tokio`, which is what runs under Docker's default settings), the setting does nothing.

**What it costs beside plain commands.** Connections of plain commands on the same thread as a busy tag wait for its scripts, and connections that were accepted while a tag was on one thread are not moved when it leaves. On a server that is kept busy by both, plain commands can be a few percent slower with it. `lua-connection-affinity no`, in the configuration file, on the command line or with `CONFIG SET`, leaves every connection on the thread that accepted it: each one that has moved goes back when it has run its next script. `INFO stats` counts the moves in `scripts_connections_moved`: where it stays 0, the setting changes nothing.

For BullMQ, put each queue name in braces (`{emails}`, as BullMQ's `prefix` option) so that queues run in parallel; the affinity is on by default.

## Other changes in 1.3

- `KEYS` and `SCAN` do not stop every connection while they run.
- In a cluster, a script that uses a key not named in `KEYS` while its slot is being moved is refused with `ERR Script attempted to access a non local key in a cluster node`, and `MIGRATE` is refused in a script beside others.

## Other changes in 1.3.1

- The order in which scripts hold the keys they declare is kept by a table of 65,536 locks (512 KiB) that keys are hashed to, where 1.3.0 had 4,096. Scripts whose keys share nothing rarely meet on one lock, so scripts on different hash tags wait for each other less often.
- `cjson.encode` and `cmsgpack.unpack` read and make Lua's values where they are, on its stack, and take a fraction of the time they took. The text, the values and the errors are the same.
- A script that calls through `server` is read for the keys it touches as one that calls through `redis`; `local s = server` and a local called `server` run alone.
