# UO.GetFoundedTextSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns serial the author of the selected journal entry.

## Exact syntax

```text
UO.GetFoundedTextSerial() -> String
```

## Parameters

No parameters.

## Returns

String - serial of the author in the format 0x00001234 (8 hex-digits). No choice - 0x00000000. This is not the type of the subject or the index of the journal.

## Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- Getter does not run the search and does not select the newest row. Null/empty values ​​may be valid data; consider the search result.
- Primary directory: https://forum.yoko.com.ua/viewtopic.php?p=27633.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetFoundedTextSerial

Returns serial the author of the selected journal entry. Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex returns -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection. Getter does not run a search and does not select the newest row. Null/empty values ​​may be valid data; consider the search result. Primary directory: https://forum.yoko.com.ua/viewtopic.php?p=27633.

```csharp
public string GetFoundedTextSerial() => selectedJournalEntry != null
            ? $"0x{unchecked((uint)selectedJournalEntry.Serial):X8}" : "0x00000000";
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetFoundedTextSerial`.

The result of the external command: String - serial of the author in the format 0x00001234 (8 hex-digits). No choice - 0x00000000. This is not the type of the subject or the index of the journal.


## Examples

### Read field after search

```vb
# Read field after search
#
# Returns serial the author of the selected journal entry.
#
# String - serial of the author in the format 0x00001234 (8 hex-digits). No choice - 0x00000000.
# This is not the type of the subject or the index of the journal.

SUB Main()
    # notice is an example of the searched text. Getter is called without parameters only after a
    # successful search.
    # String - serial of the author in the format 0x00001234 (8 hex-digits). No choice - 0x00000000.
    # This is not the type of the subject or the index of the journal.

    # notice is an example of the searched text. Getter is called without parameters only after a successful search.
    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.GetFoundedTextSerial()
        UO.Print('Speaker serial: ' + STR(value))
    END IF
END SUB
```

**Parameter and execution notes:**

- notice is an example of the searched text. Getter is called without parameters only after a successful search.
- String - serial of the author in the format 0x00001234 (8 hex-digits). No choice - 0x00000000. This is not the type of the subject or the index of the journal.

### Read field of a specific line

```vb
# Read field of a specific line
#
# Returns serial the author of the selected journal entry.
#
# String - serial of the author in the format 0x00001234 (8 hex-digits). No choice - 0x00000000.
# This is not the type of the subject or the index of the journal.

SUB Main()
    # Journal(0) selects a new entry. index and value are read before Print.
    # The index check allows you to distinguish between the absence of a record and a valid null or
    # empty field.

    # Journal(0) selects a new entry. index and value are read before Print.
    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.GetFoundedTextSerial()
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
# Returns serial the author of the selected journal entry.
#
# String - serial of the author in the format 0x00001234 (8 hex-digits). No choice - 0x00000000.
# This is not the type of the subject or the index of the journal.

SUB Main()
    # The first search selects success, the second replaces or resets the selection. saved already
    # contains a copy of the required field.
    # The saved VAR does not change with a new search, clearing or receiving messages.

    # The first search selects success, the second replaces or resets the selection. saved already contains a copy of the required field.
    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedTextSerial()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Parameter and execution notes:**

- The first search selects success, the second replaces or resets the selection. saved already contains a copy of the required field.
- The saved VAR does not change with a new search, clearing or receiving messages.

---

[ru](API-UO-GetFoundedTextSerial) · [en](API-UO-GetFoundedTextSerial-en) · [uk](API-UO-GetFoundedTextSerial-uk) · [de](API-UO-GetFoundedTextSerial-de) · [fr](API-UO-GetFoundedTextSerial-fr) · [it](API-UO-GetFoundedTextSerial-it) · [es](API-UO-GetFoundedTextSerial-es) · [zh-tw](API-UO-GetFoundedTextSerial-zh-tw) · [ja](API-UO-GetFoundedTextSerial-ja) · [ko](API-UO-GetFoundedTextSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
