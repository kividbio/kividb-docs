---
title: "ACL SETUSER"
description: "Creates the user username, or changes it, by applying rules from left to right."
version: "1.3"
command: "ACL SETUSER"
syntax: "ACL SETUSER"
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
ACL SETUSER
```

**Available since:** 1.1.0
<!-- generated: end -->
Creates the user `username`, or changes it, by applying rules from left to right. A user that does not exist starts with no permissions, disabled.

## Rules

| Rule | Effect |
|---|---|
| `on`, `off` | Enable or disable the user. A disabled user cannot log in. |
| `>password`, `<password` | Add or remove a password. A user can have several. |
| `#sha256`, `!sha256` | Add or remove a password by its SHA-256 hash. |
| `nopass`, `resetpass` | Allow any password, or remove every password. |
| `+command`, `-command` | Allow or deny a command; `command\|subcommand` for one subcommand. |
| `+@category`, `-@category` | Allow or deny a category of commands; [`ACL CAT`](acl-cat.md) lists them. `+@all` and `-@all` are every command. |
| `~pattern` | Allow reading and writing keys matching a glob-style pattern; `~*` or `allkeys` for all. |
| `%R~pattern`, `%W~pattern`, `%RW~pattern` | Allow only reading, only writing, or both, for matching keys. |
| `&pattern` | Allow publishing and subscribing to matching channels; `allchannels` for all. A user with none cannot use pub/sub. |
| `resetkeys`, `resetchannels` | Remove every key, or channel, pattern. |
| `reset` | Back to a new user's state. |

Key and channel patterns (`~`, `%R~`, `%W~`, `%RW~`, `&`, also in selectors) and passwords can be any bytes, and a pattern matches a key's or channel's bytes exactly; [`ACL LIST`](acl-list.md), [`ACL GETUSER`](acl-getuser.md), the `object` of [`ACL LOG`](acl-log.md) and the ACL file give a pattern's own bytes, as Redis writes them. A pattern may be empty, since 1.3.3, as in Redis: `~`, `%R~`, `%W~`, `%RW~` and `&` match the empty key or channel and nothing else, alone, beside other patterns (`~pre* ~`) and in a selector (`(~ +get)`). In 1.3.2 and earlier, an empty pattern was a syntax error. A pattern with white space (any Unicode white space) or a NUL in it, and a user name with white space, is refused, so that what is taken is saved by `ACL SAVE` and reads back the same: `ACL SETUSER bad on "~a b"` is `ERR Error in ACL SETUSER modifier '~a b': Syntax error`, and `ACL SETUSER "bad name" on` is `ERR Usernames can't contain spaces or null characters`. In an ACL file a rule that begins with a quote is read as Redis reads a quoted one, and a file written by 1.2 loads to the same users and rules. A file with a pattern that is not UTF-8 in it is refused by 1.2 at start-up and by its `ACL LOAD`: remove the pattern before a downgrade.

Command rules apply in order, so the last one that names a command decides for it: `-@all +get +set` allows only `GET` and `SET`. With an ACL file configured (`aclfile`), the change is saved to it at once.

## Reply

- `OK`.
- `ERR Error in ACL SETUSER modifier '...': Syntax error` for a rule that is not one; nothing changes.

Since 1.3.1, `%R~pattern` and `%W~pattern` for the same pattern make `~pattern`: a user given both may run a command that reads and writes a key of that pattern (`LMOVE`, `SMOVE`, `INCR`), and [`ACL LIST`](acl-list.md) and [`ACL GETUSER`](acl-getuser.md) show `~pattern`, as in Redis. Two different patterns are still taken one at a time. `%R~*` and `%W~*` make every key, and more patterns may follow them. [`ACL SAVE`](acl-save.md) and `CONFIG REWRITE` write the two rules, so that a file reads back to the same user, and 1.3.0 reads it.

## Examples

```
> ACL SETUSER alice on >s3cret ~cache:* &news -@all +get +set
OK
> ACL SETUSER bob on >pw %R~* -@all +@read
OK
> ACL SETUSER dave nosuchrule
(error) ERR Error in ACL SETUSER modifier 'nosuchrule': Syntax error
> ACL SETUSER bad on "~a b"
(error) ERR Error in ACL SETUSER modifier '~a b': Syntax error
> ACL SETUSER "bad name" on
(error) ERR Usernames can't contain spaces or null characters
```

Then, logged in as alice:

```
> AUTH alice s3cret
OK
> SET cache:1 v
OK
> SET other v
(error) NOPERM User alice has no permissions to access the 'other' key
> DEL cache:1
(error) NOPERM User alice has no permissions to run the 'del' command
```
