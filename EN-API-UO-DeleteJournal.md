[Українська](API-UO-DeleteJournal) · [Русский](RU-API-UO-DeleteJournal) · [English](EN-API-UO-DeleteJournal) · [Deutsch](DE-API-UO-DeleteJournal) · [Français](FR-API-UO-DeleteJournal) · [Italiano](IT-API-UO-DeleteJournal) · [Español](ES-API-UO-DeleteJournal) · [繁體中文](ZH-TW-API-UO-DeleteJournal) · [日本語](JA-API-UO-DeleteJournal) · [한국어](KO-API-UO-DeleteJournal)

# UO.DeleteJournal

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.DeleteJournal();
void UO.DeleteJournal(object? arg0);
```

Removes lines from the shared local log.

## Parameters

- `text` — The searched substring or several alternatives via |, for example success|failed. Spaces at the edges of each alternative are removed, empty alternatives are skipped. This is plain text, not a regular expression. Use a non-empty template. Optional only for DeleteJournal: when transmitting, matching strings are removed in a case-insensitive manner; without an argument, the entire buffer is deleted.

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
UO.DeleteJournal();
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
    UO.DeleteJournal();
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
        UO.DeleteJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```

### 4. Remove only matching text - direct script

**Parameters and execution flow:**

- text contains two substrings. Lines from any of them are deleted without taking into account case; the remaining messages remain.
- found=0 if there are no new matching messages after deletion. The empty pattern in this implementation matches all strings.

```csharp
UO.DeleteJournal("notice|warning");
var found = UO.InJournal("notice|warning", -1);
UO.Print(Convert.ToString(found));
```
