# UO.UnsetCatchBag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Clears the receive container for Grab.

## Exact syntax

```text
UO.UnsetCatchBag() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ExecuteLegacyManualAlias calls UnsetReceivingContainer; bridge assigns ReceivingContainer=0. The subsequent Grab uses a backpack. This is not bag removal.
- Modifies or displays only the specified local data. This command does not have server confirmation.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Clears the receive container for Grab.

ExecuteLegacyManualAlias calls UnsetReceivingContainer; bridge assigns ReceivingContainer=0. The subsequent Grab uses a backpack. This is not bag removal.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. UnsetReceivingContainer

ExecuteLegacyManualAlias calls UnsetReceivingContainer; bridge assigns ReceivingContainer=0. The subsequent Grab uses a backpack. This is not bag removal.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `UnsetReceivingContainer`.

Modifies or displays only the specified local data. This command does not have server confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Clears the receive container for Grab.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Clears the receive container for Grab.

    # Clears the receive container for Grab.
    UO.UnsetCatchBag()
End Sub
```

**Parameter and execution notes:**

- Clears the receive container for Grab.

### Explicit option

```vb
# Explicit option
#
# Clears the receive container for Grab.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # ExecuteLegacyManualAlias calls UnsetReceivingContainer; bridge assigns
    # ReceivingContainer=0. The subsequent Grab uses a backpack. This is not bag removal.

    # ExecuteLegacyManualAlias calls UnsetReceivingContainer; bridge assigns ReceivingContainer=0. The subsequent Grab uses a backpack. This is not bag removal.
    UO.SetCatchBag("backpack")
    UO.UnsetCatchBag()
End Sub
```

**Parameter and execution notes:**

- ExecuteLegacyManualAlias calls UnsetReceivingContainer; bridge assigns ReceivingContainer=0. The subsequent Grab uses a backpack. This is not bag removal.

### Complete helper function

```vb
# Complete helper function
#
# Clears the receive container for Grab.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Modifies or displays only the specified local data. Server confirmation from this
    # there is no team.

    # Modifies or displays only the specified local data. This command does not have server confirmation.
    UO.UnsetCatchBag()
    UO.Print(UO.Backpack())
End Sub
```

**Parameter and execution notes:**

- Modifies or displays only the specified local data. This command does not have server confirmation.

---

[ru](API-UO-UnsetCatchBag) · [en](API-UO-UnsetCatchBag-en) · [uk](API-UO-UnsetCatchBag-uk) · [de](API-UO-UnsetCatchBag-de) · [fr](API-UO-UnsetCatchBag-fr) · [it](API-UO-UnsetCatchBag-it) · [es](API-UO-UnsetCatchBag-es) · [zh-tw](API-UO-UnsetCatchBag-zh-tw) · [ja](API-UO-UnsetCatchBag-ja) · [ko](API-UO-UnsetCatchBag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
