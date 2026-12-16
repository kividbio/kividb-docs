---
title: "EXEC"
description: "Runs the commands queued since MULTI, as one step: no other client's command that could see their keys starts between two of them, reads included, so nobody sees the transaction half done."
version: "1.3"
command: "EXEC"
syntax: "EXEC"
group: "transaction"
since: "1.1.0"
arity: 1
flags: []
acl_categories: ["slow", "transaction"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
EXEC
```

**Available since:** 1.1.0 · **ACL categories:** `@slow`, `@transaction`
<!-- generated: end -->
Runs the commands queued since [`MULTI`](multi.md), as one step: no other client's command that could see their keys starts between two of them, reads included, so nobody sees the transaction half done.

A command that fails while running does not stop the others: its error is its element of the reply. A command refused while queueing (an unknown command, an incorrect number of arguments) makes `EXEC` run nothing.

If a key [`WATCH`](watch.md)ed before `MULTI` was changed by anyone since, `EXEC` runs nothing.

The transaction runs at one time, as in Redis: `EXEC` reads the clock once, when it starts, and every expiry decision in it uses that reading: reads, the deletion of what is due, `TTL`, `PTTL` and `EXPIRETIME` and their hash-field forms, times to live given with `EX` or `PX`, and `TIME`, which does not move inside a transaction. So a key or a hash field whose deadline falls while the transaction runs is there for all of its commands or for none; an `EXISTS` does not say `1` and then `0`. `XADD *` takes its ID from that time, so the entries of one transaction come with the same milliseconds and consecutive sequence numbers, and the delivery and idle times of stream commands in it use it too. A script run by `EXEC` keeps the transaction's time. Before 1.3, `EXEC` read the clock again for each queued command. A watched key whose time runs out before `EXEC` starts makes the transaction fail, judged by that time, on a replica too.

Memory is looked at once, when `EXEC` starts, as in Redis 8.10: room is made before the transaction runs, and nothing is evicted while it runs.

In a cluster, `EXEC` routes its queue once, as one command, by the keys as they are before any of it runs, and not again for each command. A queue whose keys are only partly on this node is refused whole with `TRYAGAIN`, and one none of whose keys is left on the source of a slot being moved with `ASK`, so a transaction on a slot being moved runs whole or is not run; before 1.3 the commands could be routed one by one, and `DEL {t}b; RENAME {t}a {t}b` on the importing node ran the `DEL` and answered `TRYAGAIN` for the `RENAME`. An [`ASKING`](asking.md) sent before `MULTI` covers the whole transaction.

## Reply

- An array with each queued command's reply.
- `nil` if a watched key had changed.
- `EXECABORT Transaction discarded because of previous errors.` if a command was refused while queueing.
- `ERR EXEC without MULTI` outside a transaction.

## Examples

```
> MULTI
OK
> SET k v
QUEUED
> INCR k
QUEUED
> SET k2 v2
QUEUED
> EXEC
1) OK
2) (error) ERR value is not an integer or out of range
3) OK
```

One time for the whole transaction:

```
> MULTI
OK
> TIME
QUEUED
> TIME
QUEUED
> EXEC
1) 1) "1797394038"
   2) "288384"
2) 1) "1797394038"
   2) "288384"
```

A queueing error:

```
> MULTI
OK
> NOSUCHCMD
(error) ERR unknown command 'NOSUCHCMD', with args beginning with:
> EXEC
(error) EXECABORT Transaction discarded because of previous errors.
```

In a cluster, `EXEC` of a transaction that names a key a [`MIGRATE`](migrate.md) is moving answers `TRYAGAIN`, and runs nothing; clients retry it. New in 1.2, as in Redis.
