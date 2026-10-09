# UO.UserStaticExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks for the presence of ID in user static records.

## Exact syntax

```text
UO.UserStaticExists(id:Any) -> Integer
```

## Parameters

- `id` — Integer ID AddUserStatic; not graphic/type and not serial.

## Returns

Integer Boolean: 1 - the key is in state.UserStatics, 0 - missing.

## Behavior

- Only ContainsKey is checked in the runtime dictionary. The visibility of an object on the map, the successful creation of a bridge object, and the server world are not checked.
- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. UserStaticExists

Checks for the presence of ID in user static records.

Integer Boolean: 1 - the key is in state.UserStatics, 0 - missing.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `UserStaticExists`.

Reads the current local state. There is no package, target and automatic update; individual reads may see different states.


## Examples

### Direct call

```vb
# Direct call
#
# Checks for the presence of ID in user static records.
#
# Integer Boolean: 1 - the key is in state.UserStatics, 0 - missing.

Sub Main()
    # Checks for the presence of ID in user static records.

    # Checks for the presence of ID in user static records.
    UO.Print(UO.UserStaticExists(1))
End Sub
```

**Parameter and execution notes:**

- Checks for the presence of ID in user static records.

### Explicit option

```vb
# Explicit option
#
# Checks for the presence of ID in user static records.
#
# Integer Boolean: 1 - the key is in state.UserStatics, 0 - missing.

Sub Main()
    # Only ContainsKey is checked in the runtime dictionary. Object visibility on the map, successful
    # bridge object creation and server world are not checked.

    # Only ContainsKey is checked in the runtime dictionary. The visibility of an object on the map, the successful creation of a bridge object, and the server world are not checked.
    If UO.UserStaticExists(1) Then
        UO.Print(UO.GetUserStatic(1))
    End If
End Sub
```

**Parameter and execution notes:**

- Only ContainsKey is checked in the runtime dictionary. The visibility of an object on the map, the successful creation of a bridge object, and the server world are not checked.

### Complete helper function

```vb
# Complete helper function
#
# Checks for the presence of ID in user static records.
#
# Integer Boolean: 1 - the key is in state.UserStatics, 0 - missing.

Sub Main()
    # Reads the current local state. There is no package, target and automatic update; separate
    # readings can see different states.

    # Reads the current local state. There is no package, target and automatic update; individual reads may see different states.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(UO.UserStaticExists(records[0][0]))
    End If
End Sub
```

**Parameter and execution notes:**

- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

---

[ru](API-UO-UserStaticExists) · [en](API-UO-UserStaticExists-en) · [uk](API-UO-UserStaticExists-uk) · [de](API-UO-UserStaticExists-de) · [fr](API-UO-UserStaticExists-fr) · [it](API-UO-UserStaticExists-it) · [es](API-UO-UserStaticExists-es) · [zh-tw](API-UO-UserStaticExists-zh-tw) · [ja](API-UO-UserStaticExists-ja) · [ko](API-UO-UserStaticExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
