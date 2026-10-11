[Українська](API-UO-AddIgnoreList) · [Русский](RU-API-UO-AddIgnoreList) · [English](EN-API-UO-AddIgnoreList) · [Deutsch](DE-API-UO-AddIgnoreList) · [Français](FR-API-UO-AddIgnoreList) · [Italiano](IT-API-UO-AddIgnoreList) · [Español](ES-API-UO-AddIgnoreList) · [繁體中文](ZH-TW-API-UO-AddIgnoreList) · [日本語](JA-API-UO-AddIgnoreList) · [한국어](KO-API-UO-AddIgnoreList)

# UO.AddIgnoreList

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.AddIgnoreList(object? arg0, object? arg1);
void UO.AddIgnoreList(object? arg0, object? arg1, object? arg2);
```

Prepares a named set of things that should be skipped when searching: for example, do not select gold or do not select things of a certain color. The rule is specified by type and hue, so it applies to all suitable objects, including those that appear later. After setting, enable dialing via SelectIgnoreList.

## Parameters

- `list` — Arbitrary non-empty name, for example "loot_skip". The name is not case sensitive. This is not the name of the item, not the serial container, and not the name of FindList.
- `type` - Graphic/type of an item or body mobile. For example, 0x0EED is gold, 0x0191 is a female human body. Number or numeric string ("0x0EED", "3821"); -1/other negative/0xFFFF - any type. Values ​​greater than 65535 are not allowed. For multiple type add multiple rules.
- `color` - Hue: 0 - uncolored only, 0x0044 - example of exact color; negative or 0xFFFF - any. Values ​​greater than 65535 are not allowed. In Add the default is 1. Type and hue within one rule are connected by an AND condition; different rules - OR.

## Return value

void - no value. Use on a separate line without var result = and without checking =true. The command changes the local filter; does not return the number of items and does not send anything to the server.

## Behavior

- Adds to the list specified by the FIRST argument, regardless of the currently selected list. Repeated numerically identical pairs are not duplicated.
- The named list contains the graphic/type + hue rules, and the regular Ignore list contains the specific serial. These are different filters: they are combined when the search supports them. Objects remain visible and accessible to direct UseObject/MoveItem; This is not Hide or a ban on actions.
- The list name is not case sensitive; edge spaces are removed. One named list is active, initially default. AddIgnoreList does not select it automatically. SelectIgnoreList("") disables the named filter only.
- The rules apply to new searches, including items uploaded AFTER they were added. The already received array and the previous result FindCount are not recalculated until a new search. Don't select a list with the rule -1,-1 unless you want to exclude everything.
- The filter takes into account FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx and extended selections GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, where provided, bypasses both serial and type/hue. The full enumeration GetContent/GetEquipment, GetWorldItems() without arguments, and the verbal FindMobile(human,near,...) do not use these rules.
- GetIgnoreList returns only explicitly added serial; the rows of the named list are not included in this array. IgnoreReset clears the entire serial filter, IgnoreOff(serial) removes one serial exception; the named rules are preserved. ClearIgnoreList() without arguments clears both views.
- The state belongs to the general state of the client profile scripts; the change affects other scripts with this state. The settings are included in the saved snapshot. After changing the rules, another script can already perform a search with the previously taken snapshot - the next search will see the update.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Skip all stacks of gold when searching on the ground - direct script

**Parameters and execution flow:**

- loot_skip — set name. The missing color means any hue. FindType returns the hex string ID or the empty string; here the result is stored under next_loot, and the item is not moved. Land search can also be found by mobile.

```csharp
UO.AddIgnoreList("loot_skip", 0x0EED);
UO.SelectIgnoreList("loot_skip");
var item = UO.FindType(-1, -1, "ground");
if (Truth(item == ""))
{
    UO.Print("No unignored ground object found");
    return null;
}
UO.AddObject("next_loot", item);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Exclude only one color of the robe - script function

**Parameters and execution flow:**

- 0x1F03 - graphic robe; 0x0044 is an example of a protected color. Robu of another hue search allows. This is protection from selection by filtering search, not from direct MoveItem by the known ID.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddIgnoreList("keep_colored", 0x1F03, 0x0044);
    UO.SelectIgnoreList("keep_colored");
    var robe = UO.FindType(0x1F03, -1, "backpack");
    if (Truth(robe != ""))
    {
        UO.AddObject("candidate_robe", robe);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Create two independent sets and include one - the script class

**Parameters and execution flow:**

- Rules are stored in both lists. To exclude both gold and robes at the same time, add both type to the same list.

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
        UO.AddIgnoreList("skip_gold", 0x0EED);
        UO.AddIgnoreList("skip_robes", 0x1F03);
        UO.SelectIgnoreList("skip_gold");
        UO.SelectIgnoreList("skip_robes");
        return null;
    }
}
```
