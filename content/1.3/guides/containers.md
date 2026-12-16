---
title: "Docker and Kubernetes"
description: "Run KiviDB in containers: the image, keeping data, memory, stopping cleanly, health checks, io_uring, and Kubernetes."
version: "1.3"
weight: 170
---

The image is `ghcr.io/kividbio/kividb`, also on Docker Hub as `kividb/kividb`, for `amd64` and `arm64`; [Install](../get-started/install.md#docker) lists its tags. Pin a version tag, not `latest`.

The tags for 1.3.0 are `v1.3.0` (the default build, without Lua), `v1.3.0-lua`, `v1.3.0-tls` and `v1.3.0-full`, and `1.3`, which follows the latest 1.3 release; `latest` is the newest release. Each is built for `amd64` and `arm64`. `-lua` adds Lua scripting and functions, `-tls` adds TLS, and `-full` has both.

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
  ghcr.io/kividbio/kividb:v1.3.0 --requirepass "change-me" --aof --maxmemory 1gb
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
    image: kividb/kividb:v1.3.0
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

## CPU

The server starts a worker thread for each CPU it may use, less two, and uses all of them when there are fewer than four. On Linux, a container's CPU limit and a cpuset count as the CPUs it may use, and the log says at start-up how many it took (`Worker threads : 2 (auto: the available CPUs minus 2, all of them below 4)`). Set [`threads`](../reference/configuration.md#threads) to choose. [`worker-cpu-affinity auto`](../reference/configuration.md#worker-cpu-affinity) binds each worker to a CPU of its own; it is off by default and is read at start-up.

## Replicas and clusters in containers

The address a node is seen at from another container, or another pod, is not always the one to reach it at. Announce the one to use:

- a replica: [`replica-announced-port`](../reference/configuration.md#replica-announced-port), for the port its master lists;
- a cluster node: [`cluster-announce-ip`](../reference/configuration.md#cluster-announce-ip), or [`cluster-announce-hostname`](../reference/configuration.md#cluster-announce-hostname), and the ports. In Kubernetes, a StatefulSet's stable host names, with `cluster-preferred-endpoint-type hostname`, keep working when pods move.

Each cluster node keeps `nodes.conf` in its volume, with its ID and the cluster's shape; a node that loses it joins as a new node. See [Cluster](cluster.md).

## Kubernetes

[kividb-operator](https://github.com/kividbio/kividb-operator) runs KiviDB on Kubernetes: a master and replicas with failover, or a sharded cluster, with backups. Without it, run each server as a StatefulSet with a volume claim, a Service for clients, and the probes and grace period above.
