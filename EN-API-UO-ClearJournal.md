[Українська](API-UO-ClearJournal) · [Русский](RU-API-UO-ClearJournal) · [English](EN-API-UO-ClearJournal) · [Deutsch](DE-API-UO-ClearJournal) · [Français](FR-API-UO-ClearJournal) · [Italiano](IT-API-UO-ClearJournal) · [Español](ES-API-UO-ClearJournal) · [繁體中文](ZH-TW-API-UO-ClearJournal) · [日本語](JA-API-UO-ClearJournal) · [한국어](KO-API-UO-ClearJournal)

# UO.ClearJournal

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.ClearJournal();
```

Removes lines from the shared local log.

## Parameters

There are no parameters.

## Return value

void - no return value. Does not return the number of rows deleted. The hit counter and current script selection are reset.

## Behavior

- The shared buffer is available to all scripts: deleted lines are no longer present. Snapshots previously saved by other scripts may remain, but their index will become -1.
- Without a text filter, the entire Classic UO buffer is cleared, including System. The local log file and server messages are not deleted.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Clear selected log area - direct script

**Parameters and execution flow:**

- There are no arguments. All lines of the shared buffer are deleted.
- The last search counter becomes 0; Print may add a new line after clearing.

```csharp
UO.ClearJournal();
var count = UO.LineCount();
UO.Print("Search matches after clear: " + Convert.ToString(count));
```

### 2. Clear Before Wait - Script Function

**Parameters and execution flow:**

- Clearing occurs before the timestamp is saved. 1000 - limited wait in milliseconds.
- A timestamp is usually sufficient to exclude old messages; The cleanup also affects other scripts.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearJournal();
    var started = Now();
    var found = UO.WaitJournalLine(started, "notice", 1000);
    UO.Print(Convert.ToString(found));
    return null;
}
```

### 3. Check Reset Selected Entry - Script Class

**Parameters and execution flow:**

- After cleaning through the current script index=-1, even if only part of the buffer was deleted.
- The text variable stores the previously read copy, and GetFoundedText has already been cleared.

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
        UO.ClearJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```
