---
title: "BF.SCANDUMP"
description: "Reads the Bloom filter at key in pieces, so that it can be copied, a piece at a time, with BF.LOADCHUNK, to another key or server."
version: "1.3"
command: "BF.SCANDUMP"
syntax: "BF.SCANDUMP key iterator"
group: "bloom-filter"
since: "1.3.0"
arity: 3
flags: ["readonly"]
acl_categories: ["bloom", "read", "slow"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
BF.SCANDUMP key iterator
```

**Available since:** 1.3.0 · **ACL categories:** `@bloom`, `@read`, `@slow`
<!-- generated: end -->
Reads the Bloom filter at `key` in pieces, so that it can be copied, a piece at a time, with [`BF.LOADCHUNK`](bf.loadchunk.md), to another key or server. Use it for a filter too big to move in one `DUMP` payload, or to move a filter to Redis. A filter can also be moved whole with [`DUMP`](dump.md) and [`RESTORE`](restore.md).

## Arguments

`iterator` is `0` for the first call, and from then on the iterator the last call returned.

## Reply

An array of the next iterator and a piece of the filter, as a binary string:

- With iterator `0`, the header: the filter's parameters. The next iterator is `1`.
- Then the layers, in pieces of at most 16 MB, each from one layer. The next iterator is the position to ask for next: 1 plus the bytes of the layers given so far.
- `[0, ""]` ends it: the iterator is `0` and the piece empty.

To copy a filter, call `BF.SCANDUMP key iterator` from iterator 0 until it returns iterator 0, and give each piece back with `BF.LOADCHUNK dest iterator data` using the iterator the call **returned**, in the order the pieces came.

## Errors

- `ERR not found`, if `key` does not exist.
- `Second argument must be numeric`, for an iterator that is not a number.
- `WRONGTYPE`, if `key` holds a value of another type.

## Examples

```
> BF.RESERVE src 0.01 50
OK
> BF.MADD src a b c
1) (integer) 1
2) (integer) 1
3) (integer) 1
> BF.SCANDUMP src 0
1) (integer) 1
2) "\x03\x00\x00\x00\x00\x00\x00\x00\x01\x00\x00\x00\x05\x00\x00\x00\x02\x00\x00\x00H\x00\x00\x00\x00\x00\x00\x00@\x02\x00\x00\x00\x00\x00\x00\x03\x00\x00\x00\x00\x00\x00\x00{\x14\xaeG\xe1zt?\xe9\x86/\xb25\x0e&@\x08\x00\x00\x002\x00\x00\x00\x00\x00\x00\x00\x00"
> BF.LOADCHUNK dst 1 "\x03\x00\x00\x00\x00\x00\x00\x00\x01\x00\x00\x00\x05\x00\x00\x00\x02\x00\x00\x00H\x00\x00\x00\x00\x00\x00\x00@\x02\x00\x00\x00\x00\x00\x00\x03\x00\x00\x00\x00\x00\x00\x00{\x14\xaeG\xe1zt?\xe9\x86/\xb25\x0e&@\x08\x00\x00\x002\x00\x00\x00\x00\x00\x00\x00\x00"
OK
> BF.SCANDUMP src 1
1) (integer) 73
2) "\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00@\x00\x00\x00\x00\x00\x00\x10P\x01\x01\x10\x00\x00\x04\x00\x00\x01 \x02\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x80\x00\x00\x08\x00\x08D \x02\x00\x82\x00\x00 \x00\x00\x88\x00\x00\x00\x00"
> BF.LOADCHUNK dst 73 "\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00@\x00\x00\x00\x00\x00\x00\x10P\x01\x01\x10\x00\x00\x04\x00\x00\x01 \x02\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x80\x00\x00\x08\x00\x08D \x02\x00\x82\x00\x00 \x00\x00\x88\x00\x00\x00\x00"
OK
> BF.SCANDUMP src 73
1) (integer) 0
2) ""
> BF.MEXISTS dst a b c zz
1) (integer) 1
2) (integer) 1
3) (integer) 1
4) (integer) 0
> BF.INFO dst
1) Capacity
2) (integer) 50
3) Size
4) (integer) 168
5) Number of filters
6) (integer) 1
7) Number of items inserted
8) (integer) 3
9) Expansion rate
10) (integer) 2
```

The pieces are binary strings, so a client has to pass them on without changing a byte, which a shell cannot do. The same loop in a client, here in Python with a client that returns bytes:

```
it = 0
while True:
    it, data = client.execute_command("BF.SCANDUMP", "src", it)
    if it == 0:
        break
    client.execute_command("BF.LOADCHUNK", "dst", it, data)
```

## Differences from Redis

The pieces are Redis's, byte for byte, so a filter dumped here loads into Redis 8 and Redis Stack with `BF.LOADCHUNK`, and one dumped there loads here. Each call gives the filter as it is at that moment, so a write between two calls changes what the later pieces hold: copy a filter that is not being written, or use [`DUMP`](dump.md), which takes the whole filter in one reply.
