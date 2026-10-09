# UO.UseRec

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Repeats the saved legacy command UO.

## Exact syntax

```text
UO.UseRec() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- TryDeserializeRecordedLegacyAction checks the YOKOREC1 prefix and typed arguments. No/invalid entry - local message, no action. A valid entry calls ExecuteLegacyManualAlias with the saved name and arguments.
- The replayingLegacyAction flag protects the replay from writing itself and is cleared by finally, even on error. The entry is not deleted after repeating: UseRec can be called again. Names/serial are resolved according to saved types and the current world.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.
- Recording preserves Integer, Decimal, String, recursive Array and Unit argument kinds. Other Object arguments are recorded as ToString text; their live object/handle identity is not restored by replay.
- RecordedAction is shared profile state, but recordNextLegacyAction and replayingLegacyAction are private to this InjectionApiUO instance. Only this instance records its next legacy call. Another script can clear or replay the shared saved recording without consuming this instance’s armed flag.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Repeats the saved legacy command UO.

TryDeserializeRecordedLegacyAction checks the YOKOREC1 prefix and typed arguments. No/invalid entry - local message, no action. A valid entry calls ExecuteLegacyManualAlias with the saved name and arguments.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. TryDeserializeRecordedLegacyAction

TryDeserializeRecordedLegacyAction checks the YOKOREC1 prefix and typed arguments. No/invalid entry - local message, no action. A valid entry calls ExecuteLegacyManualAlias with the saved name and arguments.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `TryDeserializeRecordedLegacyAction`.

#### 3. SerializeRecordedValue

Recording preserves Integer, Decimal, String, recursive Array and Unit argument kinds. Other Object arguments are recorded as ToString text; their live object/handle identity is not restored by replay.

Recording preserves Integer, Decimal, String, recursive Array and Unit argument kinds. Other Object arguments are recorded as ToString text; their live object/handle identity is not restored by replay.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SerializeRecordedValue`.

The replayingLegacyAction flag protects the replay from writing itself and is cleared by finally, even on error. The entry is not deleted after repeating: UseRec can be called again. Names/serial are resolved according to saved types and the current world.


## Examples

### Direct call

```vb
# Direct call
#
# Repeats the saved legacy command UO.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Repeats the saved legacy command UO.

    # Repeats the saved legacy command UO.
    UO.SetRec()
    UO.Light(15)
    UO.UseRec()
End Sub
```

**Parameter and execution notes:**

- Repeats the saved legacy command UO.

### Explicit option

```vb
# Explicit option
#
# Repeats the saved legacy command UO.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # TryDeserializeRecordedLegacyAction checks the YOKOREC1 prefix and typed arguments. No/incorrect
    # entry - local message, no action. A valid entry calls
    # ExecuteLegacyManualAlias with saved name and arguments.

    # TryDeserializeRecordedLegacyAction checks the YOKOREC1 prefix and typed arguments. No/invalid entry - local message, no action. A valid entry calls ExecuteLegacyManualAlias with the saved name and arguments.
    UO.SetRec()
    UO.Sound(0x0040)
    UO.Wait(250)
    UO.UseRec()
End Sub
```

**Parameter and execution notes:**

- TryDeserializeRecordedLegacyAction checks the YOKOREC1 prefix and typed arguments. No/invalid entry - local message, no action. A valid entry calls ExecuteLegacyManualAlias with the saved name and arguments.

### Complete helper function

```vb
# Complete helper function
#
# Repeats the saved legacy command UO.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # The replayingLegacyAction flag protects the replay from writing itself and is cleared by finally, even
    # in case of error. The entry is not deleted after repetition: UseRec can be called again. Names/serial
    # are resolved according to saved types and the current world.

    # The replayingLegacyAction flag protects the replay from writing itself and is cleared by finally, even on error. The entry is not deleted after repeating: UseRec can be called again. Names/serial are resolved according to saved types and the current world.
    UO.SetRec()
    UO.Light(15)
    UO.UseRec()
    UO.Wait(250)
    UO.UseRec()
End Sub
```

**Parameter and execution notes:**

- The replayingLegacyAction flag protects the replay from writing itself and is cleared by finally, even on error. The entry is not deleted after repeating: UseRec can be called again. Names/serial are resolved according to saved types and the current world.

---

[ru](API-UO-UseRec) · [en](API-UO-UseRec-en) · [uk](API-UO-UseRec-uk) · [de](API-UO-UseRec-de) · [fr](API-UO-UseRec-fr) · [it](API-UO-UseRec-it) · [es](API-UO-UseRec-es) · [zh-tw](API-UO-UseRec-zh-tw) · [ja](API-UO-UseRec-ja) · [ko](API-UO-UseRec-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
