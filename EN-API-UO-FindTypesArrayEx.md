[Українська](API-UO-FindTypesArrayEx) · [Русский](RU-API-UO-FindTypesArrayEx) · [English](EN-API-UO-FindTypesArrayEx) · [Deutsch](DE-API-UO-FindTypesArrayEx) · [Français](FR-API-UO-FindTypesArrayEx) · [Italiano](IT-API-UO-FindTypesArrayEx) · [Español](ES-API-UO-FindTypesArrayEx) · [繁體中文](ZH-TW-API-UO-FindTypesArrayEx) · [日本語](JA-API-UO-FindTypesArrayEx) · [한국어](KO-API-UO-FindTypesArrayEx)

# UO.FindTypesArrayEx

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.FindTypesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

In one traversal it searches for different graphics, colors and containers and returns the one found ID. The full list is read via GetFoundItems.

## Parameters

- `ObjTypes` - Graphic/body, not serial item. 0..65534 - specific graphics; -1 or 0xFFFF - any. Other negative int in this client also remove the filter.
- `Colors` — Hue, not the number of items. 0 - unpainted object; -1 or 0xFFFF - any hue. Other negative int also remove the color filter.
- `Containers` - Ground: UO.Ground(), 0, -1, 0xFFFFFFFF or string ground. Backpack: string backpack or its serial. Decimal/hex serial and name AddObject are accepted. my selects his character's entire inventory, including equipment and attached bags. An unknown name causes a script error. Check the resulting serial: the explicit 0 selects the ground. The names ground/backpack are clearer than the numeric designations, which differ between command families.
- `InSub` - Mandatory true/false (1/0). false - direct contents of a specific container; true – also loaded nested bags. For the earth, recursion does not change anything. my already selects all the character's inventory.

## Return value

int: serial first match in local traversal order; 0 if there are no matches. Not graphic, count, array or bool. Check result != 0, not result == true or result == 1. A stack is considered one object; Mobile - one object and one unit. Order does not imply closeness and is not guaranteed between searches.

## Behavior

- Array is passed; a single value is also treated as an array of one element. declaring the variable values[1] creates indices 0 and 1: fill each. Types and colors are independent options, not pairs by index. An “any” mask in any position or an empty array of types/colors removes this filter. An empty array of containers selects the character's inventory. Repetitions and intersections of containers do not duplicate ID.
- All four positional arguments are needed. There are no optional arguments.
- Earth uses the FindDistance and FindVertical of this script, excluding self and including the appropriate Item and Mobile. Searching within a specific container does not apply these distance/height limits. In both cases, Ignore and destroyed objects are excluded.
- Before bypass, FindItem, FindCount, FindFullQuantity and GetFoundItems are cleared. They then relate to this search; empty search leaves zeros and an empty array. FindFullQuantity summarizes max(1, Amount) of items and by 1 for Mobile. FindQuantity reads the current quantity FindItem. Save GetFoundItems if, after another search, the previous list is still needed.
- Bridge traverses loaded items once, then Mobile if land is selected. The type, color and at least one container must match. One object is counted once, even if it meets several conditions. There is no repeated complete traversal of the world for each combination.
- Only data received by the client is read. Containers do not open, map cells do not load, there is no transfer. An empty result does not prove that the chest on the server is empty. If you need an active connection, check Connected: the search itself reads the local state.
- The first local match is stored here; an unknown name does not switch the search to the backpack. Ground also accepts 0; your FindDistance default 18, maximum 255. These are the characteristics of this client.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Two graphs on the ground - direct script

**Parameters and execution flow:**

- types contains gold 0x0EED and black pearl 0x0F7A; one color=-1 - any hue, one Ground - earth. false on earth doesn't change anything. Current search limits apply. ID, the number of objects and the sum of units are output.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0EED;
types[1] = 0x0F7A;
dynamic[] colors = new dynamic[checked((int)(0) + 1)];
colors[0] = -1;
dynamic[] containers = new dynamic[checked((int)(0) + 1)];
containers[0] = UO.Ground();
var first = UO.FindTypesArrayEx(types, colors, containers, false);
UO.Print(Hex(first));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2. Gold in the backpack and on the ground - script function

**Parameters and execution flow:**

- types - only gold; colors - any hue. Containers - backpack and ground; true includes nested bags. Objects/stacks and units from both areas are output, each object being counted once.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] types = new dynamic[checked((int)(0) + 1)];
    types[0] = 0x0EED;
    dynamic[] colors = new dynamic[checked((int)(0) + 1)];
    colors[0] = -1;
    dynamic[] containers = new dynamic[checked((int)(1) + 1)];
    containers[0] = "backpack";
    containers[1] = UO.Ground();
    UO.FindTypesArrayEx(types, colors, containers, true);
    UO.Print(Convert.ToString(UO.FindCount()));
    UO.Print(Convert.ToString(UO.FindFullQuantity()));
    return null;
}
```

### 3. Complete Function with Result List - Script Class

**Parameters and execution flow:**

- SearchTypesIn(container,firstType,secondType) returns an Array<int>, whereas the builtin command returns a single int ID. The complete function above fills the arrays, searches recursively and immediately copies GetFoundItems. Main checks each stored ID and outputs it.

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
        var items = SearchTypesIn("backpack", 0x0EED, 0x0F7A);
        foreach (var item in items)
        {
            if (Truth(UO.IsObjectExists(item)))
            {
                UO.Print(Hex(item));
            }
        }

        return null;
    }

    dynamic SearchTypesIn(dynamic container, dynamic firstType, dynamic secondType)
    {
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = container;
        UO.FindTypesArrayEx(types, colors, containers, true);
        return UO.GetFoundItems();
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
