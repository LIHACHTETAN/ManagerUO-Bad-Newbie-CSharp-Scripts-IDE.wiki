[Українська](API-UO-LastTile) · [Русский](RU-API-UO-LastTile) · [English](EN-API-UO-LastTile) · [Deutsch](DE-API-UO-LastTile) · [Français](FR-API-UO-LastTile) · [Italiano](IT-API-UO-LastTile) · [Español](ES-API-UO-LastTile) · [繁體中文](ZH-TW-API-UO-LastTile) · [日本語](JA-API-UO-LastTile) · [한국어](KO-API-UO-LastTile)

# UO.LastTile

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
string UO.LastTile();
int UO.LastTile(object? arg0);
```

Reads the last saved tile target.

## Parameters

- `index` — Optional int 0..3: 0=graphic, 1=X, 2=Y, 3=Z. Out of range - 0. Without an index, the row of the entire record is returned.

## Return value

No arguments string "graphic X Y Z" with decimal fields; with index - int of one field. The missing/short entry is padded with zeros.

## Behavior

- NormalizeLastTile completes the missing fields to four. The line does not contain map/hue/serial. The value 0 can mean a real graphic/coordinate or no field.
- The command only reads the saved tile target; does not create a target or select a new cell. WaitTargetTile("lasttile") uses a separate record presence check.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads the last saved tile target.

```csharp
UO.Print(UO.LastTile());
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- NormalizeLastTile completes the missing fields to four. The line does not contain map/hue/serial. The value 0 can mean a real graphic/coordinate or no field.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.LastTile(1));
    UO.Print(UO.LastTile(2));
    UO.Print(UO.LastTile(3));
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The command only reads the saved tile target; does not create a target or select a new cell. WaitTargetTile("lasttile") uses a separate record presence check.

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
        var graphic = UO.LastTile(0);
        var x = UO.LastTile(1);
        var y = UO.LastTile(2);
        var z = UO.LastTile(3);
        UO.Print(Convert.ToString(graphic) + " " + Convert.ToString(x) + " " + Convert.ToString(y) + " " + Convert.ToString(z));
        return null;
    }
}
```
