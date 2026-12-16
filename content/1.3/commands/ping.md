---
title: "PING"
description: "Checks that the server answers."
version: "1.3"
command: "PING"
syntax: "PING [message]"
group: "pub-sub"
since: "1.1.0"
arity: -1
flags: ["fast"]
acl_categories: ["connection", "fast"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
PING [message]
```

**Available since:** 1.1.0 · **ACL categories:** `@connection`, `@fast`
<!-- generated: end -->
Checks that the server answers. On a subscribed connection it replies the way subscribers' messages are replied, as an array.

## Reply

- `PONG`, or `message` if one is given.
- On a subscribed connection: `["pong", ""]`, or `["pong", message]`.
- `MASTERDOWN Link with MASTER is down and replica-serve-stale-data is set to 'no'.` on a replica whose link to its master is down, when [`replica-serve-stale-data`](../reference/configuration.md#replica-serve-stale-data) is `no` (since 1.3; see [`REPLICAOF`](replicaof.md)). A health check should take it as a sign that the server is up: `kividb --ping`, the check the container images use, exits 0 on `MASTERDOWN`, with a note on standard error, so a replica is not restarted while its master is away.

## Examples

```
> PING
PONG
> PING hi
"hi"
> SUBSCRIBE news
...
> PING hi
1) "pong"
2) "hi"
```

On a replica whose master is away, with `replica-serve-stale-data no`:

```
> PING
(error) MASTERDOWN Link with MASTER is down and replica-serve-stale-data is set to 'no'.
```
