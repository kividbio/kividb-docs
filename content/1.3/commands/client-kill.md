---
title: "CLIENT KILL"
description: "Closes connections."
version: "1.3"
command: "CLIENT KILL"
syntax: "CLIENT KILL ip:port | CLIENT KILL [ID id] [TYPE type] [USER username] [ADDR ip:port] [LADDR ip:port] [SKIPME yes|no] [MAXAGE seconds]"
group: "server"
since: "1.1.0"
history: []
container: "CLIENT"
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CLIENT KILL ip:port | CLIENT KILL [ID id] [TYPE type] [USER username] [ADDR ip:port] [LADDR ip:port] [SKIPME yes|no] [MAXAGE seconds]
```

**Available since:** 1.1.0
<!-- generated: end -->
Closes connections. `CLIENT KILL ip:port` closes the one from that address. `CLIENT KILL` with filters closes every one that matches them: `ID`, `TYPE`, `USER`, `ADDR`, `LADDR`, `SKIPME` and `MAXAGE`, as for [`CLIENT LIST`](client-list.md). `SKIPME` is `yes` by default; with `no`, the connection sending it is closed too, after its reply. Closed connections get no reply.

On Linux, since 1.3.3, the server ends a killed connection before it answers the `CLIENT KILL`, as Redis does. Whoever reads the answer finds the connection closed, so a client such as phpredis, which looks at its socket before it uses it, sees at once that it has to connect again. A connection that kills itself, and a replica's link, end after the answer. On other systems, and in 1.3.2 and earlier, the server answers without waiting for the killed connection to end.

## Reply

- The old form: `OK`, or `ERR No such client`.
- With filters: the number of connections closed.

## Examples

```
> CLIENT KILL ID 7
(integer) 1
> CLIENT KILL 1.2.3.4:5
(error) ERR No such client
```

## Number arguments

The id after `ID` is read as Redis reads an integer, since 1.3: `+5`, `007`, `-0`, a number with a space around it and `1.0` are refused with `ERR client-id should be greater than 0`, and the command does nothing. Before 1.3, some of these were taken as numbers.

```
> CLIENT KILL ID +1
(error) ERR client-id should be greater than 0
```
