# UO.JournalTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the timestamp field of the row at the current index without changing the selected entry.

## Exact syntax

```text
UO.JournalTimer(index:Integer) -> Integer
```

## Parameters

- `index` — Mandatory Integer is the current index: 0 means the newest row, 1 means the previous one. Indexes are shifted when messages arrive. This is not a serial, not a ID variant of the template, and not a positive result of InJournal.

## Returns

Integer - record label in milliseconds from the start of runtime, compatible with Now(). 0 for recording before starting runtime; -1 for invalid index/time. This is not the age of the recording or tenths of a second UO.Timer().

## Behavior

- Each call reads the current position. For consistent text and fields of the same record, first Journal(index), then GetFoundedText/Line*. Null values ​​may be real data.
- Family Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . The millisecond mark is an adaptation to Now() of this runtime.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. JournalTimer

Reads the timestamp field of the row at the current index without changing the selected entry.

Registered forms:
```text
UO.JournalTimer(index:Integer) -> Integer
```

Each call reads the current position. For consistent text and fields of the same record, first Journal(index), then GetFoundedText/Line*. Null values ​​may be real data.

Tested fragment C#:
```csharp
public int JournalTimer(int index) => JournalEntryTime(index);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `JournalTimer`.

Integer - record label in milliseconds from the start of runtime, compatible with Now(). 0 for recording before starting runtime; -1 for invalid index/time. This is not the age of the recording or tenths of a second UO.Timer().


## Examples

### New entry field

```vb
# New entry field
#
# Reads the timestamp field of the row at the current index without changing the selected entry.
#
# Integer - record label in milliseconds from the start of runtime, compatible with Now(). 0 for recording up to
# launch runtime; -1 for invalid index/time. This is not the age of the recording and not tenths of seconds
# UO.Timer().

SUB Main()
    # 0 is the index of the new line. The presence of a buffer is checked.
    # Integer - record label in milliseconds from the start of runtime, compatible with Now(). 0 for recording up to
    # launch runtime; -1 for invalid index/time. This is not the age of the recording and not tenths of seconds
    # UO.Timer().

    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.JournalTimer(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**Parameter and execution notes:**

- 0 is the index of the new line. The presence of a buffer is checked.
- Integer - record label in milliseconds from the start of runtime, compatible with Now(). 0 for recording before starting runtime; -1 for invalid index/time. This is not the age of the recording or tenths of a second UO.Timer().

### Previous Post Field

```vb
# Previous Post Field
#
# Reads the timestamp field of the row at the current index without changing the selected entry.
#
# Integer - record label in milliseconds from the start of runtime, compatible with Now(). 0 for recording up to
# launch runtime; -1 for invalid index/time. This is not the age of the recording and not tenths of seconds
# UO.Timer().

SUB Main()
    # 1 is the previous line, not serial=1.
    # The entry GetFoundedText/Line* selected by the search does not change.

    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.JournalTimer(1)
        UO.Print(STR(value))
    END IF
END SUB
```

**Parameter and execution notes:**

- 1 is the previous line, not serial=1.
- The entry GetFoundedText/Line* selected by the search does not change.

### Save value before next action

```vb
# Save value before next action
#
# Reads the timestamp field of the row at the current index without changing the selected entry.
#
# Integer - record label in milliseconds from the start of runtime, compatible with Now(). 0 for recording up to
# launch runtime; -1 for invalid index/time. This is not the age of the recording and not tenths of seconds
# UO.Timer().

SUB Main()
    # value copies the field at the time of the call. Waiting does not update the variable.
    # To read the current line 0 again, call the command again; it could already be someone else
    # record.

    VAR value = UO.JournalTimer(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**Parameter and execution notes:**

- value copies the field at the time of the call. Waiting does not update the variable.
- To read the current line 0 again, call the command again; this may already be another entry.

---

[ru](API-UO-JournalTimer) · [en](API-UO-JournalTimer-en) · [uk](API-UO-JournalTimer-uk) · [de](API-UO-JournalTimer-de) · [fr](API-UO-JournalTimer-fr) · [it](API-UO-JournalTimer-it) · [es](API-UO-JournalTimer-es) · [zh-tw](API-UO-JournalTimer-zh-tw) · [ja](API-UO-JournalTimer-ja) · [ko](API-UO-JournalTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
