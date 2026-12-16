---
title: "CLIENT UNBLOCK"
description: "Ends the blocking command another connection is waiting in, such as BLPOP, BLMOVE, BZPOPMIN or XREAD BLOCK, as if its timeout had passed, or with an error."
version: "1.3"
command: "CLIENT UNBLOCK"
syntax: "CLIENT UNBLOCK id [TIMEOUT | ERROR]"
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
CLIENT UNBLOCK id [TIMEOUT | ERROR]
```

**Available since:** 1.1.0
<!-- generated: end -->
Ends the blocking command another connection is waiting in, such as [`BLPOP`](blpop.md), `BLMOVE`, `BZPOPMIN` or `XREAD BLOCK`, as if its timeout had passed, or with an error. `id` is that connection's [`CLIENT ID`](client-id.md).

- `TIMEOUT`, the default: the blocked command returns what it returns on a timeout, usually `nil`.
- `ERROR`: it fails with `-UNBLOCKED client unblocked via CLIENT UNBLOCK`.

Use it to stop a worker waiting on an empty queue, for example to shut it down, without closing its connection.

It reaches a client that a push woke and that is waiting again, because the element was taken by another client: the reply is `1` and the client is released. Before 1.3, it could answer `1` for such a client, which then stayed blocked, or `0` for it. A blocking pop that ends with nothing (its timeout, or `CLIENT UNBLOCK`) does not wake the next client waiting on its key.

## Reply

`1` if the connection was blocked and has been released; `0` if there is no such connection or it was not blocked.

## Examples

```
client 2> BLPOP jobs 0
client 1> CLIENT UNBLOCK 2
(integer) 1
client 2> (nil)
client 1> CLIENT UNBLOCK 2
(integer) 0
client 1> CLIENT UNBLOCK abc
(error) ERR value is not an integer or out of range
```

## Number arguments

The client id is read as Redis reads an integer, since 1.3: `+5`, `007`, `-0`, a number with a space around it and `1.0` are refused with `ERR value is not an integer or out of range`, and the command does nothing. Before 1.3, some of these were taken as numbers.

```
> CLIENT UNBLOCK +1
(error) ERR value is not an integer or out of range
```
