---
title: "CLUSTER MEET"
description: "Introduces the node at ip port to this one, which then tells the rest of the cluster about it."
version: "1.3"
command: "CLUSTER MEET"
syntax: "CLUSTER MEET ip port [cluster-bus-port]"
group: "cluster"
since: "1.1.0"
history: []
container: "CLUSTER"
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CLUSTER MEET ip port [cluster-bus-port]
```

**Available since:** 1.1.0
<!-- generated: end -->
Introduces the node at `ip port` to this one, which then tells the rest of the cluster about it. The bus port defaults to `port + 10000`. The handshake runs in the background: the reply is `OK` before it is done, and a node that cannot be reached is not added. Both ends save the other to `nodes.conf`, synced to disk, before showing it as a member (the receiving end before it answers), so once the node that ran `CLUSTER MEET` lists the new node without `handshake`, a cluster stopped whole, even killed, keeps it, and the nodes that had not heard of it yet learn it again by gossip. A node also saves its `nodes.conf` at the start of a shutdown (`SIGTERM`, `SHUTDOWN`) and waits for the save. A node cannot join by heartbeats alone: one that no member has in its `nodes.conf` needs a new `CLUSTER MEET`, as in Redis. Before 1.3, a node met just before the whole cluster stopped could be gone after it started again.

## Examples

```
> CLUSTER MEET 127.0.0.1 6380 16380
OK
```
