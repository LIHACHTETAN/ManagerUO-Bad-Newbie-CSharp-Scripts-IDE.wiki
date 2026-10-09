# UO.RemoveFigure

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Deletes a local map figure by its ID.

## Exact syntax

```text
UO.RemoveFigure(FigureID:Any) -> Any
```

## Parameters

- `FigureID` — Integer ID, returned by AddFigure. This is not an item's serial, nor is it a ID gump item.

## Returns

Integer — the result of bridge.RemoveMapFigure: 1/0 based on the presence of a distant figure. The Runtime record is deleted regardless of the result of bridge.

## Behavior

- First calls bridge.RemoveMapFigure, then state.MapFigures.Remove(id), then returns bridge result. Unknown ID does not create a shape and does not trigger a server action.
- The local figure of the map is not an object of the world. Other shapes and server geometry do not change.
- WorldMapGump stores drawings in a static process-local dictionary. Ordinary scripts/chat/macros in one world/profile share GetPersistentState and the same ID counter; separate Manager processes do not share drawings. World.Clear/YokoScripts.Clear and profile-state loading do not clear or restore this drawing dictionary (the loader restores only UserStatics). Existing drawings may therefore survive a same-process world/profile switch, subject to their worldNum filter; a newly loaded state can reuse an existing drawing ID. ClearFigures explicitly clears drawings and the current state records. Success means stored/removed data, not proof that an open map rendered it.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Deletes a local map figure by its ID.

First calls bridge.RemoveMapFigure, then state.MapFigures.Remove(id), then returns bridge result. Unknown ID does not create a shape and does not trigger a server action.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. RemoveMapFigure

First calls bridge.RemoveMapFigure, then state.MapFigures.Remove(id), then returns bridge result. Unknown ID does not create a shape and does not trigger a server action.

Integer — the result of bridge.RemoveMapFigure: 1/0 based on the presence of a distant figure. The Runtime record is deleted regardless of the result of bridge.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `RemoveMapFigure`.

#### 3. GetPersistentState

WorldMapGump stores drawings in a static process-local dictionary. Ordinary scripts/chat/macros in one world/profile share GetPersistentState and the same ID counter; separate Manager processes do not share drawings. World.Clear/YokoScripts.Clear and profile-state loading do not clear or restore this drawing dictionary (the loader restores only UserStatics). Existing drawings may therefore survive a same-process world/profile switch, subject to their worldNum filter; a newly loaded state can reuse an existing drawing ID. ClearFigures explicitly clears drawings and the current state records. Success means stored/removed data, not proof that an open map rendered it.

WorldMapGump stores drawings in a static process-local dictionary. Ordinary scripts/chat/macros in one world/profile share GetPersistentState and the same ID counter; separate Manager processes do not share drawings. World.Clear/YokoScripts.Clear and profile-state loading do not clear or restore this drawing dictionary (the loader restores only UserStatics). Existing drawings may therefore survive a same-process world/profile switch, subject to their worldNum filter; a newly loaded state can reuse an existing drawing ID. ClearFigures explicitly clears drawings and the current state records. Success means stored/removed data, not proof that an open map rendered it.

Project source: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; function `GetPersistentState`.

The local figure of the map is not an object of the world. Other shapes and server geometry do not change.


## Examples

### Direct call

```vb
# Direct call
#
# Deletes a local map figure by its ID.
#
# Integer — the result of bridge.RemoveMapFigure: 1/0 based on the presence of a distant figure. Runtime-record
# is deleted regardless of the result of bridge.

Sub Main()
    # Deletes a local map figure by its ID.

    # Deletes a local map figure by its ID.
    UO.Print(UO.RemoveFigure(1))
End Sub
```

**Parameter and execution notes:**

- Deletes a local map figure by its ID.

### Explicit option

```vb
# Explicit option
#
# Deletes a local map figure by its ID.
#
# Integer — the result of bridge.RemoveMapFigure: 1/0 based on the presence of a distant figure. Runtime-record
# is deleted regardless of the result of bridge.

Sub Main()
    # First calls bridge.RemoveMapFigure, then state.MapFigures.Remove(id), then returns
    # bridge-result. Unknown ID does not create a shape and does not trigger a server action.

    # First calls bridge.RemoveMapFigure, then state.MapFigures.Remove(id), then returns bridge result. Unknown ID does not create a shape and does not trigger a server action.
    Dim figure(10)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = UO.GetX() + 1
    figure[5] = UO.GetY() + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    figure[10] = "Example"
    Dim id = UO.AddFigure(figure)
    If id > 0 Then
        UO.Print(UO.RemoveFigure(id))
    End If
End Sub
```

**Parameter and execution notes:**

- First calls bridge.RemoveMapFigure, then state.MapFigures.Remove(id), then returns bridge result. Unknown ID does not create a shape and does not trigger a server action.

### Complete helper function

```vb
# Complete helper function
#
# Deletes a local map figure by its ID.
#
# Integer — the result of bridge.RemoveMapFigure: 1/0 based on the presence of a distant figure. Runtime-record
# is deleted regardless of the result of bridge.

Sub Main()
    # The local figure of the map is not an object of the world. Other shapes and server geometry are not
    # are changing.

    # The local figure of the map is not an object of the world. Other shapes and server geometry do not change.
    Dim id = 1
    Dim first = UO.RemoveFigure(id)
    Dim second = UO.RemoveFigure(id)
    UO.Print(STR(first) & " " & STR(second))
End Sub
```

**Parameter and execution notes:**

- The local figure of the map is not an object of the world. Other shapes and server geometry do not change.

---

[ru](API-UO-RemoveFigure) · [en](API-UO-RemoveFigure-en) · [uk](API-UO-RemoveFigure-uk) · [de](API-UO-RemoveFigure-de) · [fr](API-UO-RemoveFigure-fr) · [it](API-UO-RemoveFigure-it) · [es](API-UO-RemoveFigure-es) · [zh-tw](API-UO-RemoveFigure-zh-tw) · [ja](API-UO-RemoveFigure-ja) · [ko](API-UO-RemoveFigure-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
