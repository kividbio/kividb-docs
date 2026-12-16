---
title: "WATCH"
description: "Watches keys for the next transaction on this connection: if any of them is changed, by any client, before EXEC, the transaction runs nothing and EXEC replies nil."
version: "1.3"
command: "WATCH"
syntax: "WATCH key [key ...]"
group: "transaction"
since: "1.1.0"
arity: -2
flags: ["fast", "readonly"]
acl_categories: ["fast", "transaction"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
WATCH key [key ...]
```

**Available since:** 1.1.0 · **ACL categories:** `@fast`, `@transaction`
<!-- generated: end -->
Watches keys for the next transaction on this connection: if any of them is changed, by any client, before [`EXEC`](exec.md), the transaction runs nothing and `EXEC` replies `nil`. This is optimistic locking: read, decide, and write only if nothing changed meanwhile, or try again.

Of two transactions racing on a watched key, the second always sees the first's write. Keys stop being watched at `EXEC`, `DISCARD` or [`UNWATCH`](unwatch.md).

A watch fails only when a watched key really changes, as in Redis. These leave it standing: a `GETEX` or `GETDEL` that finds a key already expired when it was watched; an `SINTERSTORE`, `SUNIONSTORE` or `SDIFFSTORE` with an empty result into a destination that is not there (it writes and deletes nothing); the deletion of a key that had already expired when it was watched, which on a replica comes with its master's `DEL`; a flush or `SWAPDB` that puts an expired key where the watched key was absent. A watch set while the key was alive still fails when the key runs out of time, and a flush that removes a key that was alive when watched fails it, as does a write to the key, and a destination that exists and is emptied. Before 1.3 some of these failed the `EXEC` for nothing.

When a full sync replaces a replica's dataset, every watch on a key that is in the old dataset or the new one is broken, and a watch on a key in neither holds, as in Redis. Before 1.3 the watches stayed, and an `EXEC` could run on values that had changed under it.

## Reply

- `OK`.
- `ERR WATCH inside MULTI is not allowed`.

## Examples

```
client 1> SET bal 100
OK
client 1> WATCH bal
OK
client 1> MULTI
OK
client 1> DECRBY bal 10
QUEUED
client 2> SET bal 50
OK
client 1> EXEC
(nil)
client 1> GET bal
"50"
```
