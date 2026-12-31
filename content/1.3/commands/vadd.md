---
title: "VADD"
description: "Adds an element with its vector to the vector set at key, or replaces an element's vector."
version: "1.3"
command: "VADD"
syntax: "VADD key [REDUCE dim] [DISTANCE L2|COSINE|INNERPRODUCT] (FP32 | VALUES num) vector element [SETATTR json] [NOQUANT|Q8|BIN] [EF n] [M n]"
group: "vector-set"
since: "1.1.0"
arity: -2
flags: ["write"]
acl_categories: ["slow", "vector", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
VADD key [REDUCE dim] [DISTANCE L2|COSINE|INNERPRODUCT] (FP32 | VALUES num) vector element [SETATTR json] [NOQUANT|Q8|BIN] [EF n] [M n]
```

**Available since:** 1.1.0 · **ACL categories:** `@slow`, `@vector`, `@write`
<!-- generated: end -->
Adds an element with its vector to the vector set at `key`, or replaces an element's vector. A key that does not exist is created. Every vector of a set has the same number of dimensions as the first. See [Vector sets](../guides/vector-sets.md).

## Options

| Option | Effect |
|---|---|
| `VALUES n x1 ... xn` | The vector, as `n` numbers. |
| `FP32 blob` | The vector, as little-endian 32-bit floats. |
| `DISTANCE COSINE \| L2 \| IP` | How similarity is measured, before the vector or after the element; `INNERPRODUCT` is taken for `IP`. KiviDB's own: Redis 8.10's vector sets are cosine only, and refuse the word. Left out, a new set is `COSINE` and an existing one keeps its own. |
| `SETATTR json` | Attach JSON attributes to the element. An empty string takes them away. Left out for an element that is in the set, its attributes stay: see below. |
| `NOQUANT \| Q8 \| BIN` | After the element: how the set keeps its vectors, as 32-bit floats (the default), 8-bit integers or one bit a dimension. Given to the `VADD` that creates the set; see below. |
| `M n` | The links each element keeps in the set's graph, 4 to 4096: 16 by default. Given to the `VADD` that creates the set. |
| `EF n` | Accepted, from 1 to 1,000,000. |
| `REDUCE dim` | Refused: vectors are kept at the dimension they are given. |

A set keeps the quantization and `M` of the `VADD` that created it. A later `VADD` that names another quantization, or another `M`, is refused; one that names neither takes the set's, and a set created with a non-default `M` refuses a `VADD` without `M`. A set created with no quantization option stays `f32` and accepts `VADD`s that name one. [`VINFO`](vinfo.md) shows `quant-type` (`f32`, `int8` or `bin`) and `hnsw-m`.

Until 1.2.2, `NOQUANT`, `Q8` and `BIN` were accepted and every vector was kept as 32-bit floats.

Since 1.3.3, a `VADD` of an element that is in the set keeps the attributes it has, as in Redis, unless `SETATTR` gives others: `SETATTR ""` takes them away. In 1.3.2 and earlier, the attributes of such an element were removed unless the `VADD` gave them again.

## Reply

`1` if the element is new, `0` if its vector was replaced.

## Errors

- `ERR Vector dimension mismatch - got 2 but set has 3`: a vector of another size than the set's.
- `ERR invalid vector specification`: a vector it cannot read: a count that does not match the numbers, a number that is not one, `NaN`, `VALUES 0`, a quantization option written before the vector, or, in a set made with `Q8`, an infinite component.
- `ERR invalid option after element`: an option it does not know, or one without its value.
- `ERR invalid M`, `ERR invalid EF`: a value out of range.
- `ERR asked quantization mismatch with existing vector set`, `ERR asked M value mismatch with existing vector set`: another quantization or `M` than the set's.
- `ERR invalid DISTANCE: use COSINE, L2 or IP`: a distance it does not know; `ERR asked distance mismatch with existing vector set`: one other than the set's.
- `ERR REDUCE is not supported by KiviDB: vectors are kept at the dimension they are given`.

The errors are Redis 8.10's, except those for `DISTANCE` and `REDUCE`.

Since 1.3.1, a set kept as 32-bit floats (the default and `NOQUANT`) refuses a component of `inf`, as a `Q8` or `BIN` set does and every set does for `nan`: `ERR invalid vector specification`. No distance to such a vector is a number. A set that holds one already (made by 1.3.0 or earlier) keeps it, and a replica, the append-only file and a snapshot still take one that is there: [`VSIM`](vsim.md) on that set can reply with an empty array until [`VREM`](vrem.md) of the element puts that right.

## Examples

```
> VADD points VALUES 3 1 0 0 a
(integer) 1
> VADD points VALUES 3 0.9 0.1 0 b
(integer) 1
> VADD points VALUES 3 0 1 0 c SETATTR '{"color":"red","size":3}'
(integer) 1
> VADD points VALUES 2 1 0 d
(error) ERR Vector dimension mismatch - got 2 but set has 3
> VADD points VALUES 3 1 0 0 d FOO
(error) ERR invalid option after element
> VADD points DISTANCE L2 VALUES 3 1 0 0 d
(error) ERR asked distance mismatch with existing vector set
> VADD points VALUES 3 1 0 0 d M 32
(error) ERR asked M value mismatch with existing vector set
> VADD points REDUCE 2 VALUES 3 1 0 0 d
(error) ERR REDUCE is not supported by KiviDB: vectors are kept at the dimension they are given
> VADD q VALUES 4 1 0.5 -0.25 0 a Q8
(integer) 1
> VADD q VALUES 4 0.9 0.6 -0.2 0.1 b BIN
(error) ERR asked quantization mismatch with existing vector set
> VADD q Q8 VALUES 4 0.9 0.6 -0.2 0.1 b
(error) ERR invalid vector specification
```

## Attributes of an element that is there

```
> VADD v VALUES 2 1 0 cat SETATTR '{"price":60}'
(integer) 1
> VADD v VALUES 2 0 1 cat
(integer) 0
> VGETATTR v cat
"{\"price\":60}"
> VADD v VALUES 2 1 1 cat SETATTR ""
(integer) 0
> VGETATTR v cat
(nil)
```

## Mixed versions

A `Q8` or `BIN` set is kept in a snapshot format 1.2 does not read, and is sent only to replicas that announce they can take it. Upgrade replicas first, and create quantized sets once every node runs 1.3.
