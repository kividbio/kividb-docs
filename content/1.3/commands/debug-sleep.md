---
title: "DEBUG SLEEP"
description: "Makes the worker thread that runs it sleep for seconds, which can have a fraction, such as 0.5."
version: "1.3"
command: "DEBUG SLEEP"
syntax: "DEBUG SLEEP seconds"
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
DEBUG SLEEP seconds
```

**Available since:** 1.2.1
<!-- generated: end -->
Makes the worker thread that runs it sleep for `seconds`, which can have a fraction, such as `0.5`. The clients that share that thread wait too; those of other threads do not. Use it to test timeouts and slow-command handling.

`COMMAND` lists the `DEBUG` subcommands since 1.2.1, so each has a page; `DEBUG SLEEP` itself is older. See [`DEBUG`](debug.md).

Since 1.3 it needs [`enable-debug-command`](../reference/configuration.md#enable-debug-command): with the default `no`, every `DEBUG` subcommand is refused with `ERR DEBUG command not allowed. If the enable-debug-command option is set to "local", you can run it from a local connection, otherwise you need to set this option in the configuration file, and then restart the server.`; `local` allows it from connections on the local machine and `yes` for all. The setting is read at start-up only (`CONFIG SET` refuses it), and inside `MULTI` the refusal discards the transaction. The examples run on a server started with `--enable-debug-command yes`. See [`DEBUG`](debug.md).

## Reply

`OK`, once the time has passed.

## Examples

```
> DEBUG SLEEP 0.5          (half a second later)
OK
> DEBUG SLEEP abc
(error) ERR value is not a valid float
> DEBUG SLEEP
(error) ERR unknown subcommand or wrong number of arguments for 'SLEEP'. Try DEBUG HELP.
```
