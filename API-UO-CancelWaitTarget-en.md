# UO.CancelWaitTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Clears prepared crosshair responses.

## Exact syntax

```text
UO.CancelWaitTarget() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value. Call on a separate line; do not use as true/false, serial or type. The metadata Any for compatible forms does not change the actual result Unit.

## Behavior

- Replies already sent to the server are not recalled.
- The open cursor remains active; it can be processed manually later.
- The queue is common to the client: its clearing applies to the prepared responses of all procedures.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Clears prepared crosshair responses. At this stage `CancelWaitTarget` are called. Replies already sent to the server are not recalled. The open cursor remains active; it can be processed manually later. The queue is common to the client: its clearing applies to the prepared responses of all procedures.

```csharp
case "cancelwaittarget": bridge.CancelWaitTarget(); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. CancelWaitTarget

The `CancelWaitTarget` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void CancelWaitTarget() => Invoke(_manager.ClearPendingTargets);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `CancelWaitTarget`.

Result of the external command: Unit - no return value. Call on a separate line; do not use as true/false, serial or type. The metadata Any for compatible forms does not change the actual result Unit.


## Examples

### Remove preparation

```vb
# Remove preparation
#
# Clears prepared crosshair responses.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false, serial or
# type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # There are no arguments.
    # The pending response to self is deleted.

    # There are no arguments.
    UO.WaitTargetSelf()
    UO.CancelWaitTarget()
END SUB
```

**Parameter and execution notes:**

- There are no arguments.
- The pending response to self is deleted.

### Replace a previously prepared point

```vb
# Replace a previously prepared point
#
# Clears prepared crosshair responses.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false, serial or
# type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # 1445/1690/0 is an example of a new point in the world.
    # Old answers are removed before setting a new goal.

    # 1445/1690/0 is an example of a new point in the world.
    UO.CancelWaitTarget()
    UO.WaitTargetXYZ(1445, 1690, 0)
END SUB
```

**Parameter and execution notes:**

- 1445/1690/0 is an example of a new point in the world.
- Old answers are removed before setting a new goal.

### Refuse after timeout

```vb
# Refuse after timeout
#
# Clears prepared crosshair responses.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false, serial or
# type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # WAIT=1000 ms is a limitation of this example.
    # The remaining queue is checked, not the success of the skill. If there is no server crosshair,
    # the next foreign command will not receive the old response.

    # WAIT=1000 ms is a limitation of this example.
    UO.WaitTargetSelf()
    UO.UseSkill('Anatomy')
    WAIT(1000)
    IF UO.IsWaitTargetActive() THEN
        UO.CancelWaitTarget()
    END IF
END SUB
```

**Parameter and execution notes:**

- WAIT=1000 ms is a limitation of this example.
- The remaining queue is checked, not the success of the skill. If there is no server crosshair, the next foreign command will not receive the old response.

---

[ru](API-UO-CancelWaitTarget) · [en](API-UO-CancelWaitTarget-en) · [uk](API-UO-CancelWaitTarget-uk) · [de](API-UO-CancelWaitTarget-de) · [fr](API-UO-CancelWaitTarget-fr) · [it](API-UO-CancelWaitTarget-it) · [es](API-UO-CancelWaitTarget-es) · [zh-tw](API-UO-CancelWaitTarget-zh-tw) · [ja](API-UO-CancelWaitTarget-ja) · [ko](API-UO-CancelWaitTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
