[Українська](API-UO-ShowJournal) · [Русский](RU-API-UO-ShowJournal) · [English](EN-API-UO-ShowJournal) · [Deutsch](DE-API-UO-ShowJournal) · [Français](FR-API-UO-ShowJournal) · [Italiano](IT-API-UO-ShowJournal) · [Español](ES-API-UO-ShowJournal) · [繁體中文](ZH-TW-API-UO-ShowJournal) · [日本語](JA-API-UO-ShowJournal) · [한국어](KO-API-UO-ShowJournal)

# UO.ShowJournal

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.ShowJournal();
```

Opens a local client log window.

## Parameters

There are no parameters.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ShowJournal calls GameActions.OpenJournal(_world). The records are not cleared and the text is not sent to the server.
- Modifies or displays only the specified local data. This command does not have server confirmation.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Opens a local client log window.

```csharp
UO.ShowJournal();
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- ShowJournal calls GameActions.OpenJournal(_world). The records are not cleared and the text is not sent to the server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print("Journal example");
    UO.ShowJournal();
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Modifies or displays only the specified local data. This command does not have server confirmation.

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
        UO.ShowJournal();
        UO.Print(UO.LineCount());
        return null;
    }
}
```
