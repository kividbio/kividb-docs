---
title: "Monitoring"
description: "Watch a KiviDB server: INFO, command statistics, the slow log and latency monitor, clients, hot keys, logs, and health checks."
version: "1.3"
weight: 160
---

KiviDB reports on itself as Redis does: `INFO`, the slow log, the latency monitor, `CLIENT LIST`, `MONITOR`. Most of it means what it means in Redis. Where it does not, this page says so.

## INFO

[`INFO`](../commands/info.md) returns sections of `field:value` lines. With no argument, every section but `commandstats`, `latencystats` and `keysizes`; `INFO all` adds them. `keysizes` looks at every key: `INFO keysizes` counts them each time, while `INFO all` and `INFO everything` give a count up to 10 seconds old, so that a scraper pays for one pass over the keys every 10 seconds at most. Since 1.3.3, where the keyspace is small (hash tables of 32,768 buckets or fewer in all, about as many keys), `INFO all` and `INFO everything` count each time as well: the pass takes under a millisecond. Since 1.2.1 that count runs on a thread of its own, and `INFO all` returns the last one without waiting for it, unless it is more than 20 seconds old; and `INFO` works out `avg_ttl` from running sums, so it does not hold up writes on a server with many keys that have a time to live: about 0.1 ms with 5 million of them, against 55 ms in 1.2.0.

What to watch:

| Field | Section | Means |
|---|---|---|
| `used_memory`, `maxmemory` | memory | Memory in use, and the limit it is compared with. See [Memory](memory.md). |
| `used_memory_rss` | memory | Memory the system gives the process. |
| `mem_fragmentation_ratio` | memory | `used_memory_rss` over `used_memory`. |
| `connected_clients`, `blocked_clients` | clients | Clients connected, and waiting on a blocking command (`WAIT` included). Since 1.2.1, replicas' replication links are not counted in `connected_clients`, as in Redis. |
| `total_commands_processed`, `instantaneous_ops_per_sec` | stats | Commands run, in all and a second. |
| `keyspace_hits`, `keyspace_misses` | stats | Reads that found their key, and that did not. |
| `evicted_keys`, `expired_keys` | stats | Keys deleted at the memory limit, and on expiry. |
| `total_error_replies` | stats | Errors returned; `INFO errorstats` breaks them down. |
| `role`, `connected_slaves`, `slaveN` | replication | The server's role, and each replica's state, offset and lag. |
| `master_link_status` | replication | On a replica: `up` while it follows its master. |
| `rdb_changes_since_last_save`, `aof_last_write_status` | persistence | Writes not yet in a snapshot; whether the append-only file can be written. Since 1.2.1, a write that changed nothing is not counted. |
| `aof_superseded_files`, `aof_superseded_bytes` | persistence | Since 1.2.1: logs kept aside in the data directory, never replayed and never removed by the server. Above 0, check them and remove them: see [Persistence](persistence.md#logs-kept-aside). |
| `active_defrag_panics`, `active_defrag_disabled_by_panics` | memory | Since 1.2.1: active defrag passes that panicked, and `1` once active defrag has turned itself off after 5 in a row. A pass that panics is logged at `ERROR`; report it. `CONFIG SET activedefrag yes` turns it back on. |
| `slave_priority`, `replica_announced` | replication | On a replica: what Redis Sentinel reads to choose one to promote and to list it. Since 1.2.1 they report [`replica-priority`](../reference/configuration.md#replica-priority) and [`replica-announced`](../reference/configuration.md#replica-announced). |
| `db0:keys=...,expires=...` | keyspace | Keys, and keys with a time to live, in each database. |
| `valkey_version`, `kividb_version`, `kividb_variant` | server | The Valkey release KiviDB answers as (`9.0.1`), for clients that check it; its own release; and its build: `default`, `lua`, `tls` or `full`. |
| `latest_fork_usec` | stats | Always `0`: a save and a checkpoint run in the server process, and nothing is forked. |

### Command statistics

`INFO commandstats` has, for each command that has run, its calls, the microseconds spent in it, and how many were refused or failed. It is exact, and the best measure of what the server does. Since 1.2.1 it counts `WATCH`, `UNWATCH`, `HELLO`, `DISCARD`, `RESET` and `AUTH` too, which it left out:

```
cmdstat_get:calls=3,usec=59,usec_per_call=19.67,rejected_calls=0,failed_calls=0
```

[`LATENCY HISTOGRAM`](../commands/latency-histogram.md) gives each command's run times in buckets of powers of two microseconds.

`INFO latencystats` gives percentiles of each command's run time, from the same histogram, so each is a power of two. `latency-tracking-info-percentiles` chooses them (`50 99 99.9`):

```
latency_percentiles_usec_get:p50=2.000,p99=16.000,p99.9=128.000
```

At most [`maxclients`](../reference/configuration.md#maxclients) clients (10000) are connected at once, plaintext and TLS together; one more is refused with `ERR max number of clients reached`, and logged (`{n} clients connected (maxclients); closing new connections`, at most every 10 seconds). Before 1.1.3, `maxclients` changed nothing. `rejected_connections` in `INFO stats` counts the connections refused at `maxclients`, since 1.2; in 1.1 it stayed `0`.

Before 1.2, `total_commands_processed`, `keyspace_hits` and `keyspace_misses` stayed `0` on a quiet server, `INFO latencystats` was empty, `instantaneous_input_kbps` and `instantaneous_output_kbps` were `0`, and `mem_fragmentation_ratio` was the process's virtual size over its resident size.

## The slow log

The [slow log](../commands/slowlog.md) keeps the commands that took longer than [`slowlog-log-slower-than`](../reference/configuration.md#slowlog-log-slower-than) microseconds to run: how long, when, their arguments, and the client. **It is off by default**, where Redis logs commands over 10 milliseconds:

```
> CONFIG SET slowlog-log-slower-than 10000
OK
> SLOWLOG GET 2
1) 1) (integer) 4
   2) (integer) 1792968520
   3) (integer) 50211
   4) 1) "DEBUG"
      2) "SLEEP"
      3) "0.05"
   5) "127.0.0.1:53039"
   6) ""
   7) (integer) 3
   8) (integer) 0
```

Since 1.3.3 an entry has eight elements: the last is the command's CPU time in microseconds, which is always `0` because KiviDB does not measure it. The time is how long the command ran, not how long it waited to run or to be read. [`slowlog-max-len`](../reference/configuration.md#slowlog-max-len) entries are kept (128). `INFO stats` counts them all, in `slowlog_commands_count` and `slowlog_commands_time_ms_sum`.

## The latency monitor

The [latency monitor](../commands/latency.md) records, for each kind of event, the times one took at least `latency-monitor-threshold` milliseconds: `command` for commands, `fast-command` for those Redis flags `fast` (`GET`, `INCR`, …), `expire-cycle` for the expiry of keys in the background. The threshold is `0` by default, which records nothing, as in Redis. [`LATENCY LATEST`](../commands/latency-latest.md), [`HISTORY`](../commands/latency-history.md) and [`GRAPH`](../commands/latency-graph.md) show what it recorded:

```
> CONFIG SET latency-monitor-threshold 100
OK
> DEBUG SLEEP 0.25
OK
> DEBUG SLEEP 0.15
OK
> LATENCY LATEST
1) 1) "command"
   2) (integer) 1793114673
   3) (integer) 150
   4) (integer) 250
```

For each event: its name, when it last happened, how long it took then, and the longest recorded, in milliseconds.

Before 1.2, commands were recorded when they were slower than `slowlog-log-slower-than`, so with the slow log off none were, and `LATENCY LATEST` left out the longest.

## Clients

[`CLIENT LIST`](../commands/client-list.md) gives a line for each client: its address, user, name and library, how long it has been connected and idle, its last command, the bytes it sent and was sent, its subscriptions, the commands it has queued in a transaction (`multi`, `-1` outside one), the keys it watches (`watch`), and its query buffer (`qbuf`, `tot-mem`). The output buffer of a client is real, as the [`client-output-buffer-limit`](../reference/configuration.md#client-output-buffer-limit) of its class applies to it: `omem` is what waits for it, and `obl` and `oll` are its parts. `fd` and `argv-mem` are always `0`. Before 1.2, `multi`, `watch` and `tot-mem` were always `-1`, `0` and `0`.

`INFO clients` gives `clients_in_timeout_table`, the clients blocked with a timeout, and `INFO memory` gives `mem_clients_normal` and `mem_clients_slaves`, what their query buffers hold.

## Watching commands

[`MONITOR`](../commands/monitor.md) streams every command the server runs, from every client. It costs nothing while no client monitors, and on every command while one does; a monitor that cannot keep up misses lines. Use it to look, not to record.

[`HOTKEYS`](../commands/hotkeys.md) (Redis 8.6) finds the keys that take the most time, or the most bytes, for a while:

```
> HOTKEYS START METRICS 1 CPU DURATION 60
OK
> HOTKEYS GET
...
```

## Logs

The server logs to standard error, or to [`logfile`](../reference/configuration.md#logfile), at [`loglevel`](../reference/configuration.md#loglevel) (`notice` by default), as text or, with [`log-format json`](../reference/configuration.md#log-format), an object a line:

```
2026-10-26T00:35:42.302Z 1 [INFO] Replication: Full resync from 61e79e2630762b957874ceb65427a66fd61fd474 offset=0
```

At `notice` it logs startup and shutdown, every `CONFIG SET` (with secrets hidden), replication and cluster changes, slot migrations and how long writes were paused for them, and warnings: memory over the limit (at most once a minute), a script running long, a failure to write the append-only file. The log file is opened once: rotate it by copying and truncating it.

## Health checks

- **From the host or the container:** `kividb --ping`, which sends `PING` and exits with 0 on `PONG`. A replica that is up and whose link to its master is down, with [`replica-serve-stale-data no`](../reference/configuration.md#replica-serve-stale-data), answers `MASTERDOWN`: `kividb --ping` still exits with 0 and says so on standard error. See [Docker and Kubernetes](containers.md#health-checks).
- **Up:** a TCP connection to the port. The server listens only once its data is loaded, so a check that fails at startup can be a server loading a large dataset.
- **Serving:** `PING` answers `PONG`. A replica loading its master's data answers `LOADING` to most commands.
- **Replica following:** `master_link_status:up`, and its offset near its master's, in `INFO replication`; `ROLE` gives the same.
- **Cluster:** `cluster_state:ok` in [`CLUSTER INFO`](../commands/cluster-info.md); `cluster_orphan_slots` above 0 means the node holds keys of slots it does not serve ([Cluster](cluster.md#slots-a-node-holds-keys-of-and-does-not-serve)).
- **Sentinel:** `SENTINEL MASTERS` and `SENTINEL REPLICAS` on a Sentinel show what it sees of the nodes. See [Sentinel](sentinel.md).

## New fields in 1.3

`INFO` has Redis 8.10's sections and fields, and these as well. Some are the fields that [redis_exporter](#prometheus-and-grafana) reads.

| Section | Field | What it reports |
|---|---|---|
| `clients` | `client_recent_max_input_buffer`, `client_recent_max_output_buffer` | The largest query buffer, and the most output waiting to be written, of one client among those connected when `INFO` runs. Redis reports the largest over the last few seconds; KiviDB reports the clients as they are. |
| `stats` | `client_query_buffer_limit_disconnections`, `client_output_buffer_limit_disconnections` | Clients closed for sending more than `client-query-buffer-limit` allows, and for holding more output than `client-output-buffer-limit` allows. |
| `stats` | `evicted_clients` | Always `0`: `maxmemory-clients` is accepted and kept, and no client is evicted for it. |
| `stats` | `acl_access_denied_auth`, `_cmd`, `_key`, `_channel` | A failed `AUTH`, and a command, key or channel the user's rules refuse: the refusals `ACL LOG` lists, counted whether or not `acllog-max-len` keeps entries. |
| `stats` | `total_net_repl_input_bytes`, `total_net_repl_output_bytes` | Bytes a replica received from its master, and bytes a master sent to its replicas, full syncs included. |
| `stats` | `expire_cycle_cpu_milliseconds`, `expired_time_cap_reached_count`, `expired_stale_perc` | The time the background expiry's cycles have taken, the cycles that stopped because their time was up, and a moving average of the share of the keys a cycle looked at that were past their time. |
| `stats` | `expired_keys_active` | Of `expired_keys`, those the background expiry removed, not a read that found them past their time. |
| `stats` | `oom_refused_queues_behind` | The writes refused with `OOM` while the queues for the append-only file and the replicas were over their cap. See [Memory](memory.md#what-is-counted). |
| `stats` | `scripts_*` | Counters of the scripts the server has run. |
| `persistence` | `rdb_current_bgsave_time_sec`, `aof_current_rewrite_time_sec` | Whole seconds the `BGSAVE` or the checkpoint running now has taken, `-1` when none runs. |
| `persistence` | `rdb_last_save_raw_size`, `rdb_last_save_stored_size` | The size of the last snapshot's image, and of the file written: the two differ with [`rdbcompression yes`](persistence.md#compressed-snapshots). |
| `persistence` | `aof_buffer_length`, `aof_last_write_status` | Writes on their way to the append-only file, and whether the file can be written. |
| `memory` | `mem_total_replication_buffers`, `mem_aof_buffer`, `mem_not_counted_for_evict` | The bytes the replication hub holds, the writes on their way to the append-only file, and what `maxmemory` leaves out of its count. See [Memory](memory.md#what-is-counted). |
| `memory` | `value_slab_bytes`, `value_slab_live_bytes`, `value_slab_full_free_bytes`, `value_slab_pool_bytes` | The slabs that hold values and collections, and what active defrag can get back from them. |
| `memory` | `active_defrag_passes`, `active_defrag_slabs_emptied`, `active_defrag_last_pass_ms` | Active defrag's passes, the slabs they emptied, and the time of the last pass. See [Memory](memory.md#what-deleting-gives-back). |
| `memory` | `allocator_trims`, `allocator_trims_skipped_busy` | Times free memory was given back to the system once what is allocated had fallen, and times that was put off because the server was busy. |
| `replication` | `slaveN:...,queued=<bytes>` | On a master, each replica's line has the bytes of the stream waiting to be sent to it. |
| `replication` | `replica_full_sync_guard`, `replica_full_syncs_refused`, `replica_last_sync_refusal` | On a replica: the `replica-full-sync-guard` setting, how many full syncs it has refused, and why it refused the last one. |
| `cluster` | `cluster_orphan_slots`, `cluster_orphan_keys`, `cluster_import_cleanup_slots` | The slots this master holds keys of but does not serve, those keys, and the slots whose keys from an import that did not finish the promoted node still has to delete. See [Cluster](cluster.md#slots-a-node-holds-keys-of-and-does-not-serve). |

`CONFIG RESETSTAT` clears the counters. The cluster fields are reported when `cluster-enabled yes`.

## Prometheus and Grafana

KiviDB has no metrics endpoint of its own. [redis_exporter](https://github.com/oliver006/redis_exporter) reads its `INFO` and `LATENCY LATEST` like Redis's, and serves them to Prometheus. `INFO all` is cheap enough to scrape every few seconds: its `keysizes` section is counted once every 10 seconds at most, except in a small keyspace (since 1.3.3: see [INFO](#info)). Run one exporter next to each node:

```bash
docker run -d --network host -e REDIS_ADDR=redis://127.0.0.1:6380 \
  -e REDIS_PASSWORD_FILE=/run/secrets/kividb-password.json \
  -v /etc/kividb/kividb-password.json:/run/secrets/kividb-password.json:ro \
  oliver006/redis_exporter:v1.66.0
```

The password file maps each address to its password: `{"redis://127.0.0.1:6380": "change-me"}`. The exporter serves on port 9121, and Prometheus scrapes it:

```yaml
scrape_configs:
  - job_name: kividb
    static_configs:
      - targets: ["10.0.0.1:9121", "10.0.0.2:9121"]
```

On Kubernetes with the [kividb-operator](https://github.com/kividbio/kividb-operator), set `spec.monitoring.enabled: true` on the `KividbCluster`: the operator adds the exporter to each pod, and the chart's `ServiceMonitor` (`metrics.serviceMonitor.enabled`) has Prometheus scrape it.

From 1.3.0 the exporter reports 130 of the 164 metrics it reports for Redis 8.10.3. The other 34 have no `INFO` field in KiviDB: among them pub/sub channel and pattern counts, watched keys, the allocator's fragmentation figures, Lua memory and the I/O thread figures. The exporter knows only Redis's `INFO` fields, so it leaves out the ones KiviDB adds (`kividb_version`, `kividb_variant` and the rest): read those with `INFO` directly.

### The dashboard

The Grafana dashboard [`kividb.json`](https://github.com/kividbio/kividb/blob/v1.3.3/examples/monitoring/grafana/dashboards/kividb.json) shows these metrics. Import it (Dashboards, New, Import) and pick your Prometheus data source. It has:

- **Overview:** up, uptime, role, clients, keys, memory and hit ratio, per node;
- **Commands:** commands per second, in all and by command, mean time per call, p99 latency, errors by type, failed and rejected calls;
- **Memory and keys:** used memory and RSS against `maxmemory`, keys by database, expired and evicted keys;
- **Clients and network:** connected and blocked clients, connections accepted and rejected, bytes in and out;
- **Persistence and replication:** time since the last save and its result, the append-only file, each replica's link, connected replicas and their lag.

To try it, [`examples/monitoring`](https://github.com/kividbio/kividb/tree/v1.3.3/examples/monitoring) runs a master and a replica (`kividb/kividb:v1.3.3`), an exporter for each (redis_exporter v1.66.0), Prometheus and Grafana:

```bash
cd examples/monitoring
docker compose --profile load up -d    # Grafana on http://localhost:3000
docker compose --profile load down     # when done
```

The `load` profile runs `redis-benchmark` against the master, so the graphs move; it runs flat out until it is stopped. The ports are published on localhost only, and Grafana lets anyone in as a viewer.

### Alerts worth having

| Alert | Expression |
|---|---|
| A node is down | `redis_up == 0` |
| A replica's link to its master is down | `redis_master_link_up == 0` |
| The last save failed | `redis_rdb_last_bgsave_status == 0` |
| Memory close to `maxmemory` | `redis_memory_used_bytes / redis_memory_max_bytes > 0.9 and redis_memory_max_bytes > 0` |
| Connections refused at `maxclients` | `increase(redis_rejected_connections_total[5m]) > 0` |
