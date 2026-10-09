# UO.CloseMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Cancels all active old server menus via CancelForYoko.

## Exact syntax

```text
UO.CloseMenu() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value.

## Behavior

- Iterates through snapshot ServerMenus and discards each model. Does not delete automatic menu hooks and does not close random gump/interface windows.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Cancels all active old server menus via CancelForYoko. At this stage `CloseMenu` are called. Iterates through snapshot ServerMenus and discards each model. Does not delete automatic menu hooks and does not close random gump/interface windows.

```csharp
case "closemenu": bridge.CloseMenu(); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. CloseMenu

The `CloseMenu` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void CloseMenu() => Invoke(() =>
        {
            foreach (SessionMenu menu in _world.ServerMenus.Snapshot())
                menu.CancelForYoko();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `CloseMenu`.

Result of the external command: Unit - no return value.


## Examples

### Cancel open menus

```vb
# Cancel open menus
#
# Cancels all active old server menus via CancelForYoko.
#
# Unit - There is no return value.

SUB Main()
    # Cancellation applies to old MenuGump/server menus.

    # Cancellation applies to old MenuGump/server menus.
    UO.CloseMenu()
END SUB
```

**Parameter and execution notes:**

- Cancellation applies to old MenuGump/server menus.

### Remove hooks and cancel menu

```vb
# Remove hooks and cancel menu
#
# Cancels all active old server menus via CancelForYoko.
#
# Unit - There is no return value.

SUB Main()
    # Automatic selection and open menus are handled by separate commands.

    # Automatic selection and open menus are handled by separate commands.
    UO.CancelAllMenuHooks()
    UO.CloseMenu()
END SUB
```

**Parameter and execution notes:**

- Automatic selection and open menus are handled by separate commands.

### Cancel after viewing

```vb
# Cancel after viewing
#
# Cancels all active old server menus via CancelForYoko.
#
# Unit - There is no return value.

SUB Main()
    # A snapshot of the list is saved in items even after canceling the menu.

    # A snapshot of the list is saved in items even after canceling the menu.
    VAR items = UO.GetLastMenuItems()
    UO.Print(STR(GetArrayLength(items)))
    UO.CloseMenu()
END SUB
```

**Parameter and execution notes:**

- A snapshot of the list is saved in items even after canceling the menu.

---

[ru](API-UO-CloseMenu) · [en](API-UO-CloseMenu-en) · [uk](API-UO-CloseMenu-uk) · [de](API-UO-CloseMenu-de) · [fr](API-UO-CloseMenu-fr) · [it](API-UO-CloseMenu-it) · [es](API-UO-CloseMenu-es) · [zh-tw](API-UO-CloseMenu-zh-tw) · [ja](API-UO-CloseMenu-ja) · [ko](API-UO-CloseMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
