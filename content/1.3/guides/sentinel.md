---
title: "Sentinel"
description: "Fail over a KiviDB master and its replicas with Redis Sentinel: node and Sentinel settings, passwords, addresses, clients, and the test that checks it."
version: "1.3"
weight: 75
---

KiviDB has no Sentinel of its own, but Redis Sentinel can watch a KiviDB master and its replicas and fail over between them. Sentinel tells a replica to take over (`REPLICAOF NO ONE`), points the others at it, and turns the old master into a replica when it comes back. Clients that find the master through Sentinel follow it.

KiviDB has no [`FAILOVER`](../commands/failover.md) command outside a cluster, and Sentinel does not use one: it works with `REPLICAOF`, `INFO replication`, `ROLE` and `CONFIG REWRITE`. To fail over by hand without Sentinel, see [Replication](replication.md#promoting-a-replica); in a [cluster](cluster.md), failover is built in.

## What is tested

Every release is checked with `scripts/sentinel/run.sh`: three KiviDB nodes under three Sentinels from Redis 8.10.3, the nodes and the Sentinels each with a password. The master fails over four ways:

- **killed** (`SIGKILL`), once with each of redis-py, ioredis and Lettuce, and started again after;
- **by hand**, with `SENTINEL FAILOVER`, the master up throughout;
- **paused** (`SIGSTOP`) until a replica has been promoted, then let go: it comes back as a master, and Sentinel turns it into a replica;
- **killed after the passwords are changed at run time** on every node ([below](#changing-the-passwords)) and an ACL user is added with `ACL SETUSER`, and started again from the file `CONFIG REWRITE` wrote: the user is there after the restart.

Each time, the test checks that:

1. a replica is promoted, and the other replica follows it;
2. the client goes on writing to the new master without a restart;
3. the old master comes back as a replica, with the client's writes;
4. the new master's config file names no master, and the others' name the new master;
5. all three nodes hold the client's last write, and a write the master acknowledged with `WAIT 1` before the failover;
6. each node's config file has `dir` its own directory, and `CONFIG GET dir` gives the same.

With `down-after-milliseconds 2000`, a replica was promoted 3 to 4 seconds after the master was killed or paused, and 1 second after `SENTINEL FAILOVER`, in a run of the test on a 4-CPU machine with Redis 8.12.2 and redis-py. With `down-after-milliseconds 5000`, as in the example below, a kill took 6 seconds. Sentinel is tested with KiviDB 1.3.0 and later.

## Setting it up

**Start each node from a config file, named with `--configfile`.** After every `REPLICAOF` it sends, Sentinel sends `CONFIG REWRITE`, so a node that restarts keeps the role Sentinel gave it. A node started without a config file answers `CONFIG REWRITE` with `ERR The server is running without a config file`: the failover still works, but a node restarted that way comes back with the role on its command line.

A node, the master and both replicas alike (`replicaof` only on the replicas):

```
port 6380
dir /var/lib/kividb
requirepass change-me
masterauth change-me
replicaof 10.0.0.1 6380
```

Give every node the same `requirepass` and `masterauth`: any of them may become the master.

A Sentinel (`redis-sentinel sentinel.conf`; three or more of them, on separate hosts):

```
port 26379
requirepass sentinel-password
sentinel sentinel-pass sentinel-password
sentinel monitor kividb 10.0.0.1 6380 2
sentinel auth-pass kividb change-me
sentinel down-after-milliseconds kividb 5000
sentinel failover-timeout kividb 60000
```

Sentinel adds the replicas and the other Sentinels to its file itself, once it sees them: `sentinel known-replica kividb 127.0.0.1 6383`, `sentinel known-sentinel kividb 127.0.0.1 26380 <id>`, and `sentinel myid`, `sentinel config-epoch`, `sentinel leader-epoch` and `sentinel current-epoch` lines. After a failover it also changes the `sentinel monitor` line to the new master's address. `requirepass` protects the Sentinel itself, and `sentinel-pass` is what it uses with the other Sentinels: give them all the same one. The clients need it too ([below](#clients)).

### Changing the passwords

Without a restart:

1. On every node set the new `masterauth` first, then the new `requirepass`, with `CONFIG SET`.
2. Give the Sentinels the new one: `SENTINEL SET <master-name> auth-pass <password>`.
3. `CONFIG REWRITE` on every node.

Links already up stay up. `CONFIG REWRITE` writes the current `requirepass`, `masterauth` and `masteruser`, quoted so that they read back as they were, so a node restarted from its file uses the new ones. ACL users made with `ACL SETUSER` are written as `user` lines too, unless an `aclfile` is set: then `ACL SAVE` keeps them.

### Choosing the replica to promote

[`replica-priority`](../reference/configuration.md#replica-priority) works as in Redis: Sentinel promotes the replica with the lowest priority first, and never one with priority `0`. A replica that is set to `replica-announced no` is hidden from Sentinel ([`replica-announced`](../reference/configuration.md#replica-announced)). `INFO replication` reports both as `slave_priority` and `replica_announced`.

## What a failover looks like

The output below is from three nodes on `127.0.0.1` (ports 6381, 6382 and 6383, each started with `--configfile`, `requirepass` and `masterauth` `change-me`) and three Sentinels (ports 26379 to 26381) with the Sentinel config above, using `redis-cli` from Redis 8.12.2. Before any failover, `6381` is the master. Ask a Sentinel (`-a sentinel-password`):

```
SENTINEL GET-MASTER-ADDR-BY-NAME kividb
1) "127.0.0.1"
2) "6381"
SENTINEL CKQUORUM kividb
OK 3 usable Sentinels. Quorum and failover authorization can be reached
```

`SENTINEL MASTER kividb` shows `flags master`, `num-slaves 2`, `num-other-sentinels 2`, `quorum 2`, `config-epoch 0`. On a replica, `INFO replication` reports:

```
role:slave
master_host:127.0.0.1
master_port:6381
master_link_status:up
slave_priority:100
slave_read_only:1
replica_announced:1
```

**By hand.** `SENTINEL FAILOVER kividb` (to any Sentinel) answers `OK`. The Sentinels elect a leader, select `6382`, send it `REPLICAOF NO ONE`, and send `REPLICAOF 127.0.0.1 6382` to `6383`. In the run, `GET-MASTER-ADDR-BY-NAME` named `6382` 1.2 seconds after the command:

```
+try-failover master kividb 127.0.0.1 6381
+elected-leader master kividb 127.0.0.1 6381
+selected-slave slave 127.0.0.1:6382 127.0.0.1 6382 @ kividb 127.0.0.1 6381
+promoted-slave slave 127.0.0.1:6382 127.0.0.1 6382 @ kividb 127.0.0.1 6381
+slave-reconf-sent slave 127.0.0.1:6383 127.0.0.1 6383 @ kividb 127.0.0.1 6381
+slave-reconf-done slave 127.0.0.1:6383 127.0.0.1 6383 @ kividb 127.0.0.1 6381
+failover-end master kividb 127.0.0.1 6381
+switch-master kividb 127.0.0.1 6381 127.0.0.1 6382
```

The old master, `6381`, is up, and still answers `ROLE` with `master` for about 9 seconds after `+switch-master`: Sentinel then logs `+convert-to-slave` and sends it `REPLICAOF 127.0.0.1 6382`, and it syncs from the new master. A key written to the old master before the failover, with `WAIT 1` acknowledged, is on all three nodes. After that, on the new master `INFO replication` reports `role:master` and `connected_slaves:2`, `ROLE` on the old one gives `slave 127.0.0.1 6382 connected ...`, and `SENTINEL MASTER kividb` shows port `6382` and `config-epoch 1`.

**A killed master.** With the master `6382` killed (`SIGKILL`), the Sentinels log `+sdown`, `+odown master kividb 127.0.0.1 6382 #quorum 2/2` (the master is down for two Sentinels), elect a leader, and promote `6383`: `GET-MASTER-ADDR-BY-NAME` named it 6.3 seconds after the kill (`down-after-milliseconds 5000`). While `6382` is down, `SENTINEL REPLICAS kividb` lists it with `flags slave,disconnected`.

Start the killed node again from its config file. It had been the master, so its file names no master, and it starts as `role:master` holding only what it had saved (here nothing: the run had no snapshot or AOF file, so `GET` on the key written before the kill returned nothing). About 9 seconds later a Sentinel logs `+convert-to-slave`, sends it `REPLICAOF 127.0.0.1 6383`, and the node syncs from the new master and holds every key again, including the one written and acknowledged with `WAIT 1` before the kill. `SENTINEL REPLICAS kividb` then lists both other nodes with `flags slave` and `master-link-status ok`.

**What `CONFIG REWRITE` does to the node files.** After each `REPLICAOF` Sentinel sends `CONFIG REWRITE`, which writes the node's whole configuration to its file, about 100 lines, not just the lines you wrote. The new master's file has no `replicaof` line, and the other two have `replicaof 127.0.0.1 6383`. The `port`, `dir`, `requirepass` and `masterauth` lines stay as they were. A node that is started without a config file answers `CONFIG REWRITE` with `ERR The server is running without a config file`.

## Addresses

Sentinel learns each replica's address from its master's `INFO replication`, which gives the address the replica connected from, or, since 1.3.1, the one it announces with [`replica-announce-ip`](../reference/configuration.md#replica-announce-ip). Sentinel and the clients must be able to reach each replica at that address.

- **They can** on one network, with host networking, or with Sentinel and the clients inside the same Kubernetes cluster (pod IPs).
- **They cannot**, unless `replica-announce-ip` is set (below), behind NAT or Docker's port mapping. There, the master reports a replica at its container address, with the port [`replica-announced-port`](../reference/configuration.md#replica-announced-port) gives, for example `172.22.0.3:17602`, and no one outside reaches that.

Behind NAT or port mapping, set `replica-announce-ip` and [`replica-announced-port`](../reference/configuration.md#replica-announced-port) on each replica to the address and port the others reach it on. The replica sends them to its master when it connects; after a `CONFIG SET replica-announce-ip`, the master lists the new address once the replica reconnects, as in Redis. An address with a comma or a control character in it, or of 256 bytes or more, is refused by the master: the replica logs the refusal and replicates all the same, listed by the address it connects from. `replica-announced-port` is read only when the server starts: `CONFIG SET replica-announced-port` answers `OK` but does not change the port the replica announces. To change it, set it in the configuration file and restart the replica. Until 1.3.0, `replica-announce-ip` was accepted and did nothing: run the nodes with host networking, or on addresses everyone can reach.

## Clients

Point the client at the Sentinels and the master's name, not at a node:

- **redis-py:** `Sentinel([("10.0.0.5", 26379), ...], password=..., sentinel_kwargs={"password": ...})`, then `master_for("kividb")`, or `slave_for("kividb")` for reads from a replica;
- **ioredis:** `new Redis({ sentinels: [{ host, port }, ...], name: "kividb", password, sentinelPassword })`;
- **Lettuce:** `RedisURI.Builder.sentinel(host, port, "kividb", sentinelPassword).withSentinel(host, port, sentinelPassword).withPassword(...)`.

These three are the ones tested. A write sent while the master is down fails, and the client gets the error. Once the client has found the new master through the Sentinels, its writes go there. Replication is asynchronous, as in Redis, so a write acknowledged just before the master died may not have reached the replica that took over: [`WAIT`](../commands/wait.md) and [`min-replicas-to-write`](../reference/configuration.md#min-replicas-to-write) limit how many such writes there can be ([Replication](replication.md#how-safe-a-write-is)).

## Running the test

On Linux, with Docker, Python 3, Node and Maven:

```bash
KIVIDB_IMAGE=kividb/kividb:v1.3.2 scripts/sentinel/run.sh
```

Or with binaries, on Linux or macOS:

```bash
KIVIDB_BIN=target/release/kividb SENTINEL_BIN=$(which redis-sentinel) scripts/sentinel/run.sh
```

`CLIENTS="redis-py"` runs the kill round with that client only, and the other two rounds with the first one listed. `NODE_KIND=redis` runs the same test with Redis nodes (`KIVIDB_BIN` then names a `redis-server`), to tell a problem in the test from one in KiviDB.

## Watching Sentinel

`SENTINEL MASTERS`, `SENTINEL REPLICAS kividb` and `SENTINEL CKQUORUM kividb` on a Sentinel show what it sees of the nodes. For the nodes themselves, [`kividb --ping`](containers.md#health-checks) and `INFO replication` ([Monitoring](monitoring.md#health-checks)).
