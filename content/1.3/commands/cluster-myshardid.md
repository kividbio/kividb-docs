---
title: "CLUSTER MYSHARDID"
description: "Returns the ID of this node's shard: the master and its replicas, which hold the same slots."
version: "1.3"
command: "CLUSTER MYSHARDID"
syntax: "CLUSTER MYSHARDID"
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
CLUSTER MYSHARDID
```

**Available since:** 1.1.0
<!-- generated: end -->
Returns the ID of this node's shard: the master and its replicas, which hold the same slots. Use it to tell which nodes belong together, for example to group the nodes of [`CLUSTER NODES`](cluster-nodes.md) by shard.

The shard ID is the same on a master and its replicas, and a replica that takes over keeps it: after a failover, both nodes of the shard return the ID they returned before. `nodes.conf` records it as `shard-id=` after each node's address, so it survives a restart. It is not the master's node ID, as it was in 1.2.

## Reply

The shard ID, 40 hexadecimal characters, as a string.

## Errors

- `ERR This instance has cluster support disabled`: the server is not a cluster node.

## Examples

On a master and on its replica, the two return the same shard ID, whatever their own IDs:

```
> CLUSTER MYID
"4e6d8aad0df1784b7ef72148824f9da53a2d1af6"
> CLUSTER MYSHARDID
"75277f4399313e8ad1e776beb3713b0121a737de"
```

After [`CLUSTER FAILOVER`](cluster-failover.md) on the replica, the shard ID is the one it was:

```
> CLUSTER MYSHARDID
"1ec29dc80e5fb77c505420003d80625f9045fb2d"
> CLUSTER FAILOVER
OK
> CLUSTER MYSHARDID
"1ec29dc80e5fb77c505420003d80625f9045fb2d"
```

On a server that is not a cluster node:

```
> CLUSTER MYSHARDID
(error) ERR This instance has cluster support disabled
```
