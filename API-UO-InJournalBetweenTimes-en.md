# UO.InJournalBetweenTimes

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Searches for a string between two execution timestamps and stores the newest matching entry.

## Exact syntax

```text
UO.InJournalBetweenTimes(pattern:String, startTime:Integer) -> Integer
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer) -> Integer
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer, limit:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any) -> Any
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any) -> Any
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any, maxLinesOrIgnoreCase:Any) -> Any
```

## Parameters

- `pattern` — The searched substring or several alternatives via |, for example success|failed. Spaces at the edges of each alternative are removed, empty alternatives are skipped. This is plain text, not a regular expression. Use a non-empty template.
- `text` — The searched substring or several alternatives via |, for example success|failed. Spaces at the edges of each alternative are removed, empty alternatives are skipped. This is plain text, not a regular expression. Use a non-empty template.
- `startTime` — Required label Now(): Integer milliseconds from the start of runtime. 0 - start of execution. This is not the age of the record or the fractional date LineTime.
- `endTime` — Optional end label Now(). If omitted or non-positive, the current time is used. Positive boundaries can be conveyed in reverse order; the future boundary is limited to the current time.
- `limit` — Optional fourth argument: -1 - no limit and case insensitive; positive number — maximum lines in the interval, case sensitive; 0 and negative values ​​except -1 - do not check rows.
- `maxLinesOrIgnoreCase` — Another name for the fourth argument of limit in compatible registration is: -1 disables the limit and case sensitivity, otherwise the non-negative row limit.

## Returns

Integer - 0, if there is no match; otherwise, the current index of the newest matching row plus 1 (1 is the newest entry, 2 is the previous one). This is not the number of matches or serial. Check out result > 0. For text use GetFoundedText(), for quantity use LineCount(). This BASIC API uses the index plus 1; zero means no match.

## Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- Forms with two or three arguments are case sensitive. Borders are included. Calculating the interval does not pause the script.
- Here, pass whole labels to Now(). LineTime returns another unit. Primary directory: 

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. InJournalBetweenTimes

Searches for a string between two execution timestamps and stores the newest matching entry.

Registered forms:
```text
UO.InJournalBetweenTimes(pattern:String, startTime:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any) -> Any
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any) -> Any
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer, limit:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any, maxLinesOrIgnoreCase:Any) -> Any
```

Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.

Tested fragment C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime)
            => InJournalBetweenTimesCore(pattern, startTime, CurrentJournalTime(), -1, ignoreCase: false);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `InJournalBetweenTimes`.

#### 2. InJournalBetweenTimes

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Forms with two or three arguments are case sensitive. Borders are included. Calculating the interval does not pause the script.

Tested fragment C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime)
            => InJournalBetweenTimesCore(pattern, startTime, endTime, -1, ignoreCase: false);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `InJournalBetweenTimes`.

#### 3. InJournalBetweenTimes

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Here, pass whole labels to Now(). LineTime returns another unit. Primary directory: 

Tested fragment C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)
            => InJournalBetweenTimesCore(pattern, startTime, endTime,
                limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `InJournalBetweenTimes`.

#### 4. ExecuteClientApiCompatibility

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Here, pass whole labels to Now(). LineTime returns another unit. Primary directory: 

Tested fragment C#:
```csharp
case "injournalbetweentimes":
                    if (arguments.Length > 3)
                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));
                    if (arguments.Length > 2)
                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));
                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Integer - 0, if there is no match; otherwise, the current index of the newest matching row plus 1 (1 is the newest entry, 2 is the previous one). This is not the number of matches or serial. Check out result > 0. For text use GetFoundedText(), for quantity use LineCount(). This BASIC API uses the index plus 1; zero means no match.


## Examples

### Check messages after action

```vb
# Check messages after action
#
# Searches for a string between two execution timestamps and stores the newest matching entry.
#
# Integer — 0, if there is no match; otherwise the current index of the newest matching row plus 1 (1
# - the newest entry, 2 - the previous one). This is not the number of matches or serial. Check
# result > 0. For text use GetFoundedText(), for quantity use LineCount(). In this
# BASIC API the index plus 1 is used; zero means no match.

SUB Main()
    # started is saved until UseSkill. endTime omitted - until the current time; hidden - example
    # server text.
    # Case is taken into account. The message does not prove the current status; UO.Hidden() reads the state
    # character.

    VAR started = Now()
    UO.UseSkill('Hiding')
    UO.Wait(500)
    IF UO.InJournalBetweenTimes('hidden', started) > 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Parameter and execution notes:**

- started is saved until UseSkill. endTime omitted - until the current time; hidden is an example of server text.
- Case is taken into account. The message does not prove the current status; UO.Hidden() reads the character's state.

### Fixed interval from start

```vb
# Fixed interval from start
#
# Searches for a string between two execution timestamps and stores the newest matching entry.
#
# Integer — 0, if there is no match; otherwise the current index of the newest matching row plus 1 (1
# - the newest entry, 2 - the previous one). This is not the number of matches or serial. Check
# result > 0. For text use GetFoundedText(), for quantity use LineCount(). In this
# BASIC API the index plus 1 is used; zero means no match.

SUB Main()
    # startTime=0 — start of execution; ended is the saved end label in milliseconds.
    # New messages after ended are not included. Old entries before the launch of runtime are also out
    # interval.

    VAR ended = Now()
    VAR found = UO.InJournalBetweenTimes('notice', 0, ended)
    UO.Print('Search result: ' + STR(found))
END SUB
```

**Parameter and execution notes:**

- startTime=0 — start of execution; ended is the saved end label in milliseconds.
- New messages after ended are not included. Old records before the launch of runtime are also outside the interval.

### Interval and case-insensitive alternatives

```vb
# Interval and case-insensitive alternatives
#
# Searches for a string between two execution timestamps and stores the newest matching entry.
#
# Integer — 0, if there is no match; otherwise the current index of the newest matching row plus 1 (1
# - the newest entry, 2 - the previous one). This is not the number of matches or serial. Check
# result > 0. For text use GetFoundedText(), for quantity use LineCount(). In this
# BASIC API the index plus 1 is used; zero means no match.

SUB Main()
    # The last -1 removes the row limit and disables case. The third argument is the end label,
    # not a delay.
    # Result ID: 0 for success, 1 for failed. Checking found > 0 is required.

    VAR started = Now()
    UO.Wait(350)
    VAR found = UO.InJournalBetweenTimes('success|failed', started, Now(), -1)
    IF found > 0 THEN
        UO.Print(STR(UO.GetFoundedTextID()))
    END IF
END SUB
```

**Parameter and execution notes:**

- The last -1 removes the row limit and disables case. The third argument is the end label, not the delay.
- Result ID: 0 for success, 1 for failed. Checking found > 0 is required.

---

[ru](API-UO-InJournalBetweenTimes) · [en](API-UO-InJournalBetweenTimes-en) · [uk](API-UO-InJournalBetweenTimes-uk) · [de](API-UO-InJournalBetweenTimes-de) · [fr](API-UO-InJournalBetweenTimes-fr) · [it](API-UO-InJournalBetweenTimes-it) · [es](API-UO-InJournalBetweenTimes-es) · [zh-tw](API-UO-InJournalBetweenTimes-zh-tw) · [ja](API-UO-InJournalBetweenTimes-ja) · [ko](API-UO-InJournalBetweenTimes-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
