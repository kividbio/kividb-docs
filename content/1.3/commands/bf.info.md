---
title: "BF.INFO"
description: "Gives the size and parameters of the Bloom filter at key, or one of them."
version: "1.3"
command: "BF.INFO"
syntax: "BF.INFO key [CAPACITY | SIZE | FILTERS | ITEMS | EXPANSION]"
group: "bloom-filter"
since: "1.3.0"
arity: -2
flags: ["fast", "readonly"]
acl_categories: ["bloom", "fast", "read"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
BF.INFO key [CAPACITY | SIZE | FILTERS | ITEMS | EXPANSION]
```

**Available since:** 1.3.0 · **ACL categories:** `@bloom`, `@fast`, `@read`
<!-- generated: end -->
Gives the size and parameters of the Bloom filter at `key`, or one of them.

## Options

| Option | Gives |
|---|---|
| `CAPACITY` | The items the filter holds in all its layers at the error rate: the sum of the layers' capacities. |
| `SIZE` | The bytes of the filter's layers, as Redis counts them. [`MEMORY USAGE`](memory-usage.md) gives what the key takes here. |
| `FILTERS` | The number of layers. |
| `ITEMS` | The number of items added, as [`BF.CARD`](bf.card.md). |
| `EXPANSION` | The expansion factor; nil for a filter that does not scale. |

## Reply

Without an option, a map of five fields, as an array of name and value in RESP2: `Capacity`, `Size`, `Number of filters`, `Number of items inserted` and `Expansion rate`. With one, an array of one value (a map of one field in RESP3).

## Errors

- `ERR not found`, if `key` does not exist.
- `Invalid information value`, for an option that is not one of the five.
- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

```
> BF.RESERVE visitors 0.01 1000
OK
> BF.MADD visitors alice bob carol
1) (integer) 1
2) (integer) 1
3) (integer) 1
> BF.INFO visitors
1) Capacity
2) (integer) 1000
3) Size
4) (integer) 1480
5) Number of filters
6) (integer) 1
7) Number of items inserted
8) (integer) 3
9) Expansion rate
10) (integer) 2
> BF.INFO visitors ITEMS
1) (integer) 3
> MEMORY USAGE visitors
(integer) 1656
> BF.RESERVE fixed 0.01 10 NONSCALING
OK
> BF.INFO fixed EXPANSION
1) (nil)
> BF.INFO visitors COLOUR
(error) Invalid information value
```

In RESP3 the map comes as a map:

```
> BF.INFO visitors
1# Capacity => (integer) 1000
2# Size => (integer) 1480
3# Number of filters => (integer) 1
4# Number of items inserted => (integer) 3
5# Expansion rate => (integer) 2
```
