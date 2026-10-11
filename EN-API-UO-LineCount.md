[Українська](API-UO-LineCount) · [Русский](RU-API-UO-LineCount) · [English](EN-API-UO-LineCount) · [Deutsch](DE-API-UO-LineCount) · [Français](FR-API-UO-LineCount) · [Italiano](IT-API-UO-LineCount) · [Español](ES-API-UO-LineCount) · [繁體中文](ZH-TW-API-UO-LineCount) · [日本語](JA-API-UO-LineCount) · [한국어](KO-API-UO-LineCount)

# UO.LineCount

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.LineCount();
```

Reads the number of matching rows from the last search.

## Parameters

There are no parameters.

## Return value

int is the number of matching records in the last checked area. 0 if there are no matches; for newestOnly=true no more than 1. This is not the number of lines in the entire log, nor the number of occurrences of a substring in one message, nor the position of the text found.

## Behavior

- The search takes into account limit, time, serial, hue and one-argument SetJournalLine. Direct Journal/GetJournal does not recalculate the counter. Cleaning resets it. The counter belongs to the bridge of the current script.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. All matches are direct script

**Parameters and execution flow:**

- Search without limit and register. The lines are counted, not the number of ores within the line.
- result — position plus 1; matches - a separate quantity.

```csharp
var result = UO.InJournal("ore", -1);
var matches = UO.LineCount();
UO.Print(Convert.ToString(matches));
```

### 2. Matches among the last ten lines are a function of the script

**Parameters and execution flow:**

- 10 — maximum lines to be checked; case is taken into account.
- The count can range from 0 to 10, even if there are many more older matches.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var result = UO.InJournal("ore", 10);
    UO.Print(Convert.ToString(UO.LineCount()));
    return null;
}
```

### 3. Early Finish Search - Script Class

**Parameters and execution flow:**

- serial/color=-1, time=0/0 — filters are disabled. true stops the search at the first matching line.
- checkedMatches is equal to 0 or 1 and does not indicate the total number of matches in the entire log.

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
        var result = UO.InJournal("ore", -1, -1, 0, 0, true, false);
        var checkedMatches = UO.LineCount();
        UO.Print(Convert.ToString(checkedMatches));
        return null;
    }
}
```
