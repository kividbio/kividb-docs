---
title: "SETEX"
description: "Sets key to value and makes it expire after seconds."
version: "1.3"
command: "SETEX"
syntax: "SETEX key seconds value"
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
SETEX key seconds value
```

**Available since:** 1.1.0 · **ACL categories:** `@slow`, `@string`, `@write`
<!-- generated: end -->
Sets `key` to `value` and makes it expire after `seconds`. It is `SET key value EX seconds`.

## Reply

- `OK`.
- `ERR invalid expire time in SETEX` if `seconds` is zero or negative.

## Examples

```
> SETEX session 100 data
OK
> TTL session
(integer) 100
```

## Number arguments

`seconds` is read as Redis reads an integer, since 1.3: `+5`, `007`, `-0`, a number with a space around it and `1.0` are refused with `ERR value is not an integer or out of range`, and the command does nothing. Before 1.3, some of these were taken as numbers.

```
> SETEX k 007 v
(error) ERR value is not an integer or out of range
```
