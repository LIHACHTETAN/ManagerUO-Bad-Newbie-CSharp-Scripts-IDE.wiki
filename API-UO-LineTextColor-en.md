# UO.LineTextColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns the numeric color of the selected log entry.

## Exact syntax

```text
UO.LineTextColor() -> Any
```

## Parameters

No parameters.

## Returns

Integer — UO hue of the selected record (0…65535); without selecting 0. Zero is acceptable as a color. This is not RGB and not ID of the author.

## Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- Getter does not run the search and does not select the newest row. Null/empty values ​​may be valid data; consider the search result.
- Primary directory: 

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Returns the numeric color of the selected log entry.

Registered forms:
```text
UO.LineTextColor() -> Any
```

Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.

Tested fragment C#:
```csharp
case "linetextcolor":
                    return new InjectionValue(selectedJournalEntry?.Color ?? 0);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Integer — UO hue of the selected record (0…65535); without selecting 0. Zero is acceptable as a color. This is not RGB and not ID of the author.


## Examples

### Read field after search

```vb
# Read field after search
#
# Returns the numeric color of the selected log entry.
#
# Integer — UO hue of the selected record (0…65535); without selecting 0. Zero is acceptable as a color. This is not RGB
# and not ID the author.

SUB Main()
    # notice is an example of the searched text. Getter is called without parameters only after successful
    # search.
    # Integer — UO hue of the selected record (0…65535); without selecting 0. Zero is acceptable as a color. This is not RGB
    # and not ID the author.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineTextColor()
        UO.Print('Hue: ' + STR(value))
    END IF
END SUB
```

**Parameter and execution notes:**

- notice is an example of the searched text. Getter is called without parameters only after a successful search.
- Integer — UO hue of the selected record (0…65535); without selecting 0. Zero is acceptable as a color. This is not RGB and not ID of the author.

### Read field of a specific line

```vb
# Read field of a specific line
#
# Returns the numeric color of the selected log entry.
#
# Integer — UO hue of the selected record (0…65535); without selecting 0. Zero is acceptable as a color. This is not RGB
# and not ID the author.

SUB Main()
    # Journal(0) selects a new entry. index and value are read before Print.
    # The index check allows you to distinguish between the absence of a record and a valid null or empty field.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineTextColor()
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
# Returns the numeric color of the selected log entry.
#
# Integer — UO hue of the selected record (0…65535); without selecting 0. Zero is acceptable as a color. This is not RGB
# and not ID the author.

SUB Main()
    # The first search selects success, the second replaces or resets the selection. saved already contains a copy
    # the required field.
    # The saved VAR does not change with a new search, clearing or receiving messages.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineTextColor()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Parameter and execution notes:**

- The first search selects success, the second replaces or resets the selection. saved already contains a copy of the required field.
- The saved VAR does not change with a new search, clearing or receiving messages.

---

[ru](API-UO-LineTextColor) · [en](API-UO-LineTextColor-en) · [uk](API-UO-LineTextColor-uk) · [de](API-UO-LineTextColor-de) · [fr](API-UO-LineTextColor-fr) · [it](API-UO-LineTextColor-it) · [es](API-UO-LineTextColor-es) · [zh-tw](API-UO-LineTextColor-zh-tw) · [ja](API-UO-LineTextColor-ja) · [ko](API-UO-LineTextColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
