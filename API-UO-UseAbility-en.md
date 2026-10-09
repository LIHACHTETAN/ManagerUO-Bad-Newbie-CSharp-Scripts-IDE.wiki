# UO.UseAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests the ability available to the current weapon.

## Exact syntax

```text
UO.UseAbility(abilityId:Integer) -> Integer
UO.UseAbility(abilityName:String) -> Integer
```

## Parameters

- `abilityName` — The ability name is either Integer ID 1..AbilityData.Abilities.Length. Names are normalized: only letters/numbers are stored and compared in upper case. The numeric text means ID.
- `abilityId` — The ability name is either Integer ID 1..AbilityData.Abilities.Length. Names are normalized: only letters/numbers are stored and compared in upper case. The numeric text means ID.

## Returns

Integer Boolean: 1 - ID matches the main/secondary ability of the current Player and the corresponding GameActions is summoned; 0 - no Player, unknown ID/name or the ability does not belong to the current weapon.

## Behavior

- The string form uses ResolveAbility; numeric immediately bridge.UseAbility. Bridge masks 0x80 from two current abilities and matches ID, then summons UsePrimaryAbility or UseSecondaryAbility.
- This is an acceptance of a local request, not confirmation of a hit, mana expenditure, or activation by the server. Available ID read GetWeaponAbilities, active name is GetActiveAbility.
- GameActions toggles the selected ability bit 0x80. If already selected, it sends ability ID 0 and clears that selection; otherwise it clears both selection bits, sends the chosen ability ID, then selects it locally. Repeating a call can therefore disable the ability. This local change is not a successful attack or server acknowledgement.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. UseAbility

Requests the ability available to the current weapon.

The string form uses ResolveAbility; numeric immediately bridge.UseAbility. Bridge masks 0x80 from two current abilities and matches ID, then summons UsePrimaryAbility or UseSecondaryAbility.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `UseAbility`.

#### 2. ResolveClassicUOAbilityId

The string form uses ResolveAbility; numeric immediately bridge.UseAbility. Bridge masks 0x80 from two current abilities and matches ID, then summons UsePrimaryAbility or UseSecondaryAbility.

This is an acceptance of a local request, not confirmation of a hit, mana expenditure, or activation by the server. Available ID read GetWeaponAbilities, active name is GetActiveAbility.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ResolveClassicUOAbilityId`.

#### 3. UseAbility

This is an acceptance of a local request, not confirmation of a hit, mana expenditure, or activation by the server. Available ID read GetWeaponAbilities, active name is GetActiveAbility.

Integer Boolean: 1 - ID matches the main/secondary ability of the current Player and the corresponding GameActions is summoned; 0 - no Player, unknown ID/name or the ability does not belong to the current weapon.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `UseAbility`.

#### 4. UsePrimaryAbility

GameActions toggles the selected ability bit 0x80. If already selected, it sends ability ID 0 and clears that selection; otherwise it clears both selection bits, sends the chosen ability ID, then selects it locally. Repeating a call can therefore disable the ability. This local change is not a successful attack or server acknowledgement.

GameActions toggles the selected ability bit 0x80. If already selected, it sends ability ID 0 and clears that selection; otherwise it clears both selection bits, sends the chosen ability ID, then selects it locally. Repeating a call can therefore disable the ability. This local change is not a successful attack or server acknowledgement.

Project source: `src/ClassicUO.Client/Game/GameActions.cs`; function `UsePrimaryAbility`.

#### 5. UseSecondaryAbility

GameActions toggles the selected ability bit 0x80. If already selected, it sends ability ID 0 and clears that selection; otherwise it clears both selection bits, sends the chosen ability ID, then selects it locally. Repeating a call can therefore disable the ability. This local change is not a successful attack or server acknowledgement.

GameActions toggles the selected ability bit 0x80. If already selected, it sends ability ID 0 and clears that selection; otherwise it clears both selection bits, sends the chosen ability ID, then selects it locally. Repeating a call can therefore disable the ability. This local change is not a successful attack or server acknowledgement.

Project source: `src/ClassicUO.Client/Game/GameActions.cs`; function `UseSecondaryAbility`.

This is an acceptance of a local request, not confirmation of a hit, mana expenditure, or activation by the server. Available ID read GetWeaponAbilities, active name is GetActiveAbility.


## Examples

### Direct call

```vb
# Direct call
#
# Requests the ability available to the current weapon.
#
# Integer Boolean: 1 - ID matched the main/secondary ability of the current Player and
# the corresponding GameActions is called; 0 - no Player, unknown ID/name or ability not
# belongs to the current weapon.

Sub Main()
    # Requests the ability available to the current weapon.

    # Requests the ability available to the current weapon.
    UO.Print(UO.UseAbility("Armor Ignore"))
End Sub
```

**Parameter and execution notes:**

- Requests the ability available to the current weapon.

### Explicit option

```vb
# Explicit option
#
# Requests the ability available to the current weapon.
#
# Integer Boolean: 1 - ID matched the main/secondary ability of the current Player and
# the corresponding GameActions is called; 0 - no Player, unknown ID/name or ability not
# belongs to the current weapon.

Sub Main()
    # The string form uses ResolveAbility; numeric immediately bridge.UseAbility. Bridge masks
    # 0x80 on two current abilities and matches ID, then calls UsePrimaryAbility or
    # UseSecondaryAbility.

    # The string form uses ResolveAbility; numeric immediately bridge.UseAbility. Bridge masks 0x80 from two current abilities and matches ID, then summons UsePrimaryAbility or UseSecondaryAbility.
    Dim abilities = UO.GetWeaponAbilities()
    If UO.GetArrayLength(abilities) > 0 Then
        UO.Print(UO.UseAbility(abilities[0]))
    End If
End Sub
```

**Parameter and execution notes:**

- The string form uses ResolveAbility; numeric immediately bridge.UseAbility. Bridge masks 0x80 from two current abilities and matches ID, then summons UsePrimaryAbility or UseSecondaryAbility.

### Complete helper function

```vb
# Complete helper function
#
# Requests the ability available to the current weapon.
#
# Integer Boolean: 1 - ID matched the main/secondary ability of the current Player and
# the corresponding GameActions is called; 0 - no Player, unknown ID/name or ability not
# belongs to the current weapon.

Sub Main()
    # This is an acceptance of a local request, not confirmation of a hit, mana expenditure or activation
    # server. Available ID read GetWeaponAbilities, active name is GetActiveAbility.

    # This is an acceptance of a local request, not confirmation of a hit, mana expenditure, or activation by the server. Available ID read GetWeaponAbilities, active name is GetActiveAbility.
    Dim id = UO.GetAbilityID("Armor Ignore")
    If id > 0 Then
        Dim accepted = UO.UseAbility(id)
        UO.Print(accepted)
        UO.Print(UO.GetActiveAbility())
    End If
End Sub
```

**Parameter and execution notes:**

- This is an acceptance of a local request, not confirmation of a hit, mana expenditure, or activation by the server. Available ID read GetWeaponAbilities, active name is GetActiveAbility.

---

[ru](API-UO-UseAbility) · [en](API-UO-UseAbility-en) · [uk](API-UO-UseAbility-uk) · [de](API-UO-UseAbility-de) · [fr](API-UO-UseAbility-fr) · [it](API-UO-UseAbility-it) · [es](API-UO-UseAbility-es) · [zh-tw](API-UO-UseAbility-zh-tw) · [ja](API-UO-UseAbility-ja) · [ko](API-UO-UseAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
