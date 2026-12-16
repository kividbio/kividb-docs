---
title: "DEBUG PROTOCOL"
description: "Replies with a value of the RESP type named: string, integer, double, bignum, null, array, set, map, attrib, push, verbatim, true or false."
version: "1.3"
command: "DEBUG PROTOCOL"
syntax: "DEBUG PROTOCOL type"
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
DEBUG PROTOCOL type
```

**Available since:** 1.2.1
<!-- generated: end -->
Replies with a value of the RESP type named: `string`, `integer`, `double`, `bignum`, `null`, `array`, `set`, `map`, `attrib`, `push`, `verbatim`, `true` or `false`. Use it to test how a client reads each type; the RESP3 types reach a RESP2 client in their RESP2 form.

`COMMAND` lists the `DEBUG` subcommands since 1.2.1, so each has a page; `DEBUG PROTOCOL` itself is older. See [`DEBUG`](debug.md).

Since 1.3 it needs [`enable-debug-command`](../reference/configuration.md#enable-debug-command): with the default `no`, every `DEBUG` subcommand is refused with `ERR DEBUG command not allowed. If the enable-debug-command option is set to "local", you can run it from a local connection, otherwise you need to set this option in the configuration file, and then restart the server.`; `local` allows it from connections on the local machine and `yes` for all. The setting is read at start-up only (`CONFIG SET` refuses it), and inside `MULTI` the refusal discards the transaction. The examples run on a server started with `--enable-debug-command yes`. See [`DEBUG`](debug.md).

## Reply

A value of that type, or an error for a type it does not know.

## Examples

With RESP3:

```
> DEBUG PROTOCOL double
(double) 3.141
> DEBUG PROTOCOL bignum
(big number) 1234567999999999999999999999999999999
> DEBUG PROTOCOL true
(true)
> DEBUG PROTOCOL foo
(error) Wrong protocol type name. Please use one of the following: string|integer|double|bignum|null|array|set|map|attrib|push|verbatim|true|false
```
