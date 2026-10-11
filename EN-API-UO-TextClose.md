[Українська](API-UO-TextClose) · [Русский](RU-API-UO-TextClose) · [English](EN-API-UO-TextClose) · [Deutsch](DE-API-UO-TextClose) · [Français](FR-API-UO-TextClose) · [Italiano](IT-API-UO-TextClose) · [Español](ES-API-UO-TextClose) · [繁體中文](ZH-TW-API-UO-TextClose) · [日本語](JA-API-UO-TextClose) · [한국어](KO-API-UO-TextClose)

# UO.TextClose

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.TextClose();
```

Closes the local text window, saving the buffer.

## Parameters

There are no parameters.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Sets _textWindowOpen=false and Dispose of the existing YokoTextWindowGump. The _textWindow list is not cleared; TextOpen will show its lines again.
- The action is local interface/buffer; There is no network message or server confirmation.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Closes the local text window, saving the buffer.

```csharp
UO.TextClose();
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Sets _textWindowOpen=false and Dispose of the existing YokoTextWindowGump. The _textWindow list is not cleared; TextOpen will show its lines again.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.TextPrint("Retained line");
    UO.TextClose();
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
        UO.TextPrint("Retained line");
        UO.TextClose();
        UO.Wait(250);
        UO.TextOpen();
        return null;
    }
}
```
