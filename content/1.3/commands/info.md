---
title: "INFO"
description: "Returns information and statistics about the server, as field:value lines in sections."
version: "1.3"
command: "INFO"
syntax: "INFO [section [section ...]]"
group: "server"
since: "1.1.0"
arity: -1
flags: []
acl_categories: ["dangerous", "slow"]
history: [{"release": "1.2.1", "change": "acl categories: removed server"}]
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
INFO [section [section ...]]
```

**Available since:** 1.1.0 · **ACL categories:** `@dangerous`, `@slow`

**History:**

- 1.2.1: acl categories: removed server
<!-- generated: end -->
Returns information and statistics about the server, as `field:value` lines in sections. With no section, the default ones, which leave out `commandstats`, `latencystats` and `keysizes`; with `all` or `everything`, all of them.

Sections include `server`, `clients`, `memory`, `persistence`, `stats`, `replication`, `cpu`, `modules`, `commandstats`, `latencystats`, `errorstats`, `cluster`, `keyspace` and `keysizes`. `commandstats` gives each command's calls, time and failures, with Redis 8.8's slow-log fields. `latencystats` gives percentiles of each command's run time. `memory` gives `used_memory`, which `maxmemory` is compared with, `used_memory_rss`, and `mem_fragmentation_ratio`, the one over the other. `keysizes` looks at every key: asked for by name, it counts them each time; in `INFO all` or `everything`, it gives a count up to 10 seconds old, unless the keyspace is small: since 1.3.3, where the hash tables of the keys have 32,768 buckets or fewer in all (about as many keys), `INFO all` and `INFO everything` count each time too.

Before 1.2, `total_commands_processed`, `keyspace_hits` and `keyspace_misses` stayed `0` on a quiet server, `total_reads_processed` and `total_writes_processed` were always `0`, and `mem_fragmentation_ratio` was the process's virtual size over its resident size. In a cluster, `replication` on a master that came back without its data has `master_lost_dataset:1`, until a replica has taken over: see [Cluster](../guides/cluster.md#a-master-back-without-its-data).

1.3 adds these fields, among others: in `clients`, `client_recent_max_input_buffer` and `client_recent_max_output_buffer`; in `stats`, `client_query_buffer_limit_disconnections`, `client_output_buffer_limit_disconnections`, `evicted_clients`, `acl_access_denied_auth`, `acl_access_denied_cmd`, `acl_access_denied_key`, `acl_access_denied_channel`, `total_net_repl_input_bytes`, `total_net_repl_output_bytes`, `expire_cycle_cpu_milliseconds`, `expired_time_cap_reached_count`, `expired_stale_perc`, `expired_keys_active`, `oom_refused_queues_behind` and the `scripts_*` counters; in `persistence`, `rdb_current_bgsave_time_sec`, `aof_current_rewrite_time_sec`, `rdb_last_save_raw_size`, `rdb_last_save_stored_size`, `aof_buffer_length` and `aof_last_write_status`; in `memory`, `mem_total_replication_buffers`, `value_slab_full_free_bytes`, `value_slab_pool_bytes`, `active_defrag_passes`, `active_defrag_slabs_emptied`, `active_defrag_last_pass_ms`, `allocator_trims` and `allocator_trims_skipped_busy`; in `server`, `valkey_version` (`9.0.1`), `kividb_version` and `kividb_variant` (`default`, `lua`, `tls` or `full`); in `replication`, `queued=` on each replica's line on a master; and in `cluster`, `cluster_orphan_slots`, `cluster_orphan_keys` and `cluster_import_cleanup_slots`. `latest_fork_usec` is always `0`: a save runs in the server process, and nothing is forked. [Monitoring](../guides/monitoring.md#new-fields-in-13) says what each reports.

See [Monitoring](../guides/monitoring.md) for the fields worth watching.

## Examples

```
> INFO commandstats
# Commandstats
cmdstat_get:calls=3,usec=59,usec_per_call=19.67,rejected_calls=0,failed_calls=0
...
```

With a snapshot compressed ([`rdbcompression yes`](../reference/configuration.md#rdbcompression)), `INFO persistence` shows both sizes of the last one:

```
> INFO persistence
...
rdb_last_save_raw_size:14177856
rdb_last_save_stored_size:1410310
...
```
