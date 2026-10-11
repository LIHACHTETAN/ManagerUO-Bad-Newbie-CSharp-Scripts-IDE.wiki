[Українська](API-UO-WaitTargetType) · [Русский](RU-API-UO-WaitTargetType) · [English](EN-API-UO-WaitTargetType) · [Deutsch](DE-API-UO-WaitTargetType) · [Français](FR-API-UO-WaitTargetType) · [Italiano](IT-API-UO-WaitTargetType) · [Español](ES-API-UO-WaitTargetType) · [繁體中文](ZH-TW-API-UO-WaitTargetType) · [日本語](JA-API-UO-WaitTargetType) · [한국어](KO-API-UO-WaitTargetType)

# UO.WaitTargetType

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.WaitTargetType(object? arg0);
void UO.WaitTargetType(object? arg0, object? arg1);
```

Searches for an item by graphic/hue and puts it in the queue for the next target.

## Parameters

- `type` — Graphic/type int, hex string or specified named type. This is not a serial item.
- `color` — Optional int hue; default -1 - any color.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Scope: Backpack with recursive search. Bridge.FindType returns the found serial; with serial>0 bridge.WaitTargetObject is called. These methods do not directly update runtime TicksTarget.
- No item - message and CancelNextTarget. The search may change the general FindItem/FoundItems; The command does not use the found item and does not wait for cursor.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Searches for an item by graphic/hue and puts it in the queue for the next target.

```csharp
UO.WaitTargetType("0x0E21");
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Scope: Backpack with recursive search. Bridge.FindType returns the found serial; with serial>0 bridge.WaitTargetObject is called. These methods do not directly update runtime TicksTarget.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetType("0x0E21", -1);
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- No item - message and CancelNextTarget. The search may change the general FindItem/FoundItems; The command does not use the found item and does not wait for cursor.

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
        UO.WaitTargetType("0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
