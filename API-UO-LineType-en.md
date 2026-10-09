# UO.LineType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns the text category of the selected log entry.

## Exact syntax

```text
UO.LineType() -> Any
```

## Parameters

No parameters.

## Returns

Integer - customer category TextType: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. No choice 0. This is a display category, not serial, not graphic, and not MessageType.

## Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- Getter does not run the search and does not select the newest row. Null/empty values ​​may be valid data; consider the search result.
- Primary directory: 

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Returns the text category of the selected log entry.

Registered forms:
```text
UO.LineType() -> Any
```

Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.

Tested fragment C#:
```csharp
case "linetype": return new InjectionValue(selectedJournalEntry?.TextType ?? 0);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Integer - customer category TextType: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. No choice 0. This is a display category, not serial, not graphic, and not MessageType.


## Examples

### Read field after search

```vb
# Read field after search
#
# Returns the text category of the selected log entry.
#
# Integer - client category TextType: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. No choice
# 0. This is a display category, not serial, not graphic, and not MessageType.

SUB Main()
    # notice is an example of the searched text. Getter is called without parameters only after successful
    # search.
    # Integer - client category TextType: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. No choice
    # 0. This is a display category, not serial, not graphic, and not MessageType.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineType()
        UO.Print('Text category: ' + STR(value))
    END IF
END SUB
```

**Parameter and execution notes:**

- notice is an example of the searched text. Getter is called without parameters only after a successful search.
- Integer - customer category TextType: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. No choice 0. This is a display category, not serial, not graphic, and not MessageType.

### Read field of a specific line

```vb
# Read field of a specific line
#
# Returns the text category of the selected log entry.
#
# Integer - client category TextType: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. No choice
# 0. This is a display category, not serial, not graphic, and not MessageType.

SUB Main()
    # Journal(0) selects a new entry. index and value are read before Print.
    # The index check allows you to distinguish between the absence of a record and a valid null or empty field.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineType()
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
# Returns the text category of the selected log entry.
#
# Integer - client category TextType: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. No choice
# 0. This is a display category, not serial, not graphic, and not MessageType.

SUB Main()
    # The first search selects success, the second replaces or resets the selection. saved already contains a copy
    # the required field.
    # The saved VAR does not change with a new search, clearing or receiving messages.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineType()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Parameter and execution notes:**

- The first search selects success, the second replaces or resets the selection. saved already contains a copy of the required field.
- The saved VAR does not change with a new search, clearing or receiving messages.

---

[ru](API-UO-LineType) · [en](API-UO-LineType-en) · [uk](API-UO-LineType-uk) · [de](API-UO-LineType-de) · [fr](API-UO-LineType-fr) · [it](API-UO-LineType-it) · [es](API-UO-LineType-es) · [zh-tw](API-UO-LineType-zh-tw) · [ja](API-UO-LineType-ja) · [ko](API-UO-LineType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
