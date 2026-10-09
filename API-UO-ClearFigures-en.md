# UO.ClearFigures

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Deletes all custom map shapes and their runtime entries.

## Exact syntax

```text
UO.ClearFigures() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value.

## Behavior

- Clears WorldMapGump.ClearYokoMapFigures and state.MapFigures. The base map and UserStatics are not changed.
- ClearYokoMapFigures clears the static collection WorldMapGump in the process, then the command clears MapFigures of its runtime state. This cleanup scope is determined by the overall client collection, not just the name of the calling script.
- Ordinary user map markers (userMarkers.usr) are preserved.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Deletes all custom map shapes and their runtime entries. At this stage `ClearMapFigures` are called. The status of `MapFigures` is read or changed. Cleans WorldMapGump.ClearYokoMapFigures and state.MapFigures. The base map and UserStatics are not changed. Ordinary user map markers (userMarkers.usr) are preserved.

```csharp
case "clearfigures":
                    bridge.ClearMapFigures();
                    state.MapFigures.Clear();
                    return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. ClearMapFigures

The `ClearMapFigures` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void ClearMapFigures() => Invoke(WorldMapGump.ClearYokoMapFigures);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ClearMapFigures`.

Result of the external command: Unit - no return value.


## Examples

### Clear state

```vb
# Clear state
#
# Deletes all custom map shapes and their runtime entries.
#
# Unit - There is no return value.

SUB Main()
    # Deletes all custom map shapes and their runtime entries.

    # Deletes all custom map shapes and their runtime entries.
    UO.ClearFigures()
END SUB
```

**Parameter and execution notes:**

- Deletes all custom map shapes and their runtime entries.

### Clear after setup

```vb
# Clear after setup
#
# Deletes all custom map shapes and their runtime entries.
#
# Unit - There is no return value.

SUB Main()
    # Create a local shape for the current map, then delete all custom shapes.

    # Create a local shape for the current map, then delete all custom shapes.
    DIM figure(9)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = figure[2] + 1
    figure[5] = figure[3] + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    VAR figureId = UO.AddFigure(figure)
    UO.ClearFigures()
END SUB
```

**Parameter and execution notes:**

- Create a local shape for the current map, then delete all custom shapes.

### Re-cleaning

```vb
# Re-cleaning
#
# Deletes all custom map shapes and their runtime entries.
#
# Unit - There is no return value.

SUB Main()
    # Clearing an empty set is acceptable and does not create a new setting.

    # Clearing an empty set is acceptable and does not create a new setting.
    UO.ClearFigures()
    UO.ClearFigures()
END SUB
```

**Parameter and execution notes:**

- Clearing an empty set is acceptable and does not create a new setting.

---

[ru](API-UO-ClearFigures) · [en](API-UO-ClearFigures-en) · [uk](API-UO-ClearFigures-uk) · [de](API-UO-ClearFigures-de) · [fr](API-UO-ClearFigures-fr) · [it](API-UO-ClearFigures-it) · [es](API-UO-ClearFigures-es) · [zh-tw](API-UO-ClearFigures-zh-tw) · [ja](API-UO-ClearFigures-ja) · [ko](API-UO-ClearFigures-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
