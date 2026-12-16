---
title: "CLIENT NO-TOUCH"
description: "Stops this connection's commands updating keys' last access time and LFU counter, so that a monitoring or backup tool reading every key does not make them all look recently used to the LRU and LFU po…"
version: "1.3"
command: "CLIENT NO-TOUCH"
syntax: "CLIENT NO-TOUCH ON|OFF"
group: "server"
since: "1.1.0"
history: []
container: "CLIENT"
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CLIENT NO-TOUCH ON|OFF
```

**Available since:** 1.1.0
<!-- generated: end -->
Stops this connection's commands updating keys' last access time and LFU counter, so that a monitoring or backup tool reading every key does not make them all look recently used to the LRU and LFU policies. `CLIENT INFO` and `CLIENT LIST` show the `T` flag while it is on, and `RESET` turns it off. Since 1.3.0; before it, the command was accepted and did nothing.

`ON` and `OFF` are the only arguments.

## Reply

`OK`, or `ERR syntax error` for anything other than `ON` or `OFF`.

## Examples

```
> CLIENT NO-TOUCH ON
OK
> CLIENT NO-TOUCH x
(error) ERR syntax error
```
