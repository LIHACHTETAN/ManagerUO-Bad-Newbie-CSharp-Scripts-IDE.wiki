[Українська](API-UO-ClearJournalIgnore) · [Русский](RU-API-UO-ClearJournalIgnore) · [English](EN-API-UO-ClearJournalIgnore) · [Deutsch](DE-API-UO-ClearJournalIgnore) · [Français](FR-API-UO-ClearJournalIgnore) · [Italiano](IT-API-UO-ClearJournalIgnore) · [Español](ES-API-UO-ClearJournalIgnore) · [繁體中文](ZH-TW-API-UO-ClearJournalIgnore) · [日本語](JA-API-UO-ClearJournalIgnore) · [한국어](KO-API-UO-ClearJournalIgnore)

# UO.ClearJournalIgnore

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.ClearJournalIgnore();
```

Removes all text filters JournalManager.

## Parameters

There are no parameters.

## Return value

void - no return value.

## Behavior

- Removing filters does not delete history or cancel AddChatUserIgnore name filters.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Clear state - direct script

**Parameters and execution flow:**

- Removes all text filters JournalManager.

```csharp
UO.ClearJournalIgnore();
```

### 2. Clear after setup - script function

**Parameters and execution flow:**

- Allow the You see text to display again.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddJournalIgnore("You see");
    UO.ClearJournalIgnore();
    return null;
}
```

### 3. Re-Purge - Script Class

**Parameters and execution flow:**

- Clearing an empty set is acceptable and does not create a new setting.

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
        UO.ClearJournalIgnore();
        UO.ClearJournalIgnore();
        return null;
    }
}
```
