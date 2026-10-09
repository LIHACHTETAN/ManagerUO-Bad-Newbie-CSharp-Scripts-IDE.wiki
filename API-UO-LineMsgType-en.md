# UO.LineMsgType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns the network message type of the selected log entry.

## Exact syntax

```text
UO.LineMsgType() -> Any
```

## Parameters

No parameters.

## Returns

Integer - code MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8 Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255 Party. No choice 0. These codes are Classic UO; do not replace them with different numbers from third-party examples.

## Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- Getter does not run the search and does not select the newest row. Null/empty values ​​may be valid data; consider the search result.
- Primary directory: 

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Returns the network message type of the selected log entry.

Registered forms:
```text
UO.LineMsgType() -> Any
```

Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.

Tested fragment C#:
```csharp
case "linemsgtype": return new InjectionValue(selectedJournalEntry?.MessageType ?? 0);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Integer - code MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8 Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255 Party. No choice 0. These codes are Classic UO; do not replace them with different numbers from third-party examples.


## Examples

### Read field after search

```vb
# Read field after search
#
# Returns the network message type of the selected log entry.
#
# Integer - code MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8
# Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255
# Party. No choice 0. These are the codes Classic UO; do not replace them with different numbers from third parties
# examples.

SUB Main()
    # notice is an example of the searched text. Getter is called without parameters only after successful
    # search.
    # Integer - code MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8
    # Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255
    # Party. No choice 0. These are the codes Classic UO; do not replace them with different numbers from third parties
    # examples.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineMsgType()
        UO.Print('Message type: ' + STR(value))
    END IF
END SUB
```

**Parameter and execution notes:**

- notice is an example of the searched text. Getter is called without parameters only after a successful search.
- Integer - code MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8 Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255 Party. No choice 0. These codes are Classic UO; do not replace them with different numbers from third-party examples.

### Read field of a specific line

```vb
# Read field of a specific line
#
# Returns the network message type of the selected log entry.
#
# Integer - code MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8
# Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255
# Party. No choice 0. These are the codes Classic UO; do not replace them with different numbers from third parties
# examples.

SUB Main()
    # Journal(0) selects a new entry. index and value are read before Print.
    # The index check allows you to distinguish between the absence of a record and a valid null or empty field.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineMsgType()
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
# Returns the network message type of the selected log entry.
#
# Integer - code MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8
# Whisper, 9 Yell, 10 Spell, 13 Guild, 14 Alliance, 15 Command, 16 GmChat, 192 Encoded, 255
# Party. No choice 0. These are the codes Classic UO; do not replace them with different numbers from third parties
# examples.

SUB Main()
    # The first search selects success, the second replaces or resets the selection. saved already contains a copy
    # the required field.
    # The saved VAR does not change with a new search, clearing or receiving messages.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineMsgType()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Parameter and execution notes:**

- The first search selects success, the second replaces or resets the selection. saved already contains a copy of the required field.
- The saved VAR does not change with a new search, clearing or receiving messages.

---

[ru](API-UO-LineMsgType) · [en](API-UO-LineMsgType-en) · [uk](API-UO-LineMsgType-uk) · [de](API-UO-LineMsgType-de) · [fr](API-UO-LineMsgType-fr) · [it](API-UO-LineMsgType-it) · [es](API-UO-LineMsgType-es) · [zh-tw](API-UO-LineMsgType-zh-tw) · [ja](API-UO-LineMsgType-ja) · [ko](API-UO-LineMsgType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
