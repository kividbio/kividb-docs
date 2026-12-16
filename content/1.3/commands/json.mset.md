---
title: "JSON.MSET"
description: "Runs JSON.SET for several key, path and value triples in one command."
version: "1.3"
command: "JSON.MSET"
syntax: "JSON.MSET key path value [key path value ...]"
group: "json"
since: "1.1.0"
arity: -4
flags: ["write"]
acl_categories: ["json", "slow", "write"]
history: [{"release": "1.2.1", "change": "arity: -2 -> -4"}]
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
JSON.MSET key path value [key path value ...]
```

**Available since:** 1.1.0 · **ACL categories:** `@json`, `@slow`, `@write`

**History:**

- 1.2.1: arity: -2 -> -4
<!-- generated: end -->
Runs [`JSON.SET`](json.set.md) for several key, path and value triples in one command. The keys can differ, and one key can appear more than once; the triples are applied in order, so a later one sees what an earlier one wrote. Use it to write to several documents in one round trip.

Each triple behaves as `JSON.SET` without `NX` or `XX`: a JSONPath sets every value it matches, a nonexistent member of an existing object is added, and a new key must be created at the root, `$`. See [JSON paths](../reference/json-paths.md).

Before any key is changed, every triple is checked for a path that can be read and a value that is JSON text, so a mistake there changes nothing. Other failures are only found when a triple is applied, and they stop the command with the earlier triples already written: a key holding another type, a new key with a path other than `$`, a projection as the path, or a legacy path whose parent does not exist. A triple whose JSONPath matches nothing changes nothing and does not fail.

## Reply

- `OK`, when every triple was applied.

## Errors

- A value that is not JSON text, with the JSON parser's own message (`expected value at line 1 column 1`), as in RedisJSON, or a path parse error: nothing was changed. Before 1.3 the message was `ERR invalid JSON value`.
- `ERR new objects must be created at the root`, `WRONGTYPE`, `ERR path does not exist`: the triples before the failing one were applied.

## Examples

```
> JSON.MSET a $ '{"n":1}' b $ '{"n":2}' a $.m 3
OK
> JSON.GET a
"{\"n\":1,\"m\":3}"
> JSON.MSET a $.n 10 c $ bad
(error) expected value at line 1 column 1
> JSON.GET a
"{\"n\":1,\"m\":3}"
> JSON.MSET a $.n 10 c $.x 1
(error) ERR new objects must be created at the root
> JSON.GET a
"{\"n\":10,\"m\":3}"
```

On a key that holds another type the error is `Existing key has wrong Redis type`, as in RedisJSON; before 1.3 it was a `WRONGTYPE` error.
