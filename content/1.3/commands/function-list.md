---
title: "FUNCTION LIST"
description: "Returns every library, or those whose names match LIBRARYNAME pattern, with its functions, each with its description and flags."
version: "1.3"
command: "FUNCTION LIST"
syntax: "FUNCTION LIST [LIBRARYNAME pattern] [WITHCODE]"
group: "scripting"
since: "1.1.0"
history: []
container: "FUNCTION"
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
FUNCTION LIST [LIBRARYNAME pattern] [WITHCODE]
```

**Available since:** 1.1.0
<!-- generated: end -->
Returns every library, or those whose names match `LIBRARYNAME pattern`, with its functions, each with its description and flags. `WITHCODE` adds the library's code.

The reply follows the client's protocol, since 1.3. Under RESP2 it is arrays of name and value, as below. Under RESP3 each library and each function is a map, a function without a description has a null description, and `flags` is a set of simple strings. Before 1.3, RESP3 clients got the RESP2 arrays, with `$-1` for the null, which redis-py's RESP3 parser refused.

## Examples

```
> FUNCTION LIST
1) 1) "library_name"
   2) "mylib"
   3) "engine"
   4) "LUA"
   5) "functions"
   6) 1) 1) "name"
         2) "hello"
         3) "description"
         4) (nil)
         5) "flags"
         6) (empty array)
      2) 1) "name"
         2) "getk"
         3) "description"
         4) "read a key"
         5) "flags"
         6) 1) "no-writes"
```

Over RESP3 (`HELLO 3`), for the same libraries:

```
> FUNCTION LIST
1) 1# "library_name" => "mylib"
   2# "engine" => "LUA"
   3# "functions" => 1) 1# "name" => "hello"
          2# "description" => (nil)
          3# "flags" => (empty set)
       2) 1# "name" => "getk"
          2# "description" => "read a key"
          3# "flags" => 1) no-writes
```
