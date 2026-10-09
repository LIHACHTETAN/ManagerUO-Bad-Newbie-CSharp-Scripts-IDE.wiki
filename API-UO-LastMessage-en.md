# UO.LastMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the text of the newest local log entry.

## Exact syntax

```text
UO.LastMessage() -> String
```

## Parameters

No parameters.

## Returns

String — text of the new entry; empty string if there is no log or the entry itself contains empty text.

## Behavior

- This getter reads the new entry but retains the previous selection GetFoundedText/Line*. To select the last entry, use LastJournalMessage or Journal(0).
- Primary directory: https://forum.yoko.com.ua/viewtopic.php?p=27633.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. LastMessage

Reads the text of the newest local log entry.

Registered forms:
```text
UO.LastMessage() -> String
```

This getter reads the new entry but retains the previous selection GetFoundedText/Line*. To select the last entry, use LastJournalMessage or Journal(0).

Tested fragment C#:
```csharp
public string LastMessage() => bridge.LastMessage();
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `LastMessage`.

#### 2. LastMessage

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Primary directory: https://forum.yoko.com.ua/viewtopic.php?p=27633.

Tested fragment C#:
```csharp
public string LastMessage() => GetJournalText(0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `LastMessage`.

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

    VAR text = UO.LastMessage()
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

    VAR text = UO.LastMessage()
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
    VAR latest = UO.LastMessage()
    UO.Print('Found: ' + matched)
    UO.Print('Latest: ' + latest)
END SUB
```

**Parameter and execution notes:**

- matched is saved until latest is read, so it does not change with a new selection.
- The last message may be different from the one found; found > 0 means successful search.

---

[ru](API-UO-LastMessage) · [en](API-UO-LastMessage-en) · [uk](API-UO-LastMessage-uk) · [de](API-UO-LastMessage-de) · [fr](API-UO-LastMessage-fr) · [it](API-UO-LastMessage-it) · [es](API-UO-LastMessage-es) · [zh-tw](API-UO-LastMessage-zh-tw) · [ja](API-UO-LastMessage-ja) · [ko](API-UO-LastMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
