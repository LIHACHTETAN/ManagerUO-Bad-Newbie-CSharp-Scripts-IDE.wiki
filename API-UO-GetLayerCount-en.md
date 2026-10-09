# UO.GetLayerCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Counts non-earth geometry records in one cell.

## Exact syntax

```text
UO.GetLayerCount(X:Any, Y:Any, WorldNum:Any) -> Any
```

## Parameters

- `X` — World coordinate X of the current map cell, not the position in the gump.
- `Y` — World coordinate Y of the current map cell.
- `WorldNum` — Card/facet number; use UO.WorldNum(). Only the currently loaded card is read.

## Returns

Integer — the number of triplets graphic/Z/hue received by GetStaticTiles. In the current client, Static, Multi and Item are taken into account: multiple records of the same height are counted separately. An empty square/another card gives 0. This is not the number of the equipment layer, not the number of floors, not the number of unique heights, and not Boolean.

## Behavior

- The command reads the local map and does not trigger movement or target. A cell outside the size of the map is not replaced by a cell in an adjacent column.
- The height of Z, graphic/type, color of hue, flags and equipment layer have different meanings. Null graphic or Z=0 may be valid data; check the result form.
- The composition corresponds to ReadStaticsXY, not GetLayer or ObjAtLayer. This client includes dynamic items and parts Multi; The original reference book Stealth describes the static counter.

### Internal functions: from call to result

This is a chain of real C# client methods. The names of internal methods are not additional UO commands. The code to run and all supporting procedures are shown below.

#### 1. ExecuteClientApiCompatibility

The GetLayerCount branch passes X/Y/WorldNum to GetStaticTiles.

Divides the length of the flat int[] by 3 and returns Integer.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetStaticTiles

Gets X/Y/map on the game thread, then iterates through the list of cell objects through Map.GetTile.

Returns the flat triples graphic/Z/hue for Static, Multi and Item. This is an extension of the current client: the sample includes loaded parts of houses and items on the ground, but not Land and not Mobile. A map mismatch results in an empty array.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticTiles`.

#### 3. GetChunk2

Gets X/Y of the map block and the load flag. Checks both axes before calculating the linear index; negative and too large coordinates give null.

Returns the loaded/reused Chunk or null. When load=true can read a block from resources; cold reading does not have a strict time guarantee.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

Reading does not move the character or send commands to the server. The geometry changes between requests; the resulting array is the result of this reading, and not a subscription to changes.


## Examples

### Count records under character

```vb
# Count records under character
#
# Counts non-earth geometry records in one cell.
#
# Integer — the number of triplets graphic/Z/hue received by GetStaticTiles. In the current
# client, Static, Multi and Item are taken into account: multiple records of the same height are
# counted separately. An empty square/another card gives 0. This is not the number of the
# equipment layer, not the number of floors, not the number of unique heights, and not Boolean.

SUB Main()
    # count — number of cell records; 1 means one entry, not a logical success.

    # count — number of cell records; 1 means one entry, not a logical success.
    VAR count = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum())
    UO.Print('Tile records: ' + CStr(count))
END SUB
```

**Parameter and execution notes:**

- count — number of cell records; 1 means one entry, not a logical success.

### Read triplets and count from one picture

```vb
# Read triplets and count from one picture
#
# Counts non-earth geometry records in one cell.
#
# Integer — the number of triplets graphic/Z/hue received by GetStaticTiles. In the current
# client, Static, Multi and Item are taken into account: multiple records of the same height are
# counted separately. An empty square/another card gives 0. This is not the number of the
# equipment layer, not the number of floors, not the number of unique heights, and not Boolean.

SUB Main()
    # ReadStaticsXY returns a flat Array: graphic, Z, hue, then the next three.
    # Dividing the length by 3 counts the records of one snapshot. A separate GetLayerCount may
    # later give a different number if the world has changed.

    # ReadStaticsXY returns a flat Array: graphic, Z, hue, then the next three.
    VAR tiles = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR count = CInt(GetArrayLength(tiles) / 3)
    UO.Print('Records in this snapshot: ' + CStr(count))
END SUB
```

**Parameter and execution notes:**

- ReadStaticsXY returns a flat Array: graphic, Z, hue, then the next three.
- Dividing the length by 3 counts the records of one snapshot. A separate GetLayerCount may later give a different number if the world has changed.

### Check adjacent cell

```vb
# Check adjacent cell
#
# Counts non-earth geometry records in one cell.
#
# Integer — the number of triplets graphic/Z/hue received by GetStaticTiles. In the current
# client, Static, Multi and Item are taken into account: multiple records of the same height are
# counted separately. An empty square/another card gives 0. This is not the number of the
# equipment layer, not the number of floors, not the number of unique heights, and not Boolean.

SUB Main()
    # The absence of records does not prove the passage of land. The presence of a recording also
    # does not prove that it is a wall.

    # The absence of records does not prove the passage of land. The presence of a recording also does not prove that it is a wall.
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR count = UO.GetLayerCount(x, y, UO.WorldNum())
    IF count > 0 THEN
        UO.Print('Non-land geometry exists: ' + CStr(count))
    ELSE
        UO.Print('No loaded non-land records')
    END IF
END SUB
```

**Parameter and execution notes:**

- The absence of records does not prove the passage of land. The presence of a recording also does not prove that it is a wall.

---

[ru](API-UO-GetLayerCount) · [en](API-UO-GetLayerCount-en) · [uk](API-UO-GetLayerCount-uk) · [de](API-UO-GetLayerCount-de) · [fr](API-UO-GetLayerCount-fr) · [it](API-UO-GetLayerCount-it) · [es](API-UO-GetLayerCount-es) · [zh-tw](API-UO-GetLayerCount-zh-tw) · [ja](API-UO-GetLayerCount-ja) · [ko](API-UO-GetLayerCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
