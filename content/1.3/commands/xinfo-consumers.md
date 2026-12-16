---
title: "XINFO CONSUMERS"
description: "Returns, for each consumer of the group: its name, how many entries it has pending, the milliseconds since it last read (idle), and the milliseconds since its last read that returned entries (inactiv…"
version: "1.3"
command: "XINFO CONSUMERS"
syntax: "XINFO CONSUMERS key group"
group: "stream"
since: "1.1.0"
history: []
container: "XINFO"
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
XINFO CONSUMERS key group
```

**Available since:** 1.1.0
<!-- generated: end -->
Returns, for each consumer of the group: its name, how many entries it has pending, the milliseconds since it last read (`idle`), and the milliseconds since its last read that returned entries (`inactive`).

It answers from each consumer's own pending entries, not from the whole pending list, so on a group with hundreds of thousands of pending entries it takes well under a millisecond and does not hold up other clients. A released entry (after `XNACK`) belongs to no consumer, and is not counted for a consumer named `""`.

## Examples

```
> XINFO CONSUMERS jobs workers
1) 1) "name"
   2) "alice"
   3) "pending"
   4) (integer) 0
   5) "idle"
   6) (integer) 1
   7) "inactive"
   8) (integer) 1
```
