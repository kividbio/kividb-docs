---
title: "BLPOP"
description: "Pops the first element of the first non-empty list of those given."
version: "1.3"
command: "BLPOP"
syntax: "BLPOP key [key ...] timeout"
group: "list"
since: "1.1.0"
arity: -3
flags: ["blocking", "write"]
acl_categories: ["blocking", "list", "slow", "write"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
BLPOP key [key ...] timeout
```

**Available since:** 1.1.0 · **ACL categories:** `@blocking`, `@list`, `@slow`, `@write`
<!-- generated: end -->
Pops the first element of the first non-empty list of those given. If all are empty, waits until another client adds to one of them, or until `timeout` seconds have passed. `timeout` can have decimals; `0` waits for ever.

Clients waiting on the same list are served in the order they started waiting.

A command that reads, sent on the connection that made the push, runs only once the clients the push woke have looked at their keys (it waits at most 100 ms for one that cannot, because it is paused or killed), so what a client reads after its own push already includes the blocked client's pop: an `LLEN` sent right behind the `RPUSH` that woke a `BLPOP` answers `0`, as in Redis, not `1`. Writes and replies are not held, so a producer that pipelines pushes keeps its rate. A write pipelined right behind the push can still act on the list before the woken client's pop, as it did before 1.3.

## Reply

- A two-element array: the key, and the element.
- `nil` if the timeout passed.
- `ERR timeout is negative` for a negative timeout.

## Examples

```
> RPUSH b1 v
(integer) 1
> BLPOP b0 b1 1
1) "b1"
2) "v"
> BLPOP b0 0.2
(nil)
```

A worker waiting for jobs, while another client adds one:

```
client 1> BLPOP q 5
client 2> RPUSH q job-1
(integer) 1
client 1>
1) "q"
2) "job-1"
```

## Timeouts

A positive timeout too small for a double, such as `1e-343`, waits 1 millisecond and answers nil, as in Redis, which reads the timeout as a `long double`; down to about `1e-4951`. A decimal no `long double` holds (`1e-5000`, `1e5000`) is `ERR timeout is not a float or out of range`, `inf` and `2e308` are `ERR timeout is out of range`, and `0` waits for ever. A negative timeout of any size is `ERR timeout is negative`. Before 1.3, `1e-343` was read as 0 and waited for ever.

```
> BLPOP bq 1e-343
(nil)
```

The producer sends the push and `LLEN` together while a worker waits in `BLPOP`:

```
client 1> BLPOP q 5
client 2> RPUSH q x
(integer) 1
client 2> LLEN q          (sent in the same write as the RPUSH)
(integer) 0
client 1>
1) "q"
2) "x"
```
