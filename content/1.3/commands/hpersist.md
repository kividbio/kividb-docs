---
title: "HPERSIST"
description: "Removes the expiry of fields of the hash at key."
version: "1.3"
command: "HPERSIST"
syntax: "HPERSIST key FIELDS numfields field [field ...]"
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
HPERSIST key FIELDS numfields field [field ...]
```

**Available since:** 1.1.0 · **ACL categories:** `@hash`, `@slow`, `@write`
<!-- generated: end -->
Removes the expiry of fields of the hash at `key`.

## Reply

An array with one element per field:
- `1`: the expiry was removed;
- `-1`: the field had none;
- `-2`: no such field, or no such key.

## Examples

```
> HSET s token abc user ada
(integer) 2
> HEXPIRE s 100 FIELDS 2 token user
1) (integer) 1
2) (integer) 1
> HPERSIST s FIELDS 3 token user nope
1) (integer) 1
2) (integer) 1
3) (integer) -2
```

## Number arguments

`numfields` is read as Redis reads an integer, since 1.3: `+5`, `007`, `-0`, a number with a space around it and `1.0` are refused with `ERR Number of fields must be a positive integer`, and the command does nothing. Before 1.3, some of these were taken as numbers.

```
> HPERSIST hh FIELDS +1 f
(error) ERR Number of fields must be a positive integer
```
