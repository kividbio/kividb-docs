---
title: "ACL SAVE"
description: "Writes every user in memory, with its rules and passwords, to the ACL file, so that they are there after a restart."
version: "1.3"
command: "ACL SAVE"
syntax: "ACL SAVE"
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
ACL SAVE
```

**Available since:** 1.1.0
<!-- generated: end -->
Writes every user in memory, with its rules and passwords, to the ACL file, so that they are there after a restart. Users made or changed with [`ACL SETUSER`](acl-setuser.md) or deleted with [`ACL DELUSER`](acl-deluser.md) live in memory only until `ACL SAVE`: nothing writes the file on its own, at shutdown included.

The file is the one the [`aclfile`](../reference/configuration.md#aclfile) setting names, given at startup (`--aclfile <path>`, or `aclfile` in the config file); `CONFIG SET` cannot change it. The server must have been started with one: it reads the file at startup, and does not start if the file is missing or has an error, so create it, even empty, before the first start.

The file is replaced as a whole: the server writes `<path>.tmp` and renames it over the file, so a crash part way leaves the old file. It writes one `user <name> <rules...>` line per user, `default` first and the others by name, in the form [`ACL LIST`](acl-list.md) prints and [`ACL LOAD`](acl-load.md) reads. Passwords are written as their SHA-256, after `#`, never in clear. Nothing else in a hand-edited file is kept.

Without an `aclfile`, `ACL SAVE` is refused, and the users are kept in the configuration file instead: since 1.3, [`CONFIG REWRITE`](config-rewrite.md) writes one `user` line for each user, `default` first, with the passwords as `#<sha256>` hashes, and the config file takes `user <name> <rules...>` lines, read as a line of an ACL file is. The `default` user has a line only when it is not the user `requirepass` gives by itself, and a `user default` line wins over `requirepass`. A config file with `user` lines and an `aclfile` both is refused at start-up, as Redis refuses it. On a server started from a config file with an `alice` line, `ACL SETUSER bob on >pw %R~* -@all +@read` followed by `CONFIG REWRITE` leaves both users in the file, as `user alice on #1ec1c26b... ~cache:* &news -@all +get +set` and `user bob on #30c952fa... %R~* resetchannels -@all +@read`. Before 1.3, `CONFIG REWRITE` wrote no users and the config file took no `user` lines.

Users are not replicated: save on each node, or copy the file to the others and `ACL LOAD` it there. See [Security](../guides/security.md#keeping-users).

## Reply

- `OK`.
- `ERR This KiviDB instance is not configured to use an ACL file. You may want to specify users via the ACL SETUSER command and make sure to also set an aclfile configuration directive.` without an `aclfile`.
- `ERR saving ACL file: <reason>` if the file cannot be written.

## Examples

```
> ACL SETUSER app on >app-password ~app:* +@read +@write -@dangerous
OK
> ACL SAVE
OK
```

The file then holds:

```
user default on nopass ~* &* +@all
user app on #c0741d74e1d41a97476cbf1e058018439fd032d4b3d83e281b705b5547a07077 ~app:* resetchannels -@all +@read +@write -@dangerous
```
