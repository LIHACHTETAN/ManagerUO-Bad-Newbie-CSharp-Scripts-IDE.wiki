[Українська](API-UO-GetMultiAllParts) · [Русский](RU-API-UO-GetMultiAllParts) · [English](EN-API-UO-GetMultiAllParts) · [Deutsch](DE-API-UO-GetMultiAllParts) · [Français](FR-API-UO-GetMultiAllParts) · [Italiano](IT-API-UO-GetMultiAllParts) · [Español](ES-API-UO-GetMultiAllParts) · [繁體中文](ZH-TW-API-UO-GetMultiAllParts) · [日本語](JA-API-UO-GetMultiAllParts) · [한국어](KO-API-UO-GetMultiAllParts)

# UO.GetMultiAllParts

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetMultiAllParts(object? arg0);
```

Reads records of a component of one house.

## Parameters

- `MultiID` — Serial/ID of a specific object: int, decimal/hex string or set alias self, backpack, lasttarget, lastobject or name AddObject. This is not a graphic/type. There should be ID loaded at home in HouseManager.

## Return value

Array<Array<int>>. Each line contains 9 fields: [0] graphic/type components, [1] hue, [2] world X, [3] world Y, [4] world Z, [5] multiOffsetX - X offset from multi, [6] multiOffsetY - Y offset, [7] multiOffsetZ - Z offset, [8] multiSerial - serial home. No components - empty Array. Graphic is not ID; Individual static components do not have their own serial here.

## Behavior

- Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server.
- Array - array with indices starting from 0. Store it in var, check ArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action.
- The known, non-deleted components HouseManager are returned. Separate static maps and land are not included in this list. Rows are a snapshot; fixed order or Z sort is not promised.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Count components - direct script

**Parameters and execution flow:**

- First, a loaded house is selected.
- Length is the number of components, not their height or the number of houses.

```csharp
var houses = UO.GetMultis();
if (Truth(ArrayLength(houses) == 0))
{
    return null;
}
var parts = UO.GetMultiAllParts(houses[0]);
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Read graphic and position of first component - script function

**Parameters and execution flow:**

- parts[0] is the first line of the array. Its [0] - type, [2]/[3]/[4] - world X/Y/Z.
- The indices [5]/[6]/[7] contain relative offsets instead.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var houses = UO.GetMultis();
    if (Truth(ArrayLength(houses) == 0))
    {
        return null;
    }

    var parts = UO.GetMultiAllParts(houses[0]);
    if (Truth(ArrayLength(parts) > 0))
    {
        var part = parts[0];
        UO.Print("Type: 0x" + Hex(part[0]));
        UO.Print(Convert.ToString(part[2]) + "," + Convert.ToString(part[3]) + "," + Convert.ToString(part[4]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Traverse Components and Output Owners - Script Class

**Parameters and execution flow:**

- [8] - serial home, [7] - offset Z component.
- Don't pass part[0] to a command expecting serial at home: it's a graphic of a separate component.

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
        var houses = UO.GetMultis();
        if (Truth(ArrayLength(houses) == 0))
        {
            return null;
        }

        var parts = UO.GetMultiAllParts(houses[0]);
        var i = 0;
        while (Truth(i < ArrayLength(parts)))
        {
            var part = parts[i];
            UO.Print("Multi: 0x" + Hex(part[8]) + ", offset Z: " + Convert.ToString(part[7]));
            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
