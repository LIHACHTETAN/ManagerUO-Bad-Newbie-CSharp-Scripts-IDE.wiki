# UO.GetUserStatics

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads state.UserStatics.

## Exact syntax

```text
UO.GetUserStatics() -> Any
```

## Parameters

No parameters.

## Returns

Array rows [id, serializedText], sorted by id. Each id - Integer, serializedText - String; an empty dictionary gives an empty array.

## Behavior

- Reads state.UserStatics. The geometric notation is stored as "graphic|x|y|z|hue|map"; older AddUserStatic text entries may have a different format. These are local user entries, not all static maps.
- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. GetUserStatics

Reads state.UserStatics.

Array rows [id, serializedText], sorted by id. Each id - Integer, serializedText - String; an empty dictionary gives an empty array.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetUserStatics`.

Reads the current local state. There is no package, target and automatic update; individual reads may see different states.


## Examples

### Direct call

```vb
# Direct call
#
# Reads state.UserStatics.
#
# Array rows [id, serializedText], sorted by id. Each id - Integer, serializedText -
# String; an empty dictionary gives an empty array.

Sub Main()
    # Reads state.UserStatics.

    # Reads state.UserStatics.
    Dim records = UO.GetUserStatics()
    UO.Print(UO.GetArrayLength(records))
End Sub
```

**Parameter and execution notes:**

- Reads state.UserStatics.

### Explicit option

```vb
# Explicit option
#
# Reads state.UserStatics.
#
# Array rows [id, serializedText], sorted by id. Each id - Integer, serializedText -
# String; an empty dictionary gives an empty array.

Sub Main()
    # Reads state.UserStatics. The geometric notation is stored as "graphic|x|y|z|hue|map"; old
    # AddUserStatic text entries may have a different format. These are local user
    # records, not all static maps.

    # Reads state.UserStatics. The geometric notation is stored as "graphic|x|y|z|hue|map"; older AddUserStatic text entries may have a different format. These are local user entries, not all static maps.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(records[0][0])
        UO.Print(records[0][1])
    End If
End Sub
```

**Parameter and execution notes:**

- Reads state.UserStatics. The geometric notation is stored as "graphic|x|y|z|hue|map"; older AddUserStatic text entries may have a different format. These are local user entries, not all static maps.

### Complete helper function

```vb
# Complete helper function
#
# Reads state.UserStatics.
#
# Array rows [id, serializedText], sorted by id. Each id - Integer, serializedText -
# String; an empty dictionary gives an empty array.

Sub Main()
    # Reads the current local state. There is no package, target and automatic update; separate
    # readings can see different states.

    # Reads the current local state. There is no package, target and automatic update; individual reads may see different states.
    Dim before = UO.GetUserStatics()
    UO.Wait(500)
    Dim after = UO.GetUserStatics()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Parameter and execution notes:**

- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

---

[ru](API-UO-GetUserStatics) · [en](API-UO-GetUserStatics-en) · [uk](API-UO-GetUserStatics-uk) · [de](API-UO-GetUserStatics-de) · [fr](API-UO-GetUserStatics-fr) · [it](API-UO-GetUserStatics-it) · [es](API-UO-GetUserStatics-es) · [zh-tw](API-UO-GetUserStatics-zh-tw) · [ja](API-UO-GetUserStatics-ja) · [ko](API-UO-GetUserStatics-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
