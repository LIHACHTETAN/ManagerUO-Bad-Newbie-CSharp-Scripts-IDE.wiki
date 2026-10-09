# UO.IgnoreOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Removes one serial from the normal ignore list.

## Exact syntax

```text
UO.IgnoreOff(ObjID:Any) -> Unit
```

## Parameters

- `id` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `ObjID` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `serialOrName` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Bridge.Unignore removes ID from State.IgnoredSerials. Other serial and named AddIgnoreList filters are not cleared; items are not removed from the world.
- Local change of search filter; packets are not sent.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Removes one serial from the normal ignore list.

Bridge.Unignore removes ID from State.IgnoredSerials. Other serial and named AddIgnoreList filters are not cleared; items are not removed from the world.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. Unignore

Bridge.Unignore removes ID from State.IgnoredSerials. Other serial and named AddIgnoreList filters are not cleared; items are not removed from the world.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Unignore`.

Local change of search filter; packets are not sent.


## Examples

### Direct call

```vb
# Direct call
#
# Removes one serial from the normal ignore list.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Removes one serial from the normal ignore list.

    # Removes one serial from the normal ignore list.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**Parameter and execution notes:**

- Removes one serial from the normal ignore list.

### Explicit option

```vb
# Explicit option
#
# Removes one serial from the normal ignore list.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Bridge.Unignore removes ID from State.IgnoredSerials. Other serial and named filters
    # AddIgnoreList are not cleared; items are not removed from the world.

    # Bridge.Unignore removes ID from State.IgnoredSerials. Other serial and named AddIgnoreList filters are not cleared; items are not removed from the world.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**Parameter and execution notes:**

- Bridge.Unignore removes ID from State.IgnoredSerials. Other serial and named AddIgnoreList filters are not cleared; items are not removed from the world.

### Complete helper function

```vb
# Complete helper function
#
# Removes one serial from the normal ignore list.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Local change of search filter; packets are not sent.

    # Local change of search filter; packets are not sent.
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists only checks for local object loading
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**Parameter and execution notes:**

- Local change of search filter; packets are not sent.

---

[ru](API-UO-IgnoreOff) · [en](API-UO-IgnoreOff-en) · [uk](API-UO-IgnoreOff-uk) · [de](API-UO-IgnoreOff-de) · [fr](API-UO-IgnoreOff-fr) · [it](API-UO-IgnoreOff-it) · [es](API-UO-IgnoreOff-es) · [zh-tw](API-UO-IgnoreOff-zh-tw) · [ja](API-UO-IgnoreOff-ja) · [ko](API-UO-IgnoreOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
