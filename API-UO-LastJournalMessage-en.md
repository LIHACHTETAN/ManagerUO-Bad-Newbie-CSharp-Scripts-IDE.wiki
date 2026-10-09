# UO.LastJournalMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the text of the newest local log entry.

## Exact syntax

```text
UO.LastJournalMessage() -> Any
```

## Parameters

No parameters.

## Returns

String — text of the new entry; empty string if there is no log or the entry itself contains empty text.

## Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- Updates the selection and fields of Line* in the same way as Journal(0).
- Primary directory: 

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Reads the text of the newest local log entry.

Registered forms:
```text
UO.LastJournalMessage() -> Any
```

Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.

Tested fragment C#:
```csharp
case "lastjournalmessage": return new InjectionValue(GetJournalText(0));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetJournalText

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Updates the selection and fields of Line* in the same way as Journal(0).

Tested fragment C#:
```csharp
public string GetJournalText(int index)
        {
            SelectJournalEntry(ReadJournalSnapshot(index));
            return selectedJournalEntry?.Text ?? string.Empty;
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetJournalText`.

String — text of the new entry; empty string if there is no log or the entry itself contains empty text.


## Examples

### Read and save text

```vb
# Read and save text
#
# Reads the text of the newest local log entry.
#
# String — text of the new entry; empty string if there is no log or the entry itself contains an empty string
# text.

SUB Main()
    # There are no arguments; text copies the current last line.
    # The print after reading may itself become the last message.

    VAR text = UO.LastJournalMessage()
    UO.Print(text)
END SUB
```

**Parameter and execution notes:**

- There are no arguments; text copies the current last line.
- The print after reading may itself become the last message.

### Check substring

```vb
# Check substring
#
# Reads the text of the newest local log entry.
#
# String — text of the new entry; empty string if there is no log or the entry itself contains an empty string
# text.

SUB Main()
    # InStr returns the position from 1 or 0. Only the last line is checked.
    # To search the entire magazine, use InJournal.

    VAR text = UO.LastJournalMessage()
    IF InStr(text, 'bank') > 0 THEN
        UO.Print('Text contains bank')
    END IF
END SUB
```

**Parameter and execution notes:**

- InStr returns the position from 1 or 0. Only the last line is checked.
- To search the entire magazine, use InJournal.

### Compare with search result

```vb
# Compare with search result
#
# Reads the text of the newest local log entry.
#
# String — text of the new entry; empty string if there is no log or the entry itself contains an empty string
# text.

SUB Main()
    # matched is saved until latest is read, so it does not change with a new selection.
    # The last message may be different from the one found; found > 0 means successful search.

    VAR found = UO.InJournal('needle')
    VAR matched = UO.GetFoundedText()
    VAR latest = UO.LastJournalMessage()
    UO.Print('Found: ' + matched)
    UO.Print('Latest: ' + latest)
END SUB
```

**Parameter and execution notes:**

- matched is saved until latest is read, so it does not change with a new selection.
- The last message may be different from the one found; found > 0 means successful search.

---

[ru](API-UO-LastJournalMessage) · [en](API-UO-LastJournalMessage-en) · [uk](API-UO-LastJournalMessage-uk) · [de](API-UO-LastJournalMessage-de) · [fr](API-UO-LastJournalMessage-fr) · [it](API-UO-LastJournalMessage-it) · [es](API-UO-LastJournalMessage-es) · [zh-tw](API-UO-LastJournalMessage-zh-tw) · [ja](API-UO-LastJournalMessage-ja) · [ko](API-UO-LastJournalMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
