---
title: "CLUSTER SAVECONFIG"
description: "Writes this node's view of the cluster to its cluster config file now: its own ID, the other nodes it knows, who owns which slot, and the epochs."
version: "1.3"
command: "CLUSTER SAVECONFIG"
syntax: "CLUSTER SAVECONFIG"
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
CLUSTER SAVECONFIG
```

**Available since:** 1.1.0
<!-- generated: end -->
Writes this node's view of the cluster to its cluster config file now: its own ID, the other nodes it knows, who owns which slot, and the epochs. The file is [`cluster-config-file`](../reference/configuration.md#cluster-config-file), `nodes.conf` in the node's working directory by default, and it is how the node finds the cluster again when it restarts.

The node also writes the file on its own, after each change it makes to the topology and as it hears of changes from the others, so you rarely need this command. Use it to make sure the file on disk is current, for example before copying the node's directory, or to check that the node can still write it: a failed write is returned as an error. The file is written to a temporary file beside it (`nodes.conf.tmp-<n>`), synced, put in place of the old one and the directory synced, so a crash leaves the old file or the new one, never part of one. A `nodes.conf` that does not end with its `vars` line is refused when the node starts.

## Reply

`OK`.

## Errors

- `ERR` followed by the file system error, when the file cannot be written.
- `ERR This instance has cluster support disabled`: the server is not a cluster node.

## Examples

```
> CLUSTER SAVECONFIG
OK
```

The file it writes has the format of [`CLUSTER NODES`](cluster-nodes.md), with each node's shard ID after its address (`ip:port@bus-port,hostname,shard-id=id`; the hostname is empty here), plus the epochs:

```
05868ce3d9e018731e3fc4d3e5a0a4f33b9dce0f 127.0.0.1:7814@17814,,shard-id=926b179b5d289d1b4d1a49343354266ee17005f4 slave 50a24828f446694405c4544e62ce0462b6f46e83 1797395671891 1797395671892 3 connected
0ce29d0d663ade915ac07eb78d9209554e0c240c 127.0.0.1:7813@17813,,shard-id=d412b094b19215a804252f4c0ed117db4ffa10b5 master - 1797395671891 1797395671894 2 connected 10923-16383
50a24828f446694405c4544e62ce0462b6f46e83 127.0.0.1:7811@17811,,shard-id=926b179b5d289d1b4d1a49343354266ee17005f4 myself,master - 0 0 4 connected 0-5460
68c1e540707cffad536ce5674e74d235c64d3510 127.0.0.1:7812@17812,,shard-id=ce36da3a88aea61acc7d874f843f60af3ec4e3da master - 1797395671892 1797395671892 0 connected 5461-10922
vars currentEpoch 4 lastVoteEpoch 0
```
