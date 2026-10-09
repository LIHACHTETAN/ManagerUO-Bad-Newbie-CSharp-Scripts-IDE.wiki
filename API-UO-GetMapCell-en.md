# UO.GetMapCell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads graphic, height and land flags in one map cell.

## Exact syntax

```text
UO.GetMapCell(X:Any, Y:Any, WorldNum:Any) -> Any
```

## Parameters

- `X` — World coordinate X of the current map cell, not the position in the gump.
- `Y` — World coordinate Y of the current map cell.
- `WorldNum` — Card/facet number; use UO.WorldNum(). Only the currently loaded card is read.

## Returns

Array of three Integer: [0] graphic/type lands, [1] world Z bases land, [2] minor 32 flag bits tiledata. An inaccessible cell or another card gives an empty Array. This is not serial, Boolean or Pascal record; do not use .Tile/.Z fields. For the number of fields, call GetArrayLength(cell).

## Behavior

- The command reads the local map and does not trigger movement or target. A cell outside the size of the map is not replaced by a cell in an adjacent column.
- The height of Z, graphic/type, color of hue, flags and equipment layer have different meanings. Null graphic or Z=0 may be valid data; check the result form.

### Internal functions: from call to result

This is a chain of real C# client methods. The names of internal methods are not additional UO commands. The code to run and all supporting procedures are shown below.

#### 1. ExecuteClientApiCompatibility

The GetMapCell branch takes three arguments X/Y/WorldNum and converts them to Integer.

Copies int[] from bridge.GetLandscapeTile to Array script values, preserving the order of all three fields.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetLandscapeTile

Receives X/Y/card via Invoke on the game stream. If the map does not match, returns an empty int[]; otherwise looks for Land in the cell list.

Returns [graphic, Z, flags32] or an empty array. Z is the base of land, flags32 is the low-order 32 of the tiledata bit. GetSurfaceZ reads AverageZ separately.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetLandscapeTile`.

#### 3. GetChunk2

Gets X/Y of the map block and the load flag. Checks both axes before calculating the linear index; negative and too large coordinates give null.

Returns the loaded/reused Chunk or null. When load=true can read a block from resources; cold reading does not have a strict time guarantee.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

Reading does not move the character or send commands to the server. The geometry changes between requests; the resulting array is the result of this reading, and not a subscription to changes.


## Examples

### Read the ground under the character

```vb
# Read the ground under the character
#
# Reads graphic, height and land flags in one map cell.
#
# Array of three Integer: [0] graphic/type lands, [1] world Z bases land, [2] minor 32 flag bits
# tiledata. An inaccessible cell or another card gives an empty Array. This is not serial,
# Boolean or Pascal record; do not use .Tile/.Z fields. For the number of fields, call
# GetArrayLength(cell).

SUB Main()
    # X/Y are taken from self, WorldNum is the current card. cell saves all fields of one call.
    # The indices start with 0. cell[1] is a height, not a sign of a successful search; an empty
    # array is checked before indexing.

    # X/Y are taken from self, WorldNum is the current card. cell saves all fields of one call.
    VAR cell = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(cell) = 3 THEN
        UO.Print('Type: ' + CStr(cell[0]))
        UO.Print('Land Z: ' + CStr(cell[1]))
        UO.Print('Flags: ' + CStr(cell[2]))
    ELSE
        UO.Print('Map cell unavailable')
    END IF
END SUB
```

**Parameter and execution notes:**

- X/Y are taken from self, WorldNum is the current card. cell saves all fields of one call.
- The indices start with 0. cell[1] is a height, not a sign of a successful search; an empty array is checked before indexing.

### Compare two adjacent cells

```vb
# Compare two adjacent cells
#
# Reads graphic, height and land flags in one map cell.
#
# Array of three Integer: [0] graphic/type lands, [1] world Z bases land, [2] minor 32 flag bits
# tiledata. An inaccessible cell or another card gives an empty Array. This is not serial,
# Boolean or Pascal record; do not use .Tile/.Z fields. For the number of fields, call
# GetArrayLength(cell).

SUB Main()
    # The second call reads the square to the east, both using the same card.
    # The difference in ground heights does not prove passability: walls, statics and other objects
    # are checked separately.

    # The second call reads the square to the east, both using the same card.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR here = UO.GetMapCell(x, y, map)
    VAR east = UO.GetMapCell(x + 1, y, map)
    IF GetArrayLength(here) = 3 AND GetArrayLength(east) = 3 THEN
        UO.Print('Land difference: ' + CStr(east[1] - here[1]))
    END IF
END SUB
```

**Parameter and execution notes:**

- The second call reads the square to the east, both using the same card.
- The difference in ground heights does not prove passability: walls, statics and other objects are checked separately.

### Compare the base of the earth with the average surface

```vb
# Compare the base of the earth with the average surface
#
# Reads graphic, height and land flags in one map cell.
#
# Array of three Integer: [0] graphic/type lands, [1] world Z bases land, [2] minor 32 flag bits
# tiledata. An inaccessible cell or another card gives an empty Array. This is not serial,
# Boolean or Pascal record; do not use .Tile/.Z fields. For the number of fields, call
# GetArrayLength(cell).

SUB Main()
    # GetMapCell reads Land.Z; GetSurfaceZ reads Land.AverageZ.
    # Both values are height. On sloping ground they may vary; This is not the height of the floor
    # of the house.

    # GetMapCell reads Land.Z; GetSurfaceZ reads Land.AverageZ.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR cell = UO.GetMapCell(x, y, map)
    IF GetArrayLength(cell) = 3 THEN
        VAR average = UO.GetSurfaceZ(x, y, map)
        UO.Print('Base: ' + CStr(cell[1]) + ', average: ' + CStr(average))
    END IF
END SUB
```

**Parameter and execution notes:**

- GetMapCell reads Land.Z; GetSurfaceZ reads Land.AverageZ.
- Both values are height. On sloping ground they may vary; This is not the height of the floor of the house.

---

[ru](API-UO-GetMapCell) · [en](API-UO-GetMapCell-en) · [uk](API-UO-GetMapCell-uk) · [de](API-UO-GetMapCell-de) · [fr](API-UO-GetMapCell-fr) · [it](API-UO-GetMapCell-it) · [es](API-UO-GetMapCell-es) · [zh-tw](API-UO-GetMapCell-zh-tw) · [ja](API-UO-GetMapCell-ja) · [ko](API-UO-GetMapCell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
