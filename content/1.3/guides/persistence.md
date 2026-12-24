---
title: "Persistence"
description: "How KiviDB keeps data across restarts: snapshots, the append-only file, and backups, and what each can lose."
version: "1.3"
weight: 110
---

KiviDB keeps the dataset in memory. What survives a restart is what has been written to disk, in one of three ways:

- **Snapshots** (`dump.kdb`): the whole dataset at one moment, written when asked for and when the server stops.
- **The append-only file** (`appendonly.aof`): every write, as it happens, on top of the last snapshot.
- **Backups**: a snapshot and the writes after it, in a directory of their own, to copy elsewhere and restore from.

With none of them, a server that stops loses what it held. With snapshots only, it loses what was written since the last one, unless it stopped cleanly. With the append-only file, it loses at most the last moments.

## Snapshots

A snapshot is the whole dataset in one file, `dump.kdb`, in the working directory ([`dir`](../reference/configuration.md#dir)). The format is KiviDB's own; it is not Redis's RDB.

A snapshot is written:

- by [`SAVE`](../commands/save.md), which replies once it is on disk, and [`BGSAVE`](../commands/bgsave.md), which replies at once and writes it in the background;
- when the server stops: on [`SHUTDOWN`](../commands/shutdown.md) (but not `SHUTDOWN NOSAVE`), on `SIGTERM` and `SIGINT`, and on Ctrl+C on Windows. `docker stop` and a Kubernetes pod being deleted send `SIGTERM`, so they save;
- when the append-only file is rewritten (below).

**There is no snapshot on a schedule.** Redis's `save 3600 1` lines are accepted in the configuration file, with a warning, and do nothing. A server that is killed (`kill -9`, the out-of-memory killer, a machine that loses power) without the append-only file loses everything written since the last `SAVE` or `BGSAVE`. Use the append-only file, or run `BGSAVE` from a scheduler of your own.

A snapshot is written to a temporary file, flushed to disk, and then renamed over `dump.kdb`, so a crash while saving leaves the previous one whole. There is no `fork`: the server captures the dataset in memory, holding writes for that moment, and writes the file while clients carry on.

What a save adds to memory is small. Strings are only held, and freed once written if they are written over or deleted meanwhile. The other values (lists, sets, sorted sets, hashes, streams) change in place, so they are laid out when the dataset is captured, in 1 MiB buffers that each capture thread hands to a writer thread of its own, which writes them to a spill file in the data directory (one for each capture thread, with no name, so nothing is left there however the save ends); the snapshot copies them into `dump.kdb` as it is written. While the disk keeps up, a capture thread holds about 8 MiB. In the 1.3.0 benchmark, a save of 20,000 sorted sets of 800 members (a 480 MB dump) under a writer added 12 MiB to the server's resident memory (1.2.2: 461 MiB), and the slowest write meanwhile took 358 ms (1.2.2: 384 ms). The disk's speed adds nothing to the time writes are held: when a writer is behind, the buffers wait in memory. A save needs room in the data directory for about one dump besides the previous `dump.kdb`. A save whose spill file fails (a full disk) fails, writes go on, and the previous `dump.kdb` stays. A replica's full sync and an online backup make their image in memory.

[`INFO persistence`](../commands/info.md) has `rdb_last_save_raw_size`, the bytes of the last snapshot's image, and `rdb_last_save_stored_size`, the bytes it took on disk, which are fewer with `rdbcompression yes`. A `BGSAVE` that runs shows its age in `rdb_current_bgsave_time_sec` (`-1` when none runs), and a checkpoint in `aof_current_rewrite_time_sec`.

### Compressed snapshots

With [`rdbcompression yes`](../reference/configuration.md#rdbcompression), every snapshot is written compressed: `dump.kdb` (by `SAVE`, `BGSAVE`, a rewrite of the append-only file and the stop of the server), the base of a backup, and a full sync to a replica that says it reads it. The image is the plain one, cut into blocks of 256 KiB, each compressed with zstd (level 1), or stored as it is if it does not shrink; each block carries a checksum, and the file ends with a marker that gives its length. A compressed file starts with `KIVIDBZ1`, a plain one with `KIVIDB01`. **It is off by default in 1.3.0**, so that a server can go back to 1.2: the default is planned to become `yes` in a later release.

A server that has been given `rdbcompression yes`:

```
> CONFIG SET rdbcompression yes
OK
> SAVE
OK
> INFO persistence
...
rdb_last_save_raw_size:14177856
rdb_last_save_stored_size:1410310
```

and the log says `Snapshot written: 14177856 bytes of image in 1410310 bytes, compressed 10.05x (rdbcompression yes), in 36 ms`. Those are 200,000 keys with 40-byte values that repeat; random values shrink little, and a block that does not shrink is stored as it is, so a compressed file is at most 0.01 % larger than the plain one. In the 1.3.0 benchmark, 6 million strings of 150 bytes took 1,007 MB plain and 32.7 MB compressed, a million hashes and 200,000 sets, sorted sets and lists 490 MB and 206 MB, and 6 million random strings of 16 to 64 bytes 359 MB and 305 MB. A save of those datasets took 0.2 to 1.7 seconds longer and 0.9 to 2.7 seconds more CPU, on up to two compression threads (the CPUs less one, shared by every save, never the threads that serve clients); on a disk that is slower than the compressor, a save is faster, as it writes a thirtieth of the bytes (6.2 seconds against 2.0 for the 6 million strings). Loading takes a little longer (11.2 seconds against 10.5 for those strings). A full sync sends a third to a thirtieth of the bytes, and the master adds less memory during it (99 MB against 1,055 MB for the strings).

Loading reads both forms, told apart by the first bytes. A compressed snapshot that is cut short, has no end marker, or has a block whose checksum or length does not match is refused as a whole, with the block named, never loaded in part; at startup that stops the server and leaves its directory as it is.

A full sync is compressed only for a replica of 1.3 or later (it says so with `REPLCONF capa kdb-blocks`). A replica of 1.2 or earlier, or of Redis, is sent the plain image, and so is every replica when the master has `rdbcompression no`.

#### Going back to 1.2

With the default, `rdbcompression no`, there is nothing to do: 1.3 writes the plain snapshots 1.2 reads. After `rdbcompression yes`, KiviDB 1.2.2 and earlier refuse a compressed snapshot (`bad magic`) and do not start on it, changing nothing on disk. To hand a snapshot to one, either `CONFIG SET rdbcompression no` and `SAVE` (with the append-only file on, the base it writes is plain too), or convert the file, server running or not, with the tools in the binary, which need no shell:

```
$ kividb kdb-decompress dump.kdb dump-plain.kdb
dump.kdb: 14177856 bytes of image, 14177856 bytes written to dump-plain.kdb
$ kividb kdb-compress dump-plain.kdb dump.kdb
```

Each tool reads its input through first, as the server would load it (every key and value, every section, and for a compressed file every block's length and checksum), and refuses what the server would refuse: exit 1, a message, no output file. The keys are not kept, so memory stays small whatever the size. `kdb-decompress` takes a compressed snapshot only and `kdb-compress` a plain one only; a plain snapshot needs nothing to be read by 1.2. The output goes through a temporary file beside it, is read through again, synced and renamed into place; an output that exists is not replaced (exit 1) unless `--force` comes before the file names:

```
$ kividb kdb-decompress dump.kdb dump-plain.kdb
kividb kdb-decompress: dump-plain.kdb exists: it is not replaced (pass --force to replace it)
```

A backup's base (`appendonly.aof.N.base.kdb`) is a snapshot like any other: taken with `rdbcompression yes`, 1.2 cannot restore it. Convert it with `kdb-decompress`, or take the backup with `rdbcompression no`.

#### Snapshot records an older release does not read

The snapshot reader takes the records of earlier releases; the writer emits one of the records below only when there is something for it to carry (a stream with no idempotent producers, for example, is written in the form 1.2 reads). An older release stops reading at the first section it does not know, so these come after everything it reads, and a snapshot that holds one cannot be read by 1.2.x: it refuses the file and does not start, changing nothing on disk.

| Record | Carries | Written when |
|---|---|---|
| stream, tag 13 | the stream, and the state of idempotent production (`XADD ... IDMP`): each producer's remembered IDs and their entries, and the stream's `IDMP-DURATION` and `IDMP-MAXSIZE` | the stream has idempotent producers |
| time series, tag 14 | the series, its duplicate policy and its compaction rules | always for a series |
| time series, tag 17 | tag 14, then whether the series is a compaction of another (and which), then its `IGNORE` time and value differences | the series has `IGNORE`; 1.2 refuses it |
| probabilistic value, tag 40 | the kind (Bloom, Count-min, Top-K, Cuckoo, t-digest), the version of its encoding, then the value | a probabilistic key exists |
| vector set, quantized | a `Q8` or `BIN` vector set with its vectors stored quantized | such a set exists; 1.2 refuses it |
| alias, field options, synonyms and dictionaries sections | `FT.ALIASADD` aliases; each index's `STOPWORDS` and field options; synonym groups and dictionaries | an index uses them |
| function libraries section | every library loaded with `FUNCTION LOAD`; a build without Lua loads the rest and leaves them out | libraries exist |
| document order section, after every other | for each index with TAG, NUMERIC or TEXT fields, its documents' keys in the order they were written | the index has such fields; 1.2 reads everything before it and gives documents its own order |

Going back to 1.2.x is therefore a matter of deleting, or moving off with `DUMP`, the keys and indexes it cannot read (see [Upgrading](../get-started/upgrading.md#going-back-to-12x)). A snapshot without any of them loads on 1.2.2 as it is.

A snapshot is the dataset at one moment, with the append-only file on or off: a transaction, a script or an `MSET` is in it whole or not at all. Before 1.2, with the append-only file off, the dataset was copied a part at a time, and a transaction whose keys were in two parts could be saved half applied.

[`LASTSAVE`](../commands/lastsave.md) gives the time of the last save of the whole dataset: `SAVE`, `BGSAVE`, the save at shutdown, a rewrite of the append-only file, or a replica's copy of its master's dataset. After a restart it starts at the time the server started. Before 1.2, it was `0` after a restart, and only `SAVE` and `BGSAVE` moved it.

```
> SET greeting hello
OK
> BGSAVE
Background saving started
> LASTSAVE
(integer) 1793114399
```

Since 1.3.1, a snapshot can capture one large hash in parallel (a hash of 65,536 fields or more shares the capture workers with large sorted sets), a packed list of 131,072 or more elements with at least four capture workers, and a sorted set of 131,072 or more members with at least two. The format of the snapshot is the same. `aof_last_rewrite_workers` can exceed one even for a database with a single key.

## The append-only file

With the append-only file on, every write is appended to `appendonly.aof` as it happens. At startup the server loads `dump.kdb` and then replays `appendonly.aof` on top of it.

Turn it on when the server starts, with `--aof` on the command line or `appendonly yes` in the configuration file:

```
kividb --aof
```

or while it runs, which first writes a snapshot, so that the file starts from it:

```
> CONFIG SET appendonly yes
OK
```

What is written is the effect of each command rather than the command itself: an `EXPIRE` as the time the key expires, an `SPOP` as the members it removed, a script as the writes it made, and a key that expires as an `UNLINK` (a `DEL` with [`lazyfree-lazy-expire no`](../reference/configuration.md#lazyfree-lazy-expire)). A transaction, or a script that writes more than once, is written between a `MULTI` and an `EXEC`, so that it is replayed whole or not at all. Replaying the file gives the same dataset, whatever the clock says when it is replayed: nothing expires while it is loaded.

Two more commands are written as the value they left, so that a replay over a snapshot gives the same result however often it runs: `INCRBYFLOAT` as an absolute `SET`, and `HINCRBYFLOAT` as `HSETEX key KEEPTTL FIELDS 1 field value`, as Redis 8.10 sends it. The field keeps its time to live, on a replica and after a replay.

Expiries are in the file since 1.1.3. Before it, a key expired by the clock at replay, so a restart after a key's time replayed a write made while it lived onto a nonexistent key, which came back with no time to live, for good. Transactions are in `MULTI` and `EXEC` since 1.2: before it, their writes were written one by one, and a process killed between two of them left half the transaction in the file. A transaction whose `EXEC` never reached the file is now dropped at startup, and cut off the file, with `Revert incomplete MULTI/EXEC transaction in AOF file` in the log. A 1.1 server that replays a file 1.2 wrote applies each write, and logs an error for each `MULTI` and `EXEC`.

### What a crash can lose

A write is acknowledged once its record is in the file, as in Redis: the reply to a command that wrote waits until its record has been written, to the operating system's cache. When it is flushed to disk is [`appendfsync`](../reference/configuration.md#appendfsync):

- `everysec`, the default: once a second.
- `always`: before each write is acknowledged, as in Redis. Replies waiting at the same time share one flush. It costs writes a second; a failed write or flush stops the server rather than acknowledge a write that is not on disk, and [`aof-ack-after-write no`](../reference/configuration.md#aof-ack-after-write) has no effect.
- `no`: once a second too.

`always` is since 1.2.1. In 1.2.0, `appendfsync always` was accepted and did nothing: the file was flushed once a second whatever was set.

| What happens | What is not on disk |
|---|---|
| `SHUTDOWN`, `SIGTERM`, `docker stop` | Nothing: the server writes out everything and saves a snapshot. |
| The process is killed (`kill -9`, the out-of-memory killer, a container stopped without a grace period) | No write that was acknowledged: its record is in the file. The one exception is below. |
| The machine crashes or loses power | Up to about the last second of writes; with `appendfsync always`, no write that was acknowledged. |

Before 1.2, a write was acknowledged once its record was queued for the file, and a process that was killed could lose the last few.

**The exception: a reply waits at most 5 seconds.** If the disk falls so far behind that a write's record hasn't reached the file after 5 seconds, the reply is sent anyway and the server logs `AOF: a reply waited 5 s for its write to reach appendonly.aof and was sent without it`. A process killed just after such a reply can lose that write. It takes a disk that can't keep up: seen after a bulk load of millions of keys, while the file's automatic rewrite competed with the writes on a standard SSD. For write-heavy servers with the append-only file on, use a disk sized for the write rate (premium or provisioned-IOPS volumes), and watch for that log line. Filed as [kividb#243](https://github.com/kividbio/kividb/issues/243).

Waiting costs writes, not reads: on a 16-core server, 20 to 28% fewer `SET`s a second with 50 clients, with or without pipelining, and under 10% with one client. Replies waiting at the same time are sent after one write to the file. With the append-only file off, nothing waits. [`aof-ack-after-write no`](../reference/configuration.md#aof-ack-after-write) acknowledges a write once its record is queued, as before 1.2: faster, for those who would rather lose the last few writes to a killed process.

[`WAITAOF`](../commands/waitaof.md) waits until the writes a client has made are flushed to disk, for a client that cannot afford to lose one even to a crash of the machine.

### A replica's acknowledgement

A replica tells its master how far it has taken the master's stream with `REPLCONF ACK <offset>`: after each batch it applies, in answer to a `REPLCONF GETACK`, and once a second besides. The master's [`WAIT`](../commands/wait.md), and the wait of a shutdown for its replicas, compare that offset with the one they wait for. A replica that comes back, by a partial resync or a full sync, counts only once an acknowledgement of its own reaches the offset: the master takes neither the offset it continues from nor the one a full sync announces as acknowledged. A replica counts once, by the newest of its links, and [`min-replicas-to-write`](../reference/configuration.md#min-replicas-to-write) counts it by the time of its last acknowledgement.

What the offset means follows the replica's own settings:

| Replica's settings | A replica acknowledges an offset once |
|---|---|
| The append-only file is off | it has applied the stream up to it |
| `appendfsync always` | its append-only file holds the records up to it, synced to disk |
| `appendfsync everysec` or `no`, `aof-ack-after-write yes` (the default) | its append-only file holds the records up to it, written to the file |
| `appendfsync everysec` or `no`, `aof-ack-after-write no` | it has applied the stream up to it |

A replica with `appendfsync always` or `aof-ack-after-write yes` goes on applying the stream while its file writer writes, so what it acknowledges can trail what it has applied by a few milliseconds, and what it serves to reads. With these settings, `WAIT 1` returning 1 means the replica's file has the write, and the replica keeps it if its process is killed (with `always`, if it loses power too). The wait for the disk has no limit of 5 seconds, as a client's reply has. While a replica's file does not describe its dataset, from `CONFIG SET appendonly yes` until that command's rewrite is done, it acknowledges nothing new.

It costs the master little, and the replica a sync under `always`. On Azure `Standard_D4s_v5` VMs with premium SSDs for the master's file and the replica's, 50 connections writing 100-byte values and one more doing `SET` then `WAIT 1`: with `appendfsync always` on both, about 26,000 `SET`s a second and a `WAIT 1` of 12.0 ms at the median and 18.3 to 18.9 at p99; with `everysec` and the default `aof-ack-after-write yes`, about 270,000 `SET`s a second and a `WAIT 1` of 1.65 to 1.74 ms at the median and 5.0 to 5.5 at p99. A replica whose file shares a disk with its master's takes part of that disk's syncs from the master.

`WAITAOF` counts the master's own file. The replicas element of its reply is `0` in 1.3, whatever the replicas hold.

### When the disk does not take a write

A write to `appendonly.aof` that the disk takes only in part (a full disk) is taken back: the file is cut to where it was before the write, so that it never holds half a record with more after it, and the write's records, with everything queued after them, are held in memory and written first, in order, as soon as the disk takes them. Until then:

- commands that would be logged are refused with `-MISCONF Errors writing to the AOF file: <the system's message>`, as Redis refuses them: writes, `EVAL`, `EVALSHA` and `FCALL`, and an `EXEC` whose transaction holds a write (`EXECABORT`). Reads, `PING` and scripts that only read are served;
- the replies to writes already held wait, as for a disk that is behind (at most 5 seconds), and `WAITAOF` counts no sync;
- a checkpoint fails rather than turn the log over; so do `CONFIG SET appendonly yes` and a save with the append-only file off, each with an error that says why;
- `INFO persistence` shows `aof_last_write_status:err`, and `aof_buffer_length` the bytes held.

Once the disk takes them, writes are accepted again. At most 256 MiB is held; past that the server stops rather than hold more or write the log with a hole in it. At a shutdown, records still held are in memory only: `SHUTDOWN` fails and the server runs on, as when its final save fails, saying how many bytes are in memory only; `SHUTDOWN NOSAVE` and a signal exit with status 1. The snapshot such a checkpoint was writing is left in the data directory as `dump.kdb.<pid>.<n>.tmp`, which nothing reads; the next start removes it and logs a warning for each.

A sync of the log that fails (`fsync` returning `EIO`) refuses the same commands, shows `aof_last_write_status:err` and makes `WAITAOF` count nothing until a checkpoint has put the dataset in a snapshot: after a failed sync the operating system may have dropped what it held, and a later sync that succeeds does not say that it is on disk. Run [`BGREWRITEAOF`](../commands/bgrewriteaof.md) once the disk is healthy. Under `appendfsync always`, a sync that fails stops the server, as in Redis. Redis is less strict: it clears the refusal at the next sync that succeeds.

### Rewriting

The file grows with every write. Rewriting it saves a snapshot to `dump.kdb` and starts `appendonly.aof` again, empty, from that snapshot: the two always go together. It happens:

- on its own, once the file is at least [`auto-aof-rewrite-min-size`](../reference/configuration.md#auto-aof-rewrite-min-size) (64 MB) and has grown by [`auto-aof-rewrite-percentage`](../reference/configuration.md#auto-aof-rewrite-percentage) (100%) since the last rewrite; the server checks every 10 seconds, whether the file was on when it started or turned on with `CONFIG SET appendonly yes`;
- on [`BGREWRITEAOF`](../commands/bgrewriteaof.md), and on `SAVE`, `BGSAVE` and shutdown.

Before 1.2, a file turned on with `CONFIG SET appendonly yes` was not rewritten on its own until the server restarted.

While the snapshot is taken, writes wait; it is a copy in memory, and they go on while the file is written.

Checkpoints (a rewrite, `SAVE`, `BGSAVE`, the snapshot at shutdown) run one at a time: one has the files to itself from the start until it has removed the old log. A `BGREWRITEAOF` sent while one runs is served by exactly one more after it. The new `appendonly.aof` is written before the old one is moved aside, and a start that finds `appendonly.aof.prev` with no `appendonly.aof` beside it replays it.

That is since 1.1.3. In 1.1.0 to 1.1.2, overlapping checkpoints could lose acknowledged writes or bring deleted keys back, and a crash in the middle of a rewrite could leave no log, so that the next start replayed nothing written since the last snapshot.

#### The old log is complete before the new one is replayed

The old log's last writes and the new log's first writes reach the disk through separate syncs. The server never syncs the new log before the old one, but the operating system writes pages back in any order, so a power failure before the old log's sync could leave the new log's first writes on disk without the old log's last ones. To make that visible, the new log opens, after its header, with a record of where the old log ended when it was turned over: its length and a hash of its last 4 KiB (`KIVIDB.AOF-OLD-LOG-END`, 83 bytes). A restart replays the new log only when the old log matches that record. When it does not, the restart:

- replays the old log up to its last whole record, as it would a log cut short, and not the new log, so the dataset is what the writes up to there made, never later writes without the earlier ones;
- logs a `[WARN]` that says the checkpoint did not finish and why;
- keeps the new log aside as `superseded.<time>.<n>.appendonly.aof` (see [Logs kept aside](#logs-kept-aside)), with instructions to apply its writes by hand, knowing that the ones between the two logs are in neither;
- starts `appendonly.aof` again after the old log, which it cuts after its last whole record.

None of the writes in such a new log was reported synced: under `appendfsync always`, and for `WAITAOF`, a sync of the new log first syncs the old one and the directory. What is at stake is the writes `everysec` allows a power failure to take. An old log that ends in a record cut short is cut after its last whole record at that restart, before a later checkpoint can add records to it. Under `everysec` and `no` the checkpoint also syncs the log just before it turns it over, so that the old log's last sync has little left to write. `aof-load-truncated no` changes nothing: the restart loads what is there and keeps what it leaves out.

A log written by 1.2.2 or earlier has no such record and loads as it did there. Going back to 1.2 after 1.3 has turned a log over: 1.2 replays the record as an unknown command and passes over it (it logs `[WARN] Replication: Replicated command error (non-fatal): -ERR unknown command 'KIVIDB.AOF-OLD-LOG-END', with args beginning with: ...`), loading every write; but it takes a log that holds only the record for one written to, so a node stopped cleanly does not go on from its saved replication point (a replica asks for a full sync). A `SAVE` or `BGREWRITEAOF` under 1.2 writes a log without it. The log on disk is not a Redis append-only file: it starts with `KIVIDLT1`.

### Turning it on and off

With the append-only file off, no `appendonly.aof` is made or needed. [`CONFIG SET appendonly yes`](../commands/config-set.md) starts a new, empty log and writes the dataset out before it replies; if the log cannot be created, the reply is an error and the file stays off. Before 1.2.1, every start made an empty `appendonly.aof`, on or off, and a server that could not create it exited ([kividb#47](https://github.com/kividbio/kividb/issues/47)); `CONFIG SET appendonly yes` appended to whatever log was there, and a crash before its checkpoint finished could bring back old writes.

### Logs kept aside

A log that is not replayed is never deleted. Since 1.2.1, when a log in the directory does not go on from the snapshot that was loaded (the snapshot was saved later with the file off, say), the server moves it aside as `superseded.<time>.<n>.appendonly.aof` (or `.appendonly.aof.prev`), logs a warning that says whether its writes are already in the dataset, and lists such files at every start. `INFO persistence` counts them, as `aof_superseded_files` and `aof_superseded_bytes`. The server never removes them: once you have checked one, delete it yourself. Do not send its writes to the server if the warning says they are in the dataset already, which would apply them twice.

Before 1.2.1, a restart with the file on, after a save made with it off, replayed the old log over the newer snapshot, and applied its writes twice. A directory left that way by 1.2.0 is recognised: the old log is kept aside, not replayed.

### The checkpoint's turn-over

Since 1.3.1, a checkpoint turns the log over in two renames, each on disk before the next step. Before writes are held, it writes and syncs the new, empty log as `appendonly.aof.rewrite.tmp`, moves `appendonly.aof` to `appendonly.aof.prev` and syncs the directory; the server goes on appending to the same file under its new name. At the turn-over the new log takes the name `appendonly.aof`, in one rename made with the log locked, and the directory is synced again before any write in the new log is reported synced. However a checkpoint stops, a power failure included, every log the dataset on disk goes on from is under `appendonly.aof`, `appendonly.aof.prev` or `appendonly.aof.rewrite.tmp`. The files are those 1.3.0 writes and reads.

From the move to the turn-over, which takes as long as the capture of the dataset, the log is `appendonly.aof.prev` and there is no `appendonly.aof`. A copy of the data directory made then (a copy of the files, not a `BGSAVE` or a `BACKUP`) must take `appendonly.aof.prev` with `dump.kdb`, or it holds the dump without the writes since. A checkpoint that fails before its turn-over gives the log its name back; if that rename fails, the server goes on writing to `appendonly.aof.prev` (`aof_current_size` in `INFO` gives its size), a start replays it as the old log of a checkpoint that did not finish, and the next checkpoint turns the log over from there.

A start that finds `appendonly.aof` on a later save number than the one on disk, with no `appendonly.aof.prev` beside it, stops, and says what to do. It does so also when there is no save number (`dump.kdb.gen`) and no dump on disk, as at the first checkpoint in a data directory. The message names the files found, the length the new log records for the old log, and the two ways on: put `appendonly.aof.prev` back and start again, or move `appendonly.aof` out of the data directory and start from `dump.kdb`. The files are left as they are. A dump and a log without `dump.kdb.gen`, as a restore leaves them, load as they are.

## Starting up

At startup the server loads, in order:

1. `dump.kdb`, if there is one; if not, a Redis `dump.rdb`, if there is one;
2. `appendonly.aof`, on top of it, if the append-only file is on. Started without it, the server ignores the file.

A file that exists and cannot be read stops the server, rather than starting it empty. An `appendonly.aof` whose last record was cut short by a crash is cut back to its last whole record, with a warning; damage before the end stops the server. An `appendonly.aof` that belongs to a newer `dump.kdb` than the one there stops it too: the files were not copied together.

Since 1.2.1, a snapshot that is not whole is refused rather than loaded in part: a `dump.kdb` cut short anywhere, an RDB file with a bad checksum (unless `rdbchecksum no` is set), and a file with keys in more databases than the server has ([`databases`](../reference/configuration.md#databases)); the message names the database and the `databases` to start with. 1.2.0 loaded the keys before a cut, started without the times to live, function libraries and indexes stored after one, and dropped, or merged into database 0, the databases past its own. A sorted set with a `NaN` score is refused too, naming the key.

The files that belong together, all in the working directory:

| File | What it is |
|---|---|
| `dump.kdb` | The last snapshot. |
| `dump.kdb.gen` | Which snapshot it is, so that `appendonly.aof` is replayed on the right one. |
| `dump.kdb.repl` | Where a replica was in its master's stream, so that it can carry on after a restart. |
| `dump.kdb.clean` | On a cluster node: left by a clean stop, to say the final snapshot is whole, and removed when the node starts. A [cluster](cluster.md#a-master-back-without-its-data) master that starts without it, and without the append-only file, takes itself to have come back without its data. Since 1.1.3. |
| `appendonly.aof` | The writes since the snapshot. |
| `appendonly.aof.prev` | The writes before it, while a rewrite is not yet finished. |
| `nodes.conf` and the files beside it | On a cluster node: the cluster state and what goes with it ([below](#the-clusters-nodesconf)). |
| `kividb.lock` | Held by the server using the directory ([below](#one-server-per-data-directory)). Since 1.2. |

Copy them together, or not at all. A [backup](#backups) is the safe way to copy a running server's data.

### One server per data directory

A server locks `kividb.lock` in its working directory before it reads anything there, and holds the lock until it exits. A second server started in the same directory waits for the first to exit, and says so in its log every 5 seconds (`The data directory <dir> is in use by another process (it holds kividb.lock): waiting for it to be free`). Then it starts, and loads what the first one saved as it stopped.

That is what happens when a replacement pod is started on a volume while the old one is still stopping, after a forced delete in Kubernetes. Before 1.2 the two could run at once, and the new one could load an old snapshot and carry on from it, losing the writes acknowledged since. Give each server a directory of its own.

### Coming from Redis

A Redis `dump.rdb` in the working directory is loaded when there is no `dump.kdb`; the next snapshot is written as `dump.kdb`. KiviDB reads files from Redis 6.2 up to Redis 8.12 (RDB version 17), Redis Stack 6.2 included, and from Valkey 7.2 up to Valkey 9.1 (the format with a `VALKEY080` header, its hashes with field times to live included), and Dragonfly's and KeyDB's with their hash fields' times to live. What it cannot hold is refused by name, with the file, the full sync or the `RESTORE` stopping and no key made, rather than skipped:

- a file from a Redis newer than 8.12, which is refused naming its RDB version, and Valkey 9.2's format (RDB 81);
- a roaring bitmap (`TYPE` `bitmap`, Redis 8.12), and a set in the encoding Redis 8.12 uses for members with their own times to live (`SPEXPIRE`), because KiviDB keeps no times to live for set members; the same holds for a KeyDB set member's time to live;
- a Count-min sketch made with `CELL_SIZE` other than 4 bytes, and a t-digest (their RDB values are refused);
- a Dragonfly `.dfs` file and its Bloom filters, and the data of another module.

Bloom filters, Cuckoo filters, Count-min sketches and Top-K sketches load and answer as they did on Redis. [Migrating from Redis](migrating-from-redis.md) lists what comes across and what does not. KiviDB does not write RDB files, and does not read Redis 7's multi-part append-only files. To load one Redis snapshot from anywhere, start the server with [`preload-file`](../reference/configuration.md#preload-file) `rdb:/path/to/dump.rdb`.

### A directory Redis wrote

Redis 7 and later, and Valkey, keep their append-only file in a folder, `appendonlydir/` (the name `appenddirname` gives it), with a `.manifest` file in it. KiviDB does not read it. Before anything is loaded or written, a start with **no `dump.kdb`** looks at the folder, and at an `appendonly.aof` that Redis 6 or earlier wrote with an RDB preamble (it begins with `REDIS`):

- If `appendonly.aof` is KiviDB's (its own header, or, beside the folder, a first command: releases before 1.2 wrote no header), KiviDB started in this directory before: it starts as usual, with the AOF on or off, and logs one warning naming the folder that is not read. A log that cannot be opened or read is not looked at here: with the AOF on, the load reports it.
- If the folder holds no data (a base file with no key, and empty logs), the start goes on.
- If `dump.rdb` holds everything, it is loaded as always, and the log says the folder is not read. That is so when the `ctime` inside `dump.rdb` (seconds, written by Redis when the save began) is later, by a whole second, than the modification time of every file in the folder (but the manifest, which Redis 8.12 writes again as it stops). The file times of `dump.rdb` are not used, since a copy changes them. A copy that changes the times of the folder's files makes the dump look older: the start is refused, although the dump is current.
- Otherwise the server exits with status 1 and changes nothing. The message gives the path and three ways to go on: `SAVE` in Redis, a clean stop, and the folder moved out of the data directory; or an empty directory with `REPLICAOF` to the running Redis; or, to start without the data, the folder moved away. There is no setting: moving the folder is the switch. A folder that cannot be listed is refused the same way, and the message says so. A folder with data Redis never saved to `dump.rdb` stays refused where KiviDB ran with the AOF off and never saved either (it wrote no `dump.kdb`): move the folder away to go on.

With a `dump.kdb` the directory is KiviDB's and nothing of this applies; neither with `--preload-file`. A node with `replicaof` in its configuration logs a warning where the others refuse. A log of Redis 6 or earlier without a preamble is replayed like any other log when the AOF is on; with it off the server logs that `appendonly.aof` is not read. See [Migrating from Redis](migrating-from-redis.md#4-move-the-data).

## The replication point across a restart

A replica saves where it was in its master's stream in `dump.kdb.repl`, so after a restart it asks its master to carry on from there rather than copy everything again. A master that stops cleanly and starts again from the same files resumes from the point it saved. It takes a new replication id for that, and keeps the old one as `master_replid2` with `second_repl_offset`, so a replica that was following the old id still continues by a partial resync. For example, after a clean `SHUTDOWN` and a start of a master:

```
master_replid:8047cf2f...
master_replid2:5a7339d2...
second_repl_offset:106
```

The replica's own log says `Partial resync ... continuing from offset 105`. A replica shows the id of its master as `master_replid` in `INFO replication`. When the servers are run by the Kubernetes operator, use operator 0.7.2 or later before upgrading masters to 1.3.0: it knows about the new id. See [Replication](replication.md#upgrading).

## The cluster's nodes.conf

A [cluster](cluster.md) node keeps its view of the cluster in `nodes.conf` ([`cluster-config-file`](../reference/configuration.md#cluster-config-file)), in the working directory. The file has one line per node, in the form of [`CLUSTER NODES`](../commands/cluster-nodes.md).

The address field of a line reads `ip:port@bus-port,,shard-id=<id>`, and the last line holds the epochs:

```
vars currentEpoch 6 lastVoteEpoch 0
```

The node saves it every time something in it changes (a node joins, a slot moves, an epoch is raised, a vote is given). A save writes the new content to a file beside it, syncs it, puts it in place of `nodes.conf` (on Linux by exchanging the two files, which is as atomic as a rename) and syncs the directory, so a stop at any moment leaves the old file or the new one. The file the exchange leaves behind is kept as `nodes.conf.spare-<n>` and written over by the next save; files left by a stop are removed at start-up. Both nodes of a `CLUSTER MEET` save the file before the command is answered. A failover waits for the file to be on disk on the node that gives a vote or takes a slot, so the disk under the cluster directory should answer in milliseconds.

A file that does not end with its `vars` line is refused at start-up as incomplete, and an empty one is refused as empty (`nodes.conf is empty`). The node does not read such a file as far as it goes: a file read in part would give the node a different set of slots and epochs. A file is left as it is; delete it to start the node afresh. The format is the one 1.2 used: 1.3 reads 1.2's files and 1.2 reads 1.3's.

Three more files, named after `cluster-config-file`, carry what a node must keep across a restart:

| File | What it holds |
|---|---|
| `nodes.conf.came-at` | For each slot, its owner and the epoch at which the claim that gave the slot to that owner was made. A master asked for its vote refuses it to a replica that claims a slot of its master at an older epoch. Without the file, each slot is taken to have come at its owner's config epoch. |
| `nodes.conf.not-held` | The slots a replica does not hold, with the epoch they are claimed at, read back when it starts. |
| `nodes.conf.handovers` | The atomic slot migrations whose hand-over is under way. A source that starts with one listed holds writes to those slots until it knows where they went. A file that cannot be read whole stops the node (`cluster handovers file '...' is unreadable`): check the slots it lists with `CLUSTER SHARDS` on another node, then remove the file by hand. |

A cluster node refuses to start with keys outside database 0, as a cluster has one database (`can't have keys in a DB different than DB 0 when in Cluster mode`). Its data on disk is kept: start it once without `cluster-enabled`, move the keys to database 0 with `SELECT n` and `MOVE key 0` (or delete them), save, and start it again as a cluster node.

## Backups

A backup is a copy of the dataset, taken while the server runs, that can be copied elsewhere and restored. It is Redis 8.10's backup.

```
> BACKUP START
OK
> BACKUP STATUS
1) "state"
2) "incrementing"
...
> BACKUP SEAL
OK
> BACKUP LIST
1) ".../backupdir/appendonly.aof.1.base.kdb"
2) ".../backupdir/appendonly.aof.1.incr.aof"
3) ".../backupdir/appendonly.aof.manifest"
```

[`BACKUP START`](../commands/backup-start.md) writes a snapshot into [`backupdirname`](../reference/configuration.md#backupdirname), under the working directory, which must be empty, and then records every write after it. [`BACKUP SEAL`](../commands/backup-seal.md) stops recording, flushes it to disk, and writes the manifest: the backup holds the data as it was at the seal. It works with the append-only file on or off, on a master or on a replica.

Copy the directory away, then [`BACKUP CLEANUP`](../commands/backup-cleanup.md) deletes it, so that another backup can start. [`backup-sealed-ttl`](../reference/configuration.md#backup-sealed-ttl) does that on its own, some seconds after the seal.

To restore, start a server with the manifest as its [`preload-file`](../reference/configuration.md#preload-file):

```
kividb --preload-file aof:/backups/2026-10-26/appendonly.aof.manifest
```

It loads the backup, and nothing else: not its own `dump.kdb` or `appendonly.aof`. It does not start if the backup cannot be loaded.

### After a restart

A server that restarts finds the backup in `backupdirname` again. A sealed one is still sealed: `BACKUP LIST` lists its files, `BACKUP CLEANUP` deletes them, and `backup-sealed-ttl` counts from the seal. One that the restart cut short is failed, and [`BACKUP STATUS`](../commands/backup-status.md) says `interrupted by a restart`; `BACKUP CLEANUP` or the next `BACKUP START` deletes it.

Before 1.2, the server forgot a backup when it stopped: after a restart, `BACKUP CLEANUP` said there was nothing to clean up, and `BACKUP START` refused the directory until its files were deleted by hand.

## Replicas

A replica keeps its data like any server: its own `dump.kdb` and, if it is on, its own `appendonly.aof`, of the writes it receives from its master. After a clean restart it carries on from where it was in its master's stream, without copying the whole dataset again. See [Replication](replication.md).

## Choosing

| You need | Use |
|---|---|
| A cache, which can start empty | Nothing, or `BGSAVE` now and then to start warm. |
| Data that survives a clean restart | Snapshots: they are saved at shutdown. |
| Data that survives a crash, but for the last moments | The append-only file. |
| Copies elsewhere, to restore from | Backups, with the append-only file or without. |
