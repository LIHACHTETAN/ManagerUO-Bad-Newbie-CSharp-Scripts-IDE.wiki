# UO.LowJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns the minimum available log index.

## Exact syntax

```text
UO.LowJournal() -> Any
```

## Parameters

No parameters.

## Returns

Integer - 0 for a non-empty journal, -1 for an empty one. In Basic, the index 0 is the newest row, the maximum index is the oldest. This is the index limit, not the number of matches.

## Behavior

- New messages and cleaning change the boundaries. The order here is Journal(0) from new record to old.
- Primary directory: 

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Returns the minimum available log index.

Registered forms:
```text
UO.LowJournal() -> Any
```

New messages and cleaning change the boundaries. The order here is Journal(0) from new record to old.

Tested fragment C#:
```csharp
case "lowjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : 0);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. JournalEntryCount

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Primary directory: 

Tested fragment C#:
```csharp
public int JournalEntryCount() => Invoke(() => JournalManager.Entries.Count);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `JournalEntryCount`.

Integer - 0 for a non-empty journal, -1 for an empty one. In Basic, the index 0 is the newest row, the maximum index is the oldest. This is the index limit, not the number of matches.


## Examples

### Check for entries

```vb
# Check for entries
#
# Returns the minimum available log index.
#
# Integer - 0 for a non-empty journal, -1 for an empty one. In Basic, the index 0 is the newest row,
# maximum index - oldest. This is the index limit, not the number of matches.

SUB Main()
    # A negative bound means an empty buffer.
    # If the buffer is not empty, Journal(0) reads a new entry.

    IF UO.LowJournal() >= 0 THEN
        VAR text = UO.Journal(0)
        UO.Print(text)
    END IF
END SUB
```

**Parameter and execution notes:**

- A negative bound means an empty buffer.
- If the buffer is not empty, Journal(0) reads a new entry.

### Number of available lines

```vb
# Number of available lines
#
# Returns the minimum available log index.
#
# Integer - 0 for a non-empty journal, -1 for an empty one. In Basic, the index 0 is the newest row,
# maximum index - oldest. This is the index limit, not the number of matches.

SUB Main()
    # HighJournal=-1 when the journal is empty, so total=0. LowJournal describes the lower bound, not
    # number of lines.
    # This is the total number of locally stored rows; LineCount refers to the last search.

    VAR total = UO.HighJournal() + 1
    UO.Print('Rows: ' + STR(total))
END SUB
```

**Parameter and execution notes:**

- HighJournal=-1 when the journal is empty, so total=0. LowJournal describes the lower bound, not the number of rows.
- This is the total number of locally stored rows; LineCount refers to the last search.

### Read line on border

```vb
# Read line on border
#
# Returns the minimum available log index.
#
# Integer - 0 for a non-empty journal, -1 for an empty one. In Basic, the index 0 is the newest row,
# maximum index - oldest. This is the index limit, not the number of matches.

SUB Main()
    # index is transferred directly to Journal, without subtracting one.
    # The index may shift with incoming messages; The buffer is not frozen between calls.

    VAR index = UO.LowJournal()
    IF index >= 0 THEN
        VAR text = UO.Journal(index)
        UO.Print(text)
    END IF
END SUB
```

**Parameter and execution notes:**

- index is transferred directly to Journal, without subtracting one.
- The index may shift with incoming messages; The buffer is not frozen between calls.

---

[ru](API-UO-LowJournal) · [en](API-UO-LowJournal-en) · [uk](API-UO-LowJournal-uk) · [de](API-UO-LowJournal-de) · [fr](API-UO-LowJournal-fr) · [it](API-UO-LowJournal-it) · [es](API-UO-LowJournal-es) · [zh-tw](API-UO-LowJournal-zh-tw) · [ja](API-UO-LowJournal-ja) · [ko](API-UO-LowJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
