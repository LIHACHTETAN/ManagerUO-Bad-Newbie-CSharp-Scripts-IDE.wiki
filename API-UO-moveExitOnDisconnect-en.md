# UO.moveExitOnDisconnect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Stop/refuse movement when the connection is disconnected.

## Exact syntax

```text
UO.moveExitOnDisconnect() -> Any
UO.moveExitOnDisconnect(value:Any) -> Any
```

## Parameters

- `value` — Optional new value. 0 turns off, non-zero becomes 1. Disabling verification prevents you from moving on the server without a connection.

## Returns

Integer is the current saved value. Without argument only reads; with an argument returns the value after applying the rules above. This is a setting, not a result of movement.

## Behavior

- The setting is stored in state runtime and is used by the corresponding commands at startup; the change does not automatically overwrite the already built path.
- Returning the original value is shown for normal completion. After a crash, the following recovery lines are not executed.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Stop/refuse movement when the connection is disconnected.

Registered forms:
```text
UO.moveExitOnDisconnect() -> Any
UO.moveExitOnDisconnect(value:Any) -> Any
```

The setting is stored in state runtime and is used by the corresponding commands at startup; the change does not automatically overwrite the already built path.

Tested fragment C#:
```csharp
case "moveexitondisconnect": if (arguments.Length > 0) state.MoveExitOnDisconnect = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveExitOnDisconnect);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Integer is the current saved value. Without argument only reads; with an argument returns the value after applying the rules above. This is a setting, not a result of movement.


## Examples

### Read setting

```vb
# Read setting
#
# Stop/refuse movement when the connection is disconnected.
#
# Integer is the current saved value. Without argument only reads; with argument returns
# the value after applying the rules is higher. This is a setting, not a result of movement.

SUB Main()
    # There are no arguments, the state does not change.
    # value is the numeric value of this setting.

    VAR value = UO.moveExitOnDisconnect()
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
# Stop/refuse movement when the connection is disconnected.
#
# Integer is the current saved value. Without argument only reads; with argument returns
# the value after applying the rules is higher. This is a setting, not a result of movement.

SUB Main()
    # value=1. 0 turns off, non-zero becomes 1. Disabling the check prevents you from moving on
    # server without connection.
    # applied shows the saved value, not the successful achievement of the goal.

    VAR applied = UO.moveExitOnDisconnect(1)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Parameter and execution notes:**

- value=1. 0 turns off, non-zero becomes 1. Disabling verification prevents you from moving on the server without a connection.
- applied shows the saved value, not the successful achievement of the goal.

### Apply to one section of the script

```vb
# Apply to one section of the script
#
# Stop/refuse movement when the connection is disconnected.
#
# Integer is the current saved value. Without argument only reads; with argument returns
# the value after applying the rules is higher. This is a setting, not a result of movement.

SUB Main()
    # previous stores the original setting; NewMoveXY is limited to 3000 ms.
    # The last command restores the setting after the normal movement return.

    VAR previous = UO.moveExitOnDisconnect()
    UO.moveExitOnDisconnect(1)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveExitOnDisconnect(previous)
    UO.Print(STR(ok))
END SUB
```

**Parameter and execution notes:**

- previous stores the original setting; NewMoveXY is limited to 3000 ms.
- The last command restores the setting after the normal movement return.

---

[ru](API-UO-moveExitOnDisconnect) · [en](API-UO-moveExitOnDisconnect-en) · [uk](API-UO-moveExitOnDisconnect-uk) · [de](API-UO-moveExitOnDisconnect-de) · [fr](API-UO-moveExitOnDisconnect-fr) · [it](API-UO-moveExitOnDisconnect-it) · [es](API-UO-moveExitOnDisconnect-es) · [zh-tw](API-UO-moveExitOnDisconnect-zh-tw) · [ja](API-UO-moveExitOnDisconnect-ja) · [ko](API-UO-moveExitOnDisconnect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
