---
title: "Client libraries"
description: "Connect to KiviDB from an application with an ordinary Redis client: which ones have been tried, and how to connect each."
version: "1.3"
weight: 40
---

KiviDB speaks the Redis protocol, RESP2 and RESP3, so an application connects with a Redis client library, unchanged; there is no KiviDB driver. Point it at port 6380, KiviDB's default, and give it the password if there is one.

Nine client libraries are tested against every release, over RESP2 and RESP3: each runs 99 commands against KiviDB and against Redis 8.10.3, and the replies must agree.

| Language | Library | Version tested |
|---|---|---|
| Python | [redis-py](https://github.com/redis/redis-py) | 8.2.0 |
| Python, Java and others | [valkey-glide](https://github.com/valkey-io/valkey-glide) | 2.6.0 |
| Node.js | [ioredis](https://github.com/redis/ioredis) | 6.1.0 |
| Node.js | [node-redis](https://github.com/redis/node-redis) | 6.4.0 |
| Java | [Jedis](https://github.com/redis/jedis) | 6.0.0 |
| Java | [Lettuce](https://github.com/redis/lettuce) | 6.7.1.RELEASE |
| Go | [go-redis](https://github.com/redis/go-redis) | 9.24.0 |
| .NET | [StackExchange.Redis](https://github.com/StackExchange/StackExchange.Redis) | 3.4.35 |
| Rust | [redis-rs](https://github.com/redis-rs/redis-rs) | 1.8.3 |

valkey-glide asks for search replies over RESP3 in its own shape: when a connection names itself `Glide...` in `CLIENT SETINFO LIB-NAME`, KiviDB answers as [`search-resp3-reply auto`](../reference/configuration.md#search-resp3-reply) says. Sentinel-aware clients (redis-py, ioredis, Lettuce) work against KiviDB nodes under Sentinel. The Open WebUI Valkey store, BullMQ and Sidekiq run against it, and `redis_exporter` v1.66.0 reads its `INFO`.

The examples are in the KiviDB repository, under [`examples/clients`](https://github.com/kividbio/kividb/tree/master/examples/clients), and check their own results. They use redis-py 8.1.0, ioredis 5, BullMQ 5 (needs a build with Lua), go-redis 9.23.0 and Jedis.

## Connecting

**Python**, redis-py:

```python
import redis

r = redis.Redis(host="localhost", port=6380, password="change-me", decode_responses=True)
r.set("greeting", "hello")
```

**Node.js**, ioredis:

```javascript
import Redis from "ioredis";

const redis = new Redis({ host: "localhost", port: 6380, password: "change-me" });
await redis.set("greeting", "hello");
```

**Go**, go-redis:

```go
rdb := redis.NewClient(&redis.Options{Addr: "localhost:6380", Password: "change-me"})
rdb.Set(ctx, "greeting", "hello", 0)
```

A URL works too, for clients that take one: `redis://:change-me@localhost:6380/0`, or `rediss://` with TLS.

## Clusters

A cluster client, `RedisCluster` in redis-py, `Redis.Cluster` in ioredis, `ClusterClient` in go-redis, connects to any node and finds the others. See [Cluster](../guides/cluster.md).

## Job queues

BullMQ, Sidekiq and most other job queues run Lua scripts: they need the `lua` or `full` build. See [Choose a build](builds.md), and [Scripting](../guides/scripting.md) for how scripts run in KiviDB.
