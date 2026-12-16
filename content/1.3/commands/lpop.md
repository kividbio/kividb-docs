---
title: "LPOP"
description: "Removes and returns the first element of the list at key."
version: "1.3"
command: "LPOP"
syntax: "LPOP key [count]"
group: "list"
since: "1.1.0"
arity: -2
flags: ["fast", "write"]
acl_categories: ["fast", "list", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
LPOP key [count]
```

**Available since:** 1.1.0 · **ACL categories:** `@fast`, `@list`, `@write`
<!-- generated: end -->
Removes and returns the first element of the list at `key`. With `count`, removes and returns up to that many. A list left empty is deleted.

## Reply

- The element, or `nil` if the key does not exist.
- With `count`: an array of up to `count` elements, or `nil` if the key does not exist.

## Examples

```
> RPUSH l a b c
(integer) 3
> LPOP l
"a"
> LPOP l 5
1) "b"
2) "c"
> EXISTS l
(integer) 0
```

## Number arguments

`count` is read as Redis reads an integer, since 1.3: `+5`, `007`, `-0`, a number with a space around it and `1.0` are refused with `ERR value is out of range, must be positive`, and the command does nothing. Before 1.3, some of these were taken as numbers.

```
> LPOP ll +1
(error) ERR value is out of range, must be positive
```
