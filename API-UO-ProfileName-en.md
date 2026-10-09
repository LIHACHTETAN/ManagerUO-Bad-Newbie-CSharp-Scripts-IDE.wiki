# UO.ProfileName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the name of the current profile.

## Exact syntax

```text
UO.ProfileName() -> Any
```

## Parameters

No parameters.

## Returns

String — text of the bridge.ProfileName field; without available data, an empty string is possible. This is not a sign of connection and not a numeric ID.

## Behavior

- ExecuteClientApiCompatibility returns bridge.ProfileName without changing the profile or server selection.
- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Reads the name of the current profile.

String — text of the bridge.ProfileName field; without available data, an empty string is possible. This is not a sign of connection and not a numeric ID.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Reads the current local state. There is no package, target and automatic update; individual reads may see different states.


## Examples

### Direct call

```vb
# Direct call
#
# Reads the name of the current profile.
#
# String — text of the bridge.ProfileName field; without available data, an empty string is possible. This is not
# connection sign and not numeric ID.

Sub Main()
    # Reads the name of the current profile.

    # Reads the name of the current profile.
    Dim value = UO.ProfileName()
    UO.Print(value)
End Sub
```

**Parameter and execution notes:**

- Reads the name of the current profile.

### Explicit option

```vb
# Explicit option
#
# Reads the name of the current profile.
#
# String — text of the bridge.ProfileName field; without available data, an empty string is possible. This is not
# connection sign and not numeric ID.

Sub Main()
    # ExecuteClientApiCompatibility returns bridge.ProfileName without changing the profile selection or
    # server.

    # ExecuteClientApiCompatibility returns bridge.ProfileName without changing the profile or server selection.
    Dim value = UO.ProfileName()
    If Len(value) > 0 Then
        UO.TextPrint(value)
    End If
End Sub
```

**Parameter and execution notes:**

- ExecuteClientApiCompatibility returns bridge.ProfileName without changing the profile or server selection.

### Complete helper function

```vb
# Complete helper function
#
# Reads the name of the current profile.
#
# String — text of the bridge.ProfileName field; without available data, an empty string is possible. This is not
# connection sign and not numeric ID.

Sub Main()
    # Reads the current local state. There is no package, target and automatic update; separate
    # readings can see different states.

    # Reads the current local state. There is no package, target and automatic update; individual reads may see different states.
    Dim before = UO.ProfileName()
    UO.Wait(500)
    Dim after = UO.ProfileName()
    UO.Print(before = after)
End Sub
```

**Parameter and execution notes:**

- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

---

[ru](API-UO-ProfileName) · [en](API-UO-ProfileName-en) · [uk](API-UO-ProfileName-uk) · [de](API-UO-ProfileName-de) · [fr](API-UO-ProfileName-fr) · [it](API-UO-ProfileName-it) · [es](API-UO-ProfileName-es) · [zh-tw](API-UO-ProfileName-zh-tw) · [ja](API-UO-ProfileName-ja) · [ko](API-UO-ProfileName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
