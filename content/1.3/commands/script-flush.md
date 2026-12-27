---
title: "SCRIPT FLUSH"
description: "Empties the script cache: every script loaded with SCRIPT LOAD or sent with EVAL is forgotten, and EVALSHA of any of them gets NOSCRIPT until the script is sent again."
version: "1.3"
command: "SCRIPT FLUSH"
syntax: "SCRIPT FLUSH [ASYNC | SYNC]"
group: "scripting"
since: "1.1.0"
history: []
container: "SCRIPT"
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
SCRIPT FLUSH [ASYNC | SYNC]
```

**Available since:** 1.1.0
<!-- generated: end -->
Empties the script cache: every script loaded with [`SCRIPT LOAD`](script-load.md) or sent with [`EVAL`](eval.md) is forgotten, and [`EVALSHA`](evalsha.md) of any of them gets `NOSCRIPT` until the script is sent again. Client libraries that fall back to `EVAL` on `NOSCRIPT` carry on without noticing. Libraries of functions are not touched; [`FUNCTION FLUSH`](function-flush.md) deletes those.

- `ASYNC`: the scripts are gone when the reply comes; with more than 64 of them, the memory is freed in the background.
- `SYNC`, or nothing: the memory is freed before the reply.

`SCRIPT FLUSH` empties the cache of the server that gets it only, as in Redis 7: it is not sent to replicas, and a replica takes it, read-only or not. It does not move `master_repl_offset`, and it is answered at once during a slot handoff or a manual failover. Before 1.3, a flush on the master emptied its replicas' caches too, and a replica refused it with `READONLY`. While a script or a function is running, it is refused with `BUSY`, and nothing is forgotten. A `SCRIPT FLUSH` that comes while a script holds the VM replaces the VM when that script ends (since 1.3.1).

`SCRIPT FLUSH` is in the `lua` and `full` builds only. The default build answers it, like every `SCRIPT` subcommand, with `ERR this build of KiviDB has no Lua: ...`. See [Scripting](../guides/scripting.md#scripts).

## Reply

- `OK`, also when the cache was empty.
- `ERR SCRIPT FLUSH only support SYNC|ASYNC option` for any other argument.

## Examples

```
> SCRIPT LOAD "return ARGV[1]"
"098e0f0d1448c0a81dafe820f66d460eb09263da"
> SCRIPT FLUSH
OK
> SCRIPT EXISTS 098e0f0d1448c0a81dafe820f66d460eb09263da
1) (integer) 0
> EVALSHA 098e0f0d1448c0a81dafe820f66d460eb09263da 0 x
(error) NOSCRIPT No matching script. Please use EVAL.
> SCRIPT FLUSH NOW
(error) ERR SCRIPT FLUSH only support SYNC|ASYNC option
```
