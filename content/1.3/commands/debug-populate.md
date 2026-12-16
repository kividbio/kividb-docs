---
title: "DEBUG POPULATE"
description: "Makes count string keys, prefix:0, prefix:1 and on (key:0 and on without a prefix), holding value:0, value:1 and on, cut or padded with zero bytes to size bytes when size is given."
version: "1.3"
command: "DEBUG POPULATE"
syntax: "DEBUG POPULATE count [prefix] [size]"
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
DEBUG POPULATE count [prefix] [size]
```

**Available since:** 1.2.1
<!-- generated: end -->
Makes `count` string keys, `prefix:0`, `prefix:1` and on (`key:0` and on without a prefix), holding `value:0`, `value:1` and on, cut or padded with zero bytes to `size` bytes when `size` is given. A key that is there already is left as it is. Use it to fill a test server quickly.

`COMMAND` lists the `DEBUG` subcommands since 1.2.1, so each has a page; `DEBUG POPULATE` itself makes keys since 1.2. See [`DEBUG`](debug.md).

Since 1.3 it needs [`enable-debug-command`](../reference/configuration.md#enable-debug-command): with the default `no`, every `DEBUG` subcommand is refused with `ERR DEBUG command not allowed. If the enable-debug-command option is set to "local", you can run it from a local connection, otherwise you need to set this option in the configuration file, and then restart the server.`; `local` allows it from connections on the local machine and `yes` for all. The setting is read at start-up only (`CONFIG SET` refuses it), and inside `MULTI` the refusal discards the transaction. The examples run on a server started with `--enable-debug-command yes`. See [`DEBUG`](debug.md).

## Reply

`OK`.

## Examples

```
> DEBUG POPULATE 2
OK
> GET key:0
"value:0"
> DEBUG POPULATE 1 p 12
OK
> STRLEN p:0
(integer) 12
```
