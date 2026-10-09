# UO.GetFoundedText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the saved text of the journal entry selected by this script.

## Exact syntax

```text
UO.GetFoundedText() -> String
```

## Parameters

No parameters.

## Returns

String — the selected text, or an empty string when no entry is selected. A real entry may also contain empty text. This is not a serial, line index or Boolean success flag.

## Behavior

- InJournal, InJournalBetweenTimes, Journal/GetJournal and LastJournalMessage replace the selection. A failed search, an invalid Journal index or clearing through this script resets it. The getter takes no arguments and does not perform a new search.
- New messages do not replace the saved text. If the selected entry is deleted or evicted, the text remains, while GetFoundedTextIndex/LineIndex becomes -1. Another script may clear the shared journal; saved variables remain unchanged.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetFoundedText

Returns the text of the selected log entry. Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex returns -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection. Getter does not run a search and does not select the newest row. Null/empty values ​​may be valid data; consider the search result. Primary directory: https://forum.yoko.com.ua/viewtopic.php?p=27633.

```csharp
public string GetFoundedText() => selectedJournalEntry?.Text ?? string.Empty;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetFoundedText`.

Result of the external command: String - text of the selected entry; empty line with no selection. Blank text is acceptable for an existing entry.


## Examples

### Read a matched message

```vb
# Read a matched message
#
# Reads the saved text of the journal entry selected by this script.
#
# String — the selected text, or an empty string when no entry is selected. A real entry may
# also contain empty text. This is not a serial, line index or Boolean success flag.

SUB Main()
    # needle is a case-sensitive substring. Check InJournal > 0; its result is a position plus 1,
    # not the number of matches.

    IF UO.InJournal('needle') > 0 THEN
        VAR text = UO.GetFoundedText()
        UO.Print(text)
    END IF
END SUB
```

**Parameter and execution notes:**

- needle is a case-sensitive substring. Check InJournal > 0; its result is a position plus 1, not the number of matches.

### Read a selected line

```vb
# Read a selected line
#
# Reads the saved text of the journal entry selected by this script.
#
# String — the selected text, or an empty string when no entry is selected. A real entry may
# also contain empty text. This is not a serial, line index or Boolean success flag.

SUB Main()
    # Journal(0) selects the newest entry. Save the text and index before Print, which may append a
    # message. An empty string alone does not mean the entry is absent.

    VAR latest = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR text = UO.GetFoundedText()
    IF index >= 0 THEN
        UO.Print(text)
    END IF
END SUB
```

**Parameter and execution notes:**

- Journal(0) selects the newest entry. Save the text and index before Print, which may append a message. An empty string alone does not mean the entry is absent.

### Keep text across another search

```vb
# Keep text across another search
#
# Reads the saved text of the journal entry selected by this script.
#
# String — the selected text, or an empty string when no entry is selected. A real entry may
# also contain empty text. This is not a serial, line index or Boolean success flag.

SUB Main()
    # saved copies the first match before the second search replaces the selection. Subsequent
    # arrivals or searches cannot change that variable.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedText()
        VAR another = UO.InJournal('failed')
        UO.Print(saved)
    END IF
END SUB
```

**Parameter and execution notes:**

- saved copies the first match before the second search replaces the selection. Subsequent arrivals or searches cannot change that variable.

---

[ru](API-UO-GetFoundedText) · [en](API-UO-GetFoundedText-en) · [uk](API-UO-GetFoundedText-uk) · [de](API-UO-GetFoundedText-de) · [fr](API-UO-GetFoundedText-fr) · [it](API-UO-GetFoundedText-it) · [es](API-UO-GetFoundedText-es) · [zh-tw](API-UO-GetFoundedText-zh-tw) · [ja](API-UO-GetFoundedText-ja) · [ko](API-UO-GetFoundedText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
