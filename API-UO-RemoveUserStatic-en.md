# UO.RemoveUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Deletes the user static record by ID.

## Exact syntax

```text
UO.RemoveUserStatic(ID:Any) -> Any
```

## Parameters

- `ID` — Integer ID, returned AddUserStatic; not graphic/type.

## Returns

Integer Boolean: 1 - the entry was deleted, 0 - ID was missing.

## Behavior

- First state.UserStatics.Remove; only if the deletion is successful, bridge.RemoveUserStatic(id) is called. Deletion does not apply to standard static map files.
- The local custom geometry is removed from the current state. Server items and other ID do not change.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Deletes the user static record by ID.

First state.UserStatics.Remove; only if the deletion is successful, bridge.RemoveUserStatic(id) is called. Deletion does not apply to standard static map files.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. RemoveUserStatic

First state.UserStatics.Remove; only if the deletion is successful, bridge.RemoveUserStatic(id) is called. Deletion does not apply to standard static map files.

Integer Boolean: 1 - the entry was deleted, 0 - ID was missing.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `RemoveUserStatic`.

The local custom geometry is removed from the current state. Server items and other ID do not change.


## Examples

### Direct call

```vb
# Direct call
#
# Deletes the user static record by ID.
#
# Integer Boolean: 1 - the entry was deleted, 0 - ID was missing.

Sub Main()
    # Deletes the user static record by ID.

    # Deletes the user static record by ID.
    UO.Print(UO.RemoveUserStatic(1))
End Sub
```

**Parameter and execution notes:**

- Deletes the user static record by ID.

### Explicit option

```vb
# Explicit option
#
# Deletes the user static record by ID.
#
# Integer Boolean: 1 - the entry was deleted, 0 - ID was missing.

Sub Main()
    # First state.UserStatics.Remove; only when deletion is successful is called
    # bridge.RemoveUserStatic(id). Deletion does not apply to standard static map files.

    # First state.UserStatics.Remove; only if the deletion is successful, bridge.RemoveUserStatic(id) is called. Deletion does not apply to standard static map files.
    If UO.UserStaticExists(1) Then
        UO.Print(UO.RemoveUserStatic(1))
    End If
End Sub
```

**Parameter and execution notes:**

- First state.UserStatics.Remove; only if the deletion is successful, bridge.RemoveUserStatic(id) is called. Deletion does not apply to standard static map files.

### Complete helper function

```vb
# Complete helper function
#
# Deletes the user static record by ID.
#
# Integer Boolean: 1 - the entry was deleted, 0 - ID was missing.

Sub Main()
    # The local custom geometry is removed from the current state. Server items and
    # other ID do not change.

    # The local custom geometry is removed from the current state. Server items and other ID do not change.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        Dim id = records[0][0]
        UO.Print(UO.RemoveUserStatic(id))
        UO.Print(UO.UserStaticExists(id))
    End If
End Sub
```

**Parameter and execution notes:**

- The local custom geometry is removed from the current state. Server items and other ID do not change.

---

[ru](API-UO-RemoveUserStatic) · [en](API-UO-RemoveUserStatic-en) · [uk](API-UO-RemoveUserStatic-uk) · [de](API-UO-RemoveUserStatic-de) · [fr](API-UO-RemoveUserStatic-fr) · [it](API-UO-RemoveUserStatic-it) · [es](API-UO-RemoveUserStatic-es) · [zh-tw](API-UO-RemoveUserStatic-zh-tw) · [ja](API-UO-RemoveUserStatic-ja) · [ko](API-UO-RemoveUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
