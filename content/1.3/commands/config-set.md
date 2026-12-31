---
title: "CONFIG SET"
description: "Changes settings, all or none of them: a value out of range, a setting that cannot change at runtime, or one named twice makes it an error that names it, and nothing changes."
version: "1.3"
command: "CONFIG SET"
syntax: "CONFIG SET param value [param value ...]"
group: "server"
since: "1.1.0"
history: []
container: "CONFIG"
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CONFIG SET param value [param value ...]
```

**Available since:** 1.1.0
<!-- generated: end -->
Changes settings, all or none of them: a value out of range, a setting that cannot change at runtime, or one named twice makes it an error that names it, and nothing changes.

A setting of Redis's that means nothing in KiviDB (`hz`, `timeout`, `tcp-keepalive`, the encodings, ...) is accepted and remembered, so that tools that set Redis's settings do not fail; [`CONFIG GET`](config-get.md) returns what was set. A name that is neither KiviDB's nor Redis's, a misspelt one among them, is refused, as in Redis, and so is a `cluster-*` name KiviDB does not have. A setting read only at startup (`threads`, `io-model`, `bind`, `dir`, `backupdirname`, `repl-replica-max-backlog-bytes`, ...) is refused, unless set to what it already is. [Configuration](../reference/configuration.md) lists the settings and which change at runtime.

The `CONFIG SET` that turns the slow log on is itself logged since 1.3.3, when its time reaches the new [`slowlog-log-slower-than`](../reference/configuration.md#slowlog-log-slower-than), as in Redis.

Before 1.2, any unknown name was accepted and remembered, and a setting read only at startup replied `OK` and did not change.

Some settings are read at start-up only, and `CONFIG SET` refuses them with `can't set immutable config`: among them `enable-debug-command`, `cluster-port`, `cluster-node-timeout`, `disable-thp`, `worker-cpu-affinity`, and `dbfilename` and `appendfilename` to anything but their one value (`dump.kdb` and `appendonly.aof`; `dump.rdb` is accepted for `dbfilename`). `rdbcompression`, `allocator-give-back`, `replica-serve-stale-data` (and its old name `slave-serve-stale-data`, which sets the same one), the `active-defrag-*` settings, `client-output-buffer-limit` (a class that is not `normal`, `replica` or `pubsub` is `Invalid client class specified in buffer limit configuration.`) and `cluster-announce-client-ipv4` and `-ipv6` change at run time. Setting `client-output-buffer-limit replica` sets `repl-replica-max-backlog-bytes` too. See [Configuration](../reference/configuration.md).

## Examples

```
> CONFIG SET maxmemory 100mb maxmemory-policy allkeys-lru
OK
> CONFIG GET maxmemory
1) "maxmemory"
2) "104857600"
> CONFIG SET bogus-name 1
(error) ERR Unknown option or number of arguments for CONFIG SET - 'bogus-name'
> CONFIG SET backupdirname x
(error) ERR CONFIG SET failed (possibly related to argument 'backupdirname') - can't set immutable config
> CONFIG SET rdbcompression maybe
(error) ERR CONFIG SET failed (possibly related to argument 'rdbcompression') - argument must be 'yes' or 'no'
> CONFIG SET active-defrag-slab-waste-percent 200
(error) ERR CONFIG SET failed (possibly related to argument 'active-defrag-slab-waste-percent') - argument must be between 0 and 100 inclusive
> CONFIG SET cluster-node-timeout 1000
(error) ERR CONFIG SET failed (possibly related to argument 'cluster-node-timeout') - can't set immutable config: KiviDB reads cluster-node-timeout only at startup; set it in the config file or with --cluster-node-timeout and restart
```
