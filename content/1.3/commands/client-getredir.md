---
title: "CLIENT GETREDIR"
description: "Returns the ID of the connection this one's client-side caching invalidations go to, as set with REDIRECT in CLIENT TRACKING."
version: "1.3"
command: "CLIENT GETREDIR"
syntax: "CLIENT GETREDIR"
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
CLIENT GETREDIR
```

**Available since:** 1.1.0
<!-- generated: end -->
Returns the ID of the connection this one's [client-side caching](../guides/client-side-caching.md) invalidations go to, as set with `REDIRECT` in [`CLIENT TRACKING`](client-tracking.md).

Over RESP2, invalidations go to a connection subscribed to `__redis__:invalidate`: a second one, or, since 1.3.3, [the connection itself](client-tracking.md#redirecting-to-itself). This tells a client library which connection that is. [`CLIENT TRACKINGINFO`](client-trackinginfo.md) reports the same ID with the rest of the tracking state.

## Reply

- `-1`: tracking is off.
- `0`: tracking is on without `REDIRECT`. A RESP3 connection gets the invalidations itself.
- Otherwise, the ID given with `REDIRECT`: the connection they go to, which may be this one since 1.3.3.

## Examples

```
> CLIENT GETREDIR
(integer) -1
> CLIENT TRACKING ON BCAST PREFIX user:
OK
> CLIENT GETREDIR
(integer) 0
```
