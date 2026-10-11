[Українська](API-UO-FindList) · [Русский](RU-API-UO-FindList) · [English](EN-API-UO-FindList) · [Deutsch](DE-API-UO-FindList) · [Français](FR-API-UO-FindList) · [Italiano](IT-API-UO-FindList) · [Español](ES-API-UO-FindList) · [繁體中文](ZH-TW-API-UO-FindList) · [日本語](JA-API-UO-FindList) · [한국어](KO-API-UO-FindList)

# UO.FindList

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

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

## Parameters

- `list` — Name of the non-empty set AddFindList; or a flat array of numeric type; or a string of types delimited by |, comma, semicolon, or space, such as "0x0EED|0x0F7A". Array/string types use any hue. [type,hue] pairs within an array are not supported; for hue, create a named set. The order of the entries determines the priority. Graphic/type of the item or body mobile, not its serial. Typically int 0..65535, including 0x0EED; -1 or 0xFFFF means any type when searching. Provide one value per entry. Several types are added by separate calls.
- `container` — Default -1: Items whose root container is a character (including nested bags and equipment). "my" = -1. ground, "ground", UO.Ground(), numeric 0 or 1 select the world: items on the ground and mobiles, except self. "backpack" or serial of container >1 search only for direct content, without recursion. The object alias resolves to serial; an incorrect alias can give 0, so check it with GetSerial in advance.
- `distance` — Non-negative radius of cells by max(abs(dx),abs(dy)); diagonal - one cell. Affects search for ground; the direct contents of the container are not limited by distance. By default and with a negative argument, UO.FindDistance() is taken. 0 - the same X/Y.
- `notoriety` — Default - 1, any code. A single number, the string "5|6" or a flat array of numbers specifies the allowed mobiles codes; With this filter, Items are excluded. Codes: 0 unknown, 1 innocent, 2 ally, 3 gray, 4 criminal, 5 enemy, 6 murderer, 7 invulnerable; the meaning of the relationship is determined by the server. An empty mask /any/-1 without specific codes is not restrictive. When mixing wildcards and codes, the specific codes remain a limitation. Non-numeric tokens are ignored next to valid ones; a mask of only erroneous tokens does not find anything.
- `nearest` — Default false. false/0: list entry priority first, then lower priority serial. true/1: Distance first, then recording priority, then serial. This is an order, not an additional filter.
- `maxZ` — Acceptable absolute difference between Z and the character, inclusive. The default or negative argument is UO.FindVertical(); 0 allows only the same Z. For an explicit serial container >1 the Z of the loaded container is taken (if there is none, Z of the thing); for other modes - Z candidate. The coordinates of a thing in gump are not the height of the world.
- `includeIgnored` — By default false: serial from Ignore of this runtime are excluded. true/1 only includes them in this search and does not clear Ignore.

## Return value

string: hex-serial of the first result (for example "0x40000011") or the empty string "" if there are no matches. This is ID, not type, quantity and not bool: check result != "", not result == true. With a normal non-empty query, FindItem stores the same ID number, FindCount() - the number of distinct objects, GetFoundItems() - an array of their numeric serial.

## Behavior

- 1 to 7 positional arguments; You can only skip the tail. To specify maxZ, pass the preceding arguments explicitly. The search is synchronous based on the locally loaded state: does not open the container, does not load content, does not check line of sight/availability, and does not attack.
- Each object is included once, even if it matches several rules. Its priority is the first matched entry. The unknown name tries to be parsed as a type string; unreadable type/hue causes a conversion error.
- A non-empty query clears previous FindItem/FindCount/GetFoundItems before selection; no matches leave empty results. Exception: An empty array or empty string list returns "" BEFORE searching and keeps the previous results. Do not count FindCount as a new result after such a call.
- Changing the definitions of AddFindList/ClearFindList/DeleteFindList does not change the set already found. The other search in this runtime replaces FindItem and the overall array, so save GetFoundItems before the nested search.
- Definitions are in the state of the given script runtime. An independent other runtime has its own set; closing the IDE window does not clear these rules. This is not a settings file or a list of global game objects.
- AddFindList appends the entry to the end; repetitions are not deleted. To re-provision your kit, first call ClearFindList("name"). Changing definitions does not clear FindItem/FindCount/GetFoundItems that have already been received.
- The record stores text fields. The numeric literal 0x0EED is stored as "3821", the string "0x0EED" is stored as "0x0EED". The search converts both options into a number, and DeleteFindList compares the stored text. Use the same form when adding and deleting.
- The unknown name in FindList is not an empty registered set: the engine attempts to parse it as a list of numeric types. A non-numeric name causes a conversion error. After deleting the last entry, create a new set before searching for that name.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Select a resource by priority and transfer one stack - direct script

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

### 2. Save the closest mobile of two notoriety - script function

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

### 3. Count stocks of several types from an array - script class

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
