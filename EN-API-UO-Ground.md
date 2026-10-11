[Українська](API-UO-Ground) · [Русский](RU-API-UO-Ground) · [English](EN-API-UO-Ground) · [Deutsch](DE-API-UO-Ground) · [Français](FR-API-UO-Ground) · [Italiano](IT-API-UO-Ground) · [Español](ES-API-UO-Ground) · [繁體中文](ZH-TW-API-UO-Ground) · [日本語](JA-API-UO-Ground) · [한국어](KO-API-UO-Ground)

# UO.Ground

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.Ground();
```

Returns a special land designator for the search container parameter or transfer destination.

## Parameters

There are no parameters.

## Return value

int, always 0. This zero is a valid ground designator, not false, not a search error, not ID item, graphic, map number or coordinate. Don't check Ground() as a sign of success; check the search or transfer result that was passed this value.

## Behavior

- There are no parameters. The Ground() call itself does not search for anything, does not move anything, does not open target, does not send packets, and does not change the results of the previous search. Before entering the game, it also returns 0.
- Send FindType, FindList, Count, FindTypeEx, FindTypesArrayEx, CountEx or MoveItem commands to the container/destination position. Search sees loaded world objects, but does not load distant cells. For transfer to the ground, X/Y/Z are the world coordinates, not the pixels of the container window.
- FindType(type, color) still looks in the inventory: the second parameter is color. For land, write FindType(type, color, UO.Ground()). In the old compact FindType/MoveItem the number -1 indicates inventory; in compatible FindTypeEx/FindTypesArrayEx/CountEx - 1 is also allowed as ground. Use UO.Ground() or the explicit name ground, do not transfer numeric designations between different commands without checking.
- The notation differences between the commands and the examples above describe this client.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Read land symbol - direct script

**Parameters and execution flow:**

- destination receives int 0, Print prints this number. The call itself doesn't throw anything away.

```csharp
var destination = UO.Ground();
UO.Print(Convert.ToString(destination));
```

### 2. Find a stack of gold on the ground - script function

**Parameters and execution flow:**

- 0x0EED - gold graphics; the second -1 means any hue. Ground() sets a search in the world, false disables container recursion. FindTypeEx returns one serial or 0 if there is no result. != 0 checks this serial. The current FindDistance/FindVertical and the list Ignore are used.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    if (Truth(id != 0))
    {
        UO.Print(Hex(id));
    }
    else
    {
        UO.Print("0");
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Complete function for finding two graphs on earth - script class

**Parameters and execution flow:**

- FindGroundTypes(firstType, secondType, radius, height) searches for gold 0x0EED and black pearl 0x0F7A with radius=5 and height=10. declaring the variable types[1] creates two cells; colors[0] and containers[0] - one each. The entire stack counts as one result; types/colors are alternatives, intersecting containers do not duplicate ID. The function returns the saved array serial; Finally restores both limits. Main outputs every ID. The function code is given in full.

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
        var ids = FindGroundTypes(0x0EED, 0x0F7A, 5, 10);
        foreach (var id in ids)
        {
            UO.Print(Hex(id));
        }

        return null;
    }

    dynamic FindGroundTypes(dynamic firstType, dynamic secondType, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = UO.Ground();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypesArrayEx(types, colors, containers, false);
            return UO.GetFoundItems();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

### 4. Move a known item to a character's cell - direct script

**Parameters and execution flow:**

- Replace 0x40001001 with the serial of the available item. IsObjectExists first checks the loaded object. MoveItem(item, amount, destination, X, Y, Z): amount=0 — the entire stack, Ground() — the ground, GetX/GetY/GetZ — the character’s world cell. result is 1 if the client accepted the transfer request, otherwise 0. This is the result of MoveItem, not Ground(), and not a delivery confirmation from the server.

```csharp
var item = 0x40001001;
if (Truth(UO.IsObjectExists(item)))
{
    var result = UO.MoveItem(item, 0, UO.Ground(), UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
