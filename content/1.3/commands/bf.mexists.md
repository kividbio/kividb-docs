---
title: "BF.MEXISTS"
description: "Tells, for each item, whether it may be in the Bloom filter at key."
version: "1.3"
command: "BF.MEXISTS"
syntax: "BF.MEXISTS key item [item ...]"
group: "bloom-filter"
since: "1.3.0"
arity: -3
flags: ["readonly"]
acl_categories: ["bloom", "read", "slow"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
BF.MEXISTS key item [item ...]
```

**Available since:** 1.3.0 · **ACL categories:** `@bloom`, `@read`, `@slow`
<!-- generated: end -->
Tells, for each item, whether it may be in the Bloom filter at `key`. It is [`BF.EXISTS`](bf.exists.md) for many items in one command.

## Reply

- An array with one element per item, `1` or `0` as for [`BF.EXISTS`](bf.exists.md) (`#t` and `#f` in RESP3).
- Every element is `0` if `key` does not exist.
- A command of very many items stops at the item that would take it over the per-command limit of 250,000 bits looked at (see [`BF.MADD`](bf.madd.md)); the reply then ends with `ERR command reached the per-command limit for Bloom filters; send fewer items per command` for that item. A lookup of an item that is not in the filter costs a few bits a layer: some 12,000 lookups of such items fit in one command on a filter of ten layers grown from the defaults.

## Errors

- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

```
> BF.MADD seen alice bob carol
1) (integer) 1
2) (integer) 1
3) (integer) 1
> BF.MEXISTS seen alice zed bob
1) (integer) 1
2) (integer) 0
3) (integer) 1
> BF.MEXISTS nokey a b
1) (integer) 0
2) (integer) 0
```
