---
title: "SLOWLOG GET"
description: "Returns the newest entries of the slow log: 10, count, or all of them with -1."
version: "1.3"
command: "SLOWLOG GET"
syntax: "SLOWLOG GET [count]"
group: "observability"
since: "1.1.0"
history: []
container: "SLOWLOG"
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
SLOWLOG GET [count]
```

**Available since:** 1.1.0
<!-- generated: end -->
Returns the newest entries of the slow log: 10, `count`, or all of them with `-1`.

Each entry has its ID, the Unix time it was logged, how many microseconds the command took, the command and its arguments, the client's address, the client's name, how many arguments the command had, and, since 1.3.3, its CPU time: eight elements, as in Redis 8.10. The CPU time is in microseconds, and is always `0`: KiviDB does not measure it. Before 1.3.3 an entry had seven elements, and code that reads an entry by position gets one more now.

Since 1.3.1, the time of a command that waited, for work on another thread or because it blocks, is the time it took and waited, whatever other commands ran on its connection's thread meanwhile.

## Examples

```
> CONFIG SET slowlog-log-slower-than 0
OK
> GET a
(nil)
> SLOWLOG GET 1
1) 1) (integer) 1
   2) (integer) 1792968201
   3) (integer) 717
   4) 1) "GET"
      2) "a"
   5) "127.0.0.1:57956"
   6) ""
   7) (integer) 2
   8) (integer) 0
```

Secrets are not recorded: the passwords given to `ACL SETUSER` and to `MIGRATE ... AUTH` or `AUTH2`, and the values of `requirepass`, `masterauth`, `primaryauth`, `cluster-bus-secret` and the TLS key passphrases given to `CONFIG SET`, are shown as `(redacted)`. `AUTH` and `HELLO ... AUTH` are never recorded.

## Number arguments

`count` is read as Redis reads an integer: `+5`, `007`, `-0`, a number with a space around it, `1.0`, `-2` and text are refused with `ERR count should be greater than or equal to -1`, and the command does nothing.

```
> SLOWLOG GET +1
(error) ERR count should be greater than or equal to -1
```
