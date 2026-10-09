# UO.MenuHookPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the presence of registered menu hooks.

## Exact syntax

```text
UO.MenuHookPresent() -> Any
```

## Parameters

No parameters.

## Returns

Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks no. The menu itself may still be missing.

## Behavior

- Reads the presence of registered menu hooks. Does not wait for a menu, does not check for the presence of server gump and does not consume hook.
- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Reads the presence of registered menu hooks.

Reads the presence of registered menu hooks. Does not wait for a menu, does not check for the presence of server gump and does not consume hook.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. MenuHookPresent

Reads the presence of registered menu hooks. Does not wait for a menu, does not check for the presence of server gump and does not consume hook.

Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks no. The menu itself may still be missing.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `MenuHookPresent`.

Reads the current local state. There is no package, target and automatic update; individual reads may see different states.


## Examples

### Direct call

```vb
# Direct call
#
# Reads the presence of registered menu hooks.
#
# Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks no. The menu itself may still be missing.

Sub Main()
    # Reads the presence of registered menu hooks.

    # Reads the presence of registered menu hooks.
    UO.Print(UO.MenuHookPresent())
End Sub
```

**Parameter and execution notes:**

- Reads the presence of registered menu hooks.

### Explicit option

```vb
# Explicit option
#
# Reads the presence of registered menu hooks.
#
# Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks no. The menu itself may still be missing.

Sub Main()
    # Reads the presence of registered menu hooks. Doesn't wait for menus, doesn't check for server availability
    # gump and does not consume hook.

    # Reads the presence of registered menu hooks. Does not wait for a menu, does not check for the presence of server gump and does not consume hook.
    UO.WaitMenu("Craft", "Tools")
    UO.Print(UO.MenuHookPresent())
End Sub
```

**Parameter and execution notes:**

- Reads the presence of registered menu hooks. Does not wait for a menu, does not check for the presence of server gump and does not consume hook.

### Complete helper function

```vb
# Complete helper function
#
# Reads the presence of registered menu hooks.
#
# Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks no. The menu itself may still be missing.

Sub Main()
    # Reads the current local state. There is no package, target and automatic update; separate
    # readings can see different states.

    # Reads the current local state. There is no package, target and automatic update; individual reads may see different states.
    Dim before = UO.MenuHookPresent()
    UO.Wait(500)
    Dim after = UO.MenuHookPresent()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Parameter and execution notes:**

- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

---

[ru](API-UO-MenuHookPresent) · [en](API-UO-MenuHookPresent-en) · [uk](API-UO-MenuHookPresent-uk) · [de](API-UO-MenuHookPresent-de) · [fr](API-UO-MenuHookPresent-fr) · [it](API-UO-MenuHookPresent-it) · [es](API-UO-MenuHookPresent-es) · [zh-tw](API-UO-MenuHookPresent-zh-tw) · [ja](API-UO-MenuHookPresent-ja) · [ko](API-UO-MenuHookPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
