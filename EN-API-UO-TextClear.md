[Українська](API-UO-TextClear) · [Русский](RU-API-UO-TextClear) · [English](EN-API-UO-TextClear) · [Deutsch](DE-API-UO-TextClear) · [Français](FR-API-UO-TextClear) · [Italiano](IT-API-UO-TextClear) · [Español](ES-API-UO-TextClear) · [繁體中文](ZH-TW-API-UO-TextClear) · [日本語](JA-API-UO-TextClear) · [한국어](KO-API-UO-TextClear)

# UO.TextClear

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.TextClear();
```

Clears the local text window's buffer.

## Parameters

There are no parameters.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Clears _textWindow; if the window was open, re-shows it with an empty list. A closed window remains closed. The client log is not cleared.
- The action is local interface/buffer; There is no network message or server confirmation.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Clears the local text window's buffer.

```csharp
UO.TextClear();
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Clears _textWindow; if the window was open, re-shows it with an empty list. A closed window remains closed. The client log is not cleared.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.TextPrint("Old line");
    UO.TextClear();
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The action is local interface/buffer; There is no network message or server confirmation.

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
        UO.TextClose();
        UO.TextClear();
        UO.TextOpen();
        return null;
    }
}
```
