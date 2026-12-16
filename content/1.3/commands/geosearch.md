---
title: "GEOSEARCH"
description: "Returns the members of the geospatial index at key within a circle or a box."
version: "1.3"
command: "GEOSEARCH"
syntax: "GEOSEARCH key <FROMMEMBER member | FROMLONLAT longitude latitude> <BYRADIUS radius <M | KM | FT | MI> | BYBOX width height <M | KM | FT | MI>> [ASC | DESC] [COUNT count [ANY]] [WITHCOORD] [WITHDIST] [WITHHASH]"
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
GEOSEARCH key <FROMMEMBER member | FROMLONLAT longitude latitude> <BYRADIUS radius <M | KM | FT | MI> | BYBOX width height <M | KM | FT | MI>> [ASC | DESC] [COUNT count [ANY]] [WITHCOORD] [WITHDIST] [WITHHASH]
```

**Available since:** 1.1.0 · **ACL categories:** `@geo`, `@read`, `@slow`
<!-- generated: end -->
Returns the members of the geospatial index at `key` within a circle or a box.

## Options

| Option | Effect |
|---|---|
| `FROMMEMBER member`, `FROMLONLAT longitude latitude` | The centre: a member, or a position. |
| `BYRADIUS radius unit` | Within this distance of the centre. |
| `BYBOX width height unit` | Within a box of this size around the centre. |
| `ASC`, `DESC` | Nearest first, or furthest first. |
| `COUNT count [ANY]` | Return up to `count` members; with `ANY`, the first found rather than the nearest. |
| `WITHDIST` | Give each member's distance from the centre, in the unit asked. |
| `WITHCOORD` | Give each member's longitude and latitude. |
| `WITHHASH` | Give each member's geohash, as the integer score it is stored with. |

Units are `M`, `KM`, `FT` and `MI`.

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
