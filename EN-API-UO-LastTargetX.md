[Українська](API-UO-LastTargetX) · [Русский](RU-API-UO-LastTargetX) · [English](EN-API-UO-LastTargetX) · [Deutsch](DE-API-UO-LastTargetX) · [Français](FR-API-UO-LastTargetX) · [Italiano](IT-API-UO-LastTargetX) · [Español](ES-API-UO-LastTargetX) · [繁體中文](ZH-TW-API-UO-LastTargetX) · [日本語](JA-API-UO-LastTargetX) · [한국어](KO-API-UO-LastTargetX)

# UO.LastTargetX

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.LastTargetX();
```

Reads the X coordinate saved when the last target was selected.

## Parameters

There are no parameters.

## Return value

int is the saved X coordinate, not a screen pixel. Before/after Clear or for an unknown object - 0; the real coordinate 0 is also acceptable. Is not bool. For ground/static it also works with LastTarget()=0.

## Behavior

- No parameters. Does not turn on the sight, does not select a new target, does not attack or send packets. LastTarget is different from LastAttack and LastStatus. The normal self choice does not replace the last target; an explicit ClientMarkChar can change it.
- At SetEntity the known Entity.X/Y is preserved; for an item in a container, this could be the coordinates of the contents. SetLand/SetStatic save the world X/Y of the selected point. Subsequent movement/removal of the object does not change the saved coordinates. For the current position use GetX/GetY(serial).
- Clear and World.Clear reset the entry, including when scripts are saved. Unknown serial in an explicit setting does not inherit the previous X/Y: they become 0. This does not guarantee that the target exists on the server.
- Reading serial and X/Y with separate commands is not atomic. For a target object, LastTile stores network X/Y=65535; this is not a saved object position. For ground/static, LastTile(1)/(2) read the selected X/Y. lasttarget without parentheses is a built-in live value unless overridden by a variable.
- World.Clear calls ClearWorldState: resets the active callback, saved target and replay packet. A normal Reset saves history. Internal TargetLast sends the stored packet only to the active server target; without history or for a local callback, it sends nothing and saves the target. An active client callback receives null once as a cancellation: ClientTargetResponsePresent becomes 1 when the response is empty. A completed selection is not notified again.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Read stored value - direct script

**Parameters and execution flow:**

- value is the only result of the command; HEX shows ID, Convert.ToString is the coordinate. The call doesn't select anything.

```csharp
var value = UO.LastTargetX();
UO.Print("Saved value: " + Convert.ToString(value));
```

### 2. Compare saved and current position - script function

**Parameters and execution flow:**

- id — saved serial. Exists checks for the existence of an object before GetX/GetY. Saved coordinates and current ones may differ. With serial=0 the example prints the selected point, but 0 itself does not prove that the point was selected.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper ReadTargetValue - Script Class

**Parameters and execution flow:**

- minimum/maximum specifies the acceptable range of the assistant's result, not the API parameters. The assistant is completely defined; -1 is its own sign of going out of range. For ID, the test stores any non-zero serial, including the most significant bit, instead of the range.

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
        var value = ReadTargetValue(0, 65535);
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue(dynamic minimum, dynamic maximum)
    {
        var value = UO.LastTargetX();
        if (Truth(value < minimum) || Truth(value > maximum))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
