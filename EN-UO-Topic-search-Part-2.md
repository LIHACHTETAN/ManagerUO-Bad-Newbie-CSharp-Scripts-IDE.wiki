[Українська](UO-Topic-search-Part-2) · [Русский](RU-UO-Topic-search-Part-2) · [English](EN-UO-Topic-search-Part-2) · [Deutsch](DE-UO-Topic-search-Part-2) · [Français](FR-UO-Topic-search-Part-2) · [Italiano](IT-UO-Topic-search-Part-2) · [Español](ES-UO-Topic-search-Part-2) · [繁體中文](ZH-TW-UO-Topic-search-Part-2) · [日本語](JA-UO-Topic-search-Part-2) · [한국어](KO-UO-Topic-search-Part-2)

# Search — 2

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## Reference parts

[1](EN-UO-Topic-search) · [2](EN-UO-Topic-search-Part-2)

## Complete command reference

---

<a name="uo-findman"></a>
## UO.FindMan

[Українська](UO-Topic-search-Part-2#uofindman) · [Русский](RU-UO-Topic-search-Part-2#uofindman) · [English](EN-UO-Topic-search-Part-2#uofindman) · [Deutsch](DE-UO-Topic-search-Part-2#uofindman) · [Français](FR-UO-Topic-search-Part-2#uofindman) · [Italiano](IT-UO-Topic-search-Part-2#uofindman) · [Español](ES-UO-Topic-search-Part-2#uofindman) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uofindman) · [日本語](JA-UO-Topic-search-Part-2#uofindman) · [한국어](KO-UO-Topic-search-Part-2#uofindman)

<a name="uo-findman-c-signatures"></a>
### C# signatures

```csharp
void UO.FindMan();
dynamic UO.FindMan(object? notoriety);
dynamic UO.FindMan(object? notoriety, object? distance);
dynamic UO.FindMan(object? notoriety, object? distance, object? nearest);
dynamic UO.FindMan(object? notoriety, object? distance, object? nearest, object? maxZ);
dynamic UO.FindMan(object? notoriety, object? distance, object? nearest, object? maxZ, object? body);
dynamic UO.FindMan(object? notoriety, object? distance, object? nearest, object? maxZ, object? body, object? color);
dynamic UO.FindMan(object? notoriety, object? distance, object? nearest, object? maxZ, object? body, object? color, object? includeSelf);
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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-findman-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-findman-uofindman--uofindman"></a>
#### `UO.FindMan()` — `UO.FindMan()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](EN-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetmobiles): `bridge.GetMobiles()`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](EN-Runtime-Helpers-7#injectionscriptruntimestateruntimedictionaryset): `state.Objects.Set(arguments.Length > 0 ? Text(0) : "findman", mobile)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "findman":

                {

                    int mobile = bridge.GetMobiles().FirstOrDefault();

                    if (mobile != 0) state.Objects.Set(arguments.Length > 0 ? Text(0) : "findman", mobile);

                    break;

                }
```

<a name="uo-findman-uofindmannotoriety--uofindmanany"></a>
#### `UO.FindMan(notoriety)` — `UO.FindMan(Any)`

**Parameters:** `notoriety` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-findman).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](EN-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuocompactfindman): `CompactFindMan(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="uo-findman-uofindmannotoriety-distance--uofindmananyany"></a>
#### `UO.FindMan(notoriety, distance)` — `UO.FindMan(Any,Any)`

**Parameters:** `notoriety` (Any), `distance` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-findman).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](EN-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuocompactfindman): `CompactFindMan(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="uo-findman-uofindmannotoriety-distance-nearest--uofindmananyanyany"></a>
#### `UO.FindMan(notoriety, distance, nearest)` — `UO.FindMan(Any,Any,Any)`

**Parameters:** `notoriety` (Any), `distance` (Any), `nearest` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-findman).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](EN-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuocompactfindman): `CompactFindMan(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="uo-findman-uofindmannotoriety-distance-nearest-maxz--uofindmananyanyanyany"></a>
#### `UO.FindMan(notoriety, distance, nearest, maxZ)` — `UO.FindMan(Any,Any,Any,Any)`

**Parameters:** `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-findman).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](EN-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuocompactfindman): `CompactFindMan(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="uo-findman-uofindmannotoriety-distance-nearest-maxz-body--uofindmananyanyanyanyany"></a>
#### `UO.FindMan(notoriety, distance, nearest, maxZ, body)` — `UO.FindMan(Any,Any,Any,Any,Any)`

**Parameters:** `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any), `body` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-findman).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](EN-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuocompactfindman): `CompactFindMan(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="uo-findman-uofindmannotoriety-distance-nearest-maxz-body-color--uofindmananyanyanyanyanyany"></a>
#### `UO.FindMan(notoriety, distance, nearest, maxZ, body, color)` — `UO.FindMan(Any,Any,Any,Any,Any,Any)`

**Parameters:** `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any), `body` (Any), `color` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-findman).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](EN-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuocompactfindman): `CompactFindMan(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="uo-findman-uofindmannotoriety-distance-nearest-maxz-body-color-includeself--uofindmananyanyanyanyanyanyany"></a>
#### `UO.FindMan(notoriety, distance, nearest, maxZ, body, color, includeSelf)` — `UO.FindMan(Any,Any,Any,Any,Any,Any,Any)`

**Parameters:** `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any), `body` (Any), `color` (Any), `includeSelf` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-findman).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](EN-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuocompactfindman): `CompactFindMan(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-findmobile"></a>
## UO.FindMobile

[Українська](UO-Topic-search-Part-2#uofindmobile) · [Русский](RU-UO-Topic-search-Part-2#uofindmobile) · [English](EN-UO-Topic-search-Part-2#uofindmobile) · [Deutsch](DE-UO-Topic-search-Part-2#uofindmobile) · [Français](FR-UO-Topic-search-Part-2#uofindmobile) · [Italiano](IT-UO-Topic-search-Part-2#uofindmobile) · [Español](ES-UO-Topic-search-Part-2#uofindmobile) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uofindmobile) · [日本語](JA-UO-Topic-search-Part-2#uofindmobile) · [한국어](KO-UO-Topic-search-Part-2#uofindmobile)

<a name="uo-findmobile-c-signatures"></a>
### C# signatures

```csharp
int UO.FindMobile();
int UO.FindMobile(object? stateFilter);
int UO.FindMobile(object? stateFilter, object? rangeFilter);
int UO.FindMobile(object? stateFilter, object? rangeFilter, object? verticalFilter);
int UO.FindMobile(object? stateFilter, object? rangeFilter, object? verticalFilter, object? directionOrKind);
int UO.FindMobile(object? stateFilter, object? rangeFilter, object? verticalFilter, object? directionFilter, object? kindFilter);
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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-findmobile-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-findmobile-uofindmobile--uofindmobile"></a>
#### `UO.FindMobile()` — `UO.FindMobile()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](EN-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuofindmobile).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuofindmobile): `FindMobile(new InjectionValue("all"), new InjectionValue("all"), new InjectionValue("all"), new InjectionValue("all"))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int FindMobile() => FindMobile(new InjectionValue("all"), new InjectionValue("all"),

            new InjectionValue("all"), new InjectionValue("all"));
```

<a name="uo-findmobile-uofindmobilestatefilter--uofindmobileany"></a>
#### `UO.FindMobile(stateFilter)` — `UO.FindMobile(Any)`

**Parameters:** `stateFilter` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](EN-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuofindmobile).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuofindmobile): `FindMobile(stateFilter, new InjectionValue("all"), new InjectionValue("all"), new InjectionValue("all"))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter) => FindMobile(stateFilter, new InjectionValue("all"),

            new InjectionValue("all"), new InjectionValue("all"));
```

<a name="uo-findmobile-uofindmobilestatefilter-rangefilter--uofindmobileanyany"></a>
#### `UO.FindMobile(stateFilter, rangeFilter)` — `UO.FindMobile(Any,Any)`

**Parameters:** `stateFilter` (Any), `rangeFilter` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](EN-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuofindmobile).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuofindmobile): `FindMobile(stateFilter, rangeFilter, new InjectionValue("all"), new InjectionValue("all"))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter) => FindMobile(stateFilter,

            rangeFilter, new InjectionValue("all"), new InjectionValue("all"));
```

<a name="uo-findmobile-uofindmobilestatefilter-rangefilter-verticalfilter--uofindmobileanyanyany"></a>
#### `UO.FindMobile(stateFilter, rangeFilter, verticalFilter)` — `UO.FindMobile(Any,Any,Any)`

**Parameters:** `stateFilter` (Any), `rangeFilter` (Any), `verticalFilter` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuofindmobile).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuofindmobile): `FindMobile(stateFilter, rangeFilter, verticalFilter, new InjectionValue("all"))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter) =>

            FindMobile(stateFilter, rangeFilter, verticalFilter, new InjectionValue("all"));
```

<a name="uo-findmobile-uofindmobilestatefilter-rangefilter-verticalfilter-directionorkind--uofindmobileanyanyanyany"></a>
#### `UO.FindMobile(stateFilter, rangeFilter, verticalFilter, directionOrKind)` — `UO.FindMobile(Any,Any,Any,Any)`

**Parameters:** `stateFilter` (Any), `rangeFilter` (Any), `verticalFilter` (Any), `directionOrKind` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindMobile]`](EN-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoregister-findmobile).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuofindmobile): `FindMobile(values[0], values[1], values[2], values[3])`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(

                    FindMobile(values[0], values[1], values[2], values[3]))
```

<a name="uo-findmobile-uofindmobilestatefilter-rangefilter-verticalfilter-directionfilter-kindfilter--uofindmobileanyanyanyanyany"></a>
#### `UO.FindMobile(stateFilter, rangeFilter, verticalFilter, directionFilter, kindFilter)` — `UO.FindMobile(Any,Any,Any,Any,Any)`

**Parameters:** `stateFilter` (Any), `rangeFilter` (Any), `verticalFilter` (Any), `directionFilter` (Any), `kindFilter` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindMobile]`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoregister-findmobile).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](EN-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuofindmobile): `FindMobile(values[0], values[1], values[2], values[3], values[4])`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(

                    FindMobile(values[0], values[1], values[2], values[3], values[4]))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-findnotoriety"></a>
## UO.FindNotoriety

[Українська](UO-Topic-search-Part-2#uofindnotoriety) · [Русский](RU-UO-Topic-search-Part-2#uofindnotoriety) · [English](EN-UO-Topic-search-Part-2#uofindnotoriety) · [Deutsch](DE-UO-Topic-search-Part-2#uofindnotoriety) · [Français](FR-UO-Topic-search-Part-2#uofindnotoriety) · [Italiano](IT-UO-Topic-search-Part-2#uofindnotoriety) · [Español](ES-UO-Topic-search-Part-2#uofindnotoriety) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uofindnotoriety) · [日本語](JA-UO-Topic-search-Part-2#uofindnotoriety) · [한국어](KO-UO-Topic-search-Part-2#uofindnotoriety)

<a name="uo-findnotoriety-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.FindNotoriety(object? @type, object? notoriety);
dynamic UO.FindNotoriety(object? @type, object? notoriety, object? distance);
dynamic UO.FindNotoriety(object? @type, object? notoriety, object? distance, object? nearest);
dynamic UO.FindNotoriety(object? @type, object? notoriety, object? distance, object? nearest, object? maxZ);
dynamic UO.FindNotoriety(object? @type, object? notoriety, object? distance, object? nearest, object? maxZ, object? color);
dynamic UO.FindNotoriety(object? @type, object? notoriety, object? distance, object? nearest, object? maxZ, object? color, object? container);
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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-findnotoriety-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-findnotoriety-uofindnotorietytype-notoriety--uofindnotorietyanyany"></a>
#### `UO.FindNotoriety(type, notoriety)` — `UO.FindNotoriety(Any,Any)`

**Parameters:** `type` (Any), `notoriety` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-findnotoriety).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuocompactfindnotoriety): `CompactFindNotoriety(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a name="uo-findnotoriety-uofindnotorietytype-notoriety-distance--uofindnotorietyanyanyany"></a>
#### `UO.FindNotoriety(type, notoriety, distance)` — `UO.FindNotoriety(Any,Any,Any)`

**Parameters:** `type` (Any), `notoriety` (Any), `distance` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-findnotoriety).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuocompactfindnotoriety): `CompactFindNotoriety(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a name="uo-findnotoriety-uofindnotorietytype-notoriety-distance-nearest--uofindnotorietyanyanyanyany"></a>
#### `UO.FindNotoriety(type, notoriety, distance, nearest)` — `UO.FindNotoriety(Any,Any,Any,Any)`

**Parameters:** `type` (Any), `notoriety` (Any), `distance` (Any), `nearest` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-findnotoriety).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuocompactfindnotoriety): `CompactFindNotoriety(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a name="uo-findnotoriety-uofindnotorietytype-notoriety-distance-nearest-maxz--uofindnotorietyanyanyanyanyany"></a>
#### `UO.FindNotoriety(type, notoriety, distance, nearest, maxZ)` — `UO.FindNotoriety(Any,Any,Any,Any,Any)`

**Parameters:** `type` (Any), `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-findnotoriety).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuocompactfindnotoriety): `CompactFindNotoriety(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a name="uo-findnotoriety-uofindnotorietytype-notoriety-distance-nearest-maxz-color--uofindnotorietyanyanyanyanyanyany"></a>
#### `UO.FindNotoriety(type, notoriety, distance, nearest, maxZ, color)` — `UO.FindNotoriety(Any,Any,Any,Any,Any,Any)`

**Parameters:** `type` (Any), `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any), `color` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-findnotoriety).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuocompactfindnotoriety): `CompactFindNotoriety(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a name="uo-findnotoriety-uofindnotorietytype-notoriety-distance-nearest-maxz-color-container--uofindnotorietyanyanyanyanyanyanyany"></a>
#### `UO.FindNotoriety(type, notoriety, distance, nearest, maxZ, color, container)` — `UO.FindNotoriety(Any,Any,Any,Any,Any,Any,Any)`

**Parameters:** `type` (Any), `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any), `color` (Any), `container` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-findnotoriety).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuocompactfindnotoriety): `CompactFindNotoriety(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-findquantity"></a>
## UO.FindQuantity

[Українська](UO-Topic-search-Part-2#uofindquantity) · [Русский](RU-UO-Topic-search-Part-2#uofindquantity) · [English](EN-UO-Topic-search-Part-2#uofindquantity) · [Deutsch](DE-UO-Topic-search-Part-2#uofindquantity) · [Français](FR-UO-Topic-search-Part-2#uofindquantity) · [Italiano](IT-UO-Topic-search-Part-2#uofindquantity) · [Español](ES-UO-Topic-search-Part-2#uofindquantity) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uofindquantity) · [日本語](JA-UO-Topic-search-Part-2#uofindquantity) · [한국어](KO-UO-Topic-search-Part-2#uofindquantity)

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
return  RunScenario();
 object? RunScenario()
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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindQuantity()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-findquantity-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-findquantity-uofindquantity--uofindquantity"></a>
#### `UO.FindQuantity()` — `UO.FindQuantity()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindQuantity`](EN-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgefindquantity): `bridge.FindQuantity()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "findquantity": return new InjectionValue(bridge.FindQuantity());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-findtype"></a>
## UO.FindType

[Українська](UO-Topic-search-Part-2#uofindtype) · [Русский](RU-UO-Topic-search-Part-2#uofindtype) · [English](EN-UO-Topic-search-Part-2#uofindtype) · [Deutsch](DE-UO-Topic-search-Part-2#uofindtype) · [Français](FR-UO-Topic-search-Part-2#uofindtype) · [Italiano](IT-UO-Topic-search-Part-2#uofindtype) · [Español](ES-UO-Topic-search-Part-2#uofindtype) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uofindtype) · [日本語](JA-UO-Topic-search-Part-2#uofindtype) · [한국어](KO-UO-Topic-search-Part-2#uofindtype)

<a name="uo-findtype-c-signatures"></a>
### C# signatures

```csharp
string UO.FindType(object? @type);
string UO.FindType(object? @type, object? color);
string UO.FindType(object? @type, object? color, object? container);
string UO.FindType(object? @type, object? color, object? container, object? range);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? recursive);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored, object? includeSelf);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored, object? includeSelf, object? aliveOnly);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored, object? includeSelf, object? aliveOnly, object? visibleOnly);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored, object? includeSelf, object? aliveOnly, object? visibleOnly, object? nameMask);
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
return  RunScenario();
 object? RunScenario()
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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-findtype-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-findtype-uofindtypetype--uofindtypeany"></a>
#### `UO.FindType(type)` — `UO.FindType(Any)`

**Parameters:** `type` (Any)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuofindtype).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](EN-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuofindtype-1): `FindType(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(type)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type)

            => FindType(ResolveType(type));
```

<a name="uo-findtype-uofindtypetype-color--uofindtypeanyany"></a>
#### `UO.FindType(type, color)` — `UO.FindType(Any,Any)`

**Parameters:** `type` (Any), `color` (Any)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](EN-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuofindtype).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](EN-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuofindtype): `FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](EN-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoconvertcontainer): `ConvertContainer(color)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(color)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type, InjectionValue color)

        {

            if (color.Kind == InjectionValueKind.String

                && (color.String.Equals("ground", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("backpack", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("my", StringComparison.OrdinalIgnoreCase)))

            {

                return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));

            }



            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);

        }
```

<a name="uo-findtype-uofindtypetype-color-container--uofindtypeanyanyany"></a>
#### `UO.FindType(type, color, container)` — `UO.FindType(Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `container` (Any)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](EN-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuofindtype).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](EN-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuofindtype): `FindType(type, color, container, new InjectionValue(-1))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)

            => FindType(type, color, container, new InjectionValue(-1));
```

<a name="uo-findtype-uofindtypetype-color-container-range--uofindtypeanyanyanyany"></a>
#### `UO.FindType(type, color, container, range)` — `UO.FindType(Any,Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `container` (Any), `range` (Any)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](EN-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuofindtype).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](EN-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuofindtype): `FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](EN-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoconvertcontainer): `ConvertContainer(container)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)

        {

            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))

                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);

            else

                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);

        }
```

<a name="uo-findtype-uofindtypetype-color-container-distance-recursive--uofindtypeanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, recursive)` — `UO.FindType(Any,Any,Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `recursive` (Any)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](EN-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoregister-findtype).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](EN-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuofindtype): `FindType(values[0], values[1], values[2], values[3], values[4])`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values =>

                new InjectionValue(FindType(values[0], values[1], values[2], values[3], values[4]))
```

<a name="uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest--uofindtypeanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest)` — `UO.FindType(Any,Any,Any,Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](EN-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuoregister-findtype).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindType`](EN-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuocompactfindtype): `CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values =>

                CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])
```

<a name="uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz--uofindtypeanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](EN-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoregister-findtype).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuocompactfindtypeextended): `CompactFindTypeExtended(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly--uofindtypeanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](EN-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoregister-findtype).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuocompactfindtypeextended): `CompactFindTypeExtended(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly--uofindtypeanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](EN-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoregister-findtype).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuocompactfindtypeextended): `CompactFindTypeExtended(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored--uofindtypeanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](EN-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoregister-findtype).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuocompactfindtypeextended): `CompactFindTypeExtended(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored-includeself--uofindtypeanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any), `includeSelf` (Any)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](EN-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoregister-findtype).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuocompactfindtypeextended): `CompactFindTypeExtended(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored-includeself-aliveonly--uofindtypeanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any), `includeSelf` (Any), `aliveOnly` (Any)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](EN-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoregister-findtype).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuocompactfindtypeextended): `CompactFindTypeExtended(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored-includeself-aliveonly-visibleonly--uofindtypeanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any), `includeSelf` (Any), `aliveOnly` (Any), `visibleOnly` (Any)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](EN-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoregister-findtype).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuocompactfindtypeextended): `CompactFindTypeExtended(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored-includeself-aliveonly-visibleonly-namemask--uofindtypeanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, nameMask)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any), `includeSelf` (Any), `aliveOnly` (Any), `visibleOnly` (Any), `nameMask` (Any)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](EN-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoregister-findtype).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuocompactfindtypeextended): `CompactFindTypeExtended(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-findtypeex"></a>
## UO.FindTypeEx

[Українська](UO-Topic-search-Part-2#uofindtypeex) · [Русский](RU-UO-Topic-search-Part-2#uofindtypeex) · [English](EN-UO-Topic-search-Part-2#uofindtypeex) · [Deutsch](DE-UO-Topic-search-Part-2#uofindtypeex) · [Français](FR-UO-Topic-search-Part-2#uofindtypeex) · [Italiano](IT-UO-Topic-search-Part-2#uofindtypeex) · [Español](ES-UO-Topic-search-Part-2#uofindtypeex) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uofindtypeex) · [日本語](JA-UO-Topic-search-Part-2#uofindtypeex) · [한국어](KO-UO-Topic-search-Part-2#uofindtypeex)

<a name="uo-findtypeex-c-signatures"></a>
### C# signatures

```csharp
int UO.FindTypeEx(object? objType, object? color, object? container, object? inSub);
```

Searches for one graphic and color in a container or on the ground and returns one found ID.

<a name="uo-findtypeex-parameters"></a>
### Parameters

- `objType` - Graphic/body, not serial item. 0..65534 - specific graphics; -1 or 0xFFFF - any. Other negative int in this client also remove the filter.
- `color` — Hue, not the number of items. 0 - unpainted object; -1 or 0xFFFF - any hue. Other negative int also remove the color filter.
- `container` - Ground: UO.Ground(), 0, -1, 0xFFFFFFFF or string ground. Backpack: string backpack or its serial. Decimal/hex serial and name AddObject are accepted. my selects his character's entire inventory, including equipment and attached bags. An unknown name causes a script error. Check the resulting serial: the explicit 0 selects the ground. The names ground/backpack are clearer than the numeric designations, which differ between command families.
- `inSub` - Mandatory true/false (1/0). false - direct contents of a specific container; true – also loaded nested bags. For the earth, recursion does not change anything. my already selects all the character's inventory.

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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-findtypeex-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-findtypeex-uofindtypeexobjtype-color-container-insub--uofindtypeexanyanyanyany"></a>
#### `UO.FindTypeEx(objType, color, container, inSub)` — `UO.FindTypeEx(Any,Any,Any,Any)`

**Parameters:** `objType` (Any), `color` (Any), `container` (Any), `inSub` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](EN-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgefindtype): `bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, Arg(3) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StealthContainer`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitystealthcontainer): `StealthContainer(2)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "findtypeex": return new InjectionValue(bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, Arg(3) != 0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-findtypesarrayex"></a>
## UO.FindTypesArrayEx

[Українська](UO-Topic-search-Part-2#uofindtypesarrayex) · [Русский](RU-UO-Topic-search-Part-2#uofindtypesarrayex) · [English](EN-UO-Topic-search-Part-2#uofindtypesarrayex) · [Deutsch](DE-UO-Topic-search-Part-2#uofindtypesarrayex) · [Français](FR-UO-Topic-search-Part-2#uofindtypesarrayex) · [Italiano](IT-UO-Topic-search-Part-2#uofindtypesarrayex) · [Español](ES-UO-Topic-search-Part-2#uofindtypesarrayex) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uofindtypesarrayex) · [日本語](JA-UO-Topic-search-Part-2#uofindtypesarrayex) · [한국어](KO-UO-Topic-search-Part-2#uofindtypesarrayex)

<a name="uo-findtypesarrayex-c-signatures"></a>
### C# signatures

```csharp
int UO.FindTypesArrayEx(object? objTypes, object? colors, object? containers, object? inSub);
```

In one traversal it searches for different graphics, colors and containers and returns the one found ID. The full list is read via GetFoundItems.

<a name="uo-findtypesarrayex-parameters"></a>
### Parameters

- `objTypes` - Graphic/body, not serial item. 0..65534 - specific graphics; -1 or 0xFFFF - any. Other negative int in this client also remove the filter.
- `colors` — Hue, not the number of items. 0 - unpainted object; -1 or 0xFFFF - any hue. Other negative int also remove the color filter.
- `containers` - Ground: UO.Ground(), 0, -1, 0xFFFFFFFF or string ground. Backpack: string backpack or its serial. Decimal/hex serial and name AddObject are accepted. my selects his character's entire inventory, including equipment and attached bags. An unknown name causes a script error. Check the resulting serial: the explicit 0 selects the ground. The names ground/backpack are clearer than the numeric designations, which differ between command families.
- `inSub` - Mandatory true/false (1/0). false - direct contents of a specific container; true – also loaded nested bags. For the earth, recursion does not change anything. my already selects all the character's inventory.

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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-findtypesarrayex-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-findtypesarrayex-uofindtypesarrayexobjtypes-colors-containers-insub--uofindtypesarrayexanyanyanyany"></a>
#### `UO.FindTypesArrayEx(objTypes, colors, containers, inSub)` — `UO.FindTypesArrayEx(Any,Any,Any,Any)`

**Parameters:** `objTypes` (Any), `colors` (Any), `containers` (Any), `inSub` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTypes`](EN-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgefindtypes): `bridge.FindTypes(arguments[0].Kind == InjectionValueKind.Array ? arguments[0].Array.Select(ResolveType).ToArray() : new[] { ResolveType(arguments[0]) }, ArrayArg(1), searchContainers.Select(ConvertClientSearchContainer).ToArray(), Arg(3) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](EN-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarrayarg): `ArrayArg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(3)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "findtypesarrayex":

                    InjectionValue[] searchContainers = arguments[2].Kind == InjectionValueKind.Array

                        ? arguments[2].Array : new[] { arguments[2] };

                    return new InjectionValue(bridge.FindTypes(arguments[0].Kind == InjectionValueKind.Array

                        ? arguments[0].Array.Select(ResolveType).ToArray() : new[] { ResolveType(arguments[0]) }, ArrayArg(1),

                        searchContainers.Select(ConvertClientSearchContainer).ToArray(), Arg(3) != 0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-findvertical"></a>
## UO.FindVertical

[Українська](UO-Topic-search-Part-2#uofindvertical) · [Русский](RU-UO-Topic-search-Part-2#uofindvertical) · [English](EN-UO-Topic-search-Part-2#uofindvertical) · [Deutsch](DE-UO-Topic-search-Part-2#uofindvertical) · [Français](FR-UO-Topic-search-Part-2#uofindvertical) · [Italiano](IT-UO-Topic-search-Part-2#uofindvertical) · [Español](ES-UO-Topic-search-Part-2#uofindvertical) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uofindvertical) · [日本語](JA-UO-Topic-search-Part-2#uofindvertical) · [한국어](KO-UO-Topic-search-Part-2#uofindvertical)

<a name="uo-findvertical-c-signatures"></a>
### C# signatures

```csharp
int UO.FindVertical();
void UO.FindVertical(object? value);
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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-findvertical-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-findvertical-uofindvertical--uofindvertical"></a>
#### `UO.FindVertical()` — `UO.FindVertical()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindVertical`](EN-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgesetfindvertical): `bridge.SetFindVertical(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](EN-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgegetfindvertical): `bridge.GetFindVertical()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "findvertical":

                    if (arguments.Length > 0) { bridge.SetFindVertical(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetFindVertical());
```

<a name="uo-findvertical-uofindverticalvalue--uofindverticalany"></a>
#### `UO.FindVertical(value)` — `UO.FindVertical(Any)`

**Parameters:** `value` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindVertical`](EN-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgesetfindvertical): `bridge.SetFindVertical(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](EN-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgegetfindvertical): `bridge.GetFindVertical()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "findvertical":

                    if (arguments.Length > 0) { bridge.SetFindVertical(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetFindVertical());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getfindedlist"></a>
## UO.GetFindedList

[Українська](UO-Topic-search-Part-2#uogetfindedlist) · [Русский](RU-UO-Topic-search-Part-2#uogetfindedlist) · [English](EN-UO-Topic-search-Part-2#uogetfindedlist) · [Deutsch](DE-UO-Topic-search-Part-2#uogetfindedlist) · [Français](FR-UO-Topic-search-Part-2#uogetfindedlist) · [Italiano](IT-UO-Topic-search-Part-2#uogetfindedlist) · [Español](ES-UO-Topic-search-Part-2#uogetfindedlist) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uogetfindedlist) · [日本語](JA-UO-Topic-search-Part-2#uogetfindedlist) · [한국어](KO-UO-Topic-search-Part-2#uogetfindedlist)

<a name="uo-getfindedlist-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetFindedList(object? userList);
```

Creates a copy of the list ID of the last normal search.

<a name="uo-getfindedlist-parameters"></a>
### Parameters

- `userList` — Required compatibility argument. In the current implementation, it is not populated or modified: the list is returned as the result of the command. You can pass 0. For a form without arguments, use GetFoundItems.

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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getfindedlist-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getfindedlist-uogetfindedlistuserlist--uogetfindedlistany"></a>
#### `UO.GetFindedList(userList)` — `UO.GetFindedList(Any)`

**Parameters:** `userList` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](EN-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgegetfounditems): `bridge.GetFoundItems()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getfindedlist":

                    return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getfounditems"></a>
## UO.GetFoundItems

[Українська](UO-Topic-search-Part-2#uogetfounditems) · [Русский](RU-UO-Topic-search-Part-2#uogetfounditems) · [English](EN-UO-Topic-search-Part-2#uogetfounditems) · [Deutsch](DE-UO-Topic-search-Part-2#uogetfounditems) · [Français](FR-UO-Topic-search-Part-2#uogetfounditems) · [Italiano](IT-UO-Topic-search-Part-2#uogetfounditems) · [Español](ES-UO-Topic-search-Part-2#uogetfounditems) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uogetfounditems) · [日本語](JA-UO-Topic-search-Part-2#uogetfounditems) · [한국어](KO-UO-Topic-search-Part-2#uogetfounditems)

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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getfounditems-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getfounditems-uogetfounditems--uogetfounditems"></a>
#### `UO.GetFoundItems()` — `UO.GetFoundItems()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](EN-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgegetfounditems): `bridge.GetFoundItems()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getfounditems":

                    return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getignorelist"></a>
## UO.GetIgnoreList

[Українська](UO-Topic-search-Part-2#uogetignorelist) · [Русский](RU-UO-Topic-search-Part-2#uogetignorelist) · [English](EN-UO-Topic-search-Part-2#uogetignorelist) · [Deutsch](DE-UO-Topic-search-Part-2#uogetignorelist) · [Français](FR-UO-Topic-search-Part-2#uogetignorelist) · [Italiano](IT-UO-Topic-search-Part-2#uogetignorelist) · [Español](ES-UO-Topic-search-Part-2#uogetignorelist) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uogetignorelist) · [日本語](JA-UO-Topic-search-Part-2#uogetignorelist) · [한국어](KO-UO-Topic-search-Part-2#uogetignorelist)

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
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getignorelist-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getignorelist-uogetignorelist--uogetignorelist"></a>
#### `UO.GetIgnoreList()` — `UO.GetIgnoreList()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](EN-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegetignorelist): `bridge.GetIgnoreList()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getignorelist":

                    return new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getworlditems"></a>
## UO.GetWorldItems

[Українська](UO-Topic-search-Part-2#uogetworlditems) · [Русский](RU-UO-Topic-search-Part-2#uogetworlditems) · [English](EN-UO-Topic-search-Part-2#uogetworlditems) · [Deutsch](DE-UO-Topic-search-Part-2#uogetworlditems) · [Français](FR-UO-Topic-search-Part-2#uogetworlditems) · [Italiano](IT-UO-Topic-search-Part-2#uogetworlditems) · [Español](ES-UO-Topic-search-Part-2#uogetworlditems) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uogetworlditems) · [日本語](JA-UO-Topic-search-Part-2#uogetworlditems) · [한국어](KO-UO-Topic-search-Part-2#uogetworlditems)

<a name="uo-getworlditems-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetWorldItems();
dynamic UO.GetWorldItems(object? @type);
dynamic UO.GetWorldItems(object? @type, object? color);
dynamic UO.GetWorldItems(object? @type, object? color, object? distance);
dynamic UO.GetWorldItems(object? @type, object? color, object? distance, object? container);
dynamic UO.GetWorldItems(object? @type, object? color, object? distance, object? container, object? nearest);
dynamic UO.GetWorldItems(object? @type, object? color, object? distance, object? container, object? nearest, object? maxZ);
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
return  RunScenario();
 object? RunScenario()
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
        var items = UO.GetWorldItems(-1, -1, 20, "my", false, 255);
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getworlditems-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getworlditems-uogetworlditems--uogetworlditems"></a>
#### `UO.GetWorldItems()` — `UO.GetWorldItems()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-12).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](EN-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetworlditems): `bridge.GetWorldItems()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getworlditems":

                    return new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<a name="uo-getworlditems-uogetworlditemstype--uogetworlditemsany"></a>
#### `UO.GetWorldItems(type)` — `UO.GetWorldItems(Any)`

**Parameters:** `type` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-getworlditems).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](EN-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuocompactgetworlditems): `CompactGetWorldItems(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="uo-getworlditems-uogetworlditemstype-color--uogetworlditemsanyany"></a>
#### `UO.GetWorldItems(type, color)` — `UO.GetWorldItems(Any,Any)`

**Parameters:** `type` (Any), `color` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-getworlditems).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](EN-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuocompactgetworlditems): `CompactGetWorldItems(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="uo-getworlditems-uogetworlditemstype-color-distance--uogetworlditemsanyanyany"></a>
#### `UO.GetWorldItems(type, color, distance)` — `UO.GetWorldItems(Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `distance` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-getworlditems).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](EN-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuocompactgetworlditems): `CompactGetWorldItems(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="uo-getworlditems-uogetworlditemstype-color-distance-container--uogetworlditemsanyanyanyany"></a>
#### `UO.GetWorldItems(type, color, distance, container)` — `UO.GetWorldItems(Any,Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `distance` (Any), `container` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-getworlditems).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](EN-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuocompactgetworlditems): `CompactGetWorldItems(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="uo-getworlditems-uogetworlditemstype-color-distance-container-nearest--uogetworlditemsanyanyanyanyany"></a>
#### `UO.GetWorldItems(type, color, distance, container, nearest)` — `UO.GetWorldItems(Any,Any,Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `distance` (Any), `container` (Any), `nearest` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-getworlditems).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](EN-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuocompactgetworlditems): `CompactGetWorldItems(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="uo-getworlditems-uogetworlditemstype-color-distance-container-nearest-maxz--uogetworlditemsanyanyanyanyanyany"></a>
#### `UO.GetWorldItems(type, color, distance, container, nearest, maxZ)` — `UO.GetWorldItems(Any,Any,Any,Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `distance` (Any), `container` (Any), `nearest` (Any), `maxZ` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-getworlditems).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](EN-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuocompactgetworlditems): `CompactGetWorldItems(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ignore"></a>
## UO.Ignore

[Українська](UO-Topic-search-Part-2#uoignore) · [Русский](RU-UO-Topic-search-Part-2#uoignore) · [English](EN-UO-Topic-search-Part-2#uoignore) · [Deutsch](DE-UO-Topic-search-Part-2#uoignore) · [Français](FR-UO-Topic-search-Part-2#uoignore) · [Italiano](IT-UO-Topic-search-Part-2#uoignore) · [Español](ES-UO-Topic-search-Part-2#uoignore) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uoignore) · [日本語](JA-UO-Topic-search-Part-2#uoignore) · [한국어](KO-UO-Topic-search-Part-2#uoignore)

<a name="uo-ignore-c-signatures"></a>
### C# signatures

```csharp
void UO.Ignore(object? objID);
void UO.Ignore(object? id, object? stateValue);
```

Adds or removes serial to the normal search ignore list.

<a name="uo-ignore-parameters"></a>
### Parameters

- `id` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.
- `objID` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.
- `stateValue` — Optional mode. The number 0 turns off, non-zero turns on. The lines "off", "false" (case insensitive) and exactly "0" are turned off; any other line includes. Without a mode argument - add.

<a name="uo-ignore-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-ignore-behavior"></a>
### Behavior

- Ignore(id) calls bridge.Ignore(serial), which adds serial to State.IgnoredSerials. Ignore(id,stateValue) selects either Ignore or Unignore. Any non-empty string cannot be considered true: the listed escape words are processed separately.
- This is a search filter, not hiding or deleting an object. Named filters of types AddIgnoreList are stored separately.
- The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope. A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

<a name="uo-ignore-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-ignore-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Ignore");
UO.Ignore("lasttarget");
```

<a name="uo-ignore-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Adds or removes serial to the normal search ignore list.

```csharp
UO.Ignore("lasttarget");
```

<a name="uo-ignore-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Ignore(id) calls bridge.Ignore(serial), which adds serial to State.IgnoredSerials. Ignore(id,stateValue) selects either Ignore or Unignore. Any non-empty string cannot be considered true: the listed escape words are processed separately.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Ignore("lasttarget", "off");
    return null;
}
```

<a name="uo-ignore-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- This is a search filter, not hiding or deleting an object. Named filters of types AddIgnoreList are stored separately.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Ignore(id, 1);
            UO.Print(UO.GetIgnoreList());
            UO.Ignore(id, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ignore-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-ignore-uoignoreobjid--uoignoreany"></a>
#### `UO.Ignore(objID)` — `UO.Ignore(Any)`

**Parameters:** `objID` (Any/Integer/String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](EN-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeignore): `bridge.Ignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "ignore": bridge.Ignore(Arg(0)); return InjectionValue.Unit;
```

<a name="uo-ignore-uoignoreobjid--uoignoreinteger"></a>
#### `UO.Ignore(objID)` — `UO.Ignore(Integer)`

**Parameters:** `objID` (Any/Integer/String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoignore).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](EN-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeignore): `bridge.Ignore(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Ignore(int id) => bridge.Ignore(id);
```

<a name="uo-ignore-uoignoreobjid--uoignorestring"></a>
#### `UO.Ignore(objID)` — `UO.Ignore(String)`

**Parameters:** `objID` (Any/Integer/String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoignore).
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoignore): `Ignore(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Ignore(string id) => Ignore(GetObject(id));
```

<a name="uo-ignore-uoignoreid-statevalue--uoignoreanyany"></a>
#### `UO.Ignore(id, stateValue)` — `UO.Ignore(Any,Any)`

**Parameters:** `id` (Any), `stateValue` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](EN-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoignore).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(stateValue)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](EN-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeignore): `bridge.Ignore(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore`](EN-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgeunignore): `bridge.Unignore(serial)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Ignore(InjectionValue id, InjectionValue stateValue)

        {

            int serial = GetObject(id);

            bool enabled = stateValue.Kind != InjectionValueKind.String

                ? NumberConversions.ToInt(stateValue) != 0

                : !stateValue.String.Equals("off", StringComparison.OrdinalIgnoreCase)

                    && !stateValue.String.Equals("false", StringComparison.OrdinalIgnoreCase)

                    && stateValue.String != "0";



            if (enabled)

                bridge.Ignore(serial);

            else

                bridge.Unignore(serial);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ignoreoff"></a>
## UO.IgnoreOff

[Українська](UO-Topic-search-Part-2#uoignoreoff) · [Русский](RU-UO-Topic-search-Part-2#uoignoreoff) · [English](EN-UO-Topic-search-Part-2#uoignoreoff) · [Deutsch](DE-UO-Topic-search-Part-2#uoignoreoff) · [Français](FR-UO-Topic-search-Part-2#uoignoreoff) · [Italiano](IT-UO-Topic-search-Part-2#uoignoreoff) · [Español](ES-UO-Topic-search-Part-2#uoignoreoff) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uoignoreoff) · [日本語](JA-UO-Topic-search-Part-2#uoignoreoff) · [한국어](KO-UO-Topic-search-Part-2#uoignoreoff)

<a name="uo-ignoreoff-c-signatures"></a>
### C# signatures

```csharp
void UO.IgnoreOff(object? objID);
```

Removes one serial from the normal ignore list.

<a name="uo-ignoreoff-parameters"></a>
### Parameters

- `objID` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.

<a name="uo-ignoreoff-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-ignoreoff-behavior"></a>
### Behavior

- Bridge.Unignore removes ID from State.IgnoredSerials. Other serial and named filters AddIgnoreList are not cleared; items are not removed from the world.
- Local change of search filter; packets are not sent.
- The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope. A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

<a name="uo-ignoreoff-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-ignoreoff-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.IgnoreOff");
UO.IgnoreOff(UO.GetSerial("lasttarget"));
```

<a name="uo-ignoreoff-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Removes one serial from the normal ignore list.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.IgnoreOff(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ignoreoff-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge.Unignore removes ID from State.IgnoredSerials. Other serial and named filters AddIgnoreList are not cleared; items are not removed from the world.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.IgnoreOff(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ignoreoff-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Local change of search filter; packets are not sent.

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.IgnoreOff(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ignoreoff-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-ignoreoff-uoignoreoffobjid--uoignoreoffany"></a>
#### `UO.IgnoreOff(objID)` — `UO.IgnoreOff(Any)`

**Parameters:** `objID` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore`](EN-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgeunignore): `bridge.Unignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "ignoreoff": bridge.Unignore(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ignorereset"></a>
## UO.IgnoreReset

[Українська](UO-Topic-search-Part-2#uoignorereset) · [Русский](RU-UO-Topic-search-Part-2#uoignorereset) · [English](EN-UO-Topic-search-Part-2#uoignorereset) · [Deutsch](DE-UO-Topic-search-Part-2#uoignorereset) · [Français](FR-UO-Topic-search-Part-2#uoignorereset) · [Italiano](IT-UO-Topic-search-Part-2#uoignorereset) · [Español](ES-UO-Topic-search-Part-2#uoignorereset) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uoignorereset) · [日本語](JA-UO-Topic-search-Part-2#uoignorereset) · [한국어](KO-UO-Topic-search-Part-2#uoignorereset)

<a name="uo-ignorereset-c-signatures"></a>
### C# signatures

```csharp
void UO.IgnoreReset();
```

Clears the normal list of ignored serial.

<a name="uo-ignorereset-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-ignorereset-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-ignorereset-behavior"></a>
### Behavior

- Bridge.IgnoreReset calls State.IgnoredSerials.Clear. Removes all serial from this filter, including those added by another search in the overall bridge session.
- Does not clear named AddIgnoreList, delete objects, or reset the results of FindType.
- The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope. A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

<a name="uo-ignorereset-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-ignorereset-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.IgnoreReset");
UO.IgnoreReset();
```

<a name="uo-ignorereset-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Clears the normal list of ignored serial.

```csharp
UO.IgnoreReset();
```

<a name="uo-ignorereset-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge.IgnoreReset calls State.IgnoredSerials.Clear. Removes all serial from this filter, including those added by another search in the overall bridge session.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.GetIgnoreList());
    UO.IgnoreReset();
    return null;
}
```

<a name="uo-ignorereset-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Does not clear named AddIgnoreList, delete objects, or reset the results of FindType.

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
        UO.Ignore("lasttarget");
        UO.IgnoreReset();
        UO.Print(UO.GetIgnoreList());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ignorereset-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-ignorereset-uoignorereset--uoignorereset"></a>
#### `UO.IgnoreReset()` — `UO.IgnoreReset()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](EN-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoignorereset).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IgnoreReset`](EN-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgeignorereset): `bridge.IgnoreReset()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void IgnoreReset() => bridge.IgnoreReset();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-infofindlist"></a>
## UO.InfoFindList

## C# signatures

```csharp
string UO.InfoFindList();
```

### Behavior and result

Invocation origin controls presentation: graphical chat commands and bound console commands open a table with fields, values, Ctrl+C and scrolling. Ordinary C# scripts receive report strings without windows or target cursors, even with an open game window. Only client-known data is available.

Parameterless Info and InfoTile arm a target in graphical chat. In a script, Info() reads the last object target or the player; InfoTile() reads the land under the player. Explicit serial, type and coordinates query the chosen object or tile. The third argument of InfoTile(x,y,map) is a map number.

### Parameters

No parameters.

Configure the prefix in C# Scripts IDE; # below is an example. Separate parameters with spaces; quotes keep text in one argument. id means serial and type means graphic. xy x y [z] selects the first loaded object at the point; type alone resolves the first matching loaded object. The third argument of InfoTile(x,y,map) is a map number, not Z.

### Chat commands

```text
#infofindlist
```

### Complete C# examples

Each block is a complete standalone .csx. Replace demonstration serials, types and coordinates. Arguments follow the signature order; named C# arguments make their roles explicit.

### 1

```csharp
UO.Print(UO.InfoFindList());
```

### 2

```csharp
string ReadDefinitions() => UO.InfoFindList();
UO.Print(ReadDefinitions());
```

### 3

```csharp
string report = UO.InfoFindList();
foreach (string line in report.Split('\n'))
    UO.Print(line);
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoFindList());
    }
}
```

### Internal calls

```text
CSharpGameApi.InfoFindList
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoFindList
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```

<a name="uo-infofindlist-c-signatures"></a>
<a name="uo-infofindlist-parameters"></a>
<a name="uo-infofindlist-return-value"></a>
<a name="uo-infofindlist-behavior"></a>
<a name="uo-infofindlist-standalone-c-scripts"></a>
<a name="uo-infofindlist-simple-example"></a>
<a name="uo-infofindlist-1-check-created-rules---direct-script"></a>
<a name="uo-infofindlist-2-compare-definitions-before-and-after-deletion---script-function"></a>
<a name="uo-infofindlist-3-distinguish-between-rules-and-the-actual-presence-of-things---scenario-class"></a>
<a name="uo-infofindlist-command-implementation"></a>
<a name="uo-infofindlist-uoinfofindlist--uoinfofindlist"></a>

---

<a name="uo-mfgi"></a>
## UO.MFGI

[Українська](UO-Topic-search-Part-2#uomfgi) · [Русский](RU-UO-Topic-search-Part-2#uomfgi) · [English](EN-UO-Topic-search-Part-2#uomfgi) · [Deutsch](DE-UO-Topic-search-Part-2#uomfgi) · [Français](FR-UO-Topic-search-Part-2#uomfgi) · [Italiano](IT-UO-Topic-search-Part-2#uomfgi) · [Español](ES-UO-Topic-search-Part-2#uomfgi) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uomfgi) · [日本語](JA-UO-Topic-search-Part-2#uomfgi) · [한국어](KO-UO-Topic-search-Part-2#uomfgi)

<a name="uo-mfgi-c-signatures"></a>
### C# signatures

```csharp
void UO.MFGI();
```

Prints the current list of search results.

<a name="uo-mfgi-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-mfgi-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-mfgi-behavior"></a>
### Behavior

- ExecuteLegacyManualAlias reads GetFoundItems, formats each serial as 0xXXXXXXXX and concatenates the lines with a "|" delimiter. No new search is performed; an empty list gives an empty string.
- Modifies or displays only the specified local data. This command does not have server confirmation.

<a name="uo-mfgi-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-mfgi-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.MFGI");
UO.MFGI();
```

<a name="uo-mfgi-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Prints the current list of search results.

```csharp
UO.MFGI();
```

<a name="uo-mfgi-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteLegacyManualAlias reads GetFoundItems, formats each serial as 0xXXXXXXXX and concatenates the lines with a "|" delimiter. No new search is performed; an empty list gives an empty string.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FindType("0x0E21");
    UO.MFGI();
    return null;
}
```

<a name="uo-mfgi-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Modifies or displays only the specified local data. This command does not have server confirmation.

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
        UO.MFGI();
        UO.Print(UO.GetArrayLength(UO.GetFoundItems()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-mfgi-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-mfgi-uomfgi--uomfgi"></a>
#### `UO.MFGI()` — `UO.MFGI()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-3).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(string.Join(" | ", bridge.GetFoundItems().Select(id => $"0x{id:X8}")))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](EN-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgegetfounditems): `bridge.GetFoundItems()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "mfgi":

                    SystemMessage(string.Join(" | ", bridge.GetFoundItems().Select(id => $"0x{id:X8}")));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-selectignorelist"></a>
## UO.SelectIgnoreList

[Українська](UO-Topic-search-Part-2#uoselectignorelist) · [Русский](RU-UO-Topic-search-Part-2#uoselectignorelist) · [English](EN-UO-Topic-search-Part-2#uoselectignorelist) · [Deutsch](DE-UO-Topic-search-Part-2#uoselectignorelist) · [Français](FR-UO-Topic-search-Part-2#uoselectignorelist) · [Italiano](IT-UO-Topic-search-Part-2#uoselectignorelist) · [Español](ES-UO-Topic-search-Part-2#uoselectignorelist) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uoselectignorelist) · [日本語](JA-UO-Topic-search-Part-2#uoselectignorelist) · [한국어](KO-UO-Topic-search-Part-2#uoselectignorelist)

<a name="uo-selectignorelist-c-signatures"></a>
### C# signatures

```csharp
void UO.SelectIgnoreList(object? list);
```

Toggles the active named search filter. It is useful to change the set of exceptions between mining, sorting and targeting without deleting the saved rules. This command does not perform the search itself.

<a name="uo-selectignorelist-parameters"></a>
### Parameters

- `list` — Arbitrary non-empty name, for example "loot_skip". The name is not case sensitive. This is not the name of the item, not the serial container, and not the name of FindList. The empty string "" is also acceptable here: disable named rules.

<a name="uo-selectignorelist-return-value"></a>
### Return value

void - no value. Use on a separate line without var result = and without checking =true. The command changes the local filter; does not return the number of items and does not send anything to the server.

<a name="uo-selectignorelist-behavior"></a>
### Behavior

- A non-existent name selects an empty filter. The late AddIgnoreList with this name will start acting in the next searches. Regular Ignore(serial) continues to operate regardless of choice.
- The named list contains the graphic/type + hue rules, and the regular Ignore list contains the specific serial. These are different filters: they are combined when the search supports them. Objects remain visible and accessible to direct UseObject/MoveItem; This is not Hide or a ban on actions.
- The list name is not case sensitive; edge spaces are removed. One named list is active, initially default. AddIgnoreList does not select it automatically. SelectIgnoreList("") disables the named filter only.
- The rules apply to new searches, including items uploaded AFTER they were added. The already received array and the previous result FindCount are not recalculated until a new search. Don't select a list with the rule -1,-1 unless you want to exclude everything.
- The filter takes into account FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx and extended selections GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, where provided, bypasses both serial and type/hue. The full enumeration GetContent/GetEquipment, GetWorldItems() without arguments, and the verbal FindMobile(human,near,...) do not use these rules.
- GetIgnoreList returns only explicitly added serial; the rows of the named list are not included in this array. IgnoreReset clears the entire serial filter, IgnoreOff(serial) removes one serial exception; the named rules are preserved. ClearIgnoreList() without arguments clears both views.
- The state belongs to the general state of the client profile scripts; the change affects other scripts with this state. The settings are included in the saved snapshot. After changing the rules, another script can already perform a search with the previously taken snapshot - the next search will see the update.
- The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope. A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

<a name="uo-selectignorelist-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-selectignorelist-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.SelectIgnoreList");
UO.SelectIgnoreList("SORT");
```

<a name="uo-selectignorelist-1-switch-sorting-mode---direct-script"></a>
#### 1. Switch sorting mode - direct script

**Parameters and execution flow:**

- SORT and sort are one list. The search selects the first allowed backpack object; saving the name does not transfer it.

```csharp
UO.AddIgnoreList("sort", 0x0EED);
UO.SelectIgnoreList("SORT");
var item = UO.FindType(-1, -1, "backpack");
if (Truth(item != ""))
{
    UO.AddObject("sort_candidate", item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-selectignorelist-2-turn-off-type-rules-while-preserving-the-sets-themselves---script-function"></a>
#### 2. Turn off type rules while preserving the sets themselves - script function

**Parameters and execution flow:**

- An empty line disables only the named filter. To restore it later, pass the set name again.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SelectIgnoreList("");
    var gold = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(gold != ""))
    {
        UO.AddObject("gold_candidate", gold);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-selectignorelist-3-prepare-a-filter-after-choosing-a-name---script-class"></a>
#### 3. Prepare a filter after choosing a name - script class

**Parameters and execution flow:**

- Before adding the rule later is empty. Once added, no stack of gold passes the next search, even if it just appeared.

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
        UO.SelectIgnoreList("later");
        UO.AddIgnoreList("later", 0x0EED);
        var item = UO.FindType(0x0EED, -1, "ground");
        if (Truth(item == ""))
        {
            UO.Print("Gold is excluded by the selected rule");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-selectignorelist-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-selectignorelist-uoselectignorelistlist--uoselectignorelistany"></a>
#### `UO.SelectIgnoreList(list)` — `UO.SelectIgnoreList(Any)`

**Parameters:** `list` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-3).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "selectignorelist": state.SelectedIgnoreList = Text(0).Trim(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setbadlocation"></a>
## UO.SetBadLocation

[Українська](UO-Topic-search-Part-2#uosetbadlocation) · [Русский](RU-UO-Topic-search-Part-2#uosetbadlocation) · [English](EN-UO-Topic-search-Part-2#uosetbadlocation) · [Deutsch](DE-UO-Topic-search-Part-2#uosetbadlocation) · [Français](FR-UO-Topic-search-Part-2#uosetbadlocation) · [Italiano](IT-UO-Topic-search-Part-2#uosetbadlocation) · [Español](ES-UO-Topic-search-Part-2#uosetbadlocation) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uosetbadlocation) · [日本語](JA-UO-Topic-search-Part-2#uosetbadlocation) · [한국어](KO-UO-Topic-search-Part-2#uosetbadlocation)

<a name="uo-setbadlocation-c-signatures"></a>
### C# signatures

```csharp
void UO.SetBadLocation(object? x, object? y);
```

Adds X/Y to the list of prohibited cells for the following routes MoveXY, NewMoveXY, MoveXYZ, PMove and requests GetPathArray/GetPathArray3D.

<a name="uo-setbadlocation-parameters"></a>
### Parameters

- `x` — World X of excluded cell.
- `y` — World Y of excluded cell.

<a name="uo-setbadlocation-return-value"></a>
### Return value

void - no return value. Call on a separate line; it's not true/false or number of steps.

<a name="uo-setbadlocation-behavior"></a>
### Behavior

- The key consists of X/Y, no map and Z. The coordinates must be integers within 0..65535; going out of range causes a script error.
- Prohibitions apply to the runtime of the calling script. The new route or request receives a snapshot of it. An already running route saves its snapshot, including internal recalculation. After changing the list, start a new route.
- This is not a map change: normal manual movement and other runtime routes do not receive this ban. You can leave the original square, even if it is marked as forbidden.
- The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope. A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

<a name="uo-setbadlocation-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-setbadlocation-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.SetBadLocation");
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
```

<a name="uo-setbadlocation-1-exclude-neighboring-cell-from-calculation---direct-script"></a>
#### 1. Exclude neighboring cell from calculation - direct script

**Parameters and execution flow:**

- X/Y - cell east of the character.
- If a traversal is possible, another full path is returned; the character doesn't move.

```csharp
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
UO.Print(Convert.ToString(ArrayLength(path)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-setbadlocation-2-add-two-cells---script-function"></a>
#### 2. Add two cells - script function

**Parameters and execution flow:**

- Each call adds one X/Y pair.
- Repeating a pair does not create a second separate prohibition; Z is not a parameter.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetBadLocation(1445, 1690);
    UO.SetBadLocation(1445, 1691);
    return null;
}
```

<a name="uo-setbadlocation-3-set-a-known-obstacle-in-an-adjacent-cell---scenario-class"></a>
#### 3. Set a known obstacle in an adjacent cell - scenario class

**Parameters and execution flow:**

- Replace the coordinates with a really impassable cell. The command sets up local route data and does not create an object in the world.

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
        int x = UO.GetX() + 1;
        int y = UO.GetY();
        UO.SetBadLocation(x, y);
        UO.Print($"Marked known blocked location: {x},{y}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setbadlocation-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-setbadlocation-uosetbadlocationx-y--uosetbadlocationanyany"></a>
#### `UO.SetBadLocation(x, y)` — `UO.SetBadLocation(Any,Any)`

**Parameters:** `x` (Any), `y` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-16).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "setbadlocation":

                {

                    int x = Arg(0), y = Arg(1);

                    if (x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue)

                        throw new NativeSubrutineException("UO.SetBadLocation requires world X/Y in 0..65535.");

                    state.BadLocations.Add(x + "," + y);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setbadobject"></a>
## UO.SetBadObject

[Українська](UO-Topic-search-Part-2#uosetbadobject) · [Русский](RU-UO-Topic-search-Part-2#uosetbadobject) · [English](EN-UO-Topic-search-Part-2#uosetbadobject) · [Deutsch](DE-UO-Topic-search-Part-2#uosetbadobject) · [Français](FR-UO-Topic-search-Part-2#uosetbadobject) · [Italiano](IT-UO-Topic-search-Part-2#uosetbadobject) · [Español](ES-UO-Topic-search-Part-2#uosetbadobject) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uosetbadobject) · [日本語](JA-UO-Topic-search-Part-2#uosetbadobject) · [한국어](KO-UO-Topic-search-Part-2#uosetbadobject)

<a name="uo-setbadobject-c-signatures"></a>
### C# signatures

```csharp
void UO.SetBadObject(object? objType, object? color, object? radius);
```

Excludes from the following routes and queries the paths of cells around loaded world objects selected by graphic and hue.

<a name="uo-setbadobject-parameters"></a>
### Parameters

- `objType` - Graphic/type of the item, 0..65535. 0xFFFF or -1 allows any type. This is not a serial specific instance.
- `color` — Hue of the item, 0..65535. 0xFFFF or -1 allows any color; 0 means exactly hue 0.
- `radius` — Radius in cells, 0..255 inclusive. 0 excludes an item cell. R excludes the square max(abs(dx),abs(dy)) <= R around it, including the diagonal cells.

<a name="uo-setbadobject-return-value"></a>
### Return value

void - no return value. Call on a separate line; it's not true/false or number of steps.

<a name="uo-setbadobject-behavior"></a>
### Behavior

- Parameters are required. An inappropriate range causes a script error rather than silent number truncation.
- The rules are accumulated in the current runtime. Matching rules are combined: the largest radius is applied to one item. ClearBadObjectList removes all these rules.
- Loaded dynamic items with Container=0 are taken into account, including doors accessible to the client. Items inside containers, NPC and map statics are not selected by this filter. For characters use avoidMobiles, for individual cells use SetBadLocation.
- When you start MoveXY/NewMoveXY/MoveXYZ/PMove or GetPathArray/GetPathArray3D, a snapshot of the rules and positions of the items is created. Further changes to the world and list do not change this snapshot; a new launch receives new data.
- The filter does not send anything to the server, does not force the closed container to load content, and does not change manual movement. X/Y rules do not have a separate Z limit.
- The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope. A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

<a name="uo-setbadobject-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-setbadobject-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.SetBadObject");
UO.SetBadObject(0x398C, 0xFFFF, 1);
```

<a name="uo-setbadobject-1-bypass-objects-of-a-certain-type---direct-script"></a>
#### 1. Bypass objects of a certain type - direct script

**Parameters and execution flow:**

- ObjType=0x398C — graphic example: replace with the type of obstacle on your server. Color=0xFFFF selects any color; Radius=1 eliminates a 3×3 square around each matching item.
- NewMoveXY goes five cells to the east, with exact X/Y, on foot, without callback and with timeout=5000 ms. ok=1 means achieving the goal; 0 does not confirm bypass.

```csharp
UO.SetBadObject(0x398C, 0xFFFF, 1);
var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, 0, 5000);
UO.Print(Convert.ToString(ok));
```

<a name="uo-setbadobject-2-check-path-with-exact-color-without-movement---script-function"></a>
#### 2. Check path with exact color without movement - script function

**Parameters and execution flow:**

- Color=0x0044 selects only that hue, and Radius=0 excludes only the cell occupied by the item. ClearBadObjectList removes the previous type and color rules.
- GetPathArray returns the entries [x,y,z], including the origin. An empty array means there is no full path given the current constraints. The character remains in place.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, 0x0044, 0);
    var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
    UO.Print("Path records: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-setbadobject-3-temporarily-exclude-cells-of-any-objects-in-the-world---script-class"></a>
#### 3. Temporarily exclude cells of any objects in the world - script class

**Parameters and execution flow:**

- ObjType=-1 and Color=-1 are both wildcards. Radius=0 excludes the cells of all loaded world items, but not NPC or the contents of the bags.
- The cleanup applies to future requests. The already received path is saved; this is an array of coordinates, not an active route.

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
        UO.SetBadObject(-1, -1, 0);
        var path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), true, 0);
        UO.ClearBadObjectList();
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setbadobject-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-setbadobject-uosetbadobjectobjtype-color-radius--uosetbadobjectanyanyany"></a>
#### `UO.SetBadObject(objType, color, radius)` — `UO.SetBadObject(Any,Any,Any)`

**Parameters:** `objType` (Any), `color` (Any), `radius` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-15).
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "setbadobject":

                {

                    int type = ResolveType(arguments[0]), hue = Arg(1), radius = Arg(2);

                    if (type < -1 || type > ushort.MaxValue || hue < -1 || hue > ushort.MaxValue || radius < 0 || radius > byte.MaxValue)

                        throw new NativeSubrutineException("UO.SetBadObject requires type/color 0..65535 (or -1) and radius 0..255.");

                    state.BadObjects.Add(type + "," + hue + "," + radius);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
