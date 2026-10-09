# UO.UsePrimaryAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Summons the weapon's primary ability.

## Exact syntax

```text
UO.UsePrimaryAbility() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- UsePrimaryAbility transmits GameActions.UsePrimaryAbility(_world) via Invoke. There is no acceptance sign returned; active ability is checked separately.
- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.
- GameActions toggles the selected ability bit 0x80. If already selected, it sends ability ID 0 and clears that selection; otherwise it clears both selection bits, sends the chosen ability ID, then selects it locally. Repeating a call can therefore disable the ability. This local change is not a successful attack or server acknowledgement.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Summons the weapon's primary ability.

UsePrimaryAbility transmits GameActions.UsePrimaryAbility(_world) via Invoke. There is no acceptance sign returned; active ability is checked separately.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. UsePrimaryAbility

UsePrimaryAbility transmits GameActions.UsePrimaryAbility(_world) via Invoke. There is no acceptance sign returned; active ability is checked separately.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `UsePrimaryAbility`.

#### 3. UsePrimaryAbility

GameActions toggles the selected ability bit 0x80. If already selected, it sends ability ID 0 and clears that selection; otherwise it clears both selection bits, sends the chosen ability ID, then selects it locally. Repeating a call can therefore disable the ability. This local change is not a successful attack or server acknowledgement.

GameActions toggles the selected ability bit 0x80. If already selected, it sends ability ID 0 and clears that selection; otherwise it clears both selection bits, sends the chosen ability ID, then selects it locally. Repeating a call can therefore disable the ability. This local change is not a successful attack or server acknowledgement.

Project source: `src/ClassicUO.Client/Game/GameActions.cs`; function `UsePrimaryAbility`.

In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.


## Examples

### Direct call

```vb
# Direct call
#
# Summons the weapon's primary ability.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Summons the weapon's primary ability.

    # Summons the weapon's primary ability.
    UO.UsePrimaryAbility()
End Sub
```

**Parameter and execution notes:**

- Summons the weapon's primary ability.

### Explicit option

```vb
# Explicit option
#
# Summons the weapon's primary ability.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # UsePrimaryAbility transmits GameActions.UsePrimaryAbility(_world) via Invoke. Returnable
    # there is no sign of acceptance; active ability is checked separately.

    # UsePrimaryAbility transmits GameActions.UsePrimaryAbility(_world) via Invoke. There is no acceptance sign returned; active ability is checked separately.
    UO.Print(UO.GetWeaponAbilities())
    UO.UsePrimaryAbility()
End Sub
```

**Parameter and execution notes:**

- UsePrimaryAbility transmits GameActions.UsePrimaryAbility(_world) via Invoke. There is no acceptance sign returned; active ability is checked separately.

### Complete helper function

```vb
# Complete helper function
#
# Summons the weapon's primary ability.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove the request has been completed
    # server.

    # In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.
    UO.UsePrimaryAbility()
    UO.Print(UO.GetActiveAbility())
End Sub
```

**Parameter and execution notes:**

- In the examples, WAIT specifies only a script pause; the end of the pause does not prove that the server has completed the request.

---

[ru](API-UO-UsePrimaryAbility) · [en](API-UO-UsePrimaryAbility-en) · [uk](API-UO-UsePrimaryAbility-uk) · [de](API-UO-UsePrimaryAbility-de) · [fr](API-UO-UsePrimaryAbility-fr) · [it](API-UO-UsePrimaryAbility-it) · [es](API-UO-UsePrimaryAbility-es) · [zh-tw](API-UO-UsePrimaryAbility-zh-tw) · [ja](API-UO-UsePrimaryAbility-ja) · [ko](API-UO-UsePrimaryAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
