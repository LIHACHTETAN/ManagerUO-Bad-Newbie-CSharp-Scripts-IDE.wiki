# UO.moveThroughCorner

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Resolution of the diagonal between cells with one side cell blocked.

## Exact syntax

```text
UO.moveThroughCorner() -> Any
UO.moveThroughCorner(value:Any) -> Any
```

## Parameters

- `value` — Optional new value. 0 prohibits, non-zero becomes 1. If both side squares are blocked, moveBetweenTwoCorners is applied.

## Returns

Integer is the current saved value. Without argument only reads; with an argument returns the value after applying the rules above. This is a setting, not a result of movement.

## Behavior

- The setting is stored in state runtime and is used by the corresponding commands at startup; the change does not automatically overwrite the already built path.
- Returning the original value is shown for normal completion. After a crash, the following recovery lines are not executed.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Resolution of the diagonal between cells with one side cell blocked.

Registered forms:
```text
UO.moveThroughCorner() -> Any
UO.moveThroughCorner(value:Any) -> Any
```

The setting is stored in state runtime and is used by the corresponding commands at startup; the change does not automatically overwrite the already built path.

Tested fragment C#:
```csharp
case "movethroughcorner": if (arguments.Length > 0) state.MoveThroughCorner = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveThroughCorner);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Integer is the current saved value. Without argument only reads; with an argument returns the value after applying the rules above. This is a setting, not a result of movement.


## Examples

### Read setting

```vb
# Read setting
#
# Resolution of the diagonal between cells with one side cell blocked.
#
# Integer is the current saved value. Without argument only reads; with argument returns
# the value after applying the rules is higher. This is a setting, not a result of movement.

SUB Main()
    # There are no arguments, the state does not change.
    # value is the numeric value of this setting.

    VAR value = UO.moveThroughCorner()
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
# Resolution of the diagonal between cells with one side cell blocked.
#
# Integer is the current saved value. Without argument only reads; with argument returns
# the value after applying the rules is higher. This is a setting, not a result of movement.

SUB Main()
    # value=0. 0 prohibits, non-zero becomes 1. If both side cells are blocked,
    # moveBetweenTwoCorners applies.
    # applied shows the saved value, not the successful achievement of the goal.

    VAR applied = UO.moveThroughCorner(0)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Parameter and execution notes:**

- value=0. 0 prohibits, non-zero becomes 1. If both side squares are blocked, moveBetweenTwoCorners is applied.
- applied shows the saved value, not the successful achievement of the goal.

### Apply to one section of the script

```vb
# Apply to one section of the script
#
# Resolution of the diagonal between cells with one side cell blocked.
#
# Integer is the current saved value. Without argument only reads; with argument returns
# the value after applying the rules is higher. This is a setting, not a result of movement.

SUB Main()
    # previous stores the original setting; NewMoveXY is limited to 3000 ms.
    # The last command restores the setting after the normal movement return.

    VAR previous = UO.moveThroughCorner()
    UO.moveThroughCorner(0)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveThroughCorner(previous)
    UO.Print(STR(ok))
END SUB
```

**Parameter and execution notes:**

- previous stores the original setting; NewMoveXY is limited to 3000 ms.
- The last command restores the setting after the normal movement return.

---

[ru](API-UO-moveThroughCorner) · [en](API-UO-moveThroughCorner-en) · [uk](API-UO-moveThroughCorner-uk) · [de](API-UO-moveThroughCorner-de) · [fr](API-UO-moveThroughCorner-fr) · [it](API-UO-moveThroughCorner-it) · [es](API-UO-moveThroughCorner-es) · [zh-tw](API-UO-moveThroughCorner-zh-tw) · [ja](API-UO-moveThroughCorner-ja) · [ko](API-UO-moveThroughCorner-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
