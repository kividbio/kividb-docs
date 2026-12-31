---
title: "CLIENT TRACKING"
description: "Turns client-side caching on or off for this connection."
version: "1.3"
command: "CLIENT TRACKING"
syntax: "CLIENT TRACKING ON|OFF [REDIRECT client-id] [BCAST] [PREFIX prefix [...]] [OPTIN] [OPTOUT] [NOLOOP]"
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
CLIENT TRACKING ON|OFF [REDIRECT client-id] [BCAST] [PREFIX prefix [...]] [OPTIN] [OPTOUT] [NOLOOP]
```

**Available since:** 1.1.0
<!-- generated: end -->
Turns client-side caching on or off for this connection. While it is on, the server remembers the keys the connection reads, and tells it when another write changes one of them, so that it can drop that key from its local cache.

A RESP3 connection gets the invalidations as push messages. A RESP2 connection has to `REDIRECT` them to a connection subscribed to `__redis__:invalidate`, which may be another one or, since 1.3.3, its own; without `REDIRECT`, it is sent nothing, as in Redis. Keys written, expired, evicted or flushed are all invalidated.

| Option | Effect |
|---|---|
| `REDIRECT client-id` | Send invalidations to that connection. Since 1.3.3 the id may be the connection's own: see below. |
| `BCAST` | Instead of the keys read, invalidate every key starting with the `PREFIX`es given, or every key. |
| `PREFIX prefix ...` | With `BCAST`, the prefixes. |
| `OPTIN` | Remember only reads that follow `CLIENT CACHING yes`. |
| `OPTOUT` | Remember every read but those that follow `CLIENT CACHING no`. |
| `NOLOOP` | Do not tell this connection about its own writes. |

## Redirecting to itself

Since 1.3.3, a RESP2 connection can redirect its invalidations to itself, as the client-side cache of cashews does: it sends `CLIENT TRACKING ON REDIRECT <its own id>` and subscribes to `__redis__:invalidate`. [`CLIENT GETREDIR`](client-getredir.md) then gives its own id, and an invalidation arrives as a message on that channel:

```
> CLIENT ID
(integer) 7
> CLIENT TRACKING ON REDIRECT 7 BCAST PREFIX own:
OK
> CLIENT GETREDIR
(integer) 7
> SUBSCRIBE __redis__:invalidate
1) "subscribe"
2) "__redis__:invalidate"
3) (integer) 1
```

When another client then sets `own:a`, the connection is sent `message`, `__redis__:invalidate` and an array of the one key, `own:a`. An id that names no connection is still `ERR The client ID you want redirect to does not exist`. In 1.3.2 and earlier, the connection's own id was refused with `ERR A client can't redirect its own tracking invalidation messages to itself`.

## Examples

```
client 1> HELLO 3
...
client 1> CLIENT TRACKING ON
OK
client 1> GET user:1
"Ada"
client 2> SET user:1 Grace
OK
client 1>
-> invalidate: ["user:1"]
```
