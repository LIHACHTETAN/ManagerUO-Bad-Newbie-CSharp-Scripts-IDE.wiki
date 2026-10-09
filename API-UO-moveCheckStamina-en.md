# UO.moveCheckStamina

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Minimum stamina for movement commands.

## Exact syntax

```text
UO.moveCheckStamina() -> Any
UO.moveCheckStamina(value:Any) -> Any
```

## Parameters

- `value` — Optional new value. Integer >=0; negative becomes 0. Zero disables threshold checking.

## Returns

Integer is the current saved value. Without argument only reads; with an argument returns the value after applying the rules above. This is a setting, not a result of movement.

## Behavior

- The setting is stored in state runtime and is used by the corresponding commands at startup; the change does not automatically overwrite the already built path.
- Returning the original value is shown for normal completion. After a crash, the following recovery lines are not executed.
- Default is 1. The value 0 disables this local check; positive sets the minimum endurance. Below the threshold, the launch is rejected or movement is stopped rather than waiting for stamina to be restored.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Minimum stamina for movement commands.

Registered forms:
```text
UO.moveCheckStamina() -> Any
UO.moveCheckStamina(value:Any) -> Any
```

The setting is stored in state runtime and is used by the corresponding commands at startup; the change does not automatically overwrite the already built path.

Tested fragment C#:
```csharp
case "movecheckstamina": if (arguments.Length > 0) state.MoveCheckStamina = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveCheckStamina);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Integer is the current saved value. Without argument only reads; with an argument returns the value after applying the rules above. This is a setting, not a result of movement.


## Examples

### Read setting

```vb
# Read setting
#
# Minimum stamina for movement commands.
#
# Integer is the current saved value. Without argument only reads; with argument returns
# the value after applying the rules is higher. This is a setting, not a result of movement.

SUB Main()
    # There are no arguments, the state does not change.
    # value is the numeric value of this setting.

    VAR value = UO.moveCheckStamina()
    UO.Print(STR(value))
END SUB
```

**Parameter and execution notes:**

- There are no arguments, the state does not change.
- value is the numeric value of this setting.

### Set explicit value

```vb
# Set explicit value
#
# Minimum stamina for movement commands.
#
# Integer is the current saved value. Without argument only reads; with argument returns
# the value after applying the rules is higher. This is a setting, not a result of movement.

SUB Main()
    # value=15. Integer >=0; negative becomes 0. Zero disables threshold checking.
    # applied shows the saved value, not the successful achievement of the goal.

    VAR applied = UO.moveCheckStamina(15)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Parameter and execution notes:**

- value=15. Integer >=0; negative becomes 0. Zero disables threshold checking.
- applied shows the saved value, not the successful achievement of the goal.

### Apply to one section of the script

```vb
# Apply to one section of the script
#
# Minimum stamina for movement commands.
#
# Integer is the current saved value. Without argument only reads; with argument returns
# the value after applying the rules is higher. This is a setting, not a result of movement.

SUB Main()
    # previous stores the original setting; NewMoveXY is limited to 3000 ms.
    # The last command restores the setting after the normal movement return.

    VAR previous = UO.moveCheckStamina()
    UO.moveCheckStamina(15)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveCheckStamina(previous)
    UO.Print(STR(ok))
END SUB
```

**Parameter and execution notes:**

- previous stores the original setting; NewMoveXY is limited to 3000 ms.
- The last command restores the setting after the normal movement return.

---

[ru](API-UO-moveCheckStamina) · [en](API-UO-moveCheckStamina-en) · [uk](API-UO-moveCheckStamina-uk) · [de](API-UO-moveCheckStamina-de) · [fr](API-UO-moveCheckStamina-fr) · [it](API-UO-moveCheckStamina-it) · [es](API-UO-moveCheckStamina-es) · [zh-tw](API-UO-moveCheckStamina-zh-tw) · [ja](API-UO-moveCheckStamina-ja) · [ko](API-UO-moveCheckStamina-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
