# UO.GetUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads a saved user static record.

## Exact syntax

```text
UO.GetUserStatic(id:Any) -> String
```

## Parameters

- `id` — Integer ID, received AddUserStatic; not the graphic/type and not the serial of the world.

## Returns

String - saved serialized record; unknown ID gives an empty string.

## Behavior

- state.UserStatics.TryGetValue returns the string without parsing it. Geometric notation - "graphic|x|y|z|hue|map"; old text entries may be different text.
- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. GetUserStatic

Reads a saved user static record.

String - saved serialized record; unknown ID gives an empty string.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetUserStatic`.

Reads the current local state. There is no package, target and automatic update; individual reads may see different states.


## Examples

### Direct call

```vb
# Direct call
#
# Reads a saved user static record.
#
# String - saved serialized record; unknown ID gives an empty string.

Sub Main()
    # Reads a saved user static record.

    # Reads a saved user static record.
    UO.Print(UO.GetUserStatic(1))
End Sub
```

**Parameter and execution notes:**

- Reads a saved user static record.

### Explicit option

```vb
# Explicit option
#
# Reads a saved user static record.
#
# String - saved serialized record; unknown ID gives an empty string.

Sub Main()
    # state.UserStatics.TryGetValue returns the string without parsing it. Geometric notation -
    # "graphic|x|y|z|hue|map"; old text entries may be different text.

    # state.UserStatics.TryGetValue returns the string without parsing it. Geometric notation - "graphic|x|y|z|hue|map"; old text entries may be different text.
    If UO.UserStaticExists(1) Then
        UO.Print(UO.GetUserStatic(1))
    End If
End Sub
```

**Parameter and execution notes:**

- state.UserStatics.TryGetValue returns the string without parsing it. Geometric notation - "graphic|x|y|z|hue|map"; old text entries may be different text.

### Complete helper function

```vb
# Complete helper function
#
# Reads a saved user static record.
#
# String - saved serialized record; unknown ID gives an empty string.

Sub Main()
    # Reads the current local state. There is no package, target and automatic update; separate
    # readings can see different states.

    # Reads the current local state. There is no package, target and automatic update; individual reads may see different states.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(UO.GetUserStatic(records[0][0]))
    End If
End Sub
```

**Parameter and execution notes:**

- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

---

[ru](API-UO-GetUserStatic) · [en](API-UO-GetUserStatic-en) · [uk](API-UO-GetUserStatic-uk) · [de](API-UO-GetUserStatic-de) · [fr](API-UO-GetUserStatic-fr) · [it](API-UO-GetUserStatic-it) · [es](API-UO-GetUserStatic-es) · [zh-tw](API-UO-GetUserStatic-zh-tw) · [ja](API-UO-GetUserStatic-ja) · [ko](API-UO-GetUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
