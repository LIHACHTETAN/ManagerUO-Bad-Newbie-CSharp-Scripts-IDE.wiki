[Українська](API-UO-RemoveEarrings) · [Русский](RU-API-UO-RemoveEarrings) · [English](EN-API-UO-RemoveEarrings) · [Deutsch](DE-API-UO-RemoveEarrings) · [Français](FR-API-UO-RemoveEarrings) · [Italiano](IT-API-UO-RemoveEarrings) · [Español](ES-API-UO-RemoveEarrings) · [繁體中文](ZH-TW-API-UO-RemoveEarrings) · [日本語](JA-API-UO-RemoveEarrings) · [한국어](KO-API-UO-RemoveEarrings)

# UO.RemoveEarrings

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.RemoveEarrings();
```

Requests removal of an item from the Ear layer.

## Parameters

There are no parameters.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ExecuteLegacyManualAlias calls Unequip("Ear"). ConvertLayer selects the numeric layer, bridge.Unequip requests transfer to the backpack.
- The result of the internal Unequip (1/0) of the legacy command is discarded; call on a separate line. If there is no item/backpack, the request may not be executed. The ObjAtLayer check after the call reads only the local state.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests removal of an item from the Ear layer.

```csharp
UO.RemoveEarrings();
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteLegacyManualAlias calls Unequip("Ear"). ConvertLayer selects the numeric layer, bridge.Unequip requests transfer to the backpack.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Ear"));
    UO.RemoveEarrings();
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The result of the internal Unequip (1/0) of the legacy command is discarded; call on a separate line. If there is no item/backpack, the request may not be executed. The ObjAtLayer check after the call reads only the local state.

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
        UO.RemoveEarrings();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Ear"));
        return null;
    }
}
```
