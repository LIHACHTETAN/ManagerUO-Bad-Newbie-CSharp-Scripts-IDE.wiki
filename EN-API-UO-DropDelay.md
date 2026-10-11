[Українська](API-UO-DropDelay) · [Русский](RU-API-UO-DropDelay) · [English](EN-API-UO-DropDelay) · [Deutsch](DE-API-UO-DropDelay) · [Français](FR-API-UO-DropDelay) · [Italiano](IT-API-UO-DropDelay) · [Español](ES-API-UO-DropDelay) · [繁體中文](ZH-TW-API-UO-DropDelay) · [日本語](JA-API-UO-DropDelay) · [한국어](KO-API-UO-DropDelay)

# UO.DropDelay

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.DropDelay();
dynamic UO.DropDelay(object? arg0);
```

Reads or changes the GrabDelay runtime delay used by item transfers.

## Parameters

- `value` — Optional delay in milliseconds; bridge limits to 50..10000.

## Return value

Without int argument with current GrabDelay. The entry form returns null even though both forms' metadata contains object?.

## Behavior

- SetDropDelay and GetDropDelay use State. GrabDelay. The setting specifies the client delay of transfers, rather than confirmation of their completion by the server.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Read delay - direct script

**Parameters and execution flow:**

- Read returns milliseconds.

```csharp
var ms = UO.DropDelay();
UO.Print(Convert.ToString(ms));
```

### 2. Set Delay - Script Function

**Parameters and execution flow:**

- The entry sets 250 ms.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DropDelay(250);
    return null;
}
```

### 3. Border Bottom - Script Class

**Parameters and execution flow:**

- Zero is limited to 50 ms, after which it is restored to its previous value.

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
        var previous = UO.DropDelay();
        UO.DropDelay(0);
        UO.Print(Convert.ToString(UO.DropDelay()));
        UO.DropDelay(previous);
        return null;
    }
}
```
