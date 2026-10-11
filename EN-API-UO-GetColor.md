[Українська](API-UO-GetColor) · [Русский](RU-API-UO-GetColor) · [English](EN-API-UO-GetColor) · [Deutsch](DE-API-UO-GetColor) · [Français](FR-API-UO-GetColor) · [Italiano](IT-API-UO-GetColor) · [Español](ES-API-UO-GetColor) · [繁體中文](ZH-TW-API-UO-GetColor) · [日本語](JA-API-UO-GetColor) · [한국어](KO-API-UO-GetColor)

# UO.GetColor

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
string UO.GetColor();
string UO.GetColor(object? arg0);
```

Reads the hue of an object and formats it as a hexadecimal string.

## Parameters

- `id` — Serial/ID of the object, not the graphic/type. A number, a hex string, the standard name self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse, or the name AddObject. The alias must be set; existence is checked by Exists. The registered form without arguments uses self.

## Return value

string of the form "0x0481" - hue/color code, four hex digits after 0x. For a missing object, "0x0000" is returned; the same code occurs for an unpainted item. Color is not graphic/type or unique serial.

## Behavior

- The latest data already known to the client is read; the update request is not sent to the server.
- An unknown object and a property that has not yet been retrieved can have a null/empty value. Check Exists and conditions for a specific action.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Find out the color of the last item - direct script

**Parameters and execution flow:**

- id=lastobject - last used object.
- The result is already a hex string and does not require Int2Hex.

```csharp
var hue = UO.GetColor("lastobject");
UO.Print(hue);
```

### 2. Search for an object of the same color - script function

**Parameters and execution flow:**

- type and hue are different characteristics of the sample; FindType accepts both hex representations.
- match — found serial or empty string. Color does not replace type.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sample = UO.GetSerial("lastobject");
    if (Truth(UO.Exists(sample)))
    {
        var type = UO.GetGraphic(sample);
        var hue = UO.GetColor(sample);
        var match = UO.FindType(type, hue, "backpack");
        UO.Print(match);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Convert hue to integer for comparison - script class

**Parameters and execution flow:**

- GetColor reads self; Hex2Int converts hex text to int.
- A null hue by itself does not indicate whether a character is present in the world.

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
        var hue = UO.Hex2Int(UO.GetColor("self"));
        if (Truth(hue == 0))
        {
            UO.Print("Hue is zero");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
