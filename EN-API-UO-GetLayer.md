[Українська](API-UO-GetLayer) · [Русский](RU-API-UO-GetLayer) · [English](EN-API-UO-GetLayer) · [Deutsch](DE-API-UO-GetLayer) · [Français](FR-API-UO-GetLayer) · [Italiano](IT-API-UO-GetLayer) · [Español](ES-API-UO-GetLayer) · [繁體中文](ZH-TW-API-UO-GetLayer) · [日本語](JA-API-UO-GetLayer) · [한국어](KO-API-UO-GetLayer)

# UO.GetLayer

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
string UO.GetLayer();
string UO.GetLayer(object? arg0);
```

## Parameters

- `id` — Serial of a specific object or a resolvable alias, such as "self", "backpack", "lasttarget" or the name stored by AddObject. Graphic/type is not passed here. The no-argument form uses self.

## Return value

string is the name of the layer, such as "Rhand", "Lhand", "Hat", "Bpack" or "Mount". The first canonical name for the layer number is returned, so Helmet is output as "Hat" and Backpack as "Bpack". Zero layer, unknown item or self give "Invalid". An unknown non-zero number is formatted as "0xNN". It's not serial, not graphic, and not Z height.

## Behavior

- The command reads the client's local data. It does not send target and does not change the object on the server.
- The number 0 may be a valid data value. Check for the absence of an object by Exists(serial), and not just by the value of its property.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Determine the layer of an object in the right hand - direct script

**Parameters and execution flow:**

- ObjAtLayer("Rhand") selects an item on the right hand; 0 means empty slot.
- GetLayer gets the serial of the found item and returns the string "Rhand".

```csharp
object? item = UO.ObjAtLayer("Rhand");
if (item is string serial)
{
    var layer = UO.GetLayer(serial);
    UO.Print(layer);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Check Backpack Layer Name - Script Function

**Parameters and execution flow:**

- id="backpack" — serial of the current character’s backpack.
- The canonical name Bpack is checked, not the alias Backpack.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var layer = UO.GetLayer("backpack");
    if (Truth(layer == "Bpack"))
    {
        UO.Print("Player backpack layer");
    }
    else
    {
        UO.Print("Layer: " + layer);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Handle Lack of Equipment - Script Class

**Parameters and execution flow:**

- lastobject must be an actual alias of the item.
- Invalid means layer zero. This in itself does not prove the item is missing: the item in the bag is also not equipped.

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
        var layer = UO.GetLayer("lastobject");
        if (Truth(layer == "Invalid"))
        {
            UO.Print("No equipment layer");
        }
        else
        {
            UO.Print("Equipment layer: " + layer);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
