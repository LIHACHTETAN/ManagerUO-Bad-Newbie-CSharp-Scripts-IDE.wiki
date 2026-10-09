# UO.LastStepQUsedDoor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads or manually changes the mark of the door opening attempt with the last command StepQ.

## Exact syntax

```text
UO.LastStepQUsedDoor() -> Any
UO.LastStepQUsedDoor(value:Any) -> Any
```

## Parameters

- `value` — Optional integer. Exactly this number is stored with the argument; without an argument, the read is performed.

## Returns

Integer — saved mark. The usual StepQ resets it to 0 and, when moveOpenDoor is enabled, writes the result of TryOpenDoorForStep: 1 if an attempt is detected, 0 otherwise. The manual form allows other numbers. This is not a serial door or a confirmation of its opening.

## Behavior

- The check does not read the door status from the server. The fallback call OpenDoor does not change the zero mark.
- If StepQ fails early due to connection/endurance, the reset is not yet performed, so the previous value may remain.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Reads or manually changes the mark of the attempt to open the door with the last command StepQ.

Registered forms:
```text
UO.LastStepQUsedDoor() -> Any
UO.LastStepQUsedDoor(value:Any) -> Any
```

The check does not read the door status from the server. The backup call OpenDoor does not change the zero mark.

Tested fragment C#:
```csharp
case "laststepquseddoor":
                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);
                    return new InjectionValue(state.LastStepUsedDoor);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Integer — saved mark. The usual StepQ resets it to 0 and, when moveOpenDoor is enabled, writes the result of TryOpenDoorForStep: 1 if an attempt is detected, 0 otherwise. The manual form allows other numbers. This is not a serial door or a confirmation of its opening.


## Examples

### Read mark

```vb
# Read mark
#
# Reads or manually changes the mark of the door opening attempt with the last command StepQ.
#
# Integer — saved mark. The usual StepQ resets it to 0 and when moveOpenDoor is turned on
# writes the result TryOpenDoorForStep: 1 if an attempt is detected, 0 otherwise. Manual form
# allows other numbers. This is not a serial door or confirmation of its opening.

SUB Main()
    # Without arguments, the stored number is read.
    # Do not use it as ID for UseObject.

    UO.Print(STR(UO.LastStepQUsedDoor()))
END SUB
```

**Parameter and execution notes:**

- Without arguments, the stored number is read.
- Do not use it as ID for UseObject.

### Reset before attempting a step

```vb
# Reset before attempting a step
#
# Reads or manually changes the mark of the door opening attempt with the last command StepQ.
#
# Integer — saved mark. The usual StepQ resets it to 0 and when moveOpenDoor is turned on
# writes the result TryOpenDoorForStep: 1 if an attempt is detected, 0 otherwise. Manual form
# allows other numbers. This is not a serial door or confirmation of its opening.

SUB Main()
    # value=0 clears the previous mark. direction=2 - E; run=FALSE.
    # The result StepQ and the door mark have different meanings.

    UO.LastStepQUsedDoor(0)
    VAR status = UO.StepQ(2, FALSE)
    UO.Print(STR(UO.LastStepQUsedDoor()))
END SUB
```

**Parameter and execution notes:**

- value=0 clears the previous mark. direction=2 - E; run=FALSE.
- The result StepQ and the door mark have different meanings.

### Save and restore mark

```vb
# Save and restore mark
#
# Reads or manually changes the mark of the door opening attempt with the last command StepQ.
#
# Integer — saved mark. The usual StepQ resets it to 0 and when moveOpenDoor is turned on
# writes the result TryOpenDoorForStep: 1 if an attempt is detected, 0 otherwise. Manual form
# allows other numbers. This is not a serial door or confirmation of its opening.

SUB Main()
    # previous — saved value.
    # Manual recovery does not perform any action on the door.

    VAR previous = UO.LastStepQUsedDoor()
    UO.LastStepQUsedDoor(0)
    UO.Print(STR(UO.LastStepQUsedDoor()))
    UO.LastStepQUsedDoor(previous)
END SUB
```

**Parameter and execution notes:**

- previous — saved value.
- Manual recovery does not perform any action on the door.

---

[ru](API-UO-LastStepQUsedDoor) · [en](API-UO-LastStepQUsedDoor-en) · [uk](API-UO-LastStepQUsedDoor-uk) · [de](API-UO-LastStepQUsedDoor-de) · [fr](API-UO-LastStepQUsedDoor-fr) · [it](API-UO-LastStepQUsedDoor-it) · [es](API-UO-LastStepQUsedDoor-es) · [zh-tw](API-UO-LastStepQUsedDoor-zh-tw) · [ja](API-UO-LastStepQUsedDoor-ja) · [ko](API-UO-LastStepQUsedDoor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
