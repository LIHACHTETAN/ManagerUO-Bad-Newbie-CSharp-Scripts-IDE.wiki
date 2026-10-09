# UO.GetSurfaceZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the average height of the ground surface in a cell.

## Exact syntax

```text
UO.GetSurfaceZ(X:Any, Y:Any, WorldNum:Any) -> Any
```

## Parameters

- `X` — World coordinate X of the current map cell, not the position in the gump.
- `Y` — World coordinate Y of the current map cell.
- `WorldNum` — Card/facet number; use UO.WorldNum(). Only the currently loaded card is read.

## Returns

Integer - Land.AverageZ, including negative height and 0. If there is no map/ground or map mismatch, 0 is returned, so this value does not distinguish missing data from the true height of 0. This is not Boolean, the floor or the height of the nearest static.

## Behavior

- The command reads the local map and does not trigger movement or target. A cell outside the size of the map is not replaced by a cell in an adjacent column.
- The height of Z, graphic/type, color of hue, flags and equipment layer have different meanings. Null graphic or Z=0 may be valid data; check the result form.

### Internal functions: from call to result

This is a chain of real C# client methods. The names of internal methods are not additional UO commands. The code to run and all supporting procedures are shown below.

#### 1. ExecuteClientApiCompatibility

The GetSurfaceZ branch accepts X/Y/WorldNum.

Returns Integer from the bridge method of the same name.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetSurfaceZ

Transfers reading to the game stream, checks the current card and looks for Land through Map.GetTile.

Returns AverageZ of the first land; when 0 data is not available. The heights Item/Multi/Static are not selected here.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetSurfaceZ`.

#### 3. GetChunk2

Gets X/Y of the map block and the load flag. Checks both axes before calculating the linear index; negative and too large coordinates give null.

Returns the loaded/reused Chunk or null. When load=true can read a block from resources; cold reading does not have a strict time guarantee.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

Reading does not move the character or send commands to the server. The geometry changes between requests; the resulting array is the result of this reading, and not a subscription to changes.


## Examples

### Average height under character

```vb
# Average height under character
#
# Reads the average height of the ground surface in a cell.
#
# Integer - Land.AverageZ, including negative height and 0. If there is no map/ground or map
# mismatch, 0 is returned, so this value does not distinguish missing data from the true height
# of 0. This is not Boolean, the floor or the height of the nearest static.

SUB Main()
    # All three parameters relate to the current cell of the map. z is a numerical height, not the
    # result of movement.

    # All three parameters relate to the current cell of the map. z is a numerical height, not the result of movement.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR z = UO.GetSurfaceZ(x, y, map)
    UO.Print('Average land Z: ' + CStr(z))
END SUB
```

**Parameter and execution notes:**

- All three parameters relate to the current cell of the map. z is a numerical height, not the result of movement.

### Check land availability before reading

```vb
# Check land availability before reading
#
# Reads the average height of the ground surface in a cell.
#
# Integer - Land.AverageZ, including negative height and 0. If there is no map/ground or map
# mismatch, 0 is returned, so this value does not distinguish missing data from the true height
# of 0. This is not Boolean, the floor or the height of the nearest static.

SUB Main()
    # GetMapCell is needed to distinguish missing data from the height of 0. The map may still
    # change between two calls.

    # GetMapCell is needed to distinguish missing data from the height of 0. The map may still change between two calls.
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR cell = UO.GetMapCell(x, y, map)
    IF GetArrayLength(cell) = 3 THEN
        UO.Print('Average: ' + CStr(UO.GetSurfaceZ(x, y, map)))
    ELSE
        UO.Print('No land data')
    END IF
END SUB
```

**Parameter and execution notes:**

- GetMapCell is needed to distinguish missing data from the height of 0. The map may still change between two calls.

### Show change in average height to the east

```vb
# Show change in average height to the east
#
# Reads the average height of the ground surface in a cell.
#
# Integer - Land.AverageZ, including negative height and 0. If there is no map/ground or map
# mismatch, 0 is returned, so this value does not distinguish missing data from the true height
# of 0. This is not Boolean, the floor or the height of the nearest static.

SUB Main()
    # The difference shows the slope of the earth. This example does not move anything and does not
    # calculate the route.

    # The difference shows the slope of the earth. This example does not move anything and does not calculate the route.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR a = UO.GetMapCell(x, y, map)
    VAR b = UO.GetMapCell(x + 1, y, map)
    IF GetArrayLength(a) = 3 AND GetArrayLength(b) = 3 THEN
        VAR difference = UO.GetSurfaceZ(x + 1, y, map) - UO.GetSurfaceZ(x, y, map)
        UO.Print('Average difference: ' + CStr(difference))
    END IF
END SUB
```

**Parameter and execution notes:**

- The difference shows the slope of the earth. This example does not move anything and does not calculate the route.

---

[ru](API-UO-GetSurfaceZ) · [en](API-UO-GetSurfaceZ-en) · [uk](API-UO-GetSurfaceZ-uk) · [de](API-UO-GetSurfaceZ-de) · [fr](API-UO-GetSurfaceZ-fr) · [it](API-UO-GetSurfaceZ-it) · [es](API-UO-GetSurfaceZ-es) · [zh-tw](API-UO-GetSurfaceZ-zh-tw) · [ja](API-UO-GetSurfaceZ-ja) · [ko](API-UO-GetSurfaceZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
