[Українська](API-UO-InJournal) · [Русский](RU-API-UO-InJournal) · [English](EN-API-UO-InJournal) · [Deutsch](DE-API-UO-InJournal) · [Français](FR-API-UO-InJournal) · [Italiano](IT-API-UO-InJournal) · [Español](ES-API-UO-InJournal) · [繁體中文](ZH-TW-API-UO-InJournal) · [日本語](JA-API-UO-InJournal) · [한국어](KO-API-UO-InJournal)

# UO.InJournal

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.InJournal(object? arg0);
int UO.InJournal(object? arg0, object? arg1);
int UO.InJournal(object? arg0, object? arg1, object? arg2);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Searches for a message in the local log and saves the found record with its fields.

## Parameters

- `pattern` — The searched substring or several alternatives via |, for example success|failed. Spaces at the edges of each alternative are removed, empty alternatives are skipped. This is plain text, not a regular expression. Use a non-empty template.
- `Convert.ToString` — The searched substring or several alternatives via |, for example success|failed. Spaces at the edges of each alternative are removed, empty alternatives are skipped. This is plain text, not a regular expression. Use a non-empty template.
- `maxLinesOrIgnoreCase` — Only the form of two arguments: -1 — the entire available log, not case sensitive; 0 - do not check any lines; positive number - check no more than this number of last lines, case sensitive. Other negative values ​​are limited to 0.
- `serial` — The third and subsequent arguments include the extended form. The second argument of this form is the numeric serial of the message author, not the graphic/type. -1 disables the filter; 0 selects serial=0. A hex string containing a number is also converted to a number; object alias name is not allowed here.
- `color` — The third argument of the extended form is numeric UO hue; -1 or 0xFFFF disables the filter. 0 selects hue=0. This is not RGB.
- `startTime` — Optional start label Now(), int in milliseconds. Given a positive endTime, the value startTime=0 means the start of execution. If both marks are missing/non-positive, there is no time filter.
- `endTime` — Optional end label Now(), int in milliseconds. Absent or 0 - current time. The order of the positive boundaries is not significant. The future label is limited to the current time.
- `newestOnly` - Optional bool, default false. true stops searching after the first match; LineCount then 0 or 1. false counts all matching lines, still choosing the newest one.
- `caseSensitive` - Optional bool extended form, default false. true is case sensitive. A pattern-only form, on the other hand, is always case-sensitive.

## Return value
int: 0 – there is no suitable line; a positive number is the position of the newest matching entry, counting from the end of the entire log, starting with 1. This is not the number of matches or the pattern alternative number. For the zero index use LineIndex/GetFoundedTextIndex, for the number of matches use LineCount, for the alternative number use GetFoundedTextID. Subsequent new messages may change the index, but the saved fields of the selected record remain available.

## Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of a single entry in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- The search does not expect new text. The empty pattern in the current InJournal matches any string, but does not give ID an alternative; to check for strings, use HighJournal/LowJournal.
- The two argument form specifies limit/case, not serial. For serial, be sure to also pass color. A one-argument SetJournalLine can limit the search area.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Now() provides the host of the current execution: this is an integer number of milliseconds of the same native clock that the log uses. Do not replace it with Environment.TickCount, Unix time, or your own Stopwatch: the origin will be different. In a normal .cs/.csproj program, call context.Now() on the passed CSharpScriptGlobals.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Check message case sensitive - direct script

**Parameters and execution flow:**

- pattern=You see is a substring, case is important. found=0 means absent.
- The text is copied from the found entry; the arrival of a new message does not replace it.

```csharp
var found = UO.InJournal("You see");
if (Truth(found > 0))
{
    var text = UO.GetFoundedText();
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Multiple selections are case insensitive - script function

**Parameters and execution flow:**

- The second argument -1 removes the line limit and disables case sensitivity.
- outcome=0 for success, 1 for failed; this is the number of the alternative, not the speaker's ID.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.InJournal("success|failed", -1);
    if (Truth(found > 0))
    {
        var outcome = UO.GetFoundedTextID();
        UO.Print("Alternative: " + Convert.ToString(outcome));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Check only last twenty lines - script class

**Parameters and execution flow:**

- 20 - maximum lines to be checked, case is important. matches - the number of matching lines in the checked area.
- found contains the position plus 1, not matches. Writing diagnostic text can also add to the log.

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
        var found = UO.InJournal("bank", 20);
        var matches = UO.LineCount();
        UO.Print("Matches: " + Convert.ToString(matches));
        return null;
    }
}
```

### 4. All advanced options - direct script

**Parameters and execution flow:**

- serial=0x00001234 — author’s example, color=0x0044 — hue. Replace with real values. started/endTime — millisecond marks.
- true stops the search at the first line; false is not case sensitive. Waiting 350 ms separately, InJournal does not wait itself.

```csharp
var started = Now();
UO.Wait(350);
var found = UO.InJournal("hello", 0x00001234, 0x0044, started, Now(), true, false);
if (Truth(found > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5. Filter by time only - script function

**Parameters and execution flow:**

- serial=-1 and color=-1 disable both filters. Two markers limit the time.
- newestOnly and caseSensitive omitted: false and false. Without a match, 0 is returned.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var started = Now();
    UO.Wait(100);
    var found = UO.InJournal("notice", -1, -1, started, Now());
    if (Truth(found == 0))
    {
        UO.Print("No matching message");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
