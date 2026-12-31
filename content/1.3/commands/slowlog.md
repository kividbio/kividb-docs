---
title: "SLOWLOG"
description: "The slow log: the commands that took longer than slowlog-log-slower-than microseconds to run, up to slowlog-max-len entries (128 by default)."
version: "1.3"
command: "SLOWLOG"
syntax: "SLOWLOG"
group: "observability"
since: "1.1.0"
arity: -2
flags: ["admin"]
acl_categories: ["admin", "dangerous", "slow"]
history: [{"release": "1.2.1", "change": "acl categories: removed server"}]
subcommands: ["SLOWLOG GET", "SLOWLOG HELP", "SLOWLOG LEN", "SLOWLOG RESET"]
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
SLOWLOG
```

**Available since:** 1.1.0 · **ACL categories:** `@admin`, `@dangerous`, `@slow`

Subcommands: [SLOWLOG GET](slowlog-get.md), [SLOWLOG HELP](slowlog-help.md), [SLOWLOG LEN](slowlog-len.md), [SLOWLOG RESET](slowlog-reset.md)

**History:**

- 1.2.1: acl categories: removed server
<!-- generated: end -->
The slow log: the commands that took longer than `slowlog-log-slower-than` microseconds to run, up to `slowlog-max-len` entries (128 by default). `slowlog-log-slower-than` is `-1` by default, which logs nothing: unlike Redis, whose default is 10,000, KiviDB's slow log is off until it is set. `0` logs every command. The time is how long the command ran, not the time spent waiting or reading it. The `CONFIG SET` that turns the slow log on is logged, since 1.3.3, when its own time reaches the new `slowlog-log-slower-than`, as in Redis. See its subcommands.
