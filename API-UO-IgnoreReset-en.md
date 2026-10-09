# UO.IgnoreReset

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Clears the normal list of ignored serial.

## Exact syntax

```text
UO.IgnoreReset() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Bridge.IgnoreReset calls State.IgnoredSerials.Clear. Removes all serial from this filter, including those added by another search in the general bridge session.
- Does not clear named AddIgnoreLists, delete objects, or reset FindType results.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. IgnoreReset

Clears the normal list of ignored serial.

Bridge.IgnoreReset calls State.IgnoredSerials.Clear. Removes all serial from this filter, including those added by another search in the general bridge session.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `IgnoreReset`.

#### 2. IgnoreReset

Bridge.IgnoreReset calls State.IgnoredSerials.Clear. Removes all serial from this filter, including those added by another search in the general bridge session.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `IgnoreReset`.

Does not clear named AddIgnoreLists, delete objects, or reset FindType results.


## Examples

### Direct call

```vb
# Direct call
#
# Clears the normal list of ignored serial.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Clears the normal list of ignored serial.

    # Clears the normal list of ignored serial.
    UO.IgnoreReset()
End Sub
```

**Parameter and execution notes:**

- Clears the normal list of ignored serial.

### Explicit option

```vb
# Explicit option
#
# Clears the normal list of ignored serial.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Bridge.IgnoreReset calls State.IgnoredSerials.Clear. Removes all serial from this filter,
    # including those added by another search in the general bridge session.

    # Bridge.IgnoreReset calls State.IgnoredSerials.Clear. Removes all serial from this filter, including those added by another search in the general bridge session.
    UO.Print(UO.GetIgnoreList())
    UO.IgnoreReset()
End Sub
```

**Parameter and execution notes:**

- Bridge.IgnoreReset calls State.IgnoredSerials.Clear. Removes all serial from this filter, including those added by another search in the general bridge session.

### Complete helper function

```vb
# Complete helper function
#
# Clears the normal list of ignored serial.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Does not clear named AddIgnoreLists, delete objects, or reset FindType results.

    # Does not clear named AddIgnoreLists, delete objects, or reset FindType results.
    UO.Ignore("lasttarget")
    UO.IgnoreReset()
    UO.Print(UO.GetIgnoreList())
End Sub
```

**Parameter and execution notes:**

- Does not clear named AddIgnoreLists, delete objects, or reset FindType results.

---

[ru](API-UO-IgnoreReset) · [en](API-UO-IgnoreReset-en) · [uk](API-UO-IgnoreReset-uk) · [de](API-UO-IgnoreReset-de) · [fr](API-UO-IgnoreReset-fr) · [it](API-UO-IgnoreReset-it) · [es](API-UO-IgnoreReset-es) · [zh-tw](API-UO-IgnoreReset-zh-tw) · [ja](API-UO-IgnoreReset-ja) · [ko](API-UO-IgnoreReset-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
