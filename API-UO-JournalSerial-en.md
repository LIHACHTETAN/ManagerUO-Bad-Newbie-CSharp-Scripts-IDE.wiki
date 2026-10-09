# UO.JournalSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the serial field of the row at the current index without changing the selected entry.

## Exact syntax

```text
UO.JournalSerial(index:Integer) -> String
```

## Parameters

- `index` — Mandatory Integer is the current index: 0 means the newest row, 1 means the previous one. Indexes are shifted when messages arrive. This is not a serial, not a ID variant of the template, and not a positive result of InJournal.

## Returns

String - serial by the author as 0x00001234; if the index 0x00000000 is incorrect.

## Behavior

- Each call reads the current position. For consistent text and fields of the same record, first Journal(index), then GetFoundedText/Line*. Null values ​​may be real data.
- Family Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . The millisecond mark is an adaptation to Now() of this runtime.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. JournalSerial

Reads the serial field of the row at the current index without changing the selected entry.

Registered forms:
```text
UO.JournalSerial(index:Integer) -> String
```

Each call reads the current position. For consistent text and fields of the same record, first Journal(index), then GetFoundedText/Line*. Null values ​​may be real data.

Tested fragment C#:
```csharp
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `JournalSerial`.

#### 2. JournalSerial

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Family Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633. The millisecond mark is an adaptation to Now() of this runtime.

Verified fragment C#:
```csharp
public string JournalSerial(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Serial:X8}" : "0x00000000";
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `JournalSerial`.

String - serial by the author as 0x00001234; if the index 0x00000000 is incorrect.


## Examples

### New entry field

```vb
# New entry field
#
# Reads the serial field of the row at the current index without changing the selected entry.
#
# String - serial by the author as 0x00001234; if the index 0x00000000 is incorrect.

SUB Main()
    # 0 is the index of the new line. The presence of a buffer is checked.
    # String - serial by the author as 0x00001234; if the index 0x00000000 is incorrect.

    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.JournalSerial(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**Parameter and execution notes:**

- 0 is the index of the new line. The presence of a buffer is checked.
- String - serial by the author as 0x00001234; if the index 0x00000000 is incorrect.

### Previous Post Field

```vb
# Previous Post Field
#
# Reads the serial field of the row at the current index without changing the selected entry.
#
# String - serial by the author as 0x00001234; if the index 0x00000000 is incorrect.

SUB Main()
    # 1 is the previous line, not serial=1.
    # The entry GetFoundedText/Line* selected by the search does not change.

    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.JournalSerial(1)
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
# Reads the serial field of the row at the current index without changing the selected entry.
#
# String - serial by the author as 0x00001234; if the index 0x00000000 is incorrect.

SUB Main()
    # value copies the field at the time of the call. Waiting does not update the variable.
    # To read the current line 0 again, call the command again; it could already be someone else
    # record.

    VAR value = UO.JournalSerial(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**Parameter and execution notes:**

- value copies the field at the time of the call. Waiting does not update the variable.
- To read the current line 0 again, call the command again; this may already be another entry.

---

[ru](API-UO-JournalSerial) · [en](API-UO-JournalSerial-en) · [uk](API-UO-JournalSerial-uk) · [de](API-UO-JournalSerial-de) · [fr](API-UO-JournalSerial-fr) · [it](API-UO-JournalSerial-it) · [es](API-UO-JournalSerial-es) · [zh-tw](API-UO-JournalSerial-zh-tw) · [ja](API-UO-JournalSerial-ja) · [ko](API-UO-JournalSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
