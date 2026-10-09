# UO.LineID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns the numeric serial of the author of the selected journal entry.

## Exact syntax

```text
UO.LineID() -> Any
```

## Parameters

No parameters.

## Returns

Integer - 32-bit serial author. No choice - 0. The most significant bit may result in a negative number due to signed Integer; GetFoundedTextSerial retains the full hex representation. This is not graphic/type.

## Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- Getter does not run the search and does not select the newest row. Null/empty values ​​may be valid data; consider the search result.
- Primary directory: 

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Returns the numeric serial of the author of the selected journal entry.

Registered forms:
```text
UO.LineID() -> Any
```

Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.

Tested fragment C#:
```csharp
case "lineid": return new InjectionValue(selectedJournalEntry?.Serial ?? 0);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Integer - 32-bit serial author. No choice - 0. The most significant bit may result in a negative number due to signed Integer; GetFoundedTextSerial retains the full hex representation. This is not graphic/type.


## Examples

### Read field after search

```vb
# Read field after search
#
# Returns the numeric serial of the author of the selected journal entry.
#
# Integer - 32-bit serial of the author. No choice - 0. The most significant bit can give a negative number
# due to signed Integer; GetFoundedTextSerial retains the full hex representation. This is not
# graphic/type.

SUB Main()
    # notice is an example of the searched text. Getter is called without parameters only after successful
    # search.
    # Integer - 32-bit serial of the author. No choice - 0. The most significant bit can give a negative number
    # due to signed Integer; GetFoundedTextSerial retains the full hex representation. This is not
    # graphic/type.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineID()
        UO.Print('Speaker serial: ' + STR(value))
    END IF
END SUB
```

**Parameter and execution notes:**

- notice is an example of the searched text. Getter is called without parameters only after a successful search.
- Integer - 32-bit serial author. No choice - 0. The most significant bit may result in a negative number due to signed Integer; GetFoundedTextSerial retains the full hex representation. This is not graphic/type.

### Read field of a specific line

```vb
# Read field of a specific line
#
# Returns the numeric serial of the author of the selected journal entry.
#
# Integer - 32-bit serial of the author. No choice - 0. The most significant bit can give a negative number
# due to signed Integer; GetFoundedTextSerial retains the full hex representation. This is not
# graphic/type.

SUB Main()
    # Journal(0) selects a new entry. index and value are read before Print.
    # The index check allows you to distinguish between the absence of a record and a valid null or empty field.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineID()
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
# Returns the numeric serial of the author of the selected journal entry.
#
# Integer - 32-bit serial of the author. No choice - 0. The most significant bit can give a negative number
# due to signed Integer; GetFoundedTextSerial retains the full hex representation. This is not
# graphic/type.

SUB Main()
    # The first search selects success, the second replaces or resets the selection. saved already contains a copy
    # the required field.
    # The saved VAR does not change with a new search, clearing or receiving messages.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineID()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Parameter and execution notes:**

- The first search selects success, the second replaces or resets the selection. saved already contains a copy of the required field.
- The saved VAR does not change with a new search, clearing or receiving messages.

---

[ru](API-UO-LineID) · [en](API-UO-LineID-en) · [uk](API-UO-LineID-uk) · [de](API-UO-LineID-de) · [fr](API-UO-LineID-fr) · [it](API-UO-LineID-it) · [es](API-UO-LineID-es) · [zh-tw](API-UO-LineID-zh-tw) · [ja](API-UO-LineID-ja) · [ko](API-UO-LineID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
