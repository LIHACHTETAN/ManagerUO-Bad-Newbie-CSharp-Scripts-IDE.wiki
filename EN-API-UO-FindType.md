[Українська](API-UO-FindType) · [Русский](RU-API-UO-FindType) · [English](EN-API-UO-FindType) · [Deutsch](DE-API-UO-FindType) · [Français](FR-API-UO-FindType) · [Italiano](IT-API-UO-FindType) · [Español](ES-API-UO-FindType) · [繁體中文](ZH-TW-API-UO-FindType) · [日本語](JA-API-UO-FindType) · [한국어](KO-API-UO-FindType)

# UO.FindType

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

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

## Parameters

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

## Return value

string: For example, "0x40001234". If nothing is found - "". Check the result by comparing it with an empty string. Do not confuse it with the number of objects found or the number of steps to them.

## Behavior

- There are forms with 1–14 arguments, but this is not one long signature with arbitrarily omitted parameters. Select the exact syntax line; arguments are passed positionally.
- Forms 1–5 use normal search and update FindItem/FindCount/ list of results. For forms 6–14, use the returned string directly: character filtering is done in a separate way and does not promise to update these shared values.
- For short forms, by default the search is in the world, any color, distance FindDistance, without recursion. The string "my" is a special shorthand form for a backpack with subcontainers.
- The six-argument form first looks for a matching character; In the absence of a notoriety filter and a suitable character, searching for objects is possible. The forms 7–14 combine resolved candidates and apply additional filters.
- The change in the number of arguments from five to six is ​​especially important: recursive is replaced by notoriety, and nearest becomes the sixth argument. The value 1 at position 5 then means innocent, not recursive traversal.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Find gold in the top level of the backpack and process the lack of result - direct script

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

### 2. Recursively search for an item in loaded backpack bags - script function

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

### 3. Find the nearest character with one of two reputations - scenario class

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

### 4. All fourteen parameters: a live visible mob with a suitable name - direct script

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

### 5. Short form of backpack search - script function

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
