---
title: "SCRIPT LOAD"
description: "Puts a script in the server's cache, without running it, and returns its SHA1 digest."
version: "1.3"
command: "SCRIPT LOAD"
syntax: "SCRIPT LOAD script"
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
SCRIPT LOAD script
```

**Available since:** 1.1.0
<!-- generated: end -->
Puts a script in the server's cache, without running it, and returns its SHA1 digest. [`EVALSHA`](evalsha.md) and [`EVALSHA_RO`](evalsha_ro.md) then run it by that digest, so a client sends a long script once rather than with every call.

- `script`: the Lua source, which must be UTF-8. The digest is the SHA1 of exactly these bytes, as Redis computes it, so the same script has the same digest on every server. Loading it again changes nothing and returns the same digest.

The script is compiled when it is loaded, as in Redis: one with a syntax error, or a first line with a flag it does not know, is refused at once, and not cached. Since 1.2.1; 1.2.0 cached it and gave it a digest, and the error came when the script was run.

A script loaded this way stays until [`SCRIPT FLUSH`](script-flush.md) or a restart; it is not one of the 500 scripts sent with `EVAL` that the server keeps and lets go of. `SCRIPT LOAD` loads the script on the server that gets it only, as in Redis 7: it is not sent to replicas, and a replica takes it as well, read-only or not. A client that runs `EVALSHA` on a replica and gets `NOSCRIPT` loads the script there first. The command does not move `master_repl_offset`, and it is answered at once during a slot handoff or a manual failover. Before 1.3, a script loaded on the master was loaded on its replicas, and a replica refused `SCRIPT LOAD` with `READONLY`. See [Scripting](../guides/scripting.md#scripts).

`SCRIPT LOAD` is in the `lua` and `full` builds only. The default build answers it, like every `SCRIPT` subcommand, with `ERR this build of KiviDB has no Lua: ...`.

## Reply

The script's SHA1 digest, 40 lower-case hex characters.

## Examples

```
> SCRIPT LOAD "return ARGV[1]"
"098e0f0d1448c0a81dafe820f66d460eb09263da"
> EVALSHA 098e0f0d1448c0a81dafe820f66d460eb09263da 0 hello
"hello"
> SCRIPT LOAD "return ("
(error) ERR Error compiling script (new function): user_script:1: unexpected symbol near <eof>
```

A script loaded on the master is not on its replica, and `SCRIPT LOAD` works there:

```
master> SCRIPT LOAD "return 'loaded on master'"
"d0c28c589ab03d74820ee92492cadb0c7f1489b0"
replica> EVALSHA d0c28c589ab03d74820ee92492cadb0c7f1489b0 0
(error) NOSCRIPT No matching script. Please use EVAL.
replica> SCRIPT LOAD "return 'loaded on replica'"
"a84536639961f43df6ff4f1a2ad3b03c845b2dd9"
```
