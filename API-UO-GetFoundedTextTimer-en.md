# UO.GetFoundedTextTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns the millisecond timestamp of the selected log entry.

## Exact syntax

```text
UO.GetFoundedTextTimer() -> Integer
```

## Parameters

No parameters.

## Returns

Integer — recording moment in milliseconds from the beginning of runtime, compatible with Now(). Entries before the start give 0. No choice also 0; an incorrect calendar mark gives -1. This is not past time and not tenths of a second UO.Timer().

## Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- Getter does not run the search and does not select the newest row. Null/empty values ​​may be valid data; consider the search result.
- Primary directory: https://forum.yoko.com.ua/viewtopic.php?p=27633.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetFoundedTextTimer

Returns the millisecond timestamp of the selected log entry. Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex returns -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection. Getter does not run a search and does not select the newest row. Null/empty values ​​may be valid data; consider the search result. Primary directory: https://forum.yoko.com.ua/viewtopic.php?p=27633.

```csharp
public int GetFoundedTextTimer() => selectedJournalEntry != null ? JournalEntryTime(selectedJournalEntry.Timestamp) : 0;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetFoundedTextTimer`.

Result of the external command: Integer - recording moment in milliseconds from the beginning of runtime, compatible with Now(). Entries before the start give 0. No choice also 0; an incorrect calendar mark gives -1. This is not past time and not tenths of a second UO.Timer().


## Examples

### Read field after search

```vb
# Read field after search
#
# Returns the millisecond timestamp of the selected log entry.
#
# Integer — recording moment in milliseconds from the beginning of runtime, compatible with
# Now(). Entries before the start give 0. No choice also 0; an incorrect calendar mark gives -1.
# This is not past time and not tenths of a second UO.Timer().

SUB Main()
    # notice is an example of the searched text. Getter is called without parameters only after a
    # successful search.
    # Integer — recording moment in milliseconds from the beginning of runtime, compatible with
    # Now(). Entries before the start give 0. No choice also 0; an incorrect calendar mark gives -1.
    # This is not past time and not tenths of a second UO.Timer().

    # notice is an example of the searched text. Getter is called without parameters only after a successful search.
    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.GetFoundedTextTimer()
        UO.Print('Timestamp ms: ' + STR(value))
    END IF
END SUB
```

**Parameter and execution notes:**

- notice is an example of the searched text. Getter is called without parameters only after a successful search.
- Integer — recording moment in milliseconds from the beginning of runtime, compatible with Now(). Entries before the start give 0. No choice also 0; an incorrect calendar mark gives -1. This is not past time and not tenths of a second UO.Timer().

### Read field of a specific line

```vb
# Read field of a specific line
#
# Returns the millisecond timestamp of the selected log entry.
#
# Integer — recording moment in milliseconds from the beginning of runtime, compatible with
# Now(). Entries before the start give 0. No choice also 0; an incorrect calendar mark gives -1.
# This is not past time and not tenths of a second UO.Timer().

SUB Main()
    # Journal(0) selects a new entry. index and value are read before Print.
    # The index check allows you to distinguish between the absence of a record and a valid null or
    # empty field.

    # Journal(0) selects a new entry. index and value are read before Print.
    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.GetFoundedTextTimer()
    IF index >= 0 THEN
        UO.Print(STR(value))
    END IF
END SUB
```

**Parameter and execution notes:**

- Journal(0) selects a new entry. index and value are read before Print.
- The index check allows you to distinguish between the absence of a record and a valid null or empty field.

### Save field before next search

```vb
# Save field before next search
#
# Returns the millisecond timestamp of the selected log entry.
#
# Integer — recording moment in milliseconds from the beginning of runtime, compatible with
# Now(). Entries before the start give 0. No choice also 0; an incorrect calendar mark gives -1.
# This is not past time and not tenths of a second UO.Timer().

SUB Main()
    # The first search selects success, the second replaces or resets the selection. saved already
    # contains a copy of the required field.
    # The saved VAR does not change with a new search, clearing or receiving messages.

    # The first search selects success, the second replaces or resets the selection. saved already contains a copy of the required field.
    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedTextTimer()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Parameter and execution notes:**

- The first search selects success, the second replaces or resets the selection. saved already contains a copy of the required field.
- The saved VAR does not change with a new search, clearing or receiving messages.

---

[ru](API-UO-GetFoundedTextTimer) · [en](API-UO-GetFoundedTextTimer-en) · [uk](API-UO-GetFoundedTextTimer-uk) · [de](API-UO-GetFoundedTextTimer-de) · [fr](API-UO-GetFoundedTextTimer-fr) · [it](API-UO-GetFoundedTextTimer-it) · [es](API-UO-GetFoundedTextTimer-es) · [zh-tw](API-UO-GetFoundedTextTimer-zh-tw) · [ja](API-UO-GetFoundedTextTimer-ja) · [ko](API-UO-GetFoundedTextTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
