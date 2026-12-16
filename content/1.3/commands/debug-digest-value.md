---
title: "DEBUG DIGEST-VALUE"
description: "For each key, a digest of its value in 40 hexadecimal digits, or 40 zeros for a key that is not there, as in Redis."
version: "1.3"
command: "DEBUG DIGEST-VALUE"
syntax: "DEBUG DIGEST-VALUE key [key ...]"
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
DEBUG DIGEST-VALUE key [key ...]
```

**Available since:** 1.2.1
<!-- generated: end -->
For each key, a digest of its value in 40 hexadecimal digits, or 40 zeros for a key that is not there, as in Redis. Two keys with the same value of the same type have the same digest, whatever their names. `redis-cli --cluster fix` compares the copies of a key it finds on two nodes with it.

`COMMAND` lists the `DEBUG` subcommands since 1.2.1, so each has a page; `DEBUG DIGEST-VALUE` itself is since 1.2.0, when it replaced an `OK` that did nothing. Since 1.2.1 it takes a key of any bytes. See [`DEBUG`](debug.md).

The digest of a hash with field times to live, and of a stream, is the same after a restart and after a replay of the append-only file as before them, since 1.3: both were digested as laid out in a snapshot, which writes the field deadlines and the stream's blocks differently from the log. A master and its replica hold the same digest while entries released by `XNACK` are pending.

Since 1.3 it needs [`enable-debug-command`](../reference/configuration.md#enable-debug-command): with the default `no`, every `DEBUG` subcommand is refused with `ERR DEBUG command not allowed. If the enable-debug-command option is set to "local", you can run it from a local connection, otherwise you need to set this option in the configuration file, and then restart the server.`; `local` allows it from connections on the local machine and `yes` for all. The setting is read at start-up only (`CONFIG SET` refuses it), and inside `MULTI` the refusal discards the transaction. The examples run on a server started with `--enable-debug-command yes`. See [`DEBUG`](debug.md).

## Reply

An array of digests, one for each key, in the order given.

## Examples

```
> SET k v
OK
> DEBUG DIGEST-VALUE k nokey
1) "00000000bf043f6d6fecb329f8d67d15e882c12b"
2) "0000000000000000000000000000000000000000"
```
