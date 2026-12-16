---
title: "FCALL_RO"
description: "FCALL for a function registered with the no-writes flag; any other is refused."
version: "1.3"
command: "FCALL_RO"
syntax: "FCALL_RO function_name numkeys key [key ...] arg [arg ...]"
group: "scripting"
since: "1.1.0"
arity: -3
flags: ["movablekeys", "readonly"]
acl_categories: ["scripting", "slow"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
FCALL_RO function_name numkeys key [key ...] arg [arg ...]
```

**Available since:** 1.1.0 · **ACL categories:** `@scripting`, `@slow`
<!-- generated: end -->
[`FCALL`](fcall.md) for a function registered with the `no-writes` flag; any other is refused. It can be sent to a read-only replica.

A function runs alone, as with `FCALL`, never beside other scripts. A function with `no-writes` takes the Lua 5.1 compatibility calls `EVAL` has, and its errors name `user_function` and the function, as for `FCALL`.

## Examples

```
> FCALL_RO getk 1 greeting
"hi"
> FCALL_RO hello 0 x
(error) ERR Can not execute a script with write flag using *_ro command.
```
