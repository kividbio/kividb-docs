---
title: "Docker and Kubernetes"
description: "Run KiviDB in containers: the image, keeping data, memory, stopping cleanly, health checks, io_uring, and Kubernetes."
version: "1.3"
weight: 170
---

The image is `ghcr.io/kividbio/kividb`, also on Docker Hub as `kividb/kividb`, for `amd64` and `arm64`; [Install](../get-started/install.md#docker) lists its tags. Pin a version tag, not `latest`.

The tags for 1.3.2 are `v1.3.2` (the default build, without Lua), `v1.3.2-lua`, `v1.3.2-tls` and `v1.3.2-full`, and `1.3`, which follows the latest 1.3 release; `latest` is the newest release. Each is built for `amd64` and `arm64`. `-lua` adds Lua scripting and functions, `-tls` adds TLS, and `-full` has both.

## What the image is

- The server runs as user and group 1000, in `/home/kividb`, its working directory: snapshots, the append-only file, backups and `nodes.conf` are written there.
- It listens on 6380.
- Its default command is `--protected-mode no`, since a container is reached through its network, never its loopback. Arguments given to `docker run`, or `args` in Kubernetes, replace it: protected mode is then on again, and clients from other containers are refused until the server has a password. Give it a password.
- It is started without a configuration file, so [`CONFIG REWRITE`](../commands/config-rewrite.md) answers `ERR The server is running without a config file`, since 1.2.1. To use it, mount a file and give its path with `--configfile`.
- There is no shell, and no `redis-cli`, in the image: its base is distroless's `base-nossl-debian13` (Debian 13), with no OpenSSL either, as TLS is built into the binary, so image scanners have less to report. Run health checks with `kividb --ping` ([below](#health-checks)), not with a shell command.
- It binds to `* -::*` by default, every IPv4 and IPv6 address, as the other KiviDB servers do.

```bash
docker run -d --name kividb -p 6380:6380 \
  -v kividb-data:/home/kividb \
  ghcr.io/kividbio/kividb:v1.3.2 --requirepass "change-me" --aof --maxmemory 1gb
```

## Keeping data

Mount a volume on `/home/kividb`, writable by UID 1000, as above. Without one, the data is gone when the container is removed or recreated. With `--aof`, every write goes to the append-only file as well; without it, data is saved only by `SAVE`, `BGSAVE` and a clean stop. See [Persistence](persistence.md).

## Memory

Set [`maxmemory`](../reference/configuration.md#maxmemory) below the container's memory limit. The limit is on the process's resident memory, which is higher than the `used_memory` that `maxmemory` is compared with: at the limit, a few per cent higher (see [Memory](memory.md#setting-a-limit)). Leave a fifth or so between them, for the program itself and for what deletes have not yet given back. A server that reaches the container's limit is killed by the kernel, and loses what was not on disk. See [Memory](memory.md).

## Stopping cleanly

`docker stop` and Kubernetes send `SIGTERM`; the server then saves a snapshot and exits. From the moment it starts saving, it takes no new connections and runs no command, so every write it acknowledged is in the snapshot; clients waiting for a reply see their connection close. Before 1.2, connections already open went on running commands while the snapshot was written, and writes acknowledged then were not kept. If it is still saving when the grace period ends, it is killed, and the snapshot is not written. The grace period is 10 seconds in Docker and 30 in Kubernetes. A large dataset takes longer to save: give it time, with `docker stop -t 120`, `--stop-timeout`, or `terminationGracePeriodSeconds`.

## Health checks

The image has no shell, so a health check runs the server's own binary in exec form: `kividb --ping` connects, sends `PING`, and exits with 0 when the server answers `PONG`, and with 1 and a message on standard error when it cannot connect or is refused:

```
$ kividb --ping
PONG
$ kividb --ping-port 7399
kividb --ping: can't connect to 127.0.0.1:7399: Connection refused (os error 111)
```

It connects to `127.0.0.1` and port 6380; `--ping-host` and `--ping-port` change them. A server with a password is pinged with the password in the environment, `KIVIDB_PASSWORD` (and `KIVIDB_USER` for an ACL user): without it, `kividb --ping` exits with 1 and says `answered PING with: -NOAUTH Authentication required.`, and with a bad one `AUTH refused: WRONGPASS ...`. A replica whose link to its master is down, started with `replica-serve-stale-data no`, answers `MASTERDOWN`: `kividb --ping` exits with 0, as the server is up, and says on standard error that it is a replica whose link is down. While the server loads its data at startup it does not listen yet, so the check fails until it is ready: a large dataset can take minutes.

In Docker Compose:

```yaml
services:
  kividb:
    image: kividb/kividb:v1.3.2
    command: ["--requirepass", "change-me"]
    environment:
      KIVIDB_PASSWORD: change-me
    healthcheck:
      test: ["CMD", "kividb", "--ping"]
      interval: 5s
      timeout: 3s
      retries: 3
      start_period: 60s
```

Other checks come from outside, with a client:

- **Is it serving:** `PING`. While a replica loads its master's data, commands get `LOADING`.
- **Is a replica following:** `master_link_status:up` in `INFO replication`.

In Kubernetes, use exec probes with the same command, and give the load time with a startup probe, so that the liveness probe does not restart a server that is still loading:

```yaml
startupProbe:
  exec:
    command: ["kividb", "--ping"]
  periodSeconds: 5
  failureThreshold: 120   # up to 10 minutes to load
readinessProbe:
  exec:
    command: ["kividb", "--ping"]
  periodSeconds: 5
livenessProbe:
  exec:
    command: ["kividb", "--ping"]
  periodSeconds: 10
```

A `tcpSocket` probe on port 6380 works too, and tells only that the port is open. Set `KIVIDB_PASSWORD` in the container's environment from a Secret when the server has a password.

To use `redis-cli` against a container:

```bash
docker run --rm -it --network container:kividb redis redis-cli -p 6380 -a change-me
```

## io_uring

On Linux, KiviDB uses io_uring when the kernel allows it, which is faster, and Tokio otherwise. Docker's default seccomp profile blocks io_uring, and so does Kubernetes's `RuntimeDefault` profile, so there it uses Tokio. `--security-opt seccomp=unconfined` lets it use io_uring; understand what that allows before using it in production. [`io-model`](../reference/configuration.md#io-model) chooses one.

The calls to allow are `io_uring_setup`, `io_uring_enter` and `io_uring_register`: add them to a copy of Docker's default seccomp profile (`--security-opt seccomp=profile.json`), or use `--security-opt seccomp=unconfined`, which allows every call. To see which loop runs, read the start-up log line `I/O model      : io_uring` (or `tokio (io_uring unavailable)`), or `multiplexing_api` in `INFO server`: `io_uring`, or `epoll` for Tokio.

### Hundreds of busy connections on the Tokio loop

The Tokio loop is what runs where io_uring is not allowed. In 1.3.0 a worker with more than 256 ready connections served part of them again and again while the rest waited. Since 1.3.1 each ready connection has its turn in every round. One worker on one CPU of a Standard_D8s_v5, memtier_benchmark on the others, 100,000 keys of 100 B, snapshots off, the servers up side by side and measured in turn, medians of 5 runs of 2 s in December 2026; thousands of operations a second, p99 in ms:

| connections, pipeline | command | 1.3.0 | 1.3.1 | Redis 8.12.2 |
|---|---|---:|---:|---:|
| 50, 1 | `GET` | 142, 0.44 | **148**, 0.46 | 141, 0.71 |
| 50, 1 | `SET` | 139, 0.45 | **145**, 0.47 | 137, 0.73 |
| 50, 16 | `GET` | 1,018, 0.97 | **1,206**, 0.98 | 1,094, 1.13 |
| 50, 16 | `SET` | 873, 1.11 | **1,025**, 1.27 | 923, 1.29 |
| 500, 1 | `GET` | 134, 67 | **144**, 4.0 | 142, 6.3 |
| 500, 1 | `SET` | 131, 68 | 139, 4.1 | **142**, 5.0 |
| 500, 16 | `GET` | 962, 72 | **1,206**, 8.1 | 1,069, 11.8 |
| 500, 16 | `SET` | 827, 75 | **992**, 9.5 | 895, 13.6 |
| 1,000, 1 | `GET` | **134**, 166 | 130, 9.2 | 132, 10.2 |
| 1,000, 1 | `SET` | 131, 166 | 128, 9.3 | **132**, 12.4 |
| 1,000, 16 | `GET` | 959, 172 | **1,100**, 16.6 | 1,005, 26.4 |
| 1,000, 16 | `SET` | 839, 156 | **936**, 18.8 | 855, 29.3 |

Runs differ by up to about 10 %: at pipeline 1 with 500 connections or more, 1.3.1 and Redis are level. Two loads pay for the turns:

- **Two workers and 2,000 connections at pipeline 1:** `GET` is 4 to 10 % slower than on 1.3.0 and `SET` 5 to 8 %. The p99 is four to five times lower (47 to 11 ms for `GET`). A worker that serves 1,000 connections in turn finds less of each in its CPU's cache than one that serves 200 of them over and over.
- **One worker that 1,000 connections keep busy with pipelines:** the request of another client waits for a round of theirs. The median of its `PING` rises from 3.1 to 16.7 ms, and its p99 falls from 174 to 18 ms.

A server with one worker (`--threads 1`) writes the replies of the requests that were ready one after another once they have run, as Redis does. On both loops the keys of the next 16 requests of a pipeline are looked for ahead, so that a pipeline over a large keyspace does not wait for memory at each key. If you need the rate of such loads, give the server more worker threads or allow io_uring.

## CPU

The server starts a worker thread for each CPU it may use, less two, and uses all of them when there are fewer than four. On Linux, a container's CPU limit and a cpuset count as the CPUs it may use, and the log says at start-up how many it took (`Worker threads : 2 (auto: the available CPUs minus 2, all of them below 4)`). Set [`threads`](../reference/configuration.md#threads) to choose. [`worker-cpu-affinity auto`](../reference/configuration.md#worker-cpu-affinity) binds each worker to a CPU of its own; it is off by default and is read at start-up.

## Replicas and clusters in containers

The address a node is seen at from another container, or another pod, is not always the one to reach it at. Announce the one to use:

- a replica: [`replica-announced-port`](../reference/configuration.md#replica-announced-port), for the port its master lists;
- a cluster node: [`cluster-announce-ip`](../reference/configuration.md#cluster-announce-ip), or [`cluster-announce-hostname`](../reference/configuration.md#cluster-announce-hostname), and the ports. In Kubernetes, a StatefulSet's stable host names, with `cluster-preferred-endpoint-type hostname`, keep working when pods move.

Each cluster node keeps `nodes.conf` in its volume, with its ID and the cluster's shape; a node that loses it joins as a new node. See [Cluster](cluster.md).

## Kubernetes

[kividb-operator](https://github.com/kividbio/kividb-operator) runs KiviDB on Kubernetes: a master and replicas with failover, or a sharded cluster, with backups. Without it, run each server as a StatefulSet with a volume claim, a Service for clients, and the probes and grace period above.
