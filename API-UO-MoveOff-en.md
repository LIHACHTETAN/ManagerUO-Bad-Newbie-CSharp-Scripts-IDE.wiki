# UO.MoveOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Disables compatible PMove key steps.

## Exact syntax

```text
UO.MoveOff() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value. Call on a separate line; this is not true/false and not the number of steps.

## Behavior

- Changes the MoveEnabled flag in the runtime state. This is not a universal character lock: NewMoveXY, MoveXYZ, Step and mouse are not controlled by this flag.
- MoveOff does not stop an already running Pathfinder; it requires MoverStop.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. MoveOff

Disables compatible PMove key steps.

Registered forms:
```text
UO.MoveOff() -> Unit
```

Changes the MoveEnabled flag in the runtime state. This is not a universal character lock: NewMoveXY, MoveXYZ, Step and mouse are not controlled by this flag.

Tested fragment C#:
```csharp
public void MoveOff() => bridge.EnableMove(false);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `MoveOff`.

#### 2. EnableMove

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

MoveOff does not stop an already running Pathfinder; it requires MoverStop.

Tested fragment C#:
```csharp
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `EnableMove`.

Unit - There is no return value. Call on a separate line; this is not true/false and not the number of steps.


## Examples

### Change the resolution of key steps

```vb
# Change the resolution of key steps
#
# Disables compatible PMove key steps.
#
# Unit - There is no return value. Call on a separate line; this is not true/false and not a number
# steps.

SUB Main()
    # There are no arguments.
    # The PMove flag is changed, with no return value.

    UO.MoveOff()
END SUB
```

**Parameter and execution notes:**

- There are no arguments.
- The PMove flag is changed, with no return value.

### Explicitly allow the following PMove

```vb
# Explicitly allow the following PMove
#
# Disables compatible PMove key steps.
#
# Unit - There is no return value. Call on a separate line; this is not true/false and not a number
# steps.

SUB Main()
    # MoveOn includes key steps before PMove; MoveOff shuts down after its normal completion.
    # These are sequential commands; a disabled flag does not mean an emergency stop for all procedures.

    UO.MoveOn()
    UO.PMove(UO.GetX() + 1, UO.GetY())
    UO.MoveOff()
END SUB
```

**Parameter and execution notes:**

- MoveOn includes key steps before PMove; MoveOff shuts down after its normal completion.
- These are sequential commands; a disabled flag does not mean an emergency stop for all procedures.

### Turn off steps and remove automatic route separately

```vb
# Turn off steps and remove automatic route separately
#
# Disables compatible PMove key steps.
#
# Unit - There is no return value. Call on a separate line; this is not true/false and not a number
# steps.

SUB Main()
    # The two teams control different movement mechanisms.
    # Move() reads the automatic route; don't consider it a test of MoveEnabled.

    UO.MoveOff()
    UO.MoverStop()
    UO.Print(STR(UO.Move()))
END SUB
```

**Parameter and execution notes:**

- The two teams control different movement mechanisms.
- Move() reads the automatic route; don't consider it a test of MoveEnabled.

---

[ru](API-UO-MoveOff) · [en](API-UO-MoveOff-en) · [uk](API-UO-MoveOff-uk) · [de](API-UO-MoveOff-de) · [fr](API-UO-MoveOff-fr) · [it](API-UO-MoveOff-it) · [es](API-UO-MoveOff-es) · [zh-tw](API-UO-MoveOff-zh-tw) · [ja](API-UO-MoveOff-ja) · [ko](API-UO-MoveOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
