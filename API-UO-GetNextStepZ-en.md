# UO.GetNextStepZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Calculates the estimated height of the next step in the specified direction.

## Exact syntax

```text
UO.GetNextStepZ(CurrX:Any, CurrY:Any, DestX:Any, DestY:Any, WorldNum:Any, CurrZ:Any) -> Integer
```

## Parameters

- `CurrX` — Initial world X, usually UO.GetX().
- `CurrY` — Initial world Y, usually UO.GetY().
- `DestX` — X destination. To check one specific step, pass an adjacent cell.
- `DestY` — Y destination; together with DestX specifies the direction of one step, rather than a complete route.
- `WorldNum` — Card/facet number; use UO.WorldNum(). Only the currently loaded card is read.
- `CurrZ` — Initial height Z, usually UO.GetZ(); geometric calculation uses the range -128..127.

## Returns

Integer — calculated Z of the next step; 0 and negative numbers are valid heights. When a character or another 0 card is disabled. The method returns the Z check component even if it is not passable; the number itself is not confirmation of passage. For flag and height together use IsWorldCellPassable and read [0]/[1].

## Behavior

- The command reads the local map and does not trigger movement or target. A cell outside the size of the map is not replaced by a cell in an adjacent column.
- The height of Z, graphic/type, color of hue, flags and equipment layer have different meanings. Null graphic or Z=0 may be valid data; check the result form.
- The calculation does not take a step and does not open the door. It checks the local geometry; the server may reject the actual movement. If bridge does not return Z, CurrZ is used.

### Internal functions: from call to result

This is a chain of real C# client methods. The names of internal methods are not additional UO commands. The code to run and all supporting procedures are shown below.

#### 1. ExecuteClientApiCompatibility

Branch GetNextStepZ parses six arguments; if there is no connection or another card returns 0.

Transfers CurrX/CurrY/CurrZ/DestX/DestY/WorldNum to CheckWorldStep. Selects [1], not [0]; if the result is short, it returns CurrZ.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. CheckWorldStep

On the game stream, it checks the map/Pathfinder, determines the direction based on the signs of the coordinate difference, and limits the original Z to the range sbyte.

CanWalkForQuery calculates the neighboring cell and Z; returns [passable, z]. Missing card/Pathfinder gives [0,CurrZ], matching X/Y - [1,CurrZ].

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CheckWorldStep`.

#### 3. CanWalkForQuery

Tests a single transition against local geometry rules without running an autopath.

Returns the passability and changes X/Y/Z by reference. The check does not inherit someone else's active script route filter.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CanWalkForQuery`.

#### 4. GetChunk2

Gets X/Y of the map block and the load flag. Checks both axes before calculating the linear index; negative and too large coordinates give null.

Returns the loaded/reused Chunk or null. When load=true can read a block from resources; cold reading does not have a strict time guarantee.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

Reading does not move the character or send commands to the server. The geometry changes between requests; the resulting array is the result of this reading, and not a subscription to changes.


## Examples

### Find out the estimated height of the eastern step

```vb
# Find out the estimated height of the eastern step
#
# Calculates the estimated height of the next step in the specified direction.
#
# Integer — calculated Z of the next step; 0 and negative numbers are valid heights. When a
# character or another 0 card is disabled. The method returns the Z check component even if it
# is not passable; the number itself is not confirmation of passage. For flag and height
# together use IsWorldCellPassable and read [0]/[1].

SUB Main()
    # Six parameters: original X/Y, neighboring X/Y, map and original Z. nextZ - height, not
    # TRUE/FALSE.

    # Six parameters: original X/Y, neighboring X/Y, map and original Z. nextZ - height, not TRUE/FALSE.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z)
    UO.Print('Candidate Z: ' + CStr(nextZ))
END SUB
```

**Parameter and execution notes:**

- Six parameters: original X/Y, neighboring X/Y, map and original Z. nextZ - height, not TRUE/FALSE.

### Get the terrain flag and altitude together

```vb
# Get the terrain flag and altitude together
#
# Calculates the estimated height of the next step in the specified direction.
#
# Integer — calculated Z of the next step; 0 and negative numbers are valid heights. When a
# character or another 0 card is disabled. The method returns the Z check component even if it
# is not passable; the number itself is not confirmation of passage. For flag and height
# together use IsWorldCellPassable and read [0]/[1].

SUB Main()
    # IsWorldCellPassable has a different order of seven arguments:
    # CurrX,CurrY,CurrZ,DestX,DestY,DestZ,WorldNum.
    # Logical 1/0 - only stepResult[0]. stepResult[1] and the result GetNextStepZ remain the height.

    # IsWorldCellPassable has a different order of seven arguments: CurrX,CurrY,CurrZ,DestX,DestY,DestZ,WorldNum.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR stepResult = UO.IsWorldCellPassable(x, y, z, x + 1, y, z, UO.WorldNum())
    IF GetArrayLength(stepResult) = 2 THEN
        IF stepResult[0] = TRUE THEN
            UO.Print('Passable, Z: ' + CStr(stepResult[1]))
        ELSE
            UO.Print('Blocked')
        END IF
    END IF
END SUB
```

**Parameter and execution notes:**

- IsWorldCellPassable has a different order of seven arguments: CurrX,CurrY,CurrZ,DestX,DestY,DestZ,WorldNum.
- Logical 1/0 - only stepResult[0]. stepResult[1] and the result GetNextStepZ remain the height.

### Separate shutdown from true altitude 0

```vb
# Separate shutdown from true altitude 0
#
# Calculates the estimated height of the next step in the specified direction.
#
# Integer — calculated Z of the next step; 0 and negative numbers are valid heights. When a
# character or another 0 card is disabled. The method returns the Z check component even if it
# is not passable; the number itself is not confirmation of passage. For flag and height
# together use IsWorldCellPassable and read [0]/[1].

SUB Main()
    # The call is made only when there is a known connection. Between checking and reading, the
    # connection may be lost; Z=0 is still not a success code.

    # The call is made only when there is a known connection. Between checking and reading, the connection may be lost; Z=0 is still not a success code.
    IF UO.Connected() = TRUE THEN
        VAR x = UO.GetX()
        VAR y = UO.GetY()
        VAR z = UO.GetNextStepZ(x, y, x, y + 1, UO.WorldNum(), UO.GetZ())
        UO.Print('South candidate Z: ' + CStr(z))
    ELSE
        UO.Print('Character disconnected')
    END IF
END SUB
```

**Parameter and execution notes:**

- The call is made only when there is a known connection. Between checking and reading, the connection may be lost; Z=0 is still not a success code.

---

[ru](API-UO-GetNextStepZ) · [en](API-UO-GetNextStepZ-en) · [uk](API-UO-GetNextStepZ-uk) · [de](API-UO-GetNextStepZ-de) · [fr](API-UO-GetNextStepZ-fr) · [it](API-UO-GetNextStepZ-it) · [es](API-UO-GetNextStepZ-es) · [zh-tw](API-UO-GetNextStepZ-zh-tw) · [ja](API-UO-GetNextStepZ-ja) · [ko](API-UO-GetNextStepZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
