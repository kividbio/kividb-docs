---
title: "FT.CONFIG HELP"
description: "Lists the search settings that FT.CONFIG GET and FT.CONFIG SET know, each with a description and its current value."
version: "1.3"
command: "FT.CONFIG HELP"
syntax: "FT.CONFIG HELP"
group: "vector-search"
since: "1.1.0"
history: []
container: "FT.CONFIG"
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
FT.CONFIG HELP
```

**Available since:** 1.1.0
<!-- generated: end -->
Lists the search settings that [`FT.CONFIG GET`](ft.config-get.md) and [`FT.CONFIG SET`](ft.config-set.md) know, each with a description and its current value. With a name or glob-style pattern, matched without regard to case, it lists only the settings that match, and an empty array if none do.

Each entry is the setting's name, then `Description` and RediSearch's one-line description of the setting, then `Value` and the value. [`FT.CONFIG`](ft.config.md) and [`FT.CONFIG SET`](ft.config-set.md) say which settings KiviDB acts on. Until 1.2.2 every description was an empty string.

## Reply

An array with an entry for each setting, 23 in all.

## Examples

```
> FT.CONFIG HELP *timeout
1) 1) "TIMEOUT"
   2) "Description"
   3) "Query (search) timeout"
   4) "Value"
   5) "0"
2) 1) "ON_TIMEOUT"
   2) "Description"
   3) "Action to perform when search timeout is exceeded (choose RETURN or FAIL)"
   4) "Value"
   5) "return"
> FT.CONFIG HELP DEFAULT_DIALECT
1) 1) "DEFAULT_DIALECT"
   2) "Description"
   3) "Set RediSearch default dialect version through the lifetime of the server."
   4) "Value"
   5) "1"
```
