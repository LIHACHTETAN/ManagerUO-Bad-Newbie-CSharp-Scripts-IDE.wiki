# UO.GetFoundedTextIndex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns the current index of the selected entry, if it is still stored in the log.

## Exact syntax

```text
UO.GetFoundedTextIndex() -> Integer
```

## Parameters

No parameters.

## Returns

Integer is the current index from 0 (newest row). -1 means that there is no choice or the selected entry has already been deleted/evicted. This is not the result of InJournal: there is no need to subtract 1 from the index.

## Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- The index is recalculated based on the identity of the record. New messages increase it. The old stored index is not permanent ID; GetFoundedText is safer for text.
- Primary directory:  ; the index order is adapted to Basic: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetFoundedTextIndex

Returns the current index of the selected entry, if it is still stored in the log. Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex returns -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection. The index is recalculated based on the identity of the record. New messages increase it. The old saved index is not permanent ID; GetFoundedText is safer for text. Primary directory:  ; the index order is adapted to Basic: https://forum.yoko.com.ua/viewtopic.php?p=27633.

```csharp
public int GetFoundedTextIndex() => selectedJournalEntry != null && bridge is IApiJournalReader reader
            ? reader.FindJournalEntryIndex(selectedJournalEntry.Identity) : foundedTextIndex;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetFoundedTextIndex`.

Result of the external command: Integer - current index from 0 (newest row). -1 means that there is no choice or the selected entry has already been deleted/evicted. This is not the result of InJournal: there is no need to subtract 1 from the index.


## Examples

### Index of the found record

```vb
# Index of the found record
#
# Returns the current index of the selected entry, if it is still stored in the log.
#
# Integer is the current index from 0 (newest row). -1 means that there is no choice or the
# selected entry has already been deleted/evicted. This is not the result of InJournal: there is
# no need to subtract 1 from the index.

SUB Main()
    # Getter without arguments reads the current script's selection. 0 - new line, -1 - no line in
    # the current buffer.
    # The text is taken from the saved entry so that new messages do not replace it.

    # Getter without arguments reads the current script's selection. 0 - new line, -1 - no line in the current buffer.
    IF UO.InJournal('notice') > 0 THEN
        VAR index = UO.GetFoundedTextIndex()
        VAR text = UO.GetFoundedText()
        UO.Print(STR(index) + ': ' + text)
    END IF
END SUB
```

**Parameter and execution notes:**

- Getter without arguments reads the current script's selection. 0 - new line, -1 - no line in the current buffer.
- The text is taken from the saved entry so that new messages do not replace it.

### Check forward reading

```vb
# Check forward reading
#
# Returns the current index of the selected entry, if it is still stored in the log.
#
# Integer is the current index from 0 (newest row). -1 means that there is no choice or the
# selected entry has already been deleted/evicted. This is not the result of InJournal: there is
# no need to subtract 1 from the index.

SUB Main()
    # Journal(0) selects the last entry; the check excludes an empty log.
    # An empty text is allowed for a valid entry.

    # Journal(0) selects the last entry; the check excludes an empty log.
    VAR text = UO.Journal(0)
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(text)
    END IF
END SUB
```

**Parameter and execution notes:**

- Journal(0) selects the last entry; the check excludes an empty log.
- An empty text is allowed for a valid entry.

### Update index after waiting

```vb
# Update index after waiting
#
# Returns the current index of the selected entry, if it is still stored in the log.
#
# Integer is the current index from 0 (newest row). -1 means that there is no choice or the
# selected entry has already been deleted/evicted. This is not the result of InJournal: there is
# no need to subtract 1 from the index.

SUB Main()
    # Waiting 100 ms allows new messages to arrive. after finds the same entry again.
    # after may increase or become -1 when removed; GetFoundedText still contains the saved text.

    # Waiting 100 ms allows new messages to arrive. after finds the same entry again.
    IF UO.InJournal('needle') > 0 THEN
        VAR before = UO.GetFoundedTextIndex()
        UO.Wait(100)
        VAR after = UO.GetFoundedTextIndex()
        UO.Print(STR(before) + ' -> ' + STR(after))
    END IF
END SUB
```

**Parameter and execution notes:**

- Waiting 100 ms allows new messages to arrive. after finds the same entry again.
- after may increase or become -1 when removed; GetFoundedText still contains the saved text.

---

[ru](API-UO-GetFoundedTextIndex) · [en](API-UO-GetFoundedTextIndex-en) · [uk](API-UO-GetFoundedTextIndex-uk) · [de](API-UO-GetFoundedTextIndex-de) · [fr](API-UO-GetFoundedTextIndex-fr) · [it](API-UO-GetFoundedTextIndex-it) · [es](API-UO-GetFoundedTextIndex-es) · [zh-tw](API-UO-GetFoundedTextIndex-zh-tw) · [ja](API-UO-GetFoundedTextIndex-ja) · [ko](API-UO-GetFoundedTextIndex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
