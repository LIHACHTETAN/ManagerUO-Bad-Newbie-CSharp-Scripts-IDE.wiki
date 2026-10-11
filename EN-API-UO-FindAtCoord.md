[Українська](API-UO-FindAtCoord) · [Русский](RU-API-UO-FindAtCoord) · [English](EN-API-UO-FindAtCoord) · [Deutsch](DE-API-UO-FindAtCoord) · [Français](FR-API-UO-FindAtCoord) · [Italiano](IT-API-UO-FindAtCoord) · [Español](ES-API-UO-FindAtCoord) · [繁體中文](ZH-TW-API-UO-FindAtCoord) · [日本語](JA-API-UO-FindAtCoord) · [한국어](KO-API-UO-FindAtCoord)

# UO.FindAtCoord

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.FindAtCoord(object? arg0, object? arg1);
```

Searches for loaded world objects on one exact X/Y tile of the current map.

## Parameters

- `X` — horizontal world coordinate, int 0..65535. Mandatory; these are not container window pixels.
- `Y` — vertical world coordinate, int 0..65535. Required. There are no additional Z, map, type or radius parameters.

## Return value

int - serial the first matching item in that client's result list. 0: no matches, character missing/deleted or coordinates outside 0..65535. This is the ID of the object, not the type, quantity or bool. All 32 bits are saved; check != 0, not == true and not > 0. The same ID is written to FindItem().

## Behavior

- Checks undeleted Items on the ground and Mobile, including the character himself on this cell. The contents of containers and worn items are excluded: their X/Y coordinates cannot be considered world coordinates. Serial are excluded from the Ignore list.
- All Z heights at given X/Y are suitable. FindDistance and FindVertical do not limit this search to the exact cell. Only loaded objects of the current world are visible; landscape, static and other maps do not load. Packets are not sent, target is not opened, items are not moved.
- Each call first clears the previous search. FindCount() counts objects, FindFullQuantity() sums units in stacks (Mobile adds one), GetFoundItems() returns those found serial. Item is searched first, then Mobile; within collections, the current enumeration order applies. Save the list for the next search that replaces the results.
- The selection order and filters above describe the implementation of this client.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Get one ID - direct script

**Parameters and execution flow:**

- 1445 and 1690 are examples of the world's X/Y: replace them with your cell. id saves one serial; HEX outputs it in hexadecimal. != 0 checks for presence of result, not quantity.

```csharp
var id = UO.FindAtCoord(1445, 1690);
if (Truth(id != 0))
{
    UO.Print(Hex(id));
}
else
{
    UO.Print("No loaded object");
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. View all objects on a character square - script function

**Parameters and execution flow:**

- x/y are read from the character; ids saves the list of current searches. Each id represents one object, including the entire stack. GetType(id) reads graphic/body. Items are not selected or used.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX("self");
    var y = UO.GetY("self");
    UO.FindAtCoord(x, y);
    var ids = UO.GetFoundItems();
    foreach (var id in ids)
    {
        UO.Print(Hex(id) + " type=" + Hex(UO.GetType(id)));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 3. Full function CountGraphicAt - script class

**Parameters and execution flow:**

- CountGraphicAt(x, y, graphic) searches for a cell once, iterates through the saved ID and counts objects with the desired graphics. graphic=0x0EED - gold. The number of objects/stacks is returned, not the sum of units and not true/false; one stack makes one. The function is completely defined after Main.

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
        var count = CountGraphicAt(1445, 1690, 0x0EED);
        UO.Print("Objects/stacks: " + Convert.ToString(count));
        return null;
    }

    dynamic CountGraphicAt(dynamic x, dynamic y, dynamic graphic)
    {
        UO.FindAtCoord(x, y);
        var ids = UO.GetFoundItems();
        var count = 0;
        foreach (var id in ids)
        {
            if (Truth(UO.GetType(id) == graphic))
            {
                count += 1;
            }
        }

        return count;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
