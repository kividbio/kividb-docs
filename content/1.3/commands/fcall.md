---
title: "FCALL"
description: "Calls a function of a library loaded with FUNCTION LOAD."
version: "1.3"
command: "FCALL"
syntax: "FCALL function_name numkeys key [key ...] arg [arg ...]"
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
FCALL function_name numkeys key [key ...] arg [arg ...]
```

**Available since:** 1.1.0 · **ACL categories:** `@scripting`, `@slow`
<!-- generated: end -->
Calls a function of a library loaded with [`FUNCTION LOAD`](function-load.md). `numkeys` is how many of the arguments that follow are key names, passed to the function as its first argument; the rest are its second.

A function is held to the flags it was registered with. With `no-writes`, it cannot write. When the server is at its memory limit, a function runs only if it has `allow-oom` or `no-writes`.

On a replica, a function registered with `no-writes` runs; one without it is refused with `READONLY` before it runs. Before 1.2, every function was refused there.

In a cluster, a function uses only keys of its own slot, on this node; with the `allow-cross-slot-keys` flag, keys of any slot this node serves. See [Scripting](../guides/scripting.md#in-a-cluster). Before 1.2, a function could write a key of a slot another node owns, and the key was stored on this node.

## Reply

- What the function returns, converted as for [`EVAL`](eval.md).
- `ERR Function not found`.
- The error the function raises, with the position: `ERR user_function:3: boom script: f, on @user_function:3.` for `error('boom')` on the third line of the library, counting the `#!lua` line as the first, and the function's name after `script:`. See [Scripting](../guides/scripting.md#errors). Before 1.3, the chunk was named `library` and the count started after the `#!lua` line.

A function runs alone, never beside other scripts, and a library function takes the same Lua 5.1 compatibility calls as `EVAL` (`table.getn`, `math.mod` and the others listed in [Scripting](../guides/scripting.md#differences-from-redis)).

## Examples

```
> FCALL hello 0 Ada
"hi Ada"
> FCALL f 0
(error) ERR user_function:3: boom script: f, on @user_function:3.
```

Here `f` is a function whose body is `error('boom')`, on the third line of its library.

## Number arguments

`numkeys` is read as Redis reads an integer, since 1.3: `+5`, `007`, `-0`, a number with a space around it and `1.0` are refused with `ERR Bad number of keys provided`, and the command does nothing. Before 1.3, some of these were taken as numbers.

```
> FCALL hello +0
(error) ERR Bad number of keys provided
```
