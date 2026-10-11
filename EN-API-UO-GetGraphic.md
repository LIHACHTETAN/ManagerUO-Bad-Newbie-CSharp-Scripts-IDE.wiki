[Українська](API-UO-GetGraphic) · [Русский](RU-API-UO-GetGraphic) · [English](EN-API-UO-GetGraphic) · [Deutsch](DE-API-UO-GetGraphic) · [Français](FR-API-UO-GetGraphic) · [Italiano](IT-API-UO-GetGraphic) · [Español](ES-API-UO-GetGraphic) · [繁體中文](ZH-TW-API-UO-GetGraphic) · [日本語](JA-API-UO-GetGraphic) · [한국어](KO-API-UO-GetGraphic)

# UO.GetGraphic

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
string UO.GetGraphic();
string UO.GetGraphic(object? arg0);
```

Reads the graphic of an item or body of a character and returns it in hexadecimal text.

## Parameters

- `id` — Serial of a specific object or a resolvable alias, such as "self", "backpack", "lasttarget" or the name stored by AddObject. Graphic/type is not passed here. The no-argument form uses self.

## Return value

string of the form "0x0EED" - graphical type/body of the object. This is not a unique ID/serial. For an unknown object, bridge returns the graphic 0, which is formatted as "0x0000". The command does not return true/false.

## Behavior

- The command reads the client's local data. It does not send target and does not change the object on the server.
- The number 0 may be a valid data value. Check for the absence of an object by Exists(serial), and not just by the value of its property.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Check the type of found item - direct script

**Parameters and execution flow:**

- FindType gets the gold type and returns serial.
- GetGraphic(serial) returns the text "0x0EED"; the item and graphic variables have different meanings.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var graphic = UO.GetGraphic(item);
    UO.Print("Graphic: " + graphic);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Read your character's body - script function

**Parameters and execution flow:**

- The no-argument form uses self.
- body is the character's appearance code, not its serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var body = UO.GetGraphic();
    UO.Print("Body graphic: " + body);
    return null;
}
```

### 3. Pass read graphic to new search - script class

**Parameters and execution flow:**

- lastobject - sample; graphic is a hex string that FindType accepts as type.
- -1 allows any color, backpack specifies the search area. sameType is again serial.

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
        var graphic = UO.GetGraphic("lastobject");
        var sameType = UO.FindType(graphic, -1, "backpack");
        if (Truth(sameType != ""))
        {
            UO.Print("Matching serial: " + sameType);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
