# UO commands 16

<a name="entry-api-uo-ishouse"></a>

[Українська](UO-Commands-20#entry-api-uo-ishouse) · [Русский](RU-UO-Commands-20#entry-api-uo-ishouse) · [English](EN-UO-Commands-16#entry-api-uo-ishouse) · [Deutsch](DE-UO-Commands-17#entry-api-uo-ishouse) · [Français](FR-UO-Commands-17#entry-api-uo-ishouse) · [Italiano](IT-UO-Commands-16#entry-api-uo-ishouse) · [Español](ES-UO-Commands-16#entry-api-uo-ishouse) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-ishouse) · [日本語](JA-UO-Commands-18#entry-api-uo-ishouse) · [한국어](KO-UO-Commands-17#entry-api-uo-ishouse)

<a name="entry-api-uo-ishouse-uoishouse"></a>
## UO.IsHouse

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-ishouse-c-signatures"></a>
### C# signatures

```csharp
int UO.IsHouse(object? objID);
```

Checks the multi flag for a loaded object: a house, a ship, or another multi-tile structure.

<a name="entry-api-uo-ishouse-parameters"></a>
### Parameters

- `objID` — Mandatory serial/ID of a specific object: int, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not a graphic/type. Unspecified name resolves to 0; the command does not open any new target.

<a name="entry-api-uo-ishouse-return-value"></a>
### Return value

int 1—an item with the attribute IsMulti. int 0 - regular item, mobile, unknown or remote object. The name doesn't limit the result to houses: a ship can also give 1. The team does not return the home owner, region or area.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-ishouse-behavior"></a>
### Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After UO.Wait or other action, the object and its flags may change.

<a name="entry-api-uo-ishouse-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-ishouse-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.IsHouse(UO.GetSerial("lasttarget"));
UO.Print("IsHouse: " + Convert.ToString(result));
```

<a name="entry-api-uo-ishouse-1-check-the-selected-design---direct-script"></a>
#### 1. Check the selected design - direct script

**Parameters and execution flow:**

- target should contain the serial of the multi object, not the graphic of a single wall.
- 1 means class multi; This is not proof that the structure is a residential building.

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.IsHouse(target)))
{
    UO.Print("Loaded multi structure");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ishouse-2-separate-multi-from-regular-item---script-function"></a>
#### 2. Separate multi from regular item - script function

**Parameters and execution flow:**

- First, presence is checked, then mobile is excluded.
- Zero without Exists could mean the absence of an object, rather than an ordinary object.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        if (Truth(UO.IsNPC(target) == 0))
        {
            if (Truth(UO.IsHouse(target)))
            {
                UO.Print("Multi");
            }
            else
            {
                UO.Print("Ordinary item");
            }
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ishouse-3-dont-confuse-the-characters-position-with-the-house-object---scenario-class"></a>
#### 3. Don't confuse the character's position with the house object - scenario class

**Parameters and execution flow:**

- self is mobile, so the first result is 0 even inside the house.
- To test a construct, pass its own serial; the team is not looking for a house around the character.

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
        var selfIsMulti = UO.IsHouse("self");
        var selectedIsMulti = UO.IsHouse("lasttarget");
        UO.Print("Self: " + Convert.ToString(selfIsMulti));
        UO.Print("Selected object: " + Convert.ToString(selectedIsMulti));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ishouse-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-ishouse-uoishouseobjid--uoishouseany"></a>
#### `UO.IsHouse(objID)` — `UO.IsHouse(Any)`

**Parameters:** `objID` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-3#helper-31ceefd5d2745d00).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`](EN-Runtime-Helpers-8#helper-83a7a9a92f5dce8e): `bridge.IsHouse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "ishouse": return new InjectionValue(bridge.IsHouse(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isminetile"></a>

[Українська](UO-Commands-20#entry-api-uo-isminetile) · [Русский](RU-UO-Commands-20#entry-api-uo-isminetile) · [English](EN-UO-Commands-16#entry-api-uo-isminetile) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isminetile) · [Français](FR-UO-Commands-17#entry-api-uo-isminetile) · [Italiano](IT-UO-Commands-16#entry-api-uo-isminetile) · [Español](ES-UO-Commands-16#entry-api-uo-isminetile) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isminetile) · [日本語](JA-UO-Commands-18#entry-api-uo-isminetile) · [한국어](KO-UO-Commands-17#entry-api-uo-isminetile)

<a name="entry-api-uo-isminetile-uoisminetile"></a>
## UO.IsMineTile

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-isminetile-c-signatures"></a>
### C# signatures

```csharp
int UO.IsMineTile(object? x, object? y);
```

Checks the characteristics of a cell against local map data.

<a name="entry-api-uo-isminetile-parameters"></a>
### Parameters

- `x` — int X cells of the current card; world coordinate, not a screen pixel.
- `y` — int Y cells of the current card; world coordinate, not a screen pixel.

<a name="entry-api-uo-isminetile-return-value"></a>
### Return value

Numeric flag int: 1 — an object matching the condition was found; 0 - there is no such object or the cell/card is inaccessible.

<a name="entry-api-uo-isminetile-behavior"></a>
### Behavior

- AnyTileAt bypasses the TNext chain of the loaded cell. Condition IsMineTile: Static/Multi with StaticFilters.IsRock or a name containing cave, mountain or rock, case insensitive.
- The check describes local tiledata/filters. It does not promise the availability of a mined resource, cross-country ability, range or server permission for mining.

<a name="entry-api-uo-isminetile-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-isminetile-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.IsMineTile(UO.GetX(), UO.GetY());
UO.Print("IsMineTile: " + Convert.ToString(result));
```

<a name="entry-api-uo-isminetile-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Checks the characteristics of a cell against local map data.

```csharp
UO.Print(UO.IsMineTile(UO.GetX(), UO.GetY()));
```

<a name="entry-api-uo-isminetile-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- AnyTileAt bypasses the TNext chain of the loaded cell. Condition IsMineTile: Static/Multi with StaticFilters.IsRock or a name containing cave, mountain or rock, case insensitive.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsMineTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isminetile-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The check describes local tiledata/filters. It does not promise the availability of a mined resource, cross-country ability, range or server permission for mining.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsMineTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsMineTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isminetile-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-isminetile-uoisminetilex-y--uoisminetileanyany"></a>
#### `UO.IsMineTile(x, y)` — `UO.IsMineTile(Any,Any)`

**Parameters:** `x` (Any), `y` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.IsMineTile`](EN-Runtime-Helpers-3#helper-3488b2e2badf1f09).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMineTile`](EN-Runtime-Helpers-5#helper-51970045b9265b56): `bridge.IsMineTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsMineTile(InjectionValue x, InjectionValue y) => bridge.IsMineTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ismovable"></a>

[Українська](UO-Commands-20#entry-api-uo-ismovable) · [Русский](RU-UO-Commands-20#entry-api-uo-ismovable) · [English](EN-UO-Commands-16#entry-api-uo-ismovable) · [Deutsch](DE-UO-Commands-17#entry-api-uo-ismovable) · [Français](FR-UO-Commands-17#entry-api-uo-ismovable) · [Italiano](IT-UO-Commands-16#entry-api-uo-ismovable) · [Español](ES-UO-Commands-17#entry-api-uo-ismovable) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-ismovable) · [日本語](JA-UO-Commands-18#entry-api-uo-ismovable) · [한국어](KO-UO-Commands-17#entry-api-uo-ismovable)

<a name="entry-api-uo-ismovable-uoismovable"></a>
## UO.IsMovable

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-ismovable-c-signatures"></a>
### C# signatures

```csharp
int UO.IsMovable(object? objID);
```

Checks local signs of portability of a known item using the Classic UO selection rules.

<a name="entry-api-uo-ismovable-parameters"></a>
### Parameters

- `objID` — Mandatory serial/ID of a specific object: int, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not a graphic/type. Unspecified name resolves to 0; the command does not open any new target.

<a name="entry-api-uo-ismovable-return-value"></a>
### Return value

int 1 - the item is not removed, not multi, and not blocked by the local weight/Movable rule for items on the ground. int 0 — mobile, multi, unknown/removed item or blocked item on the ground. 1 does not guarantee a successful Drag/MoveItem: range, access, cursor state and final server decision are checked separately.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-ismovable-behavior"></a>
### Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After UO.Wait or other action, the object and its flags may change.
- On the ground, an item is considered locked when the weight of its tiledata entry is greater than 90 and the Movable server flag is missing. Weights 90 and smaller do not require this flag.
- Inside a container, the rule of blocking an item on the ground does not apply. The weight of tiledata here is a service attribute, not GetQuantity and not the current weight of the character.
- Other customer documentation may have different weight descriptions. This describes the actual rule GameActions.PickUp of this client.

<a name="entry-api-uo-ismovable-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-ismovable-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.IsMovable(UO.GetSerial("lastobject"));
UO.Print("IsMovable: " + Convert.ToString(result));
```

<a name="entry-api-uo-ismovable-1-check-the-last-item-without-moving---direct-script"></a>
#### 1. Check the last item without moving - direct script

**Parameters and execution flow:**

- item - serial of the last used item. The number of movable is not its quantity.
- The example does not pick up anything and does not send anything to the server.

```csharp
var item = UO.GetSerial("lastobject");
var movable = UO.IsMovable(item);
UO.Print("Locally movable 1/0: " + Convert.ToString(movable));
```

<a name="entry-api-uo-ismovable-2-separately-estimate-the-sign-and-distance---script-function"></a>
#### 2. Separately estimate the sign and distance - script function

**Parameters and execution flow:**

- For an item on the ground, GetDistance shows the client's known range.
- Even with movable=1 the item may be too far away. A positive result does not indicate permission from the server to transfer.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)))
    {
        var movable = UO.IsMovable(item);
        var distance = UO.GetDistance(item);
        UO.Print("Movable: " + Convert.ToString(movable));
        UO.Print("Distance: " + Convert.ToString(distance));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ismovable-3-check-entire-found-stack---script-class"></a>
#### 3. Check entire found stack - script class

**Parameters and execution flow:**

- FindType selects one gold serial of any color in the backpack.
- IsMovable checks the entire item. GetQuantity reads the number of units separately; the result IsMovable does not replace this counter.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.IsMovable(item)))
            {
                var units = UO.GetQuantity(item);
                UO.Print("Selected stack units: " + Convert.ToString(units));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ismovable-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-ismovable-uoismovableobjid--uoismovableany"></a>
#### `UO.IsMovable(objID)` — `UO.IsMovable(Any)`

**Parameters:** `objID` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-0#helper-002b01986a2e192e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMovable`](EN-Runtime-Helpers-A#helper-afe81d0015a0c741): `bridge.IsMovable(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "ismovable": return new InjectionValue(bridge.IsMovable(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ismoving"></a>

<a name="entry-api-uo-ismoving-uoismoving"></a>
## UO.IsMoving

[Українська](UO-Topic-movement#uo-ismoving) · [Русский](RU-UO-Topic-movement#uo-ismoving) · [English](EN-UO-Topic-movement#uo-ismoving) · [Deutsch](DE-UO-Topic-movement#uo-ismoving) · [Français](FR-UO-Topic-movement#uo-ismoving) · [Italiano](IT-UO-Topic-movement#uo-ismoving) · [Español](ES-UO-Topic-movement#uo-ismoving) · [繁體中文](ZH-TW-UO-Topic-movement#uo-ismoving) · [日本語](JA-UO-Topic-movement#uo-ismoving) · [한국어](KO-UO-Topic-movement#uo-ismoving)

<a name="entry-api-uo-ismoving-uo-ismoving-c-signatures"></a>
<a name="entry-api-uo-ismoving-c-signatures"></a>
### C# signatures

```csharp
int UO.IsMoving();
```

Reads the character’s current movement on the client map.

<a name="entry-api-uo-ismoving-uo-ismoving-parameters"></a>
<a name="entry-api-uo-ismoving-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-ismoving-uo-ismoving-return-value"></a>
<a name="entry-api-uo-ismoving-return-value"></a>
### Return value

Returns an integer. `1` indicates a step to another tile. `0` indicates standing still, turning in place, or waiting for route calculation.

The script editor supports `UO.IsMoving() == 1` and `UO.IsMoving() == true` for movement, and `UO.IsMoving() == 0` and `UO.IsMoving() == false` for standing still.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-ismoving-uo-ismoving-behavior"></a>
<a name="entry-api-uo-ismoving-behavior"></a>
### Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-ismoving-uo-ismoving-standalone-c-scripts"></a>
<a name="entry-api-uo-ismoving-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-ismoving-uo-ismoving-simple-example"></a>
<a name="entry-api-uo-ismoving-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.IsMoving();
UO.Print("IsMoving: " + Convert.ToString(result));
```

<a name="entry-api-uo-ismoving-uo-ismoving-1-check-your-own-state---direct-script"></a>
<a name="entry-api-uo-ismoving-1-check-your-own-state---direct-script"></a>
#### 1. Check your own state - direct script

**Parameters and execution flow:**

- Empty parentheses read self. active — number 1 or 0; The message text serves as an example of branch processing.
- Returns an integer. `1` indicates a step to another tile. `0` indicates standing still, turning in place, or waiting for route calculation.

```csharp
var active = UO.IsMoving();
if (Truth(active))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ismoving-uo-ismoving-2-checking-against-the-presence-of-a-character-is-a-function-of-the-script"></a>
<a name="entry-api-uo-ismoving-2-checking-against-the-presence-of-a-character-is-a-function-of-the-script"></a>
#### 2. Checking against the presence of a character is a function of the script

**Parameters and execution flow:**

- The command has no object argument: even after Exists(self), it only reads its own state.
- Exists(self) checks the player's load separately from the requested flag. The world can change between checks.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("self")))
    {
        var state = UO.IsMoving();
        UO.Print("State 1/0: " + Convert.ToString(state));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ismoving-uo-ismoving-3-notice-state-change-without-waiting-indefinitely---script-class"></a>
<a name="entry-api-uo-ismoving-3-notice-state-change-without-waiting-indefinitely---script-class"></a>
#### 3. Notice state change without waiting indefinitely - script class

**Parameters and execution flow:**

- The two calls without arguments read self; UO.Wait(500) - pause for half a second.
- Two flag snapshots are compared. Transitions between shots may be skipped; it is not a subscription to all server events.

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
        var before = UO.IsMoving();
        await Delay(500);
        var after = UO.IsMoving();
        if (Truth(before != after))
        {
            UO.Print("State changed from " + Convert.ToString(before) + " to " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ismoving-uo-ismoving-command-implementation"></a>
<a name="entry-api-uo-ismoving-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-ismoving-uo-ismoving-uoismoving--uoismoving"></a>
<a name="entry-api-uo-ismoving-uoismoving--uoismoving"></a>
#### `UO.IsMoving()` — `UO.IsMoving()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.IsMoving`](EN-Runtime-Helpers-3#helper-3926f7f50155d8c9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving`](EN-Runtime-Helpers-F#helper-f441b7694ce5c2a7): `bridge.IsMoving()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsMoving() => bridge.IsMoving();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-ismoving-uo-isrunning"></a>


<a name="entry-api-uo-isnpc-explicit"></a>

[Українська](UO-Commands-20#entry-api-uo-isnpc-explicit) · [Русский](RU-UO-Commands-20#entry-api-uo-isnpc-explicit) · [English](EN-UO-Commands-16#entry-api-uo-isnpc-explicit) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isnpc-explicit) · [Français](FR-UO-Commands-17#entry-api-uo-isnpc-explicit) · [Italiano](IT-UO-Commands-17#entry-api-uo-isnpc-explicit) · [Español](ES-UO-Commands-17#entry-api-uo-isnpc-explicit) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isnpc-explicit) · [日本語](JA-UO-Commands-18#entry-api-uo-isnpc-explicit) · [한국어](KO-UO-Commands-17#entry-api-uo-isnpc-explicit)

<a name="entry-api-uo-isnpc-explicit-uoisnpc"></a>
## UO.IsNPC

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-isnpc-explicit-c-signatures"></a>
### C# signatures

```csharp
int UO.IsNPC(object? objID);
```

Checks the loaded mobile against the explicitly transmitted serial.

<a name="entry-api-uo-isnpc-explicit-parameters"></a>
### Parameters

- `objID` — Mandatory serial/ID of a specific object: int, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not a graphic/type. Unspecified name resolves to 0; the command does not open any new target. Only IsNpc also has a no-argument form registered: self is used.

<a name="entry-api-uo-isnpc-explicit-return-value"></a>
### Return value

int 1 — loaded, not deleted mobile. int 0 — item, unknown serial or remote object. The name IsNPC does not mean "non-player character only": your own character and other players also give 1.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-isnpc-explicit-behavior"></a>
### Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After UO.Wait or other action, the object and its flags may change.
- The game manager treats IsNpc and IsNPC as variants of the same name; in the C# source code, use the exact spelling of the public form. This result cannot reliably distinguish the player from NPC; the rules for this distinction depend on the server.

In C# the name's characters are case-sensitive: UO.IsNPC requires an argument; the form UO.IsNpc() without arguments selects self. Both names are verified by mobile, including players, and not exclusively NPC.

<a name="entry-api-uo-isnpc-explicit-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-isnpc-explicit-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.IsNPC(UO.Self());
UO.Print("IsNPC: " + Convert.ToString(result));
```

<a name="entry-api-uo-isnpc-explicit-1-check-serial-of-your-own-character---direct-script"></a>
#### 1. Check serial of your own character - direct script

**Parameters and execution flow:**

- This C#-form requires an argument. Own character also gives 1; This is a mobile check, not exclusively NPC.

```csharp
int mobile = UO.IsNPC(UO.Self());
UO.Print($"Self is a loaded mobile: {mobile != 0}");
```

<a name="entry-api-uo-isnpc-explicit-2-select-loaded-target-before-reading-coordinates---script-function"></a>
#### 2. Select loaded target before reading coordinates - script function

**Parameters and execution flow:**

- Serial is taken from lasttarget. Coordinates are read only if there is a mobile known to the client.

```csharp
return  RunScenario();
 object? RunScenario()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.IsNPC(target) == 0)
        return false;
    UO.Print($"Mobile coordinates: {UO.GetX(target)}, {UO.GetY(target)}, {UO.GetZ(target)}");
    return true;
    return null;
}
```

<a name="entry-api-uo-isnpc-explicit-3-compare-character-and-backpack---scenario-class"></a>
#### 3. Compare Character and Backpack - Scenario Class

**Parameters and execution flow:**

- The character who enters the world is a mobile, and the backpack is an item. The result refers to the moment of local reading.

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
        int character = UO.IsNPC(UO.Self());
        int bag = UO.IsNPC(UO.Backpack());
        UO.Print($"Character mobile flag: {character}; backpack mobile flag: {bag}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isnpc-explicit-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-isnpc-explicit-uoisnpcobjid--uoisnpcany"></a>
#### `UO.IsNPC(objID)` — `UO.IsNPC(Any)`

**Parameters:** `objID` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-4#helper-4f9734a5644faf2e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`](EN-Runtime-Helpers-0#helper-00a76c3e63d68c20): `bridge.IsNpc(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "isnpc": return new InjectionValue(bridge.IsNpc(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isnpc"></a>

[Українська](UO-Commands-20#entry-api-uo-isnpc) · [Русский](RU-UO-Commands-20#entry-api-uo-isnpc) · [English](EN-UO-Commands-16#entry-api-uo-isnpc) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isnpc) · [Français](FR-UO-Commands-17#entry-api-uo-isnpc) · [Italiano](IT-UO-Commands-17#entry-api-uo-isnpc) · [Español](ES-UO-Commands-17#entry-api-uo-isnpc) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isnpc) · [日本語](JA-UO-Commands-18#entry-api-uo-isnpc) · [한국어](KO-UO-Commands-17#entry-api-uo-isnpc)

<a name="entry-api-uo-isnpc-uoisnpc"></a>
## UO.IsNpc

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-isnpc-c-signatures"></a>
### C# signatures

```csharp
int UO.IsNpc();
int UO.IsNpc(object? id);
int UO.IsNPC(object? objID);
```

<a name="entry-api-uo-isnpc-parameters"></a>
### Parameters

- `id` — Mandatory serial/ID of a specific object: int, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not a graphic/type. Unspecified name resolves to 0; the command does not open any new target. Only IsNpc also has a no-argument form registered: self is used.

<a name="entry-api-uo-isnpc-return-value"></a>
### Return value

int 1 — loaded, not deleted mobile. int 0 — item, unknown serial or remote object. The name IsNPC does not mean "non-player character only": your own character and other players also give 1.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-isnpc-behavior"></a>
### Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After UO.Wait or other action, the object and its flags may change.
- The game manager treats IsNpc and IsNPC as variants of the same name; in the C# source code, use the exact spelling of the public form. This result cannot reliably distinguish the player from NPC; the rules for this distinction depend on the server.

<a name="entry-api-uo-isnpc-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-isnpc-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.IsNpc();
UO.Print("IsNpc: " + Convert.ToString(result));
```

<a name="entry-api-uo-isnpc-1-test-your-own-character---direct-script"></a>
#### 1. Test your own character - direct script

**Parameters and execution flow:**

- The no-argument form selects self. The result 1/0 is not serial and does not distinguish NPC from the player.

```csharp
int mobile = UO.IsNpc();
if (mobile != 0) UO.Print("Self is a loaded mobile");
```

<a name="entry-api-uo-isnpc-2-distinguish-between-mobile-object-and-unknown-target---script-function"></a>
#### 2. Distinguish between mobile, object and unknown target - script function

**Parameters and execution flow:**

- Pre-select lasttarget. First, the loading of the object is checked; the classification of mobile does not determine its hostility.

```csharp
return  RunScenario();
 object? RunScenario()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.Exists(target) == 0)
        UO.Print("Target is not loaded");
    else
        UO.Print(UO.IsNpc(target) != 0 ? "Mobile: NPC or player" : "Loaded item");
    return null;
}
```

<a name="entry-api-uo-isnpc-3-read-hits-known-to-the-client-only-from-mobile---script-class"></a>
#### 3. Read hits known to the client only from mobile - script class

**Parameters and execution flow:**

- Other people's hits can be normalized by the server. The check does not ask for full status.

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
        string target = UO.GetSerial("lasttarget");
        if (UO.IsNpc(target) != 0)
            UO.Print($"Known hits: {UO.GetHP(target)}/{UO.GetMaxHP(target)}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isnpc-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-isnpc-uoisnpc--uoisnpc"></a>
#### `UO.IsNpc()` — `UO.IsNpc()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](EN-Runtime-Helpers-C#helper-cced734cec54aba1).
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](EN-Runtime-Helpers-1#helper-1c54dea33128cbd9): `IsNpc(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsNpc() => IsNpc(bridge.Self);
```

<a name="entry-api-uo-isnpc-uoisnpcid--uoisnpcinteger"></a>
#### `UO.IsNpc(id)` — `UO.IsNpc(Integer)`

**Parameters:** `id` (Integer/String)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](EN-Runtime-Helpers-1#helper-1c54dea33128cbd9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`](EN-Runtime-Helpers-0#helper-00a76c3e63d68c20): `bridge.IsNpc(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsNpc(int id) => bridge.IsNpc(id);
```

<a name="entry-api-uo-isnpc-uoisnpcid--uoisnpcstring"></a>
#### `UO.IsNpc(id)` — `UO.IsNpc(String)`

**Parameters:** `id` (Integer/String)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](EN-Runtime-Helpers-9#helper-98435102d41d37e9).
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](EN-Runtime-Helpers-1#helper-1c54dea33128cbd9): `IsNpc(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsNpc(string id) => IsNpc(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isobjectexists"></a>

[Українська](UO-Commands-20#entry-api-uo-isobjectexists) · [Русский](RU-UO-Commands-20#entry-api-uo-isobjectexists) · [English](EN-UO-Commands-16#entry-api-uo-isobjectexists) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isobjectexists) · [Français](FR-UO-Commands-17#entry-api-uo-isobjectexists) · [Italiano](IT-UO-Commands-17#entry-api-uo-isobjectexists) · [Español](ES-UO-Commands-17#entry-api-uo-isobjectexists) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isobjectexists) · [日本語](JA-UO-Commands-18#entry-api-uo-isobjectexists) · [한국어](KO-UO-Commands-17#entry-api-uo-isobjectexists)

<a name="entry-api-uo-isobjectexists-uoisobjectexists"></a>
## UO.IsObjectExists

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-isobjectexists-c-signatures"></a>
### C# signatures

```csharp
int UO.IsObjectExists(object? objID);
```

Checks the presence of a non-deleted object in the client's local world.

<a name="entry-api-uo-isobjectexists-parameters"></a>
### Parameters

- `objID` — Mandatory serial/ID of a specific object: int, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not a graphic/type. Unspecified name resolves to 0; the command does not open any new target.

<a name="entry-api-uo-isobjectexists-return-value"></a>
### Return value

int 1 - serial is now resolved into the loaded item or mobile. int 0 — the object is unknown to the client, deleted or the alias is not set. This is not a server response about the existence of an object: an item outside the visible area may exist on the server and give 0 here.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-isobjectexists-behavior"></a>
### Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After UO.Wait or other action, the object and its flags may change.

<a name="entry-api-uo-isobjectexists-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-isobjectexists-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.IsObjectExists("backpack");
UO.Print("IsObjectExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-isobjectexists-1-check-if-backpack-is-available---direct-script"></a>
#### 1. Check if backpack is available - direct script

**Parameters and execution flow:**

- Argument backpack is an alias serial of your own character’s backpack.
- 1 does not mean that the contents of the backpack have already been fully received or that it has been opened.

```csharp
var present = UO.IsObjectExists("backpack");
if (Truth(present))
{
    UO.Print("Backpack is loaded");
}
else
{
    UO.Print("Backpack is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isobjectexists-2-recheck-saved-serial---script-function"></a>
#### 2. Recheck saved serial - script function

**Parameters and execution flow:**

- target saves a specific serial. The new lasttarget value will not replace it.
- After the pause 500 ms, the object could have gone out of visibility, so the check is performed again.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    await Delay(500);
    if (Truth(UO.IsObjectExists(target)))
    {
        UO.Print(UO.GetName(target));
    }
    else
    {
        UO.Print("Saved target is no longer loaded");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isobjectexists-3-distinguish-id-formatting-from-object-presence---script-class"></a>
#### 3. Distinguish ID formatting from object presence - script class

**Parameters and execution flow:**

- GetSerial formats the number 1073746484 as 0x40001234 even if there is no object.
- Only the next check reports the presence of this serial in the current local world.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print("Serial: " + serial);
        var present = UO.IsObjectExists(serial);
        UO.Print("Present 1/0: " + Convert.ToString(present));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isobjectexists-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-isobjectexists-uoisobjectexistsobjid--uoisobjectexistsany"></a>
#### `UO.IsObjectExists(objID)` — `UO.IsObjectExists(Any)`

**Parameters:** `objID` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-7#helper-77c6b6b10f4b9960).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](EN-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "isobjectexists": return new InjectionValue(bridge.Exists(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isonline"></a>

[Українська](UO-Commands-20#entry-api-uo-isonline) · [Русский](RU-UO-Commands-20#entry-api-uo-isonline) · [English](EN-UO-Commands-16#entry-api-uo-isonline) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isonline) · [Français](FR-UO-Commands-17#entry-api-uo-isonline) · [Italiano](IT-UO-Commands-17#entry-api-uo-isonline) · [Español](ES-UO-Commands-17#entry-api-uo-isonline) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isonline) · [日本語](JA-UO-Commands-18#entry-api-uo-isonline) · [한국어](KO-UO-Commands-17#entry-api-uo-isonline)

<a name="entry-api-uo-isonline-uoisonline"></a>
## UO.IsOnline

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-isonline-c-signatures"></a>
### C# signatures

```csharp
int UO.IsOnline();
```

Checks if the current session is in the game world and if its game connection is open. Use before a character action or while waiting for entry.

<a name="entry-api-uo-isonline-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-isonline-return-value"></a>
### Return value

int. 1 - there is a player, a loaded card and an active game socket at the same time; otherwise 0. An open client window, a list of characters, or a TCP connection at the login stage does not mean 1. Numeric flag int: 1 (condition met), 0 (condition not met). This is a numeric flag: in C# check result != 0 or result == 0. Direct comparison of int with true/false and if (result) is not allowed.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-isonline-behavior"></a>
### Behavior

- There are no parameters: serial, type, character name and IP cannot be passed. UO.Online(), UO.Connected() and UO.IsOnline() check the same thing. This is the state of the given session owner, not another manager profile.
- The command only reads the local state. It does not send a ping, does not connect, does not pause, and does not check the availability of the Internet. After reading, the connection may change; 1 does not guarantee the success of the next action.
- UO.Wait takes milliseconds. Autopause when the connection is lost and manual pause delay the execution of examples: the timeout check will continue only after the pause is removed. These commands do not unpause themselves and do not enable auto-reconnect.

<a name="entry-api-uo-isonline-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-isonline-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.IsOnline();
UO.Print("IsOnline: " + Convert.ToString(result));
```

<a name="entry-api-uo-isonline-1-do-not-perform-the-game-skill-offline---direct-script"></a>
#### 1. Do not perform the game skill offline - direct script

**Parameters and execution flow:**

- false is equivalent to 0. return terminates Main to UseSkill. Hiding is the only parameter of UseSkill, the name of the skill. With 1 the script only asks to use the skill; the result depends on the state of the character and the server.
- The command only reads the local state. It does not send a ping, does not connect, does not pause, and does not check the availability of the Internet. After reading, the connection may change; 1 does not guarantee the success of the next action.

```csharp
if (Truth(Truth(UO.IsOnline()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isonline-2-request-connection-when-no-connection---script-function"></a>
#### 2. Request connection when no connection - script function

**Parameters and execution flow:**

- Comparison with 0 checks the current connection, not the auto-reconnect setting. Connect without arguments uses the saved settings and does not wait for the login to complete. Repeating a command during a login that has already started should not create a second session.
- The command only reads the local state. It does not send a ping, does not connect, does not pause, and does not check the availability of the Internet. After reading, the connection may change; 1 does not guarantee the success of the next action.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isonline-3-wait-for-world-to-be-ready-with-time-limit---scenario-class"></a>
#### 3. Wait for world to be ready with time limit - scenario class

**Parameters and execution flow:**

- WaitForWorld(timeoutMs) is a fully shown user-defined function, not a built-in command. 5000 — budget in ms, UO.Wait(50) — check interval. A negative value gives false; 0 only allows a ready-made world. Timer measures seconds, so the difference is multiplied by 1000. Autopause must be turned off in advance, otherwise Main exits. The function does not call Connect and does not cancel the started input when the time expires.
- The command only reads the local state. It does not send a ping, does not connect, does not pause, and does not check the availability of the Internet. After reading, the connection may change; 1 does not guarantee the success of the next action.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.IsOnline())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isonline-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-isonline-uoisonline--uoisonline"></a>
#### `UO.IsOnline()` — `UO.IsOnline()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.IsOnline`](EN-Runtime-Helpers-E#helper-e487a1d4bacc6e0f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](EN-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsOnline() => bridge.IsOnline();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isparalysed"></a>

[Українська](UO-Commands-20#entry-api-uo-isparalysed) · [Русский](RU-UO-Commands-20#entry-api-uo-isparalysed) · [English](EN-UO-Commands-16#entry-api-uo-isparalysed) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isparalysed) · [Français](FR-UO-Commands-17#entry-api-uo-isparalysed) · [Italiano](IT-UO-Commands-17#entry-api-uo-isparalysed) · [Español](ES-UO-Commands-17#entry-api-uo-isparalysed) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isparalysed) · [日本語](JA-UO-Commands-18#entry-api-uo-isparalysed) · [한국어](KO-UO-Commands-17#entry-api-uo-isparalysed)

<a name="entry-api-uo-isparalysed-uoisparalysed"></a>
## UO.IsParalysed

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-isparalysed-c-signatures"></a>
### C# signatures

```csharp
int UO.IsParalysed();
int UO.IsParalysed(object? value);
```

Checks the character's paralysis flag known to the client.

<a name="entry-api-uo-isparalysed-parameters"></a>
### Parameters

- `value` - Optional serial/ID mobile: number, hex string, self, lasttarget or other standard object name or AddObject name. This is not a graphic/type. Without an argument, self is used. Unknown name resolves to 0; target doesn't open.

<a name="entry-api-uo-isparalysed-return-value"></a>
### Return value

Numeric flag int: 1 (condition met) - loaded mobile has flag IsParalyzed; 0 (condition not met) - no flag, mobile unknown, deleted, or the object is an item. This is not a time of paralysis and does not guarantee the ability to move with a result of 0.

<a name="entry-api-uo-isparalysed-behavior"></a>
### Behavior

- Use Paralyzed to check the paralysis flag. The variants Is/Get, GetParalisa, Frozen and GetLocked read the same flag.
- The command only reads local data. It does not apply or remove paralysis, does not wait for it to end, and does not send an update request to the server.
- The result of this command is of type int: use if (value != 0) or if (value == 0). Direct comparisons with true/false and if (value) in C# are not allowed. The value preserves the meaning of the flag, not the quantity or ID.

<a name="entry-api-uo-isparalysed-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-isparalysed-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.IsParalysed();
UO.Print("IsParalysed: " + Convert.ToString(result));
```

<a name="entry-api-uo-isparalysed-1-test-yourself-via-true---direct-script"></a>
#### 1. Test yourself via true - direct script

**Parameters and execution flow:**

- Empty parentheses select self. state stores one snapshot of the flag; true — numeric constant 1.
- A false result does not rule out a wall, lack of stamina, or other reason for stopping.

```csharp
var state = UO.IsParalysed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isparalysed-2-check-selected-mobile---script-function"></a>
#### 2. Check selected mobile - script function

**Parameters and execution flow:**

- target stores the hex string serial of the last target. IsNpc checks that this is a loaded mobile, including players.
- The command with the argument reads target. She doesn't select a new character or change lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsParalysed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isparalysed-3-limited-wait-for-paralysis-to-be-removed---scenario-class"></a>
#### 3. Limited wait for paralysis to be removed - scenario class

**Parameters and execution flow:**

- No more than 10 pauses for 100 ms. Each call without an argument reads self again.
- After the loop, the presence of self is checked separately. This is an observation for about a second plus the execution of commands, and not a guaranteed removal of paralysis.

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
        var attempts = 0;
        while (Truth(Truth(UO.IsParalysed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.IsParalysed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isparalysed-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-isparalysed-uoisparalysed--uoisparalysed"></a>
#### `UO.IsParalysed()` — `UO.IsParalysed()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsParalysed]`](EN-Runtime-Helpers-A#helper-a91c321795602930).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](EN-Runtime-Helpers-1#helper-1fb103c9689c01b3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](EN-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](EN-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isparalysed-uoisparalysedvalue--uoisparalysedany"></a>
#### `UO.IsParalysed(value)` — `UO.IsParalysed(Any)`

**Parameters:** `value` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsParalysed]`](EN-Runtime-Helpers-A#helper-a91c321795602930).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](EN-Runtime-Helpers-B#helper-bcd8eec7928b096b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](EN-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](EN-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isparalyzed"></a>

[Українська](UO-Commands-20#entry-api-uo-isparalyzed) · [Русский](RU-UO-Commands-20#entry-api-uo-isparalyzed) · [English](EN-UO-Commands-16#entry-api-uo-isparalyzed) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isparalyzed) · [Français](FR-UO-Commands-17#entry-api-uo-isparalyzed) · [Italiano](IT-UO-Commands-17#entry-api-uo-isparalyzed) · [Español](ES-UO-Commands-17#entry-api-uo-isparalyzed) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isparalyzed) · [日本語](JA-UO-Commands-18#entry-api-uo-isparalyzed) · [한국어](KO-UO-Commands-17#entry-api-uo-isparalyzed)

<a name="entry-api-uo-isparalyzed-uoisparalyzed"></a>
## UO.IsParalyzed

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-isparalyzed-c-signatures"></a>
### C# signatures

```csharp
int UO.IsParalyzed();
int UO.IsParalyzed(object? objID);
```

Checks the character's paralysis flag known to the client.

<a name="entry-api-uo-isparalyzed-parameters"></a>
### Parameters

- `objID` - Optional serial/ID mobile: number, hex string, self, lasttarget or other standard object name or AddObject name. This is not a graphic/type. Without an argument, self is used. Unknown name resolves to 0; target doesn't open.

<a name="entry-api-uo-isparalyzed-return-value"></a>
### Return value

Numeric flag int: 1 (condition met) - loaded mobile has flag IsParalyzed; 0 (condition not met) - no flag, mobile unknown, deleted, or the object is an item. This is not a time of paralysis and does not guarantee the ability to move with a result of 0.

<a name="entry-api-uo-isparalyzed-behavior"></a>
### Behavior

- Use Paralyzed to check the paralysis flag. The variants Is/Get, GetParalisa, Frozen and GetLocked read the same flag.
- The command only reads local data. It does not apply or remove paralysis, does not wait for it to end, and does not send an update request to the server.
- The result of this command is of type int: use if (value != 0) or if (value == 0). Direct comparisons with true/false and if (value) in C# are not allowed. The value preserves the meaning of the flag, not the quantity or ID.

<a name="entry-api-uo-isparalyzed-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-isparalyzed-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.IsParalyzed();
UO.Print("IsParalyzed: " + Convert.ToString(result));
```

<a name="entry-api-uo-isparalyzed-1-test-yourself-via-true---direct-script"></a>
#### 1. Test yourself via true - direct script

**Parameters and execution flow:**

- Empty parentheses select self. state stores one snapshot of the flag; true — numeric constant 1.
- A false result does not rule out a wall, lack of stamina, or other reason for stopping.

```csharp
var state = UO.IsParalyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isparalyzed-2-check-selected-mobile---script-function"></a>
#### 2. Check selected mobile - script function

**Parameters and execution flow:**

- target stores the hex string serial of the last target. IsNpc checks that this is a loaded mobile, including players.
- The command with the argument reads target. She doesn't select a new character or change lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsParalyzed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isparalyzed-3-limited-wait-for-paralysis-to-be-removed---scenario-class"></a>
#### 3. Limited wait for paralysis to be removed - scenario class

**Parameters and execution flow:**

- No more than 10 pauses for 100 ms. Each call without an argument reads self again.
- After the loop, the presence of self is checked separately. This is an observation for about a second plus the execution of commands, and not a guaranteed removal of paralysis.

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
        var attempts = 0;
        while (Truth(Truth(UO.IsParalyzed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.IsParalyzed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isparalyzed-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-isparalyzed-uoisparalyzed--uoisparalyzed"></a>
#### `UO.IsParalyzed()` — `UO.IsParalyzed()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsParalyzed]`](EN-Runtime-Helpers-1#helper-17490af25722c9a0).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](EN-Runtime-Helpers-B#helper-b3451cd307baea21).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](EN-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](EN-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isparalyzed-uoisparalyzedobjid--uoisparalyzedany"></a>
#### `UO.IsParalyzed(objID)` — `UO.IsParalyzed(Any)`

**Parameters:** `objID` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-F#helper-f92edbe70ba8eb0f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](EN-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "isparalyzed": return new InjectionValue(bridge.GetLocked(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ispoisoned"></a>

[Українська](UO-Commands-20#entry-api-uo-ispoisoned) · [Русский](RU-UO-Commands-20#entry-api-uo-ispoisoned) · [English](EN-UO-Commands-16#entry-api-uo-ispoisoned) · [Deutsch](DE-UO-Commands-17#entry-api-uo-ispoisoned) · [Français](FR-UO-Commands-17#entry-api-uo-ispoisoned) · [Italiano](IT-UO-Commands-17#entry-api-uo-ispoisoned) · [Español](ES-UO-Commands-17#entry-api-uo-ispoisoned) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-ispoisoned) · [日本語](JA-UO-Commands-18#entry-api-uo-ispoisoned) · [한국어](KO-UO-Commands-17#entry-api-uo-ispoisoned)

<a name="entry-api-uo-ispoisoned-uoispoisoned"></a>
## UO.IsPoisoned

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-ispoisoned-c-signatures"></a>
### C# signatures

```csharp
int UO.IsPoisoned();
dynamic UO.IsPoisoned(object? objID);
```

Checks the character's poisoning.

<a name="entry-api-uo-ispoisoned-parameters"></a>
### Parameters

- `objID` — Optional object in the forms shown: serial number/hex string, self, lasttarget, or registered name AddObject. This is not type. Without an argument, self is read. Unknown text in some forms causes a conversion error; check the name before calling.

<a name="entry-api-uo-ispoisoned-return-value"></a>
### Return value

Numeric flag int: 1 (condition met), 0 (condition not met). This is a numeric flag: in C# check result != 0 or result == 0. Direct comparison of int with true/false and if (result) is not allowed. 1 - mobile has IsPoisoned, 0 has no flag or mobile is missing. The degree of poison and the remaining time are not returned.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-ispoisoned-behavior"></a>
### Behavior

- Reads the local model: does not open target, does not request status, does not change the flag, and does not send the packet. A destroyed object is considered missing even before the entry is deleted from the dictionary.
- The result is a separate reading. The world can change between Exists and the next challenge; multiple queries do not form an atomic snapshot.
- For Poisoned/Flying, the protocol version is taken into account: up to 7.0.0.0 bit 0x04 means poison; starting with 7.0.0.0 it means flight and the poison is stored separately. Flight is not calculated from Z.

<a name="entry-api-uo-ispoisoned-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-ispoisoned-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.IsPoisoned();
UO.Print("IsPoisoned: " + Convert.ToString(result));
```

<a name="entry-api-uo-ispoisoned-1-check-your-own-state---direct-script"></a>
#### 1. Check your own state - direct script

**Parameters and execution flow:**

- Empty parentheses read self. active saves the result once; true and false define two branches. Print only displays an example message.

```csharp
var active = UO.IsPoisoned();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ispoisoned-2-selected-object-and-full-function-readstate---script-function"></a>
#### 2. Selected object and full function ReadState - script function

**Parameters and execution flow:**

- lasttarget - previously selected object. Exists checks for its presence. obj is the only parameter ReadState; the function returns the result of the command without modification. Its definition is included in the copied code.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.IsPoisoned(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ispoisoned-3-notice-a-change-in-half-a-second---script-class"></a>
#### 3. Notice a change in half a second - script class

**Parameters and execution flow:**

- Two calls without arguments read self, UO.Wait(500) sets 500 milliseconds. Two images are compared; intermediate transitions may be skipped. There is no endless waiting.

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
        var before = UO.IsPoisoned();
        await Delay(500);
        var after = UO.IsPoisoned();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ispoisoned-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-ispoisoned-uoispoisoned--uoispoisoned"></a>
#### `UO.IsPoisoned()` — `UO.IsPoisoned()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsPoisoned]`](EN-Runtime-Helpers-1#helper-18776c6d5ec0923c).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](EN-Runtime-Helpers-7#helper-77179be6b00a1085).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](EN-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Poisoned(serial)
```

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](EN-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-ispoisoned-uoispoisonedobjid--uoispoisonedany"></a>
#### `UO.IsPoisoned(objID)` — `UO.IsPoisoned(Any)`

**Parameters:** `objID` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-2#helper-26170c6b86d7e983).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](EN-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "ispoisoned": return new InjectionValue(bridge.Poisoned(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isrunning"></a>

<a name="entry-api-uo-isrunning-uoisrunning"></a>
## UO.IsRunning

[Українська](UO-Topic-movement#uo-isrunning) · [Русский](RU-UO-Topic-movement#uo-isrunning) · [English](EN-UO-Topic-movement#uo-isrunning) · [Deutsch](DE-UO-Topic-movement#uo-isrunning) · [Français](FR-UO-Topic-movement#uo-isrunning) · [Italiano](IT-UO-Topic-movement#uo-isrunning) · [Español](ES-UO-Topic-movement#uo-isrunning) · [繁體中文](ZH-TW-UO-Topic-movement#uo-isrunning) · [日本語](JA-UO-Topic-movement#uo-isrunning) · [한국어](KO-UO-Topic-movement#uo-isrunning)

<a name="entry-api-uo-isrunning-uo-isrunning-c-signatures"></a>
<a name="entry-api-uo-isrunning-c-signatures"></a>
### C# signatures

```csharp
int UO.IsRunning(object? objID);
```

Checks the running flag in the last known direction mobile.

<a name="entry-api-uo-isrunning-uo-isrunning-parameters"></a>
<a name="entry-api-uo-isrunning-parameters"></a>
### Parameters

- `objID` — Mandatory serial/ID of a specific object: int, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not a graphic/type. Unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass self.

<a name="entry-api-uo-isrunning-uo-isrunning-return-value"></a>
<a name="entry-api-uo-isrunning-return-value"></a>
### Return value

int 1 — the loaded mobile has the Direction.Running attribute. int 0 - the attribute is missing, the object is not mobile, unknown or deleted. The last running flag may be retained after stopping. This is not the activity of the route, not the speed or the number of steps remaining. To move self, also use Moving().

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-isrunning-uo-isrunning-behavior"></a>
<a name="entry-api-uo-isrunning-behavior"></a>
### Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After UO.Wait or other action, the object and its flags may change.
- The last running flag may be retained after stopping. This is not the activity of the route, not the speed or the number of steps remaining. To move self, also use Moving().

<a name="entry-api-uo-isrunning-uo-isrunning-standalone-c-scripts"></a>
<a name="entry-api-uo-isrunning-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-isrunning-uo-isrunning-simple-example"></a>
<a name="entry-api-uo-isrunning-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.IsRunning("self");
UO.Print("IsRunning: " + Convert.ToString(result));
```

<a name="entry-api-uo-isrunning-uo-isrunning-1-check-your-own-state---direct-script"></a>
<a name="entry-api-uo-isrunning-1-check-your-own-state---direct-script"></a>
#### 1. Check your own state - direct script

**Parameters and execution flow:**

- The self argument explicitly selects its character. state - 1/0 only.
- The last running flag may be retained after stopping. This is not the activity of the route, not the speed or the number of steps remaining. To move self, also use Moving().

```csharp
var state = UO.IsRunning("self");
var moving = UO.Moving();
UO.Print("Running flag: " + Convert.ToString(state));
UO.Print("Self movement active: " + Convert.ToString(moving));
```

<a name="entry-api-uo-isrunning-uo-isrunning-2-check-selected-mobile---script-function"></a>
<a name="entry-api-uo-isrunning-2-check-selected-mobile---script-function"></a>
#### 2. Check selected mobile - script function

**Parameters and execution flow:**

- IsNpc excludes subject and unknown object. target stores one serial, not a live link to a changing lasttarget.
- The result refers to the Direction.Running field. The data is updated only after the client receives the appropriate state.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsRunning(target);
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

<a name="entry-api-uo-isrunning-uo-isrunning-3-compare-state-before-and-after-pause---script-class"></a>
<a name="entry-api-uo-isrunning-3-compare-state-before-and-after-pause---script-class"></a>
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
            var before = UO.IsRunning(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsRunning(target);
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
<a name="entry-api-uo-isrunning-uo-isrunning-command-implementation"></a>
<a name="entry-api-uo-isrunning-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-isrunning-uo-isrunning-uoisrunningobjid--uoisrunningany"></a>
<a name="entry-api-uo-isrunning-uoisrunningobjid--uoisrunningany"></a>
#### `UO.IsRunning(objID)` — `UO.IsRunning(Any)`

**Parameters:** `objID` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-5#helper-5e617299a76d225d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](EN-Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "isrunning": return new InjectionValue(bridge.GetRun(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-isrunning-uo-laststepquseddoor"></a>


<a name="entry-api-uo-istrade"></a>

[Українська](UO-Commands-20#entry-api-uo-istrade) · [Русский](RU-UO-Commands-21#entry-api-uo-istrade) · [English](EN-UO-Commands-16#entry-api-uo-istrade) · [Deutsch](DE-UO-Commands-17#entry-api-uo-istrade) · [Français](FR-UO-Commands-17#entry-api-uo-istrade) · [Italiano](IT-UO-Commands-17#entry-api-uo-istrade) · [Español](ES-UO-Commands-17#entry-api-uo-istrade) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-istrade) · [日本語](JA-UO-Commands-19#entry-api-uo-istrade) · [한국어](KO-UO-Commands-18#entry-api-uo-istrade)

<a name="entry-api-uo-istrade-uoistrade"></a>
## UO.IsTrade

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-istrade-c-signatures"></a>
### C# signatures

```csharp
int UO.IsTrade();
```

Checks for an open secure exchange window.

<a name="entry-api-uo-istrade-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-istrade-return-value"></a>
### Return value

int: 1 (condition met) - there is an open exchange; 0 (condition not met) - no.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-istrade-behavior"></a>
### Behavior

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade number windows with 1; TradeContainer/TradeOpponent/TradeName and all forms of TradeCheck - from 0. This is an obvious compatibility of this client: external reference books for different engines use different reference points.
- Reading is performed on the game thread using live windows of the current world. Closed windows do not count. Read calls do not send packets and do not wait for a response. The order of UI can change when opening, closing and moving the window to the top; the number is not a permanent identifier.
- ConfirmTrade and its TradeCheck record send the packet only when consent changes. Someone else's consent is determined by the server. CancelTrade sends the cancellation once. 1/true is local state/processing and not a guarantee of completion of the exchange. Names and both agreements do not prove that the composition of the items has not changed.

<a name="entry-api-uo-istrade-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-istrade-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.IsTrade();
UO.Print("IsTrade: " + Convert.ToString(result));
```

<a name="entry-api-uo-istrade-1-direct-reading-or-action---direct-script"></a>
#### 1. Direct reading or action - direct script

**Parameters and execution flow:**

- The call is made once, the result is stored in value/result. 0 is the first index, 1 is the first number (see the syntax of this command). HEX shows numeric serial; Convert.ToString — number or string.

```csharp
var value = UO.IsTrade();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-istrade-2-other-script-and-options---script-function"></a>
#### 2. Other Script and Options - Script Function

**Parameters and execution flow:**

- before/after - two separate snapshots with an interval of 500 milliseconds. The pause does not wait for a specific exchange; Between readings the state may change several times.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.IsTrade();
    await Delay(500);
    var after = UO.IsTrade();
    UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-istrade-3-complete-helper-with-all-features---script-class"></a>
#### 3. Complete Helper with All Features - Script Class

**Parameters and execution flow:**

- The helper is given in full and is actually called from Main. Range/ID checks reduce the risk of error, but multiple calls are not atomic: the window can change between them. For action expectedPartner — saved serial character; this is not a review of the price or content of the exchange.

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
        var value = ReadTradeState();
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeState()
    {
        return UO.IsTrade();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-istrade-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-istrade-uoistrade--uoistrade"></a>
#### `UO.IsTrade()` — `UO.IsTrade()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-0#helper-0ccdc1949a57d12c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTrade`](EN-Runtime-Helpers-E#helper-eff247e972bae18d): `bridge.IsTrade()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "istrade": return new InjectionValue(bridge.IsTrade());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-istreetile"></a>

[Українська](UO-Commands-20#entry-api-uo-istreetile) · [Русский](RU-UO-Commands-21#entry-api-uo-istreetile) · [English](EN-UO-Commands-16#entry-api-uo-istreetile) · [Deutsch](DE-UO-Commands-17#entry-api-uo-istreetile) · [Français](FR-UO-Commands-17#entry-api-uo-istreetile) · [Italiano](IT-UO-Commands-17#entry-api-uo-istreetile) · [Español](ES-UO-Commands-17#entry-api-uo-istreetile) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-istreetile) · [日本語](JA-UO-Commands-19#entry-api-uo-istreetile) · [한국어](KO-UO-Commands-18#entry-api-uo-istreetile)

<a name="entry-api-uo-istreetile-uoistreetile"></a>
## UO.IsTreeTile

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-istreetile-c-signatures"></a>
### C# signatures

```csharp
int UO.IsTreeTile(object? x, object? y);
```

Checks the characteristics of a cell against local map data.

<a name="entry-api-uo-istreetile-parameters"></a>
### Parameters

- `x` — int X cells of the current card; world coordinate, not a screen pixel.
- `y` — int Y cells of the current card; world coordinate, not a screen pixel.

<a name="entry-api-uo-istreetile-return-value"></a>
### Return value

Numeric flag int: 1 — an object matching the condition was found; 0 - there is no such object or the cell/card is inaccessible.

<a name="entry-api-uo-istreetile-behavior"></a>
### Behavior

- AnyTileAt bypasses the TNext chain of the loaded cell. Condition IsTreeTile: Static/Multi recognized by StaticFilters.IsTree.
- The check describes local tiledata/filters. It does not promise the availability of a mined resource, cross-country ability, range or server permission for mining.

<a name="entry-api-uo-istreetile-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-istreetile-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.IsTreeTile(UO.GetX(), UO.GetY());
UO.Print("IsTreeTile: " + Convert.ToString(result));
```

<a name="entry-api-uo-istreetile-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Checks the characteristics of a cell against local map data.

```csharp
UO.Print(UO.IsTreeTile(UO.GetX(), UO.GetY()));
```

<a name="entry-api-uo-istreetile-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- AnyTileAt bypasses the TNext chain of the loaded cell. Condition IsTreeTile: Static/Multi recognized by StaticFilters.IsTree.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsTreeTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-istreetile-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The check describes local tiledata/filters. It does not promise the availability of a mined resource, cross-country ability, range or server permission for mining.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsTreeTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsTreeTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-istreetile-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-istreetile-uoistreetilex-y--uoistreetileanyany"></a>
#### `UO.IsTreeTile(x, y)` — `UO.IsTreeTile(Any,Any)`

**Parameters:** `x` (Any), `y` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.IsTreeTile`](EN-Runtime-Helpers-6#helper-6dcd41d0b81b99cc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTreeTile`](EN-Runtime-Helpers-8#helper-8578db0117182c4c): `bridge.IsTreeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsTreeTile(InjectionValue x, InjectionValue y) => bridge.IsTreeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-iswaittargetactive"></a>

[Українська](UO-Commands-20#entry-api-uo-iswaittargetactive) · [Русский](RU-UO-Commands-21#entry-api-uo-iswaittargetactive) · [English](EN-UO-Commands-16#entry-api-uo-iswaittargetactive) · [Deutsch](DE-UO-Commands-17#entry-api-uo-iswaittargetactive) · [Français](FR-UO-Commands-18#entry-api-uo-iswaittargetactive) · [Italiano](IT-UO-Commands-17#entry-api-uo-iswaittargetactive) · [Español](ES-UO-Commands-17#entry-api-uo-iswaittargetactive) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-iswaittargetactive) · [日本語](JA-UO-Commands-19#entry-api-uo-iswaittargetactive) · [한국어](KO-UO-Commands-18#entry-api-uo-iswaittargetactive)

<a name="entry-api-uo-iswaittargetactive-uoiswaittargetactive"></a>
## UO.IsWaitTargetActive

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-iswaittargetactive-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.IsWaitTargetActive();
```

Checks whether prepared responses remain in the target queue.

<a name="entry-api-uo-iswaittargetactive-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-iswaittargetactive-return-value"></a>
### Return value

int 1 - there is an uncanceled deferred target of an object, tile or cancellation of the next sight; 0 - queue is empty. It's not having an open cursor; for the cursor use TargetPresent/Targeting.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-iswaittargetactive-behavior"></a>
### Behavior

- The entire client's queue is read. If several procedures are running simultaneously, the responses of each of them are taken into account.
- Zero only means there is no response pending. It does not confirm the successful use of a skill or spell on the server.

<a name="entry-api-uo-iswaittargetactive-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-iswaittargetactive-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.IsWaitTargetActive();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-iswaittargetactive-1-check-preparation---direct-script"></a>
#### 1. Check preparation - direct script

**Parameters and execution flow:**

- After WaitTargetSelf and before the server target 1 is expected.
- CancelWaitTarget clears the queue; the next test gives 0.

```csharp
UO.WaitTargetSelf();
UO.Print(Convert.ToString(UO.IsWaitTargetActive()));
UO.CancelWaitTarget();
```

<a name="entry-api-uo-iswaittargetactive-2-boundedly-wait-for-response-to-be-spent---script-function"></a>
#### 2. Boundedly wait for response to be spent - script function

**Parameters and execution flow:**

- The check has no parameters. UO.Wait=50 ms, maximum 20 expectations.
- If the answer remains, it is cancelled. Add a check for the result of the server action separately.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.IsWaitTargetActive()) && Truth(attempts < 20))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    if (Truth(UO.IsWaitTargetActive()))
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iswaittargetactive-3-show-difference-between-queue-and-sight---script-class"></a>
#### 3. Show difference between queue and sight - script class

**Parameters and execution flow:**

- The first line shows the deferred responses, the second - the state of the sight.
- A queue without a cursor and a cursor without a queue are possible; these values ​​are not interchangeable.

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
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        UO.Print("Cursor: " + Convert.ToString(UO.TargetPresent()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-iswaittargetactive-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-iswaittargetactive-uoiswaittargetactive--uoiswaittargetactive"></a>
#### `UO.IsWaitTargetActive()` — `UO.IsWaitTargetActive()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-7#helper-78ff6b4281589647).
- [`InjectionScript.Runtime.InjectionApiUO.Waiting`](EN-Runtime-Helpers-E#helper-e1bada92fcb5c152): `Waiting()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "iswaittargetactive": return new InjectionValue(Waiting());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-iswarmode"></a>

[Українська](UO-Commands-21#entry-api-uo-iswarmode) · [Русский](RU-UO-Commands-21#entry-api-uo-iswarmode) · [English](EN-UO-Commands-16#entry-api-uo-iswarmode) · [Deutsch](DE-UO-Commands-17#entry-api-uo-iswarmode) · [Français](FR-UO-Commands-18#entry-api-uo-iswarmode) · [Italiano](IT-UO-Commands-17#entry-api-uo-iswarmode) · [Español](ES-UO-Commands-17#entry-api-uo-iswarmode) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-iswarmode) · [日本語](JA-UO-Commands-19#entry-api-uo-iswarmode) · [한국어](KO-UO-Commands-18#entry-api-uo-iswarmode)

<a name="entry-api-uo-iswarmode-uoiswarmode"></a>
## UO.IsWarMode

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-iswarmode-c-signatures"></a>
### C# signatures

```csharp
int UO.IsWarMode(object? objID);
```

Checks mobile's fighting stance.

<a name="entry-api-uo-iswarmode-parameters"></a>
### Parameters

- `objID` — Mandatory serial/ID of a specific object: int, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not a graphic/type. Unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass self.

<a name="entry-api-uo-iswarmode-return-value"></a>
### Return value

int 1 — the loaded mobile has the attribute InWarMode. int 0 - the attribute is missing, the object is not mobile, unknown or deleted. Doesn't tell you who the character is attacking or turn on combat mode. Reading the foreign mode is limited to the data received from the server.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-iswarmode-behavior"></a>
### Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After UO.Wait or other action, the object and its flags may change.
- Doesn't tell you who the character is attacking or turn on combat mode. Reading the foreign mode is limited to the data received from the server.

<a name="entry-api-uo-iswarmode-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-iswarmode-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.IsWarMode("self");
UO.Print("IsWarMode: " + Convert.ToString(result));
```

<a name="entry-api-uo-iswarmode-1-check-your-own-state---direct-script"></a>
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

<a name="entry-api-uo-iswarmode-2-check-selected-mobile---script-function"></a>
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

<a name="entry-api-uo-iswarmode-3-compare-state-before-and-after-pause---script-class"></a>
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
<a name="entry-api-uo-iswarmode-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-iswarmode-uoiswarmodeobjid--uoiswarmodeany"></a>
#### `UO.IsWarMode(objID)` — `UO.IsWarMode(Any)`

**Parameters:** `objID` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-9#helper-9a336a317d3ff622).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWarMode`](EN-Runtime-Helpers-8#helper-873267b0dfd86703): `bridge.IsWarMode(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](EN-Runtime-Helpers-2#helper-2663962ee080d5f2): `WarMode()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "iswarmode": return new InjectionValue(arguments.Length > 0 ? bridge.IsWarMode(Arg(0)) : WarMode());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-iswatertile"></a>

[Українська](UO-Commands-21#entry-api-uo-iswatertile) · [Русский](RU-UO-Commands-21#entry-api-uo-iswatertile) · [English](EN-UO-Commands-16#entry-api-uo-iswatertile) · [Deutsch](DE-UO-Commands-17#entry-api-uo-iswatertile) · [Français](FR-UO-Commands-18#entry-api-uo-iswatertile) · [Italiano](IT-UO-Commands-17#entry-api-uo-iswatertile) · [Español](ES-UO-Commands-17#entry-api-uo-iswatertile) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-iswatertile) · [日本語](JA-UO-Commands-19#entry-api-uo-iswatertile) · [한국어](KO-UO-Commands-18#entry-api-uo-iswatertile)

<a name="entry-api-uo-iswatertile-uoiswatertile"></a>
## UO.IsWaterTile

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-iswatertile-c-signatures"></a>
### C# signatures

```csharp
int UO.IsWaterTile(object? x, object? y);
```

Checks the characteristics of a cell against local map data.

<a name="entry-api-uo-iswatertile-parameters"></a>
### Parameters

- `x` — int X cells of the current card; world coordinate, not a screen pixel.
- `y` — int Y cells of the current card; world coordinate, not a screen pixel.

<a name="entry-api-uo-iswatertile-return-value"></a>
### Return value

Numeric flag int: 1 — an object matching the condition was found; 0 - there is no such object or the cell/card is inaccessible.

<a name="entry-api-uo-iswatertile-behavior"></a>
### Behavior

- AnyTileAt bypasses the TNext chain of the loaded cell. Condition IsWaterTile: Land with TileData.IsWet or an object with a valid static graphic and flag IsWet.
- The check describes local tiledata/filters. It does not promise the availability of a mined resource, cross-country ability, range or server permission for mining.

<a name="entry-api-uo-iswatertile-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-iswatertile-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.IsWaterTile(UO.GetX(), UO.GetY());
UO.Print("IsWaterTile: " + Convert.ToString(result));
```

<a name="entry-api-uo-iswatertile-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Checks the characteristics of a cell against local map data.

```csharp
UO.Print(UO.IsWaterTile(UO.GetX(), UO.GetY()));
```

<a name="entry-api-uo-iswatertile-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- AnyTileAt bypasses the TNext chain of the loaded cell. Condition IsWaterTile: Land with TileData.IsWet or an object with a valid static graphic and flag IsWet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsWaterTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iswatertile-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The check describes local tiledata/filters. It does not promise the availability of a mined resource, cross-country ability, range or server permission for mining.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsWaterTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsWaterTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-iswatertile-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-iswatertile-uoiswatertilex-y--uoiswatertileanyany"></a>
#### `UO.IsWaterTile(x, y)` — `UO.IsWaterTile(Any,Any)`

**Parameters:** `x` (Any), `y` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.IsWaterTile`](EN-Runtime-Helpers-1#helper-174e3f1711c255a3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWaterTile`](EN-Runtime-Helpers-7#helper-7c40fe2ad071ff48): `bridge.IsWaterTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsWaterTile(InjectionValue x, InjectionValue y) => bridge.IsWaterTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isworldcellpassable"></a>

[Українська](UO-Commands-21#entry-api-uo-isworldcellpassable) · [Русский](RU-UO-Commands-21#entry-api-uo-isworldcellpassable) · [English](EN-UO-Commands-16#entry-api-uo-isworldcellpassable) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isworldcellpassable) · [Français](FR-UO-Commands-18#entry-api-uo-isworldcellpassable) · [Italiano](IT-UO-Commands-17#entry-api-uo-isworldcellpassable) · [Español](ES-UO-Commands-17#entry-api-uo-isworldcellpassable) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isworldcellpassable) · [日本語](JA-UO-Commands-19#entry-api-uo-isworldcellpassable) · [한국어](KO-UO-Commands-18#entry-api-uo-isworldcellpassable)

<a name="entry-api-uo-isworldcellpassable-uoisworldcellpassable"></a>
## UO.IsWorldCellPassable

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-isworldcellpassable-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.IsWorldCellPassable(object? currX, object? currY, object? currZ, object? destX, object? destY, object? destZ, object? worldNum);
```

Checks one transition to an adjacent world cell and returns the passable flag along with the height.

<a name="entry-api-uo-isworldcellpassable-parameters"></a>
### Parameters

- `currX` — Mandatory world X coordinate of the source cell. Integer 0..65535 within the loaded map; this is not a gump coordinate.
- `currY` — Mandatory world Y coordinate of the source cell. Integer 0..65535 within the loaded map; this is not a gump coordinate.
- `currZ` — Mandatory initial height −128..127. This is the height of the world, not the floor number. Invalid height is rejected and not trimmed.
- `destX` — Mandatory world X coordinate of the target cell. Integer 0..65535 within the loaded map; this is not a gump coordinate.
- `destY` — Mandatory world Y coordinate of the target cell. Integer 0..65535 within the loaded map; this is not a gump coordinate.
- `destZ` — Mandatory input spare Z, usually CurrZ. This is not a var: the variable does not change and does not set the required floor. Read the calculated height from the result [1]. This bridge always returns its height; the argument is needed for compatibility with the Pascal form.
- `worldNum` — Mandatory map number: UO.WorldNum(). Only the current map with known dimensions is checked; The other map won't load.

<a name="entry-api-uo-isworldcellpassable-return-value"></a>
### Return value

Array of two int: [0] - passability, 1 (condition met), 0 (condition not met); [1] - calculated Z. Only the first element is logical. The array itself cannot be compared to true. Height 0/negative is acceptable; for [0]=0 the height does not prove reachability. Rejecting arguments returns [0, CurrZ].

<a name="entry-api-uo-isworldcellpassable-behavior"></a>
### Behavior

- No movement, doors opening, crosshairs or network packets. The existing local geometry is read; the server may later reject the step. Two requests may see different states.
- The adjacent cell is accepted (the X/Y difference is no more than 1). A more distant target, going beyond the map, absence of a character/card and IsDestroyed give a refusal before calculation. For a complete route, use GetPathArray.
- The same valid X/Y gives [1, CurrZ] without collision checking: no step needed. This is not a test of the ability to escape from the cage. The character's condition and current Pathfinder rules affect the adjacent step; without loaded geometry it may be rejected.

<a name="entry-api-uo-isworldcellpassable-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-isworldcellpassable-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.IsWorldCellPassable(UO.GetX(), UO.GetY(), UO.GetZ(), UO.GetX() + 1, UO.GetY(), UO.GetZ(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-isworldcellpassable-1-check-the-cell-to-the-east---direct-script"></a>
#### 1. Check the cell to the east - direct script

**Parameters and execution flow:**

- x/y/z is the starting position, x+1/y is the adjacent cell, the sixth parameter z is the spare Z, the last one is the current card. result[0] is checked before using result[1].

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var result = UO.IsWorldCellPassable(x,y,z,x+1,y,z,UO.WorldNum());
if (Truth(Truth(result[0]) == true))
{
    UO.Print("Passable, Z=" + Convert.ToString(result[1]));
}
else
{
    UO.Print("Blocked");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isworldcellpassable-2-read-z-without-changing-input-argument---script-function"></a>
#### 2. Read Z without changing input argument - script function

**Parameters and execution flow:**

- proposedZ remains 0 after calling. targetZ is taken from result[1], not from the argument. On failure, the example makes no inferences about height.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var proposedZ = 0;
    var result = UO.IsWorldCellPassable(x, y, z, x, y + 1, proposedZ, UO.WorldNum());
    if (Truth(result[0] == 1))
    {
        var targetZ = result[1];
        UO.Print("Input=" + Convert.ToString(proposedZ) + "; result=" + Convert.ToString(targetZ));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isworldcellpassable-3-full-function-iscellopen---script-class"></a>
#### 3. Full function IsCellOpen - script class

**Parameters and execution flow:**

- The full helper below Main accepts source X/Y/Z, target X/Y and map. It adds the required sixth argument and returns only the int 1/0, not an array. Therefore, the result IsCellOpen can be compared with true. The code does not move the character.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var openCell = IsCellOpen(x, y, UO.GetZ(), x + 1, y + 1, UO.WorldNum());
        if (Truth(Truth(openCell) == true))
        {
            UO.Print("Diagonal cell is locally passable");
        }

        return null;
    }

    dynamic IsCellOpen(dynamic x, dynamic y, dynamic z, dynamic toX, dynamic toY, dynamic map)
    {
        var cellResult = UO.IsWorldCellPassable(x, y, z, toX, toY, z, map);
        if (Truth(ArrayLength(cellResult) != 2))
        {
            return 0;
        }

        return cellResult[0];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isworldcellpassable-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-isworldcellpassable-uoisworldcellpassablecurrx-curry-currz-destx-desty-destz-worldnum--uoisworldcellpassableanyanyanyanyanyanyany"></a>
#### `UO.IsWorldCellPassable(currX, currY, currZ, destX, destY, destZ, worldNum)` — `UO.IsWorldCellPassable(Any,Any,Any,Any,Any,Any,Any)`

**Parameters:** `currX` (Any), `currY` (Any), `currZ` (Any), `destX` (Any), `destY` (Any), `destZ` (Any), `worldNum` (Any)

**Result:** `dynamic` / `Array`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-A#helper-a658a6365e8b74ee).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(5)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep`](EN-Runtime-Helpers-3#helper-3c55a22e7586f433): `bridge.CheckWorldStep(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(6))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "isworldcellpassable":

                {

                    int destinationZFallback = Arg(5);

                    int[] step = bridge.CheckWorldStep(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(6));

                    int passable = step.Length > 0 ? step[0] : 0;

                    int destinationZ = step.Length > 1 ? step[1] : destinationZFallback;

                    return new InjectionValue(new[] { new InjectionValue(passable), new InjectionValue(destinationZ) });

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isyellowhits"></a>

[Українська](UO-Commands-21#entry-api-uo-isyellowhits) · [Русский](RU-UO-Commands-21#entry-api-uo-isyellowhits) · [English](EN-UO-Commands-16#entry-api-uo-isyellowhits) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isyellowhits) · [Français](FR-UO-Commands-18#entry-api-uo-isyellowhits) · [Italiano](IT-UO-Commands-17#entry-api-uo-isyellowhits) · [Español](ES-UO-Commands-17#entry-api-uo-isyellowhits) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isyellowhits) · [日本語](JA-UO-Commands-19#entry-api-uo-isyellowhits) · [한국어](KO-UO-Commands-18#entry-api-uo-isyellowhits)

<a name="entry-api-uo-isyellowhits-uoisyellowhits"></a>
## UO.IsYellowHits

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-isyellowhits-c-signatures"></a>
### C# signatures

```csharp
int UO.IsYellowHits(object? objID);
```

Checks the yellow health bar flag mobile.

<a name="entry-api-uo-isyellowhits-parameters"></a>
### Parameters

- `objID` — Mandatory serial/ID of a specific object: int, hex-string or alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse or name AddObject. This is not a graphic/type. Unspecified name resolves to 0; the command does not open any new target. The argument is required; for yourself, pass self.

<a name="entry-api-uo-isyellowhits-return-value"></a>
### Return value

int 1 — the loaded mobile has the attribute IsYellowHits. int 0 - the attribute is missing, the object is not mobile, unknown or deleted. This is a server/compatible flag, not a theme color IDE or a quantity HP. The absence of a flag does not prove vulnerability: the server may indicate protection differently.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-isyellowhits-behavior"></a>
### Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After UO.Wait or other action, the object and its flags may change.
- This is a server/compatible flag, not the theme color IDE or the quantity HP. The absence of a flag does not prove vulnerability: the server may indicate protection differently.

<a name="entry-api-uo-isyellowhits-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-isyellowhits-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.IsYellowHits("self");
UO.Print("IsYellowHits: " + Convert.ToString(result));
```

<a name="entry-api-uo-isyellowhits-1-check-your-own-state---direct-script"></a>
#### 1. Check your own state - direct script

**Parameters and execution flow:**

- The self argument explicitly selects its character. state - 1/0 only.
- This is a server/compatible flag, not the theme color IDE or the quantity HP. The absence of a flag does not prove vulnerability: the server may indicate protection differently.

```csharp
var state = UO.IsYellowHits("self");
var hp = UO.GetHP("self");
UO.Print("Yellow flag: " + Convert.ToString(state));
UO.Print("Known HP: " + Convert.ToString(hp));
```

<a name="entry-api-uo-isyellowhits-2-check-selected-mobile---script-function"></a>
#### 2. Check selected mobile - script function

**Parameters and execution flow:**

- IsNpc excludes subject and unknown object. target stores one serial, not a live link to a changing lasttarget.
- The result refers to the field IsYellowHits. The data is updated only after the client receives the appropriate state.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsYellowHits(target);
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

<a name="entry-api-uo-isyellowhits-3-compare-state-before-and-after-pause---script-class"></a>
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
            var before = UO.IsYellowHits(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsYellowHits(target);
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
<a name="entry-api-uo-isyellowhits-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-isyellowhits-uoisyellowhitsobjid--uoisyellowhitsany"></a>
#### `UO.IsYellowHits(objID)` — `UO.IsYellowHits(Any)`

**Parameters:** `objID` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-9#helper-91ca3b3a37424af8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetYellowBar`](EN-Runtime-Helpers-4#helper-4df1b57a54e32332): `bridge.GetYellowBar(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "isyellowhits": return new InjectionValue(bridge.GetYellowBar(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-journal"></a>

[Українська](UO-Commands-21#entry-api-uo-journal) · [Русский](RU-UO-Commands-21#entry-api-uo-journal) · [English](EN-UO-Commands-16#entry-api-uo-journal) · [Deutsch](DE-UO-Commands-17#entry-api-uo-journal) · [Français](FR-UO-Commands-18#entry-api-uo-journal) · [Italiano](IT-UO-Commands-17#entry-api-uo-journal) · [Español](ES-UO-Commands-17#entry-api-uo-journal) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-journal) · [日本語](JA-UO-Commands-19#entry-api-uo-journal) · [한국어](KO-UO-Commands-18#entry-api-uo-journal)

<a name="entry-api-uo-journal-uojournal"></a>
## UO.Journal

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-journal-c-signatures"></a>
### C# signatures

```csharp
string UO.Journal(object? index);
```

Reads the text of a line at the current index and selects that entry for GetFoundedText/Line*.

<a name="entry-api-uo-journal-parameters"></a>
### Parameters

- `index` - Required int - current index: 0 means the newest row, 1 means the previous one. Indexes are shifted when messages arrive. This is not a serial, not a ID variant of the pattern, and not a positive result InJournal.

<a name="entry-api-uo-journal-return-value"></a>
### Return value

string — text of the line, or an empty line if the index is incorrect/the journal is empty. An existing row can also have empty text: after reading, LineIndex >= 0 confirms that the entry has been selected. It's not the number of lines.

<a name="entry-api-uo-journal-behavior"></a>
### Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of a single entry in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- Direct reading resets ID alternatives; GetFoundedTextID/FoundedParamId is followed by 0. Journal itself does not recalculate LineCount.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

<a name="entry-api-uo-journal-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-journal-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Journal(0);
UO.Print("Journal: " + Convert.ToString(result));
```

<a name="entry-api-uo-journal-1-the-last-line-and-its-author-is-a-direct-script"></a>
#### 1. The last line and its author is a direct script

**Parameters and execution flow:**

- 0 is the newest line. First, the text and author are read, then the result is displayed.
- Print can add a message; the saved text/author refers to the previously selected entry.

```csharp
var text = UO.Journal(0);
var author = UO.LineName();
UO.Print(author + ": " + text);
```

<a name="entry-api-uo-journal-2-the-previous-line-if-it-exists-is-a-script-function"></a>
#### 2. The previous line, if it exists, is a script function

**Parameters and execution flow:**

- 1 is the previous entry, HighJournal is the maximum available index.
- The log may change between calls. For data of a row already found, use GetFoundedText.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var text = UO.Journal(1);
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journal-3-distinguish-empty-text-from-no-string---script-class"></a>
#### 3. Distinguish empty text from no string - script class

**Parameters and execution flow:**

- LineIndex=-1 means the selected entry is missing/deleted. Len(text)=0 by itself does not mean this.
- Store the test result until the diagnostic output is added to the log.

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
        var text = UO.Journal(0);
        var index = UO.LineIndex();
        if (Truth(index < 0))
        {
            UO.Print("No record");
        }
        else
        {
            UO.Print("Text length: " + Convert.ToString(Len(text)));
        }

        return null;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-journal-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-journal-uojournalindex--uojournalany"></a>
#### `UO.Journal(index)` — `UO.Journal(Any)`

**Parameters:** `index` (Any/Integer)

**Result:** `string` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-3#helper-3168d49df456227a).
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](EN-Runtime-Helpers-0#helper-06acf6150c9a526d): `GetJournalText(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "journal": return new InjectionValue(GetJournalText(Arg(0)));
```

<a name="entry-api-uo-journal-uojournalindex--uojournalinteger"></a>
#### `UO.Journal(index)` — `UO.Journal(Integer)`

**Parameters:** `index` (Any/Integer)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](EN-Runtime-Helpers-0#helper-06acf6150c9a526d).
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](EN-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(ReadJournalSnapshot(index))`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadJournalSnapshot`](EN-Runtime-Helpers-F#helper-f57873b3e2886c31): `ReadJournalSnapshot(index)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetJournalText(int index)

        {

            SelectJournalEntry(ReadJournalSnapshot(index));

            return selectedJournalEntry?.Text ?? string.Empty;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-journalcolor"></a>

[Українська](UO-Commands-21#entry-api-uo-journalcolor) · [Русский](RU-UO-Commands-21#entry-api-uo-journalcolor) · [English](EN-UO-Commands-16#entry-api-uo-journalcolor) · [Deutsch](DE-UO-Commands-17#entry-api-uo-journalcolor) · [Français](FR-UO-Commands-18#entry-api-uo-journalcolor) · [Italiano](IT-UO-Commands-17#entry-api-uo-journalcolor) · [Español](ES-UO-Commands-17#entry-api-uo-journalcolor) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-journalcolor) · [日本語](JA-UO-Commands-19#entry-api-uo-journalcolor) · [한국어](KO-UO-Commands-18#entry-api-uo-journalcolor)

<a name="entry-api-uo-journalcolor-uojournalcolor"></a>
## UO.JournalColor

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-journalcolor-c-signatures"></a>
### C# signatures

```csharp
string UO.JournalColor(object? index);
```

Reads the hue field of a row at the current index without changing the selected entry.

<a name="entry-api-uo-journalcolor-parameters"></a>
### Parameters

- `index` - Required int - current index: 0 means the newest row, 1 means the previous one. Indexes are shifted when messages arrive. This is not a serial, not a ID variant of the pattern, and not a positive result InJournal.

<a name="entry-api-uo-journalcolor-return-value"></a>
### Return value

string — UO hue like 0x0044; if the index 0x0000 is incorrect. This is not RGB.

<a name="entry-api-uo-journalcolor-behavior"></a>
### Behavior

- Each call reads the current position. For consistent text and fields of the same record, first Journal(index), then GetFoundedText/Line*. Null values ​​may be real data.

<a name="entry-api-uo-journalcolor-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-journalcolor-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.JournalColor(0);
UO.Print("JournalColor: " + Convert.ToString(result));
```

<a name="entry-api-uo-journalcolor-1-new-record-field---direct-script"></a>
#### 1. New record field - direct script

**Parameters and execution flow:**

- 0 is the index of the new line. The presence of a buffer is checked.
- string — UO hue like 0x0044; if the index 0x0000 is incorrect. This is not RGB.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.JournalColor(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journalcolor-2-previous-record-field---script-function"></a>
#### 2. Previous Record Field - Script Function

**Parameters and execution flow:**

- 1 is the previous line, not serial=1.
- The entry GetFoundedText/Line* selected by the search is not changed.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.JournalColor(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journalcolor-3-save-value-before-next-action---script-class"></a>
#### 3. Save value before next action - Script Class

**Parameters and execution flow:**

- value copies the field at the time of the call. Waiting does not update the variable.
- To read the current line 0 again, call the command again; this may already be another entry.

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
        var value = UO.JournalColor(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-journalcolor-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-journalcolor-uojournalcolorindex--uojournalcolorinteger"></a>
#### `UO.JournalColor(index)` — `UO.JournalColor(Integer)`

**Parameters:** `index` (Integer)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalColor`](EN-Runtime-Helpers-8#helper-83a282b59164d61f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalColor`](EN-Runtime-Helpers-D#helper-d9a8be7a6f1f9354): `bridge.JournalColor(index)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string JournalColor(int index) => bridge.JournalColor(index);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-journalserial"></a>

[Українська](UO-Commands-21#entry-api-uo-journalserial) · [Русский](RU-UO-Commands-21#entry-api-uo-journalserial) · [English](EN-UO-Commands-16#entry-api-uo-journalserial) · [Deutsch](DE-UO-Commands-17#entry-api-uo-journalserial) · [Français](FR-UO-Commands-18#entry-api-uo-journalserial) · [Italiano](IT-UO-Commands-17#entry-api-uo-journalserial) · [Español](ES-UO-Commands-17#entry-api-uo-journalserial) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-journalserial) · [日本語](JA-UO-Commands-19#entry-api-uo-journalserial) · [한국어](KO-UO-Commands-18#entry-api-uo-journalserial)

<a name="entry-api-uo-journalserial-uojournalserial"></a>
## UO.JournalSerial

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-journalserial-c-signatures"></a>
### C# signatures

```csharp
string UO.JournalSerial(object? index);
```

Reads the serial field of a row at the current index without changing the selected entry.

<a name="entry-api-uo-journalserial-parameters"></a>
### Parameters

- `index` - Required int - current index: 0 means the newest row, 1 means the previous one. Indexes are shifted when messages arrive. This is not a serial, not a ID variant of the pattern, and not a positive result InJournal.

<a name="entry-api-uo-journalserial-return-value"></a>
### Return value

string — author's serial as 0x00001234; if the index 0x00000000 is incorrect.

<a name="entry-api-uo-journalserial-behavior"></a>
### Behavior

- Each call reads the current position. For consistent text and fields of the same record, first Journal(index), then GetFoundedText/Line*. Null values ​​may be real data.

<a name="entry-api-uo-journalserial-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-journalserial-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.JournalSerial(0);
UO.Print("JournalSerial: " + Convert.ToString(result));
```

<a name="entry-api-uo-journalserial-1-new-record-field---direct-script"></a>
#### 1. New record field - direct script

**Parameters and execution flow:**

- 0 is the index of the new line. The presence of a buffer is checked.
- string — author's serial as 0x00001234; if the index 0x00000000 is incorrect.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.JournalSerial(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journalserial-2-previous-record-field---script-function"></a>
#### 2. Previous Record Field - Script Function

**Parameters and execution flow:**

- 1 is the previous line, not serial=1.
- The entry GetFoundedText/Line* selected by the search is not changed.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.JournalSerial(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journalserial-3-save-value-before-next-action---script-class"></a>
#### 3. Save value before next action - Script Class

**Parameters and execution flow:**

- value copies the field at the time of the call. Waiting does not update the variable.
- To read the current line 0 again, call the command again; this may already be another entry.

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
        var value = UO.JournalSerial(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-journalserial-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-journalserial-uojournalserialindex--uojournalserialinteger"></a>
#### `UO.JournalSerial(index)` — `UO.JournalSerial(Integer)`

**Parameters:** `index` (Integer)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalSerial`](EN-Runtime-Helpers-1#helper-14f838d465e5408e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalSerial`](EN-Runtime-Helpers-D#helper-d1c5e4d2e9f5248f): `bridge.JournalSerial(index)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-journaltimer"></a>

[Українська](UO-Commands-21#entry-api-uo-journaltimer) · [Русский](RU-UO-Commands-21#entry-api-uo-journaltimer) · [English](EN-UO-Commands-16#entry-api-uo-journaltimer) · [Deutsch](DE-UO-Commands-17#entry-api-uo-journaltimer) · [Français](FR-UO-Commands-18#entry-api-uo-journaltimer) · [Italiano](IT-UO-Commands-17#entry-api-uo-journaltimer) · [Español](ES-UO-Commands-17#entry-api-uo-journaltimer) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-journaltimer) · [日本語](JA-UO-Commands-19#entry-api-uo-journaltimer) · [한국어](KO-UO-Commands-18#entry-api-uo-journaltimer)

<a name="entry-api-uo-journaltimer-uojournaltimer"></a>
## UO.JournalTimer

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-journaltimer-c-signatures"></a>
### C# signatures

```csharp
int UO.JournalTimer(object? index);
```

Reads the timestamp field of a row at the current index without changing the selected entry.

<a name="entry-api-uo-journaltimer-parameters"></a>
### Parameters

- `index` - Required int - current index: 0 means the newest row, 1 means the previous one. Indexes are shifted when messages arrive. This is not a serial, not a ID variant of the pattern, and not a positive result InJournal.

<a name="entry-api-uo-journaltimer-return-value"></a>
### Return value

int — record label in milliseconds from the start of runtime, compatible with Now(). 0 for recording before runtime; -1 for invalid index/time. This is not the age of the record or tenths of a second UO.Timer().

<a name="entry-api-uo-journaltimer-behavior"></a>
### Behavior

- Each call reads the current position. For consistent text and fields of the same record, first Journal(index), then GetFoundedText/Line*. Null values ​​may be real data.

<a name="entry-api-uo-journaltimer-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-journaltimer-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.JournalTimer(0);
UO.Print("JournalTimer: " + Convert.ToString(result));
```

<a name="entry-api-uo-journaltimer-1-new-record-field---direct-script"></a>
#### 1. New record field - direct script

**Parameters and execution flow:**

- 0 is the index of the new line. The presence of a buffer is checked.
- int — record label in milliseconds from the start of runtime, compatible with Now(). 0 for recording before runtime; -1 for invalid index/time. This is not the age of the record or tenths of a second UO.Timer().

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.JournalTimer(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journaltimer-2-previous-record-field---script-function"></a>
#### 2. Previous Record Field - Script Function

**Parameters and execution flow:**

- 1 is the previous line, not serial=1.
- The entry GetFoundedText/Line* selected by the search is not changed.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.JournalTimer(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journaltimer-3-save-value-before-next-action---script-class"></a>
#### 3. Save value before next action - Script Class

**Parameters and execution flow:**

- value copies the field at the time of the call. Waiting does not update the variable.
- To read the current line 0 again, call the command again; this may already be another entry.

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
        var value = UO.JournalTimer(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-journaltimer-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-journaltimer-uojournaltimerindex--uojournaltimerinteger"></a>
#### `UO.JournalTimer(index)` — `UO.JournalTimer(Integer)`

**Parameters:** `index` (Integer)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalTimer`](EN-Runtime-Helpers-0#helper-0c35a47d75a68f4f).
- [`InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`](EN-Runtime-Helpers-6#helper-6f9bab2b0df7c587): `JournalEntryTime(index)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int JournalTimer(int index) => JournalEntryTime(index);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-keepgumpopen"></a>

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen"></a>
<a name="entry-api-uo-keepgumpopen-uokeepgumpopen"></a>
## UO.KeepGumpOpen

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-keepgumpopen)

[Українська](UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen)

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-signatures"></a>
<a name="entry-api-uo-keepgumpopen-c-signatures"></a>
### C# signatures

```csharp
void UO.KeepGumpOpen();
void UO.KeepGumpOpen(object selector);
void UO.KeepGumpOpen(object selector, bool enabled);
```

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-purpose"></a>
<a name="entry-api-uo-keepgumpopen-purpose"></a>
### Purpose

keeping a game window open.

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-parameters"></a>
<a name="entry-api-uo-keepgumpopen-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `selector` | `object` | `"last"` selects the last server gump, or the last logical container if no server gump exists; `"all"` covers matching windows; a nonzero number selects a gump ID or container serial. An unknown window raises an error. |
| `enabled` | `bool` | `true` suppresses only client distance auto-close; `false` restores it. Omitting this argument uses `true`. |

`KeepGumpOpen()` = `KeepGumpOpen("last", true)`.

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-returns"></a>
<a name="entry-api-uo-keepgumpopen-return-value"></a>
### Return value

`void`.

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-ownership"></a>
<a name="entry-api-uo-keepgumpopen-ownership"></a>
### Ownership

The policy belongs to the game session and concrete server windows, not the graphical Profile. It survives script completion and UI detachment; the matching command, window closure or world reset removes it.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-behavior"></a>
<a name="entry-api-uo-keepgumpopen-actual-behavior"></a>
### Actual behavior

The logical session-window policy controls the real client distance-close checks. `all` also covers later matching windows; false for one window can act as an exception to all.

`GumpRetentionPolicy → PlayerMobile.CloseRangedGumps / SessionContainers / SessionServerGumps`.

Server closes, object deletion and explicit user closure remain authoritative. A retained window does not grant server actions or fresh contents beyond the server’s rules.

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-examples"></a>
<a name="entry-api-uo-keepgumpopen-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
UO.KeepGumpOpen("last", true);
UO.Print("The last server window is protected from local distance auto-close.");
```

```csharp
UO.KeepGumpOpen("all", true);
UO.Wait(2000);
UO.KeepGumpOpen("all", false);
UO.Print("Normal local distance auto-close is restored.");
```

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-chat"></a>
<a name="entry-api-uo-keepgumpopen-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,KeepGumpOpen last true
,KeepGumpOpen all false
,KeepGumpOpen 0x40001234 true
```

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-related"></a>
<a name="entry-api-uo-keepgumpopen-related-commands"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings)


<a name="entry-api-uo-keypress"></a>

[Українська](UO-Commands-21#entry-api-uo-keypress) · [Русский](RU-UO-Commands-21#entry-api-uo-keypress) · [English](EN-UO-Commands-16#entry-api-uo-keypress) · [Deutsch](DE-UO-Commands-17#entry-api-uo-keypress) · [Français](FR-UO-Commands-18#entry-api-uo-keypress) · [Italiano](IT-UO-Commands-17#entry-api-uo-keypress) · [Español](ES-UO-Commands-17#entry-api-uo-keypress) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-keypress) · [日本語](JA-UO-Commands-19#entry-api-uo-keypress) · [한국어](KO-UO-Commands-18#entry-api-uo-keypress)

<a name="entry-api-uo-keypress-uokeypress"></a>
## UO.KeyPress

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-keypress-c-signatures"></a>
### C# signatures

```csharp
void UO.KeyPress(object? key);
void UO.KeyPress(object? key, object? count);
void UO.KeyPress(object? key, object? count, object? delay);
```

Synthesizes one or more virtual-key presses.

<a name="entry-api-uo-keypress-parameters"></a>
### Parameters

- `key` - int virtual-key Windows, converted to byte. It is not a character string, nor is it a ID target.
- `count` — Optional number of repetitions, default 1. 0/negative - no pressing or waiting.
- `delay` - Optional pause of milliseconds after each press, including the last one; default is 105. Passed bridge.Wait without further restriction by this function.

<a name="entry-api-uo-keypress-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="entry-api-uo-keypress-behavior"></a>
### Behavior

- Press forwards all forms to KeyPress. KeyPress executes a loop count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge sends user32 keybd_event down/up.
- Requires open Graphics ClassicUO with input focus; otherwise RequireGameInput throws an error. The click processes the current interface/macro, the result of the server command is not returned.

<a name="entry-api-uo-keypress-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-keypress-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.KeyPress");
UO.KeyPress(0x70);
```

<a name="entry-api-uo-keypress-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Synthesizes one or more virtual-key presses.

```csharp
UO.KeyPress(0x70);
```

<a name="entry-api-uo-keypress-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Press forwards all forms to KeyPress. KeyPress executes a loop count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge sends user32 keybd_event down/up.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.KeyPress(0x70, 2, 250);
    return null;
}
```

<a name="entry-api-uo-keypress-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Requires open Graphics ClassicUO with input focus; otherwise RequireGameInput throws an error. The click processes the current interface/macro, the result of the server command is not returned.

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
        UO.KeyPress(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-keypress-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-keypress-uokeypresskey--uokeypressinteger"></a>
#### `UO.KeyPress(key)` — `UO.KeyPress(Integer)`

**Parameters:** `key` (Integer)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](EN-Runtime-Helpers-B#helper-bf13ca12b8aed727).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](EN-Runtime-Helpers-E#helper-e08ad21e0d20a63d): `KeyPress(key, 1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key) => KeyPress(key, 1);
```

<a name="entry-api-uo-keypress-uokeypresskey-count--uokeypressintegerinteger"></a>
#### `UO.KeyPress(key, count)` — `UO.KeyPress(Integer,Integer)`

**Parameters:** `key` (Integer), `count` (Integer)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](EN-Runtime-Helpers-E#helper-e08ad21e0d20a63d).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](EN-Runtime-Helpers-4#helper-40017d6d528c3ba6): `KeyPress(key, count, 105)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count) => KeyPress(key, count, 105);
```

<a name="entry-api-uo-keypress-uokeypresskey-count-delay--uokeypressintegerintegerinteger"></a>
#### `UO.KeyPress(key, count, delay)` — `UO.KeyPress(Integer,Integer,Integer)`

**Parameters:** `key` (Integer), `count` (Integer), `delay` (Integer)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](EN-Runtime-Helpers-4#helper-40017d6d528c3ba6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.KeyPress`](EN-Runtime-Helpers-F#helper-f2bbd82ff5829c85): `bridge.KeyPress(key)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](EN-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(delay)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count, int delay)

        {

            while (count > 0)

            {

                bridge.KeyPress(key);

                bridge.Wait(delay);

                count--;

            }

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lclick"></a>

[Українська](UO-Commands-21#entry-api-uo-lclick) · [Русский](RU-UO-Commands-21#entry-api-uo-lclick) · [English](EN-UO-Commands-16#entry-api-uo-lclick) · [Deutsch](DE-UO-Commands-17#entry-api-uo-lclick) · [Français](FR-UO-Commands-18#entry-api-uo-lclick) · [Italiano](IT-UO-Commands-17#entry-api-uo-lclick) · [Español](ES-UO-Commands-17#entry-api-uo-lclick) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lclick) · [日本語](JA-UO-Commands-19#entry-api-uo-lclick) · [한국어](KO-UO-Commands-18#entry-api-uo-lclick)

<a name="entry-api-uo-lclick-uolclick"></a>
## UO.LClick

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-lclick-c-signatures"></a>
### C# signatures

```csharp
void UO.LClick(object? x, object? y);
```

Synthesizes a single mouse click: left button.

<a name="entry-api-uo-lclick-parameters"></a>
### Parameters

- `x` — int X in ClassicUO window pixels, not world coordinate.
- `y` — int Y in ClassicUO window pixels, not world coordinate.

<a name="entry-api-uo-lclick-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="entry-api-uo-lclick-behavior"></a>
### Behavior

- Bridge calls WarpMouse(x,y), updates Mouse.Position and SDL_WarpMouseInWindow, then MouseButton down/up once. There is no pause between double clicks.
- Requires an open ClassicUO graphics window with input focus; otherwise RequireGameInput throws InvalidOperationException. user32 mouse_event is available on Windows. The button/object under the dot depends on the current interface.

<a name="entry-api-uo-lclick-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-lclick-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.LClick");
UO.LClick(100, 100);
```

<a name="entry-api-uo-lclick-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Synthesizes a single mouse click: left button.

```csharp
UO.LClick(100, 100);
```

<a name="entry-api-uo-lclick-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge calls WarpMouse(x,y), updates Mouse.Position and SDL_WarpMouseInWindow, then MouseButton down/up once. There is no pause between double clicks.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.LClick(x, y);
    return null;
}
```

<a name="entry-api-uo-lclick-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Requires an open ClassicUO graphics window with input focus; otherwise RequireGameInput throws InvalidOperationException. user32 mouse_event is available on Windows. The button/object under the dot depends on the current interface.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lclick-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-lclick-uolclickx-y--uolclickintegerinteger"></a>
#### `UO.LClick(x, y)` — `UO.LClick(Integer,Integer)`

**Parameters:** `x` (Integer), `y` (Integer)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.LClick`](EN-Runtime-Helpers-B#helper-b2a0be5ea5699171).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LClick`](EN-Runtime-Helpers-E#helper-ee3bc2e231659a50): `bridge.LClick(x, y)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void LClick(int x, int y) => bridge.LClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ldblclick"></a>

[Українська](UO-Commands-21#entry-api-uo-ldblclick) · [Русский](RU-UO-Commands-21#entry-api-uo-ldblclick) · [English](EN-UO-Commands-16#entry-api-uo-ldblclick) · [Deutsch](DE-UO-Commands-17#entry-api-uo-ldblclick) · [Français](FR-UO-Commands-18#entry-api-uo-ldblclick) · [Italiano](IT-UO-Commands-17#entry-api-uo-ldblclick) · [Español](ES-UO-Commands-17#entry-api-uo-ldblclick) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-ldblclick) · [日本語](JA-UO-Commands-19#entry-api-uo-ldblclick) · [한국어](KO-UO-Commands-18#entry-api-uo-ldblclick)

<a name="entry-api-uo-ldblclick-uoldblclick"></a>
## UO.LDblClick

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-ldblclick-c-signatures"></a>
### C# signatures

```csharp
void UO.LDblClick(object? x, object? y);
```

Synthesizes a double mouse click: left button.

<a name="entry-api-uo-ldblclick-parameters"></a>
### Parameters

- `x` — int X in ClassicUO window pixels, not world coordinate.
- `y` — int Y in ClassicUO window pixels, not world coordinate.

<a name="entry-api-uo-ldblclick-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="entry-api-uo-ldblclick-behavior"></a>
### Behavior

- Bridge calls WarpMouse(x,y), updates Mouse.Position and SDL_WarpMouseInWindow, then MouseButton down/up twice. There is no pause between double clicks.
- Requires an open ClassicUO graphics window with input focus; otherwise RequireGameInput throws InvalidOperationException. user32 mouse_event is available on Windows. The button/object under the dot depends on the current interface.

<a name="entry-api-uo-ldblclick-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-ldblclick-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.LDblClick");
UO.LDblClick(100, 100);
```

<a name="entry-api-uo-ldblclick-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Synthesizes a double mouse click: left button.

```csharp
UO.LDblClick(100, 100);
```

<a name="entry-api-uo-ldblclick-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge calls WarpMouse(x,y), updates Mouse.Position and SDL_WarpMouseInWindow, then MouseButton down/up twice. There is no pause between double clicks.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.LDblClick(x, y);
    return null;
}
```

<a name="entry-api-uo-ldblclick-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Requires an open ClassicUO graphics window with input focus; otherwise RequireGameInput throws InvalidOperationException. user32 mouse_event is available on Windows. The button/object under the dot depends on the current interface.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LDblClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ldblclick-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-ldblclick-uoldblclickx-y--uoldblclickintegerinteger"></a>
#### `UO.LDblClick(x, y)` — `UO.LDblClick(Integer,Integer)`

**Parameters:** `x` (Integer), `y` (Integer)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.LDblClick`](EN-Runtime-Helpers-B#helper-bf2a627e05e1d679).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LDblClick`](EN-Runtime-Helpers-5#helper-5e8a900043d0a164): `bridge.LDblClick(x, y)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void LDblClick(int x, int y) => bridge.LDblClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-losoptions"></a>

[Українська](UO-Commands-21#entry-api-uo-losoptions) · [Русский](RU-UO-Commands-21#entry-api-uo-losoptions) · [English](EN-UO-Commands-16#entry-api-uo-losoptions) · [Deutsch](DE-UO-Commands-17#entry-api-uo-losoptions) · [Français](FR-UO-Commands-18#entry-api-uo-losoptions) · [Italiano](IT-UO-Commands-17#entry-api-uo-losoptions) · [Español](ES-UO-Commands-17#entry-api-uo-losoptions) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-losoptions) · [日本語](JA-UO-Commands-19#entry-api-uo-losoptions) · [한국어](KO-UO-Commands-18#entry-api-uo-losoptions)

<a name="entry-api-uo-losoptions-uolosoptions"></a>
## UO.LOSOptions

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-losoptions-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.LOSOptions();
dynamic UO.LOSOptions(object? value);
```

Reads or saves the local parameter mask LOS runtime.

<a name="entry-api-uo-losoptions-parameters"></a>
### Parameters

- `value` — Optional int; no argument read only. In this thread, the range and individual bits are not checked. Low byte (value & 0xFF) selects algorithm 1..4; other low byte values ​​in CheckLosCell use the 3 algorithm. Algorithms 1/2 block Wall and Impassable, 3 additionally NoShoot, and 4 enables NoShoot only with 0x200 and allows Window obstacles only with 0x400. Bit 0x100 additionally checks both side cells of each diagonal beam step for any selected algorithm. value=0 disables the additional CheckLosCell/diagonal checks, but BadLocations and CheckWorldStep remain. For example 4+0x100+0x200+0x400 selects custom with three flags; setter stores the original int, not the normalized algorithm.

<a name="entry-api-uo-losoptions-return-value"></a>
### Return value

int - state.LosOptions after possible write. This is a parameter code/mask, not a bool and not the result of a visibility check.

<a name="entry-api-uo-losoptions-behavior"></a>
### Behavior

- ExecuteClientApiCompatibility assigns state. LosOptions given an argument and returns the same field. The call does not execute CheckLOS and does not check walls.
- The setting belongs to runtime. It does not guarantee server visibility and is not a way to navigate through obstacles.
- The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope. A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.
- Low byte (value & 0xFF) selects algorithm 1..4; other low byte values ​​in CheckLosCell use the 3 algorithm. Algorithms 1/2 block Wall and Impassable, 3 additionally NoShoot, and 4 enables NoShoot only with 0x200 and allows Window obstacles only with 0x400. Bit 0x100 additionally checks both side cells of each diagonal beam step for any selected algorithm. value=0 disables the additional CheckLosCell/diagonal checks, but BadLocations and CheckWorldStep remain. For example 4+0x100+0x200+0x400 selects custom with three flags; setter stores the original int, not the normalized algorithm.
- A beam of non-zero length reads only the currently loaded _world.Map/World.Map: via CheckWorldStep you need WorldNum == _world.MapIndex and a live Player.Pathfinder. Another facet is not loaded or requested; there is no map/character/pathfinder or the step is unavailable - 0. Excluding identical X/Y skips the entire cycle of cells: with X/Y in 0..65535, WorldNum in 0..255 and abs(Zfrom-Zto)<=20 returns 1 even without a loaded card or with a different card number. This is not a proof of geometry or reachability. The result is local, not a LOS server solution.
- CheckLosCell bypasses the loaded Land/Static/Multi/Item of one cell. Impassable Land blocks with abs(rayZ-land.Z)<=20. The Static/Multi/Item flags are only valid in the range tile.Z-2 .. tile.Z+max(1,Height)+2; allowed custom Window is skipped until Wall/Impassable/NoShoot is checked. X/Y beam uses Bresenham, maximum 4096 steps; Z is taken from surfaces CheckWorldStep, not interpolated to Zto, final height tolerance is 20.

<a name="entry-api-uo-losoptions-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-losoptions-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.LOSOptions();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-losoptions-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads or saves the local parameter mask LOS runtime.

```csharp
UO.Print(UO.LOSOptions());
```

<a name="entry-api-uo-losoptions-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteClientApiCompatibility assigns state. LosOptions given an argument and returns the same field. The call does not execute CheckLOS and does not check walls.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var before = UO.LOSOptions();
    UO.Print(UO.LOSOptions(0));
    UO.LOSOptions(before);
    return null;
}
```

<a name="entry-api-uo-losoptions-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The setting belongs to runtime. It does not guarantee server visibility and is not a way to navigate through obstacles.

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
        var original = UO.LOSOptions();
        UO.LOSOptions(original);
        UO.Print(Convert.ToString(UO.LOSOptions() == original));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-losoptions-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-losoptions-uolosoptions--uolosoptions"></a>
#### `UO.LOSOptions()` — `UO.LOSOptions()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-E#helper-e5ca073e2ccb7f25).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "losoptions": if (arguments.Length > 0) state.LosOptions = Arg(0); return new InjectionValue(state.LosOptions);
```

<a name="entry-api-uo-losoptions-uolosoptionsvalue--uolosoptionsany"></a>
#### `UO.LOSOptions(value)` — `UO.LOSOptions(Any)`

**Parameters:** `value` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-E#helper-e5ca073e2ccb7f25).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "losoptions": if (arguments.Length > 0) state.LosOptions = Arg(0); return new InjectionValue(state.LosOptions);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lastgump"></a>

[Українська](UO-Commands-21#entry-api-uo-lastgump) · [Русский](RU-UO-Commands-21#entry-api-uo-lastgump) · [English](EN-UO-Commands-16#entry-api-uo-lastgump) · [Deutsch](DE-UO-Commands-17#entry-api-uo-lastgump) · [Français](FR-UO-Commands-18#entry-api-uo-lastgump) · [Italiano](IT-UO-Commands-17#entry-api-uo-lastgump) · [Español](ES-UO-Commands-17#entry-api-uo-lastgump) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lastgump) · [日本語](JA-UO-Commands-19#entry-api-uo-lastgump) · [한국어](KO-UO-Commands-18#entry-api-uo-lastgump)

<a name="entry-api-uo-lastgump-uolastgump"></a>
## UO.LastGump

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-lastgump-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.LastGump(object? identifier);
dynamic UO.LastGump(object? identifier, object? key);
```

Reads one field of the selected server gump. Uses the window selected by this script or the last element of the current list.

<a name="entry-api-uo-lastgump-parameters"></a>
### Parameters

- `identifier` - string case insensitive. All supported values ​​and result types are listed in the Returns section. Unknown name returns an empty string.
- `key` — Optional int, default - 1. Index with 0 for button/text/object/command; this is not ID control. A negative index and out-of-bounds result in 0 for button or an empty string for text fields. Other identifiers do not use key.

<a name="entry-api-uo-lastgump-return-value"></a>
### Return value

The type of the result depends on the identifier. int: buttonlen — number of regular buttons; button — ButtonID by index key; textlen — number of available text elements; injid — current window index; replyed — 0 (response history is not stored); inclient — 1 for a found live window, 0 if absent; objectcount — number of live controls, including nested ones. string: serial and gumpid - hex strings 0xXXXXXXXX; text — element text at index key; object — control type name; command — description of the control (type, page, ID, coordinates, dimensions and supported fields). If there is no window, numeric identifiers give 0, string identifiers give an empty string. injid=0 is also a valid first index: 0 by itself does not prove the absence of a window. This is not Array or Pascal TGumpInfo.

<a name="entry-api-uo-lastgump-behavior"></a>
### Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- SelectGump/InfoGump specifies the selected window only in the current runtime. If the selected window is closed, the last item in the current list is used, which is not necessarily the most recent item in time.
- textlen/text refer to the available text controls, not the server package's original string pool. object/command refer to the entire tree of live controls. Indexes from different lists cannot be mixed.
- Each call reads the current state separately. For matched serial, GumpID and lists, use GetGumpInfo.

<a name="entry-api-uo-lastgump-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-lastgump-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.LastGump("gumpid");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-lastgump-1-read-id-of-the-selected-window---direct-script"></a>
#### 1. Read ID of the selected window - direct script

**Parameters and execution flow:**

- gumpid and serial return strings already formatted in hex; no additional Hex needed. Empty lines mean there is no window when reading.

```csharp
var id = UO.LastGump("gumpid");
var serial = UO.LastGump("serial");
UO.Print(id + " / " + serial);
```

<a name="entry-api-uo-lastgump-2-enumerate-buttonid---script-function"></a>
#### 2. Enumerate ButtonID - Script Function

**Parameters and execution flow:**

- buttonlen — number of buttons; i is the index of the row from 0 to count-1. button - ID for answer, not graphics or index. When changing windows, re-read the list.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.LastGump("buttonlen");
    var i = 0;
    while (Truth(i < count))
    {
        var button = UO.LastGump("button", i);
        UO.Print(Convert.ToString(button));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lastgump-3-read-text-after-selection---script-class"></a>
#### 3. Read text after selection - script class

**Parameters and execution flow:**

- 0x12345678 is an example of GumpID/serial, replace ID with the desired form. text with key=0 reads the first available text control; this is a different list than button.
- SelectGump reports the absence of the specified window, but does not block subsequent reading: check the returned gumpid separately if necessary.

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
        UO.SelectGump(0x12345678);
        if (Truth(UO.LastGump("inclient")))
        {
            var count = UO.LastGump("textlen");
            if (Truth(count > 0))
            {
                UO.Print(UO.LastGump("text", 0));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lastgump-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-lastgump-uolastgumpidentifier--uolastgumpstring"></a>
#### `UO.LastGump(identifier)` — `UO.LastGump(String)`

**Parameters:** `identifier` (String)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](EN-Runtime-Helpers-4#helper-401e20bd202fb9a7).
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](EN-Runtime-Helpers-7#helper-7961ca739090ec56): `LastGump(identifier, -1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier) => LastGump(identifier, -1);
```

<a name="entry-api-uo-lastgump-uolastgumpidentifier-key--uolastgumpstringinteger"></a>
#### `UO.LastGump(identifier, key)` — `UO.LastGump(String,Integer)`

**Parameters:** `identifier` (String), `key` (Integer)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](EN-Runtime-Helpers-7#helper-7961ca739090ec56).
- [`InjectionScript.Runtime.InjectionApiUO.ConvertGumpValue`](EN-Runtime-Helpers-B#helper-b45c2c620d345f06): `ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpValue`](EN-Runtime-Helpers-1#helper-194482a749b7eca4): `bridge.GetGumpValue(-1, identifier, key)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier, int key) => ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lastjournalmessage"></a>

[Українська](UO-Commands-21#entry-api-uo-lastjournalmessage) · [Русский](RU-UO-Commands-21#entry-api-uo-lastjournalmessage) · [English](EN-UO-Commands-16#entry-api-uo-lastjournalmessage) · [Deutsch](DE-UO-Commands-17#entry-api-uo-lastjournalmessage) · [Français](FR-UO-Commands-18#entry-api-uo-lastjournalmessage) · [Italiano](IT-UO-Commands-17#entry-api-uo-lastjournalmessage) · [Español](ES-UO-Commands-17#entry-api-uo-lastjournalmessage) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lastjournalmessage) · [日本語](JA-UO-Commands-19#entry-api-uo-lastjournalmessage) · [한국어](KO-UO-Commands-18#entry-api-uo-lastjournalmessage)

<a name="entry-api-uo-lastjournalmessage-uolastjournalmessage"></a>
## UO.LastJournalMessage

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-lastjournalmessage-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.LastJournalMessage();
```

Reads the text of the newest local log entry.

<a name="entry-api-uo-lastjournalmessage-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-lastjournalmessage-return-value"></a>
### Return value

string — text of the new entry; empty string if there is no log or the entry itself contains empty text.

<a name="entry-api-uo-lastjournalmessage-behavior"></a>
### Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of a single entry in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- Updates the Line* selection and fields in the same way as Journal(0).

<a name="entry-api-uo-lastjournalmessage-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-lastjournalmessage-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.LastJournalMessage();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-lastjournalmessage-1-read-and-save-text---direct-script"></a>
#### 1. Read and save text - direct script

**Parameters and execution flow:**

- There are no arguments; text copies the current last line.
- The print after reading may itself become the last message.

```csharp
var text = UO.LastJournalMessage();
UO.Print(text);
```

<a name="entry-api-uo-lastjournalmessage-2-check-substring---script-function"></a>
#### 2. Check substring - script function

**Parameters and execution flow:**

- FindText returns the position from 1 or 0. Only the last line is checked.
- To search the entire log, use InJournal.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.LastJournalMessage();
    if (Truth(FindText(text, "bank") > 0))
    {
        UO.Print("Text contains bank");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

<a name="entry-api-uo-lastjournalmessage-3-compare-with-search-result---script-class"></a>
#### 3. Compare with search result - script class

**Parameters and execution flow:**

- matched is saved until latest is read, so it does not change with a new selection.
- The last message may be different from the one found; found > 0 means successful search.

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
        var found = UO.InJournal("needle");
        var matched = UO.GetFoundedText();
        var latest = UO.LastJournalMessage();
        UO.Print("Found: " + matched);
        UO.Print("Latest: " + latest);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lastjournalmessage-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-lastjournalmessage-uolastjournalmessage--uolastjournalmessage"></a>
#### `UO.LastJournalMessage()` — `UO.LastJournalMessage()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-9#helper-9262b63927d260f2).
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](EN-Runtime-Helpers-0#helper-06acf6150c9a526d): `GetJournalText(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "lastjournalmessage": return new InjectionValue(GetJournalText(0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lastmessage"></a>

[Українська](UO-Commands-21#entry-api-uo-lastmessage) · [Русский](RU-UO-Commands-21#entry-api-uo-lastmessage) · [English](EN-UO-Commands-16#entry-api-uo-lastmessage) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lastmessage) · [Français](FR-UO-Commands-18#entry-api-uo-lastmessage) · [Italiano](IT-UO-Commands-17#entry-api-uo-lastmessage) · [Español](ES-UO-Commands-17#entry-api-uo-lastmessage) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lastmessage) · [日本語](JA-UO-Commands-19#entry-api-uo-lastmessage) · [한국어](KO-UO-Commands-18#entry-api-uo-lastmessage)

<a name="entry-api-uo-lastmessage-uolastmessage"></a>
## UO.LastMessage

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-lastmessage-c-signatures"></a>
### C# signatures

```csharp
string UO.LastMessage();
```

Reads the text of the newest local log entry.

<a name="entry-api-uo-lastmessage-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-lastmessage-return-value"></a>
### Return value

string — text of the new entry; empty string if there is no log or the entry itself contains empty text.

<a name="entry-api-uo-lastmessage-behavior"></a>
### Behavior

- This getter reads the new entry but retains the old selection GetFoundedText/Line*. To select the latest entry, use LastJournalMessage or Journal(0).
- Primary directory: https://forum.yoko.com.ua/viewtopic.php?p=27633.

<a name="entry-api-uo-lastmessage-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-lastmessage-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.LastMessage();
UO.Print("LastMessage: " + Convert.ToString(result));
```

<a name="entry-api-uo-lastmessage-1-read-and-save-text---direct-script"></a>
#### 1. Read and save text - direct script

**Parameters and execution flow:**

- There are no arguments; text copies the current last line.
- The print after reading may itself become the last message.

```csharp
var text = UO.LastMessage();
UO.Print(text);
```

<a name="entry-api-uo-lastmessage-2-check-substring---script-function"></a>
#### 2. Check substring - script function

**Parameters and execution flow:**

- FindText returns the position from 1 or 0. Only the last line is checked.
- To search the entire log, use InJournal.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.LastMessage();
    if (Truth(FindText(text, "bank") > 0))
    {
        UO.Print("Text contains bank");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

<a name="entry-api-uo-lastmessage-3-compare-with-search-result---script-class"></a>
#### 3. Compare with search result - script class

**Parameters and execution flow:**

- matched is saved until latest is read, so it does not change with a new selection.
- The last message may be different from the one found; found > 0 means successful search.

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
        var found = UO.InJournal("needle");
        var matched = UO.GetFoundedText();
        var latest = UO.LastMessage();
        UO.Print("Found: " + matched);
        UO.Print("Latest: " + latest);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lastmessage-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-lastmessage-uolastmessage--uolastmessage"></a>
#### `UO.LastMessage()` — `UO.LastMessage()`

**Parameters:** No parameters.

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.LastMessage`](EN-Runtime-Helpers-F#helper-fee22eee2bf104fb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastMessage`](EN-Runtime-Helpers-1#helper-11649e9542d02552): `bridge.LastMessage()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string LastMessage() => bridge.LastMessage();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-laststatus"></a>

[Українська](UO-Commands-21#entry-api-uo-laststatus) · [Русский](RU-UO-Commands-21#entry-api-uo-laststatus) · [English](EN-UO-Commands-16#entry-api-uo-laststatus) · [Deutsch](DE-UO-Commands-18#entry-api-uo-laststatus) · [Français](FR-UO-Commands-18#entry-api-uo-laststatus) · [Italiano](IT-UO-Commands-17#entry-api-uo-laststatus) · [Español](ES-UO-Commands-17#entry-api-uo-laststatus) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-laststatus) · [日本語](JA-UO-Commands-19#entry-api-uo-laststatus) · [한국어](KO-UO-Commands-18#entry-api-uo-laststatus)

<a name="entry-api-uo-laststatus-uolaststatus"></a>
## UO.LastStatus

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-laststatus-c-signatures"></a>
### C# signatures

```csharp
int UO.LastStatus();
```

Returns the serial of the last object for which the client accepted the status.

<a name="entry-api-uo-laststatus-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-laststatus-return-value"></a>
### Return value

int is 32 bit serial, not type and not the logical result. 0: no accepted status yet or the world has been cleared. The most significant bit is retained; a negative number can also represent serial. Check != 0, not > 0 and not == true.

<a name="entry-api-uo-laststatus-behavior"></a>
### Behavior

- No parameters. Reading does not send packets, open a window, or wait for a response. UO.GetStatus(id), RequestStats and UpdateObject only request data: sending does not change LastStatus.
- The accepted package 0x11 stores serial and client-known X/Y together in World for all scripts. An unknown/destroyed object and an incomplete base package do not replace the entry. Subsequent packages of other objects may replace it.
- X/Y is a snapshot of the Entity at the time of receipt, not the current position. For mobile these are world cells; for an item inside a container, this could be the coordinates of the contents. The status packet itself does not transmit X/Y. Moving/removing an object after reception does not change the image; World.Clear resets it. For the current coordinates of an existing object, use GetX/GetY.
- Individual calls do not form an atomic snapshot; the server can update the record between them. The equality serial does not prove a new answer specifically to your query. laststatus without parentheses is a live built-in value if the script has not overridden it with a variable; UO.LastStatus() is a registered function.

<a name="entry-api-uo-laststatus-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-laststatus-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.LastStatus();
UO.Print("LastStatus: " + Convert.ToString(result));
```

<a name="entry-api-uo-laststatus-1-read-last-value---direct-script"></a>
#### 1. Read last value - direct script

**Parameters and execution flow:**

- The value is read once. For serial, HEX preserves convenient hexadecimal notation; for the coordinate Convert.ToString prints the number. The call does not select an object.

```csharp
var value = UO.LastStatus();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-laststatus-2-query-status-and-read-known-data---script-function"></a>
#### 2. Query status and read known data - script function

**Parameters and execution flow:**

- subject - serial self. 500 - pause in milliseconds, chosen for example only. It does not guarantee an answer: the current record is shown, which could remain old or belong to another object.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatus();
        UO.Print("Known value: " + Hex(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-laststatus-3-full-helper-readsavedstatus---script-class"></a>
#### 3. Full Helper ReadSavedStatus - Script Class

**Parameters and execution flow:**

- expectedId - serial, saved in Main. The helper is fully defined below; -1 means that the selected entry no longer exists and is not the result of the command itself. Before/after checking reduces the risk of mixing objects, but does not guarantee atomicity when updating the same serial.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatus();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-laststatus-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-laststatus-uolaststatus--uolaststatus"></a>
#### `UO.LastStatus()` — `UO.LastStatus()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-4#helper-4229dc78479af25d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](EN-Runtime-Helpers-3#helper-39519c232bd67abc): `bridge.LastStatus`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "laststatus": return new InjectionValue(bridge.LastStatus);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


