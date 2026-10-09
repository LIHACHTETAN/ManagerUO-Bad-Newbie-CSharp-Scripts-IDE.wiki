# remain

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks for one action stored by logger SetRec for UseRec.

## Exact syntax

```text
remain() -> Integer
```

## Parameters

No parameters.

## Returns

Integer Boolean: 1 - the saved action string is non-empty, 0 - there is no record. This is not the queue counter, the number of plays remaining, or the time. Calling UseRec does not consume a record: after calling remain, 1 remains.

## Behavior

- SetRec clears the previous entry and enables the capture of the next supported legacy command. After one capture, recording is disabled; The name and typed arguments of the action are preserved.
- remain only reads the presence of a record. There is no separate name UO.Remain in the directory: call remain().

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. Remain

Checks for one action stored by logger SetRec for UseRec. SetRec clears the previous entry and enables the capture of the next supported legacy command. After one capture, recording is disabled; The name and typed arguments of the action are preserved. remain only reads the presence of a record. There is no separate name UO.Remain in the directory: call remain().

```csharp
public int Remain() => UO.RecordedActionRemain();
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `Remain`.

Result of the external command: Integer Boolean: 1 - the saved action line is not empty, 0 - there is no record. This is not the queue counter, the number of plays remaining, or the time. Calling UseRec does not consume a record: after calling remain, 1 remains.


## Examples

### View availability

```vb
# View availability
#
# Checks for one action stored by logger SetRec for UseRec.
#
# Integer Boolean: 1 - the saved action string is non-empty, 0 - there is no record. This is not
# the queue counter, the number of plays remaining, or the time. Calling UseRec does not consume
# a record: after calling remain, 1 remains.

SUB Main()
    # There are no arguments; the saved action of this runtime is checked.
    # 1 means a non-empty record, 0 means its absence.

    # There are no arguments; the saved action of this runtime is checked.
    VAR available = remain()
    UO.Print('Recording available 1/0: ' + STR(available))
END SUB
```

**Parameter and execution notes:**

- There are no arguments; the saved action of this runtime is checked.
- 1 means a non-empty record, 0 means its absence.

### Record and repeat local object name setting

```vb
# Record and repeat local object name setting
#
# Checks for one action stored by logger SetRec for UseRec.
#
# Integer Boolean: 1 - the saved action string is non-empty, 0 - there is no record. This is not
# the queue counter, the number of plays remaining, or the time. Calling UseRec does not consume
# a record: after calling remain, 1 remains.

SUB Main()
    # SetRec clears the old action first. The next SetDefault is saved with the name saved_bag and
    # the argument backpack.
    # UseRec repeats the saved SetDefault. The recording remains available; This is not a transfer
    # of objects.

    # SetRec clears the old action first. The next SetDefault is saved with the name saved_bag and the argument backpack.
    UO.SetRec()
    UO.SetDefault('saved_bag', 'backpack')
    IF remain() = 1 THEN
        UO.UseRec()
    END IF
END SUB
```

**Parameter and execution notes:**

- SetRec clears the old action first. The next SetDefault is saved with the name saved_bag and the argument backpack.
- UseRec repeats the saved SetDefault. The recording remains available; This is not a transfer of objects.

### Reset the record and check the status before capture

```vb
# Reset the record and check the status before capture
#
# Checks for one action stored by logger SetRec for UseRec.
#
# Integer Boolean: 1 - the saved action string is non-empty, 0 - there is no record. This is not
# the queue counter, the number of plays remaining, or the time. Calling UseRec does not consume
# a record: after calling remain, 1 remains.

SUB Main()
    # Immediately after SetRec the entry line is empty.
    # available receives 0. The recorder remains turned on until the next compatible legacy command;
    # Reading remain itself does not write anything.

    # Immediately after SetRec the entry line is empty.
    UO.SetRec()
    VAR available = remain()
    UO.Print(STR(available))
END SUB
```

**Parameter and execution notes:**

- Immediately after SetRec the entry line is empty.
- available receives 0. The recorder remains turned on until the next compatible legacy command; Reading remain itself does not write anything.

---

[ru](API-remain) · [en](API-remain-en) · [uk](API-remain-uk) · [de](API-remain-de) · [fr](API-remain-fr) · [it](API-remain-it) · [es](API-remain-es) · [zh-tw](API-remain-zh-tw) · [ja](API-remain-ja) · [ko](API-remain-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
