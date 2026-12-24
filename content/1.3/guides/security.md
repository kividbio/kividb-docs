---
title: "Security"
description: "Protect a KiviDB server: protected mode, passwords, users and ACL rules, TLS, the cluster bus, and the commands to keep from clients."
version: "1.3"
weight: 150
---

A KiviDB server holds whatever its clients put in it, and does whatever any client that can connect and log in asks: read every key, delete them all, change its settings. Protect it by who can reach it, who can log in, and what each one may do.

## Who can reach it

Keep the server on a private network, with a firewall in front of its port (6380) and, in a cluster, its bus port (6380 + 10000). A server reachable from the internet will be found.

The default [`bind`](../reference/configuration.md#bind) is `* -::*`: the server listens on every IPv4 address and on every IPv6 address the machine has, so a firewall has to cover both families. Since 1.3.0 an IPv6 socket accepts IPv6 clients only. To listen on fewer addresses, list them, up to 16: `--bind "127.0.0.1 -::1"` listens on the loopback addresses and skips `::1` without an error where the machine has no IPv6. `--bind ::` listens on IPv6 only. Until 1.2.2 the default was `0.0.0.0`, IPv4 only.

### Protected mode

A server started without a password, and without [`bind`](../reference/configuration.md#bind), accepts clients from its own machine only, 127.0.0.0/8 and `::1`; others, over IPv4 or IPv6, are refused, with a reply that says why:

```
-DENIED KiviDB is running in protected mode because protected mode is enabled and no password is set for the default user. ...
```

That is [protected mode](../reference/configuration.md#protected-mode). It stops applying as soon as the `default` user has a password, `bind` is given (any address, even `0.0.0.0`), or `protected-mode no` is set. It is checked when a client connects. In Redis 7 and later, `bind` alone does not turn it off.

The Docker image starts the server with `--protected-mode no`, since a container's clients are never on its loopback address; arguments given to `docker run` replace that. Set a password.

### Too many clients

[`maxclients`](../reference/configuration.md#maxclients) (10000) caps the clients connected at once, plaintext and TLS together; one more is closed, a plaintext one after `ERR max number of clients reached`. At startup the server raises its open-file limit to fit, if the system allows it, and lowers `maxclients` otherwise, with a warning. Enforced since 1.1.3.

## Who can log in

### A password

```
kividb --requirepass "a long random password"
```

Clients then log in before anything else:

```
> PING
(error) NOAUTH Authentication required.
> AUTH "a long random password"
OK
```

While the `default` user has no password, `AUTH` with a password alone is refused, as in Redis: `ERR AUTH <password> called without any password configured for the default user. Are you sure your configuration is correct?`. A client configured with a password for a server that has none gets this error when it connects. Before 1.2, it replied `OK`.

Before logging in, a client may send only `AUTH`, `HELLO` with `AUTH`, `QUIT` and `RESET`, of at most 10 arguments of 16 KB each. [`ACL GENPASS`](../commands/acl-genpass.md) makes a good password.

There is no delay after a failed login, as in Redis: with a password that is short enough to guess, a client that can connect can try many a second. Use a long, random one. Passwords are kept as their SHA-256. A password is any bytes, as in Redis; before 1.2.1, one that was not UTF-8 was read as an empty one.

### Users

Beyond the `default` user, [`ACL SETUSER`](../commands/acl-setuser.md) makes users, each with its own passwords and what it may do. A new user starts with no rights:

```
> ACL SETUSER app on >app-password ~app:* +@read +@write -@dangerous
OK
> ACL SETUSER reporting on >report-password %R~* +@read
OK
```

A client logs in as one with `AUTH username password`. What it is refused gets `NOPERM`:

```
> AUTH app app-password
OK
> SET app:1 x
OK
> SET other x
(error) NOPERM User app has no permissions to access the 'other' key
> FLUSHALL
(error) NOPERM User app has no permissions to run the 'flushall' command
```

| Rule | Means |
|---|---|
| `on`, `off` | The user can log in, or not. |
| `>password`, `<password`, `#sha256`, `nopass`, `resetpass` | Add a password, remove one, add one by its SHA-256, allow any password, remove them all. |
| `~pattern`, `%R~pattern`, `%W~pattern`, `allkeys`, `resetkeys` | Keys it may read and write, only read, only write, any key, none. |
| `&pattern`, `allchannels`, `resetchannels` | Pub/Sub channels it may use. |
| `+@category`, `-@category`, `+command`, `-command`, `+command\|sub` | Commands it may run, by [category](../commands/acl-cat.md) or one by one. |
| `readonly` | No write commands: `-@write`. |

| `(...)`, `clearselectors` | Selectors: another set of keys and commands that also applies. |
| `reset` | Back to a user with no rights. |

The categories are Redis's since 1.2.1, and apply to existing users as soon as the server is upgraded. `@connection` holds `AUTH`, `CLIENT`, `COMMAND`, `ECHO`, `HELLO`, `PING`, `QUIT`, `RESET`, `SELECT`, `READONLY`, `READWRITE`, `ASKING`, `WAIT` and `WAITAOF`. `SELECT` is not in `@write`, nor `WAIT` and `WAITAOF` in `@read`, `@keyspace` or `@generic`, where 1.2.0 had them. So a user of `+@read +@write` needs `+select` (or `+@connection`) to change databases, and `+wait +waitaof` to wait for replicas; a user of `+@all -@write` may `SELECT`. `ACL WHOAMI`, `ACL CAT`, `ACL GENPASS` and `ACL HELP` are not in `@admin` or `@dangerous`.

[`ACL DRYRUN`](../commands/acl-dryrun.md) says whether a user may run a command, without running it; [`ACL LOG`](../commands/acl-log.md) lists recent refusals and failed logins, as Redis lists them: the ten newest without a count, up to [`acllog-max-len`](../reference/configuration.md#acllog-max-len) (128) kept, and a refusal like a recent one counted in that entry rather than added again. Its fields have been Redis's, in Redis's order, since 1.2.1 (`entry-id`, not `id`).

### Keeping users

Users made with `ACL SETUSER` are kept in memory only. To keep them across restarts, define them in the configuration file, one `user` line each, or start the server with an [`aclfile`](../reference/configuration.md#aclfile), and write them to it with [`ACL SAVE`](../commands/acl-save.md); `ACL SETUSER` does not write it. [`ACL LOAD`](../commands/acl-load.md) reads the file again, and replaces every user with it. The file has a `user name rules...` line for each:

```
user default on #5fcf82bc... ~* &* +@all
user app on #2a4cdf0b... ~app:* resetchannels -@all +@read +@write -@dangerous
```

The configuration file takes the same lines, `user reader on >secret ~cache:* +get`, and [`CONFIG REWRITE`](../commands/config-rewrite.md) writes the users the server holds back to it, with their password hashes, when no `aclfile` is set; it refuses to run when the server was started without a configuration file. Defining users both ways stops the server at start:

```
[FATAL] the config file has 'user' lines and 'aclfile' is set too: define the users either in the ACL file or with 'user' lines in the config file, not both
```

Users are not replicated, and every node of a cluster has its own: give every node the same file. A replica logs in to its master with [`masterauth`](../reference/configuration.md#masterauth) and [`masteruser`](../reference/configuration.md#masteruser).

### Changing a password

A client already logged in stays logged in when the password it used changes, or is removed. One whose user is turned `off` stays connected and is refused every command; one whose user is deleted is disconnected.

## The DEBUG command

[`enable-debug-command`](../reference/configuration.md#enable-debug-command) decides who may run [`DEBUG`](../commands/debug.md): `no`, the default, nobody; `local`, connections from the machine itself; `yes`, anyone the ACL allows. It is read at startup, and `CONFIG SET` refuses it. A refused `DEBUG` says so:

```
> DEBUG SLEEP 0
(error) ERR DEBUG command not allowed. If the enable-debug-command option is set to "local", you can run it from a local connection, otherwise you need to set this option in the configuration file, and then restart the server.
```

## Checking that a server is up

`kividb --ping` connects, sends `PING`, and exits 0 on `PONG`, so an image with no shell can use `["CMD", "kividb", "--ping"]` as a health check. The password comes from `KIVIDB_PASSWORD`, the user from `KIVIDB_USER`; `--ping-host` and `--ping-port` name another server:

```
$ KIVIDB_PASSWORD=change-me kividb --ping --ping-port 7403
PONG
$ echo $?
0
$ kividb --ping --ping-port 7403
kividb --ping: 127.0.0.1:7403 answered PING with: -NOAUTH Authentication required.
$ echo $?
1
```

A replica whose link to its master is down answers `MASTERDOWN` when [`replica-serve-stale-data`](../reference/configuration.md#replica-serve-stale-data) is `no`; `--ping` counts it as up and says so.

## What clients may do

Even a user that may write everything should not need the commands that run the server. The `@dangerous` category has them: `CONFIG`, `FLUSHALL` and `FLUSHDB`, `KEYS`, `DEBUG`, `SHUTDOWN`, `MONITOR`, `ACL`, `CLIENT KILL`, the cluster administration commands, and others. Give applications `+@all -@dangerous`, or narrower rights, and keep the `default` user, or one with `+@all`, for administration.

There is no `rename-command`: ACL rules are how commands are kept from clients. `CONFIG SET` refuses a name it does not know, as Redis does, rather than taking it and doing nothing, and refuses a setting read only at startup (`bind`, `dir`, `threads`, ...): see [`CONFIG SET`](../commands/config-set.md). [`DEBUG SLEEP`](../commands/debug.md) blocks a thread of the server for as long as it is told.

Key rules apply to the keys a command reaches through a pattern, too. `SORT` and `SORT_RO` with a `BY` pattern that has a `*`, or with a `GET` other than `GET #`, read the keys the pattern names, so they need read access to every key, as in Redis: a user limited to some keys gets `ERR BY option of SORT denied due to insufficient ACL permissions.` (or `GET option`). Every `STORE` and `STOREDIST` destination of `SORT`, `GEORADIUS` and `GEORADIUSBYMEMBER` is checked, and so are the streams of `XREADGROUP`. Before 1.2.1 they were not checked.

A command that writes only with some arguments is checked as a write when it is given them, as in Redis. `GEORADIUS` and `GEORADIUSBYMEMBER` with `STORE` or `STOREDIST`, and `MIGRATE`, need write access to the keys they write, so a user with read-only key rights (`%R~*`) gets `NOPERM`; they are not in `@read`, and `-@write` takes them away, with `FUNCTION LOAD`, `DELETE`, `FLUSH` and `RESTORE`. `min-replicas-to-write`, the out-of-memory refusal and `aof-ack-after-write` hold them as they hold other writes. Before 1.2.1 these commands were checked by name only:

```
> ACL SETUSER reporting on >report-password %R~* +@all
OK
> AUTH reporting report-password
OK
> GEORADIUS places 15 37 200 km
1) "Palermo"
> GEORADIUS places 15 37 200 km STORE nearby
(error) NOPERM User reporting has no permissions to access the 'nearby' key
```

A JSON document is at most 128 levels deep: a write that would nest one deeper is refused with `ERR recursion limit exceeded`, as in RedisJSON.

Secrets are not shown to those who may watch commands. [`SLOWLOG GET`](../commands/slowlog-get.md) and [`MONITOR`](../commands/monitor.md) show `(redacted)` for the passwords given to `ACL SETUSER` and to `MIGRATE ... AUTH` or `AUTH2`, and for the secret settings given to `CONFIG SET` (`requirepass`, `masterauth`, `primaryauth`, `cluster-bus-secret`, and the TLS key passphrases); so does the server log. `AUTH` and `HELLO ... AUTH` are never recorded. Before 1.2 those arguments were shown.

A script's commands are checked against the rights of the user that runs it. A script cannot run what Redis keeps from scripts, `SAVE`, `BGSAVE`, `BGREWRITEAOF`, `CONFIG`, `SHUTDOWN`, `ACL`, `CLIENT` and `DEBUG` among them: see [Scripting](scripting.md#commands-a-script-cannot-run). In builds with Lua, scripts run in a sandbox: no files, no network, no `os` but the clock, no loading of compiled code.

## TLS

In builds with TLS (`tls` and `full`), the server accepts TLS connections on [`tls-port`](../reference/configuration.md#tls-port), with [`tls-cert-file`](../reference/configuration.md#tls-cert-file) and [`tls-key-file`](../reference/configuration.md#tls-key-file):

```
kividb --tls-port 6390 --tls-cert-file /etc/kividb/tls/server.crt \
  --tls-key-file /etc/kividb/tls/server.key --tls-ca-cert-file /etc/kividb/tls/ca.crt
```

Since 1.3.1 a reply over TLS is sent whole at once, also to a client that reads slowly. The same holds for messages, a replica's stream and what cluster nodes send each other.

TLS 1.2 and 1.3 are accepted. The plain port stays open beside it: keep it to the local machine with a firewall, or close it (below). With [`tls-ca-cert-file`](../reference/configuration.md#tls-ca-cert-file), clients must present a certificate signed by that CA; [`tls-auth-clients`](../reference/configuration.md#tls-auth-clients) `optional` lets them choose. A certificate lets a client connect; it still logs in with `AUTH`.

Each TLS handshake runs on its own, and a client that has not finished it within 10 seconds is disconnected. TLS clients count against [`maxclients`](../reference/configuration.md#maxclients) from the start of their handshake, so a flood of connections that never finish one is bounded too. That is since 1.1.3; before it, handshakes ran one at a time.

### TLS only

[`port 0`](../reference/configuration.md#port) turns the plaintext port off, as in Redis, and leaves the TLS port as the only way in. A server started with `port 0` and no `tls-port` does not start; `CONFIG SET port 0` is refused while no TLS port is open, and `CONFIG SET tls-port 0` while there is no plaintext port:

```
> CONFIG SET port 0
(error) ERR CONFIG SET failed (possibly related to argument 'port') - port 0 turns the plaintext port off, which leaves no port to reach this server on: open the TLS port (tls-port) first
```

Closing a port with `CONFIG SET` closes only the port: connections already open on it stay open, as in Redis; [`CLIENT KILL`](../commands/client-kill.md) them if they must go. `CONFIG GET port` and `tcp_port` in `INFO` then say `0`. A replica with no plaintext port tells its master its TLS port, and connects to a TLS-only master with `tls-replication yes`; a cluster node with `port 0` needs `tls-cluster yes`.

### Turning TLS on while the server runs

`tls-port` can be set, moved, and closed with `0` by `CONFIG SET`, also on a server that started without TLS. Opening or moving it loads the certificate and key first, so TLS is turned on with one command:

```
> CONFIG SET tls-cert-file /etc/kividb/tls/server.crt tls-key-file /etc/kividb/tls/server.key tls-port 6390
OK
```

A port that cannot be had, files that cannot be loaded, or a port with no certificate and key is refused, and nothing changes. Closing the TLS port leaves the TLS connections already open. [`tls-replication`](../reference/configuration.md#tls-replication) changes with `CONFIG SET` too, from a replica's next connection to its master. `tls-cluster` is read at startup only, and so is `tls-port` on a node with `tls-cluster yes`. Before 1.2, `tls-port` and `tls-replication` were fixed at startup.

### Which client certificates

With one CA for many databases, any certificate it signed would be taken by every one of them. [`tls-auth-clients-allowed-names`](../reference/configuration.md#tls-auth-clients-allowed-names) narrows that: a list of names, separated by spaces or commas, and a client that presents a certificate is accepted only if its subject CN, or one of its DNS names, matches one of them. A name is exact, or starts with `*.`, where `*` stands for exactly one label: `*.clients.example` takes `app-1.clients.example`, not `a.b.clients.example` or `clients.example`. Case does not matter. It applies wherever a certificate is asked for: clients and replicas on `tls-port`, and nodes on a `tls-cluster` bus. Empty, the default, takes any certificate the CA signed. Redis has no such setting.

```
> CONFIG SET tls-ca-cert-file /etc/kividb/tls/ca.crt tls-auth-clients yes tls-auth-clients-allowed-names "*.clients.example, admin.example"
OK
> CONFIG GET tls-auth-clients-allowed-names
1) "tls-auth-clients-allowed-names"
2) "*.clients.example admin.example"
```

A refused certificate fails the handshake, and is logged, at most every 10 seconds, with the names it carried:

```
[WARN] TLS: client certificate refused: its names (other.example, other.example) match none of tls-auth-clients-allowed-names
```

Between servers: [`tls-replication`](../reference/configuration.md#tls-replication) makes replicas connect to their master over TLS, and [`tls-cluster`](../reference/configuration.md#tls-cluster) the cluster's nodes to each other. Each node presents a certificate and checks the other's against the CA; the host name in it is not checked, as in Redis.

### Renewing certificates

`CONFIG SET` of `tls-cert-file`, `tls-key-file`, `tls-ca-cert-file`, `tls-auth-clients`, [`tls-client-cert-file`](../reference/configuration.md#tls-client-cert-file) or [`tls-client-key-file`](../reference/configuration.md#tls-client-key-file) reads the files again, also when the path is the same, so a certificate renewed in place takes no restart. Every handshake from then on uses them, from clients and between servers; connections already open keep theirs. Set a certificate and its key in one `CONFIG SET`, so that they change together. Files that cannot be loaded change nothing, and the reply ends `Unable to update TLS configuration. Check server logs.` Before 1.2, these settings replied `OK` and changed nothing: a renewed certificate took a restart.

## The cluster bus

Anything that can reach a node's bus port can join the cluster, as in Redis. Give every node the same [`cluster-bus-secret`](../reference/configuration.md#cluster-bus-secret): a node connecting to another must then answer a challenge with it, an HMAC-SHA256, before anything it sends is read, and the secret itself is never sent. [`cluster-bus-port-protected-mode yes`](../reference/configuration.md#cluster-bus-port-protected-mode) refuses to start a node without one. The bus is not encrypted without `tls-cluster`.

## The update check

At startup the server asks GitHub, over HTTPS, for the newest release, and logs a line if it is newer than itself. The request carries the server's version and nothing else. `--update-check no`, or the environment variable `KIVIDB_NO_UPDATE_CHECK=1`, turns it off.

## Reporting a security problem

Report it privately, as [SECURITY.md](https://github.com/kividbio/kividb/blob/master/SECURITY.md) says, not in a public issue.
