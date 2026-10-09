# UO.UnsetReceivingContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Clears the saved reception container.

## Exact syntax

```text
UO.UnsetReceivingContainer() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- UnsetReceivingContainer assigns ReceivingContainer=0. The subsequent Grab uses a backpack without an explicit purpose. Items are not transferred.
- Modifies or displays only the specified local data. This command does not have server confirmation.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. UnsetReceivingContainer

Clears the saved reception container.

UnsetReceivingContainer assigns ReceivingContainer=0. The subsequent Grab uses a backpack without an explicit purpose. Items are not transferred.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `UnsetReceivingContainer`.

#### 2. UnsetReceivingContainer

UnsetReceivingContainer assigns ReceivingContainer=0. The subsequent Grab uses a backpack without an explicit purpose. Items are not transferred.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `UnsetReceivingContainer`.

Modifies or displays only the specified local data. This command does not have server confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Clears the saved reception container.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Clears the saved reception container.

    # Clears the saved reception container.
    UO.UnsetReceivingContainer()
End Sub
```

**Parameter and execution notes:**

- Clears the saved reception container.

### Explicit option

```vb
# Explicit option
#
# Clears the saved reception container.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # UnsetReceivingContainer assigns ReceivingContainer=0. Subsequent Grab without explicit
    # destination uses a backpack. Items are not transferred.

    # UnsetReceivingContainer assigns ReceivingContainer=0. The subsequent Grab uses a backpack without an explicit purpose. Items are not transferred.
    UO.SetReceivingContainer("backpack")
    UO.UnsetReceivingContainer()
End Sub
```

**Parameter and execution notes:**

- UnsetReceivingContainer assigns ReceivingContainer=0. The subsequent Grab uses a backpack without an explicit purpose. Items are not transferred.

### Complete helper function

```vb
# Complete helper function
#
# Clears the saved reception container.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Modifies or displays only the specified local data. Server confirmation from this
    # there is no team.

    # Modifies or displays only the specified local data. This command does not have server confirmation.
    UO.UnsetReceivingContainer()
    UO.Print(UO.Backpack())
End Sub
```

**Parameter and execution notes:**

- Modifies or displays only the specified local data. This command does not have server confirmation.

---

[ru](API-UO-UnsetReceivingContainer) · [en](API-UO-UnsetReceivingContainer-en) · [uk](API-UO-UnsetReceivingContainer-uk) · [de](API-UO-UnsetReceivingContainer-de) · [fr](API-UO-UnsetReceivingContainer-fr) · [it](API-UO-UnsetReceivingContainer-it) · [es](API-UO-UnsetReceivingContainer-es) · [zh-tw](API-UO-UnsetReceivingContainer-zh-tw) · [ja](API-UO-UnsetReceivingContainer-ja) · [ko](API-UO-UnsetReceivingContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
