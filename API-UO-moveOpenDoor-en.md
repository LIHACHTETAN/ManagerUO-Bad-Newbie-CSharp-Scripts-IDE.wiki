# UO.moveOpenDoor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Attempts to open doors in the direction of travel.

## Exact syntax

```text
UO.moveOpenDoor() -> Any
UO.moveOpenDoor(value:Any) -> Any
```

## Parameters

- `value` — Optional new value. 0 turns off, non-zero becomes 1. An explicit openDoors in NewMoveXY/MoveXYZ replaces this flag for the duration of the call.

## Returns

Integer is the current saved value. Without argument only reads; with an argument returns the value after applying the rules above. This is a setting, not a result of movement.

## Behavior

- The setting is stored in state runtime and is used by the corresponding commands at startup; the change does not automatically overwrite the already built path.
- Returning the original value is shown for normal completion. After a crash, the following recovery lines are not executed.
- Default 0. At 1, door cells are considered passable during A*; an attempt to open a specific adjacent door is made before the step. If there is no known door object, the query OpenDoor is used.
- This flag does not close the door itself. Closing a door opened by a character is a separate client setting; a locked door or server ban can disrupt the route.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Attempts to open doors in the direction of travel.

Registered forms:
```text
UO.moveOpenDoor() -> Any
UO.moveOpenDoor(value:Any) -> Any
```

The setting is stored in state runtime and is used by the corresponding commands at startup; the change does not automatically overwrite the already built path.

Tested fragment C#:
```csharp
case "moveopendoor": if (arguments.Length > 0) state.MoveOpenDoor = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveOpenDoor);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Integer is the current saved value. Without argument only reads; with an argument returns the value after applying the rules above. This is a setting, not a result of movement.


## Examples

### Read setting

```vb
# Read setting
#
# Attempts to open doors in the direction of travel.
#
# Integer is the current saved value. Without argument only reads; with argument returns
# the value after applying the rules is higher. This is a setting, not a result of movement.

SUB Main()
    # There are no arguments, the state does not change.
    # value is the numeric value of this setting.

    VAR value = UO.moveOpenDoor()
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
# Attempts to open doors in the direction of travel.
#
# Integer is the current saved value. Without argument only reads; with argument returns
# the value after applying the rules is higher. This is a setting, not a result of movement.

SUB Main()
    # value=1. 0 turns off, non-zero becomes 1. Explicit openDoors in NewMoveXY/MoveXYZ replaces
    # this flag is for the duration of the call.
    # applied shows the saved value, not the successful achievement of the goal.

    VAR applied = UO.moveOpenDoor(1)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Parameter and execution notes:**

- value=1. 0 turns off, non-zero becomes 1. An explicit openDoors in NewMoveXY/MoveXYZ replaces this flag for the duration of the call.
- applied shows the saved value, not the successful achievement of the goal.

### Apply to one section of the script

```vb
# Apply to one section of the script
#
# Attempts to open doors in the direction of travel.
#
# Integer is the current saved value. Without argument only reads; with argument returns
# the value after applying the rules is higher. This is a setting, not a result of movement.

SUB Main()
    # previous stores the original setting; NewMoveXY is limited to 3000 ms.
    # The last command restores the setting after the normal movement return.

    VAR previous = UO.moveOpenDoor()
    UO.moveOpenDoor(1)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveOpenDoor(previous)
    UO.Print(STR(ok))
END SUB
```

**Parameter and execution notes:**

- previous stores the original setting; NewMoveXY is limited to 3000 ms.
- The last command restores the setting after the normal movement return.

---

[ru](API-UO-moveOpenDoor) · [en](API-UO-moveOpenDoor-en) · [uk](API-UO-moveOpenDoor-uk) · [de](API-UO-moveOpenDoor-de) · [fr](API-UO-moveOpenDoor-fr) · [it](API-UO-moveOpenDoor-it) · [es](API-UO-moveOpenDoor-es) · [zh-tw](API-UO-moveOpenDoor-zh-tw) · [ja](API-UO-moveOpenDoor-ja) · [ko](API-UO-moveOpenDoor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
