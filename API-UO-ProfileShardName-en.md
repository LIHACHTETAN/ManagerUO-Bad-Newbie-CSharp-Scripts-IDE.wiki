# UO.ProfileShardName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the shard name.

## Exact syntax

```text
UO.ProfileShardName() -> Any
```

## Parameters

No parameters.

## Returns

String — text of the bridge.ShardName field; without available data, an empty string is possible. This is not a sign of connection and not a numeric ID.

## Behavior

- ExecuteClientApiCompatibility returns bridge.ShardName without changing the profile or server selection.
- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Reads the shard name.

String — text of the bridge.ShardName field; without available data, an empty string is possible. This is not a sign of connection and not a numeric ID.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Reads the current local state. There is no package, target and automatic update; individual reads may see different states.


## Examples

### Direct call

```vb
# Direct call
#
# Reads the shard name.
#
# String — text of the bridge.ShardName field; without available data, an empty string is possible. This is not
# connection sign and not numeric ID.

Sub Main()
    # Reads the shard name.

    # Reads the shard name.
    Dim value = UO.ProfileShardName()
    UO.Print(value)
End Sub
```

**Parameter and execution notes:**

- Reads the shard name.

### Explicit option

```vb
# Explicit option
#
# Reads the shard name.
#
# String — text of the bridge.ShardName field; without available data, an empty string is possible. This is not
# connection sign and not numeric ID.

Sub Main()
    # ExecuteClientApiCompatibility returns bridge.ShardName without changing the profile selection or
    # server.

    # ExecuteClientApiCompatibility returns bridge.ShardName without changing the profile or server selection.
    Dim value = UO.ProfileShardName()
    If Len(value) > 0 Then
        UO.TextPrint(value)
    End If
End Sub
```

**Parameter and execution notes:**

- ExecuteClientApiCompatibility returns bridge.ShardName without changing the profile or server selection.

### Complete helper function

```vb
# Complete helper function
#
# Reads the shard name.
#
# String — text of the bridge.ShardName field; without available data, an empty string is possible. This is not
# connection sign and not numeric ID.

Sub Main()
    # Reads the current local state. There is no package, target and automatic update; separate
    # readings can see different states.

    # Reads the current local state. There is no package, target and automatic update; individual reads may see different states.
    Dim before = UO.ProfileShardName()
    UO.Wait(500)
    Dim after = UO.ProfileShardName()
    UO.Print(before = after)
End Sub
```

**Parameter and execution notes:**

- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

---

[ru](API-UO-ProfileShardName) · [en](API-UO-ProfileShardName-en) · [uk](API-UO-ProfileShardName-uk) · [de](API-UO-ProfileShardName-de) · [fr](API-UO-ProfileShardName-fr) · [it](API-UO-ProfileShardName-it) · [es](API-UO-ProfileShardName-es) · [zh-tw](API-UO-ProfileShardName-zh-tw) · [ja](API-UO-ProfileShardName-ja) · [ko](API-UO-ProfileShardName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
