[Українська](API-UO-WaitJournalLineSystem) · [Русский](RU-API-UO-WaitJournalLineSystem) · [English](EN-API-UO-WaitJournalLineSystem) · [Deutsch](DE-API-UO-WaitJournalLineSystem) · [Français](FR-API-UO-WaitJournalLineSystem) · [Italiano](IT-API-UO-WaitJournalLineSystem) · [Español](ES-API-UO-WaitJournalLineSystem) · [繁體中文](ZH-TW-API-UO-WaitJournalLineSystem) · [日本語](JA-API-UO-WaitJournalLineSystem) · [한국어](KO-API-UO-WaitJournalLineSystem)

# UO.WaitJournalLineSystem

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.WaitJournalLineSystem(object? arg0, object? arg1, object? arg2);
```

Waits for a suitable message with the name of the author System.

## Parameters

- `StartTime` - Required start label: int Now() in milliseconds, 0 - start of execution. Also accepted is double OLE date from LineTime (modern dates 20000…100000 days). Whole 20000…100000 are always milliseconds, not a date. Do not convey the age of the entry.
- `Convert.ToString` — The searched substring or several alternatives via |, for example success|failed. Spaces at the edges of each alternative are removed, empty alternatives are skipped. This is plain text, not a regular expression. Use a non-empty template. Case insensitive search.
- `MaxWaitTimeMS` — Mandatory int timeout in milliseconds; a positive value limits the wait, 0 means wait without limit. Negative values ​​are limited to 0. Stopping the script interrupts the wait.

## Return value

bool - true if the text is found, false if there is a positive timeout without a match. This is not an index or a quantity. Boolean values ​​can also be displayed as 1/0 in the script.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

## Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of a single entry in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- The initial boundary is fixed when called, polling occurs approximately every 25 ms. The anticipation itself does not trigger the skill or item. LineCount after wait refers to the last search.
- In this adaptation, System is identified by the name of the author, case insensitive; The team works with the general journal ClassicUO.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Waiting after a saved label - direct script

**Parameters and execution flow:**

- started — the limit before waiting. 3000 — maximum wait in milliseconds. The pattern contains two outcomes.
- false — text was not found within this period; the server could have used different wording.

```csharp
var started = Now();
var found = UO.WaitJournalLineSystem(started, "success|failed", 3000);
if (Truth(found))
{
    UO.Print(UO.GetFoundedText());
}
else
{
    UO.Print("Timeout");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Short check from start of execution - script function

**Parameters and execution flow:**

- 0 - start of runtime, not disabling timeout. 100 - timeout.
- The found line may already be in the log before the call.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.WaitJournalLineSystem(0, "notice", 100)))
    {
        var author = UO.LineName();
        UO.Print(author);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Calendar Boundary of Selected Row - Script Class

**Parameters and execution flow:**

- stamp saves double LineTime without Convert.ToInt32/Convert.ToString: This is a calendar date, not Now(). 1500 — milliseconds to wait.
- The border is turned on. The selected string itself may be suitable if it contains response.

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
        var text = UO.Journal(0);
        if (Truth(UO.LineIndex() >= 0))
        {
            var stamp = UO.LineTime();
            var found = UO.WaitJournalLineSystem(stamp, "response", 1500);
            UO.Print(Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
