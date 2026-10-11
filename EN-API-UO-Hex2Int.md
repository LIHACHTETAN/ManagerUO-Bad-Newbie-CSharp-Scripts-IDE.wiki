[Українська](API-UO-Hex2Int) · [Русский](RU-API-UO-Hex2Int) · [English](EN-API-UO-Hex2Int) · [Deutsch](DE-API-UO-Hex2Int) · [Français](FR-API-UO-Hex2Int) · [Italiano](IT-API-UO-Hex2Int) · [Español](ES-API-UO-Hex2Int) · [繁體中文](ZH-TW-API-UO-Hex2Int) · [日本語](JA-API-UO-Hex2Int) · [한국어](KO-API-UO-Hex2Int)

# UO.Hex2Int

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.Hex2Int(object? arg0);
```

Converts a numeric value or numeric text to an int.

## Parameters

- `value` — int, double, double text or hex text with 0x. Spaces around the edges and the sign are allowed. Alias ​​strings "self"/"lasttarget" are not allowed here.

## Return value

int with 32 bits; hex 0xFFFFFFFF gives -1. double is truncated to zero with a range check. Array and null in NumberConversions.ToInt result in 0.

## Behavior

- Despite the name, decimal text is accepted. Invalid text gives FormatException, unsupported type gives InvalidCastException; double overflow—conversion error.
- Reverse formatting is UO.Int2Hex. A transformation does not prove the existence of an object.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Converts a numeric value or numeric text to an int.

```csharp
UO.Print(UO.Hex2Int("0x40001234"));
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Despite the name, decimal text is accepted. Invalid text gives FormatException, unsupported type gives InvalidCastException; double overflow—conversion error.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Hex2Int("255"));
    UO.Print(UO.Hex2Int("0xFFFFFFFF"));
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Reverse formatting is UO.Int2Hex. A transformation does not prove the existence of an object.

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
        var number = UO.Hex2Int("0x000000FF");
        UO.Print(UO.Int2Hex(number));
        return null;
    }
}
```
