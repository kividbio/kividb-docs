---
title: "DEBUG SET-ACTIVE-EXPIRE"
description: "DEBUG SET-ACTIVE-EXPIRE 0 stops the background expiry of keys and hash fields, and DEBUG SET-ACTIVE-EXPIRE 1 starts it again."
version: "1.3"
command: "DEBUG SET-ACTIVE-EXPIRE"
syntax: "DEBUG SET-ACTIVE-EXPIRE 0|1"
group: "server"
since: "1.2.1"
history: []
container: "DEBUG"
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
DEBUG SET-ACTIVE-EXPIRE 0|1
```

**Available since:** 1.2.1
<!-- generated: end -->
`DEBUG SET-ACTIVE-EXPIRE 0` stops the background expiry of keys and hash fields, and `DEBUG SET-ACTIVE-EXPIRE 1` starts it again. While it is stopped, a key or field past its time still goes when a command reads it, and counts in `DBSIZE` and `INFO keyspace` until then. It applies to the whole server, and is on again after a restart. Since 1.2.1; before, it replied `OK` and did nothing. See [`DEBUG`](debug.md).

Since 1.3 it needs [`enable-debug-command`](../reference/configuration.md#enable-debug-command): with the default `no`, every `DEBUG` subcommand is refused with `ERR DEBUG command not allowed. If the enable-debug-command option is set to "local", you can run it from a local connection, otherwise you need to set this option in the configuration file, and then restart the server.`; `local` allows it from connections on the local machine and `yes` for all. The setting is read at start-up only (`CONFIG SET` refuses it), and inside `MULTI` the refusal discards the transaction. The examples run on a server started with `--enable-debug-command yes`. See [`DEBUG`](debug.md).

## Reply

`OK`.

## Examples

```
> DEBUG SET-ACTIVE-EXPIRE 0
OK
> SET e1 v PX 100
OK
```

Half a second later:

```
> INFO keyspace
# Keyspace
db0:keys=1,expires=1,avg_ttl=0
> EXISTS e1
(integer) 0
> DEBUG SET-ACTIVE-EXPIRE 1
OK
```
