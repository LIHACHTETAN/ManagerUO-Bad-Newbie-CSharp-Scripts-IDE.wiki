# UO.GetJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the text of the line at the current index and selects this entry for GetFoundedText/Line*.

## Exact syntax

```text
UO.GetJournal(index:Integer) -> String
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

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetJournalText

Reads the text of the line at the current index and selects this entry for GetFoundedText/Line*. Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection. Direct reading resets ID alternatives; GetFoundedTextID/FoundedParamId after it give 0. Journal itself does not recalculate LineCount. Primary directories: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

```csharp
public string GetJournalText(int index)
        {
            SelectJournalEntry(ReadJournalSnapshot(index));
            return selectedJournalEntry?.Text ?? string.Empty;
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetJournalText`.

Result of the external command: String - text of the line, or an empty line if the index is incorrect / empty log. An existing row can also have empty text: after reading LineIndex >= 0 confirms that the entry has been selected. It's not the number of lines.


## Examples

### The last line and its author

```vb
# The last line and its author
#
# Reads the text of the line at the current index and selects this entry for
# GetFoundedText/Line*.
#
# String - text of the line, or an empty line if the index is incorrect/the journal is empty. An
# existing row can also have empty text: after reading LineIndex >= 0 confirms that the entry
# has been selected. It's not the number of lines.

SUB Main()
    # 0 is the newest line. First, the text and author are read, then the result is displayed.
    # Print can add a message; saved text/author refer to the previously selected entry.

    # 0 is the newest line. First, the text and author are read, then the result is displayed.
    VAR text = UO.GetJournal(0)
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
# Reads the text of the line at the current index and selects this entry for
# GetFoundedText/Line*.
#
# String - text of the line, or an empty line if the index is incorrect/the journal is empty. An
# existing row can also have empty text: after reading LineIndex >= 0 confirms that the entry
# has been selected. It's not the number of lines.

SUB Main()
    # 1 is the previous entry, HighJournal is the maximum available index.
    # The log may change between calls. For row data that has already been found, use
    # GetFoundedText.

    # 1 is the previous entry, HighJournal is the maximum available index.
    IF UO.HighJournal() >= 1 THEN
        VAR text = UO.GetJournal(1)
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
# Reads the text of the line at the current index and selects this entry for
# GetFoundedText/Line*.
#
# String - text of the line, or an empty line if the index is incorrect/the journal is empty. An
# existing row can also have empty text: after reading LineIndex >= 0 confirms that the entry
# has been selected. It's not the number of lines.

SUB Main()
    # LineIndex=-1 means the selected entry is missing/deleted. Len(text)=0 in itself does not mean
    # this.
    # Store the test result until the diagnostic output is added to the log.

    # LineIndex=-1 means the selected entry is missing/deleted. Len(text)=0 in itself does not mean this.
    VAR text = UO.GetJournal(0)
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

[ru](API-UO-GetJournal) · [en](API-UO-GetJournal-en) · [uk](API-UO-GetJournal-uk) · [de](API-UO-GetJournal-de) · [fr](API-UO-GetJournal-fr) · [it](API-UO-GetJournal-it) · [es](API-UO-GetJournal-es) · [zh-tw](API-UO-GetJournal-zh-tw) · [ja](API-UO-GetJournal-ja) · [ko](API-UO-GetJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
