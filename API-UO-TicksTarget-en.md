# UO.TicksTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the target's last provisioning timestamp via WaitTargetObject/WaitTargetTile and their calling shells.

## Exact syntax

```text
UO.TicksTarget() -> Integer
```

## Parameters

No parameters.

## Returns

Integer — the value of UO.Timer at the time of preparation, in tenths of a second from the launch of runtime. Before the first such preparation - 0. This is a mark, not a wait duration, not a millisecond, and not a ID target.

## Behavior

- Immediate TargetToObject/TargetToTile/TargetToXYZ do not prepare the queue and do not update this mark.
- Some search commands put the answer directly through bridge; TicksTarget is not the universal time of any change target.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. TicksTarget

Reads the target's last provisioning timestamp via WaitTargetObject/WaitTargetTile and their calling shells.

Registered forms:
```text
UO.TicksTarget() -> Integer
```

Immediate TargetToObject/TargetToTile/TargetToXYZ do not prepare the queue and do not update this mark.

Tested fragment C#:
```csharp
public int TicksTarget() => ticksTarget;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `TicksTarget`.

Integer — the value of UO.Timer at the time of preparation, in tenths of a second from the launch of runtime. Before the first such preparation - 0. This is a mark, not a wait duration, not a millisecond, and not a ID target.


## Examples

### Remember the moment of preparation

```vb
# Remember the moment of preparation
#
# Reads the time stamp of the last preparation of the target via WaitTargetObject/WaitTargetTile and their
# calling shells.
#
# Integer — the value of UO.Timer at the time of preparation, in tenths of a second from the launch of runtime.
# Before the first such preparation - 0. This is a mark, not a timeout, not milliseconds, and not ID
# goals.

SUB Main()
    # There are no arguments; WaitTargetSelf updates the elevation.
    # stamp is measured in tenths of a second.

    UO.WaitTargetSelf()
    VAR stamp = UO.TicksTarget()
    UO.Print(STR(stamp))
    UO.CancelWaitTarget()
END SUB
```

**Parameter and execution notes:**

- There are no arguments; WaitTargetSelf updates the elevation.
- stamp is measured in tenths of a second.

### Calculate elapsed time

```vb
# Calculate elapsed time
#
# Reads the time stamp of the last preparation of the target via WaitTargetObject/WaitTargetTile and their
# calling shells.
#
# Integer — the value of UO.Timer at the time of preparation, in tenths of a second from the launch of runtime.
# Before the first such preparation - 0. This is a mark, not a timeout, not milliseconds, and not ID
# goals.

SUB Main()
    # WAIT=250 milliseconds.
    # Due to the discreteness of the elapsed mark, it is usually 2 or 3, and not 250.

    UO.WaitTargetObject('self')
    WAIT(250)
    VAR elapsed = UO.Timer() - UO.TicksTarget()
    UO.Print('Tenths: ' + STR(elapsed))
    UO.CancelWaitTarget()
END SUB
```

**Parameter and execution notes:**

- WAIT=250 milliseconds.
- Due to the discreteness of the elapsed mark, it is usually 2 or 3, and not 250.

### Ensure the same time for numeric serial

```vb
# Ensure the same time for numeric serial
#
# Reads the time stamp of the last preparation of the target via WaitTargetObject/WaitTargetTile and their
# calling shells.
#
# Integer — the value of UO.Timer at the time of preparation, in tenths of a second from the launch of runtime.
# Before the first such preparation - 0. This is a mark, not a timeout, not milliseconds, and not ID
# goals.

SUB Main()
    # selfId - Integer serial of your character.
    # The numeric form updates the mark like the string form; TicksTarget has no parameters.

    VAR selfId = UO.Hex2Int(UO.GetSerial('self'))
    UO.WaitTargetObject(selfId)
    UO.Print(STR(UO.TicksTarget()))
    UO.CancelWaitTarget()
END SUB
```

**Parameter and execution notes:**

- selfId - Integer serial of your character.
- The numeric form updates the mark like the string form; TicksTarget has no parameters.

---

[ru](API-UO-TicksTarget) · [en](API-UO-TicksTarget-en) · [uk](API-UO-TicksTarget-uk) · [de](API-UO-TicksTarget-de) · [fr](API-UO-TicksTarget-fr) · [it](API-UO-TicksTarget-it) · [es](API-UO-TicksTarget-es) · [zh-tw](API-UO-TicksTarget-zh-tw) · [ja](API-UO-TicksTarget-ja) · [ko](API-UO-TicksTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
