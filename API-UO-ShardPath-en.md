# UO.ShardPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the path of the current profile.

## Exact syntax

```text
UO.ShardPath() -> Any
```

## Parameters

No parameters.

## Returns

String — text of the bridge.CurrentProfilePath field; without available data, an empty string is possible. This is not a sign of connection and not a numeric ID.

## Behavior

- ExecuteClientApiCompatibility returns bridge.CurrentProfilePath without changing the profile or server selection.
- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Reads the path of the current profile.

String — text of the bridge.CurrentProfilePath field; without available data, an empty string is possible. This is not a sign of connection and not a numeric ID.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Reads the current local state. There is no package, target and automatic update; individual reads may see different states.


## Examples

### Direct call

```vb
# Direct call
#
# Reads the path of the current profile.
#
# String — text of the bridge.CurrentProfilePath field; without available data, an empty string is possible.
# This is not a sign of connection and not a numeric ID.

Sub Main()
    # Reads the path of the current profile.

    # Reads the path of the current profile.
    Dim value = UO.ShardPath()
    UO.Print(value)
End Sub
```

**Parameter and execution notes:**

- Reads the path of the current profile.

### Explicit option

```vb
# Explicit option
#
# Reads the path of the current profile.
#
# String — text of the bridge.CurrentProfilePath field; without available data, an empty string is possible.
# This is not a sign of connection and not a numeric ID.

Sub Main()
    # ExecuteClientApiCompatibility returns bridge.CurrentProfilePath without changing the selection
    # profile or server.

    # ExecuteClientApiCompatibility returns bridge.CurrentProfilePath without changing the profile or server selection.
    Dim value = UO.ShardPath()
    If Len(value) > 0 Then
        UO.TextPrint(value)
    End If
End Sub
```

**Parameter and execution notes:**

- ExecuteClientApiCompatibility returns bridge.CurrentProfilePath without changing the profile or server selection.

### Complete helper function

```vb
# Complete helper function
#
# Reads the path of the current profile.
#
# String — text of the bridge.CurrentProfilePath field; without available data, an empty string is possible.
# This is not a sign of connection and not a numeric ID.

Sub Main()
    # Reads the current local state. There is no package, target and automatic update; separate
    # readings can see different states.

    # Reads the current local state. There is no package, target and automatic update; individual reads may see different states.
    Dim before = UO.ShardPath()
    UO.Wait(500)
    Dim after = UO.ShardPath()
    UO.Print(before = after)
End Sub
```

**Parameter and execution notes:**

- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

---

[ru](API-UO-ShardPath) · [en](API-UO-ShardPath-en) · [uk](API-UO-ShardPath-uk) · [de](API-UO-ShardPath-de) · [fr](API-UO-ShardPath-fr) · [it](API-UO-ShardPath-it) · [es](API-UO-ShardPath-es) · [zh-tw](API-UO-ShardPath-zh-tw) · [ja](API-UO-ShardPath-ja) · [ko](API-UO-ShardPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
