---
title: "DUMP"
description: "Serializes the value at key into a payload that RESTORE turns back into the value."
version: "1.3"
command: "DUMP"
syntax: "DUMP key"
group: "generic"
since: "1.1.0"
arity: 2
flags: ["readonly"]
acl_categories: ["keyspace", "read", "slow"]
history: [{"release": "1.2.1", "change": "acl categories: removed generic"}]
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
DUMP key
```

**Available since:** 1.1.0 · **ACL categories:** `@keyspace`, `@read`, `@slow`

**History:**

- 1.2.1: acl categories: removed generic
<!-- generated: end -->
Serializes the value at `key` into a payload that [`RESTORE`](restore.md) turns back into the value.

The payload has a 2-byte version and a CRC64 checksum at the end, as Redis's does. A Bloom filter, Cuckoo filter, Count-min sketch or Top-K sketch is written in Redis's format, so Redis can restore it; time series, vector sets and t-digests are written in KiviDB's own, and restore only into KiviDB. Other types are in KiviDB's snapshot format.

## Reply

- The payload, as a bulk string.
- `nil` if the key does not exist.

## Examples

```
> SET src hello
OK
> DUMP src
"\x01\x05\x00\x00\x00hello\n\x00..."
```
