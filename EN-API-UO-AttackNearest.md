[Українська](API-UO-AttackNearest) · [Русский](RU-API-UO-AttackNearest) · [English](EN-API-UO-AttackNearest) · [Deutsch](DE-API-UO-AttackNearest) · [Français](FR-API-UO-AttackNearest) · [Italiano](IT-API-UO-AttackNearest) · [Español](ES-API-UO-AttackNearest) · [繁體中文](ZH-TW-API-UO-AttackNearest) · [日本語](JA-API-UO-AttackNearest) · [한국어](KO-API-UO-AttackNearest)

# UO.AttackNearest

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.AttackNearest(object? arg0);
int UO.AttackNearest(object? arg0, object? arg1);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
```

Selects one suitable combat target and passes it to the attack handler. Filters limit acceptable characters; custom classMask sets equipment and class priority, nearest — choice within a class.

## Parameters

- `notoriety` — Relationship status to the character received from the server: 0 — unknown, 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 - Invulnerable. The number means one status; "5|6" or an array of numbers - any of the above. It's not the color of the clothes or the class. A negative number (usually -1), 0xFFFF, "any", an empty string or an empty array separately disables this filter. An invalid string without valid numbers does not find anyone. The order of statuses does not set priority. The 5 filter selects Enemy rather than automatically selecting any NPC/monster; actual values ​​depend on the server.
- `distance` — Horizontal radius in cells inclusive: 5 allows distance 0..5. The distance is max(abs(dx),abs(dy)), so the adjacent diagonal is also 1. By default or if the number is negative, UO.FindDistance() is taken rather than unlimited search. 0 leaves the same X/Y cell. Not the length of the route; obstacles and floors are not checked by this parameter.
- `body` - Graphic of the character's body/NPC, not ID of a specific character and not type of the armor worn. A number, a hex string, the string "0x0190|0x0191" or an array of numbers. 0x0190 (400) - human male; 0x0191 (401) - female human. The mask unites both bodies. The list does not automatically include other races, ghosts, or transformations; table of standard graphic body types. A negative number (-1 by default), 0xFFFF, "any", an empty string or an empty array alone - any body. Unknown text without a valid number produces an empty result.
- `maxZ` — Maximum abs(target's Z - own character's Z), inclusive, in world Z units. This is not the number of floors or X/Y cells. maxZ=4 with Z player 10 allows Z target 6..14; 0 requires exactly the same height. By default/for a negative number, UO.FindVertical() is taken. On the stairs, an equal Z can eliminate the desired target. Even a small difference in Z does not prove the accessibility of the floor.
- `nearest` - true/1 by default selects the closest matching character; equal distance is allowed by smaller serial. false/0 keeps the first matching object in the client list order, does not select the furthest one. With classMask, class priority applies first, then intra-class distance.
- `color` — Hue of the mobile itself: int or numeric/hex string. Negative number (-1 by default) and 0xFFFF - any hue; 0 is precisely the hue of 0, and not any meaning. Not the color of the notoriety strip or the shade of the clothing. This parameter does not check the color of the item being worn.
- `classMask` — Names of rules predefined by UO.SetClassMask in the same script runtime. For example, "DTMH|hunter|spare" - priority from left to right; an array of strings is also allowed. Any names, case is not important. Line separators: |, comma or ;. Any unknown name/empty element inside the list deselects the entire selection: result 0, no attack. This is not a numeric bitmask: 7 does not mean three classes. A missing argument, -1, "-1", "any", "all", or the empty string separately disables the class filter. Mage/Tank/Archer are not built in: without registering such rules, there will be no matches.
- `aliveOnly` - true/1 excludes mobiles with IsDead != 0; false/0 does not add this condition by default. Not comparing HP to zero, not searching for corpse items, and not guaranteeing that the target will remain alive after being summoned.
- `visibleOnly` - true/1 requires IsVisible=1 according to the current state of ClassicUO; false/0 does not add a condition by default. This is the visibility of the loaded object to the client, not a wall/sight line check. For geometric checking there is a separate UO.CheckLOS with coordinates; the server may still reject the action.

## Return value

int - serial selected mobile, or 0 when there is no suitable target or classMask is invalid. This is not a 1/0-flag, not a body/type, not a distance or confirmation of a strike. Check enemy != 0; enemy == true is not valid in C#: int does not compare to bool. If ID is non-zero, the ClassicUO handler can still show confirmation of the Innocent attack; the server may reject the action.

## Behavior

- Local search: only already downloaded mobiles. Ignore is taken into account; self is excluded, except for the explicit includeSelf=true in commands that support it. Containers and items are not mobiles.
- The conditions apply together (AND). Valid alternatives within body/notoriety are combined via OR. The search does not change FindItem, FindCount and GetFoundItems.
- In body/notoriety, a mask with valid numbers uses exactly these: "any|5" still limits it to the value 5. Blank/invalid elements next to valid numbers are ignored. For no restriction, pass -1 separately. Do not carry this rule to classMask: unknown class name rejects the entire list.
- Teams do not open an area of ​​the world, do not run to the goal, and do not check the passability of the route. Between the selection and the server's processing, the state of the world may change.
- Passing true and 1 is equivalent for flags, false and 0 as well. Other non-zero numbers also convert to true, but 8/9 are not separate modes; use clear true/false.
- The name is a custom label, not a server profession. You can call the rule DTMH, my_group or any other word. The engine does not determine skills/class on the server by character name.
- In required, one type or flat array means at least one thing from the list. An array of groups means: you need at least one thing from EACH group. For example, [leather, staves] requires leather AND a staff. This is a set of alternatives, and not a requirement to wear the entire wardrobe listed.
- Any item worn from forbidden excludes the character from this rule, even if the required ones are met. Leather plus a prohibited chain does not pass the leather rule. Other rules continue to be tested.
- Only loaded items worn on layers 1..24 except for the backpack 21 are counted. The contents of the backpack/chest, mount 25, magazine 26..28 and bank 29 are not considered clothing. Compares graphic/type; The serial, name and hue things are not used here.
- The list does not match without the appropriate equipment loaded. The absence of a prohibited item in local data does not prove its absence on the server if the server has not yet sent the equipment. The client does not guess hidden data.
- The rules belong to one runtime script, including its functions and Includes; are not transferred to other independent launches and are not saved in the profile. When starting again, define them again, for example by the general setup procedure. A repeated SetClassMask replaces the rule with the same name, only after the new data has been fully verified.
- Arrays are copied during registration. Changing the original array does not change the rule: repeat SetClassMask. Multiple matching rules are resolved by the order of the names in classMask. There are no standard server clothing tables.
- 1..9 positional arguments are supported. You can skip the tail; to set classMask the first six arguments must be passed. Use named var to see the meaning of each position.
- One target is selected and the attack is sent once. This is not an automatic combat cycle. Without classMask the equipment filter and item reading are not performed.
- First the general filters, then the priority from left to right, then the nearest. nearest=false still preserves class priority, but within the first matching class it selects the first mobile in the client list.
- The old attempt to search for a substring in a name/title has been replaced by equipment rules. Move such scripts to an explicit SetClassMask; The character's name no longer identifies him as a specific class.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Nearest Enemy in five cells: short form - direct script

**Parameters and execution flow:**

- body=-1, maxZ=FindVertical(), nearest=true, color=-1, classMask disabled, aliveOnly=false, visibleOnly=false. To be sure to exclude dead people, use the full form below.

```csharp
var enemy = UO.AttackNearest(5, 5);
if (Truth(enemy == 0))
{
    return null;
}
UO.AddObject("combat_target", enemy);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Only given bodies and same height: all flags without classes - script function

**Parameters and execution flow:**

- maxZ=0 is useful for strict height comparisons, but may cut off the target at the step. visibleOnly does not check the wall. All nine arguments are signed; returns ID, not true.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = "5|6";
    var radius = 8;
    var bodies = "0x0190|0x0191";
    var heightTolerance = 0;
    dynamic chooseNearest = true;
    var bodyHue = -1;
    var equipmentClasses = -1;
    dynamic requireAlive = true;
    dynamic requireVisible = true;
    var enemy = UO.AttackNearest(status, radius, bodies, heightTolerance, chooseNearest, bodyHue, equipmentClasses, requireAlive, requireVisible);
    if (Truth(enemy != 0))
    {
        UO.AddObject("enemy_same_height", enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Your own names, your own things and order of attack - scenario class

**Parameters and execution flow:**

- DTMH is selected first; only if there are no suitable DTMH - heavy, then hunter. DTMH on 10 cells has priority over heavy on 2 cells. To reverse the order, change the line classMask. Of the two DTMH, the closest one is selected.
- Gear is a completely reduced user function C#, not a separate command UO. The two arrays in Gear(leather, staves) form two required groups. Adding a type to leather expands the alternatives; does not require wearing two leather items.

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
        var leather = Gear(0x13C4, 0x13C7);
        var staves = Gear(0x0DF0, 0x0E81);
        var chain = Gear(0x13BF, 0x13C0);
        var plate = Gear(0x1415, 0x1411);
        var bows = Gear(0x13B2, 0x0F50);
        UO.SetClassMask("DTMH", Gear(leather, staves), chain);
        UO.SetClassMask("охотник", bows);
        UO.SetClassMask("тяжёлый", plate);
        var notoriety = "5|6";
        var distance = 12;
        var body = -1;
        var maxZ = 8;
        dynamic nearest = true;
        var color = -1;
        var classMask = "DTMH|тяжёлый|охотник";
        dynamic aliveOnly = true;
        dynamic visibleOnly = true;
        var enemy = UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly);
        if (Truth(enemy == 0))
        {
            UO.Print("No matching enemy; no attack sent");
            return null;
        }

        UO.AddObject("selected_enemy", enemy);
        return null;
    }

    dynamic Gear(params dynamic[] values)
    {
        return values;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. nearest=false: first in the list, not the farthest - direct script

**Parameters and execution flow:**

- 10 is the radius, 4 is the permissible difference Z, both -1 after the flag disable color and classMask. The order of the client list is not guaranteed between world updates. For predictable proximity, use true.

```csharp
dynamic sortByDistance = false;
var target = UO.AttackNearest(5, 10, -1, 4, sortByDistance, -1, -1, true, true);
if (Truth(target == 0))
{
    return null;
}
UO.AddObject("current_enemy", target);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5. Reorder User Groups - Script Function

**Parameters and execution flow:**

- Only the order of the labels changes: no new clothing tables or names need to be added to the client. To prevent fallback on a heavy one, remove it from priority.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leather = Gear(0x13C4, 0x13C7);
    var staves = Gear(0x0DF0, 0x0E81);
    var chain = Gear(0x13BF, 0x13C0);
    var plate = Gear(0x1415, 0x1411);
    var bows = Gear(0x13B2, 0x0F50);
    UO.SetClassMask("DTMH", Gear(leather, staves), chain);
    UO.SetClassMask("охотник", bows);
    UO.SetClassMask("тяжёлый", plate);
    var priority = "охотник|DTMH|тяжёлый";
    var enemy = UO.AttackNearest(5, 12, -1, 8, true, -1, priority, true, true);
    if (Truth(enemy != 0))
    {
        UO.AddObject("priority_enemy", enemy);
    }

    return null;
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
