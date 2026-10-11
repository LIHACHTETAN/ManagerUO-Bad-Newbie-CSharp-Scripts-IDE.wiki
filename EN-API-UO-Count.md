[Українська](API-UO-Count) · [Русский](RU-API-UO-Count) · [English](EN-API-UO-Count) · [Deutsch](DE-API-UO-Count) · [Français](FR-API-UO-Count) · [Italiano](IT-API-UO-Count) · [Español](ES-API-UO-Count) · [繁體中文](ZH-TW-API-UO-Count) · [日本語](JA-API-UO-Count) · [한국어](KO-API-UO-Count)

# UO.Count

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.Count(object? arg0);
int UO.Count(object? arg0, object? arg1);
int UO.Count(object? arg0, object? arg1, object? arg2);
```

Performs a search and summarizes the units of found items.

## Parameters

- `type` — Graphic/type of item (for example 0x0EED), not serial. -1 or 0xFFFF - any type.
- `ObjType` — Graphic/type of item (for example 0x0EED), not serial. -1 or 0xFFFF - any type.
- `color` — Hue of the item; -1 or 0xFFFF - any color. In Count(type) and CountGround(type) the default is 1.
- `Color` — Hue of the item; -1 or 0xFFFF - any color. In Count(type) and CountGround(type) the default is 1.
- `container` - In Count(type,color,container): my or numeric -1 - all items whose root owner is self (including equipment and nested bags); backpack/serial — the contents of the specified container are recursive; UO.Ground(), explicit 0/"0", ground or 1 - items and Mobile on the ground. In CountEx the numeric -1 and 0xFFFFFFFF also mean ground, but the concrete serial only means direct content. CountEx takes backpack and names AddObject; unknown name causes script error. Check the resulting serial before calling: an explicit null selects the ground rather than the missing container.
- `Container` - In Count(type,color,container): my or numeric -1 - all items whose root owner is self (including equipment and nested bags); backpack/serial — the contents of the specified container are recursive; UO.Ground(), explicit 0/"0", ground or 1 - items and Mobile on the ground. In CountEx the numeric -1 and 0xFFFFFFFF also mean ground, but the concrete serial only means direct content. CountEx takes backpack and names AddObject; unknown name causes script error. Check the resulting serial before calling: an explicit null selects the ground rather than the missing container.

## Return value

int — sum max(1, Amount) of items found; Every Mobile adds 1. 0 no matches. This is the number of units, not the number of stacks. FindItem, FindCount, FindFullQuantity and GetFoundItems are updated at the same time.

## Behavior

- Count, with one or two arguments, looks for items owned by self, including equipment and nested bags. CountGround always searches for ground, including matching Mobile, but excluding self.
- Count(type,color,serial) traverses nested bags, CountEx(type,color,serial) traverses direct contents only. Constraints FindDistance/FindVertical apply to land; Ignore applies to found objects.
- The result depends on the contents of the containers already received. There is no automatic opening or server request for a complete inventory.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Calculate gold units - direct script

**Parameters and execution flow:**

- type=0x0EED, color=-1. Area - backpack; consider the recursivity difference Count/CountEx.
- One foot from 1000 dast units=1000, not 1.

```csharp
var units = UO.Count(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

### 2. Show Units and Number of Objects Separately - Script Function

**Parameters and execution flow:**

- FindCount is read immediately after Count, before another search.
- Two stacks of 50 yield 2 items and 100 units.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.Count(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

### 3. Continue only if there is enough quantity - scenario class

**Parameters and execution flow:**

- 100 is the units threshold in this example.
- This is a snapshot check, not a reservation of items. Quantities may change between review and transfer.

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
        var units = UO.Count(0x0EED, -1, "backpack");
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
