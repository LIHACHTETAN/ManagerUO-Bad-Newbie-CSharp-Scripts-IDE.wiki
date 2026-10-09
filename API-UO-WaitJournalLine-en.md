# UO.WaitJournalLine

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Waits for a suitable message in the local log.

## Exact syntax

```text
UO.WaitJournalLine(StartTime:Any, Str:Any, MaxWaitTimeMS:Any) -> Any
```

## Parameters

- `StartTime` — Required start label: Integer Now() in milliseconds, 0 is the start of execution. Decimal OLE date from LineTime (modern dates 20000...100000 days) is also accepted. Integers 20000...100000 are always milliseconds, not a date. Do not convey the age of the entry.
- `Str` — The searched substring or several alternatives via |, for example success|failed. Spaces at the edges of each alternative are removed, empty alternatives are skipped. This is plain text, not a regular expression. Use a non-empty template. Case insensitive search.
- `MaxWaitTimeMS` — Mandatory Integer timeout in milliseconds; a positive value limits the wait, 0 means wait without limit. Negative values ​​are limited to 0. Stopping the script interrupts the wait.

## Returns

Boolean - TRUE if the text is found, FALSE if there is a positive timeout without a match. This is not an index or a quantity. Boolean values ​​can also appear in the script as 1/0.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- The initial boundary is fixed when called, polling occurs approximately every 25 ms. The anticipation itself does not trigger the skill or item. LineCount after waiting refers to the last search.
- To filter only system strings, use WaitJournalLineSystem.
- Primary directory: 

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Waits for a suitable message in the local log.

Registered forms:
```text
UO.WaitJournalLine(StartTime:Any, Str:Any, MaxWaitTimeMS:Any) -> Any
```

Search and Journal/GetJournal/LastJournalMessage save the text and fields of one record in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.

Tested fragment C#:
```csharp
case "waitjournalline": return WaitJournalLine(arguments, false);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. WaitJournalLine

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The initial boundary is fixed when called, polling occurs approximately every 25 ms. The anticipation itself does not trigger the skill or item. LineCount after waiting refers to the last search.

Tested fragment C#:
```csharp
private InjectionValue WaitJournalLine(InjectionValue[] arguments, bool systemOnly)
        {
            string pattern = arguments.Length > 1 ? arguments[1].ToString() : string.Empty;
            int timeout = arguments.Length > 2 ? Math.Max(0, NumberConversions.ToInt(arguments[2])) : 0;
            int startAge = GetJournalStartAge(arguments.Length > 0 ? arguments[0] : InjectionValue.Zero);
            DateTime startedAt = timeSource.Now;
            DateTime deadline = timeSource.Now.AddMilliseconds(timeout);

            do
            {
                int currentStartAge = (int)Math.Min(int.MaxValue,
                    startAge + Math.Max(0d, (timeSource.Now - startedAt).TotalMilliseconds));
                int result = systemOnly
                    ? bridge.InJournalSystemBetweenTimes(pattern, currentStartAge, 0, -1)
                    : bridge.InJournalBetweenTimes(pattern, currentStartAge, 0, -1);
                SelectJournalSearchResult(result, pattern, ignoreCase: true);
                if (result > 0)
                {
                    return InjectionValue.True;
                }
                if (timeout > 0 && timeSource.Now >= deadline)
                {
                    return InjectionValue.False;
                }
                bridge.Wait(25);
            }
            while (true);
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitJournalLine`.

#### 3. InJournalSystemBetweenTimes

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

To filter only system strings, use WaitJournalLineSystem.

Tested fragment C#:
```csharp
public int InJournalSystemBetweenTimes(string pattern, int startTime, int endTime, int limit)
        {
            DateTime now = DateTime.Now;
            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));
            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));
            return FindJournal(pattern, start, end, limit, true, true);
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `InJournalSystemBetweenTimes`.

#### 4. InJournalBetweenTimes

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Primary directory: 

Tested fragment C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)
        {
            DateTime now = DateTime.Now;
            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));
            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));
            return FindJournal(pattern, start, end, limit, false, true);
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `InJournalBetweenTimes`.

#### 5. Wait

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Primary directory: 

Tested fragment C#:
```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Wait`.

Boolean - TRUE if the text is found, FALSE if there is a positive timeout without a match. This is not an index or a quantity. Boolean values ​​can also appear in the script as 1/0.


## Examples

### Waiting after saved tag

```vb
# Waiting after saved tag
#
# Waits for a suitable message in the local log.
#
# Boolean - TRUE if the text is found, FALSE if there is a positive timeout without a match. This is not
# index and not quantity. Boolean values ​​can also appear in the script as 1/0.

SUB Main()
    # started — border before waiting. 3000 - maximum wait in milliseconds. The template contains two
    # outcome.
    # FALSE - text not found during this period; the server could have used different wording.

    VAR started = Now()
    VAR found = UO.WaitJournalLine(started, 'success|failed', 3000)
    IF found THEN
        UO.Print(UO.GetFoundedText())
    ELSE
        UO.Print('Timeout')
    END IF
END SUB
```

**Parameter and execution notes:**

- started — border before waiting. 3000 - maximum wait in milliseconds. The pattern contains two outcomes.
- FALSE - text not found during this period; the server could have used different wording.

### A short check from the start of execution

```vb
# A short check from the start of execution
#
# Waits for a suitable message in the local log.
#
# Boolean - TRUE if the text is found, FALSE if there is a positive timeout without a match. This is not
# index and not quantity. Boolean values ​​can also appear in the script as 1/0.

SUB Main()
    # 0 is the start of runtime, not the timeout. 100 - timeout.
    # The found line may already be in the log before the call.

    IF UO.WaitJournalLine(0, 'notice', 100) THEN
        VAR author = UO.LineName()
        UO.Print(author)
    END IF
END SUB
```

**Parameter and execution notes:**

- 0 is the start of runtime, not the timeout. 100 - timeout.
- The found line may already be in the log before the call.

### Calendar boundary of the selected row

```vb
# Calendar boundary of the selected row
#
# Waits for a suitable message in the local log.
#
# Boolean - TRUE if the text is found, FALSE if there is a positive timeout without a match. This is not
# index and not quantity. Boolean values ​​can also appear in the script as 1/0.

SUB Main()
    # stamp stores Decimal LineTime without CInt/STR: this is a calendar date, not Now(). 1500 —
    # milliseconds of wait.
    # The border is turned on. The selected string itself may be suitable if it contains response.

    VAR text = UO.Journal(0)
    IF UO.LineIndex() >= 0 THEN
        VAR stamp = UO.LineTime()
        VAR found = UO.WaitJournalLine(stamp, 'response', 1500)
        UO.Print(STR(found))
    END IF
END SUB
```

**Parameter and execution notes:**

- stamp stores Decimal LineTime without CInt/STR: this is a calendar date, not Now(). 1500 - milliseconds to wait.
- The border is turned on. The selected string itself may be suitable if it contains response.

---

[ru](API-UO-WaitJournalLine) · [en](API-UO-WaitJournalLine-en) · [uk](API-UO-WaitJournalLine-uk) · [de](API-UO-WaitJournalLine-de) · [fr](API-UO-WaitJournalLine-fr) · [it](API-UO-WaitJournalLine-it) · [es](API-UO-WaitJournalLine-es) · [zh-tw](API-UO-WaitJournalLine-zh-tw) · [ja](API-UO-WaitJournalLine-ja) · [ko](API-UO-WaitJournalLine-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
