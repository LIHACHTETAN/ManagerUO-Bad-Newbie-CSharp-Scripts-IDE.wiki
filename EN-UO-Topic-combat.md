[Українська](UO-Topic-combat) · [Русский](RU-UO-Topic-combat) · [English](EN-UO-Topic-combat) · [Deutsch](DE-UO-Topic-combat) · [Français](FR-UO-Topic-combat) · [Italiano](IT-UO-Topic-combat) · [Español](ES-UO-Topic-combat) · [繁體中文](ZH-TW-UO-Topic-combat) · [日本語](JA-UO-Topic-combat) · [한국어](KO-UO-Topic-combat)

# Combat

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Detailed command pages: [UO.LastAttack](EN-API-UO-LastAttack) · [UO.WarTargetID](EN-API-UO-WarTargetID)

Attack, combat mode, weapon abilities and bandage healing. The client's request and the action taken by the server are different.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Attack | [UO.Attack](EN-UO-Topic-combat#uoattack-1) |
| AttackNearest | [UO.AttackNearest](EN-UO-Topic-combat#uoattacknearest) |
| LastAttack | [UO.LastAttack](EN-UO-Topic-combat#uolastattack) |
| WarMode | [UO.WarMode](EN-UO-Topic-combat#uowarmode) |
| WarTarget | [UO.WarTargetID](EN-UO-Topic-combat#uowartargetid) |
| Weapon Abilities | [UO.GetWeaponAbilities](EN-UO-Topic-combat#uogetweaponabilities-1) · [UO.GetAbilityID](EN-UO-Topic-combat#uogetabilityid) · [UO.GetAbilityName](EN-UO-Topic-combat#uogetabilityname) · [UO.GetActiveAbility](EN-UO-Topic-combat#uogetactiveability) |
| Primary Ability | [UO.UsePrimaryAbility](EN-UO-Topic-combat#uouseprimaryability) |
| Secondary Ability | [UO.UseSecondaryAbility](EN-UO-Topic-combat#uousesecondaryability) |
| Special Moves | [UO.Specmove](EN-UO-Topic-combat#uospecmove) |
| BandageSelf | [UO.BandageSelf](EN-UO-Topic-combat#uobandageself) |

<a id="все-команды-темы"></a>
## All theme commands

### Attack

[UO.Attack](EN-UO-Topic-combat#uoattack-1) · [UO.AttackNearest](EN-UO-Topic-combat#uoattacknearest) · [UO.LastAttack](EN-UO-Topic-combat#uolastattack) · [UO.WarMode](EN-UO-Topic-combat#uowarmode) · [UO.IsWarMode](EN-UO-Topic-combat#uoiswarmode) · [UO.SetWarMode](EN-UO-Topic-combat#uosetwarmode) · [UO.WarTargetID](EN-UO-Topic-combat#uowartargetid)

### Weapon Abilities

[UO.GetWeaponAbilities](EN-UO-Topic-combat#uogetweaponabilities-1) · [UO.GetAbilityID](EN-UO-Topic-combat#uogetabilityid) · [UO.GetAbilityName](EN-UO-Topic-combat#uogetabilityname) · [UO.GetActiveAbility](EN-UO-Topic-combat#uogetactiveability) · [UO.UseAbility](EN-UO-Topic-combat#uouseability) · [UO.UsePrimaryAbility](EN-UO-Topic-combat#uouseprimaryability) · [UO.UseSecondaryAbility](EN-UO-Topic-combat#uousesecondaryability) · [UO.Specmove](EN-UO-Topic-combat#uospecmove)

### BandageSelf

[UO.BandageSelf](EN-UO-Topic-combat#uobandageself)

## Custom Equipment Classes

[UO.SetClassMask](EN-UO-Topic-combat#uosetclassmask) · [UO.ClearClassMask](EN-UO-Topic-combat#uoclearclassmask) · [UO.AttackNearest](EN-UO-Topic-combat#uoattacknearest)

The names of the groups and the types of items worn are specified by the script; the order of names through `|` specifies priority.

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.Attack

[Parameters, result and all scenarios](EN-UO-Topic-combat#uoattack-1)

```csharp
var selected = UO.LastTarget();
var allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true);
var i = 0;
while (Truth(i < ArrayLength(allowed)))
{
    if (Truth(allowed[i] == selected))
    {
        UO.Attack(selected);
        return null;
    }
    i += 1;
}
UO.Print("Selected target does not pass the filters");

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetWeaponAbilities

[Parameters, result and all scenarios](EN-UO-Topic-combat#uogetweaponabilities-1)

```csharp
var abilities = UO.GetWeaponAbilities();
UO.Print(UO.GetArrayLength(abilities));
```

## Complete command reference

---

<a name="uo-attack"></a>
## UO.Attack

[Українська](UO-Topic-combat#uoattack-1) · [Русский](RU-UO-Topic-combat#uoattack-1) · [English](EN-UO-Topic-combat#uoattack-1) · [Deutsch](DE-UO-Topic-combat#uoattack-1) · [Français](FR-UO-Topic-combat#uoattack-1) · [Italiano](IT-UO-Topic-combat#uoattack-1) · [Español](ES-UO-Topic-combat#uoattack-1) · [繁體中文](ZH-TW-UO-Topic-combat#uoattack-1) · [日本語](JA-UO-Topic-combat#uoattack-1) · [한국어](KO-UO-Topic-combat#uoattack-1)

<a name="uo-attack-c-signatures"></a>
### C# signatures

```csharp
void UO.Attack(object? objID);
```

Directs an attack request to a specific serial. Suitable when the target has already been selected by the user or found by another team; There is no independent search by clothing/distance here.

<a name="uo-attack-parameters"></a>
### Parameters

- `objID` — Serial mobile: int, decimal/hex string, or resolvable object name (for example lasttarget or name AddObject). Not graphic/type and not class name. Required argument; 0 is not a combat stop command. To select a target without its ID use search or game target.

<a name="uo-attack-return-value"></a>
### Return value

void - no value. Write UO.Attack(enemy) on a separate line, not var result=UO.Attack(...). Ending a call does not confirm hit, damage, or server acceptance.

<a name="uo-attack-behavior"></a>
### Behavior

- The challenge itself does not drop dead, distant, self, allies, empty serial, or items. Check the selected target; preferably filtered mobile from GetMobiles/FindMan.
- A script request does not open the GUI criminal-action confirmation. It updates LastAttack/NewTargetSystemSerial and sends the attack request; the server decides acceptance and consequences. Manual GUI attacks retain their configured confirmation.
- The command does not enable WarMode, does not double-click the mouse, does not plot a route, and does not start a repeated-attack loop. Combat mode and subsequent combat depend on the server.
- A resolution error may occur for a string with an unknown object name. The Exists check proves the presence of the object, but not that it is mobile; GetMobiles is given by mobiles.

<a name="uo-attack-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-attack-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Attack");
UO.Attack(UO.LastTarget());
```

<a name="uo-attack-1-attack-the-last-selected-live-target-after-checking---direct-script"></a>
#### 1. Attack the last selected live target after checking - direct script

**Parameters and execution flow:**

- lasttarget can be an item or a friendly character. The allowed list excludes these cases; Attack is called at most once.

```csharp
var selected = UO.LastTarget();
var allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true);
var i = 0;
while (Truth(i < ArrayLength(allowed)))
{
    if (Truth(allowed[i] == selected))
    {
        UO.Attack(selected);
        return null;
    }
    i += 1;
}
UO.Print("Selected target does not pass the filters");

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-attack-2-find-enemy-first-then-attack-when-altitude-is-available---script-function"></a>
#### 2. Find Enemy first, then attack when altitude is available - script function

**Parameters and execution flow:**

- FindMan returns serial and does not attack. The IsDead check is added separately because FindMan does not have aliveOnly.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var enemy = UO.FindMan(5, 6, true, 4, -1, -1, false);
    if (Truth(enemy == 0))
    {
        return null;
    }

    if (Truth(UO.IsDead(enemy) == 0))
    {
        UO.AddObject("enemy", enemy);
        UO.Attack(enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-attack-3-closest-target-with-separate-geometry-check---scenario-class"></a>
#### 3. Closest target with separate geometry check - scenario class

**Parameters and execution flow:**

- GetMobiles is already ordered nearest=true. If there is a wall in front of the first target, the next one is checked; the presence of visibleOnly does not in itself replace CheckLOS. Server verification may vary.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true);
        var i = 0;
        while (Truth(i < ArrayLength(targets)))
        {
            var enemy = targets[i];
            if (Truth(UO.CheckLOS(UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum())))
            {
                UO.Attack(enemy);
                return null;
            }

            i += 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-attack-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-attack-uoattackobjid--uoattackany"></a>
#### `UO.Attack(objID)` — `UO.Attack(Any)`

**Parameters:** `objID` (Any/Integer/String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Attack`](EN-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeattack): `bridge.Attack(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "attack": bridge.Attack(Arg(0)); return InjectionValue.Unit;
```

<a name="uo-attack-uoattackobjid--uoattackinteger"></a>
#### `UO.Attack(objID)` — `UO.Attack(Integer)`

**Parameters:** `objID` (Any/Integer/String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Attack`](EN-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoattack).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Attack`](EN-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeattack): `bridge.Attack(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Attack(int id) => bridge.Attack(id);
```

<a name="uo-attack-uoattackobjid--uoattackstring"></a>
#### `UO.Attack(objID)` — `UO.Attack(String)`

**Parameters:** `objID` (Any/Integer/String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Attack`](EN-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoattack).
- [`InjectionScript.Runtime.InjectionApiUO.Attack`](EN-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoattack): `Attack(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Attack(string id) => Attack(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-attacknearest"></a>
## UO.AttackNearest

[Українська](UO-Topic-combat#uoattacknearest) · [Русский](RU-UO-Topic-combat#uoattacknearest) · [English](EN-UO-Topic-combat#uoattacknearest) · [Deutsch](DE-UO-Topic-combat#uoattacknearest) · [Français](FR-UO-Topic-combat#uoattacknearest) · [Italiano](IT-UO-Topic-combat#uoattacknearest) · [Español](ES-UO-Topic-combat#uoattacknearest) · [繁體中文](ZH-TW-UO-Topic-combat#uoattacknearest) · [日本語](JA-UO-Topic-combat#uoattacknearest) · [한국어](KO-UO-Topic-combat#uoattacknearest)

<a name="uo-attacknearest-c-signatures"></a>
### C# signatures

```csharp
int UO.AttackNearest(object? notoriety);
int UO.AttackNearest(object? notoriety, object? distance);
int UO.AttackNearest(object? notoriety, object? distance, object? body);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color, object? classMask);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color, object? classMask, object? aliveOnly);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color, object? classMask, object? aliveOnly, object? visibleOnly);
```

Selects one suitable combat target and passes it to the attack handler. Filters limit acceptable characters; custom classMask sets equipment and class priority, nearest — choice within a class.

<a name="uo-attacknearest-parameters"></a>
### Parameters

- `notoriety` — Relationship status to the character received from the server: 0 — unknown, 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 - Invulnerable. The number means one status; "5|6" or an array of numbers - any of the above. It's not the color of the clothes or the class. A negative number (usually -1), 0xFFFF, "any", an empty string or an empty array separately disables this filter. An invalid string without valid numbers does not find anyone. The order of statuses does not set priority. The 5 filter selects Enemy rather than automatically selecting any NPC/monster; actual values ​​depend on the server.
- `distance` — Horizontal radius in cells inclusive: 5 allows distance 0..5. The distance is max(abs(dx),abs(dy)), so the adjacent diagonal is also 1. By default or if the number is negative, UO.FindDistance() is taken rather than unlimited search. 0 leaves the same X/Y cell. Not the length of the route; obstacles and floors are not checked by this parameter.
- `body` - Graphic of the character's body/NPC, not ID of a specific character and not type of the armor worn. A number, a hex string, the string "0x0190|0x0191" or an array of numbers. 0x0190 (400) - human male; 0x0191 (401) - female human. The mask unites both bodies. The list does not automatically include other races, ghosts, or transformations; table of standard graphic body types. A negative number (-1 by default), 0xFFFF, "any", an empty string or an empty array alone - any body. Unknown text without a valid number produces an empty result.
- `maxZ` — Maximum abs(target's Z - own character's Z), inclusive, in world Z units. This is not the number of floors or X/Y cells. maxZ=4 with Z player 10 allows Z target 6..14; 0 requires exactly the same height. By default/for a negative number, UO.FindVertical() is taken. On the stairs, an equal Z can eliminate the desired target. Even a small difference in Z does not prove the accessibility of the floor.
- `nearest` - true/1 by default selects the closest matching character; equal distance is allowed by smaller serial. false/0 keeps the first matching object in the client list order, does not select the furthest one. With classMask, class priority applies first, then intra-class distance.
- `color` — Hue of the mobile itself: int or numeric/hex string. Negative number (-1 by default) and 0xFFFF - any hue; 0 is precisely the hue of 0, and not any meaning. Not the color of the notoriety strip or the shade of the clothing. This parameter does not check the color of the item being worn.
- `classMask` — Names of rules predefined by UO.SetClassMask in the same script runtime. For example, "DTMH|hunter|spare" - priority from left to right; an array of strings is also allowed. Any names, case is not important. Line separators: |, comma or ;. Any unknown name/empty element inside the list deselects the entire selection: result 0, no attack. This is not a numeric bitmask: 7 does not mean three classes. A missing argument, -1, "-1", "any", "all", or the empty string separately disables the class filter. Mage/Tank/Archer are not built in: without registering such rules, there will be no matches.
- `aliveOnly` - true/1 excludes mobiles with IsDead != 0; false/0 does not add this condition by default. Not comparing HP to zero, not searching for corpse items, and not guaranteeing that the target will remain alive after being summoned.
- `visibleOnly` - true/1 requires IsVisible=1 according to the current state of ClassicUO; false/0 does not add a condition by default. This is the visibility of the loaded object to the client, not a wall/sight line check. For geometric checking there is a separate UO.CheckLOS with coordinates; the server may still reject the action.

<a name="uo-attacknearest-return-value"></a>
### Return value

int - serial selected mobile, or 0 when there is no suitable target or classMask is invalid. This is not a 1/0-flag, not a body/type, not a distance or confirmation of a strike. Check enemy != 0; enemy == true is not valid in C#: int does not compare to bool. If ID is non-zero, the ClassicUO handler can still show confirmation of the Innocent attack; the server may reject the action.

<a name="uo-attacknearest-behavior"></a>
### Behavior

- Local search: only already downloaded mobiles. Ignore is taken into account; self is excluded, except for the explicit includeSelf=true in commands that support it. Containers and items are not mobiles.
- The conditions apply together (AND). Valid alternatives within body/notoriety are combined via OR. The search does not change FindItem, FindCount and GetFoundItems.
- In body/notoriety, a mask with valid numbers uses exactly these: "any|5" still limits it to the value 5. Blank/invalid elements next to valid numbers are ignored. For no restriction, pass -1 separately. Do not carry this rule to classMask: unknown class name rejects the entire list.
- Teams do not open an area of ​​the world, do not run to the goal, and do not check the passability of the route. Between the selection and the server's processing, the state of the world may change.
- Passing true and 1 is equivalent for flags, false and 0 as well. Other non-zero numbers also convert to true, but 8/9 are not separate modes; use clear true/false.
- The name is a custom label, not a server profession. You can call the rule DTMH, my_group or any other word. The engine does not determine skills/class on the server by character name.
- In required, one type or flat array means at least one thing from the list. An array of groups means: you need at least one thing from EACH group. For example, [leather, staves] requires leather AND a staff. This is a set of alternatives, and not a requirement to wear the entire wardrobe listed.
- Any item worn from forbidden excludes the character from this rule, even if the required ones are met. Leather plus a prohibited chain does not pass the leather rule. Other rules continue to be tested.
- Only loaded items worn on layers 1..24 except for the backpack 21 are counted. The contents of the backpack/chest, mount 25, journal 26..28 and bank 29 are not considered clothing. Compares graphic/type; The serial, name and hue things are not used here.
- The list does not match without the appropriate equipment loaded. The absence of a prohibited item in local data does not prove its absence on the server if the server has not yet sent the equipment. The client does not guess hidden data.
- The rules belong to one runtime script, including its functions and Includes; are not transferred to other independent launches and are not saved in the profile. When starting again, define them again, for example by the general setup procedure. A repeated SetClassMask replaces the rule with the same name, only after the new data has been fully verified.
- Arrays are copied during registration. Changing the original array does not change the rule: repeat SetClassMask. Multiple matching rules are resolved by the order of the names in classMask. There are no standard server clothing tables.
- 1..9 positional arguments are supported. You can skip the tail; to set classMask the first six arguments must be passed. Use named var to see the meaning of each position.
- One target is selected and the attack is sent once. This is not an automatic combat cycle. Without classMask the equipment filter and item reading are not performed.
- First the general filters, then the priority from left to right, then the nearest. nearest=false still preserves class priority, but within the first matching class it selects the first mobile in the client list.
- The old attempt to search for a substring in a name/title has been replaced by equipment rules. Move such scripts to an explicit SetClassMask; The character's name no longer identifies him as a specific class.

<a name="uo-attacknearest-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-attacknearest-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.AttackNearest(5, 5);
UO.Print("AttackNearest: " + Convert.ToString(result));
```

<a name="uo-attacknearest-1-nearest-enemy-in-five-cells-short-form---direct-script"></a>
#### 1. Nearest Enemy in five cells: short form - direct script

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

<a name="uo-attacknearest-2-only-given-bodies-and-same-height-all-flags-without-classes---script-function"></a>
#### 2. Only given bodies and same height: all flags without classes - script function

**Parameters and execution flow:**

- maxZ=0 is useful for strict height comparisons, but may cut off the target at the step. visibleOnly does not check the wall. All nine arguments are signed; returns ID, not true.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-attacknearest-3-your-own-names-your-own-things-and-order-of-attack---scenario-class"></a>
#### 3. Your own names, your own things and order of attack - scenario class

**Parameters and execution flow:**

- DTMH is selected first; only if there are no suitable DTMH - heavy, then hunter. DTMH on 10 cells has priority over heavy on 2 cells. To reverse the order, change the line classMask. Of the two DTMH, the closest one is selected.
- Gear is a completely reduced user function C#, not a separate command UO. The two arrays in Gear(leather, staves) form two required groups. Adding a type to leather expands the alternatives; does not require wearing two leather items.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<a name="uo-attacknearest-4-nearestfalse-first-in-the-list-not-the-farthest---direct-script"></a>
#### 4. nearest=false: first in the list, not the farthest - direct script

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

<a name="uo-attacknearest-5-reorder-user-groups---script-function"></a>
#### 5. Reorder User Groups - Script Function

**Parameters and execution flow:**

- Only the order of the labels changes: no new clothing tables or names need to be added to the client. To prevent fallback on a heavy one, remove it from priority.

```csharp
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-attacknearest-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-attacknearest-uoattacknearestnotoriety--uoattacknearestany"></a>
#### `UO.AttackNearest(notoriety)` — `UO.AttackNearest(Any)`

**Parameters:** `notoriety` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](EN-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-attacknearest).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuocompactattacknearest): `CompactAttackNearest(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="uo-attacknearest-uoattacknearestnotoriety-distance--uoattacknearestanyany"></a>
#### `UO.AttackNearest(notoriety, distance)` — `UO.AttackNearest(Any,Any)`

**Parameters:** `notoriety` (Any), `distance` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](EN-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-attacknearest).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuocompactattacknearest): `CompactAttackNearest(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="uo-attacknearest-uoattacknearestnotoriety-distance-body--uoattacknearestanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body)` — `UO.AttackNearest(Any,Any,Any)`

**Parameters:** `notoriety` (Any), `distance` (Any), `body` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](EN-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-attacknearest).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuocompactattacknearest): `CompactAttackNearest(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz--uoattacknearestanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ)` — `UO.AttackNearest(Any,Any,Any,Any)`

**Parameters:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](EN-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-attacknearest).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuocompactattacknearest): `CompactAttackNearest(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest--uoattacknearestanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest)` — `UO.AttackNearest(Any,Any,Any,Any,Any)`

**Parameters:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](EN-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-attacknearest).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuocompactattacknearest): `CompactAttackNearest(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color--uoattacknearestanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any)`

**Parameters:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](EN-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-attacknearest).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuocompactattacknearest): `CompactAttackNearest(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color-classmask--uoattacknearestanyanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any,Any)`

**Parameters:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any), `classMask` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](EN-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-attacknearest).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuocompactattacknearest): `CompactAttackNearest(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color-classmask-aliveonly--uoattacknearestanyanyanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameters:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any), `classMask` (Any), `aliveOnly` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](EN-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-attacknearest).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuocompactattacknearest): `CompactAttackNearest(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color-classmask-aliveonly-visibleonly--uoattacknearestanyanyanyanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameters:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any), `classMask` (Any), `aliveOnly` (Any), `visibleOnly` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](EN-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-attacknearest).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuocompactattacknearest): `CompactAttackNearest(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-bandageself"></a>
## UO.BandageSelf

[Українська](UO-Topic-combat#uobandageself) · [Русский](RU-UO-Topic-combat#uobandageself) · [English](EN-UO-Topic-combat#uobandageself) · [Deutsch](DE-UO-Topic-combat#uobandageself) · [Français](FR-UO-Topic-combat#uobandageself) · [Italiano](IT-UO-Topic-combat#uobandageself) · [Español](ES-UO-Topic-combat#uobandageself) · [繁體中文](ZH-TW-UO-Topic-combat#uobandageself) · [日本語](JA-UO-Topic-combat#uobandageself) · [한국어](KO-UO-Topic-combat#uobandageself)

<a name="uo-bandageself-c-signatures"></a>
### C# signatures

```csharp
void UO.BandageSelf();
```

Places the character as UO.Wait-target and uses a bandage of type `0x0E21` selected from the backpack. The operation is sent by the client and executed asynchronously by the server.

<a name="uo-bandageself-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-bandageself-return-value"></a>
### Return value

`void`. The method does not return the treatment status and does not wait for bandaging to complete.

<a name="uo-bandageself-behavior"></a>
### Behavior

- Runtime sets the target `Self`, then searches the backpack for the closest matching item of type `0x0E21` with any hue and uses it. If the bandage is not found, the search reports this to the system log; the search result is not returned to the calling script. The possibility and result of treatment depend on the server state of the character.

<a name="uo-bandageself-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-bandageself-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.BandageSelf");
UO.BandageSelf();
```

<a name="uo-bandageself-1-use-the-bandage-found-in-the-backpack-on-yourself-once---direct-script"></a>
#### 1. Use the bandage found in the backpack on yourself once. - direct script

**Parameters and execution flow:**

- Use the bandage found in the backpack on yourself once.

```csharp
UO.BandageSelf();
```

<a name="uo-bandageself-2-first-check-the-connection-then-dispatch-the-action-the-call-does-not-wait-for-the-end-of-treatment---script-function"></a>
#### 2. First check the connection, then dispatch the action; the call does not wait for the end of treatment. - script function

**Parameters and execution flow:**

- First check the connection, then dispatch the action; the call does not wait for the end of treatment.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.BandageSelf();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-bandageself-3-the-procedure-only-reports-the-use-of-the-bandage-and-does-not-report-the-success-of-the-treatment---script-class"></a>
#### 3. The procedure only reports the use of the bandage and does not report the success of the treatment. - script class

**Parameters and execution flow:**

- The procedure only reports the use of the bandage and does not report the success of the treatment.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ApplyBandage();
        return null;
    }

    void ApplyBandage()
    {
        UO.BandageSelf();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-bandageself-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-bandageself-uobandageself--uobandageself"></a>
#### `UO.BandageSelf()` — `UO.BandageSelf()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.BandageSelf`](EN-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuobandageself).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](EN-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuofindtype): `FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"))`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetSelf`](EN-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuowaittargetself): `WaitTargetSelf()`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuouseobject): `UseObject(foundBandages)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage("No bandages found.")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void BandageSelf()

        {

            var foundBandages = FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"));

            if (foundBandages != string.Empty)

            {

                WaitTargetSelf();

                UseObject(foundBandages);

            }

            else

                SystemMessage("No bandages found.");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearclassmask"></a>
## UO.ClearClassMask

[Українська](UO-Topic-combat#uoclearclassmask) · [Русский](RU-UO-Topic-combat#uoclearclassmask) · [English](EN-UO-Topic-combat#uoclearclassmask) · [Deutsch](DE-UO-Topic-combat#uoclearclassmask) · [Français](FR-UO-Topic-combat#uoclearclassmask) · [Italiano](IT-UO-Topic-combat#uoclearclassmask) · [Español](ES-UO-Topic-combat#uoclearclassmask) · [繁體中文](ZH-TW-UO-Topic-combat#uoclearclassmask) · [日本語](JA-UO-Topic-combat#uoclearclassmask) · [한국어](KO-UO-Topic-combat#uoclearclassmask)

<a name="uo-clearclassmask-c-signatures"></a>
### C# signatures

```csharp
int UO.ClearClassMask();
int UO.ClearClassMask(object? name);
```

Removes one custom equipment rule or all rules of the current script runtime. Useful before reconfiguring sets or disabling temporary priority.

<a name="uo-clearclassmask-parameters"></a>
### Parameters

- `name` — Optional name passed to SetClassMask. Case is not important. Without arguments, all rules for this runtime are deleted. This is not a priority string: "mage|tank" is not allowed here; remove one at a time or call without arguments.

<a name="uo-clearclassmask-return-value"></a>
### Return value

int — number of deleted rules. With the name 1 means deleted, 0 - there was no such rule. Without arguments, 0..N, not a boolean flag, is returned. Therefore, compare the overall result with > 0, and not with true.

<a name="uo-clearclassmask-behavior"></a>
### Behavior

- Does not cancel an attack that has already been sent and does not stop the script. Does not change character equipment.
- Once deleted, the name remains unknown to the next AttackNearest. Remove it from classMask as well or register it again; an unknown name blocks all selection.
- Other people's runtimes and their rules are not affected. For a regular search without classes, use classMask=-1 rather than the empty mandatory clothing set.

<a name="uo-clearclassmask-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-clearclassmask-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.ClearClassMask();
UO.Print("ClearClassMask: " + Convert.ToString(result));
```

<a name="uo-clearclassmask-1-remove-temporary-class-and-use-remaining-one---direct-script"></a>
#### 1. Remove temporary class and use remaining one - direct script

**Parameters and execution flow:**

- Removal does not switch weapons or end the fight. It only changes further classification.

```csharp
UO.SetClassMask("временный", 0x13B2);
UO.SetClassMask("основной", 0x1415);
UO.ClearClassMask("временный");
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "основной", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("main_enemy", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clearclassmask-2-recreate-all-rules-for-another-task---script-function"></a>
#### 2. Recreate all rules for another task - script function

**Parameters and execution flow:**

- removed — number of removed rules. A new set is created in the same runtime, without restarting the client.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetClassMask("старый_набор", 0x13B2);
    var removed = UO.ClearClassMask();
    UO.SetClassMask("новый_набор", 0x0F50);
    var enemy = UO.AttackNearest(5, 8, -1, 4, true, -1, "новый_набор", true, true);
    if (Truth(enemy != 0))
    {
        UO.AddObject("new_enemy", enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clearclassmask-3-reset-rules-and-go-to-normal-immediate-target---scenario-class"></a>
#### 3. Reset rules and go to normal immediate target - scenario class

**Parameters and execution flow:**

- Do not pass the remote name: the result would be 0. -1 disables clothes only; other filters continue to work.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.SetClassMask("по_одежде", 0x13C4);
        UO.ClearClassMask();
        var classes = -1;
        var enemy = UO.AttackNearest(5, 5, -1, 4, true, -1, classes, true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("enemy_without_classes", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearclassmask-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-clearclassmask-uoclearclassmask--uoclearclassmask"></a>
#### `UO.ClearClassMask()` — `UO.ClearClassMask()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [ClearClassMask]`](EN-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoregisterclassmaskapi-clearclassmask).
- [`InjectionScript.Runtime.InjectionApiUO.ClearClassMask`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoclearclassmask): `ClearClassMask(null)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(ClearClassMask(null))
```

<a name="uo-clearclassmask-uoclearclassmaskname--uoclearclassmaskany"></a>
#### `UO.ClearClassMask(name)` — `UO.ClearClassMask(Any)`

**Parameters:** `name` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [ClearClassMask]`](EN-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoregisterclassmaskapi-clearclassmask).
- [`InjectionScript.Runtime.InjectionApiUO.ClearClassMask`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoclearclassmask): `ClearClassMask(ReadClassName(args[0]))`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadClassName`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoreadclassname): `ReadClassName(args[0])`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(ClearClassMask(ReadClassName(args[0])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getabilityid"></a>
## UO.GetAbilityID

[Українська](UO-Topic-combat#uogetabilityid) · [Русский](RU-UO-Topic-combat#uogetabilityid) · [English](EN-UO-Topic-combat#uogetabilityid) · [Deutsch](DE-UO-Topic-combat#uogetabilityid) · [Français](FR-UO-Topic-combat#uogetabilityid) · [Italiano](IT-UO-Topic-combat#uogetabilityid) · [Español](ES-UO-Topic-combat#uogetabilityid) · [繁體中文](ZH-TW-UO-Topic-combat#uogetabilityid) · [日本語](JA-UO-Topic-combat#uogetabilityid) · [한국어](KO-UO-Topic-combat#uogetabilityid)

<a name="uo-getabilityid-c-signatures"></a>
### C# signatures

```csharp
int UO.GetAbilityID(object? abilityName);
```

Resolves a weapon ability name or number string in the ID client directory.

<a name="uo-getabilityid-parameters"></a>
### Parameters

- `abilityName` - string: name AbilityData, enum Ability name or decimal ID. Spaces/punctuation are removed when comparing names and are not case sensitive.

<a name="uo-getabilityid-return-value"></a>
### Return value

int 1..AbilityData.Abilities.Length - known ability; 0 is an unknown name, an empty normalized string, or a numeric ID outside the directory.

<a name="uo-getabilityid-behavior"></a>
### Behavior

- ResolveClassicUOAbilityId first parses the decimal int, then compares the normalized directory and enum names. The command does not activate the ability or check for compatibility with the current weapon.

<a name="uo-getabilityid-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getabilityid-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetAbilityID("Armor Ignore");
UO.Print("GetAbilityID: " + Convert.ToString(result));
```

<a name="uo-getabilityid-1-resolve-name---direct-script"></a>
#### 1. Resolve name - direct script

**Parameters and execution flow:**

- The number represents the ID of the catalog, not the use of the ability.

```csharp
var id = UO.GetAbilityID("Armor Ignore");
UO.Print(Convert.ToString(id));
```

<a name="uo-getabilityid-2-number-string---script-function"></a>
#### 2. Number String - Script Function

**Parameters and execution flow:**

- The line 1 traverses the resolver's numerical path.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetAbilityID("1");
    UO.Print(Convert.ToString(id));
    return null;
}
```

<a name="uo-getabilityid-3-unknown-name---script-class"></a>
#### 3. Unknown Name - Script Class

**Parameters and execution flow:**

- A missing name returns 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var id = UO.GetAbilityID("unknown-example-ability");
        UO.Print(Convert.ToString(id));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getabilityid-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getabilityid-uogetabilityidabilityname--uogetabilityidstring"></a>
#### `UO.GetAbilityID(abilityName)` — `UO.GetAbilityID(String)`

**Parameters:** `abilityName` (String)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GetAbilityID`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuogetabilityid).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`](EN-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeresolveability): `bridge.ResolveAbility(abilityName)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetAbilityID(string abilityName) => bridge.ResolveAbility(abilityName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getabilityname"></a>
## UO.GetAbilityName

[Українська](UO-Topic-combat#uogetabilityname) · [Русский](RU-UO-Topic-combat#uogetabilityname) · [English](EN-UO-Topic-combat#uogetabilityname) · [Deutsch](DE-UO-Topic-combat#uogetabilityname) · [Français](FR-UO-Topic-combat#uogetabilityname) · [Italiano](IT-UO-Topic-combat#uogetabilityname) · [Español](ES-UO-Topic-combat#uogetabilityname) · [繁體中文](ZH-TW-UO-Topic-combat#uogetabilityname) · [日本語](JA-UO-Topic-combat#uogetabilityname) · [한국어](KO-UO-Topic-combat#uogetabilityname)

<a name="uo-getabilityname-c-signatures"></a>
### C# signatures

```csharp
string UO.GetAbilityName(object? abilityId);
```

Returns the name of a weapon's ability from its ID directory.

<a name="uo-getabilityname-parameters"></a>
### Parameters

- `abilityId` - int: indexing ID starts with 1; bridge reads AbilityData.Abilities[abilityId-1].

<a name="uo-getabilityname-return-value"></a>
### Return value

string directory name. For ID less than 1 or greater than the directory length, an empty string is returned.

<a name="uo-getabilityname-behavior"></a>
### Behavior

- The reading is local and does not activate the ability. ID of the catalog does not mean that the ability is present in the current weapon.

<a name="uo-getabilityname-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getabilityname-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetAbilityName(1);
UO.Print("GetAbilityName: " + Convert.ToString(result));
```

<a name="uo-getabilityname-1-first-name---direct-script"></a>
#### 1. First name - direct script

**Parameters and execution flow:**

- ID 1 matches the first element of the directory.

```csharp
var name = UO.GetAbilityName(1);
UO.Print(name);
```

<a name="uo-getabilityname-2-reverse-resolution---script-function"></a>
#### 2. Reverse resolution - script function

**Parameters and execution flow:**

- The name is returned based on ID found by the resolver.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetAbilityID("Armor Ignore");
    if (Truth(id > 0))
    {
        UO.Print(UO.GetAbilityName(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getabilityname-3-invalid-id---script-class"></a>
#### 3. Invalid ID - script class

**Parameters and execution flow:**

- ID 0 returns a string of length 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var name = UO.GetAbilityName(0);
        UO.Print(Convert.ToString(Len(name)));
        return null;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getabilityname-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getabilityname-uogetabilitynameabilityid--uogetabilitynameinteger"></a>
#### `UO.GetAbilityName(abilityId)` — `UO.GetAbilityName(Integer)`

**Parameters:** `abilityId` (Integer)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GetAbilityName`](EN-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetabilityname).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAbilityName`](EN-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetabilityname): `bridge.GetAbilityName(abilityId)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetAbilityName(int abilityId) => bridge.GetAbilityName(abilityId);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getactiveability"></a>
## UO.GetActiveAbility

[Українська](UO-Topic-combat#uogetactiveability) · [Русский](RU-UO-Topic-combat#uogetactiveability) · [English](EN-UO-Topic-combat#uogetactiveability) · [Deutsch](DE-UO-Topic-combat#uogetactiveability) · [Français](FR-UO-Topic-combat#uogetactiveability) · [Italiano](IT-UO-Topic-combat#uogetactiveability) · [Español](ES-UO-Topic-combat#uogetactiveability) · [繁體中文](ZH-TW-UO-Topic-combat#uogetactiveability) · [日本語](JA-UO-Topic-combat#uogetactiveability) · [한국어](KO-UO-Topic-combat#uogetactiveability)

<a name="uo-getactiveability-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetActiveAbility();
```

Reads the name of your character's activated combat ability.

<a name="uo-getactiveability-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getactiveability-return-value"></a>
### Return value

string is the English name of the activated ability, for example Armor Ignore. String "0" if no ability is activated or character is missing. This is not an int 0, nor a ID ability, nor is it a confirmation of a successful hit.

<a name="uo-getactiveability-behavior"></a>
### Behavior

- The PrimaryAbility/SecondaryAbility flags of the current character are read. If both are active, the primary ability is chosen. The activity flag is removed from the number before the name is searched.
- Data is read locally; the getter itself does not activate the ability and does not consume mana. After the attack, the server can remove the activation.

<a name="uo-getactiveability-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getactiveability-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetActiveAbility();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getactiveability-1-show-active-ability---direct-script"></a>
#### 1. Show active ability - direct script

**Parameters and execution flow:**

- There are no arguments; the character of the current client is read.
- If there is no activation, the string 0 is printed.

```csharp
var name = UO.GetActiveAbility();
UO.Print(name);
```

<a name="uo-getactiveability-2-activate-a-primary-ability-only-if-there-is-no-active-one---script-function"></a>
#### 2. Activate a primary ability only if there is no active one - script function

**Parameters and execution flow:**

- The comparison is made with the string 0. UsePrimaryAbility is called separately.
- This is an activation request, not proof of a successful strike. Availability depends on weapons and server rules.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetActiveAbility() == "0"))
    {
        UO.UsePrimaryAbility();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getactiveability-3-convert-name-to-id-abilities---script-class"></a>
#### 3. Convert Name to ID Abilities - Script Class

**Parameters and execution flow:**

- GetAbilityID receives the name returned by the getter.
- ID ability is not a serial weapon or character. First, the absence of an active ability is ruled out.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var name = UO.GetActiveAbility();
        if (Truth(name != "0"))
        {
            var id = UO.GetAbilityID(name);
            UO.Print("Ability ID: " + Convert.ToString(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getactiveability-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getactiveability-uogetactiveability--uogetactiveability"></a>
#### `UO.GetActiveAbility()` — `UO.GetActiveAbility()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetActiveAbility`](EN-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgegetactiveability): `bridge.GetActiveAbility()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getactiveability": return new InjectionValue(bridge.GetActiveAbility());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getweaponabilities"></a>
## UO.GetWeaponAbilities

[Українська](UO-Topic-combat#uogetweaponabilities-1) · [Русский](RU-UO-Topic-combat#uogetweaponabilities-1) · [English](EN-UO-Topic-combat#uogetweaponabilities-1) · [Deutsch](DE-UO-Topic-combat#uogetweaponabilities-1) · [Français](FR-UO-Topic-combat#uogetweaponabilities-1) · [Italiano](IT-UO-Topic-combat#uogetweaponabilities-1) · [Español](ES-UO-Topic-combat#uogetweaponabilities-1) · [繁體中文](ZH-TW-UO-Topic-combat#uogetweaponabilities-1) · [日本語](JA-UO-Topic-combat#uogetweaponabilities-1) · [한국어](KO-UO-Topic-combat#uogetweaponabilities-1)

<a name="uo-getweaponabilities-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetWeaponAbilities();
```

Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in original order.

<a name="uo-getweaponabilities-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getweaponabilities-return-value"></a>
### Return value

Array of positive int ID abilities of the current weapon. The high flag 0x80 is removed; zero values ​​are excluded. Without Player - an empty array.

<a name="uo-getweaponabilities-behavior"></a>
### Behavior

- Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in original order. Returns the available ID, not the fact of the active mode and not the names.
- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

<a name="uo-getweaponabilities-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getweaponabilities-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetWeaponAbilities();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getweaponabilities-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in original order.

```csharp
var abilities = UO.GetWeaponAbilities();
UO.Print(UO.GetArrayLength(abilities));
```

<a name="uo-getweaponabilities-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge reads Player.Abilities, applies ((byte)value & 0x7F), stores positive ID in original order. Returns the available ID, not the fact of the active mode and not the names.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.GetAbilityName(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getweaponabilities-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var before = UO.GetWeaponAbilities();
        UO.Wait(500);
        var after = UO.GetWeaponAbilities();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getweaponabilities-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getweaponabilities-uogetweaponabilities--uogetweaponabilities"></a>
#### `UO.GetWeaponAbilities()` — `UO.GetWeaponAbilities()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GetWeaponAbilities`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuogetweaponabilities).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWeaponAbilities`](EN-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegetweaponabilities): `bridge.GetWeaponAbilities()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWeaponAbilities() => new InjectionValue(

            (bridge.GetWeaponAbilities() ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-iswarmode"></a>
## UO.IsWarMode

[Українська](UO-Topic-combat#uoiswarmode) · [Русский](RU-UO-Topic-combat#uoiswarmode) · [English](EN-UO-Topic-combat#uoiswarmode) · [Deutsch](DE-UO-Topic-combat#uoiswarmode) · [Français](FR-UO-Topic-combat#uoiswarmode) · [Italiano](IT-UO-Topic-combat#uoiswarmode) · [Español](ES-UO-Topic-combat#uoiswarmode) · [繁體中文](ZH-TW-UO-Topic-combat#uoiswarmode) · [日本語](JA-UO-Topic-combat#uoiswarmode) · [한국어](KO-UO-Topic-combat#uoiswarmode)

<a name="uo-iswarmode-c-signatures"></a>
### C# signatures

```csharp
int UO.IsWarMode(object? objID);
```

Checks mobile's fighting stance.

<a name="uo-iswarmode-parameters"></a>
### Parameters

- `objID` — Mandatory serial/ID of a specific object: int, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not a graphic/type. Unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass self.

<a name="uo-iswarmode-return-value"></a>
### Return value

int 1 — the loaded mobile has the attribute InWarMode. int 0 - the attribute is missing, the object is not mobile, unknown or deleted. Doesn't tell you who the character is attacking or turn on combat mode. Reading the foreign mode is limited to the data received from the server.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-iswarmode-behavior"></a>
### Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After UO.Wait or other action, the object and its flags may change.
- Doesn't tell you who the character is attacking or turn on combat mode. Reading the foreign mode is limited to the data received from the server.

<a name="uo-iswarmode-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-iswarmode-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.IsWarMode("self");
UO.Print("IsWarMode: " + Convert.ToString(result));
```

<a name="uo-iswarmode-1-check-your-own-state---direct-script"></a>
#### 1. Check your own state - direct script

**Parameters and execution flow:**

- The self argument explicitly selects its character. state - 1/0 only.
- Doesn't tell you who the character is attacking or turn on combat mode. Reading the foreign mode is limited to the data received from the server.

```csharp
var state = UO.IsWarMode("self");
if (Truth(state))
{
    UO.Print("Combat stance is active");
}
else
{
    UO.Print("Combat stance is inactive");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-iswarmode-2-check-selected-mobile---script-function"></a>
#### 2. Check selected mobile - script function

**Parameters and execution flow:**

- IsNpc excludes subject and unknown object. target stores one serial, not a live link to a changing lasttarget.
- The result refers to the field InWarMode. The data is updated only after the client receives the appropriate state.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsWarMode(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-iswarmode-3-compare-state-before-and-after-pause---script-class"></a>
#### 3. Compare state before and after pause - script class

**Parameters and execution flow:**

- UO.Wait(500) — pause in milliseconds. After it, it is separately checked that mobile still exists.
- Two photographs are compared. Intermediate changes may be missed, and this is not a continuous subscription to server events.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.IsWarMode(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsWarMode(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-iswarmode-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-iswarmode-uoiswarmodeobjid--uoiswarmodeany"></a>
#### `UO.IsWarMode(objID)` — `UO.IsWarMode(Any)`

**Parameters:** `objID` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-11).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWarMode`](EN-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeiswarmode): `bridge.IsWarMode(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](EN-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuowarmode): `WarMode()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "iswarmode": return new InjectionValue(arguments.Length > 0 ? bridge.IsWarMode(Arg(0)) : WarMode());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lastattack"></a>
## UO.LastAttack

[Українська](UO-Topic-combat#uolastattack) · [Русский](RU-UO-Topic-combat#uolastattack) · [English](EN-UO-Topic-combat#uolastattack) · [Deutsch](DE-UO-Topic-combat#uolastattack) · [Français](FR-UO-Topic-combat#uolastattack) · [Italiano](IT-UO-Topic-combat#uolastattack) · [Español](ES-UO-Topic-combat#uolastattack) · [繁體中文](ZH-TW-UO-Topic-combat#uolastattack) · [日本語](JA-UO-Topic-combat#uolastattack) · [한국어](KO-UO-Topic-combat#uolastattack)

<a name="uo-lastattack-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.LastAttack();
```

Reads the serial of the last attack target.

<a name="uo-lastattack-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-lastattack-return-value"></a>
### Return value

int — saved serial; 0 means serial is not installed. It's not a bool or a graphic/type; a nonzero ID may no longer exist in the world.

<a name="uo-lastattack-behavior"></a>
### Behavior

- Field source: bridge.LastAttack. The command does not select, use, or attack the object.
- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

<a name="uo-lastattack-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-lastattack-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.LastAttack();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-lastattack-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads the serial of the last attack target.

```csharp
var id = UO.LastAttack();
UO.Print(Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-lastattack-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Field source: bridge.LastAttack. The command does not select, use, or attack the object.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastAttack();
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print(UO.GetName(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lastattack-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var before = UO.LastAttack();
        UO.Wait(500);
        var after = UO.LastAttack();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lastattack-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-lastattack-uolastattack--uolastattack"></a>
#### `UO.LastAttack()` — `UO.LastAttack()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-12).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastAttack`](EN-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgelastattack): `bridge.LastAttack`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "lastattack":

                case "wartargetid": return new InjectionValue(bridge.LastAttack);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setclassmask"></a>
## UO.SetClassMask

[Українська](UO-Topic-combat#uosetclassmask) · [Русский](RU-UO-Topic-combat#uosetclassmask) · [English](EN-UO-Topic-combat#uosetclassmask) · [Deutsch](DE-UO-Topic-combat#uosetclassmask) · [Français](FR-UO-Topic-combat#uosetclassmask) · [Italiano](IT-UO-Topic-combat#uosetclassmask) · [Español](ES-UO-Topic-combat#uosetclassmask) · [繁體中文](ZH-TW-UO-Topic-combat#uosetclassmask) · [日本語](JA-UO-Topic-combat#uosetclassmask) · [한국어](KO-UO-Topic-combat#uosetclassmask)

<a name="uo-setclassmask-c-signatures"></a>
### C# signatures

```csharp
int UO.SetClassMask(object? name, object? required);
int UO.SetClassMask(object? name, object? required, object? forbidden);
```

Creates or replaces a custom equipment class for classMask into UO.AttackNearest. You choose the name and graphic/type of things; built-in job titles are not required.

<a name="uo-setclassmask-parameters"></a>
### Parameters

- `name` — A non-empty string with your name, for example "DTMH", "my_group", "archer_with_shield". Case is not important, spaces around the edges are removed. | , ; prohibited: these are priority separators. any/all/-1 are reserved for disabling the filter.
- `required` — One type, flat array of alternatives or array of mandatory groups. Each group is a type or a flat array. You need at least one thing from each group; empty required groups are not allowed. Each type is an int/numeric/hex string 1..65534. Nesting deeper than an array of groups is not accepted. This is a graphic of things, not serial and not the body of a character.
- `forbidden` — Optional type or flat array of prohibited types. By default, there are no prohibited items; an empty array is also allowed. If any such item is worn, the rule does not match. The same boundaries 1..65534; -1/any are not accepted here. It is impossible to completely prohibit all alternatives to a mandatory group.

<a name="uo-setclassmask-return-value"></a>
### Return value

int 1 — the rule has been checked and written. An invalid type/name/empty required group/inconsistency causes a script error, which can be caught by try/CATCH; the previous rule remains. Does not return serial or found characters, does not start an attack.

<a name="uo-setclassmask-behavior"></a>
### Behavior

- The name is a custom label, not a server profession. You can call the rule DTMH, my_group or any other word. The engine does not determine skills/class on the server by character name.
- In required, one type or flat array means at least one thing from the list. An array of groups means: you need at least one thing from EACH group. For example, [leather, staves] requires leather AND a staff. This is a set of alternatives, and not a requirement to wear the entire wardrobe listed.
- Any item worn from forbidden excludes the character from this rule, even if the required ones are met. Leather plus a prohibited chain does not pass the leather rule. Other rules continue to be tested.
- Only loaded items worn on layers 1..24 except for the backpack 21 are counted. The contents of the backpack/chest, mount 25, journal 26..28 and bank 29 are not considered clothing. Compares graphic/type; The serial, name and hue things are not used here.
- The list does not match without the appropriate equipment loaded. The absence of a prohibited item in local data does not prove its absence on the server if the server has not yet sent the equipment. The client does not guess hidden data.
- The rules belong to one runtime script, including its functions and Includes; are not transferred to other independent launches and are not saved in the profile. When starting again, define them again, for example by the general setup procedure. A repeated SetClassMask replaces the rule with the same name, only after the new data has been fully verified.
- Arrays are copied during registration. Changing the original array does not change the rule: repeat SetClassMask. Multiple matching rules are resolved by the order of the names in classMask. There are no standard server clothing tables.

<a name="uo-setclassmask-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-setclassmask-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.SetClassMask("simple_sword", 0x0F5E);
UO.Print("SetClassMask: " + Convert.ToString(result));
```

<a name="uo-setclassmask-1-dtmh-your-own-skin-without-chain---direct-script"></a>
#### 1. DTMH: your own skin without chain - direct script

**Parameters and execution flow:**

- DTMH - just your name. The values ​​in myLeather/forbiddenChain are examples: replace/supplement with the real graphic of your server. A flat list means OR, not a full set.

```csharp
var myLeather = Gear(0x13C4, 0x13C7);
var forbiddenChain = Gear(0x13BF, 0x13C0);
UO.SetClassMask("DTMH", myLeather, forbiddenChain);
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "DTMH", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("leather_enemy", enemy);
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setclassmask-2-your-names-your-things-and-the-order-of-attack---a-function-of-the-script"></a>
#### 2. Your names, your things and the order of attack - a function of the script

**Parameters and execution flow:**

- DTMH is selected first; only if there are no suitable DTMH - heavy, then hunter. DTMH on 10 cells has priority over heavy on 2 cells. To reverse the order, change the line classMask. Of the two DTMH, the closest one is selected.
- Gear is a completely reduced user function C#, not a separate command UO. The two arrays in Gear(leather, staves) form two required groups. Adding a type to leather expands the alternatives; does not require wearing two leather items.

```csharp
return  RunScenario();
 object? RunScenario()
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
```

<a name="uo-setclassmask-3-full-set-of-required-types-via-variable-declaration---script-class"></a>
#### 3. Full set of required types via variable declaration - script class

**Parameters and execution flow:**

- declaring the variable required[1] creates two elements with indexes 0 and 1. The two nested groups require torso AND weapon; flat [torsoType,weaponType] would mean torso OR weapon.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        dynamic[] required = new dynamic[checked((int)(1) + 1)];
        dynamic[] torso = new dynamic[checked((int)(0) + 1)];
        dynamic[] weapon = new dynamic[checked((int)(0) + 1)];
        torso[0] = 0x13C4;
        weapon[0] = 0x0DF0;
        required[0] = torso;
        required[1] = weapon;
        UO.SetClassMask("мой_комплект", required);
        var enemy = UO.AttackNearest(5, 6, -1, 4, true, -1, "мой_комплект", true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("outfit_enemy", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-setclassmask-4-change-clothing-in-rule-before-next-attack---direct-script"></a>
#### 4. Change clothing in rule before next attack - direct script

**Parameters and execution flow:**

- Re-registration replaces a copy of the rule. The old name remains the same, so there is no need to rewrite the priority line.

```csharp
dynamic[] allowed = new dynamic[checked((int)(0) + 1)];
allowed[0] = 0x13B2;
UO.SetClassMask("приоритетный", allowed);
allowed[0] = 0x0F50;
UO.SetClassMask("приоритетный", allowed);
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "приоритетный", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("updated_outfit", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setclassmask-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-setclassmask-uosetclassmaskname-required--uosetclassmaskanyany"></a>
#### `UO.SetClassMask(name, required)` — `UO.SetClassMask(Any,Any)`

**Parameters:** `name` (Any), `required` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [SetClassMask]`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoregisterclassmaskapi-setclassmask).
- [`InjectionScript.Runtime.InjectionApiUO.SetClassMask`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuosetclassmask): `SetClassMask(args)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(SetClassMask(args))
```

<a name="uo-setclassmask-uosetclassmaskname-required-forbidden--uosetclassmaskanyanyany"></a>
#### `UO.SetClassMask(name, required, forbidden)` — `UO.SetClassMask(Any,Any,Any)`

**Parameters:** `name` (Any), `required` (Any), `forbidden` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [SetClassMask]`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoregisterclassmaskapi-setclassmask).
- [`InjectionScript.Runtime.InjectionApiUO.SetClassMask`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuosetclassmask): `SetClassMask(args)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(SetClassMask(args))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setwarmode"></a>
## UO.SetWarMode

[Українська](UO-Topic-combat#uosetwarmode) · [Русский](RU-UO-Topic-combat#uosetwarmode) · [English](EN-UO-Topic-combat#uosetwarmode) · [Deutsch](DE-UO-Topic-combat#uosetwarmode) · [Français](FR-UO-Topic-combat#uosetwarmode) · [Italiano](IT-UO-Topic-combat#uosetwarmode) · [Español](ES-UO-Topic-combat#uosetwarmode) · [繁體中文](ZH-TW-UO-Topic-combat#uosetwarmode) · [日本語](JA-UO-Topic-combat#uosetwarmode) · [한국어](KO-UO-Topic-combat#uosetwarmode)

<a name="uo-setwarmode-c-signatures"></a>
### C# signatures

```csharp
void UO.SetWarMode(object? value);
```

Requests the character's combat or peaceful mode.

<a name="uo-setwarmode-parameters"></a>
### Parameters

- `value` - 0 - peaceful mode; any non-zero integer is combat mode.

<a name="uo-setwarmode-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-setwarmode-behavior"></a>
### Behavior

- WarMode passes the mode to GameActions.ToggleWarMode: 0 disables, any non-zero value enables. Without Player there is no action.
- Bridge sends the request on the game thread. Server rules apply; There is no built-in waiting for confirmation.

<a name="uo-setwarmode-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-setwarmode-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.SetWarMode");
UO.SetWarMode(1);
```

<a name="uo-setwarmode-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests the character's combat or peaceful mode.

```csharp
UO.SetWarMode(1);
```

<a name="uo-setwarmode-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- WarMode passes the mode to GameActions.ToggleWarMode: 0 disables, any non-zero value enables. Without Player there is no action.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetWarMode(0);
    return null;
}
```

<a name="uo-setwarmode-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Bridge sends the request on the game thread. Server rules apply; There is no built-in waiting for confirmation.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetWarMode(mode);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setwarmode-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-setwarmode-uosetwarmodevalue--uosetwarmodeany"></a>
#### `UO.SetWarMode(value)` — `UO.SetWarMode(Any)`

**Parameters:** `value` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-16).
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](EN-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuowarmode): `WarMode(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "setwarmode": WarMode(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-specmove"></a>
## UO.Specmove

[Українська](UO-Topic-combat#uospecmove) · [Русский](RU-UO-Topic-combat#uospecmove) · [English](EN-UO-Topic-combat#uospecmove) · [Deutsch](DE-UO-Topic-combat#uospecmove) · [Français](FR-UO-Topic-combat#uospecmove) · [Italiano](IT-UO-Topic-combat#uospecmove) · [Español](ES-UO-Topic-combat#uospecmove) · [繁體中文](ZH-TW-UO-Topic-combat#uospecmove) · [日本語](JA-UO-Topic-combat#uospecmove) · [한국어](KO-UO-Topic-combat#uospecmove)

<a name="uo-specmove-c-signatures"></a>
### C# signatures

```csharp
void UO.Specmove(object? direction);
void UO.Specmove(object? direction, object? running);
```

Sends one step request directly to the bridge.

<a name="uo-specmove-parameters"></a>
### Parameters

- `direction` — int; direction & 7 daët 0..7 N,NE,E,SE,S,SW,W,NW.
- `running` - Optional Numeric flag int: 0/none - walking, non-zero - running.

<a name="uo-specmove-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-specmove-behavior"></a>
### Behavior

- ExecuteLegacyManualAlias calls bridge.Step(direction & 7, running != 0) and discards all result code 0/2/3/4/5/7; void is returned outside. This is one step/turn, not a route. Waiting within Step until 10000 ms is maintained, but the script does not receive an acknowledgment, failure, or timeout code.
- The branch does not fulfill the runtime conditions MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor from UO.Step. Bridge/Player.Walk itself and the server still check the movement.
- QueueStep on the game thread checks the player, connection, direction, queue, tempo and local traffic. Before Player.Walk, each call separately records the Confirm/Deny generations of its sequence and Walker; then returns Result along with this snapshot. Step and pending StepControlled check only this stored pair, not the general fields of the next request; the replacement player/Walker ends the wait with a general refusal. Confirmation of another regular command does not confirm this step. Rotation without movement remains a separate case.

<a name="uo-specmove-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-specmove-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Specmove");
UO.Specmove(0);
```

<a name="uo-specmove-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Sends one step request directly to the bridge.

```csharp
UO.Specmove(0);
```

<a name="uo-specmove-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteLegacyManualAlias calls bridge.Step(direction&7,running!=0), then discards the returned 1/0. This is one step, not a path to a coordinate.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Specmove(2, 1);
    return null;
}
```

<a name="uo-specmove-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The branch does not fulfill the runtime conditions MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor from UO.Step. Bridge/Player.Walk itself and the server still check the movement.

<a name="uo-specmove-standard-driving-speed"></a>
### Standard driving speed

Minimum step interval: walking - walking 400 ms, running 200 ms; riding - walking 200 ms, running 100 ms.

These are standard client limits, not automatically defined settings for your shard. Server speed and flight modes are counted separately. Script timers can slow down movement, but do not reduce these limits.

Steps, Routes, Follow, Mouse/Key Controls, and Map all use the character's shared queue. Replacing the route, turning, or adjusting the position by the server does not cancel the remaining pause after the step request. After the delay, there is no fast burst to compensate for the dropped frames. Waiting for confirmation, obstacles and poor communication can slow down the movement.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var before = UO.GetX();
        UO.Specmove(2, 0);
        UO.Wait(500);
        UO.Print(UO.GetX() - before);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-specmove-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-specmove-uospecmovedirection--uospecmoveany"></a>
#### `UO.Specmove(direction)` — `UO.Specmove(Any)`

**Parameters:** `direction` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](EN-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgestep): `bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "specmove": bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0); break;
```

<a name="uo-specmove-uospecmovedirection-running--uospecmoveanyany"></a>
#### `UO.Specmove(direction, running)` — `UO.Specmove(Any,Any)`

**Parameters:** `direction` (Any), `running` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](EN-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgestep): `bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "specmove": bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-useability"></a>
## UO.UseAbility

[Українська](UO-Topic-combat#uouseability) · [Русский](RU-UO-Topic-combat#uouseability) · [English](EN-UO-Topic-combat#uouseability) · [Deutsch](DE-UO-Topic-combat#uouseability) · [Français](FR-UO-Topic-combat#uouseability) · [Italiano](IT-UO-Topic-combat#uouseability) · [Español](ES-UO-Topic-combat#uouseability) · [繁體中文](ZH-TW-UO-Topic-combat#uouseability) · [日本語](JA-UO-Topic-combat#uouseability) · [한국어](KO-UO-Topic-combat#uouseability)

<a name="uo-useability-c-signatures"></a>
### C# signatures

```csharp
int UO.UseAbility(object? abilityId);
```

Requests the ability available to the current weapon.

<a name="uo-useability-parameters"></a>
### Parameters

- `abilityId` — Ability name or int ID 1..AbilityData.Abilities.Length. Names are normalized: only letters/numbers are stored and compared in upper case. Numeric text means ID.

<a name="uo-useability-return-value"></a>
### Return value

Numeric flag int: 1 - ID matches the current Player's primary/secondary ability and the corresponding GameActions is called; 0 - no Player, unknown ID/name or ability does not belong to the current weapon.

<a name="uo-useability-behavior"></a>
### Behavior

- The string form uses ResolveAbility; numeric immediately bridge.UseAbility. Bridge masks 0x80 from two current abilities and matches ID, then calls UsePrimaryAbility or UseSecondaryAbility.
- This is an acceptance of a local request, not confirmation of a hit, mana expenditure, or activation by the server. Available ID are read GetWeaponAbilities, active name is GetActiveAbility.
- GameActions toggles the ability selection bit 0x80. An ability already selected sends ID 0 and deselects it; otherwise, both selection bits are cleared, the selected ID is sent, then its bit is set locally. Therefore, calling it again may turn off the ability. A local change does not mean a successful hit or server confirmation.

<a name="uo-useability-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-useability-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.UseAbility("Armor Ignore");
UO.Print("UseAbility: " + Convert.ToString(result));
```

<a name="uo-useability-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests the ability available to the current weapon.

```csharp
UO.Print(UO.UseAbility("Armor Ignore"));
```

<a name="uo-useability-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- The string form uses ResolveAbility; numeric immediately bridge.UseAbility. Bridge masks 0x80 from two current abilities and matches ID, then calls UsePrimaryAbility or UseSecondaryAbility.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.UseAbility(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useability-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- This is an acceptance of a local request, not confirmation of a hit, mana expenditure, or activation by the server. Available ID are read GetWeaponAbilities, active name is GetActiveAbility.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var id = UO.GetAbilityID("Armor Ignore");
        if (Truth(id > 0))
        {
            var accepted = UO.UseAbility(id);
            UO.Print(accepted);
            UO.Print(UO.GetActiveAbility());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-useability-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-useability-uouseabilityabilityid--uouseabilityinteger"></a>
#### `UO.UseAbility(abilityId)` — `UO.UseAbility(Integer)`

**Parameters:** `abilityId` (Integer/String)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](EN-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuouseability).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](EN-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeuseability): `bridge.UseAbility(abilityId)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

<a name="uo-useability-uouseabilityabilityid--uouseabilitystring"></a>
#### `UO.UseAbility(abilityId)` — `UO.UseAbility(String)`

**Parameters:** `abilityId` (Integer/String)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](EN-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuouseability).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`](EN-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeresolveability): `bridge.ResolveAbility(abilityName)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](EN-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeuseability): `bridge.UseAbility(abilityId)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(string abilityName)

        {

            int abilityId = bridge.ResolveAbility(abilityName);

            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-useprimaryability"></a>
## UO.UsePrimaryAbility

[Українська](UO-Topic-combat#uouseprimaryability) · [Русский](RU-UO-Topic-combat#uouseprimaryability) · [English](EN-UO-Topic-combat#uouseprimaryability) · [Deutsch](DE-UO-Topic-combat#uouseprimaryability) · [Français](FR-UO-Topic-combat#uouseprimaryability) · [Italiano](IT-UO-Topic-combat#uouseprimaryability) · [Español](ES-UO-Topic-combat#uouseprimaryability) · [繁體中文](ZH-TW-UO-Topic-combat#uouseprimaryability) · [日本語](JA-UO-Topic-combat#uouseprimaryability) · [한국어](KO-UO-Topic-combat#uouseprimaryability)

<a name="uo-useprimaryability-c-signatures"></a>
### C# signatures

```csharp
void UO.UsePrimaryAbility();
```

Summons the weapon's primary ability.

<a name="uo-useprimaryability-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-useprimaryability-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-useprimaryability-behavior"></a>
### Behavior

- UsePrimaryAbility transmits GameActions.UsePrimaryAbility(_world) via Invoke. There is no acceptance sign returned; active ability is checked separately.
- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.
- GameActions toggles the ability selection bit 0x80. An ability already selected sends ID 0 and deselects it; otherwise, both selection bits are cleared, the selected ID is sent, then its bit is set locally. Therefore, calling it again may turn off the ability. A local change does not mean a successful hit or server confirmation.

<a name="uo-useprimaryability-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-useprimaryability-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.UsePrimaryAbility");
UO.UsePrimaryAbility();
```

<a name="uo-useprimaryability-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Summons the weapon's primary ability.

```csharp
UO.UsePrimaryAbility();
```

<a name="uo-useprimaryability-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- UsePrimaryAbility transmits GameActions.UsePrimaryAbility(_world) via Invoke. There is no acceptance sign returned; active ability is checked separately.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.GetWeaponAbilities());
    UO.UsePrimaryAbility();
    return null;
}
```

<a name="uo-useprimaryability-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.UsePrimaryAbility();
        UO.Print(UO.GetActiveAbility());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-useprimaryability-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-useprimaryability-uouseprimaryability--uouseprimaryability"></a>
#### `UO.UsePrimaryAbility()` — `UO.UsePrimaryAbility()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-17).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UsePrimaryAbility`](EN-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeuseprimaryability): `bridge.UsePrimaryAbility()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "useprimaryability": bridge.UsePrimaryAbility(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-usesecondaryability"></a>
## UO.UseSecondaryAbility

[Українська](UO-Topic-combat#uousesecondaryability) · [Русский](RU-UO-Topic-combat#uousesecondaryability) · [English](EN-UO-Topic-combat#uousesecondaryability) · [Deutsch](DE-UO-Topic-combat#uousesecondaryability) · [Français](FR-UO-Topic-combat#uousesecondaryability) · [Italiano](IT-UO-Topic-combat#uousesecondaryability) · [Español](ES-UO-Topic-combat#uousesecondaryability) · [繁體中文](ZH-TW-UO-Topic-combat#uousesecondaryability) · [日本語](JA-UO-Topic-combat#uousesecondaryability) · [한국어](KO-UO-Topic-combat#uousesecondaryability)

<a name="uo-usesecondaryability-c-signatures"></a>
### C# signatures

```csharp
void UO.UseSecondaryAbility();
```

Summons an additional weapon ability.

<a name="uo-usesecondaryability-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-usesecondaryability-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-usesecondaryability-behavior"></a>
### Behavior

- UseSecondaryAbility transmits GameActions.UseSecondaryAbility(_world) via Invoke. There is no acceptance sign returned; active ability is checked separately.
- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.
- GameActions toggles the ability selection bit 0x80. An ability already selected sends ID 0 and deselects it; otherwise, both selection bits are cleared, the selected ID is sent, then its bit is set locally. Therefore, calling it again may turn off the ability. A local change does not mean a successful hit or server confirmation.

<a name="uo-usesecondaryability-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-usesecondaryability-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.UseSecondaryAbility");
UO.UseSecondaryAbility();
```

<a name="uo-usesecondaryability-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Summons an additional weapon ability.

```csharp
UO.UseSecondaryAbility();
```

<a name="uo-usesecondaryability-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- UseSecondaryAbility transmits GameActions.UseSecondaryAbility(_world) via Invoke. There is no acceptance sign returned; active ability is checked separately.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.GetWeaponAbilities());
    UO.UseSecondaryAbility();
    return null;
}
```

<a name="uo-usesecondaryability-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.UseSecondaryAbility();
        UO.Print(UO.GetActiveAbility());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-usesecondaryability-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-usesecondaryability-uousesecondaryability--uousesecondaryability"></a>
#### `UO.UseSecondaryAbility()` — `UO.UseSecondaryAbility()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-19).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSecondaryAbility`](EN-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeusesecondaryability): `bridge.UseSecondaryAbility()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "usesecondaryability": bridge.UseSecondaryAbility(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-warmode"></a>
## UO.WarMode

[Українська](UO-Topic-combat#uowarmode) · [Русский](RU-UO-Topic-combat#uowarmode) · [English](EN-UO-Topic-combat#uowarmode) · [Deutsch](DE-UO-Topic-combat#uowarmode) · [Français](FR-UO-Topic-combat#uowarmode) · [Italiano](IT-UO-Topic-combat#uowarmode) · [Español](ES-UO-Topic-combat#uowarmode) · [繁體中文](ZH-TW-UO-Topic-combat#uowarmode) · [日本語](JA-UO-Topic-combat#uowarmode) · [한국어](KO-UO-Topic-combat#uowarmode)

<a name="uo-warmode-c-signatures"></a>
### C# signatures

```csharp
int UO.WarMode();
void UO.WarMode(object? mode);
```

Reads or queries the character's combat mode.

<a name="uo-warmode-parameters"></a>
### Parameters

- `mode` — Optional int: 0 disables, any non-zero value enables. The form without arguments only reads.

<a name="uo-warmode-return-value"></a>
### Return value

No arguments Numeric flag int: 1 - current Player in combat mode, 0 - peaceful mode/no Player. With mode - null, there is no result.

<a name="uo-warmode-behavior"></a>
### Behavior

- WarMode() reads Player.InWarMode locally. WarMode(mode) calls GameActions.ToggleWarMode with the selected mode; without Player the request is not executed.
- Do not assign the result of a form with an argument to a variable. Immediate re-reading is not an online confirmation.

<a name="uo-warmode-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-warmode-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.WarMode();
UO.Print("WarMode: " + Convert.ToString(result));
```

<a name="uo-warmode-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads or queries the character's combat mode.

```csharp
var active = UO.WarMode();
UO.Print(active);
```

<a name="uo-warmode-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- WarMode() reads Player.InWarMode locally. WarMode(mode) calls GameActions.ToggleWarMode with the selected mode; without Player the request is not executed.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WarMode(1);
    UO.Wait(250);
    UO.Print(UO.WarMode());
    return null;
}
```

<a name="uo-warmode-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Do not assign the result of a form with an argument to a variable. Immediate re-reading is not an online confirmation.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var before = UO.WarMode();
        UO.WarMode(0);
        UO.Print(before);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-warmode-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-warmode-uowarmode--uowarmode"></a>
#### `UO.WarMode()` — `UO.WarMode()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](EN-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuowarmode).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarMode`](EN-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgewarmode): `bridge.WarMode()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int WarMode() => bridge.WarMode();
```

<a name="uo-warmode-uowarmodemode--uowarmodeinteger"></a>
#### `UO.WarMode(mode)` — `UO.WarMode(Integer)`

**Parameters:** `mode` (Integer)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](EN-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuowarmode).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarMode`](EN-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgewarmode): `bridge.WarMode(mode)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WarMode(int mode) => bridge.WarMode(mode);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-wartargetid"></a>
## UO.WarTargetID

[Українська](UO-Topic-combat#uowartargetid) · [Русский](RU-UO-Topic-combat#uowartargetid) · [English](EN-UO-Topic-combat#uowartargetid) · [Deutsch](DE-UO-Topic-combat#uowartargetid) · [Français](FR-UO-Topic-combat#uowartargetid) · [Italiano](IT-UO-Topic-combat#uowartargetid) · [Español](ES-UO-Topic-combat#uowartargetid) · [繁體中文](ZH-TW-UO-Topic-combat#uowartargetid) · [日本語](JA-UO-Topic-combat#uowartargetid) · [한국어](KO-UO-Topic-combat#uowartargetid)

<a name="uo-wartargetid-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.WarTargetID();
```

Reads the serial of the last attack target.

<a name="uo-wartargetid-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-wartargetid-return-value"></a>
### Return value

int — saved serial; 0 means serial is not installed. It's not a bool or a graphic/type; a nonzero ID may no longer exist in the world.

<a name="uo-wartargetid-behavior"></a>
### Behavior

- Field source: bridge.LastAttack. The command does not select, use, or attack the object.
- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

<a name="uo-wartargetid-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-wartargetid-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.WarTargetID();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-wartargetid-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads the serial of the last attack target.

```csharp
var id = UO.WarTargetID();
UO.Print(Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-wartargetid-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Field source: bridge.LastAttack. The command does not select, use, or attack the object.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.WarTargetID();
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print(UO.GetName(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-wartargetid-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var before = UO.WarTargetID();
        UO.Wait(500);
        var after = UO.WarTargetID();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-wartargetid-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-wartargetid-uowartargetid--uowartargetid"></a>
#### `UO.WarTargetID()` — `UO.WarTargetID()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-23).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastAttack`](EN-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgelastattack): `bridge.LastAttack`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "lastattack":

                case "wartargetid": return new InjectionValue(bridge.LastAttack);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
