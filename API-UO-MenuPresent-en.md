# UO.MenuPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

MenuPresent directly calls WaitingMenu.

## Exact syntax

```text
UO.MenuPresent() -> Any
```

## Parameters

No parameters.

## Returns

Integer Boolean: 1 - yes server menu, 0 - no.

## Behavior

- MenuPresent directly calls WaitingMenu. Does not check GetGumpsCount, context menus or registered hooks.
- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

MenuPresent directly calls WaitingMenu.

MenuPresent directly calls WaitingMenu. Does not check GetGumpsCount, context menus or registered hooks.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. MenuPresent

MenuPresent directly calls WaitingMenu. Does not check GetGumpsCount, context menus or registered hooks.

Integer Boolean: 1 - yes server menu, 0 - no.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `MenuPresent`.

Reads the current local state. There is no package, target and automatic update; individual reads may see different states.


## Examples

### Direct call

```vb
# Direct call
#
# MenuPresent directly calls WaitingMenu.
#
# Integer Boolean: 1 - yes server menu, 0 - no.

Sub Main()
    # MenuPresent directly calls WaitingMenu.

    # MenuPresent directly calls WaitingMenu.
    UO.Print(UO.MenuPresent())
End Sub
```

**Parameter and execution notes:**

- MenuPresent directly calls WaitingMenu.

### Explicit option

```vb
# Explicit option
#
# MenuPresent directly calls WaitingMenu.
#
# Integer Boolean: 1 - yes server menu, 0 - no.

Sub Main()
    # MenuPresent directly calls WaitingMenu. Doesn't check GetGumpsCount, context menus or
    # registered hooks.

    # MenuPresent directly calls WaitingMenu. Does not check GetGumpsCount, context menus or registered hooks.
    If UO.MenuPresent() Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**Parameter and execution notes:**

- MenuPresent directly calls WaitingMenu. Does not check GetGumpsCount, context menus or registered hooks.

### Complete helper function

```vb
# Complete helper function
#
# MenuPresent directly calls WaitingMenu.
#
# Integer Boolean: 1 - yes server menu, 0 - no.

Sub Main()
    # Reads the current local state. There is no package, target and automatic update; separate
    # readings can see different states.

    # Reads the current local state. There is no package, target and automatic update; individual reads may see different states.
    Dim before = UO.MenuPresent()
    UO.Wait(500)
    Dim after = UO.MenuPresent()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Parameter and execution notes:**

- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

---

[ru](API-UO-MenuPresent) · [en](API-UO-MenuPresent-en) · [uk](API-UO-MenuPresent-uk) · [de](API-UO-MenuPresent-de) · [fr](API-UO-MenuPresent-fr) · [it](API-UO-MenuPresent-it) · [es](API-UO-MenuPresent-es) · [zh-tw](API-UO-MenuPresent-zh-tw) · [ja](API-UO-MenuPresent-ja) · [ko](API-UO-MenuPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
