---
title: "JSON.RESP"
description: "Returns each value path matches in RESP rather than JSON text: null as nil, booleans as true and false, integers as integers, other numbers and strings as bulk strings, an array as [ followed by its…"
version: "1.3"
command: "JSON.RESP"
syntax: "JSON.RESP key [path]"
group: "json"
since: "1.1.0"
arity: -2
flags: ["readonly"]
acl_categories: ["json", "read", "slow"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
JSON.RESP key [path]
```

**Available since:** 1.1.0 · **ACL categories:** `@json`, `@read`, `@slow`
<!-- generated: end -->
Returns each value `path` matches in RESP rather than JSON text: `null` as `nil`, booleans as `true` and `false`, integers as integers, other numbers and strings as bulk strings, an array as `[` followed by its elements, an object as `{` followed by its names and values.

Under RESP3 a number that is not an integer is a double, written with an exponent where it needs one (`1e+300`), not as the bulk string of its JSON text. Before 1.3 a float was sent as the bulk string of its JSON text.

## Examples

```
> JSON.SET d $ '{"name":"Ada","tags":[],"active":true}'
OK
> JSON.RESP d
1) {
2) "name"
3) "Ada"
4) "tags"
5) 1) [
6) "active"
7) true
```

On a key that holds another type the error is `Existing key has wrong Redis type`, as in RedisJSON; before 1.3 it was a `WRONGTYPE` error.
