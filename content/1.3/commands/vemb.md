---
title: "VEMB"
description: "Returns the vector of element in the vector set at key, as one number per dimension."
version: "1.3"
command: "VEMB"
syntax: "VEMB key element [RAW]"
group: "vector-set"
since: "1.1.0"
arity: -2
flags: ["readonly"]
acl_categories: ["read", "slow", "vector"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
VEMB key element [RAW]
```

**Available since:** 1.1.0 · **ACL categories:** `@read`, `@slow`, `@vector`
<!-- generated: end -->
Returns the vector of `element` in the vector set at `key`, as one number per dimension. Use it to read a stored vector back, to compare it, copy it into another set, or pass it to [`VSIM`](vsim.md) as a query.

The numbers are doubles, as Redis gives them, so a 32-bit float shows its full value: `0.9` reads back as `0.8999999761581421`. In a `Q8` set they are the values the stored 8-bit integers stand for; in a `BIN` set, `1` or `-1` for each dimension's sign. Over RESP3 they are doubles; over RESP2, strings.

With `RAW`, the reply is the stored form: an array of the quantization (`f32`, `int8` or `bin`), the bytes, the vector's norm, and for `int8` the range the integers were scaled to. Any other option is `ERR invalid option`.

Until 1.2.2, the numbers were written in their shortest form (`"0.9"`), and `RAW` gave one string of 32-bit floats.

## Reply

- An array of numbers; with `RAW`, an array of the stored form.
- `nil` if the key or the element does not exist.
- `WRONGTYPE` if the key holds another type.

## Examples

```
> VADD points VALUES 3 0.9 0.1 0 b
(integer) 1
> VEMB points b
1) "0.8999999761581421"
2) "0.10000000149011612"
3) "0"
> VEMB points nope
(nil)
> VEMB points b FOO
(error) ERR invalid option
> VADD q VALUES 4 1 0.5 -0.25 0 a Q8
(integer) 1
> VEMB q a
1) "1"
2) "0.5039370059967041"
3) "-0.25196850299835205"
4) "0"
> VEMB q a RAW
1) int8
...
> HELLO 3
...
> VEMB points b
1) (double) 0.8999999761581421
2) (double) 0.10000000149011612
3) (double) 0
```
