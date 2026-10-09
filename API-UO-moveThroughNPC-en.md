# UO.moveThroughNPC

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Allowing attempts to pass through characters.

## Exact syntax

```text
UO.moveThroughNPC() -> Any
UO.moveThroughNPC(value:Any) -> Any
```

## Parameters

- `value` — Optional new value. Integer >=0, negative becomes 0; positive permits the attempt. An explicit avoidMobiles specifies the reverse constraint for a single call.

## Returns

Integer is the current saved value. Without argument only reads; with an argument returns the value after applying the rules above. This is a setting, not a result of movement.

## Behavior

- The setting is stored in state runtime and is used by the corresponding commands at startup; the change does not automatically overwrite the already built path.
- Returning the original value is shown for normal completion. After a crash, the following recovery lines are not executed.
- Default is 1000. The value 0 saves loaded characters as obstacles; the value >0 allows an attempt to pass through them. This is not an endurance threshold: the values ​​1 and 1000 include the same mode. The server ban on access remains in effect.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Allowing attempts to pass through characters.

Registered forms:
```text
UO.moveThroughNPC() -> Any
UO.moveThroughNPC(value:Any) -> Any
```

The setting is stored in state runtime and is used by the corresponding commands at startup; the change does not automatically overwrite the already built path.

Tested fragment C#:
```csharp
case "movethroughnpc": if (arguments.Length > 0) state.MoveThroughNpc = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveThroughNpc);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Integer is the current saved value. Without argument only reads; with an argument returns the value after applying the rules above. This is a setting, not a result of movement.


## Examples

### Read setting

```vb
# Read setting
#
# Allowing attempts to pass through characters.
#
# Integer is the current saved value. Without argument only reads; with argument returns
# the value after applying the rules is higher. This is a setting, not a result of movement.

SUB Main()
    # There are no arguments, the state does not change.
    # value is the numeric value of this setting.

    VAR value = UO.moveThroughNPC()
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
# Allowing attempts to pass through characters.
#
# Integer is the current saved value. Without argument only reads; with argument returns
# the value after applying the rules is higher. This is a setting, not a result of movement.

SUB Main()
    # value=0. Integer >=0, negative becomes 0; positive permits the attempt. Explicit
    # avoidMobiles specifies the reverse limit for an individual call.
    # applied shows the saved value, not the successful achievement of the goal.

    VAR applied = UO.moveThroughNPC(0)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Parameter and execution notes:**

- value=0. Integer >=0, negative becomes 0; positive permits the attempt. Explicit avoidMobiles specifies the reverse constraint for a single call.
- applied shows the saved value, not the successful achievement of the goal.

### Apply to one section of the script

```vb
# Apply to one section of the script
#
# Allowing attempts to pass through characters.
#
# Integer is the current saved value. Without argument only reads; with argument returns
# the value after applying the rules is higher. This is a setting, not a result of movement.

SUB Main()
    # previous stores the original setting; NewMoveXY is limited to 3000 ms.
    # The last command restores the setting after the normal movement return.

    VAR previous = UO.moveThroughNPC()
    UO.moveThroughNPC(0)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveThroughNPC(previous)
    UO.Print(STR(ok))
END SUB
```

**Parameter and execution notes:**

- previous stores the original setting; NewMoveXY is limited to 3000 ms.
- The last command restores the setting after the normal movement return.

---

[ru](API-UO-moveThroughNPC) · [en](API-UO-moveThroughNPC-en) · [uk](API-UO-moveThroughNPC-uk) · [de](API-UO-moveThroughNPC-de) · [fr](API-UO-moveThroughNPC-fr) · [it](API-UO-moveThroughNPC-it) · [es](API-UO-moveThroughNPC-es) · [zh-tw](API-UO-moveThroughNPC-zh-tw) · [ja](API-UO-moveThroughNPC-ja) · [ko](API-UO-moveThroughNPC-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
