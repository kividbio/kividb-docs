---
title: "CF.INSERTNX"
description: "Adds items to the Cuckoo filter at key only when the filter does not seem to hold them already, as CF.ADDNX does for one item, and can make the filter first."
version: "1.3"
command: "CF.INSERTNX"
syntax: "CF.INSERTNX key [CAPACITY capacity] [NOCREATE] ITEMS item [item ...]"
group: "cuckoo-filter"
since: "1.3.0"
arity: -4
flags: ["write"]
acl_categories: ["cuckoo", "slow", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CF.INSERTNX key [CAPACITY capacity] [NOCREATE] ITEMS item [item ...]
```

**Available since:** 1.3.0 · **ACL categories:** `@cuckoo`, `@slow`, `@write`
<!-- generated: end -->
Adds items to the Cuckoo filter at `key` only when the filter does not seem to hold them already, as [`CF.ADDNX`](cf.addnx.md) does for one item, and can make the filter first. It takes the options of [`CF.INSERT`](cf.insert.md).

## Syntax

```
CF.INSERTNX key [CAPACITY capacity] [NOCREATE] ITEMS item [item ...]
```

An item that appears twice in one command is added once: the second is found. Items are tried in order.

## Reply

An array with one element for each item: `1` if it was added, `0` if it may have been there already, or `-1` if the filter had no room for it.

The per-command limit and the errors are those of [`CF.INSERT`](cf.insert.md).

## Examples

```
> CF.INSERTNX tags ITEMS red green red
1) (integer) 1
2) (integer) 1
3) (integer) 0
> CF.INSERTNX tags ITEMS red blue
1) (integer) 0
2) (integer) 1
> CF.COUNT tags red
(integer) 1
> CF.INSERTNX nothere NOCREATE ITEMS a
(error) ERR not found
```
