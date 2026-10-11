[Українська](UO-Topic-search) · [Русский](RU-UO-Topic-search) · [English](EN-UO-Topic-search) · [Deutsch](DE-UO-Topic-search) · [Français](FR-UO-Topic-search) · [Italiano](IT-UO-Topic-search) · [Español](ES-UO-Topic-search) · [繁體中文](ZH-TW-UO-Topic-search) · [日本語](JA-UO-Topic-search) · [한국어](KO-UO-Topic-search)

# Search

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Selecting a search area and filters, processing the result, list of items found and exceptions. Check the “not found” value using the command card: serial, quantity and list - different results.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Search Items | [UO.FindType](EN-UO-Topic-search#uo-findtype) · [UO.FindTypeEx](EN-UO-Topic-search#uo-findtypeex) · [UO.FindTypesArrayEx](EN-UO-Topic-search#uo-findtypesarrayex) · [UO.FindAnyType](EN-UO-Topic-search#uo-findanytype) |
| Search Mobiles | [UO.FindMobile](EN-UO-Topic-search#uo-findmobile) · [UO.FindType](EN-UO-Topic-search#uo-findtype) |
| Search Players | [UO.FindMobile](EN-UO-Topic-search#uo-findmobile) · [UO.FindType](EN-UO-Topic-search#uo-findtype) |
| Search NPC | [UO.FindMobile](EN-UO-Topic-search#uo-findmobile) · [UO.FindType](EN-UO-Topic-search#uo-findtype) |
| Search Monsters | [UO.FindMobile](EN-UO-Topic-search#uo-findmobile) · [UO.FindType](EN-UO-Topic-search#uo-findtype) |
| Search by Serial | [UO.Exists](EN-UO-Topic-items#uo-exists) · [UO.GetSerial](EN-UO-Topic-items#uo-getserial) |
| Search by Type | [UO.FindType](EN-UO-Topic-search#uo-findtype) · [UO.FindTypeEx](EN-UO-Topic-search#uo-findtypeex) · [UO.FindTypesArrayEx](EN-UO-Topic-search#uo-findtypesarrayex) |
| Search by Notoriety | [UO.FindByNotoriety](EN-UO-Topic-search#uo-findbynotoriety) · [UO.FindNotoriety](EN-UO-Topic-search#uo-findnotoriety) |
| Search by Distance | [UO.FindDistance](EN-UO-Topic-search#uo-finddistance) · [UO.FindType](EN-UO-Topic-search#uo-findtype) |
| Search by Coordinates | [UO.FindAtCoord](EN-UO-Topic-search#uo-findatcoord) |
| Search by Z | [UO.FindVertical](EN-UO-Topic-search#uo-findvertical) · [UO.FindType](EN-UO-Topic-search#uo-findtype) |
| Search Ground | [UO.FindType](EN-UO-Topic-search#uo-findtype) · [UO.CountGround](EN-UO-Topic-search#uo-countground) |
| Search Containers | [UO.FindTypeEx](EN-UO-Topic-search#uo-findtypeex) · [UO.OpenContainer](EN-UO-Topic-containers#uo-opencontainer) |
| FindList | [UO.AddFindList](EN-UO-Topic-search#uo-addfindlist) · [UO.FindList](EN-UO-Topic-search#uo-findlist) · [UO.GetFindedList](EN-UO-Topic-search#uo-getfindedlist) · [UO.GetFoundItems](EN-UO-Topic-search#uo-getfounditems) · [UO.FindItem](EN-UO-Topic-search#uo-finditem) · [UO.FindCount](EN-UO-Topic-search#uo-findcount) · [UO.FindQuantity](EN-UO-Topic-search#uo-findquantity) · [UO.FindFullQuantity](EN-UO-Topic-search#uo-findfullquantity) |
| Ignore Lists | [UO.Ignore](EN-UO-Topic-search-Part-2#uo-ignore) · [UO.IgnoreOff](EN-UO-Topic-search-Part-2#uo-ignoreoff) · [UO.IgnoreReset](EN-UO-Topic-search-Part-2#uo-ignorereset) · [UO.AddIgnoreList](EN-UO-Topic-search#uo-addignorelist) · [UO.SelectIgnoreList](EN-UO-Topic-search-Part-2#uo-selectignorelist) |
| Bad Objects | [UO.SetBadObject](EN-UO-Topic-search-Part-2#uo-setbadobject) · [UO.ClearBadObjectList](EN-UO-Topic-search#uo-clearbadobjectlist) |
| Bad Locations | [UO.SetBadLocation](EN-UO-Topic-search-Part-2#uo-setbadlocation) · [UO.ClearBadLocationList](EN-UO-Topic-search#uo-clearbadlocationlist) |

<a id="все-команды-темы"></a>
## All theme commands

### Search Items

[UO.FindType](EN-UO-Topic-search#uo-findtype) · [UO.FindTypeEx](EN-UO-Topic-search#uo-findtypeex) · [UO.FindTypesArrayEx](EN-UO-Topic-search#uo-findtypesarrayex) · [UO.FindAnyType](EN-UO-Topic-search#uo-findanytype) · [UO.FindAtCoord](EN-UO-Topic-search#uo-findatcoord) · [UO.FindItem](EN-UO-Topic-search#uo-finditem) · [UO.FindCount](EN-UO-Topic-search#uo-findcount) · [UO.FindQuantity](EN-UO-Topic-search#uo-findquantity) · [UO.FindFullQuantity](EN-UO-Topic-search#uo-findfullquantity) · [UO.Count](EN-UO-Topic-search#uo-count) · [UO.CountEx](EN-UO-Topic-search#uo-countex) · [UO.CountGround](EN-UO-Topic-search#uo-countground) · [UO.GetWorldItems](EN-UO-Topic-search#uo-getworlditems) · [UO.GetFoundItems](EN-UO-Topic-search#uo-getfounditems) · [UO.GetFindedList](EN-UO-Topic-search#uo-getfindedlist)

### Search Mobiles

[UO.FindMobile](EN-UO-Topic-search#uo-findmobile) · [UO.FindMan](EN-UO-Topic-search#uo-findman) · [UO.FindByNotoriety](EN-UO-Topic-search#uo-findbynotoriety) · [UO.FindNotoriety](EN-UO-Topic-search#uo-findnotoriety)

### Search by Distance / Z

[UO.FindDistance](EN-UO-Topic-search#uo-finddistance) · [UO.FindVertical](EN-UO-Topic-search#uo-findvertical)

### FindList

[UO.AddFindList](EN-UO-Topic-search#uo-addfindlist) · [UO.ClearFindList](EN-UO-Topic-search#uo-clearfindlist) · [UO.DeleteFindList](EN-UO-Topic-search#uo-deletefindlist) · [UO.FindList](EN-UO-Topic-search#uo-findlist) · [UO.InfoFindList](EN-UO-Topic-search-Part-2#uo-infofindlist) · [UO.MFGI](EN-UO-Topic-search-Part-2#uo-mfgi)

### Ignore Lists

[UO.Ignore](EN-UO-Topic-search-Part-2#uo-ignore) · [UO.IgnoreOff](EN-UO-Topic-search-Part-2#uo-ignoreoff) · [UO.IgnoreReset](EN-UO-Topic-search-Part-2#uo-ignorereset) · [UO.AddIgnoreList](EN-UO-Topic-search#uo-addignorelist) · [UO.ClearIgnoreList](EN-UO-Topic-search#uo-clearignorelist) · [UO.DeleteIgnoreList](EN-UO-Topic-search#uo-deleteignorelist) · [UO.SelectIgnoreList](EN-UO-Topic-search-Part-2#uo-selectignorelist) · [UO.GetIgnoreList](EN-UO-Topic-search#uo-getignorelist)

### Bad Objects

[UO.SetBadObject](EN-UO-Topic-search-Part-2#uo-setbadobject) · [UO.ClearBadObjectList](EN-UO-Topic-search#uo-clearbadobjectlist)

### Bad Locations

[UO.SetBadLocation](EN-UO-Topic-search-Part-2#uo-setbadlocation) · [UO.ClearBadLocationList](EN-UO-Topic-search#uo-clearbadlocationlist)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.FindType

[Parameters, result and all scenarios](EN-UO-Topic-search#uo-findtype)

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold == ""))
{
    UO.Print("Gold was not found in the loaded backpack");
}
else
{
    UO.Print("Gold serial: " + gold);
    UO.Info(gold);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.FindFullQuantity

[Parameters, result and all scenarios](EN-UO-Topic-search#uo-findfullquantity)

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindFullQuantity();
UO.Print(Convert.ToString(value));
```

## Reference parts

[1](EN-UO-Topic-search) · [2](EN-UO-Topic-search-Part-2)

## Complete command reference

---

<a name="uo-addfindlist"></a>
## UO.AddFindList

[Українська](UO-Topic-search#uo-addfindlist) · [Русский](RU-UO-Topic-search#uo-addfindlist) · [English](EN-UO-Topic-search#uo-addfindlist) · [Deutsch](DE-UO-Topic-search#uo-addfindlist) · [Français](FR-UO-Topic-search#uo-addfindlist) · [Italiano](IT-UO-Topic-search#uo-addfindlist) · [Español](ES-UO-Topic-search#uo-addfindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-addfindlist) · [日本語](JA-UO-Topic-search#uo-addfindlist) · [한국어](KO-UO-Topic-search#uo-addfindlist)

<a name="uo-addfindlist-c-signatures"></a>
### C# signatures

```csharp
void UO.AddFindList(object? arg0, object? arg1);
void UO.AddFindList(object? arg0, object? arg1, object? arg2);
```

Adds the type/hue rule to the named set for UO.FindList. The set allows you to repeatedly search for several types of objects or mobiles and set the priority of the types by the order of addition.

<a name="uo-addfindlist-parameters"></a>
### Parameters

- `list` — The name of the ruleset, for example "loot". Pass the string without the |: this character is used as a separator within the record. The name is not case sensitive. This is not a serial container or an array of found items.
- `type` — Graphic/type of the item or body mobile, not its serial. Typically int 0..65535, including 0x0EED; -1 or 0xFFFF means any type when searching. Provide one value per entry. Several types are added by separate calls.
- `color` — Hue of an object/body, not RGB. int 0..65535; 0 - regular hue 0, -1 or 0xFFFF - any. In AddFindList, skipping color means any hue when searching.

<a name="uo-addfindlist-return-value"></a>
### Return value

void: No return value. Do not assign the call to a variable and do not test it on true/1. The state of the definitions can be output UO.InfoFindList(); the search itself is launched separately via UO.FindList().

<a name="uo-addfindlist-behavior"></a>
### Behavior

- Definitions are in the state of the given script runtime. An independent other runtime has its own set; closing the IDE window does not clear these rules. This is not a settings file or a list of global game objects.
- AddFindList appends the entry to the end; repetitions are not deleted. To re-provision your kit, first call ClearFindList("name"). Changing definitions does not clear FindItem/FindCount/GetFoundItems that have already been received.
- The record stores text fields. The numeric literal 0x0EED is stored as "3821", the string "0x0EED" is stored as "0x0EED". The search converts both options into a number, and DeleteFindList compares the stored text. Use the same form when adding and deleting.
- The unknown name in FindList is not an empty registered set: the engine attempts to parse it as a list of numeric types. A non-numeric name causes a conversion error. After deleting the last entry, create a new set before searching for that name.
- The arguments are stored immediately; the numeric type/hue check is performed at FindList. AddFindList does not search for, transfer items or add serial to Ignore.

<a name="uo-addfindlist-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-addfindlist-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.AddFindList");
UO.AddFindList("simple_loot", 0x0EED);
```

<a name="uo-addfindlist-1-prepare-your-own-loot-set-and-get-results---direct-script"></a>
#### 1. Prepare your own loot set and get results - direct script

**Parameters and execution flow:**

- 0x0EED - gold, 0x0F7A - second graphic of the set. For other server data, replace graphics. The complete BuildLoot procedure is given above.
- FindCount(item) reads the number of units of a particular stack; GetFoundItems contains distinct serial. This example does not perform any transfer.

```csharp
BuildLoot();
var first = UO.FindList("loot", "ground", 2, -1, false, 5, false);
if (Truth(first == ""))
{
    UO.Print("No matching loot nearby");
    return null;
}
var items = UO.GetFoundItems();
foreach (var item in items)
{
    UO.Print(UO.GetName(item) + " | stack: " + Convert.ToString(UO.FindCount(item)));
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addfindlist-2-search-only-for-an-item-of-the-desired-color-in-the-backpack---script-function"></a>
#### 2. Search only for an item of the desired color in the backpack - script function

**Parameters and execution flow:**

- 0x0044 filters hue; this is not serial. backpack searches for the direct contents of the backpack. AddObject saves the selected object under a name in this runtime.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("colored");
    UO.AddFindList("colored", 0x0EED, 0x0044);
    var first = UO.FindList("colored", "backpack");
    if (Truth(first != ""))
    {
        UO.AddObject("colored_item", first);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addfindlist-3-body-types-and-multiple-notoriety-values---script-class"></a>
#### 3. Body types and multiple notoriety values ​​- script class

**Parameters and execution flow:**

- In each entry, the missing color means any hue. The line "5|6" allows two notoriety codes; this filter excludes regular Items. Search does not attack or launch Follow.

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
        UO.ClearFindList("watch");
        UO.AddFindList("watch", 0x0190);
        UO.AddFindList("watch", 0x0191);
        var nearby = UO.FindList("watch", "ground", 12, "5|6", true, 10);
        if (Truth(nearby != ""))
        {
            UO.AddObject("watched_mobile", nearby);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-addignorelist"></a>
## UO.AddIgnoreList

[Українська](UO-Topic-search#uo-addignorelist) · [Русский](RU-UO-Topic-search#uo-addignorelist) · [English](EN-UO-Topic-search#uo-addignorelist) · [Deutsch](DE-UO-Topic-search#uo-addignorelist) · [Français](FR-UO-Topic-search#uo-addignorelist) · [Italiano](IT-UO-Topic-search#uo-addignorelist) · [Español](ES-UO-Topic-search#uo-addignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-addignorelist) · [日本語](JA-UO-Topic-search#uo-addignorelist) · [한국어](KO-UO-Topic-search#uo-addignorelist)

<a name="uo-addignorelist-c-signatures"></a>
### C# signatures

```csharp
void UO.AddIgnoreList(object? arg0, object? arg1);
void UO.AddIgnoreList(object? arg0, object? arg1, object? arg2);
```

Prepares a named set of things that should be skipped when searching: for example, do not select gold or do not select things of a certain color. The rule is specified by type and hue, so it applies to all suitable objects, including those that appear later. After setting, enable dialing via SelectIgnoreList.

<a name="uo-addignorelist-parameters"></a>
### Parameters

- `list` — Arbitrary non-empty name, for example "loot_skip". The name is not case sensitive. This is not the name of the item, not the serial container, and not the name of FindList.
- `type` - Graphic/type of an item or body mobile. For example, 0x0EED is gold, 0x0191 is a female human body. Number or numeric string ("0x0EED", "3821"); -1/other negative/0xFFFF - any type. Values ​​greater than 65535 are not allowed. For multiple type add multiple rules.
- `color` - Hue: 0 - uncolored only, 0x0044 - example of exact color; negative or 0xFFFF - any. Values ​​greater than 65535 are not allowed. In Add the default is 1. Type and hue within one rule are connected by an AND condition; different rules - OR.

<a name="uo-addignorelist-return-value"></a>
### Return value

void - no value. Use on a separate line without var result = and without checking =true. The command changes the local filter; does not return the number of items and does not send anything to the server.

<a name="uo-addignorelist-behavior"></a>
### Behavior

- Adds to the list specified by the FIRST argument, regardless of the currently selected list. Repeated numerically identical pairs are not duplicated.
- The named list contains the graphic/type + hue rules, and the regular Ignore list contains the specific serial. These are different filters: they are combined when the search supports them. Objects remain visible and accessible to direct UseObject/MoveItem; This is not Hide or a ban on actions.
- The list name is not case sensitive; edge spaces are removed. One named list is active, initially default. AddIgnoreList does not select it automatically. SelectIgnoreList("") disables the named filter only.
- The rules apply to new searches, including items uploaded AFTER they were added. The already received array and the previous result FindCount are not recalculated until a new search. Don't select a list with the rule -1,-1 unless you want to exclude everything.
- The filter takes into account FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx and extended selections GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, where provided, bypasses both serial and type/hue. The full enumeration GetContent/GetEquipment, GetWorldItems() without arguments, and the verbal FindMobile(human,near,...) do not use these rules.
- GetIgnoreList returns only explicitly added serial; the rows of the named list are not included in this array. IgnoreReset clears the entire serial filter, IgnoreOff(serial) removes one serial exception; the named rules are preserved. ClearIgnoreList() without arguments clears both views.
- The state belongs to the general state of the client profile scripts; the change affects other scripts with this state. The settings are included in the saved snapshot. After changing the rules, another script can already perform a search with the previously taken snapshot - the next search will see the update.

<a name="uo-addignorelist-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-addignorelist-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.AddIgnoreList");
UO.AddIgnoreList("simple_skip", 0x0EED);
```

<a name="uo-addignorelist-1-skip-all-stacks-of-gold-when-searching-on-the-ground---direct-script"></a>
#### 1. Skip all stacks of gold when searching on the ground - direct script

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

<a name="uo-addignorelist-2-exclude-only-one-color-of-the-robe---script-function"></a>
#### 2. Exclude only one color of the robe - script function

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

<a name="uo-addignorelist-3-create-two-independent-sets-and-include-one---the-script-class"></a>
#### 3. Create two independent sets and include one - the script class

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

---

<a name="uo-clearbadlocationlist"></a>
## UO.ClearBadLocationList

[Українська](UO-Topic-search#uo-clearbadlocationlist) · [Русский](RU-UO-Topic-search#uo-clearbadlocationlist) · [English](EN-UO-Topic-search#uo-clearbadlocationlist) · [Deutsch](DE-UO-Topic-search#uo-clearbadlocationlist) · [Français](FR-UO-Topic-search#uo-clearbadlocationlist) · [Italiano](IT-UO-Topic-search#uo-clearbadlocationlist) · [Español](ES-UO-Topic-search#uo-clearbadlocationlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearbadlocationlist) · [日本語](JA-UO-Topic-search#uo-clearbadlocationlist) · [한국어](KO-UO-Topic-search#uo-clearbadlocationlist)

<a name="uo-clearbadlocationlist-c-signatures"></a>
### C# signatures

```csharp
void UO.ClearBadLocationList();
```

Deletes all pairs saved by SetBadLocation.

<a name="uo-clearbadlocationlist-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-clearbadlocationlist-return-value"></a>
### Return value

void - no return value. Call on a separate line; it's not true/false or number of steps.

<a name="uo-clearbadlocationlist-behavior"></a>
### Behavior

- Does not change the map, characters or obstacles on the server. Only the application runtime list is cleared.
- The already received path array and the snapshot of the prohibitions of the running route are not changed. For a new result, repeat the path request or start the movement again. The list SetBadObject is cleared separately.

<a name="uo-clearbadlocationlist-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-clearbadlocationlist-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.ClearBadLocationList");
UO.ClearBadLocationList();
```

<a name="uo-clearbadlocationlist-1-clear-list---direct-script"></a>
#### 1. Clear list - direct script

**Parameters and execution flow:**

- There are no parameters.
- There is no return value.

```csharp
UO.ClearBadLocationList();
```

<a name="uo-clearbadlocationlist-2-start-a-new-set-of-prohibitions---script-function"></a>
#### 2. Start a new set of prohibitions - script function

**Parameters and execution flow:**

- First, the previous pairs are deleted, then a new one is added.
- This is not a physical obstacle or a change to the client card.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadLocationList();
    UO.SetBadLocation(1445, 1690);
    return null;
}
```

<a name="uo-clearbadlocationlist-3-repeat-calculation-after-cleaning---scenario-class"></a>
#### 3. Repeat calculation after cleaning - scenario class

**Parameters and execution flow:**

- The goal is four cells to the east, Optimized=true, Accuracy=0.
- An empty array after clearing may be due to a common obstruction or search limit.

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
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
        if (Truth(ArrayLength(path) == 0))
        {
            UO.Print("No complete path under current constraints");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-clearbadobjectlist"></a>
## UO.ClearBadObjectList

[Українська](UO-Topic-search#uo-clearbadobjectlist) · [Русский](RU-UO-Topic-search#uo-clearbadobjectlist) · [English](EN-UO-Topic-search#uo-clearbadobjectlist) · [Deutsch](DE-UO-Topic-search#uo-clearbadobjectlist) · [Français](FR-UO-Topic-search#uo-clearbadobjectlist) · [Italiano](IT-UO-Topic-search#uo-clearbadobjectlist) · [Español](ES-UO-Topic-search#uo-clearbadobjectlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearbadobjectlist) · [日本語](JA-UO-Topic-search#uo-clearbadobjectlist) · [한국어](KO-UO-Topic-search#uo-clearbadobjectlist)

<a name="uo-clearbadobjectlist-c-signatures"></a>
### C# signatures

```csharp
void UO.ClearBadObjectList();
```

Removes all type/hue/radius rules added by SetBadObject in the current runtime.

<a name="uo-clearbadobjectlist-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-clearbadobjectlist-return-value"></a>
### Return value

void - no return value. Call on a separate line; it's not true/false or number of steps.

<a name="uo-clearbadobjectlist-behavior"></a>
### Behavior

- There are no parameters. Calling again when the list is empty is safe.
- Does not cleanse SetBadLocation or remove natural obstructions. A new movement or path request uses the cleared list; the previously started route saves its own snapshot.

<a name="uo-clearbadobjectlist-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-clearbadobjectlist-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.ClearBadObjectList");
UO.ClearBadObjectList();
```

<a name="uo-clearbadobjectlist-1-reset-item-rules---direct-script"></a>
#### 1. Reset Item Rules - Direct Script

**Parameters and execution flow:**

- There are no arguments; the call is recorded on a separate line.
- There is no true/false result and no number of rules removed.

```csharp
UO.ClearBadObjectList();
```

<a name="uo-clearbadobjectlist-2-replace-rule-set---script-function"></a>
#### 2. Replace Rule Set - Script Function

**Parameters and execution flow:**

- After clearing, only type=0x398C of any color is added.
- Radius=2 excludes a 5×5 square around suitable items in the next route.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, -1, 2);
    return null;
}
```

<a name="uo-clearbadobjectlist-3-recalculate-path-after-complete-reset-of-application-prohibitions---script-class"></a>
#### 3. Recalculate path after complete reset of application prohibitions - script class

**Parameters and execution flow:**

- The two lists are independent: both commands are called to reset both.
- The three squares to the east are an example of a target. Map passability, altitude and search limit are preserved; an empty array is still a valid result.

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
        UO.ClearBadObjectList();
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-clearfindlist"></a>
## UO.ClearFindList

[Українська](UO-Topic-search#uo-clearfindlist) · [Русский](RU-UO-Topic-search#uo-clearfindlist) · [English](EN-UO-Topic-search#uo-clearfindlist) · [Deutsch](DE-UO-Topic-search#uo-clearfindlist) · [Français](FR-UO-Topic-search#uo-clearfindlist) · [Italiano](IT-UO-Topic-search#uo-clearfindlist) · [Español](ES-UO-Topic-search#uo-clearfindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearfindlist) · [日本語](JA-UO-Topic-search#uo-clearfindlist) · [한국어](KO-UO-Topic-search#uo-clearfindlist)

<a name="uo-clearfindlist-c-signatures"></a>
### C# signatures

```csharp
void UO.ClearFindList();
void UO.ClearFindList(object? arg0);
```

Removes the definitions of one named search set or all sets AddFindList of the current runtime. Used before re-configuring filters to prevent rules from piling up.

<a name="uo-clearfindlist-parameters"></a>
### Parameters

- `list` — The name of the ruleset, for example "loot". Pass the string without the |: this character is used as a separator within the record. The name is not case sensitive. This is not a serial container or an array of found items. If the argument is missing, ALL definitions of AddFindList in this runtime are removed.

<a name="uo-clearfindlist-return-value"></a>
### Return value

void: No return value. Do not assign the call to a variable and do not test it on true/1. The state of the definitions can be output UO.InfoFindList(); the search itself is launched separately via UO.FindList().

<a name="uo-clearfindlist-behavior"></a>
### Behavior

- Definitions are in the state of the given script runtime. An independent other runtime has its own set; closing the IDE window does not clear these rules. This is not a settings file or a list of global game objects.
- AddFindList appends the entry to the end; repetitions are not deleted. To re-provision your kit, first call ClearFindList("name"). Changing definitions does not clear FindItem/FindCount/GetFoundItems that have already been received.
- The record stores text fields. The numeric literal 0x0EED is stored as "3821", the string "0x0EED" is stored as "0x0EED". The search converts both options into a number, and DeleteFindList compares the stored text. Use the same form when adding and deleting.
- The unknown name in FindList is not an empty registered set: the engine attempts to parse it as a list of numeric types. A non-numeric name causes a conversion error. After deleting the last entry, create a new set before searching for that name.
- A non-existent name is safe: nothing is deleted. The command does not remove game items, clear Ignore, or cancel movement.

<a name="uo-clearfindlist-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-clearfindlist-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.ClearFindList");
UO.ClearFindList();
```

<a name="uo-clearfindlist-1-re-configuring-one-set---direct-script"></a>
#### 1. Re-configuring one set - direct script

**Parameters and execution flow:**

- Inside BuildLoot only loot is cleared. Other named sets of this script are preserved.

```csharp
BuildLoot();
BuildLoot();
UO.InfoFindList();

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}
```

<a name="uo-clearfindlist-2-replace-seasonal-set-keep-spare---script-function"></a>
#### 2. Replace seasonal set, keep spare - script function

**Parameters and execution flow:**

- The SEASON register is not important. reserve remains; in season there is now only a new type/hue. After cleaning, the record is first added, then search by name is allowed.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddFindList("reserve", 0x0EED);
    UO.AddFindList("season", 0x0F7A);
    UO.ClearFindList("SEASON");
    UO.AddFindList("season", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="uo-clearfindlist-3-full-reset-before-new-script-mode---script-class"></a>
#### 3. Full reset before new script mode - script class

**Parameters and execution flow:**

- ClearFindList() affects all definitions of the current runtime, so a self-named form is usually better for a library procedure.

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
        UO.AddFindList("old_loot", 0x0EED);
        UO.AddFindList("old_watch", 0x0190);
        UO.AddFindList("old_watch", 0x0191);
        UO.ClearFindList();
        UO.AddFindList("current", 0x0F7A, -1);
        var found = UO.FindList("current", "backpack");
        if (Truth(found != ""))
        {
            UO.AddObject("current_supply", found);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-clearignorelist"></a>
## UO.ClearIgnoreList

[Українська](UO-Topic-search#uo-clearignorelist) · [Русский](RU-UO-Topic-search#uo-clearignorelist) · [English](EN-UO-Topic-search#uo-clearignorelist) · [Deutsch](DE-UO-Topic-search#uo-clearignorelist) · [Français](FR-UO-Topic-search#uo-clearignorelist) · [Italiano](IT-UO-Topic-search#uo-clearignorelist) · [Español](ES-UO-Topic-search#uo-clearignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearignorelist) · [日本語](JA-UO-Topic-search#uo-clearignorelist) · [한국어](KO-UO-Topic-search#uo-clearignorelist)

<a name="uo-clearignorelist-c-signatures"></a>
### C# signatures

```csharp
void UO.ClearIgnoreList();
void UO.ClearIgnoreList(object? arg0);
```

Resets search exceptions. With a name - only one set of type/hue. Without arguments - all named sets and all serial added via Ignore. It is useful to start a new sort with clean rules.

<a name="uo-clearignorelist-parameters"></a>
### Parameters

- `list` — Arbitrary non-empty name, for example "loot_skip". The name is not case sensitive. This is not the name of the item, not the serial container, and not the name of FindList. Optional. Its absence means a general reset, not just the active list.

<a name="uo-clearignorelist-return-value"></a>
### Return value

void - no value. Use on a separate line without var result = and without checking =true. The command changes the local filter; does not return the number of items and does not send anything to the server.

<a name="uo-clearignorelist-behavior"></a>
### Behavior

- ClearIgnoreList("name") is equivalent in result to DeleteIgnoreList("name"). An empty string is not allowed here; to disable without deleting use SelectIgnoreList("").
- The named list contains the graphic/type + hue rules, and the regular Ignore list contains the specific serial. These are different filters: they are combined when the search supports them. Objects remain visible and accessible to direct UseObject/MoveItem; This is not Hide or a ban on actions.
- The list name is not case sensitive; edge spaces are removed. One named list is active, initially default. AddIgnoreList does not select it automatically. SelectIgnoreList("") disables the named filter only.
- The rules apply to new searches, including items uploaded AFTER they were added. The already received array and the previous result FindCount are not recalculated until a new search. Don't select a list with the rule -1,-1 unless you want to exclude everything.
- The filter takes into account FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx and extended selections GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, where provided, bypasses both serial and type/hue. The full enumeration GetContent/GetEquipment, GetWorldItems() without arguments, and the verbal FindMobile(human,near,...) do not use these rules.
- GetIgnoreList returns only explicitly added serial; the rows of the named list are not included in this array. IgnoreReset clears the entire serial filter, IgnoreOff(serial) removes one serial exception; the named rules are preserved. ClearIgnoreList() without arguments clears both views.
- The state belongs to the general state of the client profile scripts; the change affects other scripts with this state. The settings are included in the saved snapshot. After changing the rules, another script can already perform a search with the previously taken snapshot - the next search will see the update.

<a name="uo-clearignorelist-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-clearignorelist-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.ClearIgnoreList");
UO.ClearIgnoreList();
```

<a name="uo-clearignorelist-1-clear-temporary-set-keeping-the-rest---direct-script"></a>
#### 1. Clear temporary set, keeping the rest - direct script

**Parameters and execution flow:**

- Removed temporary, keep continues to exclude robes. The regular serial list is not cleared.

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.AddIgnoreList("keep", 0x1F03);
UO.ClearIgnoreList("temporary");
UO.SelectIgnoreList("keep");
```

<a name="uo-clearignorelist-2-start-searching-without-previous-exceptions---script-function"></a>
#### 2. Start searching without previous exceptions - script function

**Parameters and execution flow:**

- Without arguments, both types of exceptions are thrown. Old variables/arrays are not cleared. The new FindType regenerates the result.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearIgnoreList();
    var item = UO.FindType(0x0EED, -1, "ground");
    if (Truth(item != ""))
    {
        UO.AddObject("fresh_gold", item);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clearignorelist-3-replace-set-contents---script-class"></a>
#### 3. Replace Set Contents - Script Class

**Parameters and execution flow:**

- Old sorting rules have been removed before new ones are added: all gold and only the 0x0044 coloring on the robe. Between separate commands, another script may see an intermediate state.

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
        UO.ClearIgnoreList("sorting");
        UO.AddIgnoreList("sorting", 0x0EED);
        UO.AddIgnoreList("sorting", 0x1F03, 0x0044);
        UO.SelectIgnoreList("sorting");
        return null;
    }
}
```

---

<a name="uo-count"></a>
## UO.Count

[Українська](UO-Topic-search#uo-count) · [Русский](RU-UO-Topic-search#uo-count) · [English](EN-UO-Topic-search#uo-count) · [Deutsch](DE-UO-Topic-search#uo-count) · [Français](FR-UO-Topic-search#uo-count) · [Italiano](IT-UO-Topic-search#uo-count) · [Español](ES-UO-Topic-search#uo-count) · [繁體中文](ZH-TW-UO-Topic-search#uo-count) · [日本語](JA-UO-Topic-search#uo-count) · [한국어](KO-UO-Topic-search#uo-count)

<a name="uo-count-c-signatures"></a>
### C# signatures

```csharp
int UO.Count(object? arg0);
int UO.Count(object? arg0, object? arg1);
int UO.Count(object? arg0, object? arg1, object? arg2);
```

Performs a search and summarizes the units of found items.

<a name="uo-count-parameters"></a>
### Parameters

- `type` — Graphic/type of item (for example 0x0EED), not serial. -1 or 0xFFFF - any type.
- `ObjType` — Graphic/type of item (for example 0x0EED), not serial. -1 or 0xFFFF - any type.
- `color` — Hue of the item; -1 or 0xFFFF - any color. In Count(type) and CountGround(type) the default is 1.
- `Color` — Hue of the item; -1 or 0xFFFF - any color. In Count(type) and CountGround(type) the default is 1.
- `container` - In Count(type,color,container): my or numeric -1 - all items whose root owner is self (including equipment and nested bags); backpack/serial — the contents of the specified container are recursive; UO.Ground(), explicit 0/"0", ground or 1 - items and Mobile on the ground. In CountEx the numeric -1 and 0xFFFFFFFF also mean ground, but the concrete serial only means direct content. CountEx takes backpack and names AddObject; unknown name causes script error. Check the resulting serial before calling: an explicit null selects the ground rather than the missing container.
- `Container` - In Count(type,color,container): my or numeric -1 - all items whose root owner is self (including equipment and nested bags); backpack/serial — the contents of the specified container are recursive; UO.Ground(), explicit 0/"0", ground or 1 - items and Mobile on the ground. In CountEx the numeric -1 and 0xFFFFFFFF also mean ground, but the concrete serial only means direct content. CountEx takes backpack and names AddObject; unknown name causes script error. Check the resulting serial before calling: an explicit null selects the ground rather than the missing container.

<a name="uo-count-return-value"></a>
### Return value

int — sum max(1, Amount) of items found; Every Mobile adds 1. 0 no matches. This is the number of units, not the number of stacks. FindItem, FindCount, FindFullQuantity and GetFoundItems are updated at the same time.

<a name="uo-count-behavior"></a>
### Behavior

- Count, with one or two arguments, looks for items owned by self, including equipment and nested bags. CountGround always searches for ground, including matching Mobile, but excluding self.
- Count(type,color,serial) traverses nested bags, CountEx(type,color,serial) traverses direct contents only. Constraints FindDistance/FindVertical apply to land; Ignore applies to found objects.
- The result depends on the contents of the containers already received. There is no automatic opening or server request for a complete inventory.

<a name="uo-count-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-count-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Count(0x0EED, -1, "backpack");
UO.Print("Count: " + Convert.ToString(result));
```

<a name="uo-count-1-calculate-gold-units---direct-script"></a>
#### 1. Calculate gold units - direct script

**Parameters and execution flow:**

- type=0x0EED, color=-1. Area - backpack; consider the recursivity difference Count/CountEx.
- One foot from 1000 dast units=1000, not 1.

```csharp
var units = UO.Count(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-count-2-show-units-and-number-of-objects-separately---script-function"></a>
#### 2. Show Units and Number of Objects Separately - Script Function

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

<a name="uo-count-3-continue-only-if-there-is-enough-quantity---scenario-class"></a>
#### 3. Continue only if there is enough quantity - scenario class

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

---

<a name="uo-countex"></a>
## UO.CountEx

[Українська](UO-Topic-search#uo-countex) · [Русский](RU-UO-Topic-search#uo-countex) · [English](EN-UO-Topic-search#uo-countex) · [Deutsch](DE-UO-Topic-search#uo-countex) · [Français](FR-UO-Topic-search#uo-countex) · [Italiano](IT-UO-Topic-search#uo-countex) · [Español](ES-UO-Topic-search#uo-countex) · [繁體中文](ZH-TW-UO-Topic-search#uo-countex) · [日本語](JA-UO-Topic-search#uo-countex) · [한국어](KO-UO-Topic-search#uo-countex)

<a name="uo-countex-c-signatures"></a>
### C# signatures

```csharp
int UO.CountEx(object? arg0, object? arg1, object? arg2);
```

Performs a search and summarizes the units of found items.

<a name="uo-countex-parameters"></a>
### Parameters

- `type` — Graphic/type of item (for example 0x0EED), not serial. -1 or 0xFFFF - any type.
- `ObjType` — Graphic/type of item (for example 0x0EED), not serial. -1 or 0xFFFF - any type.
- `color` — Hue of the item; -1 or 0xFFFF - any color. In Count(type) and CountGround(type) the default is 1.
- `Color` — Hue of the item; -1 or 0xFFFF - any color. In Count(type) and CountGround(type) the default is 1.
- `container` - In Count(type,color,container): my or numeric -1 - all items whose root owner is self (including equipment and nested bags); backpack/serial — the contents of the specified container are recursive; UO.Ground(), explicit 0/"0", ground or 1 - items and Mobile on the ground. In CountEx the numeric -1 and 0xFFFFFFFF also mean ground, but the concrete serial only means direct content. CountEx takes backpack and names AddObject; unknown name causes script error. Check the resulting serial before calling: an explicit null selects the ground rather than the missing container.
- `Container` - In Count(type,color,container): my or numeric -1 - all items whose root owner is self (including equipment and nested bags); backpack/serial — the contents of the specified container are recursive; UO.Ground(), explicit 0/"0", ground or 1 - items and Mobile on the ground. In CountEx the numeric -1 and 0xFFFFFFFF also mean ground, but the concrete serial only means direct content. CountEx takes backpack and names AddObject; unknown name causes script error. Check the resulting serial before calling: an explicit null selects the ground rather than the missing container.

<a name="uo-countex-return-value"></a>
### Return value

int — sum max(1, Amount) of items found; Every Mobile adds 1. 0 no matches. This is the number of units, not the number of stacks. FindItem, FindCount, FindFullQuantity and GetFoundItems are updated at the same time.

<a name="uo-countex-behavior"></a>
### Behavior

- Count, with one or two arguments, looks for items owned by self, including equipment and nested bags. CountGround always searches for ground, including matching Mobile, but excluding self.
- Count(type,color,serial) traverses nested bags, CountEx(type,color,serial) traverses direct contents only. Constraints FindDistance/FindVertical apply to land; Ignore applies to found objects.
- The result depends on the contents of the containers already received. There is no automatic opening or server request for a complete inventory.

<a name="uo-countex-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-countex-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.CountEx(0x0EED, -1, "backpack");
UO.Print("CountEx: " + Convert.ToString(result));
```

<a name="uo-countex-1-calculate-gold-units---direct-script"></a>
#### 1. Calculate gold units - direct script

**Parameters and execution flow:**

- type=0x0EED, color=-1. Area - backpack; consider the recursivity difference Count/CountEx.
- One foot from 1000 dast units=1000, not 1.

```csharp
var units = UO.CountEx(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-countex-2-show-units-and-number-of-objects-separately---script-function"></a>
#### 2. Show Units and Number of Objects Separately - Script Function

**Parameters and execution flow:**

- FindCount is read immediately after Count, before another search.
- Two stacks of 50 yield 2 items and 100 units.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.CountEx(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="uo-countex-3-continue-only-if-there-is-enough-quantity---scenario-class"></a>
#### 3. Continue only if there is enough quantity - scenario class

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
        var units = UO.CountEx(0x0EED, -1, "backpack");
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

---

<a name="uo-countground"></a>
## UO.CountGround

[Українська](UO-Topic-search#uo-countground) · [Русский](RU-UO-Topic-search#uo-countground) · [English](EN-UO-Topic-search#uo-countground) · [Deutsch](DE-UO-Topic-search#uo-countground) · [Français](FR-UO-Topic-search#uo-countground) · [Italiano](IT-UO-Topic-search#uo-countground) · [Español](ES-UO-Topic-search#uo-countground) · [繁體中文](ZH-TW-UO-Topic-search#uo-countground) · [日本語](JA-UO-Topic-search#uo-countground) · [한국어](KO-UO-Topic-search#uo-countground)

<a name="uo-countground-c-signatures"></a>
### C# signatures

```csharp
int UO.CountGround(object? arg0);
int UO.CountGround(object? arg0, object? arg1);
```

Performs a search and summarizes the units of found items.

<a name="uo-countground-parameters"></a>
### Parameters

- `type` — Graphic/type of item (for example 0x0EED), not serial. -1 or 0xFFFF - any type.
- `ObjType` — Graphic/type of item (for example 0x0EED), not serial. -1 or 0xFFFF - any type.
- `color` — Hue of the item; -1 or 0xFFFF - any color. In Count(type) and CountGround(type) the default is 1.
- `Color` — Hue of the item; -1 or 0xFFFF - any color. In Count(type) and CountGround(type) the default is 1.

<a name="uo-countground-return-value"></a>
### Return value

int — sum max(1, Amount) of items found; Every Mobile adds 1. 0 no matches. This is the number of units, not the number of stacks. FindItem, FindCount, FindFullQuantity and GetFoundItems are updated at the same time.

<a name="uo-countground-behavior"></a>
### Behavior

- Count, with one or two arguments, looks for items owned by self, including equipment and nested bags. CountGround always searches for ground, including matching Mobile, but excluding self.
- Count(type,color,serial) traverses nested bags, CountEx(type,color,serial) traverses direct contents only. Constraints FindDistance/FindVertical apply to land; Ignore applies to found objects.
- The result depends on the contents of the containers already received. There is no automatic opening or server request for a complete inventory.

<a name="uo-countground-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-countground-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.CountGround(0x0EED, -1);
UO.Print("CountGround: " + Convert.ToString(result));
```

<a name="uo-countground-1-calculate-gold-units---direct-script"></a>
#### 1. Calculate gold units - direct script

**Parameters and execution flow:**

- type=0x0EED, color=-1. Area is the land next to the character.
- One foot from 1000 dast units=1000, not 1.

```csharp
var units = UO.CountGround(0x0EED, -1);
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-countground-2-show-units-and-number-of-objects-separately---script-function"></a>
#### 2. Show Units and Number of Objects Separately - Script Function

**Parameters and execution flow:**

- FindCount is read immediately after Count, before another search.
- Two stacks of 50 yield 2 items and 100 units.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.CountGround(0x0EED, -1);
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="uo-countground-3-continue-only-if-there-is-enough-quantity---scenario-class"></a>
#### 3. Continue only if there is enough quantity - scenario class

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
        var units = UO.CountGround(0x0EED, -1);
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

---

<a name="uo-deletefindlist"></a>
## UO.DeleteFindList

[Українська](UO-Topic-search#uo-deletefindlist) · [Русский](RU-UO-Topic-search#uo-deletefindlist) · [English](EN-UO-Topic-search#uo-deletefindlist) · [Deutsch](DE-UO-Topic-search#uo-deletefindlist) · [Français](FR-UO-Topic-search#uo-deletefindlist) · [Italiano](IT-UO-Topic-search#uo-deletefindlist) · [Español](ES-UO-Topic-search#uo-deletefindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-deletefindlist) · [日本語](JA-UO-Topic-search#uo-deletefindlist) · [한국어](KO-UO-Topic-search#uo-deletefindlist)

<a name="uo-deletefindlist-c-signatures"></a>
### C# signatures

```csharp
void UO.DeleteFindList(object? arg0);
void UO.DeleteFindList(object? arg0, object? arg1);
void UO.DeleteFindList(object? arg0, object? arg1, object? arg2);
```

Removes all definitions that match the specified list, list/type, or list/type/color prefix. Allows you to remove one type of item or a specific hue, while maintaining the rest of the set rules.

<a name="uo-deletefindlist-parameters"></a>
### Parameters

- `list` — The name of the ruleset, for example "loot". Pass the string without the |: this character is used as a separator within the record. The name is not case sensitive. This is not a serial container or an array of found items.
- `type` — Graphic/type of the item or body mobile, not its serial. Typically int 0..65535, including 0x0EED; -1 or 0xFFFF means any type when searching. Provide one value per entry. Several types are added by separate calls. To delete, the field text is compared; skipping deletes all name entries.
- `color` — Hue of an object/body, not RGB. int 0..65535; 0 - regular hue 0, -1 or 0xFFFF - any. In AddFindList, skipping color means any hue when searching. For deletion, this is a literal field, not a wildcard: -1 only deletes entries with -1 explicitly stored. Omitting color removes all list/type entries regardless of hue.

<a name="uo-deletefindlist-return-value"></a>
### Return value

void: No return value. Do not assign the call to a variable and do not test it on true/1. The state of the definitions can be output UO.InfoFindList(); the search itself is launched separately via UO.FindList().

<a name="uo-deletefindlist-behavior"></a>
### Behavior

- Definitions are in the state of the given script runtime. An independent other runtime has its own set; closing the IDE window does not clear these rules. This is not a settings file or a list of global game objects.
- AddFindList appends the entry to the end; repetitions are not deleted. To re-provision your kit, first call ClearFindList("name"). Changing definitions does not clear FindItem/FindCount/GetFoundItems that have already been received.
- The record stores text fields. The numeric literal 0x0EED is stored as "3821", the string "0x0EED" is stored as "0x0EED". The search converts both options into a number, and DeleteFindList compares the stored text. Use the same form when adding and deleting.
- The unknown name in FindList is not an empty registered set: the engine attempts to parse it as a list of numeric types. A non-numeric name causes a conversion error. After deleting the last entry, create a new set before searching for that name.
- DeleteFindList(list,type,-1) does not delete the two-parameter record AddFindList(list,type): it does not have a third field. Matched duplicates are all deleted; a non-existent match doesn't change anything.

<a name="uo-deletefindlist-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-deletefindlist-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.AddFindList("simple_loot", 0x0EED);
UO.Print("Calling UO.DeleteFindList");
UO.DeleteFindList("simple_loot");
```

<a name="uo-deletefindlist-1-exclude-all-colors-of-the-same-type---direct-script"></a>
#### 1. Exclude all colors of the same type - direct script

**Parameters and execution flow:**

- Two arguments remove both gold entries: any hue and hue 0x0044.

```csharp
UO.ClearFindList("loot");
UO.AddFindList("loot", 0x0EED, -1);
UO.AddFindList("loot", 0x0EED, 0x0044);
UO.AddFindList("loot", 0x0F7A);
UO.DeleteFindList("loot", 0x0EED);
var found = UO.FindList("loot", "backpack");
if (Truth(found != ""))
{
    UO.AddObject("remaining_supply", found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-deletefindlist-2-remove-only-one-hue---script-function"></a>
#### 2. Remove only one hue - script function

**Parameters and execution flow:**

- Three arguments: colors, graphic gold, specific hue. All that remains is hue 0. In other sets this graphic is not removed.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("colors");
    UO.AddFindList("colors", 0x0EED, 0);
    UO.AddFindList("colors", 0x0EED, 0x0044);
    UO.DeleteFindList("colors", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="uo-deletefindlist-3-remove-entire-set-and-create-a-replacement---script-class"></a>
#### 3. Remove Entire Set and Create a Replacement - Script Class

**Parameters and execution flow:**

- One argument removes all old entries. If the rules were specified by the line "0x0190", delete them with the same line or delete the set by name.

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
        UO.AddFindList("old", 0x0190);
        UO.AddFindList("old", 0x0191);
        UO.DeleteFindList("OLD");
        UO.AddFindList("new_watch", 0x0190, -1);
        UO.AddFindList("new_watch", 0x0191, -1);
        UO.InfoFindList();
        return null;
    }
}
```

---

<a name="uo-deleteignorelist"></a>
## UO.DeleteIgnoreList

[Українська](UO-Topic-search#uo-deleteignorelist) · [Русский](RU-UO-Topic-search#uo-deleteignorelist) · [English](EN-UO-Topic-search#uo-deleteignorelist) · [Deutsch](DE-UO-Topic-search#uo-deleteignorelist) · [Français](FR-UO-Topic-search#uo-deleteignorelist) · [Italiano](IT-UO-Topic-search#uo-deleteignorelist) · [Español](ES-UO-Topic-search#uo-deleteignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-deleteignorelist) · [日本語](JA-UO-Topic-search#uo-deleteignorelist) · [한국어](KO-UO-Topic-search#uo-deleteignorelist)

<a name="uo-deleteignorelist-c-signatures"></a>
### C# signatures

```csharp
void UO.DeleteIgnoreList(object? arg0);
void UO.DeleteIgnoreList(object? arg0, object? arg1);
void UO.DeleteIgnoreList(object? arg0, object? arg1, object? arg2);
```

Removes the entire named filter or selected rules within it. Use when a certain type or hue needs to be allowed back into the search, while keeping other exceptions.

<a name="uo-deleteignorelist-parameters"></a>
### Parameters

- `list` — Arbitrary non-empty name, for example "loot_skip". The name is not case sensitive. This is not the name of the item, not the serial container, and not the name of FindList.
- `type` - Graphic/type of an item or body mobile. For example, 0x0EED is gold, 0x0191 is a female human body. Number or numeric string ("0x0EED", "3821"); -1/other negative/0xFFFF - any type. Values ​​greater than 65535 are not allowed. For multiple type add multiple rules. If not transferred, delete the entire list; if passed without color, all the rules are exactly this type.
- `color` - Hue: 0 - uncolored only, 0x0044 - example of exact color; negative or 0xFFFF - any. Values ​​greater than 65535 are not allowed. In Add the default is 1. Type and hue within one rule are connected by an AND condition; different rules - OR. When deleting, sets the exact rule mask; -1 removes the "any color" rule rather than all individual colors.

<a name="uo-deleteignorelist-return-value"></a>
### Return value

void - no value. Use on a separate line without var result = and without checking =true. The command changes the local filter; does not return the number of items and does not send anything to the server.

<a name="uo-deleteignorelist-behavior"></a>
### Behavior

- The number 3821 and the string "0x0EED" indicate one type. Deleting a non-existent rule does not change anything. The name of the selected list is retained even if the list itself is deleted; it becomes empty.
- The named list contains the graphic/type + hue rules, and the regular Ignore list contains the specific serial. These are different filters: they are combined when the search supports them. Objects remain visible and accessible to direct UseObject/MoveItem; This is not Hide or a ban on actions.
- The list name is not case sensitive; edge spaces are removed. One named list is active, initially default. AddIgnoreList does not select it automatically. SelectIgnoreList("") disables the named filter only.
- The rules apply to new searches, including items uploaded AFTER they were added. The already received array and the previous result FindCount are not recalculated until a new search. Don't select a list with the rule -1,-1 unless you want to exclude everything.
- The filter takes into account FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx and extended selections GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, where provided, bypasses both serial and type/hue. The full enumeration GetContent/GetEquipment, GetWorldItems() without arguments, and the verbal FindMobile(human,near,...) do not use these rules.
- GetIgnoreList returns only explicitly added serial; the rows of the named list are not included in this array. IgnoreReset clears the entire serial filter, IgnoreOff(serial) removes one serial exception; the named rules are preserved. ClearIgnoreList() without arguments clears both views.
- The state belongs to the general state of the client profile scripts; the change affects other scripts with this state. The settings are included in the saved snapshot. After changing the rules, another script can already perform a search with the previously taken snapshot - the next search will see the update.

<a name="uo-deleteignorelist-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-deleteignorelist-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.AddIgnoreList("simple_skip", 0x0EED);
UO.Print("Calling UO.DeleteIgnoreList");
UO.DeleteIgnoreList("simple_skip");
```

<a name="uo-deleteignorelist-1-delete-entire-set---direct-script"></a>
#### 1. Delete entire set - direct script

**Parameters and execution flow:**

- Only temporary is deleted. Other lists and Ignore(serial) are preserved.

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.SelectIgnoreList("temporary");
UO.DeleteIgnoreList("temporary");
var gold = UO.FindType(0x0EED, -1, "ground");
```

<a name="uo-deleteignorelist-2-allow-all-colorings-of-the-same-type---script-function"></a>
#### 2. Allow all colorings of the same type - script function

**Parameters and execution flow:**

- Both robe rules have been removed, but the gold rule remains. The general rule -1,type-any of another type, if added, is not deleted itself.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddIgnoreList("sort", 0x1F03, 0);
    UO.AddIgnoreList("sort", 0x1F03, 0x0044);
    UO.AddIgnoreList("sort", 0x0EED);
    UO.DeleteIgnoreList("sort", 0x1F03);
    UO.SelectIgnoreList("sort");
    return null;
}
```

<a name="uo-deleteignorelist-3-remove-exact-color-rule-only---script-class"></a>
#### 3. Remove Exact Color Rule Only - Script Class

**Parameters and execution flow:**

- 68 = 0x0044: the number forms are the same. Undyed robes remain excluded. If there is also a rule of this type with hue=-1, it will continue to exclude the color 68.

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
        UO.AddIgnoreList("robes", 0x1F03, 0);
        UO.AddIgnoreList("robes", 0x1F03, 0x0044);
        UO.DeleteIgnoreList("robes", "0x1F03", 68);
        UO.SelectIgnoreList("robes");
        var robe = UO.FindType(0x1F03, 0x0044, "backpack");
        return null;
    }
}
```

---

<a name="uo-findanytype"></a>
## UO.FindAnyType

[Українська](UO-Topic-search#uo-findanytype) · [Русский](RU-UO-Topic-search#uo-findanytype) · [English](EN-UO-Topic-search#uo-findanytype) · [Deutsch](DE-UO-Topic-search#uo-findanytype) · [Français](FR-UO-Topic-search#uo-findanytype) · [Italiano](IT-UO-Topic-search#uo-findanytype) · [Español](ES-UO-Topic-search#uo-findanytype) · [繁體中文](ZH-TW-UO-Topic-search#uo-findanytype) · [日本語](JA-UO-Topic-search#uo-findanytype) · [한국어](KO-UO-Topic-search#uo-findanytype)

<a name="uo-findanytype-c-signatures"></a>
### C# signatures

```csharp
int UO.FindAnyType(object? arg0, object? arg1);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30, object? arg31);
```

Finds the nearest loaded mobile with one of the given body graphic. Used to search for a specific type of creature. This command does not look for items in the chest or on the ground: they require FindType/FindList.

<a name="uo-findanytype-parameters"></a>
### Parameters

- `distance` — Horizontal radius in cells inclusive: 5 allows distance 0..5. The distance is max(abs(dx),abs(dy)), so the adjacent diagonal is also 1. By default or if the number is negative, UO.FindDistance() is taken rather than unlimited search. 0 leaves the same X/Y cell. Not the length of the route; obstacles and floors are not checked by this parameter.
- `type` - Graphic body mobile, not serial and not graphic item. Number 0..65534 or hex string, for example 0x003B. Multiple values ​​are combined as OR: a number 5, a string "5|6" or a flat array of numbers/numeric strings. You can mix flat array and individual arguments. The order of values ​​does not give priority. Non-numeric tokens are excluded; a completely erroneous mask finds nothing. Nested arrays are not numbers and are ignored as invalid elements; multidimensional masks are not supported.
- `type2` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type3` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type4` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type5` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type6` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type7` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type8` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type9` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type10` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type11` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type12` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type13` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type14` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type15` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type16` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type17` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type18` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type19` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type20` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type21` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type22` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type23` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type24` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type25` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type26` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type27` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type28` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type29` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type30` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `type31` — Optional additional mask type; the same forms as type. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.

<a name="uo-findanytype-return-value"></a>
### Return value

int - serial of the selected mobile or 0 if there is no suitable one. This is ID, not graphic/type, the number of objects found or true/false: use if (found != 0) { ... }, not found == true. A found ID can be passed to UO.AddObject, UO.Attack or UO.Follow, but each game action is called separately.

<a name="uo-findanytype-behavior"></a>
### Behavior

- The search only reads mobiles already downloaded by the client; destroyed entries and Ignore are excluded. The call itself does not open target, does not attack, does not go to the target, and does not request remote objects from the server.
- The distance is geometric max(abs(dx),abs(dy)), not the route length. Proximity does not guarantee the absence of a wall or the accessibility of another floor. Condition may change upon return.
- Life, stealth and line of sight are not automatically checked. If they are important, use GetMobiles with aliveOnly/visibleOnly or your own checks. Having a server with Enemy status does not make any NPC eligible.
- Does not change FindItem, FindCount or GetFoundItems. These fields may contain the results of a previous other command: use the returned ID directly.
- From 2 to 32 arguments: distance and to 31 mask type. A flat array allows you to pass more values. Each subsequent value after type is still body/type, not hue or notoriety.
- This command does not have a Z filter, notoriety, player race or clothing class. Self is NOT excluded: if your own graphic is included in the mask and self is not in Ignore, you can get your serial at a distance 0.
- Selects the closest one; equal distance is allowed by smaller serial. -1/any/0xFFFF/an empty mask with no explicit types gives 0: The command requires at least one explicit type. Near specific type wildcards are ignored.

<a name="uo-findanytype-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-findanytype-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.FindAnyType(10, 0x003B);
UO.Print("FindAnyType: " + Convert.ToString(result));
```

<a name="uo-findanytype-1-save-the-nearest-creature-of-the-desired-type---direct-script"></a>
#### 1. Save the nearest creature of the desired type - direct script

**Parameters and execution flow:**

- 0x003B - body, not ID. Return creature - ID specific found mobile. The team does not check for Z, health or aggressiveness.

```csharp
var creature = UO.FindAnyType(10, 0x003B);
if (Truth(creature != 0))
{
    UO.AddObject("creature", creature);
    UO.Print("Distance: " + Convert.ToString(UO.GetDistance(creature)));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findanytype-2-array-of-views-and-additional-view---script-function"></a>
#### 2. Array of Views and Additional View - Script Function

**Parameters and execution flow:**

- bodies and separate 0x000C are combined. If self is found, this example will simply skip the action; he is not looking for the next candidate. To exclude self in the request itself, use the appropriate filter GetMobiles.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] bodies = new dynamic[checked((int)(0) + 1)];
    bodies[0] = 0x003B;
    var creature = UO.FindAnyType(18, bodies, 0x000C);
    if (Truth(creature != 0) && Truth(creature != Asc(UO.GetSerial("self"), 0)))
    {
        UO.AddObject("observed_creature", creature);
    }

    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findanytype-3-return-distance-to-nearest-desired-view---script-class"></a>
#### 3. Return distance to nearest desired view - script class

**Parameters and execution flow:**

- body - graphic, radius - X/Y search limit. The helper returns the distance or its own code -1; UO.FindAnyType itself returns serial or 0.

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
        var distance = DistanceToBody(0x003B, 8);
        if (Truth(distance >= 0) && Truth(distance <= 3))
        {
            UO.Print("Creature is within three cells");
        }

        return null;
    }

    dynamic DistanceToBody(dynamic body, dynamic radius)
    {
        var found = UO.FindAnyType(radius, body);
        if (Truth(found == 0))
        {
            return -1;
        }

        return UO.GetDistance(found);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findatcoord"></a>
## UO.FindAtCoord

[Українська](UO-Topic-search#uo-findatcoord) · [Русский](RU-UO-Topic-search#uo-findatcoord) · [English](EN-UO-Topic-search#uo-findatcoord) · [Deutsch](DE-UO-Topic-search#uo-findatcoord) · [Français](FR-UO-Topic-search#uo-findatcoord) · [Italiano](IT-UO-Topic-search#uo-findatcoord) · [Español](ES-UO-Topic-search#uo-findatcoord) · [繁體中文](ZH-TW-UO-Topic-search#uo-findatcoord) · [日本語](JA-UO-Topic-search#uo-findatcoord) · [한국어](KO-UO-Topic-search#uo-findatcoord)

<a name="uo-findatcoord-c-signatures"></a>
### C# signatures

```csharp
int UO.FindAtCoord(object? arg0, object? arg1);
```

Searches for loaded world objects on one exact X/Y tile of the current map.

<a name="uo-findatcoord-parameters"></a>
### Parameters

- `X` — horizontal world coordinate, int 0..65535. Mandatory; these are not container window pixels.
- `Y` — vertical world coordinate, int 0..65535. Required. There are no additional Z, map, type or radius parameters.

<a name="uo-findatcoord-return-value"></a>
### Return value

int - serial the first matching item in that client's result list. 0: no matches, character missing/deleted or coordinates outside 0..65535. This is the ID of the object, not the type, quantity or bool. All 32 bits are saved; check != 0, not == true and not > 0. The same ID is written to FindItem().

<a name="uo-findatcoord-behavior"></a>
### Behavior

- Checks undeleted Items on the ground and Mobile, including the character himself on this cell. The contents of containers and worn items are excluded: their X/Y coordinates cannot be considered world coordinates. Serial are excluded from the Ignore list.
- All Z heights at given X/Y are suitable. FindDistance and FindVertical do not limit this search to the exact cell. Only loaded objects of the current world are visible; landscape, static and other maps do not load. Packets are not sent, target is not opened, items are not moved.
- Each call first clears the previous search. FindCount() counts objects, FindFullQuantity() sums units in stacks (Mobile adds one), GetFoundItems() returns those found serial. Item is searched first, then Mobile; within collections, the current enumeration order applies. Save the list for the next search that replaces the results.
- The selection order and filters above describe the implementation of this client.

<a name="uo-findatcoord-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-findatcoord-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.FindAtCoord(1445, 1690);
UO.Print("FindAtCoord: " + Convert.ToString(result));
```

<a name="uo-findatcoord-1-get-one-id---direct-script"></a>
#### 1. Get one ID - direct script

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

<a name="uo-findatcoord-2-view-all-objects-on-a-character-square---script-function"></a>
#### 2. View all objects on a character square - script function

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

<a name="uo-findatcoord-3-full-function-countgraphicat---script-class"></a>
#### 3. Full function CountGraphicAt - script class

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

---

<a name="uo-findbynotoriety"></a>
## UO.FindByNotoriety

[Українська](UO-Topic-search#uo-findbynotoriety) · [Русский](RU-UO-Topic-search#uo-findbynotoriety) · [English](EN-UO-Topic-search#uo-findbynotoriety) · [Deutsch](DE-UO-Topic-search#uo-findbynotoriety) · [Français](FR-UO-Topic-search#uo-findbynotoriety) · [Italiano](IT-UO-Topic-search#uo-findbynotoriety) · [Español](ES-UO-Topic-search#uo-findbynotoriety) · [繁體中文](ZH-TW-UO-Topic-search#uo-findbynotoriety) · [日本語](JA-UO-Topic-search#uo-findbynotoriety) · [한국어](KO-UO-Topic-search#uo-findbynotoriety)

<a name="uo-findbynotoriety-c-signatures"></a>
### C# signatures

```csharp
int UO.FindByNotoriety(object? arg0, object? arg1);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30, object? arg31);
```

Finds the closest other character/NPC with one of the specified notoriety statuses. Useful when you need to first select an enemy, ally, or observed target, and only then decide separately whether to attack or follow it.

<a name="uo-findbynotoriety-parameters"></a>
### Parameters

- `distance` — Horizontal radius in cells inclusive: 5 allows distance 0..5. The distance is max(abs(dx),abs(dy)), so the adjacent diagonal is also 1. By default or if the number is negative, UO.FindDistance() is taken rather than unlimited search. 0 leaves the same X/Y cell. Not the length of the route; obstacles and floors are not checked by this parameter.
- `notoriety` — Relationship status to the character received from the server: 0 — unknown, 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 - Invulnerable. The number means one status; "5|6" or an array of numbers - any of the above. It's not the color of the clothes or the class. A negative number (usually -1), 0xFFFF, "any", an empty string or an empty array separately disables this filter. An invalid string without valid numbers does not find anyone. The order of statuses does not set priority. The 5 filter selects Enemy rather than automatically selecting any NPC/monster; the actual values ​​depend on the server. Multiple values ​​are combined as OR: the number 5, the string "5|6" or a flat array of numbers/numeric strings. You can mix flat array and individual arguments. The order of values ​​does not give priority. Non-numeric tokens are excluded; a completely erroneous mask finds nothing. Nested arrays are not numbers and are ignored as invalid elements; multidimensional masks are not supported.
- `notoriety2` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety3` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety4` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety5` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety6` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety7` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety8` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety9` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety10` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety11` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety12` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety13` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety14` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety15` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety16` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety17` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety18` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety19` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety20` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety21` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety22` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety23` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety24` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety25` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety26` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety27` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety28` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety29` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety30` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.
- `notoriety31` - Optional additional notoriety mask; the same forms as notoriety. Combines with previous ones via OR, does not set a separate radius, hue, Z or priority.

<a name="uo-findbynotoriety-return-value"></a>
### Return value

int - serial of the selected mobile or 0 if there is no suitable one. This is ID, not graphic/type, the number of objects found or true/false: use if (found != 0) { ... }, not found == true. A found ID can be passed to UO.AddObject, UO.Attack or UO.Follow, but each game action is called separately.

<a name="uo-findbynotoriety-behavior"></a>
### Behavior

- The search only reads mobiles already downloaded by the client; destroyed entries and Ignore are excluded. The call itself does not open target, does not attack, does not go to the target, and does not request remote objects from the server.
- The distance is geometric max(abs(dx),abs(dy)), not the route length. Proximity does not guarantee the absence of a wall or the accessibility of another floor. Condition may change upon return.
- Life, stealth and line of sight are not automatically checked. If they are important, use GetMobiles with aliveOnly/visibleOnly or your own checks. Having a server with Enemy status does not make any NPC eligible.
- Does not change FindItem, FindCount or GetFoundItems. These fields may contain the results of a previous other command: use the returned ID directly.
- At least two arguments: distance, notoriety. Maximum 32: radius and up to 31 mask. For more values, pass the flat array as one argument. Removing filter: -1/any/0xFFFF/empty string or empty array separately. If specific codes are listed next to each other, they retain the restriction.
- Excludes self. Respects UO.FindVertical() as the limit of the difference Z; there is no parameter maxZ in this command. Always chooses the closest one; if there is equality, the smaller serial. The argument after notoriety is still notoriety, not nearest and not body.

<a name="uo-findbynotoriety-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-findbynotoriety-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.FindByNotoriety(12, "5|6");
UO.Print("FindByNotoriety: " + Convert.ToString(result));
```

<a name="uo-findbynotoriety-1-select-the-nearest-target-and-save-its-name---direct-script"></a>
#### 1. Select the nearest target and save its name - direct script

**Parameters and execution flow:**

- The saved opponent can be used later; this example does not attack. The current FindVertical also applies even if the target is close in X/Y.

```csharp
var found = UO.FindByNotoriety(12, "5|6");
if (Truth(found != 0))
{
    UO.AddObject("opponent", found);
    UO.Print("Selected: " + UO.GetName(found));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findbynotoriety-2-list-of-statuses-from-an-array-plus-separate-code---script-function"></a>
#### 2. List of statuses from an array plus separate code - script function

**Parameters and execution flow:**

- allowed contains Enemy, a separate 6 adds Murderer. Statuses are combined rather than sorted by priority. The example requests an attack on one found live mobile; server rules determine what is acceptable.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] allowed = new dynamic[checked((int)(0) + 1)];
    allowed[0] = 5;
    var found = UO.FindByNotoriety(8, allowed, 6);
    if (Truth(found != 0) && !(Truth(UO.IsDead(found))))
    {
        UO.Attack(found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findbynotoriety-3-complete-equal-height-search-function---script-class"></a>
#### 3. Complete Equal Height Search Function - Script Class

**Parameters and execution flow:**

- radius — X/Y radius in cells. FindVertical(0) requires the same Z; This is not a floor or wall inspection. The function returns ID/0 and Finally saves the settings for other parts of the script.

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
        var found = FindOpponentAtSameLevel(10);
        if (Truth(found != 0))
        {
            UO.AddObject("same_level", found);
        }

        return null;
    }

    dynamic FindOpponentAtSameLevel(dynamic radius)
    {
        var previous = UO.FindVertical();
        try
        {
            UO.FindVertical(0);
            return UO.FindByNotoriety(radius, "5|6");
        }
        finally
        {
            UO.FindVertical(previous);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findcount"></a>
## UO.FindCount

[Українська](UO-Topic-search#uo-findcount) · [Русский](RU-UO-Topic-search#uo-findcount) · [English](EN-UO-Topic-search#uo-findcount) · [Deutsch](DE-UO-Topic-search#uo-findcount) · [Français](FR-UO-Topic-search#uo-findcount) · [Italiano](IT-UO-Topic-search#uo-findcount) · [Español](ES-UO-Topic-search#uo-findcount) · [繁體中文](ZH-TW-UO-Topic-search#uo-findcount) · [日本語](JA-UO-Topic-search#uo-findcount) · [한국어](KO-UO-Topic-search#uo-findcount)

<a name="uo-findcount-c-signatures"></a>
### C# signatures

```csharp
int UO.FindCount();
int UO.FindCount(object? arg0);
```

Reads the number of ones in the specified stack if ID is passed. The form without arguments retains a separate meaning: the number of objects of the last search.

<a name="uo-findcount-parameters"></a>
### Parameters

- `id` — Serial/ID of a specific object: int, decimal/hex string or set alias self, backpack, lasttarget, lastobject or name AddObject. This is not a graphic/type. Optional argument. When ID is passed, the current Amount of this particular item is read. The finditem alias explicitly selects the first search result. Without an argument, the number of objects found is returned.

<a name="uo-findcount-return-value"></a>
### Return value

int: FindCount(id) — number of units in the specified stack (Amount); a normal single item gives 1, an unknown/removed item, erroneous alias or Mobile gives 0. FindCount() without ID is the number of objects in the last search: one stack is considered one object regardless of Amount. For example, three stacks of 20, 50 and 100: FindCount()=3, FindCount(ID of the second stack)=50, FindFullQuantity()=170.

<a name="uo-findcount-behavior"></a>
### Behavior

- FindCount(id) is equivalent to reading GetQuantity(id), does not trigger a search, and does not modify FindItem/FindCount()/FindFullQuantity/GetFoundItems.
- ID means serial of a specific item, not type. The change in quantity is reflected the next time FindCount(id) is called. The quantity in the removed item is 0; it does not automatically search for another stack.
- The original compatibility without arguments is preserved: FindCount() counts objects. FindQuantity() reads one stack found, FindFullQuantity() sums the units from the last search.
- The data belongs to the last normal search of this script. FindType with 1–5 arguments, FindTypeEx, Count/CountEx/CountGround replace the results. Advanced filtered character commands are not required to change this snapshot.
- A new search with no matches clears FindItem, FindCount and FindFullQuantity and clears GetFoundItems. Reading a result by itself does not trigger a new search.

<a name="uo-findcount-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-findcount-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
UO.FindType(0x0EED, -1, "backpack");
var result = UO.FindCount();
UO.Print("FindCount: " + Convert.ToString(result));
```

<a name="uo-findcount-1-quantity-in-a-specific-stack-by-id---direct-script"></a>
#### 1. Quantity in a specific stack by ID - direct script

**Parameters and execution flow:**

- id=0x40001234 is an example of a serial stack. Replace the item's ID with yours.
- A stack of 50 units will return 50; single item - 1; unknown ID - 0.

```csharp
var amount = UO.FindCount("0x40001234");
UO.Print("Units: " + Convert.ToString(amount));
```

<a name="uo-findcount-2-find-an-item-and-read-its-quantity---script-function"></a>
#### 2. Find an item and read its quantity - script function

**Parameters and execution flow:**

- FindType receives gold type 0x0EED, any hue=-1, backpack area and returns serial.
- The returned serial item is passed to FindCount. The type 0x0EED itself cannot be passed here.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var units = UO.FindCount(item);
        UO.Print(Convert.ToString(units));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findcount-3-the-quantity-in-the-last-target-and-in-the-saved-name-is-the-scenario-class"></a>
#### 3. The quantity in the last target and in the saved name is the scenario class

**Parameters and execution flow:**

- lasttarget should point to the item. AddObject saves this serial under the name selected_stack.
- FindCount resolves the name to ID and reads the Amount. If a character target is selected, 0 is returned.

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
        var item = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(item)))
        {
            UO.AddObject("selected_stack", item);
            UO.Print(Convert.ToString(UO.FindCount("selected_stack")));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-findcount-4-measure-gold-search-results---direct-script"></a>
#### 4. Measure gold search results - direct script

**Parameters and execution flow:**

- type=0x0EED – gold; color=-1 — any hue; backpack - only the direct contents of the backpack in this form FindType.
- int — number of items/characters found, 0 without matches. One stack of 1000 units counts as one object. This is not a sum of units; it requires FindFullQuantity.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindCount();
UO.Print(Convert.ToString(value));
```

<a name="uo-findcount-5-compare-items-and-units---script-function"></a>
#### 5. Compare Items and Units - Script Function

**Parameters and execution flow:**

- All four reads belong to one search until another search is called in between.
- For example, two stacks of 50: Items=2, First stack=50, All units=100; First ID contains the unique ID of one stack.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findcount-6-save-result-until-next-search---script-class"></a>
#### 6. Save result until next search - script class

**Parameters and execution flow:**

- The first type is gold, the second 0x0F7A is a separate type of reagent. The new team changes the overall shot.
- saved remains the number from the first search. The second reading applies to the reagent even if there is no match.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindCount();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindCount()));
        return null;
    }
}
```

---

<a name="uo-finddistance"></a>
## UO.FindDistance

[Українська](UO-Topic-search#uo-finddistance) · [Русский](RU-UO-Topic-search#uo-finddistance) · [English](EN-UO-Topic-search#uo-finddistance) · [Deutsch](DE-UO-Topic-search#uo-finddistance) · [Français](FR-UO-Topic-search#uo-finddistance) · [Italiano](IT-UO-Topic-search#uo-finddistance) · [Español](ES-UO-Topic-search#uo-finddistance) · [繁體中文](ZH-TW-UO-Topic-search#uo-finddistance) · [日本語](JA-UO-Topic-search#uo-finddistance) · [한국어](KO-UO-Topic-search#uo-finddistance)

<a name="uo-finddistance-c-signatures"></a>
### C# signatures

```csharp
int UO.FindDistance();
void UO.FindDistance(object? arg0);
```

Reads or modifies the default horizontal search radius.

<a name="uo-finddistance-parameters"></a>
### Parameters

- `value` — Optional int. Without argument - reading; value — setting. The value is limited to the range 0..255; the negative becomes 0 rather than unlimited. In the new runtime: 18; the restored state may contain a different value. The fractional number is truncated to zero; double/0x numeric strings are also acceptable. Use int to avoid implicit conversion.

<a name="uo-finddistance-return-value"></a>
### Return value

Without arguments: int is the current limit (distance in cells), not found ID, number of objects or bool. 0 means zero limit, not failure. With value: void - no value; this is not true/false or the old setting. Once installed, read FindDistance() to find out the stored value.

<a name="uo-finddistance-behavior"></a>
### Behavior

- Distance: max(abs(dx), abs(dy)) from the current reference point of the client range; a diagonal square counts as one. The border is turned on. For 0 only objects on the same X/Y are suitable. For moving Mobile, the distance takes into account the final position of the queue of steps.
- The setting is stored in the runtime of the current script; its procedures use a single value. Independent runtimes have separate settings. Read and write do not trigger a search, clear FindItem/FindCount/GetFoundItems, send a packet, move a character, or load distant objects.
- FindTypeEx and FindTypesArrayEx use these limits when searching on the ground, but not inside the container. The remaining filters are type, hue, Ignore and the presence of a loaded object. FindAtCoord ignores both limits. In extended commands, explicit distance/maxZ can override settings; -1 in such parameters means to take the setting, as opposed to setting the setting itself to -1. FindList also filters Z when searching in containers; the specified container exception does not apply to it.
- Before searching temporarily, save the value and restore it to Finally. The installation is not automatically canceled. Finally works on normal completion and a caught script error; The emergency stop cannot be used as a cleaning mechanism.

<a name="uo-finddistance-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-finddistance-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.FindDistance();
UO.Print("FindDistance: " + Convert.ToString(result));
```

<a name="uo-finddistance-1-read-set-and-range-limit---direct-script"></a>
#### 1. Read, Set and Range Limit - Direct Script

**Parameters and execution flow:**

- previous saves the actual setting. value:=5 sets the normal limit; 1000 shows the limit to 255. Print reads the result as a separate call without an argument. Finally restores previous.

```csharp
var previous = UO.FindDistance();
try
{
    UO.FindDistance(5);
    UO.Print(Convert.ToString(UO.FindDistance()));
    UO.FindDistance(1000);
    UO.Print(Convert.ToString(UO.FindDistance()));
}
finally
{
    UO.FindDistance(previous);
}
```

<a name="uo-finddistance-2-temporary-ground-search---script-function"></a>
#### 2. Temporary Ground Search - Script Function

**Parameters and execution flow:**

- previous saves the calling code's setting. 5 changes only FindDistance; the second limit remains the same. 0x0EED - gold graphics, -1 - any hue, Container=-1 - world, false - without container recursion. id - one serial; != 0 checks for availability. FindCount counts entire objects/stacks. Finally restores the setting, not the list of results.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(5);
        var id = UO.FindTypeEx(0x0EED, -1, -1, false);
        if (Truth(id != 0))
        {
            UO.Print(Hex(id) + ":" + Convert.ToString(UO.FindCount()));
        }
        else
        {
            UO.Print("0");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-finddistance-3-full-function-countgroundinrange---script-class"></a>
#### 3. Full function CountGroundInRange - script class

**Parameters and execution flow:**

- CountGroundInRange(graphic, radius, height) stores both limits, sets radius=5 and height=10, looks for graphic=0x0EED and returns FindCount(). A stack is considered one object. The complete function is given after Main. Finally restores both limits even when exiting via return; the search result remains available.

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
        var count = CountGroundInRange(0x0EED, 5, 10);
        UO.Print(Convert.ToString(count));
        return null;
    }

    dynamic CountGroundInRange(dynamic graphic, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypeEx(graphic, -1, -1, false);
            return UO.FindCount();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }
}
```

---

<a name="uo-findfullquantity"></a>
## UO.FindFullQuantity

[Українська](UO-Topic-search#uo-findfullquantity) · [Русский](RU-UO-Topic-search#uo-findfullquantity) · [English](EN-UO-Topic-search#uo-findfullquantity) · [Deutsch](DE-UO-Topic-search#uo-findfullquantity) · [Français](FR-UO-Topic-search#uo-findfullquantity) · [Italiano](IT-UO-Topic-search#uo-findfullquantity) · [Español](ES-UO-Topic-search#uo-findfullquantity) · [繁體中文](ZH-TW-UO-Topic-search#uo-findfullquantity) · [日本語](JA-UO-Topic-search#uo-findfullquantity) · [한국어](KO-UO-Topic-search#uo-findfullquantity)

<a name="uo-findfullquantity-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.FindFullQuantity();
```

Reads the total number of units in the last search snapshot.

<a name="uo-findfullquantity-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-findfullquantity-return-value"></a>
### Return value

int — sum max(1, Amount) of items found; Each character found adds 1. 0 no matches. Two stacks of 50 yield 100, and FindCount yield 2. This is a snapshot at the time of the search, not a constantly updated amount.

<a name="uo-findfullquantity-behavior"></a>
### Behavior

- The data belongs to the last normal search of this script. FindType with 1–5 arguments, FindTypeEx, Count/CountEx/CountGround replace the results. Advanced filtered character commands are not required to change this snapshot.
- A new search with no matches clears FindItem, FindCount and FindFullQuantity and clears GetFoundItems. Reading a result by itself does not trigger a new search.

<a name="uo-findfullquantity-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-findfullquantity-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindFullQuantity();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findfullquantity-1-measure-gold-search-results---direct-script"></a>
#### 1. Measure gold search results - direct script

**Parameters and execution flow:**

- type=0x0EED – gold; color=-1 — any hue; backpack - only the direct contents of the backpack in this form FindType.
- int — sum max(1, Amount) of items found; Each character found adds 1. 0 no matches. Two stacks of 50 yield 100, and FindCount yield 2. This is a snapshot at the time of the search, not a constantly updated amount.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindFullQuantity();
UO.Print(Convert.ToString(value));
```

<a name="uo-findfullquantity-2-compare-items-and-units---script-function"></a>
#### 2. Compare Items and Units - Script Function

**Parameters and execution flow:**

- All four reads belong to one search until another search is called in between.
- For example, two stacks of 50: Items=2, First stack=50, All units=100; First ID contains the unique ID of one stack.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findfullquantity-3-save-result-until-next-search---script-class"></a>
#### 3. Save result until next search - script class

**Parameters and execution flow:**

- The first type is gold, the second 0x0F7A is a separate type of reagent. The new team changes the overall shot.
- saved remains the number from the first search. The second reading applies to the reagent even if there is no match.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindFullQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindFullQuantity()));
        return null;
    }
}
```

---

<a name="uo-finditem"></a>
## UO.FindItem

[Українська](UO-Topic-search#uo-finditem) · [Русский](RU-UO-Topic-search#uo-finditem) · [English](EN-UO-Topic-search#uo-finditem) · [Deutsch](DE-UO-Topic-search#uo-finditem) · [Français](FR-UO-Topic-search#uo-finditem) · [Italiano](IT-UO-Topic-search#uo-finditem) · [Español](ES-UO-Topic-search#uo-finditem) · [繁體中文](ZH-TW-UO-Topic-search#uo-finditem) · [日本語](JA-UO-Topic-search#uo-finditem) · [한국어](KO-UO-Topic-search#uo-finditem)

<a name="uo-finditem-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.FindItem();
```

Reads serial of the first result of the last regular search.

<a name="uo-finditem-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-finditem-return-value"></a>
### Return value

int — serial/ID of the first found object, 0 if there is no result. This is a numeric serial, whereas FindType returns a hex string or the empty string. Does not return type.

<a name="uo-finditem-behavior"></a>
### Behavior

- The data belongs to the last normal search of this script. FindType with 1–5 arguments, FindTypeEx, Count/CountEx/CountGround replace the results. Advanced filtered character commands are not required to change this snapshot.
- A new search with no matches clears FindItem, FindCount and FindFullQuantity and clears GetFoundItems. Reading a result by itself does not trigger a new search.

<a name="uo-finditem-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-finditem-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindItem();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-finditem-1-measure-gold-search-results---direct-script"></a>
#### 1. Measure gold search results - direct script

**Parameters and execution flow:**

- type=0x0EED – gold; color=-1 — any hue; backpack - only the direct contents of the backpack in this form FindType.
- int — serial/ID of the first found object, 0 if there is no result. This is a numeric serial, whereas FindType returns a hex string or the empty string. Does not return type.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindItem();
UO.Print(Convert.ToString(value));
```

<a name="uo-finditem-2-compare-items-and-units---script-function"></a>
#### 2. Compare Items and Units - Script Function

**Parameters and execution flow:**

- All four reads belong to one search until another search is called in between.
- For example, two stacks of 50: Items=2, First stack=50, All units=100; First ID contains the unique ID of one stack.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-finditem-3-save-result-until-next-search---script-class"></a>
#### 3. Save result until next search - script class

**Parameters and execution flow:**

- The first type is gold, the second 0x0F7A is a separate type of reagent. The new team changes the overall shot.
- saved remains the number from the first search. The second reading applies to the reagent even if there is no match.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindItem();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindItem()));
        return null;
    }
}
```

---

<a name="uo-findlist"></a>
## UO.FindList

[Українська](UO-Topic-search#uo-findlist) · [Русский](RU-UO-Topic-search#uo-findlist) · [English](EN-UO-Topic-search#uo-findlist) · [Deutsch](DE-UO-Topic-search#uo-findlist) · [Français](FR-UO-Topic-search#uo-findlist) · [Italiano](IT-UO-Topic-search#uo-findlist) · [Español](ES-UO-Topic-search#uo-findlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-findlist) · [日本語](JA-UO-Topic-search#uo-findlist) · [한국어](KO-UO-Topic-search#uo-findlist)

<a name="uo-findlist-c-signatures"></a>
### C# signatures

```csharp
string UO.FindList(object? arg0);
string UO.FindList(object? arg0, object? arg1);
string UO.FindList(object? arg0, object? arg1, object? arg2);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Searches for downloaded items or mobiles across multiple type/hue. Returns the first serial as a string and stores the entire ordered result for FindItem, FindCount and GetFoundItems.

<a name="uo-findlist-parameters"></a>
### Parameters

- `list` — Name of the non-empty set AddFindList; or a flat array of numeric type; or a string of types delimited by |, comma, semicolon, or space, such as "0x0EED|0x0F7A". Array/string types use any hue. [type,hue] pairs within an array are not supported; for hue, create a named set. The order of the entries determines the priority. Graphic/type of the item or body mobile, not its serial. Typically int 0..65535, including 0x0EED; -1 or 0xFFFF means any type when searching. Provide one value per entry. Several types are added by separate calls.
- `container` — Default -1: Items whose root container is a character (including nested bags and equipment). "my" = -1. ground, "ground", UO.Ground(), numeric 0 or 1 select the world: items on the ground and mobiles, except self. "backpack" or serial of container >1 search only for direct content, without recursion. The object alias resolves to serial; an incorrect alias can give 0, so check it with GetSerial in advance.
- `distance` — Non-negative radius of cells by max(abs(dx),abs(dy)); diagonal - one cell. Affects search for ground; the direct contents of the container are not limited by distance. By default and with a negative argument, UO.FindDistance() is taken. 0 - the same X/Y.
- `notoriety` — Default - 1, any code. A single number, the string "5|6" or a flat array of numbers specifies the allowed mobiles codes; With this filter, Items are excluded. Codes: 0 unknown, 1 innocent, 2 ally, 3 gray, 4 criminal, 5 enemy, 6 murderer, 7 invulnerable; the meaning of the relationship is determined by the server. An empty mask /any/-1 without specific codes is not restrictive. When mixing wildcards and codes, the specific codes remain a limitation. Non-numeric tokens are ignored next to valid ones; a mask of only erroneous tokens does not find anything.
- `nearest` — Default false. false/0: list entry priority first, then lower priority serial. true/1: Distance first, then recording priority, then serial. This is an order, not an additional filter.
- `maxZ` — Acceptable absolute difference between Z and the character, inclusive. The default or negative argument is UO.FindVertical(); 0 allows only the same Z. For an explicit serial container >1 the Z of the loaded container is taken (if there is none, Z of the thing); for other modes - Z candidate. The coordinates of a thing in gump are not the height of the world.
- `includeIgnored` — By default false: serial from Ignore of this runtime are excluded. true/1 only includes them in this search and does not clear Ignore.

<a name="uo-findlist-return-value"></a>
### Return value

string: hex-serial of the first result (for example "0x40000011") or the empty string "" if there are no matches. This is ID, not type, quantity and not bool: check result != "", not result == true. With a normal non-empty query, FindItem stores the same ID number, FindCount() - the number of distinct objects, GetFoundItems() - an array of their numeric serial.

<a name="uo-findlist-behavior"></a>
### Behavior

- 1 to 7 positional arguments; You can only skip the tail. To specify maxZ, pass the preceding arguments explicitly. The search is synchronous based on the locally loaded state: does not open the container, does not load content, does not check line of sight/availability, and does not attack.
- Each object is included once, even if it matches several rules. Its priority is the first matched entry. The unknown name tries to be parsed as a type string; unreadable type/hue causes a conversion error.
- A non-empty query clears previous FindItem/FindCount/GetFoundItems before selection; no matches leave empty results. Exception: An empty array or empty string list returns "" BEFORE searching and keeps the previous results. Do not count FindCount as a new result after such a call.
- Changing the definitions of AddFindList/ClearFindList/DeleteFindList does not change the set already found. The other search in this runtime replaces FindItem and the overall array, so save GetFoundItems before the nested search.
- Definitions are in the state of the given script runtime. An independent other runtime has its own set; closing the IDE window does not clear these rules. This is not a settings file or a list of global game objects.
- AddFindList appends the entry to the end; repetitions are not deleted. To re-provision your kit, first call ClearFindList("name"). Changing definitions does not clear FindItem/FindCount/GetFoundItems that have already been received.
- The record stores text fields. The numeric literal 0x0EED is stored as "3821", the string "0x0EED" is stored as "0x0EED". The search converts both options into a number, and DeleteFindList compares the stored text. Use the same form when adding and deleting.
- The unknown name in FindList is not an empty registered set: the engine attempts to parse it as a list of numeric types. A non-numeric name causes a conversion error. After deleting the last entry, create a new set before searching for that name.

<a name="uo-findlist-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-findlist-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.FindList(new[] { 0x0EED }, "backpack");
UO.Print("FindList: " + Convert.ToString(result));
```

<a name="uo-findlist-1-select-a-resource-by-priority-and-transfer-one-stack---direct-script"></a>
#### 1. Select a resource by priority and transfer one stack - direct script

**Parameters and execution flow:**

- When false, gold has priority over the second type even at greater distances. Radius 2 and maxZ=5 limit the candidates; they do not guarantee the right to pick up the thing.
- This is a real game action: only the first object found is transferred. The result MoveItem does not mean the server has confirmed the entire move.

```csharp
BuildLoot();
var item = UO.FindList("loot", "ground", 2, -1, false, 5);
if (Truth(item == ""))
{
    return null;
}
var accepted = UO.MoveItem(item, 0, "backpack");
if (Truth(accepted == 0))
{
    UO.Print("Move was not accepted");
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findlist-2-save-the-closest-mobile-of-two-notoriety---script-function"></a>
#### 2. Save the closest mobile of two notoriety - script function

**Parameters and execution flow:**

- Seven parameters: two body, world, radius 12, codes 5 or 6, closest first, difference Z not more than 10, ignored excluded. There is only selection and saving; the attacking script must separately check for suitable conditions.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.FindList("0x0190|0x0191", "ground", 12, "5|6", true, 10, false);
    if (Truth(target != ""))
    {
        UO.AddObject("candidate", target);
        UO.Print("Candidate: " + UO.GetName(target));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findlist-3-count-stocks-of-several-types-from-an-array---script-class"></a>
#### 3. Count stocks of several types from an array - script class

**Parameters and execution flow:**

- declaring the variable types[1] creates indices 0 and 1 in this engine. The units of the two types are summed, not the number of stacks. backpack limited to direct content; Inserted bags are not included here.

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
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0EED;
        types[1] = 0x0F7A;
        var first = UO.FindList(types, "backpack");
        var total = 0;
        if (Truth(first != ""))
        {
            var items = UO.GetFoundItems();
            foreach (var item in items)
            {
                total += UO.FindCount(item);
            }
        }

        if (Truth(total < 100))
        {
            UO.Print("Stock below limit: " + Convert.ToString(total));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findman"></a>
## UO.FindMan

[Українська](UO-Topic-search#uo-findman) · [Русский](RU-UO-Topic-search#uo-findman) · [English](EN-UO-Topic-search#uo-findman) · [Deutsch](DE-UO-Topic-search#uo-findman) · [Français](FR-UO-Topic-search#uo-findman) · [Italiano](IT-UO-Topic-search#uo-findman) · [Español](ES-UO-Topic-search#uo-findman) · [繁體中文](ZH-TW-UO-Topic-search#uo-findman) · [日本語](JA-UO-Topic-search#uo-findman) · [한국어](KO-UO-Topic-search#uo-findman)

<a name="uo-findman-c-signatures"></a>
### C# signatures

```csharp
void UO.FindMan();
dynamic UO.FindMan(object? arg0);
dynamic UO.FindMan(object? arg0, object? arg1);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Finds one serial by notoriety, distance, height, body and hue. Used to pre-select a target without automatic attack.

<a name="uo-findman-parameters"></a>
### Parameters

- `notoriety` — Relationship status to the character received from the server: 0 — unknown, 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 - Invulnerable. The number means one status; "5|6" or an array of numbers - any of the above. It's not the color of the clothes or the class. A negative number (usually -1), 0xFFFF, "any", an empty string or an empty array separately disables this filter. An invalid string without valid numbers does not find anyone. The order of statuses does not set priority. The 5 filter selects Enemy rather than automatically selecting any NPC/monster; actual values ​​depend on the server.
- `distance` — Horizontal radius in cells inclusive: 5 allows distance 0..5. The distance is max(abs(dx),abs(dy)), so the adjacent diagonal is also 1. By default or if the number is negative, UO.FindDistance() is taken rather than unlimited search. 0 leaves the same X/Y cell. Not the length of the route; obstacles and floors are not checked by this parameter.
- `nearest` - true/1 by default - the closest, if the distance is equal, the smaller serial; false/0 - first in the client’s list, not the furthest.
- `maxZ` — Maximum abs(target's Z - own character's Z), inclusive, in world Z units. This is not the number of floors or X/Y cells. maxZ=4 with Z player 10 allows Z target 6..14; 0 requires exactly the same height. By default/for a negative number, UO.FindVertical() is taken. On the stairs, an equal Z can eliminate the desired target. Even a small difference in Z does not prove the accessibility of the floor.
- `body` - Graphic of the character's body/NPC, not ID of a specific character and not type of the armor worn. A number, a hex string, the string "0x0190|0x0191" or an array of numbers. 0x0190 (400) - human male; 0x0191 (401) - female human. The mask unites both bodies. The list does not automatically include other races, ghosts, or transformations; table of standard graphic body types. A negative number (-1 by default), 0xFFFF, "any", an empty string or an empty array alone - any body. Unknown text without a valid number produces an empty result.
- `color` — Hue of the mobile itself: int or numeric/hex string. Negative number (-1 by default) and 0xFFFF - any hue; 0 is precisely the hue of 0, and not any meaning. Not the color of the notoriety strip or the shade of the clothing. This parameter does not check the color of the item being worn.
- `includeSelf` — true/1 allows self subject to other filters; false/0 excludes by default. Ignore also works for self.

<a name="uo-findman-return-value"></a>
### Return value

int serial, or 0 without result. Check id != 0; it is not bool and not a quantity. Does not change FindItem/FindCount/GetFoundItems and does not initiate an attack.

<a name="uo-findman-behavior"></a>
### Behavior

- Local search: only already downloaded mobiles. Ignore is taken into account; self is excluded, except for the explicit includeSelf=true in commands that support it. Containers and items are not mobiles.
- The conditions apply together (AND). Valid alternatives within body/notoriety are combined via OR. The search does not change FindItem, FindCount and GetFoundItems.
- In body/notoriety, a mask with valid numbers uses exactly these: "any|5" still limits it to the value 5. Blank/invalid elements next to valid numbers are ignored. For no restriction, pass -1 separately. Do not carry this rule to classMask: unknown class name rejects the entire list.
- Teams do not open an area of ​​the world, do not run to the goal, and do not check the passability of the route. Between the selection and the server's processing, the state of the world may change.
- Passing true and 1 is equivalent for flags, false and 0 as well. Other non-zero numbers also convert to true, but 8/9 are not separate modes; use clear true/false.
- Exact order: notoriety, distance, nearest, maxZ, body, color, includeSelf. Different from AttackNearest and GetMobiles.
- There are no parameters classMask, aliveOnly or visibleOnly. If necessary, check the found ID separately; to select among all living/visible ones, use GetMobiles so that the closest dead one does not obscure the others.

<a name="uo-findman-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-findman-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.FindMan(2, 12);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findman-1-find-and-save-closest-ally---direct-script"></a>
#### 1. Find and save closest ally - direct script

**Parameters and execution flow:**

- 2 - Ally, 12 - radius. The rest: nearest=true, maxZ=FindVertical(), any body/hue, self excluded. The team only saves the target, does not attack.

```csharp
var ally = UO.FindMan(2, 12);
if (Truth(ally == 0))
{
    return null;
}
UO.AddObject("ally_nearby", ally);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findman-2-specify-each-condition-before-further-action---script-function"></a>
#### 2. Specify each condition before further action - script function

**Parameters and execution flow:**

- The IsDead check was performed separately. body specifies bodies; bodyHue=-1 does not limit their hue. This team does not classify by clothing.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = 5;
    var radius = 8;
    dynamic nearest = true;
    var height = 4;
    var bodies = "0x0190|0x0191";
    var bodyHue = -1;
    dynamic includeMe = false;
    var enemy = UO.FindMan(status, radius, nearest, height, bodies, bodyHue, includeMe);
    if (Truth(enemy != 0))
    {
        if (Truth(UO.IsDead(enemy) == 0))
        {
            UO.Attack(enemy);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findman-3-find-the-first-mobile-with-a-specific-hue---script-class"></a>
#### 3. Find the first mobile with a specific hue - script class

**Parameters and execution flow:**

- The first -1 disables notoriety, the second -1 disables body. false in the third position disables sorting; the last false excludes self. Hue of clothing is not checked.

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
        var chosenHue = 0x0455;
        var mobile = UO.FindMan(-1, 10, false, 8, -1, chosenHue, false);
        if (Truth(mobile == 0))
        {
            return null;
        }

        UO.AddObject("body_hue_match", mobile);
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findmobile"></a>
## UO.FindMobile

[Українська](UO-Topic-search#uo-findmobile) · [Русский](RU-UO-Topic-search#uo-findmobile) · [English](EN-UO-Topic-search#uo-findmobile) · [Deutsch](DE-UO-Topic-search#uo-findmobile) · [Français](FR-UO-Topic-search#uo-findmobile) · [Italiano](IT-UO-Topic-search#uo-findmobile) · [Español](ES-UO-Topic-search#uo-findmobile) · [繁體中文](ZH-TW-UO-Topic-search#uo-findmobile) · [日本語](JA-UO-Topic-search#uo-findmobile) · [한국어](KO-UO-Topic-search#uo-findmobile)

<a name="uo-findmobile-c-signatures"></a>
### C# signatures

```csharp
int UO.FindMobile();
int UO.FindMobile(object? arg0);
int UO.FindMobile(object? arg0, object? arg1);
int UO.FindMobile(object? arg0, object? arg1, object? arg2);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Finds one closest loaded character/creature using joint string filters. The player himself is excluded.

<a name="uo-findmobile-parameters"></a>
### Parameters

- `stateFilter` - Usually all / alive / dead; optional. All arguments in the implementation are filter strings, so it is acceptable to combine multiple words in one argument.
- `rangeFilter` - Typically all / near (0..4) / medium (5..9) / far (from 10 to total radius). Numerical radius is not accepted at this position; the overall limit changes through UO.FindDistance(value).
- `verticalFilter` - all / above / below. above: candidate.Z > self.Z, below: candidate.Z < self.Z. This is not a floor or a Z numerical tolerance.
- `directionOrKind` — The fourth position of the form with four arguments: all, north/south/east/west or human/npc/mob. Can be a compound string.
- `directionFilter` — The fourth position of the form with five arguments: all or comparison X/Y north/south/east/west. This is the location relative to the self, not the direction of gaze.
- `kindFilter` - Fifth position: all / human / npc / mob. human includes male and female bodies: 0x0190 - male human, 0x0191 - female human, as well as the standard elf/gargoyle and ghost bodies. Full list: human. npc - IsNpc and human; mob - IsNpc and NOT human. The words monster and female are not accepted.

<a name="uo-findmobile-return-value"></a>
### Return value

int: serial of one mobile, or 0 if there are no matches. It is not a quantity, not an array, not type and not bool. Check found != 0 means the presence of the result; comparison found == true is not valid in C#: int is not comparable to bool.

<a name="uo-findmobile-behavior"></a>
### Behavior

- Applies to UO.FindMobile: 0 to 5 arguments. The missing tail arguments are all. Each argument can contain one word or several words separated by space, tab, comma, semicolon, | or +. All conditions are combined through AND; symbol | does not mean OR here.
- The search looks only at downloaded mobiles, excludes self and limits the distance to max(1, UO.FindDistance()). The distance is measured according to the rule max(abs(dx), abs(dy)); a diagonal square counts as one. For moving objects, the distance can take into account the queue of steps, and the X/Y/Z comparisons read the current coordinates.
- The closest one is selected from those that are suitable; with equal distance - smaller serial. Returns int serial or 0, not true/false, count or array.
- UO.FindMobile does not change FindItem/FindCount/GetFoundItems, does not apply Ignore and UO.FindVertical, and does not check visibility, passability or line of sight. It does not move, target, or load remote objects.
- Numeric radii/Z/directions, words monster, northeast, northwest, southeast, southwest are not filters. An unknown word causes an error when checking a candidate; if there are no candidates, this section may not be executed. For a diagonal area, combine north east, etc.; for numerical verification, use properties of found objects or UO.GetMobiles().

<a name="uo-findmobile-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-findmobile-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.FindMobile("all", "all", "above");
UO.Print("FindMobile: " + Convert.ToString(result));
```

<a name="uo-findmobile-1-search-and-check-the-result---direct-script"></a>
#### 1. Search and check the result - direct script

**Parameters and execution flow:**

- Passed all, all, above: The object's height is strictly greater than the character's Z. Equal Z is not suitable.
- 0 is processed before properties are read. Print shows ID, name and altitude; no game action is triggered.

```csharp
var found = UO.FindMobile("all", "all", "above");
if (Truth(found == 0))
{
    UO.Print("No matching mobile");
    return null;
}
UO.Print("ID: " + Convert.ToString(found) + " | Name: " + UO.GetName(found));
UO.Print("Z: " + Convert.ToString(UO.GetZ(found)) + " | Self Z: " + Convert.ToString(UO.GetZ("self")));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findmobile-2-combination-of-conditions-with-time-radius---script-function"></a>
#### 2. Combination of conditions with time radius - script function

**Parameters and execution flow:**

- 18—external limit; alive, near, all, all, mob sets cooperative conditions. near remains the range up to 4, medium - 5..9, far - from 10.
- Finally returns the previous radius on normal completion or a handled error. The script does not expand world loading.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(18);
        var found = UO.FindMobile("alive", "near", "all", "all", "mob");
        if (Truth(found != 0))
        {
            UO.Print("Match: " + Convert.ToString(found));
            UO.Print("Distance: " + Convert.ToString(UO.GetDistance(found)));
        }
        else
        {
            UO.Print("No match in the loaded area");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findmobile-3-complete-function-for-composite-filter---script-class"></a>
#### 3. Complete Function for Composite Filter - Script Class

**Parameters and execution flow:**

- The string "north east" is passed to helper. These are several conditions of one request, and not a sequential search for different goals.
- FindAndDescribe is declared in its entirety. It returns ID/0 without changing the target or character.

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
        var id = FindAndDescribe("north east");
        UO.Print("Returned ID: " + Convert.ToString(id));
        return null;
    }

    dynamic FindAndDescribe(dynamic filters)
    {
        var id = UO.FindMobile(filters);
        if (Truth(id == 0))
        {
            UO.Print("Nothing matched: " + filters);
            return 0;
        }

        UO.Print(UO.GetName(id) + " | " + Convert.ToString(id));
        return id;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-findmobile-4-find-the-creature-and-separately-check-the-exact-distance---direct-script"></a>
#### 4. Find the creature and separately check the exact distance - direct script

**Parameters and execution flow:**

- alive/all/all/all/mob - five supported positions. The distance 2 is checked after the closest result is obtained.
- Such a script does not check the path to the creature and does not start moving.

```csharp
var found = UO.FindMobile("alive", "all", "all", "all", "mob");
if (Truth(found == 0))
{
    UO.Print("No loaded creature");
    return null;
}
if (Truth(UO.GetDistance(found) <= 2))
{
    UO.Print("Creature within two tiles: " + Convert.ToString(found));
}
else
{
    UO.Print("Nearest creature is farther away");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-findnotoriety"></a>
## UO.FindNotoriety

[Українська](UO-Topic-search#uo-findnotoriety) · [Русский](RU-UO-Topic-search#uo-findnotoriety) · [English](EN-UO-Topic-search#uo-findnotoriety) · [Deutsch](DE-UO-Topic-search#uo-findnotoriety) · [Français](FR-UO-Topic-search#uo-findnotoriety) · [Italiano](IT-UO-Topic-search#uo-findnotoriety) · [Español](ES-UO-Topic-search#uo-findnotoriety) · [繁體中文](ZH-TW-UO-Topic-search#uo-findnotoriety) · [日本語](JA-UO-Topic-search#uo-findnotoriety) · [한국어](KO-UO-Topic-search#uo-findnotoriety)

<a name="uo-findnotoriety-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.FindNotoriety(object? arg0, object? arg1);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Searches for another mobile based on one body/type and allowed notoriety. Suitable when you need a certain kind of character with the right attitude; advanced shapes allow you to limit radius, height and hue. This is only an object selection, not an attack.

<a name="uo-findnotoriety-parameters"></a>
### Parameters

- `type` — One body numeric graphic or hex string; not serial, not type of the worn item and not the array. 0x0190 (400) - male human, 0x0191 (401) - female human; These are different precision filters. The two body require separate calls or GetMobiles with a mask. -1 or 0xFFFF - any body.
- `notoriety` — Relationship status to the character received from the server: 0 — unknown, 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 - Invulnerable. The number means one status; "5|6" or an array of numbers - any of the above. It's not the color of the clothes or the class. A negative number (usually -1), 0xFFFF, "any", an empty string or an empty array separately disables this filter. An invalid string without valid numbers does not find anyone. The order of statuses does not set priority. The 5 filter selects Enemy rather than automatically selecting any NPC/monster; actual values ​​depend on the server. Multiple values ​​are combined as OR: the number 5, the string "5|6", or a flat array of numbers/numeric strings. You can mix flat array and individual arguments. The order of values ​​does not give priority. Non-numeric tokens are excluded; a completely erroneous mask finds nothing. Nested arrays are not numbers and are ignored as invalid elements; multidimensional masks are not supported. Feature of the two-argument numeric form: only a negative code disables the filter, the numeric 0xFFFF is considered a literal code and usually does not find anyone.
- `distance` — Horizontal radius in cells inclusive: 5 allows distance 0..5. The distance is max(abs(dx),abs(dy)), so the adjacent diagonal is also 1. By default or if the number is negative, UO.FindDistance() is taken rather than unlimited search. 0 leaves the same X/Y cell. Not the length of the route; obstacles and floors are not checked by this parameter.
- `nearest` - false/0 default: first matching in world enumeration order, no guarantee of closest or smaller ID. true/1: closest, if equal, smaller serial.
- `maxZ` — Maximum abs(target's Z - own character's Z), inclusive, in world Z units. This is not the number of floors or X/Y cells. maxZ=4 with Z player 10 allows Z target 6..14; 0 requires exactly the same height. By default/for a negative number, UO.FindVertical() is taken. On the stairs, an equal Z can eliminate the desired target. Even a small difference in Z does not prove the accessibility of the floor.
- `color` — Hue of the mobile itself: int or numeric/hex string. Negative number (-1 by default) and 0xFFFF - any hue; 0 is precisely the hue of 0, and not any meaning. Not the color of the notoriety strip or the shade of the clothing. This parameter does not check the color of the item being worn.
- `container` - Absent by default: world. When specified, ground/"ground"/UO.Ground(), numbers 0/1, and -1/"my" are acceptable as compatible world designations in this particular command. An explicit container serial or "backpack" returns 0: there are no mobiles inside the container. Does not add search for things.

<a name="uo-findnotoriety-return-value"></a>
### Return value

int - serial of the selected mobile or 0 if there is no suitable one. This is ID, not graphic/type, the number of objects found or true/false: use if (found != 0) { ... }, not found == true. A found ID can be passed to UO.AddObject, UO.Attack or UO.Follow, but each game action is called separately.

<a name="uo-findnotoriety-behavior"></a>
### Behavior

- The search only reads mobiles already downloaded by the client; destroyed entries and Ignore are excluded. The call itself does not open target, does not attack, does not go to the target, and does not request remote objects from the server.
- The distance is geometric max(abs(dx),abs(dy)), not the route length. Proximity does not guarantee the absence of a wall or the accessibility of another floor. Condition may change upon return.
- Life, stealth and line of sight are not automatically checked. If they are important, use GetMobiles with aliveOnly/visibleOnly or your own checks. Having a server with Enemy status does not make any NPC eligible.
- From 2 to 7 arguments. To transmit maxZ you need to specify the previous distance and nearest. For multiple notoriety in this command, use a single mask "5|6" or a flat array in the second argument; the third argument is distance, not the second status.
- An important difference in form: two arguments with NUMERIC notoriety call bridge.FindNotoriety, discarding the old FindItem/FindCount/GetFoundItems and recording all matches. Two STRING/ARARY arguments, as well as any forms with 3..7 arguments, return only ID, retaining the same Find* fields. Do not read FindCount as the result of an extended query.
- All forms exclude self and Ignore, use the Z limit; live/visible filters and no line of sight. No matches returns 0. Unreadable type/distance/maxZ/color causes a conversion error.

<a name="uo-findnotoriety-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-findnotoriety-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.FindNotoriety(0x0190, 5);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findnotoriety-1-count-men-and-women-with-enemy-reputation---direct-script"></a>
#### 1. Count men and women with Enemy reputation - direct script

**Parameters and execution flow:**

- 0x0190 (400) is a male human body, 0x0191 (401) is a female human body. 5 - Enemy. Each call receives ONE body; the string 0x0190|0x0191 is not supported at this position. The current FindDistance/FindVertical are used.
- After the second call, FindItem/FindCount/GetFoundItems refer to female bodies only; the first quantity is stored in menCount. The returned man/woman is the first serial or 0, not the number. NPC with such bodies can also be included in the result; ghosts and other races are not included in these two body.

```csharp
var man = UO.FindNotoriety(0x0190, 5);
var menCount = UO.FindCount();
var woman = UO.FindNotoriety(0x0191, 5);
var womenCount = UO.FindCount();
UO.Print("Male humans: " + Convert.ToString(menCount));
UO.Print("Female humans: " + Convert.ToString(womenCount));
UO.Print("Total humans: " + Convert.ToString(menCount + womenCount));
```

<a name="uo-findnotoriety-2-closest-of-two-height-limited-statuses---script-function"></a>
#### 2. Closest of two height-limited statuses - script function

**Parameters and execution flow:**

- -1 in the first parameter — any body; -1 in the sixth - any hue. ground - world. FindCount has not been updated since this form; use found.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindNotoriety(-1, "5|6", 12, true, 4, -1, "ground");
    if (Truth(found != 0))
    {
        UO.AddObject("near_enemy", found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findnotoriety-3-array-of-statuses-in-the-second-parameter---scenario-class"></a>
#### 3. Array of statuses in the second parameter - scenario class

**Parameters and execution flow:**

- The array contains two codes. Missing tail arguments mean the current radius/Z, nearest=false and any hue. This is not the notation UO.FindNotoriety(type,5,6): there 6 would be the radius.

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
        dynamic[] allowed = new dynamic[checked((int)(1) + 1)];
        allowed[0] = 5;
        allowed[1] = 6;
        var found = UO.FindNotoriety(0x0191, allowed);
        if (Truth(found != 0))
        {
            UO.AddObject("allowed_mobile", found);
            UO.Print("Selected ID: " + Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findquantity"></a>
## UO.FindQuantity

[Українська](UO-Topic-search#uo-findquantity) · [Русский](RU-UO-Topic-search#uo-findquantity) · [English](EN-UO-Topic-search#uo-findquantity) · [Deutsch](DE-UO-Topic-search#uo-findquantity) · [Français](FR-UO-Topic-search#uo-findquantity) · [Italiano](IT-UO-Topic-search#uo-findquantity) · [Español](ES-UO-Topic-search#uo-findquantity) · [繁體中文](ZH-TW-UO-Topic-search#uo-findquantity) · [日本語](JA-UO-Topic-search#uo-findquantity) · [한국어](KO-UO-Topic-search#uo-findquantity)

<a name="uo-findquantity-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.FindQuantity();
```

Reads the current quantity in the first search result.

<a name="uo-findquantity-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-findquantity-return-value"></a>
### Return value

int — current Amount of an item with serial FindItem, 1 for an existing character, 0 for a missing/deleted object. Other found stacks are not cumulative. Unlike FindFullQuantity, the quantity is read from the current object when called.

<a name="uo-findquantity-behavior"></a>
### Behavior

- The data belongs to the last normal search of this script. FindType with 1–5 arguments, FindTypeEx, Count/CountEx/CountGround replace the results. Advanced filtered character commands are not required to change this snapshot.
- A new search with no matches clears FindItem, FindCount and FindFullQuantity and clears GetFoundItems. Reading a result by itself does not trigger a new search.

<a name="uo-findquantity-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-findquantity-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindQuantity();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findquantity-1-measure-gold-search-results---direct-script"></a>
#### 1. Measure gold search results - direct script

**Parameters and execution flow:**

- type=0x0EED – gold; color=-1 — any hue; backpack - only the direct contents of the backpack in this form FindType.
- int — current Amount of an item with serial FindItem, 1 for an existing character, 0 for a missing/deleted object. Other found stacks are not cumulative. Unlike FindFullQuantity, the quantity is read from the current object when called.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindQuantity();
UO.Print(Convert.ToString(value));
```

<a name="uo-findquantity-2-compare-items-and-units---script-function"></a>
#### 2. Compare Items and Units - Script Function

**Parameters and execution flow:**

- All four reads belong to one search until another search is called in between.
- For example, two stacks of 50: Items=2, First stack=50, All units=100; First ID contains the unique ID of one stack.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findquantity-3-save-result-until-next-search---script-class"></a>
#### 3. Save result until next search - script class

**Parameters and execution flow:**

- The first type is gold, the second 0x0F7A is a separate type of reagent. The new team changes the overall shot.
- saved remains the number from the first search. The second reading applies to the reagent even if there is no match.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindQuantity()));
        return null;
    }
}
```

---

<a name="uo-findtype"></a>
## UO.FindType

[Українська](UO-Topic-search#uo-findtype) · [Русский](RU-UO-Topic-search#uo-findtype) · [English](EN-UO-Topic-search#uo-findtype) · [Deutsch](DE-UO-Topic-search#uo-findtype) · [Français](FR-UO-Topic-search#uo-findtype) · [Italiano](IT-UO-Topic-search#uo-findtype) · [Español](ES-UO-Topic-search#uo-findtype) · [繁體中文](ZH-TW-UO-Topic-search#uo-findtype) · [日本語](JA-UO-Topic-search#uo-findtype) · [한국어](KO-UO-Topic-search#uo-findtype)

<a name="uo-findtype-c-signatures"></a>
### C# signatures

```csharp
string UO.FindType(object? arg0);
string UO.FindType(object? arg0, object? arg1);
string UO.FindType(object? arg0, object? arg1, object? arg2);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
```

Searches among items and characters already downloaded by the client. You can search by type, color, container, distance and additional filters. The result is a hex string serial of the selected object; an empty string means no match. The command itself does not open containers, does not pick up an item, and does not attack the found target.

<a name="uo-findtype-parameters"></a>
### Parameters

- `type` - One graphic item or body character: integer or number string. 0x0EED - gold; 0x0190 (400) - human male; 0x0191 (401) - female human. One type 0x0190 does not include 0x0191. To list characters of both genders, use GetMobiles with body="0x0190|0x0191"; the mask is not passed to this single argument FindType. A negative value or 0xFFFF clears the type filter.
- `color` - Hue/color: integer or number string. -1 or 0xFFFF means any color; 0 - specifically hue 0. Feature of the two-argument form: the lines "ground", "backpack", "my" in the second position select the search area instead of the color. "my" enables traversal of loaded subcontainers.
- `container` - Search area: "ground" - the world, "backpack" - the top level of your backpack, "my" - a backpack with loaded subcontainers in a short form; You can also pass serial of the container or the saved name of the object. Containers do not open automatically. The extended forms 7–14 of the arguments iterate over the direct contents of the given container and do not have a recursive flag.
- `range` — The fourth argument of the four-argument form: distance in cells. A negative value uses the general setting FindDistance; 0 leaves only matches on the same cell. For an item in a container, the position of the container in the world is taken into account.
- `distance` — Distance in cells at position 4 in forms of five arguments. -1 uses FindDistance; the number 0 and higher sets an explicit limit. This is the search radius, not the length of the route.
- `recursive` - ONLY the fifth argument of the form of five arguments: 1/true - also search in loaded subcontainers, 0/false - only the top level. This is not notoriety. Changing to the six-argument form changes the meaning of position 5.
- `notoriety` — Position of 5 in argument forms 6–14. Character reputation: 0 unknown, 1 innocent, 2 ally, 3 attackable, 4 criminal, 5 enemy, 6 murderer, 7 invulnerable. You can pass a number, the string "3|6" or an array of values. -1, 0xFFFF or "any" disables the filter. When the filter is active, items are excluded: they do not have notoriety.
- `nearest` - Position 6: 1/true - select the closest suitable character, and in the extended form 7–14 - the closest candidate of any allowed type; if the distance is equal, serial is used. 0/false preserves the search order. In the six-argument form, the normal item search order is used when proceeding to find items.
- `maxZ` - Position 7: maximum absolute Z height difference with own character. 0 - same height; -1 takes FindVertical. For items inside a container, the height of the container is checked. This is not a floor number.
- `mobileOnly` — Position 8: 1/true — leave only characters and mobs; 0/false - also allow items. If there is no argument, false.
- `itemOnly` — Position 9: 1/true — leave only objects; 0/false - also allow characters. If missing, false. Simultaneous mobileOnly=true and itemOnly=true give an empty result.
- `includeIgnored` — Position 10: 1/true — allow objects from IgnoreList; 0/false - exclude them. Default is false. The IgnoreList command itself does not change.
- `includeSelf` — Position 11: 1/true — allow your own character among the candidates mobile; 0/false - exclude. Default is false. Does not affect items.
- `aliveOnly` - Position 12: 1/true - exclude dead characters; 0/false - allow both states. Default is false. This filter does not check item health.
- `visibleOnly` - Position 13: 1/true - require positive check IsVisible; 0/false - do not use it. Default is false. The command still only works with objects known to the client.
- `nameMask` — Position 14: text part of the name, case insensitive. The string "orc|troll" allows either of the two matches; delimiters can also be commas and semicolons. An empty string, "any" or "-1" removes the filter. This is a substring search, not a regular expression or a mask with *. If the argument is missing, the filter is disabled.

<a name="uo-findtype-return-value"></a>
### Return value

string: For example, "0x40001234". If nothing is found - "". Check the result by comparing it with an empty string. Do not confuse it with the number of objects found or the number of steps to them.

<a name="uo-findtype-behavior"></a>
### Behavior

- There are forms with 1–14 arguments, but this is not one long signature with arbitrarily omitted parameters. Select the exact syntax line; arguments are passed positionally.
- Forms 1–5 use normal search and update FindItem/FindCount/ list of results. For forms 6–14, use the returned string directly: character filtering is done in a separate way and does not promise to update these shared values.
- For short forms, by default the search is in the world, any color, distance FindDistance, without recursion. The string "my" is a special shorthand form for a backpack with subcontainers.
- The six-argument form first looks for a matching character; In the absence of a notoriety filter and a suitable character, searching for objects is possible. The forms 7–14 combine resolved candidates and apply additional filters.
- The change in the number of arguments from five to six is ​​especially important: recursive is replaced by notoriety, and nearest becomes the sixth argument. The value 1 at position 5 then means innocent, not recursive traversal.

<a name="uo-findtype-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-findtype-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.FindType(0x0EED, -1, "backpack");
UO.Print("FindType: " + Convert.ToString(result));
```

<a name="uo-findtype-1-find-gold-in-the-top-level-of-the-backpack-and-process-the-lack-of-result---direct-script"></a>
#### 1. Find gold in the top level of the backpack and process the lack of result - direct script

**Parameters and execution flow:**

- 1: type=0x0EED - looking for gold.
- 2: color=-1 — any hue.
- 3: container="backpack" - only the direct contents of your backpack.
- gold gets the string serial. The gold="" check separates the missing item from the found item. Info(gold) displays information; the gold doesn't move.

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold == ""))
{
    UO.Print("Gold was not found in the loaded backpack");
}
else
{
    UO.Print("Gold serial: " + gold);
    UO.Info(gold);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-2-recursively-search-for-an-item-in-loaded-backpack-bags---script-function"></a>
#### 2. Recursively search for an item in loaded backpack bags - script function

**Parameters and execution flow:**

- 1: wantedType contains the graphic 0x0EED.
- 2: -1 removes the color filter.
- 3: "backpack" selects the root container.
- 4: -1 uses the current FindDistance.
- 5: recursive=1 enables traversal of subcontainers; this is a five-argument form. The contents of a closed bag that the server has not yet sent are not loaded this way.
- AddObject saves the found serial under the name found_gold only after checking the result.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedType = 0x0EED;
    var recursive = 1;
    var found = UO.FindType(wantedType, -1, "backpack", -1, recursive);
    if (Truth(found != ""))
    {
        UO.AddObject("found_gold", found);
        UO.Print("Saved object: " + found);
    }
    else
    {
        UO.Print("No matching item in loaded containers");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-3-find-the-nearest-character-with-one-of-two-reputations---scenario-class"></a>
#### 3. Find the nearest character with one of two reputations - scenario class

**Parameters and execution flow:**

- 1: body=-1 allows any body.
- 2: color=-1 allows any color.
- 3: "ground" means loaded world objects.
- 4: radius=10 limits the distance to ten cells.
- 5: reputation="3|6" - attackable or murderer. It is notoriety, not recursive.
- 6: nearest=1 asks you to choose the nearest one. The reputation filter excludes items. The example only displays information and does not attack the target.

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
        var body = -1;
        var radius = 10;
        var reputation = "3|6";
        var nearest = 1;
        var found = UO.FindType(body, -1, "ground", radius, reputation, nearest);
        if (Truth(found != ""))
        {
            UO.Print("Matching mobile: " + found);
            UO.Info(found);
        }
        else
        {
            UO.Print("No matching mobile within the radius");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-findtype-4-all-fourteen-parameters-a-live-visible-mob-with-a-suitable-name---direct-script"></a>
#### 4. All fourteen parameters: a live visible mob with a suitable name - direct script

**Parameters and execution flow:**

- 1 body=-1 and 2 hue=-1 do not limit the type and color.
- 3 scope="ground" - search in the world; 4 radius=5 - no further than five cells.
- 5 reputation=-1 allows any notoriety; 6 nearest=1 selects the nearest one.
- 7 maxZ=16 allows absolute height differences of up to 16 units.
- 8 mobileOnly=1 excludes items; 9 itemOnly=0 does not prohibit mobs.
- 10 includeIgnored=0 retains the effect of IgnoreList.
- 11 includeSelf=0 excludes your character.
- 12 aliveOnly=1 and 13 visibleOnly=1 leave visible candidates alive.
- 14 names="orc|troll" requires the substring orc or troll in a name already known to the client. All filters must be executed simultaneously.

```csharp
var body = -1;
var hue = -1;
var scope = "ground";
var radius = 5;
var reputation = -1;
var nearest = 1;
var maxZ = 16;
var mobileOnly = 1;
var itemOnly = 0;
var includeIgnored = 0;
var includeSelf = 0;
var aliveOnly = 1;
var visibleOnly = 1;
var names = "orc|troll";
var found = UO.FindType(body, hue, scope, radius, reputation, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, names);
if (Truth(found == ""))
{
    UO.Print("No loaded mobile satisfies every filter");
}
else
{
    UO.Print("Selected serial: " + found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-5-short-form-of-backpack-search---script-function"></a>
#### 5. Short form of backpack search - script function

**Parameters and execution flow:**

- 1 wantedType=0x0EED is gold.
- 2 "my" is a special string of two-argument form: selects a backpack, enables recursion and any color. Here the second argument is not hue.
- For the top level, pass "backpack" instead of "my"; for the world - "ground". The number in the second position, on the contrary, will be a color filter.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedType = 0x0EED;
    var found = UO.FindType(wantedType, "my");
    if (Truth(found != ""))
    {
        UO.Print("Found in backpack or a loaded subcontainer: " + found);
    }
    else
    {
        UO.Print("Nothing found");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-findtypeex"></a>
## UO.FindTypeEx

[Українська](UO-Topic-search#uo-findtypeex) · [Русский](RU-UO-Topic-search#uo-findtypeex) · [English](EN-UO-Topic-search#uo-findtypeex) · [Deutsch](DE-UO-Topic-search#uo-findtypeex) · [Français](FR-UO-Topic-search#uo-findtypeex) · [Italiano](IT-UO-Topic-search#uo-findtypeex) · [Español](ES-UO-Topic-search#uo-findtypeex) · [繁體中文](ZH-TW-UO-Topic-search#uo-findtypeex) · [日本語](JA-UO-Topic-search#uo-findtypeex) · [한국어](KO-UO-Topic-search#uo-findtypeex)

<a name="uo-findtypeex-c-signatures"></a>
### C# signatures

```csharp
int UO.FindTypeEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

Searches for one graphic and color in a container or on the ground and returns one found ID.

<a name="uo-findtypeex-parameters"></a>
### Parameters

- `ObjType` - Graphic/body, not serial item. 0..65534 - specific graphics; -1 or 0xFFFF - any. Other negative int in this client also remove the filter.
- `Color` — Hue, not the number of items. 0 - unpainted object; -1 or 0xFFFF - any hue. Other negative int also remove the color filter.
- `Container` - Ground: UO.Ground(), 0, -1, 0xFFFFFFFF or string ground. Backpack: string backpack or its serial. Decimal/hex serial and name AddObject are accepted. my selects his character's entire inventory, including equipment and attached bags. An unknown name causes a script error. Check the resulting serial: the explicit 0 selects the ground. The names ground/backpack are clearer than the numeric designations, which differ between command families.
- `InSub` - Mandatory true/false (1/0). false - direct contents of a specific container; true – also loaded nested bags. For the earth, recursion does not change anything. my already selects all the character's inventory.

<a name="uo-findtypeex-return-value"></a>
### Return value

int: serial first match in local traversal order; 0 if there are no matches. Not graphic, count, array or bool. Check result != 0, not result == true or result == 1. A stack is considered one object; Mobile - one object and one unit. Order does not imply closeness and is not guaranteed between searches.

<a name="uo-findtypeex-behavior"></a>
### Behavior

- All four positional arguments are needed. There are no optional arguments.
- Earth uses the FindDistance and FindVertical of this script, excluding self and including the appropriate Item and Mobile. Searching within a specific container does not apply these distance/height limits. In both cases, Ignore and destroyed objects are excluded.
- Before bypass, FindItem, FindCount, FindFullQuantity and GetFoundItems are cleared. They then relate to this search; empty search leaves zeros and an empty array. FindFullQuantity summarizes max(1, Amount) of items and by 1 for Mobile. FindQuantity reads the current quantity FindItem. Save GetFoundItems if, after another search, the previous list is still needed.
- Bridge traverses loaded items once, then Mobile if land is selected. The type, color and at least one container must match. One object is counted once, even if it meets several conditions. There is no repeated complete traversal of the world for each combination.
- Only data received by the client is read. Containers do not open, map cells do not load, there is no transfer. An empty result does not prove that the chest on the server is empty. If you need an active connection, check Connected: the search itself reads the local state.
- The first local match is stored here; an unknown name does not switch the search to the backpack. Ground also accepts 0; your FindDistance default 18, maximum 255. These are the characteristics of this client.

<a name="uo-findtypeex-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-findtypeex-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print("FindTypeEx: " + Convert.ToString(result));
```

<a name="uo-findtypeex-1-direct-backpack-contents---direct-script"></a>
#### 1. Direct backpack contents - direct script

**Parameters and execution flow:**

- 0x0EED — gold, -1 — any hue; backpack/false excludes nested bags. The three lines output the first ID in hex without 0x, the number of objects and the sum of ones. Two stacks of 20 and 50: objects 2, units 70.

```csharp
var item = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print(Hex(item));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findtypeex-2-full-time-ground-search-function---script-function"></a>
#### 2. Full Time Ground Search Function - Script Function

**Parameters and execution flow:**

- radius=5 and height=10 operate inside FindGoldNearSelf. Finally restores both limits even on return or error. The function returns serial gold or 0; Main checks != 0 before outputting.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = FindGoldNearSelf(5, 10);
    if (Truth(item != 0))
    {
        UO.Print(Hex(item));
    }
    else
    {
        UO.Print("Empty");
    }

    return null;
}

dynamic FindGoldNearSelf(dynamic radius, dynamic height)
{
    var oldDistance = UO.FindDistance();
    var oldVertical = UO.FindVertical();
    try
    {
        UO.FindDistance(radius);
        UO.FindVertical(height);
        return UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldVertical);
    }
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtypeex-3-container-name-and-nested-bags---script-class"></a>
#### 3. Container name and nested bags - script class

**Parameters and execution flow:**

- GetSerial allows backpack; checking for zero prevents random ground selection. AddObject saves ID as search_bag. true includes nested bags. GetFoundItems stores a separate array; IsObjectExists rechecks every ID.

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
        var bag = UO.GetSerial("backpack");
        if (Truth(bag != "0x00000000"))
        {
            UO.AddObject("search_bag", bag);
            UO.FindTypeEx(0x0EED, -1, "search_bag", true);
            var items = UO.GetFoundItems();
            foreach (var item in items)
            {
                if (Truth(UO.IsObjectExists(item)))
                {
                    UO.Print(Hex(item));
                }
            }
        }

        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findtypesarrayex"></a>
## UO.FindTypesArrayEx

[Українська](UO-Topic-search#uo-findtypesarrayex) · [Русский](RU-UO-Topic-search#uo-findtypesarrayex) · [English](EN-UO-Topic-search#uo-findtypesarrayex) · [Deutsch](DE-UO-Topic-search#uo-findtypesarrayex) · [Français](FR-UO-Topic-search#uo-findtypesarrayex) · [Italiano](IT-UO-Topic-search#uo-findtypesarrayex) · [Español](ES-UO-Topic-search#uo-findtypesarrayex) · [繁體中文](ZH-TW-UO-Topic-search#uo-findtypesarrayex) · [日本語](JA-UO-Topic-search#uo-findtypesarrayex) · [한국어](KO-UO-Topic-search#uo-findtypesarrayex)

<a name="uo-findtypesarrayex-c-signatures"></a>
### C# signatures

```csharp
int UO.FindTypesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

In one traversal it searches for different graphics, colors and containers and returns the one found ID. The full list is read via GetFoundItems.

<a name="uo-findtypesarrayex-parameters"></a>
### Parameters

- `ObjTypes` - Graphic/body, not serial item. 0..65534 - specific graphics; -1 or 0xFFFF - any. Other negative int in this client also remove the filter.
- `Colors` — Hue, not the number of items. 0 - unpainted object; -1 or 0xFFFF - any hue. Other negative int also remove the color filter.
- `Containers` - Ground: UO.Ground(), 0, -1, 0xFFFFFFFF or string ground. Backpack: string backpack or its serial. Decimal/hex serial and name AddObject are accepted. my selects his character's entire inventory, including equipment and attached bags. An unknown name causes a script error. Check the resulting serial: the explicit 0 selects the ground. The names ground/backpack are clearer than the numeric designations, which differ between command families.
- `InSub` - Mandatory true/false (1/0). false - direct contents of a specific container; true – also loaded nested bags. For the earth, recursion does not change anything. my already selects all the character's inventory.

<a name="uo-findtypesarrayex-return-value"></a>
### Return value

int: serial first match in local traversal order; 0 if there are no matches. Not graphic, count, array or bool. Check result != 0, not result == true or result == 1. A stack is considered one object; Mobile - one object and one unit. Order does not imply closeness and is not guaranteed between searches.

<a name="uo-findtypesarrayex-behavior"></a>
### Behavior

- Array is passed; a single value is also treated as an array of one element. declaring the variable values[1] creates indices 0 and 1: fill each. Types and colors are independent options, not pairs by index. An “any” mask in any position or an empty array of types/colors removes this filter. An empty array of containers selects the character's inventory. Repetitions and intersections of containers do not duplicate ID.
- All four positional arguments are needed. There are no optional arguments.
- Earth uses the FindDistance and FindVertical of this script, excluding self and including the appropriate Item and Mobile. Searching within a specific container does not apply these distance/height limits. In both cases, Ignore and destroyed objects are excluded.
- Before bypass, FindItem, FindCount, FindFullQuantity and GetFoundItems are cleared. They then relate to this search; empty search leaves zeros and an empty array. FindFullQuantity summarizes max(1, Amount) of items and by 1 for Mobile. FindQuantity reads the current quantity FindItem. Save GetFoundItems if, after another search, the previous list is still needed.
- Bridge traverses loaded items once, then Mobile if land is selected. The type, color and at least one container must match. One object is counted once, even if it meets several conditions. There is no repeated complete traversal of the world for each combination.
- Only data received by the client is read. Containers do not open, map cells do not load, there is no transfer. An empty result does not prove that the chest on the server is empty. If you need an active connection, check Connected: the search itself reads the local state.
- The first local match is stored here; an unknown name does not switch the search to the backpack. Ground also accepts 0; your FindDistance default 18, maximum 255. These are the characteristics of this client.

<a name="uo-findtypesarrayex-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-findtypesarrayex-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.FindTypesArrayEx(new[] { 0x0EED }, new[] { -1 }, new[] { "backpack" }, false);
UO.Print("FindTypesArrayEx: " + Convert.ToString(result));
```

<a name="uo-findtypesarrayex-1-two-graphs-on-the-ground---direct-script"></a>
#### 1. Two graphs on the ground - direct script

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

<a name="uo-findtypesarrayex-2-gold-in-the-backpack-and-on-the-ground---script-function"></a>
#### 2. Gold in the backpack and on the ground - script function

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

<a name="uo-findtypesarrayex-3-complete-function-with-result-list---script-class"></a>
#### 3. Complete Function with Result List - Script Class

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

---

<a name="uo-findvertical"></a>
## UO.FindVertical

[Українська](UO-Topic-search#uo-findvertical) · [Русский](RU-UO-Topic-search#uo-findvertical) · [English](EN-UO-Topic-search#uo-findvertical) · [Deutsch](DE-UO-Topic-search#uo-findvertical) · [Français](FR-UO-Topic-search#uo-findvertical) · [Italiano](IT-UO-Topic-search#uo-findvertical) · [Español](ES-UO-Topic-search#uo-findvertical) · [繁體中文](ZH-TW-UO-Topic-search#uo-findvertical) · [日本語](JA-UO-Topic-search#uo-findvertical) · [한국어](KO-UO-Topic-search#uo-findvertical)

<a name="uo-findvertical-c-signatures"></a>
### C# signatures

```csharp
int UO.FindVertical();
void UO.FindVertical(object? arg0);
```

Reads or modifies the allowed height difference in the default search.

<a name="uo-findvertical-parameters"></a>
### Parameters

- `value` — Optional int. Without argument - reading; value — setting. The value is limited to the range 0..120; the negative becomes 0 rather than unlimited. In the new runtime: 2; the restored state may contain a different value. The fractional number is truncated to zero; double/0x numeric strings are also acceptable. Use int to avoid implicit conversion.

<a name="uo-findvertical-return-value"></a>
### Return value

Without arguments: int - current limit (difference in world units Z), not found ID, number of objects or bool. 0 means zero limit, not failure. With value: void - no value; this is not true/false or the old setting. Once installed, read FindVertical() to find out the stored value.

<a name="uo-findvertical-behavior"></a>
### Behavior

- Height: abs(object.Z - player.Z), both ways, including border. For 0 only the same Z is suitable. This is not the floor number or the number of horizontal cells.
- The setting is stored in the runtime of the current script; its procedures use a single value. Independent runtimes have separate settings. Read and write do not trigger a search, clear FindItem/FindCount/GetFoundItems, send a packet, move a character, or load distant objects.
- FindTypeEx and FindTypesArrayEx use these limits when searching on the ground, but not inside the container. The remaining filters are type, hue, Ignore and the presence of a loaded object. FindAtCoord ignores both limits. In extended commands, explicit distance/maxZ can override settings; -1 in such parameters means to take the setting, as opposed to setting the setting itself to -1. FindList also filters Z when searching in containers; the specified container exception does not apply to it.
- Before searching temporarily, save the value and restore it to Finally. The installation is not automatically canceled. Finally works on normal completion and a caught script error; The emergency stop cannot be used as a cleaning mechanism.

<a name="uo-findvertical-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-findvertical-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.FindVertical();
UO.Print("FindVertical: " + Convert.ToString(result));
```

<a name="uo-findvertical-1-read-set-and-range-limit---direct-script"></a>
#### 1. Read, Set and Range Limit - Direct Script

**Parameters and execution flow:**

- previous saves the actual setting. value:=10 sets the normal limit; 1000 shows the limit to 120. Print reads the result as a separate call without an argument. Finally restores previous.

```csharp
var previous = UO.FindVertical();
try
{
    UO.FindVertical(10);
    UO.Print(Convert.ToString(UO.FindVertical()));
    UO.FindVertical(1000);
    UO.Print(Convert.ToString(UO.FindVertical()));
}
finally
{
    UO.FindVertical(previous);
}
```

<a name="uo-findvertical-2-temporary-ground-search---script-function"></a>
#### 2. Temporary Ground Search - Script Function

**Parameters and execution flow:**

- previous saves the calling code's setting. 10 changes only FindVertical; the second limit remains the same. 0x0EED - gold graphics, -1 - any hue, Container=-1 - world, false - without container recursion. id - one serial; != 0 checks for availability. FindCount counts entire objects/stacks. Finally restores the setting, not the list of results.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindVertical();
    try
    {
        UO.FindVertical(10);
        var id = UO.FindTypeEx(0x0EED, -1, -1, false);
        if (Truth(id != 0))
        {
            UO.Print(Hex(id) + ":" + Convert.ToString(UO.FindCount()));
        }
        else
        {
            UO.Print("0");
        }
    }
    finally
    {
        UO.FindVertical(previous);
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findvertical-3-full-function-countgroundinrange---script-class"></a>
#### 3. Full function CountGroundInRange - script class

**Parameters and execution flow:**

- CountGroundInRange(graphic, radius, height) stores both limits, sets radius=5 and height=10, looks for graphic=0x0EED and returns FindCount(). A stack is considered one object. The complete function is given after Main. Finally restores both limits even when exiting via return; the search result remains available.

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
        var count = CountGroundInRange(0x0EED, 5, 10);
        UO.Print(Convert.ToString(count));
        return null;
    }

    dynamic CountGroundInRange(dynamic graphic, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypeEx(graphic, -1, -1, false);
            return UO.FindCount();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }
}
```

---

<a name="uo-getfindedlist"></a>
## UO.GetFindedList

[Українська](UO-Topic-search#uo-getfindedlist) · [Русский](RU-UO-Topic-search#uo-getfindedlist) · [English](EN-UO-Topic-search#uo-getfindedlist) · [Deutsch](DE-UO-Topic-search#uo-getfindedlist) · [Français](FR-UO-Topic-search#uo-getfindedlist) · [Italiano](IT-UO-Topic-search#uo-getfindedlist) · [Español](ES-UO-Topic-search#uo-getfindedlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-getfindedlist) · [日本語](JA-UO-Topic-search#uo-getfindedlist) · [한국어](KO-UO-Topic-search#uo-getfindedlist)

<a name="uo-getfindedlist-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetFindedList(object? arg0);
```

Creates a copy of the list ID of the last normal search.

<a name="uo-getfindedlist-parameters"></a>
### Parameters

- `UserList` — Required compatibility argument. In the current implementation, it is not populated or modified: the list is returned as the result of the command. You can pass 0. For a form without arguments, use GetFoundItems.

<a name="uo-getfindedlist-return-value"></a>
### Return value

Array<int> is a separate array of serial/ID in last search order. An empty Array if there were no matches. Does not contain graphic, hue or Amount. Changing the returned array does not edit the saved search list.

<a name="uo-getfindedlist-behavior"></a>
### Behavior

- Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server.
- Array - array with indices starting from 0. Store it in var, check ArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action.
- The data belongs to the last normal search of this script. FindType with 1–5 arguments, FindTypeEx, Count/CountEx/CountGround replace the results. Advanced filtered character commands are not required to change this snapshot.
- A new search with no matches clears FindItem, FindCount and FindFullQuantity and clears GetFoundItems. Reading a result by itself does not trigger a new search.

<a name="uo-getfindedlist-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getfindedlist-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.GetFindedList(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getfindedlist-1-get-list-size---direct-script"></a>
#### 1. Get list size - direct script

**Parameters and execution flow:**

- The usual FindType for gold in the backpack is pre-made. UserList=0 is not an output parameter.
- Length - number of records/ID. This is not the amount of Amount in stacks. The empty list gives 0.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var items = UO.GetFindedList(0);
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getfindedlist-2-traverse-all-found-id---script-function"></a>
#### 2. Traverse all found ID - script function

**Parameters and execution flow:**

- The usual FindType for gold in the backpack is pre-made. UserList=0 is not an output parameter.
- items[i] — numeric serial. Hex is used for output only. The loop does not access the last index.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    var items = UO.GetFindedList(0);
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfindedlist-3-check-first-record-before-reading---script-class"></a>
#### 3. Check First Record Before Reading - Script Class

**Parameters and execution flow:**

- The usual FindType for gold in the backpack is pre-made. UserList=0 is not an output parameter.
- Two different things are checked: the record in the snapshot and the existence of the object now. Order without explicit sorting does not mean closeness.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var items = UO.GetFindedList(0);
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getfounditems"></a>
## UO.GetFoundItems

[Українська](UO-Topic-search#uo-getfounditems) · [Русский](RU-UO-Topic-search#uo-getfounditems) · [English](EN-UO-Topic-search#uo-getfounditems) · [Deutsch](DE-UO-Topic-search#uo-getfounditems) · [Français](FR-UO-Topic-search#uo-getfounditems) · [Italiano](IT-UO-Topic-search#uo-getfounditems) · [Español](ES-UO-Topic-search#uo-getfounditems) · [繁體中文](ZH-TW-UO-Topic-search#uo-getfounditems) · [日本語](JA-UO-Topic-search#uo-getfounditems) · [한국어](KO-UO-Topic-search#uo-getfounditems)

<a name="uo-getfounditems-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetFoundItems();
```

Creates a copy of the list ID of the last normal search.

<a name="uo-getfounditems-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getfounditems-return-value"></a>
### Return value

Array<int> is a separate array of serial/ID in last search order. An empty Array if there were no matches. Does not contain graphic, hue or Amount. Changing the returned array does not edit the saved search list.

<a name="uo-getfounditems-behavior"></a>
### Behavior

- Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server.
- Array - array with indices starting from 0. Store it in var, check ArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action.
- The data belongs to the last normal search of this script. FindType with 1–5 arguments, FindTypeEx, Count/CountEx/CountGround replace the results. Advanced filtered character commands are not required to change this snapshot.
- A new search with no matches clears FindItem, FindCount and FindFullQuantity and clears GetFoundItems. Reading a result by itself does not trigger a new search.

<a name="uo-getfounditems-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getfounditems-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.GetFoundItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getfounditems-1-get-list-size---direct-script"></a>
#### 1. Get list size - direct script

**Parameters and execution flow:**

- The usual FindType for gold in the backpack is pre-made. There are no parameters.
- Length - number of records/ID. This is not the amount of Amount in stacks. The empty list gives 0.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var items = UO.GetFoundItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getfounditems-2-traverse-all-found-id---script-function"></a>
#### 2. Traverse all found ID - script function

**Parameters and execution flow:**

- The usual FindType for gold in the backpack is pre-made. There are no parameters.
- items[i] — numeric serial. Hex is used for output only. The loop does not access the last index.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    var items = UO.GetFoundItems();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfounditems-3-check-first-record-before-reading---script-class"></a>
#### 3. Check First Record Before Reading - Script Class

**Parameters and execution flow:**

- The usual FindType for gold in the backpack is pre-made. There are no parameters.
- Two different things are checked: the record in the snapshot and the existence of the object now. Order without explicit sorting does not mean closeness.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var items = UO.GetFoundItems();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getignorelist"></a>
## UO.GetIgnoreList

[Українська](UO-Topic-search#uo-getignorelist) · [Русский](RU-UO-Topic-search#uo-getignorelist) · [English](EN-UO-Topic-search#uo-getignorelist) · [Deutsch](DE-UO-Topic-search#uo-getignorelist) · [Français](FR-UO-Topic-search#uo-getignorelist) · [Italiano](IT-UO-Topic-search#uo-getignorelist) · [Español](ES-UO-Topic-search#uo-getignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-getignorelist) · [日本語](JA-UO-Topic-search#uo-getignorelist) · [한국어](KO-UO-Topic-search#uo-getignorelist)

<a name="uo-getignorelist-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetIgnoreList();
```

Shows specific ID added to the serial filter via Ignore. Helps to check which items have already been processed and are excluded from the re-search. The named type/hue rules from AddIgnoreList are not included in this array.

<a name="uo-getignorelist-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getignorelist-return-value"></a>
### Return value

Array<int> — serial from the Ignore list in ascending numerical order ID. Empty Array when the list is empty. ID may no longer exist in the world; These are search rules, not a list of visible items.

<a name="uo-getignorelist-behavior"></a>
### Behavior

- Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server.
- Array - array with indices starting from 0. Store it in var, check ArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action.
- In the client, the set belongs to the general state of the profile scripts. The array is a copy: IgnoreOff(serial) clears one exception, IgnoreReset clears all serial. They do not disable selected type/hue rules; they require SelectIgnoreList, DeleteIgnoreList or ClearIgnoreList. GetContent/GetEquipment and GetWorldItems without arguments do not apply this filter themselves.

<a name="uo-getignorelist-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getignorelist-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetIgnoreList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getignorelist-1-get-list-size---direct-script"></a>
#### 1. Get list size - direct script

**Parameters and execution flow:**

- There are no parameters; a snapshot of explicit serial exceptions is read. An empty array does not mean that there are no named type/hue rules.
- Length - number of records/ID. This is not the amount of Amount in stacks. The empty list gives 0.

```csharp
var items = UO.GetIgnoreList();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getignorelist-2-traverse-all-found-id---script-function"></a>
#### 2. Traverse all found ID - script function

**Parameters and execution flow:**

- There are no parameters; a snapshot of explicit serial exceptions is read. An empty array does not mean that there are no named type/hue rules.
- items[i] — numeric serial. Hex is used for output only. The loop does not access the last index.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetIgnoreList();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getignorelist-3-check-first-record-before-reading---script-class"></a>
#### 3. Check First Record Before Reading - Script Class

**Parameters and execution flow:**

- There are no parameters; a snapshot of explicit serial exceptions is read. An empty array does not mean that there are no named type/hue rules.
- Two different things are checked: the record in the snapshot and the existence of the object now. Order without explicit sorting does not mean closeness.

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
        var items = UO.GetIgnoreList();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getworlditems"></a>
## UO.GetWorldItems

[Українська](UO-Topic-search#uo-getworlditems) · [Русский](RU-UO-Topic-search#uo-getworlditems) · [English](EN-UO-Topic-search#uo-getworlditems) · [Deutsch](DE-UO-Topic-search#uo-getworlditems) · [Français](FR-UO-Topic-search#uo-getworlditems) · [Italiano](IT-UO-Topic-search#uo-getworlditems) · [Español](ES-UO-Topic-search#uo-getworlditems) · [繁體中文](ZH-TW-UO-Topic-search#uo-getworlditems) · [日本語](JA-UO-Topic-search#uo-getworlditems) · [한국어](KO-UO-Topic-search#uo-getworlditems)

<a name="uo-getworlditems-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetWorldItems();
dynamic UO.GetWorldItems(object? arg0);
dynamic UO.GetWorldItems(object? arg0, object? arg1);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Returns an array ID of world items or the selected container.

<a name="uo-getworlditems-parameters"></a>
### Parameters

- `type` — First argument of the filtered form: graphic/type, -1 or 0xFFFF — any. This is not serial. Without all arguments, a separate form without filtering is used.
- `color` - Hue; default - 1, any color. 0xFFFF also allows any hue.
- `distance` — Radius in cells along X/Y. Negative value or absence use FindDistance; 0 means the same cell. For a container, the distance to the container is checked, not its internal X/Y.
- `container` - Default to ground. ground, numeric 0/1 and their strings are ground. backpack, my and numeric -1 are the direct contents of the backpack. Serial/hex-string/alias of the container - its direct contents; self selects items whose parent is a character. An unknown name and a missing backpack give an empty array, not land.
- `nearest` — Default false. true sorts by distance, then by numeric serial. For one container, the distance for all results is the same.
- `maxZ` — Permissible height difference relative to self. Negative value or absence use FindVertical; 0 requires the same height. In a container, the height of the container itself is taken.

<a name="uo-getworlditems-return-value"></a>
### Return value

Array<int> - serial/ID items, not type, coordinates or Amount. An empty Array with no matches. GetWorldItems() returns all loaded items outside containers without Ignore/range/height; GetWorldItems(type,...) uses the listed filters and Ignore. NPC/players are not included in any form.

<a name="uo-getworlditems-behavior"></a>
### Behavior

- Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server.
- Array - array with indices starting from 0. Store it in var, check ArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action.
- The photo FindItem/FindCount/GetFoundItems does not change. The team does not open the container or go through the enclosed bags.
- To disable restrictions, -1 is not enough: this is the selection of the current setting, not the infinite radius. Specify the desired non-negative distance/maxZ or use the form without arguments for all loaded land items.

<a name="uo-getworlditems-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getworlditems-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetWorldItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getworlditems-1-count-all-loaded-land-items---direct-script"></a>
#### 1. Count all loaded land items - direct script

**Parameters and execution flow:**

- No parameters: special form without filters.
- The result does not mean all map or server items. Ignore does not apply here.

```csharp
var items = UO.GetWorldItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getworlditems-2-find-the-nearest-stack-of-the-desired-type-and-color---script-function"></a>
#### 2. Find the nearest stack of the desired type and color - script function

**Parameters and execution flow:**

- type=0x0EED — gold, color=-1 — any; distance=5, container=ground, nearest=true, maxZ=3.
- The first entry is the closest matching non-ignorable item; distance does not check walls or carry accessibility.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetWorldItems(0x0EED, -1, 5, "ground", true, 3);
    if (Truth(ArrayLength(items) > 0))
    {
        var item = items[0];
        if (Truth(UO.Exists(item)))
        {
            UO.Print("Nearest ID: 0x" + Hex(item));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getworlditems-3-count-direct-contents-of-backpack---script-class"></a>
#### 3. Count direct contents of backpack - script class

**Parameters and execution flow:**

- Any type/color; my chooses a backpack. The distance 20 and the difference Z 255 refer to the container. false preserves the original order.
- Straight items are counted, not units in stacks and not the contents of nested bags. Without a backpack, an empty Array is returned.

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
        var items = UO.GetWorldItems(-1, -1, 20, "my", false, 255);
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
