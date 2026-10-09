# UO.WarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads or queries the character's combat mode.

## Exact syntax

```text
UO.WarMode() -> Integer
UO.WarMode(mode:Integer) -> Unit
```

## Parameters

- `mode` — Optional Integer: 0 disables, any non-zero value enables. The form without arguments only reads.

## Returns

Without arguments Integer Boolean: 1 - current Player in combat mode, 0 - peaceful mode / no Player. From mode - Unit, there is no result.

## Behavior

- WarMode() reads Player.InWarMode locally. WarMode(mode) calls GameActions.ToggleWarMode with the selected mode; without Player the request is not executed.
- Do not assign the result of a form with an argument to a variable. Immediate re-reading is not an online confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. WarMode

Reads or queries the character's combat mode.

WarMode() reads Player.InWarMode locally. WarMode(mode) calls GameActions.ToggleWarMode with the selected mode; without Player the request is not executed.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WarMode`.

#### 2. WarMode

WarMode() reads Player.InWarMode locally. WarMode(mode) calls GameActions.ToggleWarMode with the selected mode; without Player the request is not executed.

Without arguments Integer Boolean: 1 - current Player in combat mode, 0 - peaceful mode / no Player. From mode - Unit, there is no result.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `WarMode`.

Do not assign the result of a form with an argument to a variable. Immediate re-reading is not an online confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Reads or queries the character's combat mode.
#
# Without arguments Integer Boolean: 1 - current Player in combat mode, 0 - peaceful mode/no
# Player. From mode - Unit, there is no result.

Sub Main()
    # Reads or queries the character's combat mode.

    # Reads or queries the character's combat mode.
    Dim active = UO.WarMode()
    UO.Print(active)
End Sub
```

**Parameter and execution notes:**

- Reads or queries the character's combat mode.

### Explicit option

```vb
# Explicit option
#
# Reads or queries the character's combat mode.
#
# Without arguments Integer Boolean: 1 - current Player in combat mode, 0 - peaceful mode/no
# Player. From mode - Unit, there is no result.

Sub Main()
    # WarMode() reads Player.InWarMode locally. WarMode(mode) calls GameActions.ToggleWarMode with
    # selected mode; without Player the request is not executed.

    # WarMode() reads Player.InWarMode locally. WarMode(mode) calls GameActions.ToggleWarMode with the selected mode; without Player the request is not executed.
    UO.WarMode(1)
    UO.Wait(250)
    UO.Print(UO.WarMode())
End Sub
```

**Parameter and execution notes:**

- WarMode() reads Player.InWarMode locally. WarMode(mode) calls GameActions.ToggleWarMode with the selected mode; without Player the request is not executed.

### Complete helper function

```vb
# Complete helper function
#
# Reads or queries the character's combat mode.
#
# Without arguments Integer Boolean: 1 - current Player in combat mode, 0 - peaceful mode/no
# Player. From mode - Unit, there is no result.

Sub Main()
    # Do not assign the result of a form with an argument to a variable. Immediate re-reading is not
    # is a network confirmation.

    # Do not assign the result of a form with an argument to a variable. Immediate re-reading is not an online confirmation.
    Dim before = UO.WarMode()
    UO.WarMode(0)
    UO.Print(before)
End Sub
```

**Parameter and execution notes:**

- Do not assign the result of a form with an argument to a variable. Immediate re-reading is not an online confirmation.

---

[ru](API-UO-WarMode) · [en](API-UO-WarMode-en) · [uk](API-UO-WarMode-uk) · [de](API-UO-WarMode-de) · [fr](API-UO-WarMode-fr) · [it](API-UO-WarMode-it) · [es](API-UO-WarMode-es) · [zh-tw](API-UO-WarMode-zh-tw) · [ja](API-UO-WarMode-ja) · [ko](API-UO-WarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
