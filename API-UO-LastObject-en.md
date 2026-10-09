# UO.LastObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads serial of the last used object.

## Exact syntax

```text
UO.LastObject() -> Any
```

## Parameters

No parameters.

## Returns

Integer — saved serial; 0 means serial is not installed. This is not Boolean and not graphic/type; a non-zero ID may no longer exist in the world.

## Behavior

- Field source: _world.LastObject. The command does not select, use, or attack the object.
- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Reads serial of the last used object.

Field source: _world.LastObject. The command does not select, use, or attack the object.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetLastObject

Field source: _world.LastObject. The command does not select, use, or attack the object.

Integer — saved serial; 0 means serial is not installed. This is not Boolean and not graphic/type; a non-zero ID may no longer exist in the world.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetLastObject`.

Reads the current local state. There is no package, target and automatic update; individual reads may see different states.


## Examples

### Direct call

```vb
# Direct call
#
# Reads serial of the last used object.
#
# Integer — saved serial; 0 means serial is not installed. This is not Boolean and not
# graphic/type; a non-zero ID may no longer exist in the world.

Sub Main()
    # Reads serial of the last used object.

    # Reads serial of the last used object.
    Dim id = UO.LastObject()
    UO.Print(Hex(id))
End Sub
```

**Parameter and execution notes:**

- Reads serial of the last used object.

### Explicit option

```vb
# Explicit option
#
# Reads serial of the last used object.
#
# Integer — saved serial; 0 means serial is not installed. This is not Boolean and not
# graphic/type; a non-zero ID may no longer exist in the world.

Sub Main()
    # Field source: _world.LastObject. The command does not select, use, or attack the object.

    # Field source: _world.LastObject. The command does not select, use, or attack the object.
    Dim id = UO.LastObject()
    If id <> 0 And UO.Exists(id) Then
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Parameter and execution notes:**

- Field source: _world.LastObject. The command does not select, use, or attack the object.

### Complete helper function

```vb
# Complete helper function
#
# Reads serial of the last used object.
#
# Integer — saved serial; 0 means serial is not installed. This is not Boolean and not
# graphic/type; a non-zero ID may no longer exist in the world.

Sub Main()
    # Reads the current local state. There is no package, target and automatic update; separate
    # readings can see different states.

    # Reads the current local state. There is no package, target and automatic update; individual reads may see different states.
    Dim before = UO.LastObject()
    UO.Wait(500)
    Dim after = UO.LastObject()
    UO.Print(before = after)
End Sub
```

**Parameter and execution notes:**

- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

---

[ru](API-UO-LastObject) · [en](API-UO-LastObject-en) · [uk](API-UO-LastObject-uk) · [de](API-UO-LastObject-de) · [fr](API-UO-LastObject-fr) · [it](API-UO-LastObject-it) · [es](API-UO-LastObject-es) · [zh-tw](API-UO-LastObject-zh-tw) · [ja](API-UO-LastObject-ja) · [ko](API-UO-LastObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
