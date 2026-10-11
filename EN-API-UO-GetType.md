[Українська](API-UO-GetType) · [Русский](RU-API-UO-GetType) · [English](EN-API-UO-GetType) · [Deutsch](DE-API-UO-GetType) · [Français](FR-API-UO-GetType) · [Italiano](IT-API-UO-GetType) · [Español](ES-API-UO-GetType) · [繁體中文](ZH-TW-API-UO-GetType) · [日本語](JA-API-UO-GetType) · [한국어](KO-API-UO-GetType)

# UO.GetType

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetType(object? arg0);
```

Reads the numeric graphic of an item or character's body.

## Parameters

## Return value

int — graphic/type of an item or character's body, for example 0x0EED (3821) for gold. The value 0 is returned if the object is not found. GetType does not return serial or the text "0x..."; the string form is given by GetGraphic.

## Behavior

- The command reads the client's local data. It does not send target and does not change the object on the server.
- The number 0 may be a valid data value. Check for the absence of an object by Exists(serial), and not just by the value of its property.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Compare numeric type with constant - direct script

**Parameters and execution flow:**

- ObjID="lastobject" - alias of a specific object.
- 0x0EED is the number graphic; The comparison does not look for an object with this serial.

```csharp
var graphic = UO.GetType("lastobject");
if (Truth(graphic == 0x0EED))
{
    UO.Print("Gold graphic");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Get the type of your own backpack - script function

**Parameters and execution flow:**

- ObjID="backpack" - current backpack.
- Convert.ToString formats the returned number for output.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var graphic = UO.GetType("backpack");
    UO.Print("Backpack type: " + Convert.ToString(graphic));
    return null;
}
```

### 3. Check the existence of an object before reading type - script class

**Parameters and execution flow:**

- The empty string FindType is checked before Exists.
- Exists returns the boolean 1/0; GetType returns the number of the graphic.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.Exists(item)))
            {
                UO.Print("Type: " + Convert.ToString(UO.GetType(item)));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
