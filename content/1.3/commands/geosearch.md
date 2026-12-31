---
title: "GEOSEARCH"
description: "Returns the members of the geospatial index at key within a circle, a box or, since 1.3.3, a polygon."
version: "1.3"
command: "GEOSEARCH"
syntax: "GEOSEARCH key <<FROMMEMBER member | FROMLONLAT longitude latitude> <BYRADIUS radius <M | KM | FT | MI> | BYBOX width height <M | KM | FT | MI>> | BYPOLYGON vertices longitude latitude [longitude latitude ...]> [ASC | DESC] [COUNT count [ANY]] [WITHCOORD] [WITHDIST] [WITHHASH]"
group: "geospatial"
since: "1.1.0"
arity: -7
flags: ["readonly"]
acl_categories: ["geo", "read", "slow"]
history: []
# generated: end
status: "reviewed"
---

<!-- generated: start -->
## Syntax

```
GEOSEARCH key <<FROMMEMBER member | FROMLONLAT longitude latitude> <BYRADIUS radius <M | KM | FT | MI> | BYBOX width height <M | KM | FT | MI>> | BYPOLYGON vertices longitude latitude [longitude latitude ...]> [ASC | DESC] [COUNT count [ANY]] [WITHCOORD] [WITHDIST] [WITHHASH]
```

**Available since:** 1.1.0 · **ACL categories:** `@geo`, `@read`, `@slow`
<!-- generated: end -->
Returns the members of the geospatial index at `key` within a circle, a box or, since 1.3.3, a polygon.

## Options

| Option | Effect |
|---|---|
| `FROMMEMBER member`, `FROMLONLAT longitude latitude` | The centre: a member, or a position. |
| `BYRADIUS radius unit` | Within this distance of the centre. |
| `BYBOX width height unit` | Within a box of this size around the centre. |
| `BYPOLYGON vertices lon lat [lon lat ...]` | Within the polygon with these corners, since 1.3.3. It takes no `FROMMEMBER`, `FROMLONLAT`, `BYRADIUS` or `BYBOX`. See below. |
| `ASC`, `DESC` | Nearest first, or furthest first. |
| `COUNT count [ANY]` | Return up to `count` members; with `ANY`, the first found rather than the nearest. |
| `WITHDIST` | Give each member's distance from the centre, in the unit asked. |
| `WITHCOORD` | Give each member's longitude and latitude. |
| `WITHHASH` | Give each member's geohash, as the integer score it is stored with. |

Units are `M`, `KM`, `FT` and `MI`. `BYPOLYGON` takes none.

## Reply

- An array of members; with a `WITH` option, an array per member of the name and what was asked.

With `WITHDIST`, the distance is a bulk string with four decimals under RESP3 as under RESP2 (before 1.3, a RESP3 client was sent a double); with `WITHCOORD`, each coordinate has the fewest digits that read back as the same number (`13.361389338970184`) under RESP2, and is a double under RESP3.

## Examples

```
> GEOADD g 13.361389 38.115556 Palermo 15.087269 37.502669 Catania
(integer) 2
> GEOSEARCH g FROMLONLAT 15 37 BYRADIUS 200 KM ASC WITHDIST
1) 1) "Catania"
   2) "56.4413"
2) 1) "Palermo"
   2) "190.4424"
```

## BYPOLYGON

`BYPOLYGON vertices lon lat [lon lat ...]` is Valkey 9's option, in KiviDB since 1.3.3. `vertices` is the number of corners, at least 3, and it is followed by that many longitude and latitude pairs. The command returns the members inside the polygon.

- The sides are straight lines on the map of longitudes and latitudes, and none of them crosses the 180th meridian.
- A polygon has a centre of its own, so `BYPOLYGON` is not given with `FROMMEMBER` or `FROMLONLAT`, nor with `BYRADIUS` or `BYBOX`: any of these with it is `ERR syntax error`.
- `WITHDIST` gives the distance in metres from the middle of the corners: the point on the sphere in the direction of the corners added as vectors. Where that point is nearer a pole than a position can be, it is the middle of the rectangle around the corners. `WITHCOORD`, `WITHHASH`, `ASC`, `DESC` and `COUNT` work as with the other shapes.
- A key that does not exist gives an empty array, after the corners have been read.

The corners 0 0, 10 0, 10 10 and 0 10, with five members:

```
> GEOADD s 0 0 zero 10 0 east 0 10 north 10 10 corner 5 5 mid
(integer) 5
> GEOSEARCH s BYPOLYGON 4 0 0 10 0 10 10 0 10 ASC WITHDIST
1) 1) "mid"
   2) "2113.5207"
2) 1) "zero"
   2) "787481.6490"
```

A member on the border is not always found: here the corner 0 0 is, and the corners 10 0, 0 10 and 10 10 are not.

The errors:

```
> GEOSEARCH s BYPOLYGON 2 0 0 1 1
(error) ERR GEOSEARCH BYPOLYGON must have at least 3 vertices
> GEOSEARCH nokey BYPOLYGON 3 0 0 1 1 2
(error) ERR GEOSEARCH BYPOLYGON must have at least 3 vertices
> GEOSEARCH s BYPOLYGON x 0 0 1 1 2 2
(error) ERR invalid number of vertices
> GEOSEARCH s BYPOLYGON 3 0 0 1 1 200 2
(error) ERR invalid longitude,latitude pair 200.000000,2.000000
> GEOSEARCH s FROMLONLAT 0 0 BYPOLYGON 3 0 0 1 1 2 2
(error) ERR syntax error
```

The second is a count that is larger than the corners given. [`GEOSEARCHSTORE`](geosearchstore.md) gives the same errors, with its own name.

## Number arguments

`COUNT` is read as Redis reads an integer, since 1.3: `+5`, `007`, `-0`, a number with a space around it and `1.0` are refused with `ERR value is not an integer or out of range`, and the command does nothing. Before 1.3, some of these were taken as numbers.

```
> GEOSEARCH gg FROMLONLAT 13 38 BYRADIUS 10 km COUNT +1
(error) ERR value is not an integer or out of range
```

With `WITHCOORD`:

```
> GEOSEARCH g FROMLONLAT 15 37 BYRADIUS 200 km WITHDIST WITHCOORD ASC
1) 1) "Catania"
   2) "56.4413"
   3) 1) "15.087267458438873"
      2) "37.50266842333162"
2) 1) "Palermo"
   2) "190.4424"
   3) 1) "13.361389338970184"
      2) "38.1155563954963"
```
