---
title: "JSON.DEBUG MEMORY"
description: "Reports the size, in bytes, of each value path matches in the JSON document at key, or of the whole document with no path."
version: "1.3"
command: "JSON.DEBUG MEMORY"
syntax: "JSON.DEBUG MEMORY key [path]"
group: "json"
since: "1.1.0"
history: []
container: "JSON.DEBUG"
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
JSON.DEBUG MEMORY key [path]
```

**Available since:** 1.1.0
<!-- generated: end -->
Reports the size, in bytes, of each value `path` matches in the JSON document at `key`, or of the whole document with no path. Use it to find which parts of a document are large.

The size is the bytes the value takes in the server's memory, as in RedisJSON: the value itself and what it points to, so a small value takes several times its length as text. [`MEMORY USAGE`](memory-usage.md) gives the figure for the whole key, which counts the tree the document holds, since 1.3. A document is a tree of 32-byte nodes, and an array of 8 or more numbers that are all integers, or all floats, is one buffer, 8 bytes an element (4 for floats that are exactly 32-bit values), so a document takes an eighth to a sixteenth of the memory it took in 1.2 (an embedding of 1,536 floats in a document: 6,993 bytes, where 1.2.2 took 111,651). Replies, and the text a document is saved or synced as, are the same as before.

Before 1.2.1, `JSON.DEBUG MEMORY` reported the length of the value's compact JSON text, and `nil` for a key that did not exist.

A JSONPath reports on every value it matches; a legacy path on the first match only. See [JSON paths](../reference/json-paths.md).

## Reply

- A JSONPath: an array with one size per match; an empty array when nothing matches.
- A legacy path or no path: the size, as an integer.
- `ERR Path does not exist`, for a legacy path that matches nothing.
- For a key that does not exist, `0` with a legacy path or no path, and an empty array with a JSONPath.

## Examples

```
> JSON.SET d $ '{"name":"Ada","tags":["math","code"],"addr":{"city":"London"}}'
OK
> JSON.DEBUG MEMORY d
(integer) 629
> JSON.DEBUG MEMORY d $.name
1) (integer) 35
> JSON.DEBUG MEMORY d .tags
(integer) 168
> JSON.DEBUG MEMORY d '$.*'
1) (integer) 35
2) (integer) 168
3) (integer) 187
> MEMORY USAGE d
(integer) 933
> JSON.DEBUG MEMORY nokey
(integer) 0
```

On a key that holds another type the error is `Existing key has wrong Redis type`, as in RedisJSON; before 1.3 it was a `WRONGTYPE` error.
