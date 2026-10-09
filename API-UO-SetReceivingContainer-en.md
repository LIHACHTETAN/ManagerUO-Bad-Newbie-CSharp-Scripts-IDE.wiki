# UO.SetReceivingContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Specifies the receive container for the future Grab.

## Exact syntax

```text
UO.SetReceivingContainer() -> Unit
UO.SetReceivingContainer(id:Integer) -> Unit
UO.SetReceivingContainer(id:String) -> Unit
```

## Parameters

- `id` — Optional serial/alias. "my"/"backpack" - current backpack. A positive ID is stored without checking for existence; 0/negative/no argument clears the setting.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- The string is allowed GetObject, except for special my/backpack. Bridge.SetReceivingContainer assigns State.ReceivingContainer. The item is not transferred by this call.
- After clearing, Grab uses a backpack without an explicit purpose. A positive ID does not by itself confirm that the container is loaded or accessible to the server.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. SetReceivingContainer

Specifies the receive container for the future Grab.

The string is allowed GetObject, except for special my/backpack. Bridge.SetReceivingContainer assigns State.ReceivingContainer. The item is not transferred by this call.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SetReceivingContainer`.

#### 2. SetReceivingContainer

The string is allowed GetObject, except for special my/backpack. Bridge.SetReceivingContainer assigns State.ReceivingContainer. The item is not transferred by this call.

After clearing, Grab uses a backpack without an explicit purpose. A positive ID does not by itself confirm that the container is loaded or accessible to the server.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SetReceivingContainer`.

#### 3. UnsetReceivingContainer

After clearing, Grab uses a backpack without an explicit purpose. A positive ID does not by itself confirm that the container is loaded or accessible to the server.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `UnsetReceivingContainer`.

After clearing, Grab uses a backpack without an explicit purpose. A positive ID does not by itself confirm that the container is loaded or accessible to the server.


## Examples

### Direct call

```vb
# Direct call
#
# Specifies the receive container for the future Grab.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Specifies the receive container for the future Grab.

    # Specifies the receive container for the future Grab.
    UO.SetReceivingContainer("backpack")
End Sub
```

**Parameter and execution notes:**

- Specifies the receive container for the future Grab.

### Explicit option

```vb
# Explicit option
#
# Specifies the receive container for the future Grab.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # The string is allowed GetObject, except for special my/backpack. Bridge.SetReceivingContainer
    # assigns State.ReceivingContainer. The item is not transferred by this call.

    # The string is allowed GetObject, except for special my/backpack. Bridge.SetReceivingContainer assigns State.ReceivingContainer. The item is not transferred by this call.
    UO.SetReceivingContainer()
End Sub
```

**Parameter and execution notes:**

- The string is allowed GetObject, except for special my/backpack. Bridge.SetReceivingContainer assigns State.ReceivingContainer. The item is not transferred by this call.

### Complete helper function

```vb
# Complete helper function
#
# Specifies the receive container for the future Grab.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # After clearing, Grab uses a backpack without an explicit purpose. Positive ID by itself is not
    # confirms that the container is loaded or accessible to the server.

    # After clearing, Grab uses a backpack without an explicit purpose. A positive ID does not by itself confirm that the container is loaded or accessible to the server.
    Dim bag = UO.GetSerial("lastcontainer")
    If UO.IsContainer(bag) Then
        UO.SetReceivingContainer(bag)
    End If
End Sub
```

**Parameter and execution notes:**

- After clearing, Grab uses a backpack without an explicit purpose. A positive ID does not by itself confirm that the container is loaded or accessible to the server.

---

[ru](API-UO-SetReceivingContainer) · [en](API-UO-SetReceivingContainer-en) · [uk](API-UO-SetReceivingContainer-uk) · [de](API-UO-SetReceivingContainer-de) · [fr](API-UO-SetReceivingContainer-fr) · [it](API-UO-SetReceivingContainer-it) · [es](API-UO-SetReceivingContainer-es) · [zh-tw](API-UO-SetReceivingContainer-zh-tw) · [ja](API-UO-SetReceivingContainer-ja) · [ko](API-UO-SetReceivingContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
