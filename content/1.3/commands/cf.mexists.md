---
title: "CF.MEXISTS"
description: "Tells, for each item, whether it may be in the Cuckoo filter at key."
version: "1.3"
command: "CF.MEXISTS"
syntax: "CF.MEXISTS key item [item ...]"
group: "cuckoo-filter"
since: "1.3.0"
arity: -3
flags: ["readonly"]
acl_categories: ["cuckoo", "read", "slow"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CF.MEXISTS key item [item ...]
```

**Available since:** 1.3.0 · **ACL categories:** `@cuckoo`, `@read`, `@slow`
<!-- generated: end -->
Tells, for each item, whether it may be in the Cuckoo filter at `key`. It is [`CF.EXISTS`](cf.exists.md) for many items in one command.

## Reply

- An array with one element per item, `1` or `0` as for [`CF.EXISTS`](cf.exists.md) (`#t` and `#f` in RESP3). All `0` if `key` does not exist.
- A command of very many items is refused as a whole with `ERR command reached the per-command limit for Cuckoo filters; send fewer items per command`, and does nothing. See [`CF.INSERT`](cf.insert.md).

## Errors

- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

```
> CF.INSERT cart ITEMS apple pear
1) (integer) 1
2) (integer) 1
> CF.MEXISTS cart apple pear kiwi
1) (integer) 1
2) (integer) 1
3) (integer) 0
> CF.MEXISTS nokey a b
1) (integer) 0
2) (integer) 0
```
