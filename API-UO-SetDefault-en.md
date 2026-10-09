# UO.SetDefault

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Saves the named alias serial in the state runtime.

## Exact syntax

```text
UO.SetDefault(name:Any, object:Any) -> Unit
```

## Parameters

- `name` — The name alias as text, case is processed by the Objects dictionary.
- `object` — Serial/alias via Arg/GetObject. Name and serial go in that order.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ExecuteLegacyManualAlias calls state.Objects.Set(Text(0),Arg(1)). There is no interactive choice; the existence of serial is not verified.
- This is recording the object name, not resetting the profile or changing all settings on defaults. On subsequent calls, alias is re-enabled.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Saves the named alias serial in the state runtime.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

This is recording the object name, not resetting the profile or changing all settings on defaults. On subsequent calls, alias is re-enabled.


## Examples

### Direct call

```vb
# Direct call
#
# Saves the named alias serial in the state runtime.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Saves the named alias serial in the state runtime.

    # Saves the named alias serial in the state runtime.
    UO.SetDefault("manualObject", UO.Self())
End Sub
```

**Parameter and execution notes:**

- Saves the named alias serial in the state runtime.

### Explicit option

```vb
# Explicit option
#
# Saves the named alias serial in the state runtime.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # ExecuteLegacyManualAlias calls state.Objects.Set(Text(0),Arg(1)). Interactive selection
    # no; the existence of serial is not checked.

    # ExecuteLegacyManualAlias calls state.Objects.Set(Text(0),Arg(1)). There is no interactive choice; the existence of serial is not verified.
    UO.SetDefault("manualBag", UO.Backpack())
    UO.Print(UO.GetSerial("manualBag"))
End Sub
```

**Parameter and execution notes:**

- ExecuteLegacyManualAlias calls state.Objects.Set(Text(0),Arg(1)). There is no interactive choice; the existence of serial is not verified.

### Complete helper function

```vb
# Complete helper function
#
# Saves the named alias serial in the state runtime.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # This is recording the object name, not resetting the profile or changing all settings on defaults. When
    # subsequent calls to alias are enabled again.

    # This is recording the object name, not resetting the profile or changing all settings on defaults. On subsequent calls, alias is re-enabled.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.SetDefault("manualTarget", id)
        UO.Print(UO.GetName("manualTarget"))
    End If
End Sub
```

**Parameter and execution notes:**

- This is recording the object name, not resetting the profile or changing all settings on defaults. On subsequent calls, alias is re-enabled.

---

[ru](API-UO-SetDefault) · [en](API-UO-SetDefault-en) · [uk](API-UO-SetDefault-uk) · [de](API-UO-SetDefault-de) · [fr](API-UO-SetDefault-fr) · [it](API-UO-SetDefault-it) · [es](API-UO-SetDefault-es) · [zh-tw](API-UO-SetDefault-zh-tw) · [ja](API-UO-SetDefault-ja) · [ko](API-UO-SetDefault-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
