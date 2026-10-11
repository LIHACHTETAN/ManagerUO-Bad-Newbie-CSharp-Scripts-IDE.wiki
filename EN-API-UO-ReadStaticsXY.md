[Українська](API-UO-ReadStaticsXY) · [Русский](RU-API-UO-ReadStaticsXY) · [English](EN-API-UO-ReadStaticsXY) · [Deutsch](DE-API-UO-ReadStaticsXY) · [Français](FR-API-UO-ReadStaticsXY) · [Italiano](IT-API-UO-ReadStaticsXY) · [Español](ES-API-UO-ReadStaticsXY) · [繁體中文](ZH-TW-API-UO-ReadStaticsXY) · [日本語](JA-API-UO-ReadStaticsXY) · [한국어](KO-API-UO-ReadStaticsXY)

# UO.ReadStaticsXY

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.ReadStaticsXY(object? arg0, object? arg1, object? arg2);
```

Reads flat static records of the current card in the cell.

## Parameters

- `X` — int world coordinates of the cell.
- `Y` — int world coordinates of the cell.
- `WorldNum` — int number of the current card. Another map does not load and gives an empty array.

## Return value

Array int, triples [graphic, Z, hue, graphic, Z, hue, ...]. No map/mismatch WorldNum is an empty array.

## Behavior

- Bridge.GetStaticTiles includes Static, Multi and Item from the cell's TNext chain; Land is excluded. This is not a Pascal record or an array of nested three-element records.
- Number of records = ArrayLength(result)/3. Only downloaded data is read; there are no requests for unknown geometry to the server.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads flat static records of the current card in the cell.

```csharp
var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(UO.GetArrayLength(records) / 3);
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge.GetStaticTiles includes Static, Multi and Item from the cell's TNext chain; Land is excluded. This is not a Pascal record or an array of nested three-element records.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
    if (Truth(UO.GetArrayLength(records) >= 3))
    {
        UO.Print(records[0]);
        UO.Print(records[1]);
        UO.Print(records[2]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Number of records = ArrayLength(result)/3. Only downloaded data is read; there are no requests for unknown geometry to the server.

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
        var map = UO.WorldNum();
        var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), map);
        var i = 0;
        while (Truth(i + 2 < UO.GetArrayLength(records)))
        {
            UO.Print(Convert.ToString(records[i]) + " " + Convert.ToString(records[i + 1]) + " " + Convert.ToString(records[i + 2]));
            i = i + 3;
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
