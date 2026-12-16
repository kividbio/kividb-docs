---
title: "GEOPOS"
description: "Returns the longitude and latitude of members of the geospatial index at key."
version: "1.3"
command: "GEOPOS"
syntax: "GEOPOS key [member [member ...]]"
group: "geospatial"
since: "1.1.0"
arity: -2
flags: ["readonly"]
acl_categories: ["geo", "read", "slow"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
GEOPOS key [member [member ...]]
```

**Available since:** 1.1.0 · **ACL categories:** `@geo`, `@read`, `@slow`
<!-- generated: end -->
Returns the longitude and latitude of members of the geospatial index at `key`. Positions are stored to about 0.6 metres, so they read back slightly different from what was given.

## Reply

- An array with one element per member: `[longitude, latitude]`, or `nil` if the member does not exist.

Under RESP2 each coordinate is written with the fewest digits that read back as the same number, as Redis 8.10 writes it (`13.361389338970184`); before 1.3 it had 17 decimals (`13.36138933897018433`). Under RESP3 it is a double. A client that parses the numbers gets the same values; one that compares the text sees the change.

## Examples

```
> GEOADD g 13.361389 38.115556 Palermo
(integer) 1
> GEOPOS g Palermo nope
1) 1) "13.361389338970184"
   2) "38.1155563954963"
2) (nil)
```
