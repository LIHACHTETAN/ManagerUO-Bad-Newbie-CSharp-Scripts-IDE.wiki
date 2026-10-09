# UO.Morph

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Locally changes graphic of the current character.

## Exact syntax

```text
UO.Morph(type:Integer) -> Unit
UO.Morph(type:String) -> Unit
```

## Parameters

- `type` — Integer body graphic or the string type resolved by ResolveType. 0 restores graphic saved during the first Morph; a non-zero number is reduced to ushort.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Bridge.Morph without Player does not change anything. The first call stores _originalGraphic, then assigns Player.Graphic. Runtime updates ticksAnim=Timer even if Player is missing.
- This is a local appearance, not a server transformation or a change in race/available skills. Values ​​outside ushort are not checked by this bridge function and are cast to 16 bits.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. Morph

Locally changes graphic of the current character.

Bridge.Morph without Player does not change anything. The first call stores _originalGraphic, then assigns Player.Graphic. Runtime updates ticksAnim=Timer even if Player is missing.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Morph`.

#### 2. Morph

Bridge.Morph without Player does not change anything. The first call stores _originalGraphic, then assigns Player.Graphic. Runtime updates ticksAnim=Timer even if Player is missing.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Morph`.

This is a local appearance, not a server transformation or a change in race/available skills. Values ​​outside ushort are not checked by this bridge function and are cast to 16 bits.


## Examples

### Direct call

```vb
# Direct call
#
# Locally changes graphic of the current character.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Locally changes graphic of the current character.

    # Locally changes graphic of the current character.
    UO.Morph("0x0190")
End Sub
```

**Parameter and execution notes:**

- Locally changes graphic of the current character.

### Explicit option

```vb
# Explicit option
#
# Locally changes graphic of the current character.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Bridge.Morph without Player does not change anything. When called for the first time, it saves _originalGraphic, then
    # assigns Player.Graphic. Runtime updates ticksAnim=Timer even if Player is missing.

    # Bridge.Morph without Player does not change anything. The first call stores _originalGraphic, then assigns Player.Graphic. Runtime updates ticksAnim=Timer even if Player is missing.
    UO.Morph(0)
End Sub
```

**Parameter and execution notes:**

- Bridge.Morph without Player does not change anything. The first call stores _originalGraphic, then assigns Player.Graphic. Runtime updates ticksAnim=Timer even if Player is missing.

### Complete helper function

```vb
# Complete helper function
#
# Locally changes graphic of the current character.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # This is a local appearance, not a server transformation or a change in race/available skills.
    # Values outside ushort are not checked by this bridge function and are cast to 16 bits.

    # This is a local appearance, not a server transformation or a change in race/available skills. Values ​​outside ushort are not checked by this bridge function and are cast to 16 bits.
    UO.Morph("0x0190")
    UO.Wait(500)
    UO.Morph(0)
End Sub
```

**Parameter and execution notes:**

- This is a local appearance, not a server transformation or a change in race/available skills. Values ​​outside ushort are not checked by this bridge function and are cast to 16 bits.

---

[ru](API-UO-Morph) · [en](API-UO-Morph-en) · [uk](API-UO-Morph-uk) · [de](API-UO-Morph-de) · [fr](API-UO-Morph-fr) · [it](API-UO-Morph-it) · [es](API-UO-Morph-es) · [zh-tw](API-UO-Morph-zh-tw) · [ja](API-UO-Morph-ja) · [ko](API-UO-Morph-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
