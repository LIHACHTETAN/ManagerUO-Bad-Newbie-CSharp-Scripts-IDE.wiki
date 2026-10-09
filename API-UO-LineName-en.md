# UO.LineName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns the author name of the selected journal entry.

## Exact syntax

```text
UO.LineName() -> Any
```

## Parameters

No parameters.

## Returns

String - the name of the author of the selected entry, for example System or the name of the character; empty string with no selection/no name. A name does not guarantee a character's uniqueness.

## Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- Getter does not run the search and does not select the newest row. Null/empty values ​​may be valid data; consider the search result.
- Primary directory: 

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Returns the author name of the selected journal entry.

Registered forms:
```text
UO.LineName() -> Any
```

Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.

Tested fragment C#:
```csharp
case "linename": return new InjectionValue(selectedJournalEntry?.Name ?? string.Empty);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

String - the name of the author of the selected entry, for example System or the name of the character; empty string with no selection/no name. A name does not guarantee a character's uniqueness.


## Examples

### Read field after search

```vb
# Read field after search
#
# Returns the author name of the selected journal entry.
#
# String - the name of the author of the selected entry, for example System or the name of the character; empty line without
# choice/no name. A name does not guarantee a character's uniqueness.

SUB Main()
    # notice is an example of the searched text. Getter is called without parameters only after successful
    # search.
    # String - the name of the author of the selected entry, for example System or the name of the character; empty line without
    # choice/no name. A name does not guarantee a character's uniqueness.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineName()
        UO.Print('Speaker: ' + STR(value))
    END IF
END SUB
```

**Parameter and execution notes:**

- notice is an example of the searched text. Getter is called without parameters only after a successful search.
- String - the name of the author of the selected entry, for example System or the name of the character; empty string with no selection/no name. A name does not guarantee a character's uniqueness.

### Read field of a specific line

```vb
# Read field of a specific line
#
# Returns the author name of the selected journal entry.
#
# String - the name of the author of the selected entry, for example System or the name of the character; empty line without
# choice/no name. A name does not guarantee a character's uniqueness.

SUB Main()
    # Journal(0) selects a new entry. index and value are read before Print.
    # The index check allows you to distinguish between the absence of a record and a valid null or empty field.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineName()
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
# Returns the author name of the selected journal entry.
#
# String - the name of the author of the selected entry, for example System or the name of the character; empty line without
# choice/no name. A name does not guarantee a character's uniqueness.

SUB Main()
    # The first search selects success, the second replaces or resets the selection. saved already contains a copy
    # the required field.
    # The saved VAR does not change with a new search, clearing or receiving messages.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineName()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Parameter and execution notes:**

- The first search selects success, the second replaces or resets the selection. saved already contains a copy of the required field.
- The saved VAR does not change with a new search, clearing or receiving messages.

---

[ru](API-UO-LineName) · [en](API-UO-LineName-en) · [uk](API-UO-LineName-uk) · [de](API-UO-LineName-de) · [fr](API-UO-LineName-fr) · [it](API-UO-LineName-it) · [es](API-UO-LineName-es) · [zh-tw](API-UO-LineName-zh-tw) · [ja](API-UO-LineName-ja) · [ko](API-UO-LineName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
