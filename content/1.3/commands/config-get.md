---
title: "CONFIG GET"
description: "Returns the settings whose names match a glob-style pattern, * for all, as name-value pairs."
version: "1.3"
command: "CONFIG GET"
syntax: "CONFIG GET parameter [parameter ...]"
group: "server"
since: "1.1.0"
history: []
container: "CONFIG"
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
CONFIG GET parameter [parameter ...]
```

**Available since:** 1.1.0
<!-- generated: end -->
Returns the settings whose names match a glob-style pattern, `*` for all, as name-value pairs. Several patterns can be given at once, and a setting that matches more than one is returned once. A pattern that matches nothing gives an empty array, not an error.

`CONFIG GET bind` is the list of addresses the server listens on, `* -::*` by default: every IPv4 address, and every IPv6 address where the host has IPv6 (the `-` makes an address optional). `CONFIG GET appendfilename` answers `appendonly.aof` and `CONFIG GET dbfilename` answers `dump.kdb`, the files the server writes and loads whatever the command line or the configuration file said; neither can be changed to another name (`CONFIG SET appendfilename appendonly.aof` is taken, and does nothing). `enable-debug-command` is reported and cannot be set at run time. `CONFIG GET` lists no ACL users. Before 1.3, `appendfilename` and `dbfilename` answered an empty list, so a tool that takes a snapshot over the protocol (`SAVE`, then `CONFIG GET dir` and `CONFIG GET dbfilename`) could not find the file.

Values are given as `CONFIG SET` would take them, sizes in bytes. [Configuration](../reference/configuration.md) lists every setting, its default, and whether it can be changed at run time.

## Examples

```
> CONFIG GET maxmemory*
1) "maxmemory"
2) "0"
3) "maxmemory-policy"
4) "noeviction"
5) "maxmemory-samples"
6) "5"
7) "maxmemory-clients"
8) "0"
> CONFIG GET port bind
1) "bind"
2) "* -::*"
3) "port"
4) "6380"
> CONFIG GET nope
(empty array)
```
