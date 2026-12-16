---
title: "JSON.NUMINCRBY"
description: "Adds number to each number path matches."
version: "1.3"
command: "JSON.NUMINCRBY"
syntax: "JSON.NUMINCRBY key path number"
group: "json"
since: "1.1.0"
arity: 4
flags: ["write"]
acl_categories: ["json", "slow", "write"]
history: [{"release": "1.2.1", "change": "arity: -2 -> 4"}]
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
JSON.NUMINCRBY key path number
```

**Available since:** 1.1.0 · **ACL categories:** `@json`, `@slow`, `@write`

**History:**

- 1.2.1: arity: -2 -> 4
<!-- generated: end -->
Adds `number` to each number `path` matches. The result is an integer only when both numbers are integers, so a float stays a float even when the result is whole: `1.5` plus `1.5` is `3.0`, as in RedisJSON. Two integers whose sum does not fit a 64-bit integer fail with `ERR numeric overflow`, and a result that is not a finite number fails too; either way nothing changes, on every path.

Both are since 1.2.1. In 1.2.0, a whole result was stored as an integer (`3`, which `JSON.TYPE` then called `integer`), and an integer overflow gave a float. A client that reads such a result as an integer may need to change. An append-only file written by an earlier release replays to the new form, with the same numeric value, and an overflow it holds is refused on replay, so the value stays the integer.

## Reply

- A JSONPath: the new values, as one JSON array in a bulk string, with `null` where a match is not a number. In RESP3, an array of numbers.
- A legacy path: the new value of the last match under RESP2, and under RESP3 an array with the new value of every match.

A legacy path changes every number it matches, not only the first, as RedisJSON does (`..x` over `{"a":{"x":1},"b":{"x":10}}` adds to both). Before 1.3, only the first match changed. The command goes to replicas and the append-only file as it was sent, so a replica on an older version changes only the first match and ends with another document: upgrade replicas before their master, and run `BGREWRITEAOF` before upgrading if such commands are in the AOF, since an older log replayed on 1.3 changes every match.

## Errors

- `ERR Path does not exist or does not contains a number`, for a legacy path that matches no number.
- `bad input number`, when `number` is valid JSON that is not a number (`"x"`), and the parser's message after `ERR` (`ERR expected value at line 1 column 1`) when it is not JSON.
- `ERR could not perform this operation on a key that doesn't exist` when the key does not exist.
- `ERR numeric overflow`.
- `ERR result is not a finite number`.

## Examples

```
> JSON.SET d $ '{"name":"Ada","age":36}'
OK
> JSON.NUMINCRBY d $.age 2
"[38]"
> JSON.NUMINCRBY d .age 1
"39"
> JSON.NUMINCRBY d $.name 1
"[null]"
> JSON.SET f $ '{"x":1.5,"n":9223372036854775807}'
OK
> JSON.NUMINCRBY f $.x 1.5
"[3.0]"
> JSON.NUMINCRBY f $.n 1
(error) ERR numeric overflow
```

On a key that holds another type the error is `Existing key has wrong Redis type`, as in RedisJSON; before 1.3 it was a `WRONGTYPE` error.

A legacy path with several matches changes them all:

```
> JSON.SET m2 $ '{"a":{"x":1},"b":{"x":10}}'
OK
> JSON.NUMINCRBY m2 ..x 1
"11"
> JSON.GET m2
"{\"a\":{\"x\":2},\"b\":{\"x\":11}}"
```

Under RESP3 the same command replies `1) (integer) 3` and `2) (integer) 12` on the next call, one value for each match.
