[Українська](API-UO-GetX) · [Русский](RU-API-UO-GetX) · [English](EN-API-UO-GetX) · [Deutsch](DE-API-UO-GetX) · [Français](FR-API-UO-GetX) · [Italiano](IT-API-UO-GetX) · [Español](ES-API-UO-GetX) · [繁體中文](ZH-TW-API-UO-GetX) · [日本語](JA-API-UO-GetX) · [한국어](KO-API-UO-GetX)

# UO.GetX

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.GetX();
int UO.GetX(object? arg0);
```

Reads the X field of the loaded object or current character.

## Parameters

- `id` — Serial/ID of the object, not the graphic/type. A number, a hex string, the standard name self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse, or the name AddObject. The alias must be set; existence is checked by Exists. The registered form without arguments uses self.
- `ObjID` — Serial/ID of the object, not the graphic/type. A number, a hex string, the standard name self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse, or the name AddObject. The alias must be set; existence is checked by Exists. The registered form without arguments uses self.

## Return value

int is the X coordinate. For an unknown object, 0 is returned. Zero is also a valid coordinate. Measured in cells for world objects; These are not screen pixels.

## Behavior

- The latest data already known to the client is read; the update request is not sent to the server.
- An unknown object and a property that has not yet been retrieved can have a null/empty value. Check Exists and conditions for a specific action.
- For a character or object on the ground, this is the world coordinate. The item inside the container has an X/Y position inside the gump; the command does not translate them into the owner's world coordinates.
- The current coordinate of the object is read. Pending steps are not converted into route calculations by this command.

## Example .csx

```csharp
int x = UO.GetX();
UO.Print($"X = {x}");
```

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Read your coordinate - direct script

**Parameters and execution flow:**

- The form without an argument selects self, the current character.
- position contains the X coordinate, not serial.

```csharp
var position = UO.GetX();
UO.Print("X: " + Convert.ToString(position));
```

### 2. Compare with selected character - script function

**Parameters and execution flow:**

- lasttarget should point to the loaded character or item on the ground.
- delta — difference along one axis. It is not the length of the route; the value may be negative.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetX(other) - UO.GetX();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Remember point and compare later - script class

**Parameters and execution flow:**

- id="self" is an explicit form of character selection. UO.Wait=500 milliseconds.
- The comparison shows the change in the X axis only. Changes in the other axis or rotation are not taken into account here.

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
        var before = UO.GetX("self");
        await Delay(500);
        var after = UO.GetX("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
