# UO.WaitingMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads _world.ServerMenus.Snapshot().Length != 0.

## Exact syntax

```text
UO.WaitingMenu() -> Integer
```

## Parameters

No parameters.

## Returns

Integer Boolean: 1 - ServerMenus has at least one menu, 0 does not. This is having a menu, not waiting for a script.

## Behavior

- Reads _world.ServerMenus.Snapshot().Length != 0. Legacy server menus are separated from the usual server gumps and context menus.
- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. WaitingMenu

Reads _world.ServerMenus.Snapshot().Length != 0.

Reads _world.ServerMenus.Snapshot().Length != 0. Legacy server menus are separated from the usual server gumps and context menus.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitingMenu`.

#### 2. WaitingMenu

Reads _world.ServerMenus.Snapshot().Length != 0. Legacy server menus are separated from the usual server gumps and context menus.

Integer Boolean: 1 - ServerMenus has at least one menu, 0 does not. This is having a menu, not waiting for a script.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `WaitingMenu`.

Reads the current local state. There is no package, target and automatic update; individual reads may see different states.


## Examples

### Direct call

```vb
# Direct call
#
# Reads _world.ServerMenus.Snapshot().Length != 0.
#
# Integer Boolean: 1 - ServerMenus has at least one menu, 0 does not. This is the presence of a menu, not
# waiting for script.

Sub Main()
    # Reads _world.ServerMenus.Snapshot().Length != 0.

    # Reads _world.ServerMenus.Snapshot().Length != 0.
    UO.Print(UO.WaitingMenu())
End Sub
```

**Parameter and execution notes:**

- Reads _world.ServerMenus.Snapshot().Length != 0.

### Explicit option

```vb
# Explicit option
#
# Reads _world.ServerMenus.Snapshot().Length != 0.
#
# Integer Boolean: 1 - ServerMenus has at least one menu, 0 does not. This is the presence of a menu, not
# waiting for script.

Sub Main()
    # Reads _world.ServerMenus.Snapshot().Length != 0. Legacy server menus are separated from the usual
    # server gumps and context menu.

    # Reads _world.ServerMenus.Snapshot().Length != 0. Legacy server menus are separated from the usual server gumps and context menus.
    If UO.WaitingMenu() Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**Parameter and execution notes:**

- Reads _world.ServerMenus.Snapshot().Length != 0. Legacy server menus are separated from the usual server gumps and context menus.

### Complete helper function

```vb
# Complete helper function
#
# Reads _world.ServerMenus.Snapshot().Length != 0.
#
# Integer Boolean: 1 - ServerMenus has at least one menu, 0 does not. This is the presence of a menu, not
# waiting for script.

Sub Main()
    # Reads the current local state. There is no package, target and automatic update; separate
    # readings can see different states.

    # Reads the current local state. There is no package, target and automatic update; individual reads may see different states.
    Dim before = UO.WaitingMenu()
    UO.Wait(500)
    Dim after = UO.WaitingMenu()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Parameter and execution notes:**

- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

---

[ru](API-UO-WaitingMenu) · [en](API-UO-WaitingMenu-en) · [uk](API-UO-WaitingMenu-uk) · [de](API-UO-WaitingMenu-de) · [fr](API-UO-WaitingMenu-fr) · [it](API-UO-WaitingMenu-it) · [es](API-UO-WaitingMenu-es) · [zh-tw](API-UO-WaitingMenu-zh-tw) · [ja](API-UO-WaitingMenu-ja) · [ko](API-UO-WaitingMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
