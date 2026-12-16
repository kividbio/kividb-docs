---
title: "BACKUP"
description: "Takes a consistent backup of the dataset while the server keeps serving: a snapshot as of the start, then the writes that follow, up to the moment it is sealed."
version: "1.3"
command: "BACKUP"
syntax: "BACKUP"
group: "other"
since: "1.1.0"
arity: -1
flags: ["admin"]
acl_categories: ["admin", "dangerous", "slow"]
history: [{"release": "1.2.1", "change": "acl categories: removed server"}]
subcommands: ["BACKUP ABORT", "BACKUP CLEANUP", "BACKUP HELP", "BACKUP LIST", "BACKUP SEAL", "BACKUP START", "BACKUP STATUS"]
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
BACKUP
```

**Available since:** 1.1.0 · **ACL categories:** `@admin`, `@dangerous`, `@slow`

Subcommands: [BACKUP ABORT](backup-abort.md), [BACKUP CLEANUP](backup-cleanup.md), [BACKUP HELP](backup-help.md), [BACKUP LIST](backup-list.md), [BACKUP SEAL](backup-seal.md), [BACKUP START](backup-start.md), [BACKUP STATUS](backup-status.md)

**History:**

- 1.2.1: acl categories: removed server
<!-- generated: end -->
Takes a consistent backup of the dataset while the server keeps serving: a snapshot as of the start, then the writes that follow, up to the moment it is sealed. KiviDB's own command. See its subcommands.

A sealed backup is three files in the backup directory, `backupdir` under the working directory unless `backupdirname` says otherwise: `appendonly.aof.N.base.kdb`, `appendonly.aof.N.incr.aof` and `appendonly.aof.manifest`. Restoring it gives the dataset as it was when it was sealed, not when it started, so the nodes of a cluster can each start a backup in turn and then be sealed together. It works with the AOF on or off, on a master or a replica.

To start a server from a backup:

```bash
kividb --preload-file aof:/path/to/appendonly.aof.manifest   # a sealed backup
kividb --preload-file rdb:/path/to/dump.kdb                  # a single snapshot
```

The file given is loaded instead of the usual `dump.kdb` and `appendonly.aof`; one that cannot be loaded stops the server. `backup-sealed-ttl` removes a sealed backup after that many seconds; `0`, the default, keeps it.

The base snapshot is written in the form [`rdbcompression`](../reference/configuration.md#rdbcompression) says: plain by default, so that KiviDB 1.2 can read it, and compressed with `yes`, which 1.2.2 and earlier refuse (`kividb kdb-decompress` converts a file back). The HNSW graphs of vector indexes are not in the base; they are built again in the background after the restore.
