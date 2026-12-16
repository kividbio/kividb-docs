---
title: "ACL GENPASS"
description: "Returns a random password, as hexadecimal digits, from the system's secure random source."
version: "1.3"
command: "ACL GENPASS"
syntax: "ACL GENPASS [bits]"
group: "acl"
since: "1.1.0"
history: []
container: "ACL"
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
ACL GENPASS [bits]
```

**Available since:** 1.1.0
<!-- generated: end -->
Returns a random password, as hexadecimal digits, from the system's secure random source. `bits` is how much randomness, 256 by default, rounded up to a multiple of 4: each digit is 4 bits. Before 1.2, `bits` from 1 to 4 gave an empty string.

## Examples

```
> ACL GENPASS
"010d74e049c40b2e66cb9e3e8646c5bbba33d0f53eff04f45f80d2ef17534a5d"
> ACL GENPASS 32
"28de2381"
> ACL GENPASS 4
"d"
```

## Number arguments

`bits` is read as Redis reads an integer, since 1.3: `+5`, `007`, `-0`, a number with a space around it and `1.0` are refused with `ERR value is not an integer or out of range`, and the command does nothing. Before 1.3, some of these were taken as numbers.

```
> ACL GENPASS +16
(error) ERR value is not an integer or out of range
```
