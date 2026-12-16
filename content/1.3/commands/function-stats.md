---
title: "FUNCTION STATS"
description: "Returns the function running, if any (its name, command and duration so far), and the number of libraries and functions."
version: "1.3"
command: "FUNCTION STATS"
syntax: "FUNCTION STATS"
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
FUNCTION STATS
```

**Available since:** 1.1.0
<!-- generated: end -->
Returns the function running, if any (its name, command and duration so far), and the number of libraries and functions.

The reply follows the client's protocol, since 1.3. Under RESP2 it is the arrays below. Under RESP3 the reply, `engines` and each engine are maps, and `running_script` is null when nothing runs. Before 1.3, RESP3 clients got the RESP2 arrays, with `$-1` for the null, which redis-py's RESP3 parser refused.

## Examples

```
> FUNCTION STATS
1) "running_script"
2) (nil)
3) "engines"
4) 1) "LUA"
   2) 1) "libraries_count"
      2) (integer) 1
      3) "functions_count"
      4) (integer) 2
```

Over RESP3 (`HELLO 3`):

```
> FUNCTION STATS
1# "running_script" => (nil)
2# "engines" => 1# "LUA" => 1# "libraries_count" => (integer) 1
        2# "functions_count" => (integer) 2
```
