---
title: "TIME"
description: "Returns the server's clock: Unix time in seconds, and the microseconds within that second, as two bulk strings."
version: "1.3"
command: "TIME"
syntax: "TIME"
group: "server"
since: "1.1.0"
arity: 1
flags: ["fast"]
acl_categories: ["fast"]
history: [{"release": "1.2.1", "change": "acl categories: removed server"}]
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
TIME
```

**Available since:** 1.1.0 · **ACL categories:** `@fast`

**History:**

- 1.2.1: acl categories: removed server
<!-- generated: end -->
Returns the server's clock: Unix time in seconds, and the microseconds within that second, as two bulk strings. It reads the clock of the machine the server runs on, so it can be used to compare clients' clocks with the server's, or to stamp data with one time for every client.

Join the two parts for microseconds since 1970: `1792968400` and `89815` are `1792968400089815`.

Inside a script, `TIME` returns the time the script started at, as in Redis, so the script's commands agree on one time. Once the script has run longer than [`busy-reply-threshold`](../reference/configuration.md#busy-reply-threshold), `TIME` moves again, so a script that loops until the clock changes ends. Before 1.3, it returned the start time for as long as the script ran, and such a loop ran until [`SCRIPT KILL`](script-kill.md). Expiry in the script still sees the start time, and so does a transaction (see [`EXEC`](exec.md)).

## Reply

An array of two bulk strings.

## Examples

```
> TIME
1) "1792968400"
2) "89815"
```

A script that waits for the clock to change, with `busy-reply-threshold` set to 200 milliseconds:

```
> CONFIG SET busy-reply-threshold 200
OK
> EVAL "local a = redis.call('TIME') local n = 0 while n < 2000000 do local b = redis.call('TIME') if b[1] ~= a[1] or b[2] ~= a[2] then return 'moved' end n = n + 1 end return 'same'" 0
"moved"
```
