[Українська](API-UO-GetDistance) · [Русский](RU-API-UO-GetDistance) · [English](EN-API-UO-GetDistance) · [Deutsch](DE-API-UO-GetDistance) · [Français](FR-API-UO-GetDistance) · [Italiano](IT-API-UO-GetDistance) · [Español](ES-API-UO-GetDistance) · [繁體中文](ZH-TW-API-UO-GetDistance) · [日本語](JA-API-UO-GetDistance) · [한국어](KO-API-UO-GetDistance)

# UO.GetDistance

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.GetDistance(object? arg0);
int UO.GetDistance(object? arg0, object? arg1);
int UO.GetDistance(object? arg0, object? arg1, object? arg2);
int UO.GetDistance(object? arg0, object? arg1, object? arg2, object? arg3);
```

Measures the distance in cells based on the maximum X/Y differences. This is geometric estimation without pathfinding.

## Parameters

- `id` — One argument: serial or alias of the loaded object, the distance to which you want to get.
- `ObjID` — One argument: serial or alias of the loaded object, the distance to which you want to get.
- `x` — Two arguments: world destination. The beginning is GetX(self), GetY(self).
- `y` — Two arguments: world destination. The beginning is GetX(self), GetY(self).
- `id1` — In three-argument form, the serial/alias of the object whose coordinates serve as the origin.
- `x1` — In four-argument form, the coordinates of the origin. No object is needed for this form.
- `y1` — In four-argument form, the coordinates of the origin. No object is needed for this form.
- `x2` — In forms with three/four arguments, the end coordinates. Don't confuse them with serial of the second object.
- `y2` — In forms with three/four arguments, the end coordinates. Don't confuse them with serial of the second object.

## Return value

int - max(abs(x2-x1), abs(y2-y1)): horizontal, vertical and diagonal to an adjacent cell have a distance 1. Z height and obstacles are not taken into account. For unknown serial, the one-argument form returns 0; for an existing object in the absence of a character - 65535. For unknown id1, the three-argument form uses (0,0), so check Exists(id1) first.

## Behavior

- The single-object form uses the current World.RangeSize range center and the last position in the moving mob's step queue. During movement, the result may differ from the calculation via GetX/GetY.
- Coordinate forms work with passed numbers. For game coordinates, use the range 0..65535; extreme int values ​​and difference overflow are not supported coordinates.
- The team does not promise that the goal will be achievable. To move, you need MoveXY/NewMoveXY and checking its result; walls can make the actual path longer.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Check range to target - direct script

**Parameters and execution flow:**

- target is serial, not type. The Exists check prevents an unknown object zero from being mistaken for a nearby target.
- distance<=2 checks the X/Y distance. Visibility and passability are checked separately.

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(target)))
{
    var distance = UO.GetDistance(target);
    if (Truth(distance <= 2))
    {
        UO.Print("Target is within two tiles");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Distance between two points - script function

**Parameters and execution flow:**

- x1=100, y1=200, x2=103, y2=204. The differences are 3 and 4.
- The result is 4, not 7 and not the Euclidean 5.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var distance = UO.GetDistance(100, 200, 103, 204);
    UO.Print(Convert.ToString(distance));
    return null;
}
```

### 3. Start from an object and from your character - script class

**Parameters and execution flow:**

- The two x/y arguments use the current position of self. The three arguments id1/x2/y2 allow you to explicitly specify the start object.
- At a constant position, both quantities are equal to 3. The coordinates must remain within the boundaries of the map.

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
        var x = UO.GetX() + 3;
        var y = UO.GetY() + 1;
        var fromSelf = UO.GetDistance(x, y);
        var fromObject = UO.GetDistance("self", x, y);
        UO.Print(Convert.ToString(fromSelf) + " / " + Convert.ToString(fromObject));
        return null;
    }
}
```
