# UO.LineCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the number of matching rows from the last search.

## Exact syntax

```text
UO.LineCount() -> Any
```

## Parameters

No parameters.

## Returns

Integer is the number of matching records in the last checked area. 0 if there are no matches; with newestOnly=TRUE no more than 1. This is not the number of lines in the entire log, nor the number of occurrences of a substring in one message, nor the position of the text found.

## Behavior

- The search takes into account limit, time, serial, hue and single-argument SetJournalLine. Direct Journal/GetJournal does not recalculate the counter. Cleaning resets it. The counter belongs to the bridge of the current script.
- Primary directory: 

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Reads the number of matching rows from the last search.

Registered forms:
```text
UO.LineCount() -> Any
```

The search takes into account limit, time, serial, hue and single-argument SetJournalLine. Direct Journal/GetJournal does not recalculate the counter. Cleaning resets it. The counter belongs to the bridge of the current script.

Tested fragment C#:
```csharp
case "linecount": return new InjectionValue(bridge.JournalMatchCount());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. JournalMatchCount

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Primary directory: 

Tested fragment C#:
```csharp
public int JournalMatchCount() => _journalMatchCount;
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `JournalMatchCount`.

Integer is the number of matching records in the last checked area. 0 if there are no matches; with newestOnly=TRUE no more than 1. This is not the number of lines in the entire log, nor the number of occurrences of a substring in one message, nor the position of the text found.


## Examples

### All matches

```vb
# All matches
#
# Reads the number of matching rows from the last search.
#
# Integer is the number of matching records in the last checked area. 0 in the absence
# coincidences; with newestOnly=TRUE no more than 1. This is not the number of lines of the entire log, not the number
# occurrences of the substring in one message and not the position of the found text.

SUB Main()
    # Search without limit and register. The rows are counted, not the number of ore inside the row.
    # result - position plus 1; matches - separate quantity.

    VAR result = UO.InJournal('ore', -1)
    VAR matches = UO.LineCount()
    UO.Print(STR(matches))
END SUB
```

**Parameter and execution notes:**

- Search without limit and register. The rows are counted, not the number of ore inside the row.
- result - position plus 1; matches - separate quantity.

### Matches among the last ten lines

```vb
# Matches among the last ten lines
#
# Reads the number of matching rows from the last search.
#
# Integer is the number of matching records in the last checked area. 0 in the absence
# coincidences; with newestOnly=TRUE no more than 1. This is not the number of lines of the entire log, not the number
# occurrences of the substring in one message and not the position of the found text.

SUB Main()
    # 10 — maximum lines to be checked; case is taken into account.
    # The number can be from 0 to 10, even if there are many more older matches.

    VAR result = UO.InJournal('ore', 10)
    UO.Print(STR(UO.LineCount()))
END SUB
```

**Parameter and execution notes:**

- 10 — maximum lines to be checked; case is taken into account.
- The number can be from 0 to 10, even if there are many more older matches.

### Early Finish Search

```vb
# Early Finish Search
#
# Reads the number of matching rows from the last search.
#
# Integer is the number of matching records in the last checked area. 0 in the absence
# coincidences; with newestOnly=TRUE no more than 1. This is not the number of lines of the entire log, not the number
# occurrences of the substring in one message and not the position of the found text.

SUB Main()
    # serial/color=-1, time=0/0 - filters are disabled. TRUE stops the search at the first suitable one
    # line.
    # checkedMatches is equal to 0 or 1 and does not indicate the total number of matches in the entire log.

    VAR result = UO.InJournal('ore', -1, -1, 0, 0, TRUE, FALSE)
    VAR checkedMatches = UO.LineCount()
    UO.Print(STR(checkedMatches))
END SUB
```

**Parameter and execution notes:**

- serial/color=-1, time=0/0 - filters are disabled. TRUE stops the search at the first matching line.
- checkedMatches is equal to 0 or 1 and does not indicate the total number of matches in the entire log.

---

[ru](API-UO-LineCount) · [en](API-UO-LineCount-en) · [uk](API-UO-LineCount-uk) · [de](API-UO-LineCount-de) · [fr](API-UO-LineCount-fr) · [it](API-UO-LineCount-it) · [es](API-UO-LineCount-es) · [zh-tw](API-UO-LineCount-zh-tw) · [ja](API-UO-LineCount-ja) · [ko](API-UO-LineCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
