# UO.Journal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the text of the line at the current index and selects this entry for GetFoundedText/Line*.

## Exact syntax

```text
UO.Journal(StringIndex:Any) -> Any
UO.Journal(index:Integer) -> String
```

## Parameters

- `index` — Mandatory Integer is the current index: 0 means the newest row, 1 means the previous one. Indexes are shifted when messages arrive. This is not a serial, not a ID variant of the template, and not a positive result of InJournal.
- `StringIndex` — Mandatory Integer is the current index: 0 means the newest row, 1 means the previous one. Indexes are shifted when messages arrive. This is not a serial, not a ID variant of the template, and not a positive result of InJournal.

## Returns

String - text of the line, or an empty line if the index is incorrect/the journal is empty. An existing row can also have empty text: after reading LineIndex >= 0 confirms that the entry has been selected. It's not the number of lines.

## Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- Direct reading resets ID alternatives; GetFoundedTextID/FoundedParamId after it give 0. Journal itself does not recalculate LineCount.
- Primary directories: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. GetJournalText

Reads the text of a line at the current index and selects this entry for GetFoundedText/Line*.

Registered forms:
```text
UO.Journal(index:Integer) -> String
UO.Journal(StringIndex:Any) -> Any
```

Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.

Tested fragment C#:
```csharp
public string GetJournalText(int index)
        {
            SelectJournalEntry(ReadJournalSnapshot(index));
            return selectedJournalEntry?.Text ?? string.Empty;
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetJournalText`.

#### 2. ExecuteClientApiCompatibility

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Direct reading resets ID alternatives; GetFoundedTextID/FoundedParamId after it give 0. Journal itself does not recalculate LineCount.

Tested fragment C#:
```csharp
case "journal": return new InjectionValue(GetJournalText(Arg(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

String - text of the line, or an empty line if the index is incorrect/the journal is empty. An existing row can also have empty text: after reading LineIndex >= 0 confirms that the entry has been selected. It's not the number of lines.


## Examples

### The last line and its author

```vb
# The last line and its author
#
# Reads the text of the line at the current index and selects this entry for GetFoundedText/Line*.
#
# String - text of the line, or an empty line if the index is incorrect/the journal is empty. The existing
# line, the text can also be empty: after reading LineIndex >= 0 confirms that the entry was
# selected. It's not the number of lines.

SUB Main()
    # 0 is the newest line. First, the text and author are read, then the result is displayed.
    # Print can add a message; saved text/author refer to the previously selected entry.

    VAR text = UO.Journal(0)
    VAR author = UO.LineName()
    UO.Print(author + ': ' + text)
END SUB
```

**Parameter and execution notes:**

- 0 is the newest line. First, the text and author are read, then the result is displayed.
- Print can add a message; saved text/author refer to the previously selected entry.

### Previous line if it exists

```vb
# Previous line if it exists
#
# Reads the text of the line at the current index and selects this entry for GetFoundedText/Line*.
#
# String - text of the line, or an empty line if the index is incorrect/the journal is empty. The existing
# line, the text can also be empty: after reading LineIndex >= 0 confirms that the entry was
# selected. It's not the number of lines.

SUB Main()
    # 1 is the previous entry, HighJournal is the maximum available index.
    # The log may change between calls. For already found row data use
    # GetFoundedText.

    IF UO.HighJournal() >= 1 THEN
        VAR text = UO.Journal(1)
        UO.Print(text)
    END IF
END SUB
```

**Parameter and execution notes:**

- 1 is the previous entry, HighJournal is the maximum available index.
- The log may change between calls. For row data that has already been found, use GetFoundedText.

### Distinguish between empty text and no line

```vb
# Distinguish between empty text and no line
#
# Reads the text of the line at the current index and selects this entry for GetFoundedText/Line*.
#
# String - text of the line, or an empty line if the index is incorrect/the journal is empty. The existing
# line, the text can also be empty: after reading LineIndex >= 0 confirms that the entry was
# selected. It's not the number of lines.

SUB Main()
    # LineIndex=-1 means the selected entry is missing/deleted. Len(text)=0 in itself does not do this
    # means.
    # Store the test result until the diagnostic output is added to the log.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    IF index < 0 THEN
        UO.Print('No record')
    ELSE
        UO.Print('Text length: ' + STR(Len(text)))
    END IF
END SUB
```

**Parameter and execution notes:**

- LineIndex=-1 means the selected entry is missing/deleted. Len(text)=0 in itself does not mean this.
- Store the test result until the diagnostic output is added to the log.

---

[ru](API-UO-Journal) · [en](API-UO-Journal-en) · [uk](API-UO-Journal-uk) · [de](API-UO-Journal-de) · [fr](API-UO-Journal-fr) · [it](API-UO-Journal-it) · [es](API-UO-Journal-es) · [zh-tw](API-UO-Journal-zh-tw) · [ja](API-UO-Journal-ja) · [ko](API-UO-Journal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
