---
title: "HGETDEL"
description: "Returns the values of fields of the hash at key and deletes those fields, in one step."
version: "1.3"
command: "HGETDEL"
syntax: "HGETDEL key FIELDS numfields field [field ...]"
group: "hash"
since: "1.1.0"
arity: -5
flags: ["write"]
acl_categories: ["hash", "slow", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
HGETDEL key FIELDS numfields field [field ...]
```

**Available since:** 1.1.0 · **ACL categories:** `@hash`, `@slow`, `@write`
<!-- generated: end -->
Returns the values of fields of the hash at `key` and deletes those fields, in one step. `numfields` is how many fields follow. A hash left with no fields is deleted.

## Reply

- An array with one element per field: the value, or `nil` for a field that did not exist.

## Examples

```
> HSET g x 1 y 2
(integer) 2
> HGETDEL g FIELDS 2 x nope
1) "1"
2) (nil)
> HGETALL g
1) "y"
2) "2"
```

## Number arguments

`numfields` is read as Redis reads an integer, since 1.3: `+5`, `007`, `-0`, a number with a space around it and `1.0` are refused with `ERR Number of fields must be a positive integer`, and the command does nothing. Before 1.3, some of these were taken as numbers.

```
> HGETDEL hh FIELDS +1 f
(error) ERR Number of fields must be a positive integer
```
