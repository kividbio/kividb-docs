---
title: "MONITOR"
description: "Streams every command the server runs, from any client, to this connection, each as a line: the time, the database and client address, and the command and its arguments."
version: "1.3"
command: "MONITOR"
syntax: "MONITOR"
group: "server"
since: "1.1.0"
arity: 1
flags: ["admin"]
acl_categories: ["admin", "dangerous", "slow"]
history: [{"release": "1.2.1", "change": "acl categories: removed server"}]
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
MONITOR
```

**Available since:** 1.1.0 · **ACL categories:** `@admin`, `@dangerous`, `@slow`

**History:**

- 1.2.1: acl categories: removed server
<!-- generated: end -->
Streams every command the server runs, from any client, to this connection, each as a line: the time, the database and client address, and the command and its arguments. A script's commands show `lua` as the address; a transaction shows `MULTI`, its commands, and `EXEC`. Administrative commands such as `AUTH` and `CONFIG` are not shown. `RESET` or `QUIT` ends it. It costs nothing while no client monitors.

## Examples

```
> MONITOR
OK
1792968525.057561 [0 127.0.0.1:53039] "SET" "watched" "v"
```

Secrets are shown as `(redacted)`: the passwords given to `ACL SETUSER` and to `MIGRATE ... AUTH` or `AUTH2`, and the secret settings given to `CONFIG SET` (`requirepass`, `masterauth`, `primaryauth`, `cluster-bus-secret`, the TLS key passphrases). `AUTH` and `HELLO ... AUTH` are not shown at all. Before 1.2, `MIGRATE`'s credentials were shown.

Every monitor has a queue of its own, which keeps every line, since 1.3. It is held to [`client-output-buffer-limit`](../reference/configuration.md#client-output-buffer-limit) for the `normal` class, as in Redis (no limit by default): a monitor that falls further behind than that is disconnected, and the server logs `Client id=... closed: it is in MONITOR and ... bytes behind, over client-output-buffer-limit normal`. What a monitor has not read yet shows in `omem` of [`CLIENT LIST`](client-list.md). All monitors see one order: each connection's commands in the order it sent them, with time stamps that do not go back between lines from different threads. Before 1.3, the lines went through a ring of 4,096 shared by all monitors, and a monitor that fell that far behind dropped what it had not read, without a word: with four connections sending pipelined commands, a monitor missed between 43 and 72 percent of them.

Arguments are quoted as Redis quotes them: a new line is `\n`, and a carriage return, tab, bell and backspace are `\r`, `\t`, `\a` and `\b`, not `\x0a` and the like:

```
> MONITOR
OK
1797394089.058090 [0 127.0.0.1:47832] "SET" "k\nx" "tab\there"
1797394089.058187 [0 127.0.0.1:47832] "SET" "bell\a" "b\b"
```
