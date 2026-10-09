# UO.WarTargetID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads serial of the last attack target.

## Exact syntax

```text
UO.WarTargetID() -> Any
```

## Parameters

No parameters.

## Returns

Integer — saved serial; 0 means serial is not installed. This is not Boolean and not graphic/type; a non-zero ID may no longer exist in the world.

## Behavior

- Field source: bridge.LastAttack. The command does not select, use, or attack the object.
- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Reads serial of the last attack target.

Integer — saved serial; 0 means serial is not installed. This is not Boolean and not graphic/type; a non-zero ID may no longer exist in the world.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Reads the current local state. There is no package, target and automatic update; individual reads may see different states.


## Examples

### Direct call

```vb
# Direct call
#
# Reads serial of the last attack target.
#
# Integer — saved serial; 0 means serial is not installed. This is not Boolean and not
# graphic/type; a non-zero ID may no longer exist in the world.

Sub Main()
    # Reads serial of the last attack target.

    # Reads serial of the last attack target.
    Dim id = UO.WarTargetID()
    UO.Print(Hex(id))
End Sub
```

**Parameter and execution notes:**

- Reads serial of the last attack target.

### Explicit option

```vb
# Explicit option
#
# Reads serial of the last attack target.
#
# Integer — saved serial; 0 means serial is not installed. This is not Boolean and not
# graphic/type; a non-zero ID may no longer exist in the world.

Sub Main()
    # Field source: bridge.LastAttack. The command does not select, use, or attack the object.

    # Field source: bridge.LastAttack. The command does not select, use, or attack the object.
    Dim id = UO.WarTargetID()
    If id <> 0 And UO.Exists(id) Then
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Parameter and execution notes:**

- Field source: bridge.LastAttack. The command does not select, use, or attack the object.

### Complete helper function

```vb
# Complete helper function
#
# Reads serial of the last attack target.
#
# Integer — saved serial; 0 means serial is not installed. This is not Boolean and not
# graphic/type; a non-zero ID may no longer exist in the world.

Sub Main()
    # Reads the current local state. There is no package, target and automatic update; separate
    # readings can see different states.

    # Reads the current local state. There is no package, target and automatic update; individual reads may see different states.
    Dim before = UO.WarTargetID()
    UO.Wait(500)
    Dim after = UO.WarTargetID()
    UO.Print(before = after)
End Sub
```

**Parameter and execution notes:**

- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

---

[ru](API-UO-WarTargetID) · [en](API-UO-WarTargetID-en) · [uk](API-UO-WarTargetID-uk) · [de](API-UO-WarTargetID-de) · [fr](API-UO-WarTargetID-fr) · [it](API-UO-WarTargetID-it) · [es](API-UO-WarTargetID-es) · [zh-tw](API-UO-WarTargetID-zh-tw) · [ja](API-UO-WarTargetID-ja) · [ko](API-UO-WarTargetID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
