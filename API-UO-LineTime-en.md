# UO.LineTime

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns the calendar timestamp of the selected log entry.

## Exact syntax

```text
UO.LineTime() -> Any
```

## Parameters

No parameters.

## Returns

Decimal — OLE Automation Date, number of days from 30.12.1899, the fractional part specifies the time of day. No choice 0. This is not milliseconds Now() and not the whole Unix timestamp. The difference of two such marks is multiplied by 86400000 for milliseconds.

## Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- Getter does not run the search and does not select the newest row. Null/empty values ​​may be valid data; consider the search result.
- Primary directory: 

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Returns the calendar timestamp of the selected log entry.

Registered forms:
```text
UO.LineTime() -> Any
```

Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.

Tested fragment C#:
```csharp
case "linetime": return new InjectionValue(selectedJournalEntry?.Timestamp ?? 0d);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Decimal — OLE Automation Date, number of days from 30.12.1899, the fractional part specifies the time of day. No choice 0. This is not milliseconds Now() and not the whole Unix timestamp. The difference of two such marks is multiplied by 86400000 for milliseconds.


## Examples

### Read field after search

```vb
# Read field after search
#
# Returns the calendar timestamp of the selected log entry.
#
# Decimal — OLE Automation Date, the number of days from 30.12.1899, the fractional part specifies the time of day. Without
# select 0. This is not milliseconds Now() and not the whole Unix timestamp. The difference between two such marks
# multiplied by 86400000 for milliseconds.

SUB Main()
    # notice is an example of the searched text. Getter is called without parameters only after successful
    # search.
    # Decimal — OLE Automation Date, the number of days from 30.12.1899, the fractional part specifies the time of day. Without
    # select 0. This is not milliseconds Now() and not the whole Unix timestamp. The difference between two such marks
    # multiplied by 86400000 for milliseconds.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineTime()
        UO.Print('OLE date: ' + STR(value))
    END IF
END SUB
```

**Parameter and execution notes:**

- notice is an example of the searched text. Getter is called without parameters only after a successful search.
- Decimal — OLE Automation Date, number of days from 30.12.1899, the fractional part specifies the time of day. No choice 0. This is not milliseconds Now() and not the whole Unix timestamp. The difference of two such marks is multiplied by 86400000 for milliseconds.

### Read field of a specific line

```vb
# Read field of a specific line
#
# Returns the calendar timestamp of the selected log entry.
#
# Decimal — OLE Automation Date, the number of days from 30.12.1899, the fractional part specifies the time of day. Without
# select 0. This is not milliseconds Now() and not the whole Unix timestamp. The difference between two such marks
# multiplied by 86400000 for milliseconds.

SUB Main()
    # Journal(0) selects a new entry. index and value are read before Print.
    # The index check allows you to distinguish between the absence of a record and a valid null or empty field.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineTime()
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
# Returns the calendar timestamp of the selected log entry.
#
# Decimal — OLE Automation Date, the number of days from 30.12.1899, the fractional part specifies the time of day. Without
# select 0. This is not milliseconds Now() and not the whole Unix timestamp. The difference between two such marks
# multiplied by 86400000 for milliseconds.

SUB Main()
    # The first search selects success, the second replaces or resets the selection. saved already contains a copy
    # the required field.
    # The saved VAR does not change with a new search, clearing or receiving messages.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineTime()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Parameter and execution notes:**

- The first search selects success, the second replaces or resets the selection. saved already contains a copy of the required field.
- The saved VAR does not change with a new search, clearing or receiving messages.

---

[ru](API-UO-LineTime) · [en](API-UO-LineTime-en) · [uk](API-UO-LineTime-uk) · [de](API-UO-LineTime-de) · [fr](API-UO-LineTime-fr) · [it](API-UO-LineTime-it) · [es](API-UO-LineTime-es) · [zh-tw](API-UO-LineTime-zh-tw) · [ja](API-UO-LineTime-ja) · [ko](API-UO-LineTime-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
