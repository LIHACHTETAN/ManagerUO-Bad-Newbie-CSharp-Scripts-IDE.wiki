# UO.GetPathArray3D

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Calculates an array of the complete path between two points in the world with height control and additional filters.

## Exact syntax

```text
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any, allowDoors:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any, allowDoors:Any, allowDiagonal:Any) -> Array
```

## Parameters

- `startX` — Initial world X, 0..65535.
- `startY` — Initial world Y, 0..65535.
- `startZ` — Initial height -128..127.
- `finishX` — Target world X, 0..65535.
- `finishY` — Target world Y, 0..65535.
- `finishZ` — Target height -128..127.
- `map` — Number of the currently loaded map, for example UO.WorldNum(). The other map gives an empty array including the matching X/Y/Z.
- `accuracyXY` — Tolerance for X and Y in cells: both deviations must fit within it. The value is limited to the range 0..20; 0 requires exact X/Y.
- `accuracyZ` — Height tolerance: abs(actual Z - required Z), limited by 0..255. Zero requires a precise altitude; 255 practically disables the limitation of Z.
- `run` — Mandatory compatible running flag. The request doesn't move anything; in this form Optimized is always TRUE, so run does not change the sequence of cells or the number of steps.
- `maxSteps` — An optional limit on the number of path edges, without a starting point. 0/negative/absent use the general limit 4096. Cells are counted here, in contrast to the observed changes in NewMoveXY.
- `maxDistance` — An optional limit on the initial distance max(abs(dx),abs(dy)) to the target. 0/absence disables it. This is not the allowed deviation during the traversal and not the length of the found path.
- `avoidMobiles` — TRUE excludes X/Y loaded characters, except self, by snapshot at the beginning of the call; The height of this filter is not taken into account. Default FALSE. The normal client clearance check still applies.
- `avoidStatics` — TRUE excludes a cell with any static entry, even one that is passable or at a different altitude. Default FALSE. This is a strict filter, and not just a ban on impassable walls.
- `allowDoors` — TRUE allows a tentative path through a found door tile, even if a closed door fails a normal check. Default is FALSE. The door doesn't open; access, Z and patency during execution must be checked again.
- `allowDiagonal` — TRUE/absence allows eight directions with angle checking; FALSE - only four forward directions.

## Returns

Array from `[x,y,z]` records, each field is Integer. `[0]` of the outer array is the starting point; the last entry is within the specified target tolerance. The number of steps is equal to GetArrayLength(path)-1 only for a non-empty array. An empty `[]` array means that the full valid path was not obtained (unreachable target/map, restrictions or search limit). If the starting point is already suitable, one record is returned and the number of steps is 0. The partial path is not returned.

## Behavior

- The team only calculates the route; it does not start movement or open doors. For execution use NewMoveXY/MoveXYZ and check their own result.
- The search avoids obstacles by considering adjacent moves to be of equal cost; on a constant map, the path with the least number of steps is sought. The actual patency of each rib is checked, including the height and limitations of the client’s diagonals.
- No more than 4096 opened nodes and no more than 4096 steps. The work limit can result in an empty array even if there is a long, complex path; divide long routes into sections.
- In the client, the calculation is divided into portions of up to 32 nodes with a budget check of about 1 ms between nodes. Cancellation is checked between servings. Reading the card remains on the game thread; it is not a promise of a fixed individual disk read time.
- The map may change after verification: characters move, doors close, the server corrects the situation. The resulting array is a plan for available local data, not a server confirmation.
- SetBadLocation excludes cells, SetBadObject excludes areas around suitable loaded world objects. A snapshot of your runtime lists at the time of the request is used; prohibitions from another launch are not inherited. The starting cell is not checked for standing: it is specified by the calling code. You cannot use an arbitrary Z inside a wall as a valid starting position.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. Register

Calculates an array of the complete path between two points in the world with height control and additional filters. The team only calculates the route; it does not start movement or open doors. For execution use NewMoveXY/MoveXYZ and check their own result. The search avoids obstacles by considering adjacent moves to be of equal cost; on a constant map, the path with the least number of steps is sought. The actual patency of each rib is checked, including the height and limitations of the client’s diagonals. No more than 4096 opened nodes and no more than 4096 steps. The work limit can result in an empty array even if there is a long, complex path; divide long routes into sections. In the client, the calculation is divided into portions of up to 32 nodes with a budget check of about 1 ms between nodes. Cancellation is checked between servings. Reading the card remains on the game thread; it is not a promise of a fixed individual disk read time. The map may change after verification: characters move, doors close, the server corrects the situation. The resulting array is a plan for available local data, not a server confirmation. SetBadLocation excludes cells, SetBadObject excludes areas around suitable loaded world objects. A snapshot of your runtime lists at the time of the request is used; prohibitions from another launch are not inherited. The starting cell is not checked for standing: it is specified by the calling code. You cannot use an arbitrary Z inside a wall as a valid starting position.

```csharp
                string[] names = { "startX", "startY", "startZ", "finishX", "finishY", "finishZ", "map", "accuracyXY", "accuracyZ", "run", "maxSteps", "maxDistance", "avoidMobiles", "avoidStatics", "allowDoors", "allowDiagonal" };
                metadata.Add(new NativeSubrutineDefinition("UO.GetPathArray3D", capturedArity,
                    values => CompactGetPathArray3D(values),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactGetPathArray3D", names, capturedArity,
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Register`.

The result of the external command is Array from the records `[x,y,z]`, each field is Integer. `[0]` of the outer array is the starting point; the last entry is within the specified target tolerance. The number of steps is equal to GetArrayLength(path)-1 only for a non-empty array. An empty `[]` array means that the full valid path was not obtained (unreachable target/map, restrictions or search limit). If the starting point is already suitable, one record is returned and the number of steps is 0. The partial path is not returned.


## Examples

### Path at the same height with precise tolerance

```vb
# Path at the same height with precise tolerance
#
# Calculates an array of the complete path between two points in the world with height control
# and additional filters.
#
# Array from `[x,y,z]` records, each field is Integer. `[0]` of the outer array is the starting
# point; the last entry is within the specified target tolerance. The number of steps is equal
# to GetArrayLength(path)-1 only for a non-empty array. An empty `[]` array means that the full
# valid path was not obtained (unreachable target/map, restrictions or search limit). If the
# starting point is already suitable, one record is returned and the number of steps is 0. The
# partial path is not returned.

SUB Main()
    # The first three values are the original X/Y/Z; the next three are the purpose.
    # map=WorldNum(), accuracyXY=0, accuracyZ=0 require precise position. run=FALSE does not trigger
    # walking.

    # The first three values are the original X/Y/Z; the next three are the purpose.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, FALSE)
    IF GetArrayLength(path) > 0 THEN
        UO.Print('Steps: ' + STR(GetArrayLength(path) - 1))
    END IF
END SUB
```

**Parameter and execution notes:**

- The first three values are the original X/Y/Z; the next three are the purpose.
- map=WorldNum(), accuracyXY=0, accuracyZ=0 require precise position. run=FALSE does not trigger walking.

### All parameters with filters

```vb
# All parameters with filters
#
# Calculates an array of the complete path between two points in the world with height control
# and additional filters.
#
# Array from `[x,y,z]` records, each field is Integer. `[0]` of the outer array is the starting
# point; the last entry is within the specified target tolerance. The number of steps is equal
# to GetArrayLength(path)-1 only for a non-empty array. An empty `[]` array means that the full
# valid path was not obtained (unreachable target/map, restrictions or search limit). If the
# starting point is already suitable, one record is returned and the number of steps is 0. The
# partial path is not returned.

SUB Main()
    # Target 1445/1690/20; accuracyXY=1, accuracyZ=2; run=TRUE remains a compatibility flag.
    # maxSteps=80, maxDistance=30; avoidMobiles=TRUE, avoidStatics=FALSE, allowDoors=TRUE,
    # allowDiagonal=FALSE. The array may be empty.
    # Door clearance is a planning assumption; there is no guarantee of opening and passage.

    # Target 1445/1690/20; accuracyXY=1, accuracyZ=2; run=TRUE remains a compatibility flag.
    VAR path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 20, UO.WorldNum(), 1, 2, TRUE, 80, 30, TRUE, FALSE, TRUE, FALSE)
    UO.Print('Points: ' + STR(GetArrayLength(path)))
END SUB
```

**Parameter and execution notes:**

- Target 1445/1690/20; accuracyXY=1, accuracyZ=2; run=TRUE remains a compatibility flag.
- maxSteps=80, maxDistance=30; avoidMobiles=TRUE, avoidStatics=FALSE, allowDoors=TRUE, allowDiagonal=FALSE. The array may be empty.
- Door clearance is a planning assumption; there is no guarantee of opening and passage.

### Read last reached point

```vb
# Read last reached point
#
# Calculates an array of the complete path between two points in the world with height control
# and additional filters.
#
# Array from `[x,y,z]` records, each field is Integer. `[0]` of the outer array is the starting
# point; the last entry is within the specified target tolerance. The number of steps is equal
# to GetArrayLength(path)-1 only for a non-empty array. An empty `[]` array means that the full
# valid path was not obtained (unreachable target/map, restrictions or search limit). If the
# starting point is already suitable, one record is returned and the number of steps is 0. The
# partial path is not returned.

SUB Main()
    # accuracyXY=2/accuracyZ=5 resolve the nearest suitable point; maxSteps=100.
    # last is the last entry of the plan, not the current position of the character. The team
    # doesn't move him.

    # accuracyXY=2/accuracyZ=5 resolve the nearest suitable point; maxSteps=100.
    VAR path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 0, UO.WorldNum(), 2, 5, FALSE, 100)
    VAR count = GetArrayLength(path)
    IF count > 0 THEN
        VAR last = path[count - 1]
        UO.Print('X=' + STR(last[0]) + ' Y=' + STR(last[1]) + ' Z=' + STR(last[2]))
    END IF
END SUB
```

**Parameter and execution notes:**

- accuracyXY=2/accuracyZ=5 resolve the nearest suitable point; maxSteps=100.
- last is the last entry of the plan, not the current position of the character. The team doesn't move him.

---

[ru](API-UO-GetPathArray3D) · [en](API-UO-GetPathArray3D-en) · [uk](API-UO-GetPathArray3D-uk) · [de](API-UO-GetPathArray3D-de) · [fr](API-UO-GetPathArray3D-fr) · [it](API-UO-GetPathArray3D-it) · [es](API-UO-GetPathArray3D-es) · [zh-tw](API-UO-GetPathArray3D-zh-tw) · [ja](API-UO-GetPathArray3D-ja) · [ko](API-UO-GetPathArray3D-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
