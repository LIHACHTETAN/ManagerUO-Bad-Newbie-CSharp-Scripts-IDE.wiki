# UO.GetWeaponAbilities

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in original order.

## Exact syntax

```text
UO.GetWeaponAbilities() -> Any
```

## Parameters

No parameters.

## Returns

Array positive Integer ID abilities of the current weapon. The high flag 0x80 is removed; zero values ​​are excluded. Without Player - an empty array.

## Behavior

- Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in original order. Returns the available ID, not the fact of the active mode and not the names.
- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. GetWeaponAbilities

Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in original order.

Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in original order. Returns the available ID, not the fact of the active mode and not the names.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetWeaponAbilities`.

#### 2. GetWeaponAbilities

Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in original order. Returns the available ID, not the fact of the active mode and not the names.

Array positive Integer ID abilities of the current weapon. The high flag 0x80 is removed; zero values ​​are excluded. Without Player - an empty array.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetWeaponAbilities`.

Reads the current local state. There is no package, target and automatic update; individual reads may see different states.


## Examples

### Direct call

```vb
# Direct call
#
# Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in
# original order.
#
# Array positive Integer ID abilities of the current weapon. The high flag 0x80 is removed; zero
# values excluded. Without Player - an empty array.

Sub Main()
    # Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in
    # original order.

    # Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in original order.
    Dim abilities = UO.GetWeaponAbilities()
    UO.Print(UO.GetArrayLength(abilities))
End Sub
```

**Parameter and execution notes:**

- Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in original order.

### Explicit option

```vb
# Explicit option
#
# Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in
# original order.
#
# Array positive Integer ID abilities of the current weapon. The high flag 0x80 is removed; zero
# values excluded. Without Player - an empty array.

Sub Main()
    # Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in
    # original order. Returns the available ID, not the fact of the active mode and not the names.

    # Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in original order. Returns the available ID, not the fact of the active mode and not the names.
    Dim abilities = UO.GetWeaponAbilities()
    If UO.GetArrayLength(abilities) > 0 Then
        UO.Print(UO.GetAbilityName(abilities[0]))
    End If
End Sub
```

**Parameter and execution notes:**

- Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in original order. Returns the available ID, not the fact of the active mode and not the names.

### Complete helper function

```vb
# Complete helper function
#
# Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in
# original order.
#
# Array positive Integer ID abilities of the current weapon. The high flag 0x80 is removed; zero
# values excluded. Without Player - an empty array.

Sub Main()
    # Reads the current local state. There is no package, target and automatic update; separate
    # readings can see different states.

    # Reads the current local state. There is no package, target and automatic update; individual reads may see different states.
    Dim before = UO.GetWeaponAbilities()
    UO.Wait(500)
    Dim after = UO.GetWeaponAbilities()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Parameter and execution notes:**

- Reads the current local state. There is no package, target and automatic update; individual reads may see different states.

---

[ru](API-UO-GetWeaponAbilities) · [en](API-UO-GetWeaponAbilities-en) · [uk](API-UO-GetWeaponAbilities-uk) · [de](API-UO-GetWeaponAbilities-de) · [fr](API-UO-GetWeaponAbilities-fr) · [it](API-UO-GetWeaponAbilities-it) · [es](API-UO-GetWeaponAbilities-es) · [zh-tw](API-UO-GetWeaponAbilities-zh-tw) · [ja](API-UO-GetWeaponAbilities-ja) · [ko](API-UO-GetWeaponAbilities-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
