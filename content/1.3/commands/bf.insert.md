---
title: "BF.INSERT"
description: "Adds items to the Bloom filter at key, as BF.MADD does, and can make the filter first with the parameters given."
version: "1.3"
command: "BF.INSERT"
syntax: "BF.INSERT key [CAPACITY capacity] [ERROR error] [EXPANSION expansion] [NOCREATE] [NONSCALING] ITEMS item [item ...]"
group: "bloom-filter"
since: "1.3.0"
arity: -4
flags: ["write"]
acl_categories: ["bloom", "slow", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
BF.INSERT key [CAPACITY capacity] [ERROR error] [EXPANSION expansion] [NOCREATE] [NONSCALING] ITEMS item [item ...]
```

**Available since:** 1.3.0 · **ACL categories:** `@bloom`, `@slow`, `@write`
<!-- generated: end -->
Adds items to the Bloom filter at `key`, as [`BF.MADD`](bf.madd.md) does, and can make the filter first with the parameters given. `BF.INSERT` is the one command that gives a new filter a capacity, an error rate and an expansion in the same step as its first items.

## Syntax

```
BF.INSERT key [CAPACITY capacity] [ERROR error] [EXPANSION expansion] [NOCREATE] [NONSCALING] ITEMS item [item ...]
```

## Options

| Option | Effect |
|---|---|
| `CAPACITY capacity` | The capacity of a filter made by this command: 1 to 2^30. Default [`bf-initial-size`](../reference/configuration.md#bf-initial-size). Ignored for a filter that exists. |
| `ERROR error` | The error rate of a filter made by this command, above 0 and below 1. Default [`bf-error-rate`](../reference/configuration.md#bf-error-rate). Ignored for a filter that exists. |
| `EXPANSION expansion` | Growth factor of a filter made by this command: 0 to 32768. Default [`bf-expansion-factor`](../reference/configuration.md#bf-expansion-factor). |
| `NOCREATE` | Do not make the filter: if `key` does not exist the command is refused with `ERR not found`. |
| `NONSCALING` | The filter made does not add layers. |
| `ITEMS item ...` | The items to add, at least one. Last: everything after it is an item, even a word that is an option. |

An option is recognized by as many letters as you give, case ignored: `CAP` is `CAPACITY`. `N` and `NO` are `NONSCALING`, and `E` is `EXPANSION`; write out `NOCREATE` and `ERROR`.

## Reply

The array [`BF.MADD`](bf.madd.md) gives: one element per item, `1` if added, `0` if the filter says it may have been there, or an error element (a full non-scaling filter, a filter that cannot grow, the per-command limit; see [`BF.MADD`](bf.madd.md)).

## Errors

- `ERR not found`, for `NOCREATE` when `key` does not exist.
- `Bad capacity`, `Bad error rate` and `Bad expansion`, for a value out of range or not a number.
- `Unknown argument received`, for a word that is not an option before `ITEMS`.
- The arity error of any command, if there is no `ITEMS` or no item after it.
- `WRONGTYPE`, `ERR filter is too large` and `OOM`, as for [`BF.ADD`](bf.add.md).

## Examples

```
> BF.INSERT orders CAPACITY 500 ERROR 0.001 ITEMS o1 o2 o3
1) (integer) 1
2) (integer) 1
3) (integer) 1
> BF.INFO orders CAPACITY
1) (integer) 500
> BF.INSERT orders CAPACITY 9000 ITEMS o4
1) (integer) 1
> BF.INFO orders CAPACITY
1) (integer) 500
> BF.INSERT nothere NOCREATE ITEMS a
(error) ERR not found
> BF.INSERT quick ITEMS a b
1) (integer) 1
2) (integer) 1
> BF.INSERT bad ERROR 2 ITEMS a
(error) Bad error rate
> BF.INSERT bad FOO ITEMS a
(error) Unknown argument received
```
