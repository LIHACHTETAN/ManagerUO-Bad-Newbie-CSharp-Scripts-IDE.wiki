# UO.Ignore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Adds or removes serial to the normal search ignore list.

## Exact syntax

```text
UO.Ignore(ObjID:Any) -> Unit
UO.Ignore(id:Any, stateValue:Any) -> Unit
UO.Ignore(id:Integer) -> Unit
UO.Ignore(id:String) -> Unit
```

## Parameters

- `id` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `ObjID` — Serial/ID object: Integer, numeric/hex string or established alias, for example "lasttarget". This is not graphic/type. Check the loaded object before taking action.
- `stateValue` — Optional mode. The number 0 turns off, non-zero turns on. The lines "off", "false" (case insensitive) and exactly "0" are turned off; any other line includes. Without a mode argument - add.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Ignore(id) calls bridge.Ignore(serial), which adds serial to State.IgnoredSerials. Ignore(id,stateValue) selects Ignore or Unignore. Any non-empty string cannot be considered true: the listed escape words are processed separately.
- This is a search filter, not hiding or deleting an object. Named filters of types AddIgnoreList are stored separately.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. Ignore

Adds or removes serial to the normal search ignore list.

Ignore(id) calls bridge.Ignore(serial), which adds serial to State.IgnoredSerials. Ignore(id,stateValue) selects Ignore or Unignore. Any non-empty string cannot be considered true: the listed escape words are processed separately.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Ignore`.

#### 2. Ignore

Ignore(id) calls bridge.Ignore(serial), which adds serial to State.IgnoredSerials. Ignore(id,stateValue) selects Ignore or Unignore. Any non-empty string cannot be considered true: the listed escape words are processed separately.

This is a search filter, not hiding or deleting an object. Named filters of types AddIgnoreList are stored separately.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Ignore`.

#### 3. Unignore

This is a search filter, not hiding or deleting an object. Named filters of types AddIgnoreList are stored separately.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Unignore`.

This is a search filter, not hiding or deleting an object. Named filters of types AddIgnoreList are stored separately.


## Examples

### Direct call

```vb
# Direct call
#
# Adds or removes serial to the normal search ignore list.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Adds or removes serial to the normal search ignore list.

    # Adds or removes serial to the normal search ignore list.
    UO.Ignore("lasttarget")
End Sub
```

**Parameter and execution notes:**

- Adds or removes serial to the normal search ignore list.

### Explicit option

```vb
# Explicit option
#
# Adds or removes serial to the normal search ignore list.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Ignore(id) calls bridge.Ignore(serial), which adds serial to State.IgnoredSerials.
    # Ignore(id,stateValue) selects Ignore or Unignore. Cannot count any non-empty string
    # true: the listed switch words are processed separately.

    # Ignore(id) calls bridge.Ignore(serial), which adds serial to State.IgnoredSerials. Ignore(id,stateValue) selects Ignore or Unignore. Any non-empty string cannot be considered true: the listed escape words are processed separately.
    UO.Ignore("lasttarget", "off")
End Sub
```

**Parameter and execution notes:**

- Ignore(id) calls bridge.Ignore(serial), which adds serial to State.IgnoredSerials. Ignore(id,stateValue) selects Ignore or Unignore. Any non-empty string cannot be considered true: the listed escape words are processed separately.

### Complete helper function

```vb
# Complete helper function
#
# Adds or removes serial to the normal search ignore list.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # This is a search filter, not hiding or deleting an object. Named filters of types AddIgnoreList
    # are stored separately.

    # This is a search filter, not hiding or deleting an object. Named filters of types AddIgnoreList are stored separately.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Ignore(id, 1)
        UO.Print(UO.GetIgnoreList())
        UO.Ignore(id, 0)
    End If
End Sub
```

**Parameter and execution notes:**

- This is a search filter, not hiding or deleting an object. Named filters of types AddIgnoreList are stored separately.

---

[ru](API-UO-Ignore) · [en](API-UO-Ignore-en) · [uk](API-UO-Ignore-uk) · [de](API-UO-Ignore-de) · [fr](API-UO-Ignore-fr) · [it](API-UO-Ignore-it) · [es](API-UO-Ignore-es) · [zh-tw](API-UO-Ignore-zh-tw) · [ja](API-UO-Ignore-ja) · [ko](API-UO-Ignore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
