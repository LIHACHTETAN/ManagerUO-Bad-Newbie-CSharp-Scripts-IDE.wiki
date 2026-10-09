# UO.Set

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Changes one of three legacy settings.

## Exact syntax

```text
UO.Set(name:String, value:Integer) -> Unit
UO.Set(name:String, valueStr:String) -> Unit
```

## Parameters

- `name` — Case insensitive string: "finddistance", "grabdelay" or "equipfordress". The unknown name is silently ignored.
- `value` — Integer or decimal/0x-text. For the string form TryStr2Int; invalid text becomes 0, not an error.
- `valueStr` — Integer or decimal/0x-text. For the string form TryStr2Int; invalid text becomes 0, not an error.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- finddistance calls bridge.SetFindDistance, grabdelay calls bridge.SetGrabDelay, equipfordress assigns state.UseEquipForDress. These are three separate settings; There are no universal setter arbitrary properties.
- The string value is first converted from TryStr2Int to fallback=0. Therefore, a typo may write 0 to the recognized setting. Set himself does not look for objects and does not change clothes.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. Set

Changes one of three legacy settings.

finddistance calls bridge.SetFindDistance, grabdelay calls bridge.SetGrabDelay, equipfordress assigns state.UseEquipForDress. These are three separate settings; There are no universal setter arbitrary properties.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Set`.

#### 2. SetFindDistance

finddistance calls bridge.SetFindDistance, grabdelay calls bridge.SetGrabDelay, equipfordress assigns state.UseEquipForDress. These are three separate settings; There are no universal setter arbitrary properties.

The string value is first converted from TryStr2Int to fallback=0. Therefore, a typo may write 0 to the recognized setting. Set himself does not look for objects and does not change clothes.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SetFindDistance`.

#### 3. SetGrabDelay

The string value is first converted from TryStr2Int to fallback=0. Therefore, a typo may write 0 to the recognized setting. Set himself does not look for objects and does not change clothes.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SetGrabDelay`.

The string value is first converted from TryStr2Int to fallback=0. Therefore, a typo may write 0 to the recognized setting. Set himself does not look for objects and does not change clothes.


## Examples

### Direct call

```vb
# Direct call
#
# Changes one of three legacy settings.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Changes one of three legacy settings.

    # Changes one of three legacy settings.
    UO.Set("finddistance", 10)
End Sub
```

**Parameter and execution notes:**

- Changes one of three legacy settings.

### Explicit option

```vb
# Explicit option
#
# Changes one of three legacy settings.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # finddistance calls bridge.SetFindDistance, grabdelay - bridge.SetGrabDelay, equipfordress
    # assigns state.UseEquipForDress. These are three separate settings; universal setter
    # there are no arbitrary properties.

    # finddistance calls bridge.SetFindDistance, grabdelay calls bridge.SetGrabDelay, equipfordress assigns state.UseEquipForDress. These are three separate settings; There are no universal setter arbitrary properties.
    UO.Set("grabdelay", "250")
End Sub
```

**Parameter and execution notes:**

- finddistance calls bridge.SetFindDistance, grabdelay calls bridge.SetGrabDelay, equipfordress assigns state.UseEquipForDress. These are three separate settings; There are no universal setter arbitrary properties.

### Complete helper function

```vb
# Complete helper function
#
# Changes one of three legacy settings.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # The string value is first converted from TryStr2Int to fallback=0. Therefore a typo may
    # write 0 to the recognized setting. Set himself does not look for objects and does not change clothes.

    # The string value is first converted from TryStr2Int to fallback=0. Therefore, a typo may write 0 to the recognized setting. Set himself does not look for objects and does not change clothes.
    UO.Set("equipfordress", 1)
    UO.Print(UO.FindDistance())
End Sub
```

**Parameter and execution notes:**

- The string value is first converted from TryStr2Int to fallback=0. Therefore, a typo may write 0 to the recognized setting. Set himself does not look for objects and does not change clothes.

---

[ru](API-UO-Set) · [en](API-UO-Set-en) · [uk](API-UO-Set-uk) · [de](API-UO-Set-de) · [fr](API-UO-Set-fr) · [it](API-UO-Set-it) · [es](API-UO-Set-es) · [zh-tw](API-UO-Set-zh-tw) · [ja](API-UO-Set-ja) · [ko](API-UO-Set-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
