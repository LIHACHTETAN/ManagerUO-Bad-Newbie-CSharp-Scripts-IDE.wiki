[Українська](API-UO-InJournalBetweenTimes) · [Русский](RU-API-UO-InJournalBetweenTimes) · [English](EN-API-UO-InJournalBetweenTimes) · [Deutsch](DE-API-UO-InJournalBetweenTimes) · [Français](FR-API-UO-InJournalBetweenTimes) · [Italiano](IT-API-UO-InJournalBetweenTimes) · [Español](ES-API-UO-InJournalBetweenTimes) · [繁體中文](ZH-TW-API-UO-InJournalBetweenTimes) · [日本語](JA-API-UO-InJournalBetweenTimes) · [한국어](KO-API-UO-InJournalBetweenTimes)

# UO.InJournalBetweenTimes

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.InJournalBetweenTimes(object? arg0, object? arg1);
int UO.InJournalBetweenTimes(object? arg0, object? arg1, object? arg2);
int UO.InJournalBetweenTimes(object? arg0, object? arg1, object? arg2, object? arg3);
```

Searches for a string between two execution timestamps and stores the newest matching entry.

## Parameters

- `pattern` — The searched substring or several alternatives via |, for example success|failed. Spaces at the edges of each alternative are removed, empty alternatives are skipped. This is plain text, not a regular expression. Use a non-empty template.
- `text` — The searched substring or several alternatives via |, for example success|failed. Spaces at the edges of each alternative are removed, empty alternatives are skipped. This is plain text, not a regular expression. Use a non-empty template.
- `startTime` — Mandatory label Now(): int milliseconds from the start of runtime. 0 - start of execution. This is not the age of the record or the fractional date LineTime.
- `endTime` — Optional Now() end label. If omitted or non-positive, the current time is used. Positive boundaries can be conveyed in reverse order; the future boundary is limited to the current time.
- `limit` - Optional fourth argument: -1 - no limit and case insensitive; positive number — maximum lines in the interval, case sensitive; 0 and negative values ​​except -1 - do not check strings.
- `maxLinesOrIgnoreCase` — Another name for the fourth argument to limit in compatible registration: -1 disables the limit and case sensitivity, otherwise non-negative row limit.

## Return value
int: 0 – there is no suitable line; a positive number is the position of the newest matching entry, counting from the end of the entire log, starting with 1. This is not the number of matches or the pattern alternative number. For the zero index use LineIndex/GetFoundedTextIndex, for the number of matches use LineCount, for the alternative number use GetFoundedTextID. Subsequent new messages may change the index, but the saved fields of the selected record remain available.

## Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of a single entry in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- Forms with two or three arguments are case sensitive. Borders are included. Calculating the interval does not pause the script.
- Here, pass entire labels to Now(). LineTime returns another unit. Primary directory: .

Now() provides the host of the current execution: this is an integer number of milliseconds of the same native clock that the log uses. Do not replace it with Environment.TickCount, Unix time, or your own Stopwatch: the origin will be different. In a normal .cs/.csproj program, call context.Now() on the passed CSharpScriptGlobals.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Check messages after action - direct script

**Parameters and execution flow:**

- started is saved until UseSkill. endTime omitted - up to the current time; hidden is an example of server-side text.
- Case is taken into account. The message does not prove the current status; UO.Hidden() reads the character's state.

```csharp
var started = Now();
UO.UseSkill("Hiding");
UO.Wait(500);
if (Truth(UO.InJournalBetweenTimes("hidden", started) > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Fixed interval from start - script function

**Parameters and execution flow:**

- startTime=0 — start of execution; ended — saved ending label in milliseconds.
- New messages after ended are not included. Old records before runtime are also outside the interval.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ended = Now();
    var found = UO.InJournalBetweenTimes("notice", 0, ended);
    UO.Print("Search result: " + Convert.ToString(found));
    return null;
}
```

### 3. Interval and Case Insensitive Alternatives - Script Class

**Parameters and execution flow:**

- The last one -1 removes the line limit and disables case. The third argument is the end label, not the delay.
- Result ID: 0 for success, 1 for failed. Checking found > 0 is required.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var started = Now();
        UO.Wait(350);
        var found = UO.InJournalBetweenTimes("success|failed", started, Now(), -1);
        if (Truth(found > 0))
        {
            UO.Print(Convert.ToString(UO.GetFoundedTextID()));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
