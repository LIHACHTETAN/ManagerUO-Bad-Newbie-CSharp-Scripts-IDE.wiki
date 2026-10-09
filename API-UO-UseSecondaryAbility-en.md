# UO.UseSecondaryAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Summons an additional weapon ability.

## Exact syntax

```text
UO.UseSecondaryAbility() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- UseSecondaryAbility transmits GameActions.UseSecondaryAbility(_world) via Invoke. There is no acceptance sign returned; active ability is checked separately.
- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.
- GameActions toggles the selected ability bit 0x80. If already selected, it sends ability ID 0 and clears that selection; otherwise it clears both selection bits, sends the chosen ability ID, then selects it locally. Repeating a call can therefore disable the ability. This local change is not a successful attack or server acknowledgement.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Summons an additional weapon ability.

UseSecondaryAbility transmits GameActions.UseSecondaryAbility(_world) via Invoke. There is no acceptance sign returned; active ability is checked separately.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. UseSecondaryAbility

UseSecondaryAbility transmits GameActions.UseSecondaryAbility(_world) via Invoke. There is no acceptance sign returned; active ability is checked separately.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `UseSecondaryAbility`.

#### 3. UseSecondaryAbility

GameActions toggles the selected ability bit 0x80. If already selected, it sends ability ID 0 and clears that selection; otherwise it clears both selection bits, sends the chosen ability ID, then selects it locally. Repeating a call can therefore disable the ability. This local change is not a successful attack or server acknowledgement.

GameActions toggles the selected ability bit 0x80. If already selected, it sends ability ID 0 and clears that selection; otherwise it clears both selection bits, sends the chosen ability ID, then selects it locally. Repeating a call can therefore disable the ability. This local change is not a successful attack or server acknowledgement.

Project source: `src/ClassicUO.Client/Game/GameActions.cs`; function `UseSecondaryAbility`.

In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.


## Examples

### Direct call

```vb
# Direct call
#
# Summons an additional weapon ability.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Summons an additional weapon ability.

    # Summons an additional weapon ability.
    UO.UseSecondaryAbility()
End Sub
```

**Parameter and execution notes:**

- Summons an additional weapon ability.

### Explicit option

```vb
# Explicit option
#
# Summons an additional weapon ability.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # UseSecondaryAbility transmits GameActions.UseSecondaryAbility(_world) via Invoke.
    # There is no acceptance sign returned; active ability is checked separately.

    # UseSecondaryAbility transmits GameActions.UseSecondaryAbility(_world) via Invoke. There is no acceptance sign returned; active ability is checked separately.
    UO.Print(UO.GetWeaponAbilities())
    UO.UseSecondaryAbility()
End Sub
```

**Parameter and execution notes:**

- UseSecondaryAbility transmits GameActions.UseSecondaryAbility(_world) via Invoke. There is no acceptance sign returned; active ability is checked separately.

### Complete helper function

```vb
# Complete helper function
#
# Summons an additional weapon ability.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove the request has been completed
    # server.

    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.
    UO.UseSecondaryAbility()
    UO.Print(UO.GetActiveAbility())
End Sub
```

**Parameter and execution notes:**

- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

---

[ru](API-UO-UseSecondaryAbility) · [en](API-UO-UseSecondaryAbility-en) · [uk](API-UO-UseSecondaryAbility-uk) · [de](API-UO-UseSecondaryAbility-de) · [fr](API-UO-UseSecondaryAbility-fr) · [it](API-UO-UseSecondaryAbility-it) · [es](API-UO-UseSecondaryAbility-es) · [zh-tw](API-UO-UseSecondaryAbility-zh-tw) · [ja](API-UO-UseSecondaryAbility-ja) · [ko](API-UO-UseSecondaryAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
