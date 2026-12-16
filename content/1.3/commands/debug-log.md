---
title: "DEBUG LOG"
description: "Writes message to the server's log, at the WARN level, as DEBUG LOG: <message>."
version: "1.3"
command: "DEBUG LOG"
syntax: "DEBUG LOG message"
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
DEBUG LOG message
```

**Available since:** 1.2.1
<!-- generated: end -->
Writes `message` to the server's log, at the `WARN` level, as `DEBUG LOG: <message>`. Test suites use it to mark where a test starts in the log. Since 1.2.1; before, it replied `OK` and wrote nothing. See [`DEBUG`](debug.md).

Since 1.3 it needs [`enable-debug-command`](../reference/configuration.md#enable-debug-command): with the default `no`, every `DEBUG` subcommand is refused with `ERR DEBUG command not allowed. If the enable-debug-command option is set to "local", you can run it from a local connection, otherwise you need to set this option in the configuration file, and then restart the server.`; `local` allows it from connections on the local machine and `yes` for all. The setting is read at start-up only (`CONFIG SET` refuses it), and inside `MULTI` the refusal discards the transaction. The examples run on a server started with `--enable-debug-command yes`. See [`DEBUG`](debug.md).

## Reply

`OK`.

## Examples

```
> DEBUG LOG test-42-starts
OK
```

In the log:

```
2026-11-12T10:36:24.063Z 11532 [WARN] DEBUG LOG: test-42-starts
```
