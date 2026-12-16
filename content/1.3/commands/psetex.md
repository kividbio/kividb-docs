---
title: "PSETEX"
description: "Sets key to value and makes it expire after milliseconds."
version: "1.3"
command: "PSETEX"
syntax: "PSETEX key milliseconds value"
group: "string"
since: "1.1.0"
arity: 4
flags: ["write"]
acl_categories: ["slow", "string", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
PSETEX key milliseconds value
```

**Available since:** 1.1.0 · **ACL categories:** `@slow`, `@string`, `@write`
<!-- generated: end -->
Sets `key` to `value` and makes it expire after `milliseconds`. It is `SET key value PX milliseconds`.

## Reply

- `OK`.
- `ERR invalid expire time in PSETEX` if `milliseconds` is zero or negative.

## Examples

```
> PSETEX p 1500 v
OK
> PTTL p
(integer) 1500
```

## Number arguments

`milliseconds` is read as Redis reads an integer, since 1.3: `+5`, `007`, `-0`, a number with a space around it and `1.0` are refused with `ERR value is not an integer or out of range`, and the command does nothing. Before 1.3, some of these were taken as numbers.

```
> PSETEX k -0 v
(error) ERR value is not an integer or out of range
```
