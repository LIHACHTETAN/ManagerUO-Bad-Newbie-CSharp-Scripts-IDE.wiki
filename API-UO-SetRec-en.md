# UO.SetRec

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Prepares the recording of the next legacy command UO.

## Exact syntax

```text
UO.SetRec() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ExecuteLegacyManualAlias clears state.RecordedAction and sets recordNextLegacyAction=true. The next call to the same legacy-dispatcher, except SetRec/UseRec, serializes the name and arguments before executing the command, then clears the flag.
- This does not record all mouse actions, any UO getters or server events. Repeats only one command of a supported legacy-dispatcher. The old save is erased immediately.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.
- Recording preserves Integer, Decimal, String, recursive Array and Unit argument kinds. Other Object arguments are recorded as ToString text; their live object/handle identity is not restored by replay.
- RecordedAction is shared profile state, but recordNextLegacyAction and replayingLegacyAction are private to this InjectionApiUO instance. Only this instance records its next legacy call. Another script can clear or replay the shared saved recording without consuming this instance’s armed flag.
- Only SetRec() with zero arguments is registered. It immediately clears RecordedAction, so remain() returns 0 until this instance captures a subsequent legacy action; arming recording does not itself create a saved action. remain() is a read and does not consume the armed flag.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Prepares the recording of the next legacy command UO.

ExecuteLegacyManualAlias clears state.RecordedAction and sets recordNextLegacyAction=true. The next call to the same legacy-dispatcher, except SetRec/UseRec, serializes the name and arguments before executing the command, then clears the flag.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. SerializeRecordedLegacyAction

ExecuteLegacyManualAlias clears state.RecordedAction and sets recordNextLegacyAction=true. The next call to the same legacy-dispatcher, except SetRec/UseRec, serializes the name and arguments before executing the command, then clears the flag.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SerializeRecordedLegacyAction`.

#### 3. SerializeRecordedValue

Recording preserves Integer, Decimal, String, recursive Array and Unit argument kinds. Other Object arguments are recorded as ToString text; their live object/handle identity is not restored by replay.

Recording preserves Integer, Decimal, String, recursive Array and Unit argument kinds. Other Object arguments are recorded as ToString text; their live object/handle identity is not restored by replay.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SerializeRecordedValue`.

#### 4. RecordedActionRemain

Only SetRec() with zero arguments is registered. It immediately clears RecordedAction, so remain() returns 0 until this instance captures a subsequent legacy action; arming recording does not itself create a saved action. remain() is a read and does not consume the armed flag.

Only SetRec() with zero arguments is registered. It immediately clears RecordedAction, so remain() returns 0 until this instance captures a subsequent legacy action; arming recording does not itself create a saved action. remain() is a read and does not consume the armed flag.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `RecordedActionRemain`.

This does not record all mouse actions, any UO getters or server events. Repeats only one command of a supported legacy-dispatcher. The old save is erased immediately.


## Examples

### Direct call

```vb
# Direct call
#
# Prepares the recording of the next legacy command UO.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Prepares the recording of the next legacy command UO.

    # Prepares the recording of the next legacy command UO.
    UO.SetRec()
    UO.Light(15)
End Sub
```

**Parameter and execution notes:**

- Prepares the recording of the next legacy command UO.

### Explicit option

```vb
# Explicit option
#
# Prepares the recording of the next legacy command UO.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # ExecuteLegacyManualAlias clears state.RecordedAction and sets recordNextLegacyAction=true.
    # The next call to the same legacy-dispatcher, except SetRec/UseRec, serializes the name and arguments to
    # executes the command, then clears the flag.

    # ExecuteLegacyManualAlias clears state.RecordedAction and sets recordNextLegacyAction=true. The next call to the same legacy-dispatcher, except SetRec/UseRec, serializes the name and arguments before executing the command, then clears the flag.
    UO.SetRec()
    UO.Sound(0x0040)
    UO.UseRec()
End Sub
```

**Parameter and execution notes:**

- ExecuteLegacyManualAlias clears state.RecordedAction and sets recordNextLegacyAction=true. The next call to the same legacy-dispatcher, except SetRec/UseRec, serializes the name and arguments before executing the command, then clears the flag.

### Complete helper function

```vb
# Complete helper function
#
# Prepares the recording of the next legacy command UO.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # This does not record all mouse actions, any UO getters or server events. Repeats only
    # one command supported by legacy-dispatcher. The old save is erased immediately.

    # This does not record all mouse actions, any UO getters or server events. Repeats only one command of a supported legacy-dispatcher. The old save is erased immediately.
    UO.SetRec()
    UO.TextPrint("This is not a legacy recording route")
    UO.Light(15)
    UO.UseRec()
End Sub
```

**Parameter and execution notes:**

- This does not record all mouse actions, any UO getters or server events. Repeats only one command of a supported legacy-dispatcher. The old save is erased immediately.

---

[ru](API-UO-SetRec) · [en](API-UO-SetRec-en) · [uk](API-UO-SetRec-uk) · [de](API-UO-SetRec-de) · [fr](API-UO-SetRec-fr) · [it](API-UO-SetRec-it) · [es](API-UO-SetRec-es) · [zh-tw](API-UO-SetRec-zh-tw) · [ja](API-UO-SetRec-ja) · [ko](API-UO-SetRec-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
