---
title: "Configuration"
description: "Every setting of KiviDB 1.3: its default, how it is given, and what it does."
version: "1.3"
weight: 20
---

Every setting of KiviDB 1.3. A setting is given when the server starts, on the command line (`--name value`) or in the configuration file (`name value`, a setting a line; the file is the one `--configfile` names). Most can also be read with `CONFIG GET` and changed with `CONFIG SET` while the server runs. Each setting says which of these it takes.

A configuration file with a line the server does not know stops it from starting, with the line's number. A setting given both on the command line and in the file takes the command line's value.

## Network

### `bind`

**Default:** `* -::*` · **Since:** 1.1.0 · **Command line:** `--bind <BIND>` · **Config file:** yes · **`CONFIG SET`:** no: at startup only

The default became `* -::*` in 1.3.0.

The addresses the server listens on, up to 16, separated by spaces: `bind 127.0.0.1 -::1`. The default is `* -::*`: every IPv4 address, and every IPv6 address where the machine has IPv6. `*` is all IPv4 addresses and `::` all IPv6 ones; `bind ::` listens on IPv6 only, and an IPv6 socket accepts IPv6 clients only. A `-` before an address skips it, without an error, if the machine does not have it. A server that listens on every address has to be firewalled for IPv4 and IPv6 both; see [Security](../guides/security.md). On the command line it is `--bind`, with the addresses in one quoted value. Until 1.2.2 the default was `0.0.0.0`, IPv4 only.

### `client-output-buffer-limit`

**Default:** `normal 0 0 0 slave 268435456 0 0 pubsub 33554432 8388608 60` · **Since:** 1.3.0 · **Command line:** no · **Config file:** accepted, but has no effect · **`CONFIG SET`:** yes

How much may wait to be written to a client before it is disconnected, by class: `client-output-buffer-limit <class> <hard> <soft> <seconds>`. The classes are `normal` (ordinary clients), `pubsub` and `replica` (`slave` is the same class). A client is closed at once when what waits for it passes the hard limit, or when it has stayed over the soft limit for the number of seconds. `0` turns a limit off. Sizes take units (`32mb`). The defaults are `normal 0 0 0`, `pubsub 32mb 8mb 60` and `replica 256mb 0 0`. `CONFIG GET` always lists all three classes; `CONFIG SET` takes the class group as one argument, as in `CONFIG SET client-output-buffer-limit "pubsub 64mb 16mb 30"`.

A replica's hard limit is [`repl-replica-max-backlog-bytes`](#repl-replica-max-backlog-bytes) under another name. Unlike Redis, a replica has no soft limit by default (Redis has 64 MB for 60 seconds), so that a burst a replica came through before does not become a full sync; a soft limit that is set holds only once the replica's queue has been under it after a full sync or a partial resync. A client's replies are held to the limits after each reply, so a pipeline of large replies is cut after the reply that takes the client to its hard limit. `INFO stats` counts the clients closed for it in `client_output_buffer_limit_disconnections`, and [`CLIENT LIST`](../commands/client-list.md) shows what waits for a client as `omem`. Before 1.3.0 the setting was read back but the limits were fixed (32 MB for a subscriber).

### `client-query-buffer-limit`

**Default:** `1073741824` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The most unread input a client may hold, 1 GB by default (from 1 MB up). A client that holds more is closed, with a log line and no error reply, after the replies it is owed, and counted in `client_query_buffer_limit_disconnections` of `INFO stats`. Since 1.3.1 it holds every client, as in Redis: what counts is the argument still arriving, with its line end, and the arguments a `MULTI` has queued. The arguments of one request that have arrived whole, and the commands of a pipeline, are not added together, so an `MSET` of many values, or a pipeline, can come to more than the limit; one request holds 1 GB in all, or the limit if it is higher. For a client that waits (a blocking command, a pause), all it has sent meanwhile counts. The stream from a master is not held to the limit, and the source of a slot import is held to 1 GB instead, or to the limit if it is higher. `CONFIG SET` applies to the requests arriving at that moment.

### `maxclients`

**Default:** `10000` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The most clients connected at once, plaintext and TLS together; a TLS client counts from the start of its handshake. One more is closed: a plaintext client first gets `ERR max number of clients reached`, as in Redis, and the log says `{n} clients connected (maxclients); closing new connections`, at most every 10 seconds. Lowering it with `CONFIG SET` leaves the clients already connected; `INFO clients` gives the value in effect.

At startup KiviDB raises the open-file limit (`ulimit -n`) to `maxclients` plus what the server keeps for itself (32 files, or on io_uring 40 and 8 a worker thread), if the hard limit allows; if it does not, it lowers `maxclients` to fit and logs a warning (`maxclients 10000 needs 10152 open files, but the limit (ulimit -n) allows 200: maxclients is 48`). It does not start if not even one client fits. `CONFIG SET maxclients` refuses a value the limit cannot hold, and says what would fit (`The operating system is not able to handle the specified number of clients, try with {n}`). `0` is refused, in the file and by `CONFIG SET`.

Enforced since 1.1.3, and in 1.2. In 1.1.0 to 1.1.2, `CONFIG SET` took it and `CONFIG GET` gave it back, but nothing checked it, and a configuration file that set it did not start. The limit on TLS clients is part of the fix for [GHSA-58x5-jq4h-h6rr](https://github.com/kividbio/kividb/security/advisories/GHSA-58x5-jq4h-h6rr): a client that opened TLS connections and sent nothing could hold up every other TLS client.

### `port`

**Default:** `6380` · **Since:** 1.1.0 · **Command line:** `--port <PORT>` · **Config file:** yes · **`CONFIG SET`:** yes

The TCP port clients connect to. KiviDB's default is 6380, not Redis's 6379, so that both can run on one machine.

`CONFIG SET port <n>` opens the new port and closes the old one before it replies; clients already connected stay connected. A port that cannot be had is refused with `Unable to listen on this port: {e}`, and nothing changes. Before 1.2, on the io_uring I/O model (the default on Linux) `CONFIG SET port` was refused for every port, `Address already in use`.

`0` turns the plaintext port off, for a server reached over TLS only, as in Redis. It needs [`tls-port`](#tls-port), as there is no Unix socket: a server started with `port 0` and no TLS port stops with `port 0 turns the plaintext port off, which leaves no port to reach this server on…`, and `CONFIG SET port 0` with no TLS port open is refused. `CONFIG SET port 0` closes only the port: plaintext clients already connected stay connected (`CLIENT KILL` them if they must go). With no plaintext port, `CONFIG GET port` and `tcp_port` in `INFO server` give `0`. A cluster node with `port 0` needs [`tls-cluster yes`](#tls-cluster), and is known to the cluster by its TLS port. `port 0` is new in 1.2.

### `protected-mode`

**Default:** `yes` · **Since:** 1.1.0 · **Command line:** `--protected-mode <PROTECTED_MODE>` · **Config file:** yes · **`CONFIG SET`:** yes

While on, the default, a server whose `default` user has no password (no [`requirepass`](#requirepass)) and that was given no [`bind`](#bind) answers only connections from the machine itself, 127.0.0.0/8 and `::1`, and refuses the rest with `DENIED KiviDB is running in protected mode`. Since 1.3.0 this covers IPv6 as well as IPv4. Set a password for the `default` user, set `bind`, or set `protected-mode no`, to accept clients from elsewhere.

### `tcp-backlog`

**Default:** `511` · **Since:** 1.1.0 · **Command line:** no · **Config file:** accepted, but has no effect · **`CONFIG SET`:** no: at startup only

In Redis, the length of the queue of connections not yet accepted. It has no effect in KiviDB; `CONFIG GET` always gives `511`.

### `tcp-keepalive`

**Default:** `300` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

Seconds between TCP keep-alive probes on a client connection, so a connection whose other end has gone away is found and closed. `300` by default; `0` turns them off. In effect since 1.3.0; before, it was accepted and did nothing.

### `timeout`

**Default:** `0` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

Seconds an idle client may stay connected before the server closes it. `0`, the default, never. It does not close a replica, a `MONITOR` client, a client blocked in `BLPOP` and the like, or a subscriber. In effect since 1.3.0; before, it was accepted and did nothing.

## TLS

### `tls-auth-clients`

**Default:** `yes` · **Since:** 1.1.0 · **Command line:** `--tls-auth-clients <TLS_AUTH_CLIENTS>` · **Config file:** yes · **`CONFIG SET`:** yes, in builds with TLS

Whether TLS clients must present a certificate signed by [`tls-ca-cert-file`](#tls-ca-cert-file): `yes`, the default, requires one; `optional` checks one if it is presented; `no` does not ask. It means nothing while `tls-ca-cert-file` is empty. `CONFIG SET` changes it for handshakes from then on.

### `tls-auth-clients-allowed-names`

**Default:** `""` · **Since:** 1.2.0 · **Command line:** `--tls-auth-clients-allowed-names <TLS_AUTH_CLIENTS_ALLOWED_NAMES>` · **Config file:** yes · **`CONFIG SET`:** yes, in builds with TLS

The names a client certificate must carry to be accepted, separated by spaces or commas. When it is set, a client that presents a certificate is accepted only if the certificate's subject CN, or one of its DNS names, matches one of them; otherwise its handshake fails, as with a certificate from another CA, and the log says `TLS: client certificate refused: its names ({names}) match none of tls-auth-clients-allowed-names`, at most every 10 seconds.

A name is exact, or starts with `*.`, where `*` stands for exactly one label, as in a certificate: `*.db1.nodes.example` takes `node-0.db1.nodes.example`, not `a.b.db1.nodes.example`, `db1.nodes.example` or `x.db2.nodes.example`. Case does not matter. It is checked wherever a certificate is asked for: clients and replicas on [`tls-port`](#tls-port) (with `tls-ca-cert-file` and `tls-auth-clients yes` or `optional`), and nodes on a [`tls-cluster`](#tls-cluster) bus. Empty, the default: any certificate the CA signed is accepted.

`CONFIG SET` changes it for connections from then on; `CONFIG GET` gives it back lower case, one space apart. Redis has no such setting: with one CA for many databases, it keeps the certificates of one from being taken by another. New in 1.2.

### `tls-ca-cert-file`

**Default:** `""` · **Since:** 1.1.0 · **Command line:** `--tls-ca-cert-file <TLS_CA_CERT_FILE>` · **Config file:** yes · **`CONFIG SET`:** yes, in builds with TLS

The CA certificate, in PEM, that clients' certificates are checked against. Empty, the default: clients are not asked for one. `CONFIG SET` loads it again, as for [`tls-cert-file`](#tls-cert-file).

### `tls-cert-file`

**Default:** `""` · **Since:** 1.1.0 · **Command line:** `--tls-cert-file <TLS_CERT_FILE>` · **Config file:** yes · **`CONFIG SET`:** yes, in builds with TLS

The server's certificate, in PEM. It must be an X.509 version 3 certificate: an older one is refused when it is loaded.

Since 1.2, `CONFIG SET` of this file, or of [`tls-key-file`](#tls-key-file), [`tls-ca-cert-file`](#tls-ca-cert-file), [`tls-auth-clients`](#tls-auth-clients), [`tls-client-cert-file`](#tls-client-cert-file) or [`tls-client-key-file`](#tls-client-key-file), reads the files again, also when the path is the same: a certificate renewed in place, by cert-manager or Let's Encrypt, is taken up without a restart. Every handshake from then on uses them, clients' and between the nodes of a cluster or a replica and its master; connections already open keep theirs. Several in one `CONFIG SET` are loaded together, so that a certificate and its key change as a pair. Files that cannot be loaded change nothing, and the reply is `Unable to update TLS configuration. Check server logs.`, with the reason in the log. While the TLS port is closed, a certificate and its key are loaded once both are set. In 1.1, `CONFIG SET` of these replied `OK` and changed nothing: renewed certificates took a restart.

### `tls-client-cert-file`

**Default:** `""` · **Since:** 1.1.0 · **Command line:** `--tls-client-cert-file <TLS_CLIENT_CERT_FILE>` · **Config file:** yes · **`CONFIG SET`:** yes, in builds with TLS

The certificate this node presents when it connects to another, as a replica or on the cluster bus. Empty, the default: [`tls-cert-file`](#tls-cert-file). `CONFIG SET` loads it again, as for `tls-cert-file`.

### `tls-client-key-file`

**Default:** `""` · **Since:** 1.1.0 · **Command line:** `--tls-client-key-file <TLS_CLIENT_KEY_FILE>` · **Config file:** yes · **`CONFIG SET`:** yes, in builds with TLS

The private key of [`tls-client-cert-file`](#tls-client-cert-file).

### `tls-cluster`

**Default:** `no` · **Since:** 1.1.0 · **Command line:** `--tls-cluster <TLS_CLUSTER>` · **Config file:** yes · **`CONFIG SET`:** no: at startup only

Nodes of a cluster talk to each other over TLS, on the bus and for replication, and the port each announces to clients is its [`tls-port`](#tls-port). Needs `tls-port`, the certificate and key, and the CA certificate. A node with [`port 0`](#port) needs it.

### `tls-key-file`

**Default:** `""` · **Since:** 1.1.0 · **Command line:** `--tls-key-file <TLS_KEY_FILE>` · **Config file:** yes · **`CONFIG SET`:** yes, in builds with TLS

The private key of [`tls-cert-file`](#tls-cert-file), in PEM. `CONFIG SET` loads it again, as for `tls-cert-file`.

### `tls-port`

**Default:** `0` · **Since:** 1.1.0 · **Command line:** `--tls-port <TLS_PORT>` · **Config file:** yes · **`CONFIG SET`:** yes, in builds with TLS

The port to accept TLS connections on; `0`, the default, accepts none. It is separate from [`port`](#port), which stays plain TCP unless it is `0`. Needs [`tls-cert-file`](#tls-cert-file) and [`tls-key-file`](#tls-key-file). Only in builds with TLS; a build without it does not start with a `tls-port`, rather than serve plaintext on it.

Since 1.2 it changes while the server runs, as in Redis: `CONFIG SET tls-port <port>` opens the TLS port, also on a server started without TLS, moves it, or closes it with `0`; `CONFIG GET tls-port` and `INFO` show the port open now. Opening or moving it loads `tls-cert-file` and `tls-key-file` first, so a server is given TLS in one command:

```
> CONFIG SET tls-cert-file /etc/kividb/server.crt tls-key-file /etc/kividb/server.key tls-port 6381
OK
```

or one setting after another. A port that cannot be had (`Unable to listen on this port`), files that cannot be loaded (`Unable to update TLS configuration. Check server logs.`), or a port with no certificate and key (`TLS needs tls-cert-file and tls-key-file: set them first`) are refused, and nothing changes. Closing the port closes only the port: TLS clients already connected stay connected. `tls-port 0` with no plaintext [`port`](#port) is refused. On a node with [`tls-cluster yes`](#tls-cluster), which announces this port to the cluster, it is fixed at startup. Before 1.2, `tls-port` was fixed at startup.

### `tls-replication`

**Default:** `no` · **Since:** 1.1.0 · **Command line:** `--tls-replication <TLS_REPLICATION>` · **Config file:** yes · **`CONFIG SET`:** yes, in builds with TLS

A replica connects to its master over TLS. In a cluster, [`tls-cluster`](#tls-cluster) implies it. It needs `tls-cert-file`, `tls-key-file` and `tls-ca-cert-file`.

Since 1.2, `CONFIG SET tls-replication yes|no` decides whether the replica's next connection to its master is TLS; the link that is up stays as it is. And a replica with `tls-replication yes`, or with no plaintext port, tells its master its TLS port as the one to reach it on, as Redis does, unless [`replica-announced-port`](#replica-announced-port) says otherwise. Before 1.2, it was fixed at startup, and a replica announced its plaintext port.

## Security

### `aclfile`

**Default:** (empty) · **Since:** 1.1.0 · **Command line:** `--aclfile <ACLFILE>` · **Config file:** yes · **`CONFIG SET`:** no: at startup only

A file of users, one `user name rules...` line each, as [`ACL SAVE`](../commands/acl-save.md) writes it. It is loaded at startup and by [`ACL LOAD`](../commands/acl-load.md). Empty, the default: users exist only until the server stops.

### `acllog-max-len`

**Default:** `128` · **Since:** 1.2.1 · **Command line:** `--acllog-max-len <ACLLOG_MAX_LEN>` · **Config file:** yes · **`CONFIG SET`:** yes

How many entries [`ACL LOG`](../commands/acl-log.md) keeps: the oldest goes when a new one comes. `0` keeps none. Lowering it drops the oldest entries at once. It is applied since 1.2.1; 1.2.0 accepted it and ignored it.

### `enable-debug-command`

**Default:** `no` · **Since:** 1.3.0 · **Command line:** `--enable-debug-command <ENABLE_DEBUG_COMMAND>` · **Config file:** yes · **`CONFIG SET`:** no: at startup only

Whether [`DEBUG`](../commands/debug.md) may be run: `no`, the default, refuses it; `local` allows it from a connection from the machine itself; `yes` allows it from any connection. `CONFIG SET` refuses it as immutable. A refused `DEBUG` answers that the option has to be set in the configuration file and the server restarted. On the command line it is `--enable-debug-command`.

### `requirepass`

**Default:** (empty) · **Since:** 1.1.0 · **Command line:** `--requirepass <REQUIREPASS>` · **Config file:** yes · **`CONFIG SET`:** yes

A password the `default` user needs for `AUTH` and `HELLO`. Setting it in the configuration file, or with `CONFIG SET`, and then `CONFIG REWRITE`, writes it back as it is now, including after a `CONFIG SET requirepass` at runtime. The configuration file may also define other users, one `user` line each, with the same rules as [`ACL SETUSER`](../commands/acl-setuser.md): `user reader on >secret ~cache:* +get`. `CONFIG REWRITE` writes the users it holds, with their password hashes, when no [`aclfile`](#aclfile) is set. Defining users both with `user` lines and with an `aclfile` stops the server at start with an error.

## Replication

### `lazyfree-lazy-expire`

**Default:** `yes` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

How a key the master expires is written to the append-only file and sent to replicas: as `UNLINK` with `yes`, the default, or as `DEL` with `no`. Either deletes the key; the setting only picks the command, for tools that read the stream. A master writes and sends one for every key it expires, whether a read, a write or the background task found it. `CONFIG SET` changes it, and so does a line in the configuration file. It takes only `yes` or `no`, as in Redis; another value is refused, and stops the server in the configuration file.

Since 1.1.3, and in 1.2. Before 1.1.3, nothing was written or sent for an expired key, and the setting did nothing; in 1.1.3, a line in the configuration file was accepted with a warning and changed nothing, and any value was taken. See [Keys and expiry](../guides/expiration.md#replicas-snapshots-and-the-append-only-file).

### `masterauth`

**Default:** (empty) · **Since:** 1.1.0 · **Command line:** `--masterauth <MASTERAUTH>` · **Config file:** yes · **`CONFIG SET`:** yes

The password a replica gives its master, when the master has one.

### `masteruser`

**Default:** (empty) · **Since:** 1.1.0 · **Command line:** `--masteruser <MASTERUSER>` · **Config file:** yes · **`CONFIG SET`:** yes

The user a replica logs in to its master as, with [`masterauth`](#masterauth). Empty, the default: `default`.

### `min-replicas-max-lag`

**Default:** `10` · **Since:** 1.1.0 · **Command line:** `--min-replicas-max-lag <MIN_REPLICAS_MAX_LAG>` · **Config file:** yes · **`CONFIG SET`:** yes

How recently, in seconds, a replica must have acknowledged to count for [`min-replicas-to-write`](#min-replicas-to-write).

### `min-replicas-to-write`

**Default:** `0` · **Since:** 1.1.0 · **Command line:** `--min-replicas-to-write <MIN_REPLICAS_TO_WRITE>` · **Config file:** yes · **`CONFIG SET`:** yes

A master refuses writes, with `NOREPLICAS`, while fewer than this many replicas have acknowledged within [`min-replicas-max-lag`](#min-replicas-max-lag) seconds. `0`, the default, never refuses. A replica counts once, by its newest link, and by the time of its last `REPLCONF ACK`, whatever offset the acknowledgement carries. A master cut off from its replicas then refuses writes that would be dropped when it rejoins them.

### `repl-backlog-size`

**Default:** `67108864` · **Since:** 1.1.0 · **Command line:** `--repl-backlog-size <REPL_BACKLOG_SIZE>` · **Config file:** yes · **`CONFIG SET`:** yes

The default became `67108864` in 1.2.0.

How many bytes of writes a master keeps for its replicas. A replica that reconnects having missed less than this catches up from it, with a partial resync; one that missed more copies the whole dataset again.

The default is 64 MB, a few seconds of heavy writing. Redis's default, and KiviDB's before 1.2, is 1 MB. A master keeps the backlog only from its first replica's sync (or its promotion) until [`repl-backlog-ttl`](#repl-backlog-ttl) after its last replica has gone. It counts in `used_memory` but not against [`maxmemory`](#maxmemory): what the backlog has allocated is left out of the count and reported as `mem_replication_backlog`, so deleting keys gives none of it back. Under heavier writes, or for replicas that are away longer, give it a few seconds of writes.

### `repl-backlog-ttl`

**Default:** `3600` · **Since:** 1.1.0 · **Command line:** `--repl-backlog-ttl <REPL_BACKLOG_TTL>` · **Config file:** yes · **`CONFIG SET`:** yes

Seconds a master with no replicas keeps the backlog before it frees it and takes a new replication ID: a replica that comes back later takes a full copy. `0` keeps it. A replica keeps its backlog for as long as it is a replica, and counts the time from when it becomes a master without replicas (since 1.3.1).

### `repl-diskless-load`

**Default:** `disabled` · **Since:** 1.1.0 · **Command line:** `--repl-diskless-load <REPL_DISKLESS_LOAD>` · **Config file:** yes · **`CONFIG SET`:** yes

What a replica does with its own dataset while it loads a copy of its master's:

- `disabled`, `flushdb` and `on-empty-db`: it deletes its dataset first, then loads, so it needs memory for one dataset;
- `swapdb`: it keeps serving its dataset until the copy is loaded, then swaps them, so it needs memory for two.

### `repl-ping-replica-period`

**Default:** `10` · **Since:** 1.1.0 · **Command line:** `--repl-ping-replica-period <REPL_PING_REPLICA_PERIOD>` · **Config file:** yes · **`CONFIG SET`:** yes

Seconds between the pings a master sends its replicas, so that a replica can tell a master with nothing to send from one that is gone.

### `repl-replica-max-backlog-bytes`

**Default:** `268435456` · **Since:** 1.1.0 · **Command line:** `--repl-replica-max-backlog-bytes <REPL_REPLICA_MAX_BACKLOG_BYTES>` · **Config file:** yes · **`CONFIG SET`:** yes

The most bytes a master queues for one replica that is not keeping up. Past it, the replica is disconnected, and copies the whole dataset when it reconnects, rather than the queue growing without bound. It is the hard limit of `client-output-buffer-limit replica`: [`client-output-buffer-limit`](#client-output-buffer-limit) sets the same value under another name. `0` is no limit, which lifts [`repl-replica-sync-max-backlog-bytes`](#repl-replica-sync-max-backlog-bytes) too. While a replica loads a full sync, the larger of the two applies. `CONFIG SET` changes it.

### `repl-replica-sync-max-backlog-bytes`

**Default:** `1073741824` · **Since:** 1.2.0 · **Command line:** `--repl-replica-sync-max-backlog-bytes <REPL_REPLICA_SYNC_MAX_BACKLOG_BYTES>` · **Config file:** yes · **`CONFIG SET`:** yes

The most bytes a master queues for a replica during its full sync: from the moment the dataset is cut until the replica has loaded it and caught up to a quarter of [`repl-replica-max-backlog-bytes`](#repl-replica-max-backlog-bytes). A replica reads nothing of the write stream while it loads, so every write made meanwhile waits in the queue. Under heavy writes, the normal limit was passed before the load ended, and the replica was disconnected and started the sync again, over and over. The larger of the two limits applies.

1 GiB by default; `CONFIG SET` changes it. This memory is not counted against [`maxmemory`](#maxmemory): lower it on a master close to its memory limit. New in 1.2.

### `repl-timeout`

**Default:** `60` · **Since:** 1.1.0 · **Command line:** `--repl-timeout <REPL_TIMEOUT>` · **Config file:** yes · **`CONFIG SET`:** yes

Seconds without a byte from its master before a replica takes the link to be down, and connects again. It is also the limit on each step of connecting. It is what notices a master that has been switched off or cut off by the network, which closes no connection.

Since 1.3.1 it also covers a replica receiving a full sync: the master writes the payload in writes of at most 4 MB and notes each time the replica takes part of it, and a replica that takes no part of it for this long is disconnected, with a line in the log. A replica that takes the payload slowly but steadily is kept, however long the whole transfer lasts; one that closes its connection during the transfer is disconnected at once. And a replica of a Redis or Valkey master takes the empty line the master sends every second while it makes its snapshot as a sign of life that starts the count again, so a full sync from Redis waits for as long as the snapshot takes.

It works the other way too, as in Redis: a master disconnects a replica that is online and has sent no acknowledgement (`REPLCONF ACK`) for this many seconds, and logs `Replication: disconnecting timedout replica <ip>:<port>: no REPLCONF ACK for {n} s (repl-timeout)`. That is since 1.1.3, and in 1.2; before, such a replica stayed listed as `state=online` until the master restarted. See [Replication](../guides/replication.md#a-replica-that-falls-behind).

### `replica-announce-ip`

**Default:** `(empty)` · **Since:** 1.3.1 · **Command line:** `--replica-announce-ip <REPLICA_ANNOUNCE_IP>` · **Config file:** yes · **`CONFIG SET`:** yes

The address a replica tells its master it can be reached on, in `REPLCONF ip-address`. The master lists the replica by it in `INFO replication` and `ROLE`, which is where Redis Sentinel learns it: set it, with [`replica-announced-port`](#replica-announced-port), on a replica behind NAT or port mapping. Empty, the default: the master lists the address the replica connects from. `slave-announce-ip` is the same setting. `CONFIG SET` takes effect when the replica next connects; the link that is up stays as it is, and an empty value unsets it. The master refuses an address of 256 bytes or more, and one with a comma or a control character in it; the replica then replicates all the same, listed by the address it connects from. In effect since 1.3.1; before, it was accepted and did nothing, and an address already in a configuration file takes effect with that version. See [Sentinel](../guides/sentinel.md#addresses).

### `replica-announced`

**Default:** `yes` · **Since:** 1.2.1 · **Command line:** `--replica-announced <REPLICA_ANNOUNCED>` · **Config file:** yes · **`CONFIG SET`:** yes

Whether Redis Sentinel lists this replica in `SENTINEL REPLICAS`: `yes`, the default, or `no`. `INFO replication` reports it as `replica_announced`. Before 1.2.1, `INFO` did not report it.

### `replica-announced-port`

**Default:** `0` · **Since:** 1.1.0 · **Command line:** `--replica-announced-port <REPLICA_ANNOUNCED_PORT>` · **Config file:** yes · **`CONFIG SET`:** no: not a `CONFIG` setting

The port a replica tells its master it can be reached on, for `ROLE` and `INFO replication`. `0`, the default: the replica's own [`port`](#port).

### `replica-full-sync-guard`

**Default:** `empty` · **Since:** 1.1.0 · **Command line:** `--replica-full-sync-guard <REPLICA_FULL_SYNC_GUARD>` · **Config file:** yes · **`CONFIG SET`:** yes

What a replica does when copying its master's dataset would replace its own with a smaller one:

- `off`: it always copies, as Redis does;
- `empty`, the default: it refuses a master with no keys while it has some;
- `shrink`: it also refuses a master with fewer than [`replica-full-sync-guard-ratio`](#replica-full-sync-guard-ratio) percent of its keys.

A refused copy keeps the replica's dataset and is tried again. It guards against a master that restarted empty wiping its replicas. `CONFIG SET replica-full-sync-guard off` lets the copy through.

### `replica-full-sync-guard-ratio`

**Default:** `50` · **Since:** 1.1.0 · **Command line:** `--replica-full-sync-guard-ratio <REPLICA_FULL_SYNC_GUARD_RATIO>` · **Config file:** yes · **`CONFIG SET`:** yes

The percentage for `replica-full-sync-guard shrink`.

Since 1.1.3, and in 1.2, it is also used whatever `replica-full-sync-guard` says, in one case: a replica does not drop its dataset for the master it followed until a moment ago (within [`repl-timeout`](#repl-timeout)) when that master comes back under a replication ID that does not continue its stream, and holds fewer than this percentage of the replica's keys. In a cluster the replica takes over from it instead; see [Cluster](../guides/cluster.md#a-master-back-without-its-data).

### `replica-ignore-maxmemory`

**Default:** `yes` · **Since:** 1.3.1 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

Accepted and reported, as in Redis, and it changes nothing: a replica leaves eviction to its master, whose deletes it applies, whatever this and [`maxmemory`](#maxmemory) say. Promoted, it evicts at its next command like any master. `slave-ignore-maxmemory` is the same setting. It takes `yes` or `no`. Listed by `CONFIG GET` since 1.3.1.

### `replica-priority`

**Default:** `100` · **Since:** 1.2.1 · **Command line:** `--replica-priority <REPLICA_PRIORITY>` · **Config file:** yes · **`CONFIG SET`:** yes

Where this replica stands when Redis Sentinel picks one to promote: a lower number goes first, and `0` is never promoted. `INFO replication` reports it as `slave_priority`, which is what Sentinel reads, and [`CONFIG REWRITE`](../commands/config-rewrite.md) keeps it. KiviDB's own failover, in a cluster, does not use it. Before 1.2.1, the setting was taken but `INFO replication` always said `slave_priority:100`, so Sentinel could promote a replica set to `0`.

### `replica-serve-stale-data`

**Default:** `yes` · **Since:** 1.3.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

What a replica does while its link to its master is not up. `yes`, the default: it answers from the data it holds. `no`: it answers `-MASTERDOWN Link with MASTER is down and replica-serve-stale-data is set to 'no'.` to every command but the ones Redis answers then (`INFO`, `REPLICAOF`, `AUTH`, `HELLO`, `CONFIG`, `CLIENT`, `COMMAND`, `ACL`, `ECHO`, `TIME`, `ROLE`, `SELECT`, `SLOWLOG`, `LATENCY`, `SHUTDOWN`, `MULTI`, `WATCH`, the pub/sub commands and the others Redis flags the same way). `PING`, `DBSIZE`, `WAIT` and the scripting commands are refused. A write is answered `-READONLY` first. Inside `MULTI` a command is refused as it is queued, and an `EXEC` whose queue holds one is refused whole. `CONFIG SET` changes it at once. [`kividb --ping`](../guides/containers.md#health-checks) takes a `-MASTERDOWN` for a server that is up, so a health check does not restart a replica while its master is away. New in 1.3.0: the setting was accepted and did nothing before.

### `replicaof`

**Default:** (empty) · **Since:** 1.1.0 · **Command line:** `--replicaof <HOST> <PORT>` · **Config file:** yes · **`CONFIG SET`:** no: use `REPLICAOF`

Makes the server a replica of the master at `host port` when it starts. [`REPLICAOF`](../commands/replicaof.md) does the same while it runs.

### `shutdown-timeout`

**Default:** `10` · **Since:** 1.2.0 · **Command line:** `--shutdown-timeout <SHUTDOWN_TIMEOUT>` · **Config file:** yes · **`CONFIG SET`:** yes

Seconds a master that is shutting down (`SHUTDOWN`, `SIGTERM`) waits for its replicas to have every write it acknowledged, before it saves and exits, as in Redis. Clients are paused while it waits. A replica that has every write carries on after the restart with a partial resync, instead of being sent the whole dataset again. The default is 10; in our tests the wait took tens of milliseconds. `0` does not wait, and neither does `SHUTDOWN NOW`. `SHUTDOWN NOSAVE` waits as well, for at most this long, as in Redis. A replica counts for the wait by the offset it has acknowledged itself, which, with the append-only file on, means the offset its own file holds: see [Replication](../guides/replication.md#how-safe-a-write-is).

### `slave-announce-ip`

**Default:** `(empty)` · **Since:** 1.3.1 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The older name of [`replica-announce-ip`](#replica-announce-ip).

### `slave-priority`

**Default:** `100` · **Since:** 1.2.1 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

Another name for [`replica-priority`](#replica-priority): setting either sets both.

### `slave-serve-stale-data`

**Default:** `yes` · **Since:** 1.3.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

Another name for [`replica-serve-stale-data`](#replica-serve-stale-data): setting either sets both.

### `slaveof`

**Default:** (empty) · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** no: use `REPLICAOF`

Another name for [`replicaof`](#replicaof).

## Cluster

### `cluster-announce-bus-port`

**Default:** `0` · **Since:** 1.1.0 · **Command line:** `--cluster-announce-bus-port <CLUSTER_ANNOUNCE_BUS_PORT>` · **Config file:** yes · **`CONFIG SET`:** yes

The bus port this node announces. `0`, the default: the bus port in use, [`cluster-port`](#cluster-port), or the client port + 10000. `CONFIG SET` changes it.

### `cluster-announce-client-ipv4`

**Default:** (empty) · **Since:** 1.3.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The IPv4 address a client that connected over IPv4 is told to reach this node at, in `MOVED` and `ASK` redirects, [`CLUSTER SLOTS`](../commands/cluster-slots.md), [`CLUSTER SHARDS`](../commands/cluster-shards.md) (`ip` and `endpoint`), [`CLUSTER NODES`](../commands/cluster-nodes.md) and [`CLUSTER REPLICAS`](../commands/cluster-replicas.md), where that is not the address the nodes use between themselves, as with a NAT or a load balancer. Empty, the default: the node's own address. The bus keeps [`cluster-announce-ip`](#cluster-announce-ip). `CONFIG SET` changes it (an empty value unsets it); a value that is not an IPv4 address is refused with `Invalid IPv4 address`, at startup too. The other nodes learn it from this node's next heartbeats, and it is not kept in `nodes.conf`. A node of 1.2 ignores it. As in Valkey 8. New in 1.3.0.

### `cluster-announce-client-ipv6`

**Default:** (empty) · **Since:** 1.3.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The same as [`cluster-announce-client-ipv4`](#cluster-announce-client-ipv4) for a client that connected over IPv6: it is told the node's `-ipv6` address, any other client its `-ipv4` one, and the node's own address when the one for its family is unset. A value that is not an IPv6 address is refused with `Invalid IPv6 address`. New in 1.3.0.

### `cluster-announce-client-port`

**Default:** `0` · **Since:** 1.2.0 · **Command line:** `--cluster-announce-client-port <CLUSTER_ANNOUNCE_CLIENT_PORT>` · **Config file:** yes · **`CONFIG SET`:** yes

The port clients are told to reach this node on, in `MOVED`, `ASK`, `CLUSTER SLOTS`, `SHARDS`, `NODES` and `REPLICAS`, where it is not the port the nodes use between themselves: a Kubernetes NodePort, or a load balancer that maps ports. `0`, the default: the client port.

### `cluster-announce-hostname`

**Default:** (empty) · **Since:** 1.1.0 · **Command line:** `--cluster-announce-hostname <CLUSTER_ANNOUNCE_HOSTNAME>` · **Config file:** yes · **`CONFIG SET`:** yes

A hostname this node announces: letters, digits, `-` and `.`. It is shown in `CLUSTER NODES`, `SLOTS` and `SHARDS`, and given to clients instead of the address when [`cluster-preferred-endpoint-type`](#cluster-preferred-endpoint-type) is `hostname`.

### `cluster-announce-ip`

**Default:** (empty) · **Since:** 1.1.0 · **Command line:** `--cluster-announce-ip <CLUSTER_ANNOUNCE_IP>` · **Config file:** yes · **`CONFIG SET`:** yes

The address this node tells the others, and clients, to reach it on, for NAT, containers and Kubernetes. Empty, the default: the address the others see it connect from. `CONFIG SET` changes it, as it does [`cluster-announce-port`](#cluster-announce-port), [`cluster-announce-bus-port`](#cluster-announce-bus-port) and [`cluster-require-full-coverage`](#cluster-require-full-coverage): the node's own address follows, is saved in `nodes.conf`, and the other nodes take it from the next heartbeat. Before 1.3.0 these were refused at run time, so a harness that learns a node's address only once it runs could not set it.

### `cluster-announce-port`

**Default:** `0` · **Since:** 1.1.0 · **Command line:** `--cluster-announce-port <CLUSTER_ANNOUNCE_PORT>` · **Config file:** yes · **`CONFIG SET`:** yes

The client port this node announces. `0`, the default: [`port`](#port). `CONFIG SET` changes it.

### `cluster-bus-port-protected-mode`

**Default:** `no` · **Since:** 1.1.0 · **Command line:** `--cluster-bus-port-protected-mode <CLUSTER_BUS_PORT_PROTECTED_MODE>` · **Config file:** yes · **`CONFIG SET`:** no: at startup only

With `yes`, a node does not start without a [`cluster-bus-secret`](#cluster-bus-secret). With `no`, the default, it starts and logs a warning.

### `cluster-bus-secret`

**Default:** (empty) · **Since:** 1.1.0 · **Command line:** `--cluster-bus-secret <CLUSTER_BUS_SECRET>` · **Config file:** yes · **`CONFIG SET`:** no: at startup only

A secret all the nodes of a cluster share. A node connecting to another's bus must prove it knows it, by answering a challenge, before anything it sends is read; the secret itself is not sent. Empty, the default: the bus accepts anything that reaches it. Set it on every node, or on none.

### `cluster-config-file`

**Default:** `nodes.conf` · **Since:** 1.1.0 · **Command line:** `--cluster-config-file <CLUSTER_CONFIG_FILE>` · **Config file:** yes · **`CONFIG SET`:** no: at startup only

The file where a node keeps its ID, the other nodes, their shard ids, which slots each owns and the epochs. The node writes it itself, synced, in place of the old one, so that a crash leaves the old file or the new one. Two more files sit beside it with the same name and a suffix: `.came-at`, the epoch at which each slot came to its owner, which masters use when they vote, and `.not-held`, the slots a replica claims but does not hold; a `.handovers` file lists slot handovers under way. A `nodes.conf` that is cut short or empty stops the node at startup. See [Persistence](../guides/persistence.md#the-clusters-nodesconf) and [Cluster](../guides/cluster.md#what-a-node-keeps-on-disk).

### `cluster-enabled`

**Default:** `no` · **Since:** 1.1.0 · **Command line:** `--cluster-enabled <CLUSTER_ENABLED>` · **Config file:** yes · **`CONFIG SET`:** no: at startup only

Runs the server as a node of a cluster: see [`CLUSTER`](../commands/cluster.md).

### `cluster-node-timeout`

**Default:** `15000` · **Since:** 1.1.0 · **Command line:** `--cluster-node-timeout <CLUSTER_NODE_TIMEOUT>` · **Config file:** yes · **`CONFIG SET`:** no: at startup only

Milliseconds without an answer from another node before this node suspects it has failed. When a majority of masters suspect a master, it is taken to have failed, and a replica replaces it. Less detects failures sooner, and suspects nodes that are only slow more often. It is read at startup only: `CONFIG SET` refuses it and says so.

### `cluster-port`

**Default:** `0` · **Since:** 1.3.0 · **Command line:** `--cluster-port <CLUSTER_PORT>` · **Config file:** yes · **`CONFIG SET`:** no: at startup only

The port the cluster bus listens on. `0`, the default: the client port plus 10000. The command line takes `--cluster-port`. `CONFIG GET` shows the port in use, `CONFIG REWRITE` writes it, and `CONFIG SET` refuses it. Before 1.3.0 a configuration file with it was refused, and the bus always listened on the client port plus 10000. Another node reaches the bus at the port this node announces: see [`cluster-announce-bus-port`](#cluster-announce-bus-port).

### `cluster-preferred-endpoint-type`

**Default:** `ip` · **Since:** 1.1.0 · **Command line:** `--cluster-preferred-endpoint-type <CLUSTER_PREFERRED_ENDPOINT_TYPE>` · **Config file:** yes · **`CONFIG SET`:** yes

What clients are told to connect to, in `MOVED`, `ASK` and the topology replies: `ip`, the default, `hostname`, or `unknown-endpoint`, which tells them to use the address they already have.

### `cluster-replica-validity-factor`

**Default:** `10` · **Since:** 1.2.0 · **Command line:** `--cluster-replica-validity-factor <CLUSTER_REPLICA_VALIDITY_FACTOR>` · **Config file:** yes · **`CONFIG SET`:** yes

A replica whose link to its master has been down for longer than this many [`cluster-node-timeout`](#cluster-node-timeout)s, plus [`repl-ping-replica-period`](#repl-ping-replica-period), does not stand for election when the master fails: its data may be too old. `0`: it always stands.

Since 1.2, as in Redis, the time counts from when the replica was last in step with its master, so a replica restarted while its master is down does not take over. A replica in the middle of a full sync never stands, whatever this is set to.

### `cluster-require-full-coverage`

**Default:** `yes` · **Since:** 1.1.0 · **Command line:** `--cluster-require-full-coverage <CLUSTER_REQUIRE_FULL_COVERAGE>` · **Config file:** yes · **`CONFIG SET`:** yes

While `yes`, the default, a node refuses keyed commands, with `CLUSTERDOWN`, while any slot has no owner or its owner has failed. With `no`, it serves the slots that are covered. `CONFIG SET` changes it.

### `cluster-slot-migration-handoff-max-lag-bytes`

**Default:** `1048576` · **Since:** 1.1.0 · **Command line:** `--cluster-slot-migration-handoff-max-lag-bytes <CLUSTER_SLOT_MIGRATION_HANDOFF_MAX_LAG_BYTES>` · **Config file:** yes · **`CONFIG SET`:** yes

For [`CLUSTER MIGRATION`](../commands/cluster-migration.md): once the source has less than this many bytes of writes left to send, it pauses writes and hands the slots over. `1048576` by default.

### `cluster-slot-migration-write-pause-timeout`

**Default:** `10000` · **Since:** 1.1.0 · **Command line:** `--cluster-slot-migration-write-pause-timeout <CLUSTER_SLOT_MIGRATION_WRITE_PAUSE_TIMEOUT>` · **Config file:** yes · **`CONFIG SET`:** yes

For [`CLUSTER MIGRATION`](../commands/cluster-migration.md): the longest, in milliseconds, the source pauses writes for the handoff: `10000` by default. Past it, the attempt is given up, and tried again. The destination waits for what the import brought to be in its append-only file and acknowledged by its replicas for half of this (at least 100 ms, at most 2 s) before it takes the slots; if the wait runs out, the takeover is refused, the source keeps the slots, and the destination tries again after 1 s, then 2, 4, 8, 16 and 30 s. `CLUSTER MIGRATION STATUS` says why in `takeover_refused`.

## Memory and eviction

### `active-defrag-cycle-max`

**Default:** `10` · **Since:** 1.2.0 · **Command line:** `--active-defrag-cycle-max <ACTIVE_DEFRAG_CYCLE_MAX>` · **Config file:** yes · **`CONFIG SET`:** yes

The most of one CPU core [active defrag](#activedefrag) uses, as a percentage: `10` by default. It rests between batches to keep to it. The pass that starts right after a delete on a quiet server runs without rests until a command arrives.

### `active-defrag-full-slab-free-percent`

**Default:** `12` · **Since:** 1.3.0 · **Command line:** `--active-defrag-full-slab-free-percent <ACTIVE_DEFRAG_FULL_SLAB_FREE_PERCENT>` · **Config file:** yes · **`CONFIG SET`:** yes

The share of a full slab's blocks that must be free before [active defrag](#activedefrag) empties it, as a percentage: `12` by default. A slab is full when it holds no room for new blocks, and the free blocks left in it are what a light round of deletes and rewrites, or the writes whose old values a snapshot held, leave behind. Active defrag takes the sparsest ones first and moves their values into the room of the other slabs of the same size, so that the slab empties and its memory goes back to the system. `0` or `100` leaves full slabs alone. `INFO memory` shows the free blocks of the full slabs as `value_slab_full_free_bytes`. New in 1.3.0; see [Memory](../guides/memory.md#what-deleting-gives-back).

### `active-defrag-ignore-bytes`

**Default:** `67108864` · **Since:** 1.2.0 · **Command line:** `--active-defrag-ignore-bytes <ACTIVE_DEFRAG_IGNORE_BYTES>` · **Config file:** yes · **`CONFIG SET`:** yes

The waste in the slabs, in bytes, under which this trigger of [active defrag](#activedefrag) does not start: `64mb` by default.

### `active-defrag-slab-waste-bytes`

**Default:** `16777216` · **Since:** 1.3.0 · **Command line:** `--active-defrag-slab-waste-bytes <ACTIVE_DEFRAG_SLAB_WASTE_BYTES>` · **Config file:** yes · **`CONFIG SET`:** yes

The free room inside the slabs, in bytes, under which the slab-waste trigger of [active defrag](#activedefrag) does not start a pass: `16mb` by default. Both this and [`active-defrag-slab-waste-percent`](#active-defrag-slab-waste-percent) must be passed. A value with a unit (`32mb`) is taken. New in 1.3.0.

### `active-defrag-slab-waste-percent`

**Default:** `10` · **Since:** 1.3.0 · **Command line:** `--active-defrag-slab-waste-percent <ACTIVE_DEFRAG_SLAB_WASTE_PERCENT>` · **Config file:** yes · **`CONFIG SET`:** yes

A second way for [active defrag](#activedefrag) to start: when the free blocks inside the slabs are more than this percentage of the blocks, and more than [`active-defrag-slab-waste-bytes`](#active-defrag-slab-waste-bytes). `10` by default; `0` turns this trigger off, leaving the one set by [`active-defrag-threshold-lower`](#active-defrag-threshold-lower) and [`active-defrag-ignore-bytes`](#active-defrag-ignore-bytes). The trigger waits while a snapshot, an append-only-file rewrite or a backup is being written, since the values a snapshot holds cannot move. After a pass that got little back it stays off for 10 seconds, then twice as long each time in a row, up to a minute. New in 1.3.0.

### `active-defrag-threshold-lower`

**Default:** `20` · **Since:** 1.2.0 · **Command line:** `--active-defrag-threshold-lower <ACTIVE_DEFRAG_THRESHOLD_LOWER>` · **Config file:** yes · **`CONFIG SET`:** yes

The waste in the slabs, as a percentage of what they hold, over which [active defrag](#activedefrag) starts. `20` by default. It also needs [`active-defrag-ignore-bytes`](#active-defrag-ignore-bytes) to be passed.

### `activedefrag`

**Default:** `yes` · **Since:** 1.1.0 · **Command line:** `--activedefrag <ACTIVEDEFRAG>` · **Config file:** yes · **`CONFIG SET`:** yes

The default became `yes` in 1.2.0.

Active defrag: values are moved, from a thread of its own and a few at a time, off the memory slabs that deletes have left sparse, so that those slabs empty and their memory goes back to the system. Nothing is freed later than before, and a value that a command or a snapshot is using is left where it is. A pass starts when either of two triggers is met, and stops when the waste is under half of both:

- the slabs hold more than [`active-defrag-threshold-lower`](#active-defrag-threshold-lower) percent more than the values in them, and that is more than [`active-defrag-ignore-bytes`](#active-defrag-ignore-bytes);
- the free blocks inside the slabs are more than [`active-defrag-slab-waste-percent`](#active-defrag-slab-waste-percent) of them and more than [`active-defrag-slab-waste-bytes`](#active-defrag-slab-waste-bytes). A pass of this kind also empties full slabs that are [`active-defrag-full-slab-free-percent`](#active-defrag-full-slab-free-percent) free.

It uses at most [`active-defrag-cycle-max`](#active-defrag-cycle-max) of one core, resting after every 100 microseconds of work. No pass starts until the slabs have changed by less than a 32nd each second for 5 seconds, so that a large delete and its refill are left to the writes; after a delete that the writes have not filled again, a pass starts as soon as the server is quiet. `INFO memory` reports `active_defrag_running`, `active_defrag_hits` (values moved), `active_defrag_misses` (values left where they were), `active_defrag_passes`, `active_defrag_slabs_emptied` and `active_defrag_last_pass_ms`; `CONFIG RESETSTAT` resets the counts.

It is on by default because it costs nothing measurable: during a pass `GET` and `SET` p99 stay at 0.49 ms, as before it. In the 1.3.0 benchmark, 1,000,000 keys of 1 KB with 10 % deleted and rewritten in each of three rounds sit at 1.03 times what they were after loading 60 seconds later (1.2.2: 1.15 times); 5 million keys of 100 bytes with a random half deleted give back their memory in about 12 seconds. Active defrag does not move the members of large sets, hashes and sorted sets, whose slabs go back to the system as soon as their last member is removed.

### `activerehashing`

**Default:** `yes` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

In Redis, rehashes the main hash table a little at a time in the background. KiviDB's tables are resized as they grow and shrink; `CONFIG GET` gives back what was set.

### `allocator-give-back`

**Default:** `yes` · **Since:** 1.3.0 · **Command line:** `--allocator-give-back <ALLOCATOR_GIVE_BACK>` · **Config file:** yes · **`CONFIG SET`:** yes

Whether the server gives free memory back to the system once it is idle. `yes`, the default. On the default build (glibc), a thread trims the allocator when the server has served few commands for a moment and what is allocated has fallen a good deal, or RSS has drifted far above `used_memory`. On the builds with Lua (mimalloc), each worker thread hands its heap's free pages back once, after a busy period, when the rate of commands and new connections has fallen and stayed low and RSS is far enough above what is allocated. Nothing is added to the path of a command. [`MEMORY PURGE`](../commands/memory-purge.md) does it at once, whatever this says. `INFO memory` counts the trims in `allocator_trims`. `CONFIG SET` changes it. See [Memory](../guides/memory.md#what-deleting-gives-back). New in 1.3.0 as a setting; the trimming itself is older.

### `disable-thp`

**Default:** `yes` · **Since:** 1.3.0 · **Command line:** `--disable-thp <DISABLE_THP>` · **Config file:** yes · **`CONFIG SET`:** no: at startup only

Transparent huge pages off for the process, but for the blocks of vector indexes, which ask for them. `yes`, the default. A huge page is 2 MiB and resident whole once one byte of it is touched, however little is in use, and a host whose `transparent_hugepage/enabled` is `always` backs every mapping so. On Linux 6.18 and later the server sets `PR_SET_THP_DISABLE` with `PR_THP_DISABLE_EXCEPT_ADVISED`. On an older kernel it sets nothing where the host gives huge pages only to memory that asks (`madvise` or `never`), and turns them off for the whole process, vector index blocks included, where the host gives them unasked (`always`) or its settings cannot be read. The server logs at startup which of these it took. `no` leaves the host's setting in effect. `CONFIG GET` shows it; `CONFIG SET` refuses it. See [Memory](../guides/memory.md#resident-memory). New in 1.3.0.

### `key-access-tracking`

**Default:** `no` · **Since:** 1.1.1 · **Command line:** `--key-access-tracking <KEY_ACCESS_TRACKING>` · **Config file:** yes · **`CONFIG SET`:** yes

Records every key's use whatever the eviction policy, so that [`OBJECT IDLETIME`](../commands/object-idletime.md) and [`OBJECT FREQ`](../commands/object-freq.md) answer under `noeviction` too, as in Redis. `no`, the default: use is recorded only under an LRU, LFU or LRM policy. `yes` costs about 2 % of a pipelined `GET` (1.8 to 3.3 % more instructions on a pipelined `GET` or `SET`, under 1 % without pipelining) and no memory. `CONFIG SET` changes it.

### `lazyfree-lazy-eviction`

**Default:** `no` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

In Redis, frees evicted keys in the background. It has no effect in KiviDB; `CONFIG GET` gives back what was set. It takes only `yes` or `no`, as in Redis; before 1.2, any value.

### `lazyfree-lazy-user-del`

**Default:** `no` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The default became `no` in 1.2.0.

In Redis, makes `DEL` free a key's memory in the background, as `UNLINK` does. KiviDB's `DEL` frees it before replying; `CONFIG GET` gives `no`, which says so, and gives back what was set. It takes only `yes` or `no`, as in Redis. Before 1.2, it gave `yes`, and took any value.

### `lfu-decay-time`

**Default:** `1` · **Since:** 1.1.0 · **Command line:** `--lfu-decay-time <LFU_DECAY_TIME>` · **Config file:** yes · **`CONFIG SET`:** yes

For the LFU policies: minutes for a key's use count to fall by one when it is not used. `0`: it never falls.

### `lfu-log-factor`

**Default:** `10` · **Since:** 1.1.0 · **Command line:** `--lfu-log-factor <LFU_LOG_FACTOR>` · **Config file:** yes · **`CONFIG SET`:** yes

For the LFU policies: how slowly a key's use count grows. Higher tells apart keys that are used more.

### `maxmemory`

**Default:** `0` · **Since:** 1.1.0 · **Command line:** `--maxmemory <MAXMEMORY>` · **Config file:** yes · **`CONFIG SET`:** yes

The most memory the server may use: bytes, or with a unit, `512mb` or `3gb`. `0`, the default, is no limit. What happens at the limit is [`maxmemory-policy`](#maxmemory-policy).

It is compared with `used_memory` in `INFO memory`, less `mem_not_counted_for_evict`, which is what the server has allocated and leaves out of the count: the replication backlog (bounded by [`repl-backlog-size`](#repl-backlog-size)), the writes queued for the append-only file (`mem_aof_buffer`), and the buffers writes are copied into for replicas, up to a cap of an eighth of `maxmemory` (64 MB at least, half of `maxmemory` under 128 MB). Past the cap the rest is counted, and a write that finds memory over the limit is refused with `OOM` rather than keys evicted, until the append-only file or the replicas catch up; the refusal is logged with what is in flight, and counted in `oom_refused_queues_behind`. Everything else counts: keys and values, client buffers, search indexes and Lua. A value in KiviDB's own slabs counts at the size of its block, which is at most 2.5 % over a value of 2 KiB to 26 KB. A server that uses `maxmemory` can hold that plus the backlog, the queues up to their cap and what a snapshot being written holds: give a container room. Before 1.3.0 the backlog and the writes queued for the append-only file were counted.

A script or a `MULTI`/`EXEC` looks at memory once, when it starts, as in Redis: room is made before it runs, and nothing is evicted while it runs. A replica ignores `maxmemory` and evicts nothing, as Redis's replicas do: it applies its master's deletes, and its own limit and policy apply once it is promoted. See [Memory](../guides/memory.md).

### `maxmemory-policy`

**Default:** `noeviction` · **Since:** 1.1.0 · **Command line:** `--maxmemory-policy <MAXMEMORY_POLICY>` · **Config file:** yes · **`CONFIG SET`:** yes

What a write does when [`maxmemory`](#maxmemory) is reached:

- `noeviction`, the default: it is refused with `OOM`;
- `allkeys-lru`, `allkeys-lfu`, `allkeys-lrm`, `allkeys-random`: keys are deleted to make room, the least recently used, the least frequently used, the least recently modified, or any;
- `volatile-lru`, `volatile-lfu`, `volatile-lrm`, `volatile-random`: the same, among keys with a time to live;
- `volatile-ttl`: the key with a time to live nearest to expiring.

### `maxmemory-samples`

**Default:** `5` · **Since:** 1.1.0 · **Command line:** `--maxmemory-samples <MAXMEMORY_SAMPLES>` · **Config file:** yes · **`CONFIG SET`:** yes

How many keys are looked at to choose each one to delete. Each is picked at random, every key as likely as any other, and the four the policy wanted least after the one it deleted are looked at again at the next eviction. More is nearer to exact, and slower. Before 1.2, the keys looked at were a run from one random place, and some keys came up far more often than others: under `allkeys-lfu`, keys read again and again were evicted that Redis keeps.

## Diagnostics

### `latency-monitor-threshold`

**Default:** `0` · **Since:** 1.2.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

Milliseconds a command must take for the latency monitor to record it, as a `command` or `fast-command` event, in [`LATENCY LATEST`](../commands/latency-latest.md) and [`LATENCY HISTORY`](../commands/latency-history.md). `0`, the default, records none. Before 1.2, these events were recorded by [`slowlog-log-slower-than`](#slowlog-log-slower-than), and this setting did nothing.

### `latency-tracking`

**Default:** `yes` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

Whether the server keeps each command's run times for `INFO latencystats`: `yes`, the default, or `no`, with which `INFO latencystats` is empty. It takes only `yes` or `no`, as in Redis. `CONFIG SET` changes it, and so does a line in the configuration file. Before 1.2, `INFO latencystats` was always empty, and the setting took any value. See [Monitoring](../guides/monitoring.md).

### `latency-tracking-info-percentiles`

**Default:** `50 99 99.9` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The percentiles `INFO latencystats` gives for each command, as numbers separated by spaces: `50 99 99.9` by default. Each is a bucket of the command's run-time histogram, so a power of two microseconds. `CONFIG SET` changes it, and so does a line in the configuration file. Before 1.2, `INFO latencystats` was always empty.

### `log-format`

**Default:** `text` · **Since:** 1.1.0 · **Command line:** `--log-format <LOG_FORMAT>` · **Config file:** yes · **`CONFIG SET`:** no: at startup only

`text`, the default, or `json`: an object a line, for log pipelines.

### `logfile`

**Default:** (empty) · **Since:** 1.1.0 · **Command line:** `--logfile <LOGFILE>` · **Config file:** yes · **`CONFIG SET`:** no: at startup only

A file to append the log to. Empty, the default: standard error.

### `loglevel`

**Default:** `info` · **Since:** 1.1.0 · **Command line:** `--loglevel <LOGLEVEL>` · **Config file:** yes · **`CONFIG SET`:** yes

How much the server logs: `debug`, `verbose`, `notice` (or `info`, the default), `warning`, or `nothing`.

### `notify-keyspace-events`

**Default:** (empty) · **Since:** 1.1.0 · **Command line:** `--notify-keyspace-events <NOTIFY_KEYSPACE_EVENTS>` · **Config file:** yes · **`CONFIG SET`:** yes

Which [keyspace notifications](../guides/pub-sub.md#keyspace-notifications) are published: letters, as in Redis: `K` and `E` for the two channels, and `g`, `$`, `l`, `s`, `h`, `z`, `x`, `e`, `t`, `m`, `n`, `d` for kinds of event, `A` for all of them but `m` and `n`. Empty, the default: none. `d` is the JSON, time series and vector set commands' own events (`json.set`, `ts.add`, `vadd`, …), and `m` a read that does not find its key (`keymiss`). A character that is not a flag is refused, by `CONFIG SET` and in the configuration file: `Invalid event class character. Use 'Ag$lshzxeKEtmdn'.` Before 1.2, it was dropped (`KEAQ!` was taken as `AKE`), `d` did not exist, and `m` sent nothing.

### `slowlog-entry-max-argc`

**Default:** `32` · **Since:** 1.1.0 · **Command line:** `--slowlog-entry-max-argc <SLOWLOG_ENTRY_MAX_ARGC>` · **Config file:** yes · **`CONFIG SET`:** yes

How many of a command's arguments a slow-log entry keeps.

### `slowlog-entry-max-string-len`

**Default:** `128` · **Since:** 1.1.0 · **Command line:** `--slowlog-entry-max-string-len <SLOWLOG_ENTRY_MAX_STRING_LEN>` · **Config file:** yes · **`CONFIG SET`:** yes

How many bytes of each argument a slow-log entry keeps.

### `slowlog-log-slower-than`

**Default:** `-1` · **Since:** 1.1.0 · **Command line:** `--slowlog-log-slower-than <SLOWLOG_LOG_SLOWER_THAN>` · **Config file:** yes · **`CONFIG SET`:** yes

Microseconds a command must run for to go into the [slow log](../commands/slowlog.md). `0` logs every command; `-1`, the default, logs none. Redis's default is 10000.

### `slowlog-max-len`

**Default:** `128` · **Since:** 1.1.0 · **Command line:** `--slowlog-max-len <SLOWLOG_MAX_LEN>` · **Config file:** yes · **`CONFIG SET`:** yes

The most entries the slow log keeps; the oldest goes when it is full.

### `tracking-table-max-keys`

**Default:** `1000000` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The most keys [client-side caching](../commands/client-tracking.md) tracks. Past it, keys are dropped from the table, and the clients that had read them are told to forget them. `0`: no limit. It cannot be given on the command line. Before 1.2, it could not be given in the configuration file either.

## Server

### `configfile`

**Default:** `/etc/kividb/kividb.conf` · **Since:** 1.1.0 · **Command line:** `--configfile <CONFIGFILE>` · **Config file:** no: it names the file · **`CONFIG SET`:** no: at startup only

The configuration file to read at startup. The server starts without one if the default file does not exist.

### `databases`

**Default:** `16` · **Since:** 1.1.0 · **Command line:** `--databases <DATABASES>` · **Config file:** yes · **`CONFIG SET`:** no: at startup only

How many databases there are, numbered from `0`. A cluster node has only `0`.

### `hz`

**Default:** `10` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

In Redis, how many times a second background tasks run. KiviDB's run on their own schedule; `CONFIG GET` gives back what was set.

### `io-model`

**Default:** `auto` · **Since:** 1.1.0 · **Command line:** `--io-model <IO_MODEL>` · **Config file:** yes · **`CONFIG SET`:** no: at startup only

How the server does network I/O: `uring`, Linux's io_uring; `tokio`, the portable way; or `auto`, the default, io_uring where the kernel has it. On other systems than Linux it is always `tokio`. Which one runs is in the start-up log (`I/O model`) and in `multiplexing_api` of `INFO server`. Since 1.3.1 the Tokio loop serves hundreds of busy connections in turn: see [Containers](../guides/containers.md#hundreds-of-busy-connections-on-the-tokio-loop).

### `ping`

**Default:** `no` · **Since:** 1.3.0 · **Command line:** `--ping` · **Config file:** no: the server does not start · **`CONFIG SET`:** no: not a `CONFIG` setting

A command-line switch, not a setting: `kividb --ping` connects to a server, sends `PING`, and exits 0 on `PONG` and 1 on any other answer or no connection, so it can serve as a container health check in an image that has no shell. A replica whose link to its master is down answers `MASTERDOWN`, and `--ping` counts that as up and says so. It reads the port, TLS settings and `requirepass` from the other options and the configuration file, and takes the password from `KIVIDB_PASSWORD` first; the user comes from `KIVIDB_USER`. It answers within about a second.

### `ping-host`

**Default:** `127.0.0.1` · **Since:** 1.3.0 · **Command line:** `--ping-host <PING_HOST>` · **Config file:** no: the server does not start · **`CONFIG SET`:** no: not a `CONFIG` setting

The address `kividb --ping` connects to.

### `ping-port`

**Default:** `0` · **Since:** 1.3.0 · **Command line:** `--ping-port <PING_PORT>` · **Config file:** no: the server does not start · **`CONFIG SET`:** no: not a `CONFIG` setting

The port `kividb --ping` connects to. `0`, the default, is [`port`](#port), or `tls-port` when `port` is 0; the TLS port is spoken to over TLS.

### `threads`

**Default:** `0` · **Since:** 1.1.0 · **Command line:** `--threads <THREADS>` · **Config file:** yes · **`CONFIG SET`:** no: at startup only

How many threads serve clients. `0`, the default: one for each CPU, less two on a machine with four or more CPUs; below four, all of them. The startup banner says which CPUs the process may use and how the count was chosen. Half the CPUs costs about 40% of throughput on a 32-core machine, so the default leaves only two; on a machine shared with its clients, `--threads` set lower can serve better.

### `update-check`

**Default:** `yes` · **Since:** 1.1.0 · **Command line:** `--update-check <UPDATE_CHECK>` · **Config file:** yes · **`CONFIG SET`:** no: not a `CONFIG` setting

At startup, asks GitHub for the newest release, and logs a line when it is newer than this server. `no`, or the environment variable `KIVIDB_NO_UPDATE_CHECK=1`, turns it off.

### `update-check-url`

**Default:** `https://github.com/kividbio/kividb/releases/latest` · **Since:** 1.1.0 · **Command line:** `--update-check-url <UPDATE_CHECK_URL>` · **Config file:** yes · **`CONFIG SET`:** no: at startup only

Where the update check asks: a `releases/latest` page, over `https://`.

### `worker-cpu-affinity`

**Default:** `off` · **Since:** 1.3.0 · **Command line:** `--worker-cpu-affinity <WORKER_CPU_AFFINITY>` · **Config file:** yes · **`CONFIG SET`:** no: at startup only

`off`, the default, or `auto`. With `auto`, each io_uring worker is bound to a CPU of its own, worker N to the N-th CPU the process may use, but only when the workers are exactly as many as those CPUs (a cpuset or a `taskset` of `--threads` CPUs, the Kubernetes static CPU manager), and never under a cgroup CPU quota (`docker --cpus`, a Kubernetes CPU limit). With the default worker count, the CPUs minus two, it binds on its own only on 1, 2 or 3 CPUs; on more, set [`threads`](#threads) to the CPUs. The server says after the I/O model line what it bound, or why not. The tokio I/O model binds nothing. Linux only.

Turn it on when the server has its CPUs to itself. Leave it off when it shares them with other busy processes: a bound worker cannot move to a CPU that is free while its own is busy. New in 1.3.0.

## Persistence

### `aof`

**Default:** `no` · **Since:** 1.1.0 · **Command line:** `--aof` · **Config file:** yes · **`CONFIG SET`:** no: not a `CONFIG` setting

The command-line switch for [`appendonly`](#appendonly): `--aof`, with no value. In the configuration file, `aof yes` and `appendonly yes` are the same.

### `aof-ack-after-write`

**Default:** `yes` · **Since:** 1.2.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

With the [append-only file](#appendonly) on, whether the reply to a write waits until its record is in the file. `yes`, the default, is Redis's guarantee: a process that is killed loses no acknowledged write, unless the disk fell more than 5 seconds behind: a reply waits at most 5 seconds, then is sent anyway, with a log line (see [Persistence](../guides/persistence.md)). `no` acknowledges a write once its record is queued for the file: faster, and a killed process can lose the last few acknowledged writes. Waiting costs writes, not reads: on a 16-core server, 20 to 28% fewer `SET`s a second with 50 clients, with or without pipelining, and under 10% with one client. With the append-only file off, it changes nothing.

It also decides what a replica acknowledges to its master. With `yes`, or with `appendfsync always`, a replica acknowledges an offset once its own append-only file holds the records up to it (synced, under `always`), so that [`WAIT`](../commands/wait.md) on the master counts the replica by what its disk has. With `no` and `appendfsync everysec`, a replica acknowledges what it has applied. See [A replica's acknowledgement](../guides/persistence.md#a-replicas-acknowledgement).

### `aof-preamble`

**Default:** `yes` · **Since:** 1.1.0 · **Command line:** `--aof-preamble <AOF_PREAMBLE>` · **Config file:** yes · **`CONFIG SET`:** no: not a `CONFIG` setting

Whether a rewrite of the append-only file starts the dataset from a snapshot image. Given at startup only: it is not a `CONFIG` parameter (`CONFIG GET aof-preamble` answers nothing and `CONFIG SET` refuses it as immutable). `aof-use-rdb-preamble` is the same setting. On the command line `--aof-preamble` takes `true` or `false`, and since 1.3.1 `yes` or `no` as well; in the configuration file, `yes` or `no`.

In 1.3.0, a rewrite (`BGREWRITEAOF`, or a checkpoint) writes the dataset to `dump.kdb` and starts a new `appendonly.aof` that holds only the writes after it. With `aof-preamble no` the files have the same names and `dump.kdb` is byte for byte the same; the new log differs in one byte of its 16-byte `KIVIDLT1` header, and a restart loads the same dataset either way. Files written with either value are read whichever value the server starts with.

### `aof-rewrite-min-size`

**Default:** `67108864` · **Since:** 1.1.0 · **Command line:** `--aof-rewrite-min-size <AOF_REWRITE_MIN_SIZE>` · **Config file:** yes · **`CONFIG SET`:** no: not a `CONFIG` setting

Another name for [`auto-aof-rewrite-min-size`](#auto-aof-rewrite-min-size), and the only one on the command line. `CONFIG SET` takes either name; `CONFIG GET` lists only the `auto-` one.

### `aof-rewrite-percentage`

**Default:** `100` · **Since:** 1.1.0 · **Command line:** `--aof-rewrite-percentage <AOF_REWRITE_PERCENTAGE>` · **Config file:** yes · **`CONFIG SET`:** no: not a `CONFIG` setting

Another name for [`auto-aof-rewrite-percentage`](#auto-aof-rewrite-percentage), and the only one on the command line. `CONFIG SET` takes either name; `CONFIG GET` lists only the `auto-` one.

### `appenddirname`

**Default:** `appendonlydir` · **Since:** 1.3.1 · **Command line:** `--appenddirname <APPENDDIRNAME>` · **Config file:** yes · **`CONFIG SET`:** no: not a `CONFIG` setting

The name of the folder in which Redis 7 and later, and Valkey, keep their append-only file. KiviDB writes nothing there and does not read it: with no `dump.kdb` in the data directory, it does not start when this folder holds data that it would not load. See [A directory Redis wrote](../guides/persistence.md#a-directory-redis-wrote).

### `appendfilename`

**Default:** `appendonly.aof` · **Since:** 1.3.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The name of the append-only file. It is always `appendonly.aof`: `CONFIG GET appendfilename` answers it, `CONFIG SET appendfilename appendonly.aof` and the same line in the configuration file are taken, and any other name is refused, since the server has one name for its log. Before 1.3.0, `CONFIG GET` answered nothing and the `CONFIG SET` was refused.

### `appendfsync`

**Default:** `everysec` · **Since:** 1.1.0 · **Command line:** `--appendfsync <APPENDFSYNC>` · **Config file:** yes · **`CONFIG SET`:** yes

When the [append-only file](#appendonly) is flushed to disk. `everysec`, the default: once a second, so a power loss or a kernel crash can lose up to about the last second of acknowledged writes. `always`: before the reply to each write, as in Redis, so every acknowledged write is kept even then; replies waiting at the same time share one flush. `no`, which in Redis leaves it to the operating system, is taken as `everysec`, with a warning.

`always` costs writes a second, as in Redis. Under it, a reply waits for its flush however long the disk takes, [`aof-ack-after-write`](#aof-ack-after-write) `no` has no effect, and a failed write or flush stops the server rather than acknowledge a write that is not on disk. A replica with `always` also syncs its own file before each acknowledgement it sends its master. With the append-only file off, it changes nothing.

A sync that fails, or a write the disk takes only in part, does not stop a server under `everysec`: commands that would be logged are refused with `-MISCONF Errors writing to the AOF file: <reason>` until the disk takes the writes (see [Persistence](../guides/persistence.md#when-the-disk-does-not-take-a-write)).

### `appendonly`

**Default:** `no` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

Turns the append-only file on or off: every write is appended to `appendonly.aof`, and replayed when the server starts. `CONFIG SET appendonly yes` turns it on at once, writing a snapshot first. On the command line it is [`--aof`](#aof). A write is acknowledged once its record is in the file, unless [`aof-ack-after-write`](#aof-ack-after-write) is `no`. When the file is flushed to disk is [`appendfsync`](#appendfsync).

With it off, no `appendonly.aof` is made or opened. `CONFIG SET appendonly yes` starts a new, empty log, and replies with an error, leaving the file off, if it cannot create one. Both are since 1.2.1: 1.2.0 made an empty `appendonly.aof` at every start, and exited if it could not, and `CONFIG SET appendonly yes` appended to whatever log was there. A log that is not replayed is kept aside, never deleted: see [Persistence](../guides/persistence.md#logs-kept-aside).

### `auto-aof-rewrite-min-size`

**Default:** `67108864` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The smallest the append-only file must be to be rewritten on its own: bytes, or with a unit, `64mb`. On the command line it is `--aof-rewrite-min-size`; in the file, either name.

### `auto-aof-rewrite-percentage`

**Default:** `100` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The append-only file is rewritten, as a snapshot and a new, empty log, once it has grown this many percent past its size after the last rewrite, and is at least [`auto-aof-rewrite-min-size`](#auto-aof-rewrite-min-size). `0` never rewrites it on its own. It is checked every 10 seconds, also on a server that turned the AOF on with `CONFIG SET appendonly yes`; before 1.2, such a server did not rewrite it on its own until it restarted. On the command line it is `--aof-rewrite-percentage`; in the file, either name.

### `backup-sealed-ttl`

**Default:** `0` · **Since:** 1.1.0 · **Command line:** `--backup-sealed-ttl <BACKUP_SEALED_TTL>` · **Config file:** yes · **`CONFIG SET`:** yes

Seconds a sealed backup is kept before it is deleted. `0`, the default, keeps it until [`BACKUP CLEANUP`](../commands/backup-cleanup.md).

### `backupdirname`

**Default:** `backupdir` · **Since:** 1.1.0 · **Command line:** `--backupdirname <BACKUPDIRNAME>` · **Config file:** yes · **`CONFIG SET`:** no: at startup only

The directory, under [`dir`](#dir), that [`BACKUP START`](../commands/backup-start.md) writes into. It is read at startup only. Before 1.2, `CONFIG SET` replied `OK` and did not change it.

### `dbfilename`

**Default:** `dump.kdb` · **Since:** 1.3.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The name of the snapshot file. It is always `dump.kdb` (`dump.rdb` is taken as the same setting): `CONFIG GET dbfilename` answers `dump.kdb`, so that a tool that runs `SAVE` and then reads `CONFIG GET dir` and `CONFIG GET dbfilename` finds the file. Any other name is refused, in the configuration file and by `CONFIG SET`. Before 1.3.0, `CONFIG GET` answered nothing.

### `dir`

**Default:** (empty) · **Since:** 1.1.0 · **Command line:** `--dir <DIR>` · **Config file:** yes · **`CONFIG SET`:** no: at startup only

The working directory: where `dump.kdb`, `appendonly.aof`, backups and `nodes.conf` are. Empty, the default: the directory the server was started in.

### `preload-file`

**Default:** (empty) · **Since:** 1.1.0 · **Command line:** `--preload-file <PRELOAD_FILE>` · **Config file:** yes · **`CONFIG SET`:** no: at startup only

A file to load at startup instead of `dump.kdb` and `appendonly.aof`: `aof:manifest` restores a sealed backup, `rdb:file` a snapshot. The server does not start if it cannot load it.

### `rdbcompression`

**Default:** `no` · **Since:** 1.3.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

Whether snapshots are written compressed. `no`, the default: the plain image, which KiviDB 1.2 and earlier read. `yes`: the same image cut into blocks of 256 KiB, each compressed with zstd (level 1), or stored as it is if it does not shrink, each with a checksum, and the file ends with a marker. It applies to [`SAVE`](../commands/save.md), [`BGSAVE`](../commands/bgsave.md), the snapshot at shutdown, the base of the append-only file, the base of a backup, and a full sync to a replica that says it reads it. Compression runs on threads of its own, never the ones that serve clients. `CONFIG SET` changes it from the next snapshot on.

**KiviDB 1.2.2 and earlier cannot read a compressed snapshot**: they refuse it (`bad magic`) and do not start on it, changing nothing on disk. To go back, `CONFIG SET rdbcompression no` and `SAVE`, or convert a file with `kividb kdb-decompress`. See [Compressed snapshots](../guides/persistence.md#compressed-snapshots). The default is planned to become `yes` in a later release. The setting was accepted and did nothing before 1.3.0.

## Data types

### `array-slice-size`

**Default:** `4096` · **Since:** 1.1.1 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

How many indexes each slice of an [array](../commands/arset.md) covers: a power of two from 256 to 65536. It applies to arrays made after it is set. It cannot be given on the command line. Before 1.2, it could not be given in the configuration file either.

### `array-sparse-kmax`

**Default:** `10` · **Since:** 1.1.1 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The most elements a slice of an array holds as a sparse list before it becomes dense: 0 to 256, and more than [`array-sparse-kmin`](#array-sparse-kmin). `0`: slices are always dense. It cannot be given on the command line. Before 1.2, it could not be given in the configuration file either.

### `array-sparse-kmin`

**Default:** `5` · **Since:** 1.1.1 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

A dense slice of an array with this many elements or fewer becomes sparse again: 0 to 256, and less than [`array-sparse-kmax`](#array-sparse-kmax). It cannot be given on the command line. Before 1.2, it could not be given in the configuration file either.

### `bf-error-rate`

**Default:** `0.01` · **Since:** 1.3.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The false-positive rate of a [Bloom filter](../guides/probabilistic.md#bloom-filters) that a command makes without being told one: [`BF.ADD`](../commands/bf.add.md) and [`BF.MADD`](../commands/bf.madd.md) on a key that does not exist, and [`BF.INSERT`](../commands/bf.insert.md) without `ERROR`. A number above 0 and below 1; `0.01`, the default. A value above `0.25` is accepted and kept as `0.25`, as in Redis (`CONFIG GET` then gives `0.25`). A filter that is already made keeps the rate it was made with. A filter made from this setting is sent to replicas and the append-only file with the capacity and expansion it took, so that a replica with another setting makes the same filter. New in 1.3.

### `bf-expansion-factor`

**Default:** `2` · **Since:** 1.3.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

How many times larger each new layer of a [Bloom filter](../guides/probabilistic.md#bloom-filters) is than the one before, for a filter made without an `EXPANSION`: by [`BF.ADD`](../commands/bf.add.md), [`BF.MADD`](../commands/bf.madd.md), [`BF.INSERT`](../commands/bf.insert.md) or [`BF.RESERVE`](../commands/bf.reserve.md). From 0 to 32,768; `2`, the default. `0` makes filters that do not grow: they refuse an add once they hold their capacity. A filter that is already made keeps the factor it was made with. New in 1.3.

### `bf-initial-size`

**Default:** `100` · **Since:** 1.3.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The capacity, in items, of a [Bloom filter](../guides/probabilistic.md#bloom-filters) that a command makes without being told one: [`BF.ADD`](../commands/bf.add.md) and [`BF.MADD`](../commands/bf.madd.md) on a key that does not exist, and [`BF.INSERT`](../commands/bf.insert.md) without `CAPACITY`. From 1 to 1,073,741,824; `100`, the default. A filter that holds more items than its capacity grows by adding layers, each slower to look in, so raise it if keys are made by their first add and are expected to hold many items; [`BF.RESERVE`](../commands/bf.reserve.md) is the way to size a filter exactly. A filter that is already made keeps its capacity. New in 1.3.

### `bloom-max-filter-bytes`

**Default:** `536870912` · **Since:** 1.3.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The most memory one [Bloom filter](../guides/probabilistic.md#bloom-filters) may take when a client's command makes or grows it: a size in bytes, or with a unit as [`maxmemory`](#maxmemory) takes them (`512mb`, `2gb`), from 1 byte to 1 TiB. The default is 512 MiB. A command that would pass it is refused with `ERR filter is too large`; a filter that has more than this can still be looked up and added to in the layers it has. Replication, the append-only file, snapshots, full syncs, RDB files and [`RESTORE`](../commands/restore.md) are not held to it, so a replica, or a server restarted with a lower value, keeps every filter, and a filter made by Redis loads whatever its size. A filter is never made, grown or loaded with more than 2,048 layers or 600,000 hashes in all: those limits do not change. KiviDB's own setting; Redis has no such limit. New in 1.3.

### `cf-bucket-size`

**Default:** `2` · **Since:** 1.3.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The number of fingerprints in a bucket of a [Cuckoo filter](../guides/probabilistic.md#cuckoo-filters) that a command makes without being told one: [`CF.ADD`](../commands/cf.add.md), [`CF.ADDNX`](../commands/cf.addnx.md), [`CF.INSERT`](../commands/cf.insert.md) and [`CF.INSERTNX`](../commands/cf.insertnx.md) on a key that does not exist, and [`CF.RESERVE`](../commands/cf.reserve.md) without `BUCKETSIZE`. From 1 to 255; `2`, the default. A larger bucket holds more before fingerprints have to be moved, and raises the false-positive rate. A filter that is already made keeps its bucket size. New in 1.3.

### `cf-expansion-factor`

**Default:** `1` · **Since:** 1.3.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

How many times larger each new sub-filter of a [Cuckoo filter](../guides/probabilistic.md#cuckoo-filters) is than the one before, for a filter made without an `EXPANSION`, rounded up to a power of two. From 0 to 32,768; `1`, the default. `0` makes filters that do not grow: they refuse an add that finds no room. A filter that is already made keeps the factor it was made with. New in 1.3.

### `cf-initial-size`

**Default:** `1024` · **Since:** 1.3.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The capacity, in items, of a [Cuckoo filter](../guides/probabilistic.md#cuckoo-filters) that a command makes without being told one: [`CF.ADD`](../commands/cf.add.md), [`CF.ADDNX`](../commands/cf.addnx.md), [`CF.INSERT`](../commands/cf.insert.md) and [`CF.INSERTNX`](../commands/cf.insertnx.md) on a key that does not exist, without `CAPACITY`. From 4 to 1,073,741,824; `1024`, the default. A `BUCKETSIZE` that a client gives is at most half of it (and at most 255). A filter that is already made keeps its capacity. New in 1.3.

### `cf-max-expansions`

**Default:** `32` · **Since:** 1.3.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The most sub-filters a [Cuckoo filter](../guides/probabilistic.md#cuckoo-filters) may have when a client adds to it: an add to a filter that already has this many is refused with `Maximum expansions reached`. From 1 to 65,536; `32`, the default. A filter is also never made, grown or loaded with more than 99 sub-filters or 1 GiB: those limits do not change. As in Redis, it holds a client's adds. New in 1.3.

### `cf-max-iterations`

**Default:** `20` · **Since:** 1.3.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

How many times an add to a [Cuckoo filter](../guides/probabilistic.md#cuckoo-filters) moves fingerprints from bucket to bucket to make room, before it gives up on the sub-filter it is trying and goes on to a larger one. From 1 to 65,535; `20`, the default. A filter made without a `MAXITERATIONS` takes this value. A filter that is already made keeps its value. New in 1.3.

### `hll-write-format`

**Default:** `legacy` · **Since:** 1.2.0 · **Command line:** `--hll-write-format <HLL_WRITE_FORMAT>` · **Config file:** yes · **`CONFIG SET`:** yes

The hash space new [HyperLogLog](../commands/pfadd.md) values are written in: `legacy`, the default, KiviDB's own, as in 1.1; or `redis`, Redis's (MurmurHash64A), whose values a Redis server reads and counts the same. Values are always written dense. It is set in the configuration file, on the command line or with `CONFIG SET`, and kept by `CONFIG REWRITE`; it is in place before the append-only file is replayed.

It applies only to values made from then on. A value keeps the hash space it was written in: `PFADD` adds to it in that space, and `PFMERGE` gives a new destination the space of its sources (or this setting's, when it has none). Values of both kinds are read, and Redis's dense and sparse values too; but they cannot be mixed, so `PFMERGE` and a `PFCOUNT` of several keys refuse a mixture (`ERR Cannot merge HyperLogLogs with different hash formats.`, `ERR Cannot PFCOUNT HyperLogLogs with different hash formats.`) rather than give an incorrect count.

In a rolling upgrade, keep it at `legacy` until every node runs 1.2, then set it to `redis` on the master and every replica: `PFADD` and `PFMERGE` reach replicas as commands, and each node writes new values in its own setting, so a master and its replicas must agree. New in 1.2.

### `stream-idmp-duration`

**Default:** `100` · **Since:** 1.1.0 · **Command line:** `--stream-idmp-duration <STREAM_IDMP_DURATION>` · **Config file:** yes · **`CONFIG SET`:** yes

Seconds an [`XADD ... IDMP`](../commands/xadd.md) producer and ID are remembered, for streams that do not set their own.

### `stream-idmp-maxsize`

**Default:** `100` · **Since:** 1.1.0 · **Command line:** `--stream-idmp-maxsize <STREAM_IDMP_MAXSIZE>` · **Config file:** yes · **`CONFIG SET`:** yes

How many IDs are remembered for each producer, for streams that do not set their own.

### `stream-node-max-bytes`

**Default:** `4096` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

How many bytes make one node of a stream, for trimming with `~`. `0`: no limit. It cannot be given on the command line. Before 1.2, it could not be given in the configuration file either.

### `stream-node-max-entries`

**Default:** `100` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

How many entries make one node of a stream, for trimming with `~` ([`XADD`](../commands/xadd.md), [`XTRIM`](../commands/xtrim.md)): an approximate trim removes whole nodes only. `0` is taken as `100`. It cannot be given on the command line. Before 1.2, it could not be given in the configuration file either.

### `ts-duplicate-policy`

**Default:** `last` · **Since:** 1.2.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

What a [time series](../commands/ts.create.md) made without a `DUPLICATE_POLICY`, by `TS.CREATE` or `TS.ADD`, does with a second sample at a timestamp it already has: `block` refuses it, `first` keeps the old value, `last`, the default, keeps the new one, `min` and `max` keep the smaller or larger, and `sum` adds them. A series keeps the policy it was made with. RedisTimeSeries's default is `block`; KiviDB's stays `last`, so that an upgraded server, and an append-only file it replays, do what they did before. Set it alike on a master and its replicas.

## Search

### `search-default-dialect`

**Default:** `1` · **Since:** 1.3.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The dialect a search query is read in when it names no `DIALECT`: 1 to 4, `1` by default, as in Redis. The dialects differ in how far `-` and `~` reach: in dialect 1, `-lamp desk` is "not (lamp and desk)"; from dialect 2, "desk without lamp". KNN and `GEOSHAPE` clauses need dialect 2 or later, which clients that use them (RedisVL, LangChain) name in every query. [`FT.HYBRID`](../commands/ft.hybrid.md) reads both its queries in this dialect. It is the same value as `FT.CONFIG SET DEFAULT_DIALECT`; see [Query dialect](../guides/search.md#query-dialect).

Until 1.2.2, a query that named no dialect was read as dialect 2. To keep that reading for applications that send none, set it to `2`. New in 1.3.

### `search-flat-int8`

**Default:** `no` · **Since:** 1.3.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

`yes` gives each `FLAT` vector field of 256 dimensions or more, once it holds 1,024 vectors, an 8-bit copy of its vectors, which a KNN scan of 1,024 candidates or more measures each candidate against first; only those that could be among the nearest are then measured exactly, so the reply is the exact scan's. `no`, the default, keeps none. On x86_64 only; elsewhere it is taken and does nothing.

The copy takes about a quarter more memory than the vectors (16 bytes plus one a dimension per vector), counts against `maxmemory`, is not saved, and is kept up to date by a thread of its own. Switched on at run time, an index's copy is made at the first search or write that reaches it. Switched off, the pass stops at once, and a copy already made stays until its index is dropped. [`FT.INFO`](../commands/ft.info.md) shows the copies under `flat_int8_indexes`. New in 1.3.

### `search-geoshape-max-steps`

**Default:** `134217728` · **Since:** 1.3.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

How many steps the `GEOSHAPE` clauses of one query may take together: shapes looked at, pairs of segments compared, and segments a point is located by. A query that needs more is an error, at `TIMEOUT 0` too. The default, 134,217,728, is about a second of one worker for the costliest shapes. [`FT.HYBRID`](../commands/ft.hybrid.md) gives each of its two queries half, and a query in `MULTI`/`EXEC` or in a script that runs alone a sixteenth, as every other command waits for those. It takes 1 to 1,099,511,627,776. See [Shapes](../guides/hybrid-and-geo-search.md#shapes-geoshape-fields). New in 1.3.

### `search-index-threads`

**Default:** `auto` · **Since:** 1.3.0 · **Command line:** `--search-index-threads <SEARCH_INDEX_THREADS>` · **Config file:** yes · **`CONFIG SET`:** no: at startup only

How many helper threads link the vectors written to HNSW indexes, and to vector sets, into their graphs, so that one client loading documents does not build a graph on one CPU.

- `auto`, the default: none with fewer than 8 CPUs or under a CPU quota (Docker's `--cpus`, a Kubernetes CPU limit); otherwise one fewer than the CPUs. While the server serves clients, (CPUs − 2) / 2 of them link and the rest wait; while it only takes the writes of a bulk load, an `FT.CREATE` over existing keys or a replica's full sync, all of them link.
- A number: that many on any machine, all of them always linking.
- `0`: none; each write links its own vector, as in 1.2.

With helpers, a one-client load of 50,000 384-dimension documents runs about four times as fast as in 1.2.2. The helpers take CPU time the workers would otherwise have, so on small machines `auto` leaves them off; `1` or more there trades serving latency for build speed. [`FT.INFO`](../commands/ft.info.md) shows `hnsw_index_threads` (started) and `hnsw_index_threads_active` (linking now), and `hnsw_backlog` the vectors waiting. `CONFIG SET` refuses it: `can't set immutable config`. New in 1.3.

### `search-min-stem-len`

**Default:** `4` · **Since:** 1.2.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The shortest word, in bytes, that [stemming](../guides/search.md) reduces to its stem: a shorter word of a TEXT field or a query is indexed and searched only as it is. At least `2`; `4` by default, as in Redis. It is the same value as `FT.CONFIG SET MINSTEMLEN`. Set it before the documents are indexed: a document is stemmed when it is written. New in 1.2.

### `search-on-timeout`

**Default:** `return` · **Since:** 1.2.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

What a search query that runs out of time replies:

- `return`, the default: what was found so far, with `total_results` its count. Over RESP3 the reply's `warning` says `Timeout limit was reached`, and `FT.HYBRID`'s `warnings` say which part was cut short; over RESP2, `FT.SEARCH` and `FT.AGGREGATE` do not tell the client.
- `return-strict`, also written `return_strict`: the same as `return`.
- `fail`: the error `Timeout limit was reached` (`SEARCH_TIMEOUT Timeout limit was reached` from `FT.HYBRID`).

It is the same value as `FT.CONFIG SET ON_TIMEOUT`. A query that finishes, however late, is not taken to have timed out. In a cluster, each master says whether its part timed out, and the node that asked applies this setting. Until 1.2.2, `return_strict` failed as `fail` does. New in 1.2.

### `search-resp3-reply`

**Default:** `auto` · **Since:** 1.3.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The shape of the search commands' replies to connections that have sent `HELLO 3`: [`FT.SEARCH`](../commands/ft.search.md), [`FT.AGGREGATE`](../commands/ft.aggregate.md) and its cursor, [`FT.HYBRID`](../commands/ft.hybrid.md), [`FT.INFO`](../commands/ft.info.md), [`FT.PROFILE`](../commands/ft.profile.md) and [`FT._LIST`](../commands/ft._list.md).

- `auto`, the default: Redis 8's, maps, except to a client whose library name (`CLIENT SETINFO LIB-NAME`) begins with `Glide`, in any case, which gets valkey-search's.
- `redis`: Redis 8's for every connection.
- `valkey`: valkey-search's for every connection: the RESP2 layout of `FT.SEARCH`, `FT.AGGREGATE`, `FT.CURSOR READ`, `FT._LIST` and `FT.INFO` (with a vector field's details in an `index` list), `FT.HYBRID` as the count and flat rows, and `FT.PROFILE` as the reply followed by `parse.time`, `total.time` and `all.count`. No timeout warning is sent, and a KNN query's `WITHSCORES` gives the distance.

In the valkey shape the error for an index that does not exist is `Index with name '<name>' not found in database <n>`, over RESP2 too; otherwise `SEARCH_INDEX_NOT_FOUND Index not found: <name>`. RESP2 replies are otherwise the same in every mode. A change applies to connections already open. In a cluster, the node that is asked writes the reply, so set every node alike. Other values are refused: `argument(s) must be one of the following: auto, redis, valkey`. New in 1.3.

### `search-timeout`

**Default:** `0` · **Since:** 1.2.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The longest, in milliseconds, an [`FT.SEARCH`](../commands/ft.search.md), [`FT.AGGREGATE`](../commands/ft.aggregate.md) or [`FT.HYBRID`](../commands/ft.hybrid.md) that names no `TIMEOUT` of its own may run. `0`, the default, is no limit (Redis's default is 500): a query here can look at every document (`FT.SEARCH idx * LIMIT 0 0` counts them one by one), and a limit nobody asked for would make a large index's counts silently short. What running out does is [`search-on-timeout`](#search-on-timeout). It is the same value as `FT.CONFIG SET TIMEOUT`. New in 1.2; `FT.HYBRID` follows it from 1.3.0 on.

## Scripting

### `busy-reply-threshold`

**Default:** `5000` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes; in builds without Lua, replies `OK` and has no effect

Milliseconds a script may run before other clients are answered `BUSY`, and [`SCRIPT KILL`](../commands/script-kill.md) or [`FUNCTION KILL`](../commands/function-kill.md) can stop it. `0`: never. Once it has passed, `TIME` in the script moves again. In builds without Lua it has no effect, and `CONFIG GET` gives back what was set. It cannot be given on the command line.

### `lua-connection-affinity`

**Default:** `yes` · **Since:** 1.3.1 · **Command line:** `--lua-connection-affinity <LUA_CONNECTION_AFFINITY>` · **Config file:** yes; it means something only in builds with Lua, on io_uring · **`CONFIG SET`:** yes

Whether the connections that keep one hash tag (or one key) busy with pipelined scripts, as BullMQ's do, are served by one worker thread, and busy tags are spread over the threads. `yes`, the default: a tag whose scripts take a tenth of a CPU or more is given a thread, and the connections that send them, several together, move there between two requests, once in ten seconds at most. A connection that sends one script at a time stays where it is, and so does one that runs no scripts, is in a transaction, watches keys, is subscribed, is in `MONITOR`, tracks keys, has replies off, or is over TLS. `INFO stats` counts the moves in `scripts_connections_moved`. `no`: a connection stays on the thread that accepted it, and one that has moved goes back at its next script. It does nothing in a build without Lua or on Tokio, and costs a few percent of plain commands on a server that is kept busy by scripts and plain commands together. See [Scripts in parallel](../guides/parallel-scripts.md#connections-of-a-busy-tag). New in 1.3.1.

### `lua-parallel-scripts`

**Default:** `yes` · **Since:** 1.1.0 · **Command line:** `--lua-parallel-scripts <LUA_PARALLEL_SCRIPTS>` · **Config file:** yes; it means something only in builds with Lua · **`CONFIG SET`:** yes

Whether scripts run beside each other. `yes`, the default (`true` is accepted): a script whose keys all carry a hash tag, and a script whose keys all lack one and whose source keeps to its keys, run at the same time as others, each holding the lock of its tag or keys. `tags`: only scripts whose keys all carry a hash tag do, which is how 1.2.2 behaves. `no` (`false` is accepted): every script runs alone, as in Redis. A script that runs beside others may not use a key outside its tag. Functions, scripts with no keys and scripts in `MULTI` always run alone. See [Parallel scripts](../guides/parallel-scripts.md). Only in builds with Lua.

### `lua-time-limit`

**Default:** `5000` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes; in builds without Lua, replies `OK` and has no effect

The old name of [`busy-reply-threshold`](#busy-reply-threshold): setting either sets both.

## Memory

### `hash-max-listpack-entries`

**Default:** `512` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The most fields a hash can have and still be kept in one packed block (`OBJECT ENCODING` `listpack`). Default 512, which is also the highest it can be: a larger value is taken as 512, `CONFIG GET` reports what was kept, and a warning is logged. `0` keeps new hashes out of blocks. A hash moves to the table form when a write would pass the limit, and never back; a changed limit applies to a hash at its next write that sets a field. `hash-max-ziplist-entries` is the same setting. See [Memory](../guides/memory.md#collections).

### `hash-max-listpack-value`

**Default:** `64` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The longest field name or value, in bytes, a hash can have and still be kept in one packed block. Default 64, also the highest it can be. `hash-max-ziplist-value` is the same setting. See [`hash-max-listpack-entries`](#hash-max-listpack-entries).

### `list-max-listpack-size`

**Default:** `-2` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

Accepted and reported, as in Redis, and it changes nothing: a chunk of a list holds 64 elements. `list-max-ziplist-size` and `list-compress-depth` are the same.

### `set-max-intset-entries`

**Default:** `512` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The most members a set of integers can have and still be kept as an array of them (`OBJECT ENCODING` `intset`). Default 512. A set moves to the packed block (`listpack`) when a member that is not an integer comes, and to the table form past [`set-max-listpack-entries`](#set-max-listpack-entries); never back. `0` turns the integer form off. A changed limit applies to a set at its next new member. See [Memory](../guides/memory.md#collections).

### `set-max-listpack-entries`

**Default:** `128` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The most members a set can have and still be kept in one packed block (`listpack`). Default 128, also the highest it can be. `0` turns the form off.

### `set-max-listpack-value`

**Default:** `64` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The longest member, in bytes, a set can have and still be kept in one packed block. Default 64, also the highest it can be.

### `zset-max-listpack-entries`

**Default:** `128` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The most members a sorted set can have and still be kept in one packed block (`OBJECT ENCODING` `listpack`). Default 128, also the highest it can be. `0` keeps new sorted sets out of blocks. A sorted set past the limit is `skiplist`: a table of members and an ordered index. `zset-max-ziplist-entries` is the same setting. See [Memory](../guides/memory.md#collections).

### `zset-max-listpack-value`

**Default:** `64` · **Since:** 1.1.0 · **Command line:** no · **Config file:** yes · **`CONFIG SET`:** yes

The longest member, in bytes, a sorted set can have and still be kept in one packed block. Default 64, also the highest it can be. `zset-max-ziplist-value` is the same setting.

## Accepted for compatibility with Redis

These are Redis settings that mean nothing in KiviDB: how Redis encodes small values, sizes its buffers, and the like. `CONFIG SET` accepts them, so that clients and tools that set them do not fail, and `CONFIG GET` answers with what was set, but they change nothing.

| Setting | Default | Since | Config file |
|---|---|---|---|
| `close-on-replica-write` | `yes` | 1.1.0 | yes |
| `hash-max-ziplist-entries` | `512` | 1.1.0 | accepted, but has no effect |
| `hash-max-ziplist-value` | `64` | 1.1.0 | accepted, but has no effect |
| `hll-sparse-max-bytes` | `3000` | 1.1.0 | yes |
| `lazyfree-lazy-server-del` | `yes` | 1.1.0 | yes |
| `lazyfree-lazy-user-flush` | `no` | 1.1.0 | yes |
| `list-compress-depth` | `0` | 1.1.0 | yes |
| `list-max-ziplist-size` | `-2` | 1.1.0 | yes |
| `maxmemory-clients` | `0` | 1.1.0 | yes |
| `proto-max-bulk-len` | `536870912` | 1.1.0 | yes |
| `save` | (empty) | 1.1.0 | accepted, but has no effect |
| `slave-ignore-maxmemory` | `yes` | 1.3.1 | yes |
| `zset-max-ziplist-entries` | `128` | 1.1.0 | accepted, but has no effect |
| `zset-max-ziplist-value` | `64` | 1.1.0 | accepted, but has no effect |
