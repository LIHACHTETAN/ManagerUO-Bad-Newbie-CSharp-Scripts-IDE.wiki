# UO commands 24

<a name="entry-api-uo-usefromground"></a>

[Українська](UO-Commands-30#entry-api-uo-usefromground) · [Русский](RU-UO-Commands-31#entry-api-uo-usefromground) · [English](EN-UO-Commands-24#entry-api-uo-usefromground) · [Deutsch](DE-UO-Commands-25#entry-api-uo-usefromground) · [Français](FR-UO-Commands-26#entry-api-uo-usefromground) · [Italiano](IT-UO-Commands-25#entry-api-uo-usefromground) · [Español](ES-UO-Commands-25#entry-api-uo-usefromground) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-usefromground) · [日本語](JA-UO-Commands-28#entry-api-uo-usefromground) · [한국어](KO-UO-Commands-26#entry-api-uo-usefromground)

<a name="entry-api-uo-usefromground-uousefromground"></a>
## UO.UseFromGround

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-usefromground-c-signatures"></a>
### C# signatures

```csharp
int UO.UseFromGround(object? @type);
int UO.UseFromGround(object? @type, object? color);
```

Searches for an object of the given graphic on the ground/in the world and immediately calls its application. Typically used for nearby objects, such as opening a backpack. An important feature of this runtime: the search is based on FindType and can also find mobile with the same body; This is not strictly an item-only selection. For items with an explicit radius and closest selection, use UseType(..., ground, ...).

<a name="entry-api-uo-usefromground-parameters"></a>
### Parameters

- `type` — Mandatory graphic. For example, 0x0E75 is a backpack. Number or numeric hex string; negative number/0xFFFF — any graphic. Body values ​​such as 0x0190 (male) and 0x0191 (female) can select mobile; do not substitute them for the type of the item. Two types are not transmitted at the same time by this form.
- `color` - Optional hue, default - 1 (any). Negative number/0xFFFF - any, 0 - only hue 0. There are no other parameters: container, distance, nearest and maxZ are not added to this command.

<a name="entry-api-uo-usefromground-return-value"></a>
### Return value

int - serial of the first object found, passed to UseObject, or 0. This is not the number of objects, not graphic and not true/false. The object may be found, but the server may not allow it to be used. Check id != 0 and the expected game effect separately.

<a name="entry-api-uo-usefromground-behavior"></a>
### Behavior

- Uses the current FindDistance and FindVertical, takes into account Ignore. The search container is fixed to ground, nested content is not traversed. Mobiles exclude self; there is no separate restriction on life/visibility/notoriety.
- Updates FindItem/FindCount/GetFoundItems with all search matches, but only applies the first result. The closest one is not guaranteed; world objects are checked before mobiles.
- Does not pick up an item in the backpack, does not move the character, does not wait for a server response or the end of the target. If there is no match, prints a message. To search without an action, use [UO.FindType](EN-UO-Commands-07#entry-api-uo-findtype).

<a name="entry-api-uo-usefromground-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-usefromground-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.UseFromGround(0x0E75);
UO.Print("UseFromGround: " + Convert.ToString(result));
```

<a name="entry-api-uo-usefromground-1-open-a-lying-backpack-of-a-standard-type---direct-script"></a>
#### 1. Open a lying backpack of a standard type - direct script

**Parameters and execution flow:**

- type only; any hue. The current FindDistance/FindVertical are used. bag - ID of the first result, not necessarily the closest one. The content will only open if the server allows it.

```csharp
var bag = UO.UseFromGround(0x0E75);
if (Truth(bag != 0))
{
    UO.AddObject("ground_bag", bag);
}
else
{
    UO.Print("No loaded ground backpack matches the search settings");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-usefromground-2-apply-a-backpack-of-the-desired-color-nearby-at-the-same-height---script-function"></a>
#### 2. Apply a backpack of the desired color nearby at the same height - script function

**Parameters and execution flow:**

- The search is limited to two cells and the same Z. The color 0x0044 is given as an example: replace it with the hue of your item. Settings are restored even if there is an error.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var oldDistance = UO.FindDistance();
    var oldZ = UO.FindVertical();
    try
    {
        UO.FindDistance(2);
        UO.FindVertical(0);
        var bag = UO.UseFromGround(0x0E75, 0x0044);
        if (Truth(bag != 0))
        {
            UO.AddObject("colored_ground_bag", bag);
        }
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldZ);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-usefromground-3-full-function-with-explicit-search-radius---script-class"></a>
#### 3. Full Function with Explicit Search Radius - Script Class

**Parameters and execution flow:**

- radius specifies FindDistance rather than the third argument UseFromGround. 3000 ms — time for viewing the example, not confirmation of opening; window type 3 - container. The results of this search remain in Find*.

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
        var selected = OpenGroundBagWithin(2);
        if (Truth(selected != 0))
        {
            await Delay(3000);
            UO.CloseClientUIWindow(3, selected);
        }

        return null;
    }

    dynamic OpenGroundBagWithin(dynamic radius)
    {
        var previous = UO.FindDistance();
        try
        {
            UO.FindDistance(radius);
            return UO.UseFromGround(0x0E75, -1);
        }
        finally
        {
            UO.FindDistance(previous);
        }
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-usefromground-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-usefromground-uousefromgroundtype--uousefromgroundany"></a>
#### `UO.UseFromGround(type)` — `UO.UseFromGround(Any)`

**Parameters:** `type` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](EN-Runtime-Helpers-7#helper-7c3322fdf58085fd).
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](EN-Runtime-Helpers-E#helper-e10d286d9d9c23d5): `UseFromGround(type, new InjectionValue(-1))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int UseFromGround(InjectionValue type) => UseFromGround(type, new InjectionValue(-1));
```

<a name="entry-api-uo-usefromground-uousefromgroundtype-color--uousefromgroundanyany"></a>
#### `UO.UseFromGround(type, color)` — `UO.UseFromGround(Any,Any)`

**Parameters:** `type` (Any), `color` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](EN-Runtime-Helpers-E#helper-e10d286d9d9c23d5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](EN-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](EN-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No matching item found on ground.")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int UseFromGround(InjectionValue type, InjectionValue color)

        {

            int id = bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false);

            if (id != 0)

                UseObject(id);

            else

                SystemMessage("No matching item found on ground.");

            return id;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useitemonmobile"></a>

[Українська](UO-Commands-30#entry-api-uo-useitemonmobile) · [Русский](RU-UO-Commands-31#entry-api-uo-useitemonmobile) · [English](EN-UO-Commands-24#entry-api-uo-useitemonmobile) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useitemonmobile) · [Français](FR-UO-Commands-26#entry-api-uo-useitemonmobile) · [Italiano](IT-UO-Commands-25#entry-api-uo-useitemonmobile) · [Español](ES-UO-Commands-25#entry-api-uo-useitemonmobile) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useitemonmobile) · [日本語](JA-UO-Commands-28#entry-api-uo-useitemonmobile) · [한국어](KO-UO-Commands-26#entry-api-uo-useitemonmobile)

<a name="entry-api-uo-useitemonmobile-uouseitemonmobile"></a>
## UO.UseItemOnMobile

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-useitemonmobile-c-signatures"></a>
### C# signatures

```csharp
void UO.UseItemOnMobile(object? itemSerial, object? targetSerial);
```

Prepares the character's target and uses the item.

<a name="entry-api-uo-useitemonmobile-parameters"></a>
### Parameters

- `itemSerial` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.
- `targetSerial` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.

<a name="entry-api-uo-useitemonmobile-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="entry-api-uo-useitemonmobile-behavior"></a>
### Behavior

- ExecuteClientApiCompatibility first calls bridge.WaitTargetObject(TargetSerial), then bridge.UseObject(ItemSerial). Arguments are not swapped. These direct bridge calls do not update the TicksTarget/TicksUse runtime.
- Does not check target/item type and does not wait for cursor. Preparing the target before use prevents a quickly arriving target from being missed, but the server still determines whether the action is valid.

<a name="entry-api-uo-useitemonmobile-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-useitemonmobile-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.UseItemOnMobile");
UO.UseItemOnMobile("0x40001234", "self");
```

<a name="entry-api-uo-useitemonmobile-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Prepares the character's target and uses the item.

```csharp
UO.UseItemOnMobile("0x40001234", "self");
```

<a name="entry-api-uo-useitemonmobile-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteClientApiCompatibility first calls bridge.WaitTargetObject(TargetSerial), then bridge.UseObject(ItemSerial). Arguments are not swapped. These direct bridge calls do not update the TicksTarget/TicksUse runtime.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.GetSerial("lastobject");
    var mobile = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)) && Truth(UO.Exists(mobile)))
    {
        UO.UseItemOnMobile(item, mobile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useitemonmobile-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Does not check target/item type and does not wait for cursor. Preparing the target before use prevents a quickly arriving target from being missed, but the server still determines whether the action is valid.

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
        var item = UO.GetSerial("lastobject");
        if (Truth(UO.Exists(item)))
        {
            UO.UseItemOnMobile(item, "self");
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useitemonmobile-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-useitemonmobile-uouseitemonmobileitemserial-targetserial--uouseitemonmobileanyany"></a>
#### `UO.UseItemOnMobile(itemSerial, targetSerial)` — `UO.UseItemOnMobile(Any,Any)`

**Parameters:** `itemSerial` (Any), `targetSerial` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-C#helper-cf55c9559afdaa21).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](EN-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](EN-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "useitemonmobile": bridge.WaitTargetObject(Arg(1)); bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useobject"></a>

[Українська](UO-Commands-30#entry-api-uo-useobject) · [Русский](RU-UO-Commands-31#entry-api-uo-useobject) · [English](EN-UO-Commands-24#entry-api-uo-useobject) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useobject) · [Français](FR-UO-Commands-26#entry-api-uo-useobject) · [Italiano](IT-UO-Commands-25#entry-api-uo-useobject) · [Español](ES-UO-Commands-25#entry-api-uo-useobject) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useobject) · [日本語](JA-UO-Commands-28#entry-api-uo-useobject) · [한국어](KO-UO-Commands-26#entry-api-uo-useobject)

<a name="entry-api-uo-useobject-uouseobject"></a>
## UO.UseObject

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-useobject-c-signatures"></a>
### C# signatures

```csharp
void UO.UseObject(object? objID);
```

Requests the use of an object by serial. Bridge calls GameActions.DoubleClick; The item is not searched by type.

<a name="entry-api-uo-useobject-parameters"></a>
### Parameters

- `objID` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.

<a name="entry-api-uo-useobject-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="entry-api-uo-useobject-behavior"></a>
### Behavior

- GetObject allows alias; unknown name gives -1. After the call, runtime updates TicksUse with the value of UO.Timer; This is the moment of the request, not the server's confirmation.
- Bridge sends the request on the game thread. Server rules apply; There is no built-in waiting for confirmation.

<a name="entry-api-uo-useobject-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-useobject-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.UseObject");
UO.UseObject(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-useobject-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests the use of an object by serial. Bridge calls GameActions.DoubleClick; The item is not searched by type.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UseObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useobject-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- GetObject allows alias; unknown name gives -1. After the call, runtime updates TicksUse with the value of UO.Timer; This is the moment of the request, not the server's confirmation.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UseObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useobject-3-full-helper-function---script-class"></a>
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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UseObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useobject-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-useobject-uouseobjectobjid--uouseobjectany"></a>
#### `UO.UseObject(objID)` — `UO.UseObject(Any)`

**Parameters:** `objID` (Any/Integer/String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-6#helper-6bae7e7fb796a47e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](EN-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "useobject": bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<a name="entry-api-uo-useobject-uouseobjectobjid--uouseobjectinteger"></a>
#### `UO.UseObject(objID)` — `UO.UseObject(Integer)`

**Parameters:** `objID` (Any/Integer/String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](EN-Runtime-Helpers-9#helper-90cb4c05306cf655).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](EN-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](EN-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void UseObject(int id)

        {

            bridge.UseObject(id);

            ticksUse = Timer();

        }
```

<a name="entry-api-uo-useobject-uouseobjectobjid--uouseobjectstring"></a>
#### `UO.UseObject(objID)` — `UO.UseObject(String)`

**Parameters:** `objID` (Any/Integer/String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](EN-Runtime-Helpers-6#helper-61f77dc98822ac2d).
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](EN-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void UseObject(string id) => UseObject(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useotherpaperdollscroll"></a>

[Українська](UO-Commands-30#entry-api-uo-useotherpaperdollscroll) · [Русский](RU-UO-Commands-31#entry-api-uo-useotherpaperdollscroll) · [English](EN-UO-Commands-24#entry-api-uo-useotherpaperdollscroll) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useotherpaperdollscroll) · [Français](FR-UO-Commands-26#entry-api-uo-useotherpaperdollscroll) · [Italiano](IT-UO-Commands-25#entry-api-uo-useotherpaperdollscroll) · [Español](ES-UO-Commands-25#entry-api-uo-useotherpaperdollscroll) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useotherpaperdollscroll) · [日本語](JA-UO-Commands-28#entry-api-uo-useotherpaperdollscroll) · [한국어](KO-UO-Commands-26#entry-api-uo-useotherpaperdollscroll)

<a name="entry-api-uo-useotherpaperdollscroll-uouseotherpaperdollscroll"></a>
## UO.UseOtherPaperdollScroll

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-useotherpaperdollscroll-c-signatures"></a>
### C# signatures

```csharp
void UO.UseOtherPaperdollScroll(object? objID);
```

Uses the specified serial via bridge.UseObject, usually opening the character's paperdoll.

<a name="entry-api-uo-useotherpaperdollscroll-parameters"></a>
### Parameters

- `objID` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.

<a name="entry-api-uo-useotherpaperdollscroll-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="entry-api-uo-useotherpaperdollscroll-behavior"></a>
### Behavior

- ObjID refers to the character, not the ID scroll button. The call does not read the paperdoll structure and does not wait for it to open.
- Bridge sends the request on the game thread. Server rules apply; There is no built-in waiting for confirmation.

<a name="entry-api-uo-useotherpaperdollscroll-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-useotherpaperdollscroll-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.UseOtherPaperdollScroll");
UO.UseOtherPaperdollScroll(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-useotherpaperdollscroll-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Uses the specified serial via bridge.UseObject, usually opening the character's paperdoll.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UseOtherPaperdollScroll(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useotherpaperdollscroll-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ObjID refers to the character, not the ID scroll button. The call does not read the paperdoll structure and does not wait for it to open.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UseOtherPaperdollScroll(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useotherpaperdollscroll-3-full-helper-function---script-class"></a>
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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UseOtherPaperdollScroll(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useotherpaperdollscroll-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-useotherpaperdollscroll-uouseotherpaperdollscrollobjid--uouseotherpaperdollscrollany"></a>
#### `UO.UseOtherPaperdollScroll(objID)` — `UO.UseOtherPaperdollScroll(Any)`

**Parameters:** `objID` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-E#helper-e26a29101106942c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](EN-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "useotherpaperdollscroll": bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useprimaryability"></a>

[Українська](UO-Commands-30#entry-api-uo-useprimaryability) · [Русский](RU-UO-Commands-31#entry-api-uo-useprimaryability) · [English](EN-UO-Commands-24#entry-api-uo-useprimaryability) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useprimaryability) · [Français](FR-UO-Commands-26#entry-api-uo-useprimaryability) · [Italiano](IT-UO-Commands-25#entry-api-uo-useprimaryability) · [Español](ES-UO-Commands-25#entry-api-uo-useprimaryability) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useprimaryability) · [日本語](JA-UO-Commands-28#entry-api-uo-useprimaryability) · [한국어](KO-UO-Commands-26#entry-api-uo-useprimaryability)

<a name="entry-api-uo-useprimaryability-uouseprimaryability"></a>
## UO.UsePrimaryAbility

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-useprimaryability-c-signatures"></a>
### C# signatures

```csharp
void UO.UsePrimaryAbility();
```

Summons the weapon's primary ability.

<a name="entry-api-uo-useprimaryability-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-useprimaryability-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="entry-api-uo-useprimaryability-behavior"></a>
### Behavior

- UsePrimaryAbility transmits GameActions.UsePrimaryAbility(_world) via Invoke. There is no acceptance sign returned; active ability is checked separately.
- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.
- GameActions toggles the ability selection bit 0x80. An ability already selected sends ID 0 and deselects it; otherwise, both selection bits are cleared, the selected ID is sent, then its bit is set locally. Therefore, calling it again may turn off the ability. A local change does not mean a successful hit or server confirmation.

<a name="entry-api-uo-useprimaryability-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-useprimaryability-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.UsePrimaryAbility");
UO.UsePrimaryAbility();
```

<a name="entry-api-uo-useprimaryability-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Summons the weapon's primary ability.

```csharp
UO.UsePrimaryAbility();
```

<a name="entry-api-uo-useprimaryability-2-explicit-option---script-function"></a>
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

<a name="entry-api-uo-useprimaryability-3-full-helper-function---script-class"></a>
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
<a name="entry-api-uo-useprimaryability-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-useprimaryability-uouseprimaryability--uouseprimaryability"></a>
#### `UO.UsePrimaryAbility()` — `UO.UsePrimaryAbility()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-4#helper-47b70857e0a94d46).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UsePrimaryAbility`](EN-Runtime-Helpers-3#helper-300738f8b2e1d3f3): `bridge.UsePrimaryAbility()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "useprimaryability": bridge.UsePrimaryAbility(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useproxy"></a>

[Українська](UO-Commands-30#entry-api-uo-useproxy) · [Русский](RU-UO-Commands-31#entry-api-uo-useproxy) · [English](EN-UO-Commands-24#entry-api-uo-useproxy) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useproxy) · [Français](FR-UO-Commands-26#entry-api-uo-useproxy) · [Italiano](IT-UO-Commands-25#entry-api-uo-useproxy) · [Español](ES-UO-Commands-25#entry-api-uo-useproxy) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useproxy) · [日本語](JA-UO-Commands-28#entry-api-uo-useproxy) · [한국어](KO-UO-Commands-26#entry-api-uo-useproxy)

<a name="entry-api-uo-useproxy-uouseproxy"></a>
## UO.UseProxy

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-useproxy-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.UseProxy();
```

Checks whether this session is configured to connect through a proxy.

<a name="entry-api-uo-useproxy-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-useproxy-return-value"></a>
### Return value

int 1 (true) if proxy is configured, otherwise 0 (false). In C# check if (result != 0) or if (result == 1); result is of type int, so if (result) and comparison with true are not allowed. The unit does not confirm proxy availability or successful authorization.

<a name="entry-api-uo-useproxy-behavior"></a>
### Behavior

- There are no parameters. Reads the settings of the owner of this session, including without a connection. Does not enable or disable the proxy, does not access it, does not reconnect or reveal the password. A regular Full without a managed proxy returns direct connection values. To apply connection changes, change the profile and restart its session. The profile is used for both login and gaming connection.

<a name="entry-api-uo-useproxy-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-useproxy-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.UseProxy();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-useproxy-1-uouseproxy---1---direct-script"></a>
#### 1. UO.UseProxy - 1 - direct script

**Parameters and execution flow:**

- Main returns the current setting. For proxy.example.invalid:1080 the address is "proxy.example.invalid", port 1080, UseProxy == 1. For direct connection, respectively, "", 0, 0. The example domain is a stub, not a working proxy.

```csharp
return UO.UseProxy();
```

<a name="entry-api-uo-useproxy-2-uouseproxy--2--script-function"></a>
#### 2. UO.UseProxy — 2 — script function

**Parameters and execution flow:**

- RouteLabel builds the signature of the configured route: address:port or “direct” for a direct connection. Login and password are not readable.

```csharp
return  RunScenario();
 object? RunScenario()
{
    return RouteLabel();
    return null;
}

dynamic RouteLabel()
{
    if (Truth(UO.UseProxy()))
    {
        return UO.ProxyIP() + ":" + Convert.ToString(UO.ProxyPort());
    }

    return "direct";
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useproxy-3-uouseproxy---3---scenario-class"></a>
#### 3. UO.UseProxy - 3 - scenario class

**Parameters and execution flow:**

- RequireRoute receives address="proxy.example.invalid", port=1080. Checks all three settings up to UO.Connect. A mismatch gives 0 without connection. The match asks to connect and gives 1; This is a request, not a confirmation of entry into the game. Replace both plugs; UO.Connected check separately.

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
        return RequireRoute("proxy.example.invalid", 1080);
        return null;
    }

    dynamic RequireRoute(dynamic address, dynamic port)
    {
        if (!(Truth(UO.UseProxy())))
        {
            return 0;
        }

        if (Truth(UO.ProxyIP() != address) || Truth(UO.ProxyPort() != port))
        {
            return 0;
        }

        UO.Connect();
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useproxy-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-useproxy-uouseproxy--uouseproxy"></a>
#### `UO.UseProxy()` — `UO.UseProxy()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-D#helper-d6e629239f63f115).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "useproxy": return new InjectionValue((bridge as IProxyMetadataBridge)?.UsesProxy == true ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-userec"></a>

[Українська](UO-Commands-31#entry-api-uo-userec) · [Русский](RU-UO-Commands-31#entry-api-uo-userec) · [English](EN-UO-Commands-24#entry-api-uo-userec) · [Deutsch](DE-UO-Commands-25#entry-api-uo-userec) · [Français](FR-UO-Commands-26#entry-api-uo-userec) · [Italiano](IT-UO-Commands-25#entry-api-uo-userec) · [Español](ES-UO-Commands-25#entry-api-uo-userec) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-userec) · [日本語](JA-UO-Commands-28#entry-api-uo-userec) · [한국어](KO-UO-Commands-26#entry-api-uo-userec)

<a name="entry-api-uo-userec-uouserec"></a>
## UO.UseRec

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-userec-c-signatures"></a>
### C# signatures

```csharp
void UO.UseRec();
```

Repeats the saved legacy command UO.

<a name="entry-api-uo-userec-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-userec-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="entry-api-uo-userec-behavior"></a>
### Behavior

- TryDeserializeRecordedLegacyAction checks the YOKOREC1 prefix and typed arguments. No/invalid entry - local message, no action. A valid entry calls ExecuteLegacyManualAlias with the saved name and arguments.
- The replayingLegacyAction flag protects the replay from writing itself and is cleared `finally`, even on error. The entry is not deleted after repeating: UseRec can be called again. Names/serial are resolved according to saved types and the current world.
- The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope. A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.
- The entry preserves the argument types int, double, string, recursive Array, and void. Other Objects are written as text ToString; the live object/handle is not restored when repeated.
- RecordedAction is the general state of the profile, and recordNextLegacyAction/replayingLegacyAction are the private fields of this InjectionApiUO. Only this instance records its next legacy call. Another script can clear or redo a shared write, but does not consume that instance's write wait flag.

<a name="entry-api-uo-userec-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-userec-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.UseRec");
UO.UseRec();
```

<a name="entry-api-uo-userec-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Repeats the saved legacy command UO.

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```

<a name="entry-api-uo-userec-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- TryDeserializeRecordedLegacyAction checks the YOKOREC1 prefix and typed arguments. No/invalid entry - local message, no action. A valid entry calls ExecuteLegacyManualAlias with the saved name and arguments.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.Wait(250);
    UO.UseRec();
    return null;
}
```

<a name="entry-api-uo-userec-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The replayingLegacyAction flag protects the replay from writing itself and is cleared `finally`, even on error. The entry is not deleted after repeating: UseRec can be called again. Names/serial are resolved according to saved types and the current world.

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
        UO.SetRec();
        UO.Light(15);
        UO.UseRec();
        UO.Wait(250);
        UO.UseRec();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-userec-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-userec-uouserec--uouserec"></a>
#### `UO.UseRec()` — `UO.UseRec()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-A#helper-a8f7074a0b563cc9).
- [`InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedLegacyAction`](EN-Runtime-Helpers-7#helper-7815ddb7b91c6fe1): `TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-E#helper-e61e45c2b595e6b9): `ExecuteLegacyManualAlias(recordedName, recordedArguments)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "userec":

                    if (!TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments))

                    {

                        if (bridge != null) SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.");

                        break;

                    }

                    replayingLegacyAction = true;

                    try

                    {

                        ExecuteLegacyManualAlias(recordedName, recordedArguments);

                    }

                    finally

                    {

                        replayingLegacyAction = false;

                    }

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-usesecondaryability"></a>

[Українська](UO-Commands-31#entry-api-uo-usesecondaryability) · [Русский](RU-UO-Commands-31#entry-api-uo-usesecondaryability) · [English](EN-UO-Commands-24#entry-api-uo-usesecondaryability) · [Deutsch](DE-UO-Commands-25#entry-api-uo-usesecondaryability) · [Français](FR-UO-Commands-26#entry-api-uo-usesecondaryability) · [Italiano](IT-UO-Commands-25#entry-api-uo-usesecondaryability) · [Español](ES-UO-Commands-25#entry-api-uo-usesecondaryability) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-usesecondaryability) · [日本語](JA-UO-Commands-28#entry-api-uo-usesecondaryability) · [한국어](KO-UO-Commands-26#entry-api-uo-usesecondaryability)

<a name="entry-api-uo-usesecondaryability-uousesecondaryability"></a>
## UO.UseSecondaryAbility

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-usesecondaryability-c-signatures"></a>
### C# signatures

```csharp
void UO.UseSecondaryAbility();
```

Summons an additional weapon ability.

<a name="entry-api-uo-usesecondaryability-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-usesecondaryability-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="entry-api-uo-usesecondaryability-behavior"></a>
### Behavior

- UseSecondaryAbility transmits GameActions.UseSecondaryAbility(_world) via Invoke. There is no acceptance sign returned; active ability is checked separately.
- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.
- GameActions toggles the ability selection bit 0x80. An ability already selected sends ID 0 and deselects it; otherwise, both selection bits are cleared, the selected ID is sent, then its bit is set locally. Therefore, calling it again may turn off the ability. A local change does not mean a successful hit or server confirmation.

<a name="entry-api-uo-usesecondaryability-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-usesecondaryability-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.UseSecondaryAbility");
UO.UseSecondaryAbility();
```

<a name="entry-api-uo-usesecondaryability-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Summons an additional weapon ability.

```csharp
UO.UseSecondaryAbility();
```

<a name="entry-api-uo-usesecondaryability-2-explicit-option---script-function"></a>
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

<a name="entry-api-uo-usesecondaryability-3-full-helper-function---script-class"></a>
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
<a name="entry-api-uo-usesecondaryability-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-usesecondaryability-uousesecondaryability--uousesecondaryability"></a>
#### `UO.UseSecondaryAbility()` — `UO.UseSecondaryAbility()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-6#helper-6861951d616d7bd1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSecondaryAbility`](EN-Runtime-Helpers-4#helper-4686b5dd3eb62057): `bridge.UseSecondaryAbility()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "usesecondaryability": bridge.UseSecondaryAbility(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useselfpaperdollscroll"></a>

[Українська](UO-Commands-31#entry-api-uo-useselfpaperdollscroll) · [Русский](RU-UO-Commands-31#entry-api-uo-useselfpaperdollscroll) · [English](EN-UO-Commands-24#entry-api-uo-useselfpaperdollscroll) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useselfpaperdollscroll) · [Français](FR-UO-Commands-26#entry-api-uo-useselfpaperdollscroll) · [Italiano](IT-UO-Commands-25#entry-api-uo-useselfpaperdollscroll) · [Español](ES-UO-Commands-25#entry-api-uo-useselfpaperdollscroll) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useselfpaperdollscroll) · [日本語](JA-UO-Commands-28#entry-api-uo-useselfpaperdollscroll) · [한국어](KO-UO-Commands-26#entry-api-uo-useselfpaperdollscroll)

<a name="entry-api-uo-useselfpaperdollscroll-uouseselfpaperdollscroll"></a>
## UO.UseSelfPaperdollScroll

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-useselfpaperdollscroll-c-signatures"></a>
### C# signatures

```csharp
void UO.UseSelfPaperdollScroll();
```

Uses the current character, usually opening a paperdoll.

<a name="entry-api-uo-useselfpaperdollscroll-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-useselfpaperdollscroll-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="entry-api-uo-useselfpaperdollscroll-behavior"></a>
### Behavior

- ExecuteClientApiCompatibility calls bridge.UseObject(bridge.Self). There is no separate reading or clicking of the paperdoll element; this is a normal UseObject request for self.
- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.

<a name="entry-api-uo-useselfpaperdollscroll-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-useselfpaperdollscroll-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.UseSelfPaperdollScroll");
UO.UseSelfPaperdollScroll();
```

<a name="entry-api-uo-useselfpaperdollscroll-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Uses the current character, usually opening a paperdoll.

```csharp
UO.UseSelfPaperdollScroll();
```

<a name="entry-api-uo-useselfpaperdollscroll-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteClientApiCompatibility calls bridge.UseObject(bridge.Self). There is no separate reading or clicking of the paperdoll element; this is a normal UseObject request for self.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Self() != 0))
    {
        UO.UseSelfPaperdollScroll();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useselfpaperdollscroll-3-full-helper-function---script-class"></a>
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
        UO.UseSelfPaperdollScroll();
        UO.Wait(500);
        UO.Print(UO.Name());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useselfpaperdollscroll-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-useselfpaperdollscroll-uouseselfpaperdollscroll--uouseselfpaperdollscroll"></a>
#### `UO.UseSelfPaperdollScroll()` — `UO.UseSelfPaperdollScroll()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-2#helper-2ac8d003e9261d3a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](EN-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "useselfpaperdollscroll": bridge.UseObject(bridge.Self); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useskill"></a>

[Українська](UO-Commands-31#entry-api-uo-useskill) · [Русский](RU-UO-Commands-31#entry-api-uo-useskill) · [English](EN-UO-Commands-24#entry-api-uo-useskill) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useskill) · [Français](FR-UO-Commands-26#entry-api-uo-useskill) · [Italiano](IT-UO-Commands-25#entry-api-uo-useskill) · [Español](ES-UO-Commands-25#entry-api-uo-useskill) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useskill) · [日本語](JA-UO-Commands-28#entry-api-uo-useskill) · [한국어](KO-UO-Commands-26#entry-api-uo-useskill)

<a name="entry-api-uo-useskill-uouseskill"></a>
## UO.UseSkill

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-useskill-c-signatures"></a>
### C# signatures

```csharp
int UO.UseSkill(object? skillName);
```

Asks the server to use the skill by name. Exactly one parameter: skillName. UO.UseSkill("Hiding") tries to hide his own character. If the skill needs a target, select it with the game sight or in advance with a separate command WaitTargetObject.

<a name="entry-api-uo-useskill-parameters"></a>
### Parameters

- `skillName` - Required string - the exact English name of the skill, such as "Hiding", "Anatomy" or "Meditation". Case is not important; spaces and underscores are not automatically corrected. Skill number, serial, self, distance, notoriety, maxZ and wait are not transferred here. [All names](EN-Skill-Catalog).

<a name="entry-api-uo-useskill-return-value"></a>
### Return value

int: 1/true—the client accepted the request; 0/false - unknown name or local failure. This is not a skill success, skill growth, or a sign of stealth. For stealth read Hidden(). You can write if UO.UseSkill("Hiding") { ... } or compare with 1/true. A missing or extra argument is a call error.

<a name="entry-api-uo-useskill-behavior"></a>
### Behavior

- Single form: UO.UseSkill(skillName). There are no second or subsequent parameters. Search, target and wait are performed by other commands.
- Hiding and Meditation do not require another object to be selected. Don't prepare WaitTargetObject for them: the remaining burst may respond to the next outsider's sight.
- Anatomy uses a target cursor. Call UseSkill("Anatomy") and select the character with the mouse. To automatically respond, first execute WaitTargetObject, then UseSkill: this way you won’t miss the server’s quick response.
- UseSkill does not create or clear the target queue. If you have prepared a response, clear it CancelWaitTarget on failure/timeout. Do not run other sighting scenarios at the same time.
- Poisoning, Provocation and other multi-step skills require separate processing of additional targets/tools. One pre-selected object does not complete any skill.
- The name in the dictionary does not guarantee use without a tool. Mining requires a tool; spells are cast by Cast. The rules and success are determined by the server.
- An accepted request updates TicksSkill. The team does not expect stealth, effect, skill increase or queue consumption.

<a name="entry-api-uo-useskill-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-useskill-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.UseSkill("Hiding");
UO.Print("UseSkill: " + Convert.ToString(result));
```

<a name="entry-api-uo-useskill-1-hide-via-hiding---direct-script"></a>
#### 1. Hide via Hiding - direct script

**Parameters and execution flow:**

- Hiding is the only argument. UO.Wait(1000) gives time to respond; Hidden reads the received flag. Returning 1 from UseSkill does not mean that you have escaped.

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(UO.Hidden()))
{
    return null;
}
if (!(Truth(UO.UseSkill("Hiding"))))
{
    UO.Print("Hiding request rejected");
    return null;
}
await Delay(1000);
if (Truth(UO.Hidden()))
{
    UO.Print("Character is hidden");
}
else
{
    UO.Print("Not hidden yet; check the game journal");
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useskill-2-anatomy-with-a-separately-prepared-target---script-function"></a>
#### 2. Anatomy with a separately prepared target - script function

**Parameters and execution flow:**

- Anatomy is the only parameter UseSkill; mobile refers to WaitTargetObject. ASC converts the hex string GetSerial into a number for range checking. 1500 — milliseconds to wait in the example. Finally clears the remaining queue; see the Anatomy result in the game.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var mobile = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(mobile <= 0) || Truth(mobile >= 0x40000000) || !(Truth(UO.Exists(mobile))))
    {
        return null;
    }

    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject(mobile);
        if (Truth(UO.UseSkill("Anatomy")))
        {
            await Delay(1500);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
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

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useskill-3-meditation-and-mana-observation---script-class"></a>
#### 3. Meditation and Mana Observation - Script Class

**Parameters and execution flow:**

- Meditation is invoked without a purpose. before stores the previous mana, 2000 is the observation period. Mana growth may have other reasons; This is not proof of meditation or a promise of a fixed rate of recovery.

<a name="entry-api-uo-useskill-skills"></a>
### Skills

[Skills](EN-Skill-Catalog)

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
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return null;
        }

        var before = UO.Mana();
        if (!(Truth(UO.UseSkill("Meditation"))))
        {
            UO.Print("Meditation request rejected");
            return null;
        }

        await Delay(2000);
        if (Truth(UO.Mana() > before))
        {
            UO.Print("Mana increased");
        }
        else
        {
            UO.Print("No mana increase observed yet");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useskill-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-useskill-uouseskillskillname--uouseskillstring"></a>
#### `UO.UseSkill(skillName)` — `UO.UseSkill(String)`

**Parameters:** `skillName` (String)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.UseSkill`](EN-Runtime-Helpers-3#helper-3ebd18055033b48c).
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillCore`](EN-Runtime-Helpers-F#helper-fdd3c128357cc5f2): `UseSkillCore(skillName)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int UseSkill(string skillName)

        {

            return UseSkillCore(skillName) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-usetype"></a>

[Українська](UO-Commands-31#entry-api-uo-usetype) · [Русский](RU-UO-Commands-31#entry-api-uo-usetype) · [English](EN-UO-Commands-24#entry-api-uo-usetype) · [Deutsch](DE-UO-Commands-25#entry-api-uo-usetype) · [Français](FR-UO-Commands-26#entry-api-uo-usetype) · [Italiano](IT-UO-Commands-25#entry-api-uo-usetype) · [Español](ES-UO-Commands-25#entry-api-uo-usetype) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-usetype) · [日本語](JA-UO-Commands-28#entry-api-uo-usetype) · [한국어](KO-UO-Commands-26#entry-api-uo-usetype)

<a name="entry-api-uo-usetype-uousetype"></a>
## UO.UseType

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-usetype-c-signatures"></a>
### C# signatures

```csharp
int UO.UseType(object? @type);
int UO.UseType(object? @type, object? color);
int UO.UseType(object? @type, object? color, object? container);
int UO.UseType(object? @type, object? color, object? container, object? distance);
int UO.UseType(object? @type, object? color, object? container, object? distance, object? nearest);
int UO.UseType(object? @type, object? color, object? container, object? distance, object? nearest, object? maxZ);
```

Finds one item of the desired graphic/type and applies it. For example, drink a potion from a backpack, open a nearby backpack, or use an item from a selected container. This command does not search for or move the character. If the item requires a target cursor, the target must be prepared separately.

<a name="entry-api-uo-usetype-parameters"></a>
### Parameters

- `type` — Graphic of the item: number or hex string; for example, 0x0F0C is a type of healing potion, 0x0E75 is a backpack. This is not a serial or a body character. A negative number or 0xFFFF allows any type; for meaningful action, accurate graphic is better.
- `color` — Hue of the item, default - 1 (any). Any negative number or 0xFFFF removes the filter; 0 chooses the unpainted item. Not notoriety and not the color of the text.
- `container` — Default -1: your backpack and loaded subcontainers. "my" means the same thing. "backpack" or the explicit serial of the container specifies the root of the recursive traversal. ground/"ground"/UO.Ground(), numeric 0/1 denote only objects of the world. Self is not a synonym for backpack; use an explicit backpack. An unknown/null object alias can be resolved as a knapsack: first check the transferred container using Exists.
- `distance` — Maximum geometric X/Y range, not path length. The default or negative argument is FindDistance. 0 means the same cell. For items in a container, the client takes into account the distance to the owner.
- `nearest` — Default true: select the closest thing, if equal, the smaller one serial. false: First found in traversal without sorting. Not the number of items or the running mode.
- `maxZ` — Maximum absolute difference between the world height Z and the character. The default or negative argument is FindVertical. 0 requires the same Z. For the item in the bag, the height of the outer container on the ground or the owner character is used; internal gump coordinates are not considered world coordinates. This is a height filter, not a walkability or line of sight check.

<a name="entry-api-uo-usetype-return-value"></a>
### Return value

int - serial of the item for which UseObject is called; 0 if there are no matches. Even registration with ReturnKind object? actually returns a number. This is not true/false or confirmation of use by the server: check used != 0 rather than used == true. A separate check for status, content, or log is required for the effect to be successful.

<a name="entry-api-uo-usetype-behavior"></a>
### Behavior

- From 1 to 6 arguments. To set the range, also specify color and container. To specify maxZ, complete all six positions. Array type, mask via | and additional goals are not accepted by this command.
- Regular forms with int/string and extended forms use CompactUseType: items only, Ignore, distance and height; containers are traversed recursively over already loaded content. The loading container does not open automatically. FindItem/FindCount/GetFoundItems are not updated by this branch.
- The height of shared owners and containers is calculated once per call to avoid repeating the traversal for each stack. A circular or excessively deep chain of containers (128 links without a root found) is not used as a height match.
- Maintained a common compatible registration of two object?: it routes a call to bridge.UseType using FindType over the knapsack, updating Find* and selecting the first result. For a predictable compact form, use int/string rather than implicit conversions of inappropriate value types.
- UseObject sends a cast action, but the command does not wait for target, healing, drinking, opening a window, or server failure. The search range does not extend the range of use allowed by the server.
- If there is no match, the compact form prints the message and returns 0. If there is no character/connection, the result should not be considered permission to act. For precise ID use [UO.UseObject](EN-UO-Commands-24#entry-api-uo-useobject).

<a name="entry-api-uo-usetype-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-usetype-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.UseType(0x0F0C);
UO.Print("UseType: " + Convert.ToString(result));
```

<a name="entry-api-uo-usetype-1-apply-a-healing-potion-from-a-backpack---direct-script"></a>
#### 1. Apply a healing potion from a backpack - direct script

**Parameters and execution flow:**

- 0x0F0C is an example of a standard type of healing potion. The server may reject the action due to character condition, latency, or its own rules. Color and range are not specified separately: defaults apply.

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
{
    return null;
}
var used = UO.UseType(0x0F0C);
if (Truth(used == 0))
{
    UO.Print("No matching healing potion in the loaded backpack");
}
else
{
    UO.Print("Potion use requested; check health and the game message");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-usetype-2-open-the-nearest-backpack-on-the-ground-within-two-cells---script-function"></a>
#### 2. Open the nearest backpack on the ground within two cells - script function

**Parameters and execution flow:**

- 0x0E75 - type of backpack, -1 - any hue, ground - objects of the world. 2 - cells X/Y, true - closest, 4 - difference Z. Return bag - ID. Access to content is determined by the server; the team does not pick up the backpack.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.UseType(0x0E75, -1, "ground", 2, true, 4);
    if (Truth(bag != 0))
    {
        UO.AddObject("nearby_bag", bag);
    }
    else
    {
        UO.Print("No suitable ground backpack within the selected bounds");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-usetype-3-use-an-item-from-a-pre-selected-container---scenario-class"></a>
#### 3. Use an item from a pre-selected container - scenario class

**Parameters and execution flow:**

- itemType - graphic things, source - a separate serial container. The helper returns serial/0 the same as UseType. Even a found item may be prohibited by the server from being used from someone else’s or a remote container.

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
        var source = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(source == 0) || !(Truth(UO.Exists(source))))
        {
            return null;
        }

        UO.AddObject("supply", source);
        var used = UseFromNamedSupply(0x0F0C);
        if (Truth(used == 0))
        {
            UO.Print("Supply item was not found with these filters");
        }

        return null;
    }

    dynamic UseFromNamedSupply(dynamic itemType)
    {
        var source = Asc(UO.GetSerial("supply"), 0);
        if (Truth(source == 0) || !(Truth(UO.Exists(source))))
        {
            return 0;
        }

        return UO.UseType(itemType, 0, source, 2, false, 16);
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-usetype-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-usetype-uousetypetype--uousetypeinteger"></a>
#### `UO.UseType(type)` — `UO.UseType(Integer)`

**Parameters:** `type` (Integer/String)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](EN-Runtime-Helpers-D#helper-d554c24c718b2f64).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](EN-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(type, -1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type) => UseType(type, -1);
```

<a name="entry-api-uo-usetype-uousetypetype--uousetypestring"></a>
#### `UO.UseType(type)` — `UO.UseType(String)`

**Parameters:** `type` (Integer/String)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](EN-Runtime-Helpers-C#helper-cad298ba9bb0c0ae).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](EN-Runtime-Helpers-D#helper-d554c24c718b2f64): `UseType(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type) => UseType(ResolveType(type));
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypeanyany"></a>
#### `UO.UseType(type, color)` — `UO.UseType(Any,Any)`

**Parameters:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**Result:** `int` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-8#helper-810b98a09b752bc9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseType`](EN-Runtime-Helpers-4#helper-4cef1158a04f6ad1): `bridge.UseType(ResolveType(arguments[0]), arguments.Length > 1 ? Arg(1) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "usetype": return new InjectionValue(bridge.UseType(ResolveType(arguments[0]), arguments.Length > 1 ? Arg(1) : -1));
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypeintegerinteger"></a>
#### `UO.UseType(type, color)` — `UO.UseType(Integer,Integer)`

**Parameters:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](EN-Runtime-Helpers-6#helper-6a4068436c7d1372).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](EN-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(new[] { new InjectionValue(type), new InjectionValue(color) })`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type, int color) => CompactUseType(new[]

        {

            new InjectionValue(type),

            new InjectionValue(color)

        });
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypeintegerstring"></a>
#### `UO.UseType(type, color)` — `UO.UseType(Integer,String)`

**Parameters:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](EN-Runtime-Helpers-F#helper-f2568455b9f36ecf).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](EN-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(type, NumberConversions.ToInt(color))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type, string color) => UseType(type, NumberConversions.ToInt(color));
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypestringinteger"></a>
#### `UO.UseType(type, color)` — `UO.UseType(String,Integer)`

**Parameters:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](EN-Runtime-Helpers-4#helper-4664712bde2ea54b).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](EN-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(ResolveType(type), color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type, int color) => UseType(ResolveType(type), color);
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypestringstring"></a>
#### `UO.UseType(type, color)` — `UO.UseType(String,String)`

**Parameters:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](EN-Runtime-Helpers-8#helper-8a0726e6499cc3df).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](EN-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(ResolveType(type), NumberConversions.ToInt(color))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type, string color) => UseType(ResolveType(type), NumberConversions.ToInt(color));
```

<a name="entry-api-uo-usetype-uousetypetype-color-container--uousetypeanyanyany"></a>
#### `UO.UseType(type, color, container)` — `UO.UseType(Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `container` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](EN-Runtime-Helpers-E#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](EN-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a name="entry-api-uo-usetype-uousetypetype-color-container-distance--uousetypeanyanyanyany"></a>
#### `UO.UseType(type, color, container, distance)` — `UO.UseType(Any,Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](EN-Runtime-Helpers-E#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](EN-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a name="entry-api-uo-usetype-uousetypetype-color-container-distance-nearest--uousetypeanyanyanyanyany"></a>
#### `UO.UseType(type, color, container, distance, nearest)` — `UO.UseType(Any,Any,Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `nearest` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](EN-Runtime-Helpers-E#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](EN-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a name="entry-api-uo-usetype-uousetypetype-color-container-distance-nearest-maxz--uousetypeanyanyanyanyanyany"></a>
#### `UO.UseType(type, color, container, distance, nearest, maxZ)` — `UO.UseType(Any,Any,Any,Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](EN-Runtime-Helpers-E#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](EN-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-usevirtue"></a>

[Українська](UO-Commands-31#entry-api-uo-usevirtue) · [Русский](RU-UO-Commands-31#entry-api-uo-usevirtue) · [English](EN-UO-Commands-24#entry-api-uo-usevirtue) · [Deutsch](DE-UO-Commands-25#entry-api-uo-usevirtue) · [Français](FR-UO-Commands-26#entry-api-uo-usevirtue) · [Italiano](IT-UO-Commands-25#entry-api-uo-usevirtue) · [Español](ES-UO-Commands-25#entry-api-uo-usevirtue) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-usevirtue) · [日本語](JA-UO-Commands-28#entry-api-uo-usevirtue) · [한국어](KO-UO-Commands-26#entry-api-uo-usevirtue)

<a name="entry-api-uo-usevirtue-uousevirtue"></a>
## UO.UseVirtue

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-usevirtue-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.UseVirtue(object? virtueName);
```

Requests the application of virtue.

<a name="entry-api-uo-usevirtue-parameters"></a>
### Parameters

- `virtueName` — The name honor/sacrifice/valor/compassion/honesty/humility/justice/spirituality is case insensitive, with outer spaces removed, or double text ID 1..8.

<a name="entry-api-uo-usevirtue-return-value"></a>
### Return value

Numeric flag int: 1 - valid ID 1..8 sent via Send_InvokeVirtueRequest; 0 - unknown name/invalid ID. This is not confirmation of the server effect.

<a name="entry-api-uo-usevirtue-behavior"></a>
### Behavior

- The names correspond to ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing of this function uses int.TryParse, not 0x conversion.
- The team itself does not set a follow-up goal or check virtue points/availability; this is determined by the server.

<a name="entry-api-uo-usevirtue-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-usevirtue-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.UseVirtue("Honor");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-usevirtue-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests the application of virtue.

```csharp
UO.Print(UO.UseVirtue("Honor"));
```

<a name="entry-api-uo-usevirtue-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- The names correspond to ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing of this function uses int.TryParse, not 0x conversion.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.UseVirtue("1"));
    return null;
}
```

<a name="entry-api-uo-usevirtue-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The team itself does not set a follow-up goal or check virtue points/availability; this is determined by the server.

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
        var accepted = UO.UseVirtue("Honor");
        if (Truth(accepted))
        {
            UO.Print("Virtue request sent");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-usevirtue-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-usevirtue-uousevirtuevirtuename--uousevirtueany"></a>
#### `UO.UseVirtue(virtueName)` — `UO.UseVirtue(Any)`

**Parameters:** `virtueName` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-4#helper-4b1bdd32ce5382e1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseVirtue`](EN-Runtime-Helpers-F#helper-fc4696da57854248): `bridge.UseVirtue(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "usevirtue": return new InjectionValue(bridge.UseVirtue(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useworldobject"></a>

[Українська](UO-Commands-31#entry-api-uo-useworldobject) · [Русский](RU-UO-Commands-31#entry-api-uo-useworldobject) · [English](EN-UO-Commands-24#entry-api-uo-useworldobject) · [Deutsch](DE-UO-Commands-26#entry-api-uo-useworldobject) · [Français](FR-UO-Commands-26#entry-api-uo-useworldobject) · [Italiano](IT-UO-Commands-25#entry-api-uo-useworldobject) · [Español](ES-UO-Commands-25#entry-api-uo-useworldobject) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useworldobject) · [日本語](JA-UO-Commands-28#entry-api-uo-useworldobject) · [한국어](KO-UO-Commands-26#entry-api-uo-useworldobject)

<a name="entry-api-uo-useworldobject-uouseworldobject"></a>
## UO.UseWorldObject

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-useworldobject-c-signatures"></a>
### C# signatures

```csharp
void UO.UseWorldObject(object? serialOrName);
```

Enables serialOrName through GetObject and calls UseObject. The string name is an object alias, not a graphic/type name.

<a name="entry-api-uo-useworldobject-parameters"></a>
### Parameters

- `serialOrName` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.

<a name="entry-api-uo-useworldobject-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="entry-api-uo-useworldobject-behavior"></a>
### Behavior

- Registered in metadata directly to UserObject. This is a common use of serial, not searching the entire server world.
- Bridge sends the request on the game thread. Server rules apply; There is no built-in waiting for confirmation.

<a name="entry-api-uo-useworldobject-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-useworldobject-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.UseWorldObject");
UO.UseWorldObject(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-useworldobject-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Enables serialOrName through GetObject and calls UseObject. The string name is an object alias, not a graphic/type name.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UseWorldObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useworldobject-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Registered in metadata directly to UserObject. This is a common use of serial, not searching the entire server world.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UseWorldObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useworldobject-3-full-helper-function---script-class"></a>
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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UseWorldObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useworldobject-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-useworldobject-uouseworldobjectserialorname--uouseworldobjectany"></a>
#### `UO.UseWorldObject(serialOrName)` — `UO.UseWorldObject(Any)`

**Parameters:** `serialOrName` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.UserObject`](EN-Runtime-Helpers-5#helper-52925042db245568).
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](EN-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(GetObject(serialOrName))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(serialOrName)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void UserObject(InjectionValue serialOrName)

            => UseObject(GetObject(serialOrName));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-userobject"></a>

[Українська](UO-Commands-31#entry-api-uo-userobject) · [Русский](RU-UO-Commands-31#entry-api-uo-userobject) · [English](EN-UO-Commands-24#entry-api-uo-userobject) · [Deutsch](DE-UO-Commands-26#entry-api-uo-userobject) · [Français](FR-UO-Commands-26#entry-api-uo-userobject) · [Italiano](IT-UO-Commands-25#entry-api-uo-userobject) · [Español](ES-UO-Commands-25#entry-api-uo-userobject) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-userobject) · [日本語](JA-UO-Commands-28#entry-api-uo-userobject) · [한국어](KO-UO-Commands-26#entry-api-uo-userobject)

<a name="entry-api-uo-userobject-uouserobject"></a>
## UO.UserObject

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-userobject-c-signatures"></a>
### C# signatures

```csharp
void UO.UserObject(object? serialOrName);
```

Enables serialOrName through GetObject and calls UseObject. The string name is an object alias, not a graphic/type name.

<a name="entry-api-uo-userobject-parameters"></a>
### Parameters

- `serialOrName` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.

<a name="entry-api-uo-userobject-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="entry-api-uo-userobject-behavior"></a>
### Behavior

- Same usage path as UO.UseWorldObject. The command does not create a custom object or add the name AddObject.
- Bridge sends the request on the game thread. Server rules apply; There is no built-in waiting for confirmation.

<a name="entry-api-uo-userobject-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-userobject-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.UserObject");
UO.UserObject(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-userobject-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Enables serialOrName through GetObject and calls UseObject. The string name is an object alias, not a graphic/type name.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UserObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-userobject-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Same usage path as UO.UseWorldObject. The command does not create a custom object or add the name AddObject.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UserObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-userobject-3-full-helper-function---script-class"></a>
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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UserObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-userobject-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-userobject-uouserobjectserialorname--uouserobjectany"></a>
#### `UO.UserObject(serialOrName)` — `UO.UserObject(Any)`

**Parameters:** `serialOrName` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.UserObject`](EN-Runtime-Helpers-5#helper-52925042db245568).
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](EN-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(GetObject(serialOrName))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(serialOrName)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void UserObject(InjectionValue serialOrName)

            => UseObject(GetObject(serialOrName));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-userstaticexists"></a>

[Українська](UO-Commands-31#entry-api-uo-userstaticexists) · [Русский](RU-UO-Commands-31#entry-api-uo-userstaticexists) · [English](EN-UO-Commands-24#entry-api-uo-userstaticexists) · [Deutsch](DE-UO-Commands-26#entry-api-uo-userstaticexists) · [Français](FR-UO-Commands-26#entry-api-uo-userstaticexists) · [Italiano](IT-UO-Commands-25#entry-api-uo-userstaticexists) · [Español](ES-UO-Commands-25#entry-api-uo-userstaticexists) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-userstaticexists) · [日本語](JA-UO-Commands-28#entry-api-uo-userstaticexists) · [한국어](KO-UO-Commands-26#entry-api-uo-userstaticexists)

<a name="entry-api-uo-userstaticexists-uouserstaticexists"></a>
## UO.UserStaticExists

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-userstaticexists-c-signatures"></a>
### C# signatures

```csharp
int UO.UserStaticExists(object? id);
```

Checks for the presence of ID in user static records.

<a name="entry-api-uo-userstaticexists-parameters"></a>
### Parameters

- `id` - int ID AddUserStatic; not graphic/type and not serial.

<a name="entry-api-uo-userstaticexists-return-value"></a>
### Return value

Numerical flag int: 1 - the key is in the state. UserStatics, 0 - absent.

<a name="entry-api-uo-userstaticexists-behavior"></a>
### Behavior

- Only ContainsKey is checked in the runtime dictionary. The visibility of an object on the map, the successful creation of a bridge object, and the server world are not checked.
- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.
- The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope. A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

<a name="entry-api-uo-userstaticexists-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-userstaticexists-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.UserStaticExists(1);
UO.Print("UserStaticExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-userstaticexists-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Checks for the presence of ID in user static records.

```csharp
UO.Print(UO.UserStaticExists(1));
```

<a name="entry-api-uo-userstaticexists-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Only ContainsKey is checked in the runtime dictionary. The visibility of an object on the map, the successful creation of a bridge object, and the server world are not checked.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-userstaticexists-3-full-helper-function---script-class"></a>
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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.UserStaticExists(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-userstaticexists-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-userstaticexists-uouserstaticexistsid--uouserstaticexistsany"></a>
#### `UO.UserStaticExists(id)` — `UO.UserStaticExists(Any)`

**Parameters:** `id` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.UserStaticExists`](EN-Runtime-Helpers-E#helper-ea378349ef2393b3).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int UserStaticExists(InjectionValue id)

            => state.UserStatics.ContainsKey(NumberConversions.ToInt(id)) ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-vendormenu"></a>

[Українська](UO-Commands-31#entry-api-uo-vendormenu) · [Русский](RU-UO-Commands-31#entry-api-uo-vendormenu) · [English](EN-UO-Commands-24#entry-api-uo-vendormenu) · [Deutsch](DE-UO-Commands-26#entry-api-uo-vendormenu) · [Français](FR-UO-Commands-26#entry-api-uo-vendormenu) · [Italiano](IT-UO-Commands-25#entry-api-uo-vendormenu) · [Español](ES-UO-Commands-25#entry-api-uo-vendormenu) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-vendormenu) · [日本語](JA-UO-Commands-28#entry-api-uo-vendormenu) · [한국어](KO-UO-Commands-26#entry-api-uo-vendormenu)

<a name="entry-api-uo-vendormenu-uovendormenu"></a>
## UO.VendorMenu

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-vendormenu-c-signatures"></a>
### C# signatures

```csharp
void UO.VendorMenu(object? vendor);
void UO.VendorMenu(object? menu, object? choice);
```

Uses a seller or registers a permanent menu hook.

<a name="entry-api-uo-vendormenu-parameters"></a>
### Parameters

- `vendor` — Form with one argument: serial/alias of the seller object.
- `menu` — A form with two arguments: a title and a menu element, both as text. This is a different operation; the first argument is not serial.
- `choice` — A form with two arguments: a title and a menu element, both as text. This is a different operation; the first argument is not serial.

<a name="entry-api-uo-vendormenu-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="entry-api-uo-vendormenu-behavior"></a>
### Behavior

- One argument calls bridge.UseObject. The two arguments call bridge.AddMenuHook(menu,choice,true), where true means a repeatable hook.
- One argument uses the vendor object. Two arguments only register a repeating autoanswer until the owner ends or explicit cancellation; they do not buy or sell automatically. The server supplies the menu.
- The first open menu and first item containing the requested substrings are selected, ignoring case. An empty string matches any text; numeric text is a substring, not an index. A successful selection sends a reply and closes the menu. A single-use rule is consumed after selection; a repeating rule can match again. Both expire when their owner ends or on explicit cancellation.


<!-- MENU-HOOK-OWNER-LIFETIME -->
<a name="entry-api-uo-vendormenu-autoanswer-lifetime"></a>
### Autoanswer lifetime

A script-created rule belongs to that execution and the current named background invocation. Stop, normal completion or an unhandled exception of its owner automatically expires that owner’s rules.

`UO.WaitMenu` consumes each rule after a successful selection. `UO.AutoMenu` and the two-argument `UO.VendorMenu` can reply repeatedly only while their owner is active. “Persistent” means repeatable within that lifetime.

Stopping a background invocation preserves the main procedure’s rules, other scripts’ rules and manual console settings. `UO.CancelMenu()` remains an explicit clear of all autoanswers in this client; do not add it to `finally` for owner cleanup.

`UO.MenuHookPresent()` removes expired registrations and returns `1` if this client has any active rule from any owner, otherwise `0`.

In examples that register a rule, `UO.Wait(10000)` keeps its owner active during a 10-second wait. This does not open a menu: open the appropriate game object during that time. Any unused rule expires when its owner finishes.

<!-- END-MENU-HOOK-OWNER-LIFETIME -->

<a name="entry-api-uo-vendormenu-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-vendormenu-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.VendorMenu");
UO.VendorMenu("lasttarget");
```

<a name="entry-api-uo-vendormenu-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Uses a seller or registers a permanent menu hook.

```csharp
if (Truth(UO.Exists("lasttarget")))
{
    UO.VendorMenu("lasttarget");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-vendormenu-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- One argument calls bridge.UseObject. The two arguments call bridge.AddMenuHook(menu,choice,true), where true means a repeatable hook.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.VendorMenu("Vendor", "Buy");
    // Keep the owner active while waiting for the menu.
    UO.Wait(10000);
    return null;
}
```

<a name="entry-api-uo-vendormenu-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The two-argument form replies repeatedly only while its owner is active. The server supplies the menu; the command does not buy or sell.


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
        UO.VendorMenu("Vendor", "Buy");
        UO.Print(UO.MenuHookPresent());
        // Keep the owner active while waiting for the menu.
        UO.Wait(10000);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-vendormenu-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-vendormenu-uovendormenuvendor--uovendormenuany"></a>
#### `UO.VendorMenu(vendor)` — `UO.VendorMenu(Any)`

**Parameters:** `vendor` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-3#helper-33895f859f1c4a3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](EN-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](EN-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](EN-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<a name="entry-api-uo-vendormenu-uovendormenumenu-choice--uovendormenuanyany"></a>
#### `UO.VendorMenu(menu, choice)` — `UO.VendorMenu(Any,Any)`

**Parameters:** `menu` (Any), `choice` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-3#helper-33895f859f1c4a3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](EN-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](EN-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](EN-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-version"></a>

[Українська](UO-Commands-31#entry-api-uo-version) · [Русский](RU-UO-Commands-31#entry-api-uo-version) · [English](EN-UO-Commands-24#entry-api-uo-version) · [Deutsch](DE-UO-Commands-26#entry-api-uo-version) · [Français](FR-UO-Commands-26#entry-api-uo-version) · [Italiano](IT-UO-Commands-25#entry-api-uo-version) · [Español](ES-UO-Commands-26#entry-api-uo-version) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-version) · [日本語](JA-UO-Commands-28#entry-api-uo-version) · [한국어](KO-UO-Commands-26#entry-api-uo-version)

<a name="entry-api-uo-version-uoversion"></a>
## UO.Version

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-version-c-signatures"></a>
### C# signatures

```csharp
void UO.Version();
```

Prints the name and runtime version of the product.

<a name="entry-api-uo-version-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-version-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="entry-api-uo-version-behavior"></a>
### Behavior

- ExecuteLegacyManualAlias outputs bridge.RuntimeProductName and bridge.RuntimeProductVersion via SystemMessage. This is a log string, not the version number returned.
- Modifies or displays only the specified local data. This command does not have server confirmation.

<a name="entry-api-uo-version-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-version-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Version");
UO.Version();
```

<a name="entry-api-uo-version-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Prints the name and runtime version of the product.

```csharp
UO.Version();
```

<a name="entry-api-uo-version-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteLegacyManualAlias outputs bridge.RuntimeProductName and bridge.RuntimeProductVersion via SystemMessage. This is a log string, not the version number returned.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Version();
    UO.Help();
    return null;
}
```

<a name="entry-api-uo-version-3-full-helper-function---script-class"></a>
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
        UO.Version();
        UO.Print(UO.GetUserCodepage());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-version-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-version-uoversion--uoversion"></a>
#### `UO.Version()` — `UO.Version()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-0#helper-00ae4218cfb47a48).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](EN-Runtime-Helpers-A#helper-a0531e710e3c33a8): `bridge.RuntimeProductName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](EN-Runtime-Helpers-0#helper-0582d841b89f6032): `bridge.RuntimeProductVersion`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "version": SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}"); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-viewrange"></a>

<a name="entry-api-uo-viewrange-uo-viewrange"></a>
<a name="entry-api-uo-viewrange-uoviewrange"></a>
## UO.ViewRange

[Entry-point implementation](EN-Runtime-Entry-Points#entry-uo-viewrange)

[Українська](UO-Topic-gameplay-settings#uo-viewrange) · [English](EN-UO-Topic-gameplay-settings#uo-viewrange) · [Русский](RU-UO-Topic-gameplay-settings#uo-viewrange) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-viewrange) · [Français](FR-UO-Topic-gameplay-settings#uo-viewrange) · [Italiano](IT-UO-Topic-gameplay-settings#uo-viewrange) · [Español](ES-UO-Topic-gameplay-settings#uo-viewrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-viewrange) · [日本語](JA-UO-Topic-gameplay-settings#uo-viewrange) · [한국어](KO-UO-Topic-gameplay-settings#uo-viewrange)

<a name="entry-api-uo-viewrange-uo-viewrange-signatures"></a>
<a name="entry-api-uo-viewrange-c-signatures"></a>
### C# signatures

```csharp
int UO.ViewRange();
void UO.ViewRange(int value);
```

<a name="entry-api-uo-viewrange-uo-viewrange-purpose"></a>
<a name="entry-api-uo-viewrange-purpose"></a>
### Purpose

Read without arguments; change with one argument — requested visibility range.

<a name="entry-api-uo-viewrange-uo-viewrange-parameters"></a>
<a name="entry-api-uo-viewrange-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `int` | requested visibility range. world tiles. The value is clamped to 5…24. |

No parameters. → getter.

<a name="entry-api-uo-viewrange-uo-viewrange-returns"></a>
<a name="entry-api-uo-viewrange-return-value"></a>
### Return value

`int` — The current value; reading does not start an action. The setter returns void.

Default: `18`.

<a name="entry-api-uo-viewrange-uo-viewrange-ownership"></a>
<a name="entry-api-uo-viewrange-ownership"></a>
### Ownership

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="entry-api-uo-viewrange-uo-viewrange-behavior"></a>
<a name="entry-api-uo-viewrange-actual-behavior"></a>
### Actual behavior

The client sends a `0xC8` range request: the maximum of GUI range, active script ranges and explicitly configured chat range. Finishing an owner releases its request. The server ACK caps retained objects without rewriting GUI/script requests. `FindDistance` is separate.

`BadNewbieGameplayContexts.RefreshSessionViewRange → Send_ClientViewRange (0xC8) → World.EffectiveObjectViewRange`.

<a name="entry-api-uo-viewrange-uo-viewrange-examples"></a>
<a name="entry-api-uo-viewrange-standalone-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
int current = UO.ViewRange();
UO.Print("ViewRange: " + current);
```

```csharp
UO.FindDistance(7);
UO.ViewRange(22);
UO.Print("Visibility: " + UO.ViewRange());
UO.Print("Find distance is separate: " + UO.FindDistance());
UO.Wait(2500);
```

<a name="entry-api-uo-viewrange-uo-viewrange-chat"></a>
<a name="entry-api-uo-viewrange-through-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,ViewRange
,ViewRange 22
```

<a name="entry-api-uo-viewrange-uo-viewrange-related"></a>
<a name="entry-api-uo-viewrange-related-commands"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings)


<a name="entry-api-uo-waitforclienttargetresponse"></a>

[Українська](UO-Commands-31#entry-api-uo-waitforclienttargetresponse) · [Русский](RU-UO-Commands-31#entry-api-uo-waitforclienttargetresponse) · [English](EN-UO-Commands-24#entry-api-uo-waitforclienttargetresponse) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitforclienttargetresponse) · [Français](FR-UO-Commands-26#entry-api-uo-waitforclienttargetresponse) · [Italiano](IT-UO-Commands-25#entry-api-uo-waitforclienttargetresponse) · [Español](ES-UO-Commands-26#entry-api-uo-waitforclienttargetresponse) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitforclienttargetresponse) · [日本語](JA-UO-Commands-28#entry-api-uo-waitforclienttargetresponse) · [한국어](KO-UO-Commands-26#entry-api-uo-waitforclienttargetresponse)

<a name="entry-api-uo-waitforclienttargetresponse-uowaitforclienttargetresponse"></a>
## UO.WaitForClientTargetResponse

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-waitforclienttargetresponse-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.WaitForClientTargetResponse(object? maxWaitTimeMS);
```

Waits for local selection ClientRequestObjectTarget/ClientRequestTileTarget to complete.

<a name="entry-api-uo-waitforclienttargetresponse-parameters"></a>
### Parameters

- `maxWaitTimeMS` — Maximum time in milliseconds. 0 and negative values ​​give one check, without waiting indefinitely.

<a name="entry-api-uo-waitforclienttargetresponse-return-value"></a>
### Return value

int 1 - response has already been received, including cancellation; 0 - timeout has expired. For 1, still check the length of ClientTargetResponse. With 0 the cursor itself does not close automatically.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-waitforclienttargetresponse-behavior"></a>
### Behavior

- The native engine resumes the wait when the target state changes. Stopping the script interrupts the wait.
- Without the previous ClientRequest* the new selection does not start.

<a name="entry-api-uo-waitforclienttargetresponse-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-waitforclienttargetresponse-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.WaitForClientTargetResponse(5000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-waitforclienttargetresponse-1-select-an-item-or-character---direct-script"></a>
#### 1. Select an item or character - direct script

**Parameters and execution flow:**

- 5000 — click waiting timeout in milliseconds. The new query resets the previous result.
- An array of five fields indicates the selected object. result[0] is serial, not type.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitforclienttargetresponse-2-read-the-coordinates-of-the-selected-tile---script-function"></a>
#### 2. Read the coordinates of the selected tile - script function

**Parameters and execution flow:**

- result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. The world tile has a serial result[0] equal to 0.
- Type, coordinates and serial are separate fields. There is no static layer index in this array.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestTileTarget();
    if (Truth(UO.WaitForClientTargetResponse(5000)))
    {
        var result = UO.ClientTargetResponse();
        if (Truth(ArrayLength(result) == 5))
        {
            UO.Print("Type: " + UO.Int2Hex(result[1]));
            UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitforclienttargetresponse-3-separate-timeout-from-full-response-structure---script-class"></a>
#### 3. Separate timeout from full response structure - script class

**Parameters and execution flow:**

- The timeout is specified in milliseconds. A successful wait means a response, the content of which must be checked separately.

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
        UO.ClientRequestTileTarget();
        int ready = UO.WaitForClientTargetResponse(3000);
        if (ready == 0)
        {
            UO.CancelTarget();
            UO.Print("Selection timed out");
            return false;
        }

        var response = (object? [])UO.ClientTargetResponse();
        if (response.Length != 5)
            return false;
        UO.Print($"Tile coordinates: {response[2]}, {response[3]}, {response[4]}");
        return true;
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitforclienttargetresponse-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-waitforclienttargetresponse-uowaitforclienttargetresponsemaxwaittimems--uowaitforclienttargetresponseany"></a>
#### `UO.WaitForClientTargetResponse(maxWaitTimeMS)` — `UO.WaitForClientTargetResponse(Any)`

**Parameters:** `maxWaitTimeMS` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-2#helper-20001757852bc73e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitForClientTargetResponse`](EN-Runtime-Helpers-A#helper-a69013b2bfee3b54): `bridge.WaitForClientTargetResponse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "waitforclienttargetresponse": return new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waitgumpcheck"></a>

[Українська](UO-Commands-31#entry-api-uo-waitgumpcheck) · [Русский](RU-UO-Commands-31#entry-api-uo-waitgumpcheck) · [English](EN-UO-Commands-24#entry-api-uo-waitgumpcheck) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitgumpcheck) · [Français](FR-UO-Commands-26#entry-api-uo-waitgumpcheck) · [Italiano](IT-UO-Commands-25#entry-api-uo-waitgumpcheck) · [Español](ES-UO-Commands-26#entry-api-uo-waitgumpcheck) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitgumpcheck) · [日本語](JA-UO-Commands-28#entry-api-uo-waitgumpcheck) · [한국어](KO-UO-Commands-26#entry-api-uo-waitgumpcheck)

<a name="entry-api-uo-waitgumpcheck-uowaitgumpcheck"></a>
## UO.WaitGumpCheck

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-waitgumpcheck-c-signatures"></a>
### C# signatures

```csharp
void UO.WaitGumpCheck(object? index, object? state);
void UO.WaitGumpCheck(object? index, object? state, object? index2, object? state2);
void UO.WaitGumpCheck(object? index, object? state, object? index2, object? state2, object? index3, object? state3);
```

Changes up to three checkbox fields of the current gump.

<a name="entry-api-uo-waitgumpcheck-parameters"></a>
### Parameters

- `index` — int ID element or zero index, like SetGump. The arguments come in pairs: selector, value.
- `index2` — int ID element or zero index, like SetGump. The arguments come in pairs: selector, value.
- `index3` — int ID element or zero index, like SetGump. The arguments come in pairs: selector, value.
- `state` — Field value through ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts text.
- `state2` — Field value through ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts text.
- `state3` — Field value through ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts text.

<a name="entry-api-uo-waitgumpcheck-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="entry-api-uo-waitgumpcheck-behavior"></a>
### Behavior

- ExecuteLegacyManualAlias goes through the arguments in pairs and calls SetGumpValue(-1, "checkbox", selector, value) for each one. All registered forms are 2, 4 or 6 arguments.
- The name UO.Wait does not mean waiting: there is no blocking and no queue for future gump. If the field is missing, an error is displayed. The button response is not sent.

<a name="entry-api-uo-waitgumpcheck-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-waitgumpcheck-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.WaitGumpCheck");
UO.WaitGumpCheck(0, 1);
```

<a name="entry-api-uo-waitgumpcheck-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Changes up to three checkbox fields of the current gump.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpCheck(0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitgumpcheck-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteLegacyManualAlias goes through the arguments in pairs and calls SetGumpValue(-1, "checkbox", selector, value) for each one. All registered forms are 2, 4 or 6 arguments.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpCheck(0, 1, 1, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitgumpcheck-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The name UO.Wait does not mean waiting: there is no blocking and no queue for future gump. If the field is missing, an error is displayed. The button response is not sent.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.WaitGumpCheck(0, 1, 1, 0, 2, 1);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitgumpcheck-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-waitgumpcheck-uowaitgumpcheckindex-state--uowaitgumpcheckanyany"></a>
#### `UO.WaitGumpCheck(index, state)` — `UO.WaitGumpCheck(Any,Any)`

**Parameters:** `index` (Any), `state` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-B#helper-b7ec0a930ff0afa7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](EN-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "waitgumpcheck":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1));

                    break;
```

<a name="entry-api-uo-waitgumpcheck-uowaitgumpcheckindex-state-index2-state2--uowaitgumpcheckanyanyanyany"></a>
#### `UO.WaitGumpCheck(index, state, index2, state2)` — `UO.WaitGumpCheck(Any,Any,Any,Any)`

**Parameters:** `index` (Any), `state` (Any), `index2` (Any), `state2` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-B#helper-b7ec0a930ff0afa7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](EN-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "waitgumpcheck":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1));

                    break;
```

<a name="entry-api-uo-waitgumpcheck-uowaitgumpcheckindex-state-index2-state2-index3-state3--uowaitgumpcheckanyanyanyanyanyany"></a>
#### `UO.WaitGumpCheck(index, state, index2, state2, index3, state3)` — `UO.WaitGumpCheck(Any,Any,Any,Any,Any,Any)`

**Parameters:** `index` (Any), `state` (Any), `index2` (Any), `state2` (Any), `index3` (Any), `state3` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-B#helper-b7ec0a930ff0afa7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](EN-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "waitgumpcheck":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waitgumpentry"></a>

[Українська](UO-Commands-31#entry-api-uo-waitgumpentry) · [Русский](RU-UO-Commands-31#entry-api-uo-waitgumpentry) · [English](EN-UO-Commands-24#entry-api-uo-waitgumpentry) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitgumpentry) · [Français](FR-UO-Commands-26#entry-api-uo-waitgumpentry) · [Italiano](IT-UO-Commands-26#entry-api-uo-waitgumpentry) · [Español](ES-UO-Commands-26#entry-api-uo-waitgumpentry) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitgumpentry) · [日本語](JA-UO-Commands-28#entry-api-uo-waitgumpentry) · [한국어](KO-UO-Commands-27#entry-api-uo-waitgumpentry)

<a name="entry-api-uo-waitgumpentry-uowaitgumpentry"></a>
## UO.WaitGumpEntry

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-waitgumpentry-c-signatures"></a>
### C# signatures

```csharp
void UO.WaitGumpEntry(object? index, object? text);
void UO.WaitGumpEntry(object? index, object? text, object? index2, object? text2);
void UO.WaitGumpEntry(object? index, object? text, object? index2, object? text2, object? index3, object? text3);
```

Changes up to three textentry fields of the current gump.

<a name="entry-api-uo-waitgumpentry-parameters"></a>
### Parameters

- `index` — int ID element or zero index, like SetGump. The arguments come in pairs: selector, value.
- `index2` — int ID element or zero index, like SetGump. The arguments come in pairs: selector, value.
- `index3` — int ID element or zero index, like SetGump. The arguments come in pairs: selector, value.
- `text` — Field value through ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts text.
- `text2` — Field value through ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts text.
- `text3` — Field value through ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts text.

<a name="entry-api-uo-waitgumpentry-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="entry-api-uo-waitgumpentry-behavior"></a>
### Behavior

- ExecuteLegacyManualAlias goes through the arguments in pairs and calls SetGumpValue(-1, "textentry", selector, value) for each. All registered forms are 2, 4 or 6 arguments.
- The name UO.Wait does not mean waiting: there is no blocking and no queue for future gump. If the field is missing, an error is displayed. The button response is not sent.

<a name="entry-api-uo-waitgumpentry-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-waitgumpentry-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.WaitGumpEntry");
UO.WaitGumpEntry(0, "Example");
```

<a name="entry-api-uo-waitgumpentry-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Changes up to three textentry fields of the current gump.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpEntry(0, "Example");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitgumpentry-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteLegacyManualAlias goes through the arguments in pairs and calls SetGumpValue(-1, "textentry", selector, value) for each. All registered forms are 2, 4 or 6 arguments.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpEntry(0, "First", 1, "Second");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitgumpentry-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The name UO.Wait does not mean waiting: there is no blocking and no queue for future gump. If the field is missing, an error is displayed. The button response is not sent.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.WaitGumpEntry(0, "First", 1, "Second", 2, "Third");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitgumpentry-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-waitgumpentry-uowaitgumpentryindex-text--uowaitgumpentryanyany"></a>
#### `UO.WaitGumpEntry(index, text)` — `UO.WaitGumpEntry(Any,Any)`

**Parameters:** `index` (Any), `text` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-1#helper-13f003c9fc271734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](EN-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "waitgumpentry":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1));

                    break;
```

<a name="entry-api-uo-waitgumpentry-uowaitgumpentryindex-text-index2-text2--uowaitgumpentryanyanyanyany"></a>
#### `UO.WaitGumpEntry(index, text, index2, text2)` — `UO.WaitGumpEntry(Any,Any,Any,Any)`

**Parameters:** `index` (Any), `text` (Any), `index2` (Any), `text2` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-1#helper-13f003c9fc271734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](EN-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "waitgumpentry":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1));

                    break;
```

<a name="entry-api-uo-waitgumpentry-uowaitgumpentryindex-text-index2-text2-index3-text3--uowaitgumpentryanyanyanyanyanyany"></a>
#### `UO.WaitGumpEntry(index, text, index2, text2, index3, text3)` — `UO.WaitGumpEntry(Any,Any,Any,Any,Any,Any)`

**Parameters:** `index` (Any), `text` (Any), `index2` (Any), `text2` (Any), `index3` (Any), `text3` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-1#helper-13f003c9fc271734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](EN-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "waitgumpentry":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waitjournalline"></a>

[Українська](UO-Commands-31#entry-api-uo-waitjournalline) · [Русский](RU-UO-Commands-31#entry-api-uo-waitjournalline) · [English](EN-UO-Commands-24#entry-api-uo-waitjournalline) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitjournalline) · [Français](FR-UO-Commands-26#entry-api-uo-waitjournalline) · [Italiano](IT-UO-Commands-26#entry-api-uo-waitjournalline) · [Español](ES-UO-Commands-26#entry-api-uo-waitjournalline) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitjournalline) · [日本語](JA-UO-Commands-28#entry-api-uo-waitjournalline) · [한국어](KO-UO-Commands-27#entry-api-uo-waitjournalline)

<a name="entry-api-uo-waitjournalline-uowaitjournalline"></a>
## UO.WaitJournalLine

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-waitjournalline-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.WaitJournalLine(object? startTime, object? str, object? maxWaitTimeMS);
```

Waits for a suitable message in the local log.

<a name="entry-api-uo-waitjournalline-parameters"></a>
### Parameters

- `startTime` - Required start label: int Now() in milliseconds, 0 - start of execution. Also accepted is double OLE date from LineTime (modern dates 20000…100000 days). Whole 20000…100000 are always milliseconds, not a date. Do not convey the age of the entry.
- `str` — The searched substring or several alternatives via |, for example success|failed. Spaces at the edges of each alternative are removed, empty alternatives are skipped. This is plain text, not a regular expression. Use a non-empty template. Case insensitive search.
- `maxWaitTimeMS` — Mandatory int timeout in milliseconds; a positive value limits the wait, 0 means wait without limit. Negative values ​​are limited to 0. Stopping the script interrupts the wait.

<a name="entry-api-uo-waitjournalline-return-value"></a>
### Return value

bool - true if the text is found, false if there is a positive timeout without a match. This is not an index or a quantity. Boolean values ​​can also be displayed as 1/0 in the script.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-waitjournalline-behavior"></a>
### Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of a single entry in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- Waits for text in the ordinary or system journal. `startTime` sets the start of the search. The timeout uses elapsed time and is unaffected by system clock adjustments. Journal changes wake the client, with fallback polling capped at 25 ms and at the time remaining.
- To filter only system strings, use WaitJournalLineSystem.

<a name="entry-api-uo-waitjournalline-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-waitjournalline-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.WaitJournalLine(Now(), "success|failed", 3000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-waitjournalline-1-waiting-after-a-saved-label---direct-script"></a>
#### 1. Waiting after a saved label - direct script

**Parameters and execution flow:**

- started — the limit before waiting. 3000 — maximum wait in milliseconds. The pattern contains two outcomes.
- false — text was not found within this period; the server could have used different wording.

```csharp
var started = Now();
var found = UO.WaitJournalLine(started, "success|failed", 3000);
if (Truth(found))
{
    UO.Print(UO.GetFoundedText());
}
else
{
    UO.Print("Timeout");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitjournalline-2-short-check-from-start-of-execution---script-function"></a>
#### 2. Short check from start of execution - script function

**Parameters and execution flow:**

- 0 - start of runtime, not disabling timeout. 100 - timeout.
- The found line may already be in the log before the call.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitJournalLine(0, "notice", 100)))
    {
        var author = UO.LineName();
        UO.Print(author);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitjournalline-3-calendar-boundary-of-selected-row---script-class"></a>
#### 3. Calendar Boundary of Selected Row - Script Class

**Parameters and execution flow:**

- stamp saves double LineTime without Convert.ToInt32/Convert.ToString: This is a calendar date, not Now(). 1500 — milliseconds to wait.
- The border is turned on. The selected string itself may be suitable if it contains response.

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
        if (Truth(UO.LineIndex() >= 0))
        {
            var stamp = UO.LineTime();
            var found = UO.WaitJournalLine(stamp, "response", 1500);
            UO.Print(Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-waitjournalline-uo-waitjournalline-execution"></a>
<a name="entry-api-uo-waitjournalline-engine-execution"></a>
### Engine execution

- [`WaitJournalLine`](EN-Runtime-Helpers-A#helper-ac3cd057f080e6dd). Waits for text in the ordinary or system journal. `startTime` sets the start of the search. The timeout uses elapsed time and is unaffected by system clock adjustments. Journal changes wake the client, with fallback polling capped at 25 ms and at the time remaining.

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitjournalline-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-waitjournalline-uowaitjournallinestarttime-str-maxwaittimems--uowaitjournallineanyanyany"></a>
#### `UO.WaitJournalLine(startTime, str, maxWaitTimeMS)` — `UO.WaitJournalLine(Any,Any,Any)`

**Parameters:** `startTime` (Any), `str` (Any), `maxWaitTimeMS` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-9#helper-911c15a87399e5ef).
- [`InjectionScript.Runtime.InjectionApiUO.WaitJournalLine`](EN-Runtime-Helpers-A#helper-ac3cd057f080e6dd): `WaitJournalLine(arguments, false)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "waitjournalline": return WaitJournalLine(arguments, false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waitjournallinesystem"></a>

[Українська](UO-Commands-31#entry-api-uo-waitjournallinesystem) · [Русский](RU-UO-Commands-31#entry-api-uo-waitjournallinesystem) · [English](EN-UO-Commands-24#entry-api-uo-waitjournallinesystem) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitjournallinesystem) · [Français](FR-UO-Commands-26#entry-api-uo-waitjournallinesystem) · [Italiano](IT-UO-Commands-26#entry-api-uo-waitjournallinesystem) · [Español](ES-UO-Commands-26#entry-api-uo-waitjournallinesystem) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitjournallinesystem) · [日本語](JA-UO-Commands-28#entry-api-uo-waitjournallinesystem) · [한국어](KO-UO-Commands-27#entry-api-uo-waitjournallinesystem)

<a name="entry-api-uo-waitjournallinesystem-uowaitjournallinesystem"></a>
## UO.WaitJournalLineSystem

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-waitjournallinesystem-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.WaitJournalLineSystem(object? startTime, object? str, object? maxWaitTimeMS);
```

Waits for a suitable message with the name of the author System.

<a name="entry-api-uo-waitjournallinesystem-parameters"></a>
### Parameters

- `startTime` - Required start label: int Now() in milliseconds, 0 - start of execution. Also accepted is double OLE date from LineTime (modern dates 20000…100000 days). Whole 20000…100000 are always milliseconds, not a date. Do not convey the age of the entry.
- `str` — The searched substring or several alternatives via |, for example success|failed. Spaces at the edges of each alternative are removed, empty alternatives are skipped. This is plain text, not a regular expression. Use a non-empty template. Case insensitive search.
- `maxWaitTimeMS` — Mandatory int timeout in milliseconds; a positive value limits the wait, 0 means wait without limit. Negative values ​​are limited to 0. Stopping the script interrupts the wait.

<a name="entry-api-uo-waitjournallinesystem-return-value"></a>
### Return value

bool - true if the text is found, false if there is a positive timeout without a match. This is not an index or a quantity. Boolean values ​​can also be displayed as 1/0 in the script.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-waitjournallinesystem-behavior"></a>
### Behavior

- Search and Journal/GetJournal/LastJournalMessage save the text and fields of a single entry in the current script. New messages do not replace these fields. If a record is evicted from a limited journal, the retained fields remain, but LineIndex/GetFoundedTextIndex return -1. The next search or read selects another entry; an unsuccessful search, an invalid index, and clearing through this script reset the selection.
- Waits for text in the ordinary or system journal. `startTime` sets the start of the search. The timeout uses elapsed time and is unaffected by system clock adjustments. Journal changes wake the client, with fallback polling capped at 25 ms and at the time remaining.
- In this adaptation, System is identified by the name of the author, case insensitive; The team works with the general journal ClassicUO.

<a name="entry-api-uo-waitjournallinesystem-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-waitjournallinesystem-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.WaitJournalLineSystem(Now(), "success|failed", 3000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-waitjournallinesystem-1-waiting-after-a-saved-label---direct-script"></a>
#### 1. Waiting after a saved label - direct script

**Parameters and execution flow:**

- started — the limit before waiting. 3000 — maximum wait in milliseconds. The pattern contains two outcomes.
- false — text was not found within this period; the server could have used different wording.

```csharp
var started = Now();
var found = UO.WaitJournalLineSystem(started, "success|failed", 3000);
if (Truth(found))
{
    UO.Print(UO.GetFoundedText());
}
else
{
    UO.Print("Timeout");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitjournallinesystem-2-short-check-from-start-of-execution---script-function"></a>
#### 2. Short check from start of execution - script function

**Parameters and execution flow:**

- 0 - start of runtime, not disabling timeout. 100 - timeout.
- The found line may already be in the log before the call.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitJournalLineSystem(0, "notice", 100)))
    {
        var author = UO.LineName();
        UO.Print(author);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitjournallinesystem-3-calendar-boundary-of-selected-row---script-class"></a>
#### 3. Calendar Boundary of Selected Row - Script Class

**Parameters and execution flow:**

- stamp saves double LineTime without Convert.ToInt32/Convert.ToString: This is a calendar date, not Now(). 1500 — milliseconds to wait.
- The border is turned on. The selected string itself may be suitable if it contains response.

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
        if (Truth(UO.LineIndex() >= 0))
        {
            var stamp = UO.LineTime();
            var found = UO.WaitJournalLineSystem(stamp, "response", 1500);
            UO.Print(Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-waitjournallinesystem-uo-waitjournallinesystem-execution"></a>
<a name="entry-api-uo-waitjournallinesystem-engine-execution"></a>
### Engine execution

- [`WaitJournalLine`](EN-Runtime-Helpers-A#helper-ac3cd057f080e6dd). Waits for text in the ordinary or system journal. `startTime` sets the start of the search. The timeout uses elapsed time and is unaffected by system clock adjustments. Journal changes wake the client, with fallback polling capped at 25 ms and at the time remaining.

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitjournallinesystem-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-waitjournallinesystem-uowaitjournallinesystemstarttime-str-maxwaittimems--uowaitjournallinesystemanyanyany"></a>
#### `UO.WaitJournalLineSystem(startTime, str, maxWaitTimeMS)` — `UO.WaitJournalLineSystem(Any,Any,Any)`

**Parameters:** `startTime` (Any), `str` (Any), `maxWaitTimeMS` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-E#helper-e4dd831d14b438d2).
- [`InjectionScript.Runtime.InjectionApiUO.WaitJournalLine`](EN-Runtime-Helpers-A#helper-ac3cd057f080e6dd): `WaitJournalLine(arguments, true)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "waitjournallinesystem": return WaitJournalLine(arguments, true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waitmenu"></a>

[Українська](UO-Commands-31#entry-api-uo-waitmenu) · [Русский](RU-UO-Commands-32#entry-api-uo-waitmenu) · [English](EN-UO-Commands-24#entry-api-uo-waitmenu) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitmenu) · [Français](FR-UO-Commands-27#entry-api-uo-waitmenu) · [Italiano](IT-UO-Commands-26#entry-api-uo-waitmenu) · [Español](ES-UO-Commands-26#entry-api-uo-waitmenu) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitmenu) · [日本語](JA-UO-Commands-28#entry-api-uo-waitmenu) · [한국어](KO-UO-Commands-27#entry-api-uo-waitmenu)

<a name="entry-api-uo-waitmenu-uowaitmenu"></a>
## UO.WaitMenu

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-waitmenu-c-signatures"></a>
### C# signatures

```csharp
void UO.WaitMenu(object? menuCaption, object? elementCaption);
void UO.WaitMenu(object? prompt1, object? choice1, object? prompt2, object? choice2);
void UO.WaitMenu(object? prompt1, object? choice1, object? prompt2, object? choice2, object? prompt3, object? choice3);
```

Each title/item pair adds one single-use rule; the 2/4/6-argument forms create 1/2/3 rules respectively.

<a name="entry-api-uo-waitmenu-parameters"></a>
### Parameters

- `menuCaption / prompt1 / prompt2 / prompt3` — Server menu title template string. Pairs are passed in order header, element.
- `menuCaption` — Server menu title template string. Pairs are passed in order header, element.
- `prompt1` — Server menu title template string. Pairs are passed in order header, element.
- `prompt2` — Server menu title template string. Pairs are passed in order header, element.
- `prompt3` — Server menu title template string. Pairs are passed in order header, element.
- `elementCaption / choice1 / choice2 / choice3` — Line for selecting an element for the corresponding header. Not the ID regular gump button.
- `elementCaption` — Line for selecting an element for the corresponding header. Not the ID regular gump button.
- `choice1` — Line for selecting an element for the corresponding header. Not the ID regular gump button.
- `choice2` — Line for selecting an element for the corresponding header. Not the ID regular gump button.
- `choice3` — Line for selecting an element for the corresponding header. Not the ID regular gump button.

<a name="entry-api-uo-waitmenu-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="entry-api-uo-waitmenu-behavior"></a>
### Behavior

- Each pair is passed to _manager.AddMenuHook(prompt, choice, false). Registered forms are 2/4/6 arguments. false denotes a one-time hook; AutoMenu/two-argument VendorMenu use a constant hook.
- Does not block the script until the menu appears. Hook is consumed by the manager when the menu is suitable; the result of execution by the server is not returned. For a menu use WaitingMenu, for hooks - MenuHookPresent.
- The first open menu and first item containing the requested substrings are selected, ignoring case. An empty string matches any text; numeric text is a substring, not an index. A successful selection sends a reply and closes the menu. A single-use rule is consumed after selection; a repeating rule can match again. Both expire when their owner ends or on explicit cancellation.


<!-- MENU-HOOK-OWNER-LIFETIME -->
<a name="entry-api-uo-waitmenu-autoanswer-lifetime"></a>
### Autoanswer lifetime

A script-created rule belongs to that execution and the current named background invocation. Stop, normal completion or an unhandled exception of its owner automatically expires that owner’s rules.

`UO.WaitMenu` consumes each rule after a successful selection. `UO.AutoMenu` and the two-argument `UO.VendorMenu` can reply repeatedly only while their owner is active. “Persistent” means repeatable within that lifetime.

Stopping a background invocation preserves the main procedure’s rules, other scripts’ rules and manual console settings. `UO.CancelMenu()` remains an explicit clear of all autoanswers in this client; do not add it to `finally` for owner cleanup.

`UO.MenuHookPresent()` removes expired registrations and returns `1` if this client has any active rule from any owner, otherwise `0`.

In examples that register a rule, `UO.Wait(10000)` keeps its owner active during a 10-second wait. This does not open a menu: open the appropriate game object during that time. Any unused rule expires when its owner finishes.

<!-- END-MENU-HOOK-OWNER-LIFETIME -->

<a name="entry-api-uo-waitmenu-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-waitmenu-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.WaitMenu");
UO.WaitMenu("Craft", "Tools");
// Keep the owner active while waiting for the menu.
UO.Wait(10000);
```

<a name="entry-api-uo-waitmenu-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Each title/item pair adds one single-use rule; the 2/4/6-argument forms create 1/2/3 rules respectively.

```csharp
UO.WaitMenu("Craft", "Tools");
// Keep the owner active while waiting for the menu.
UO.Wait(10000);
```

<a name="entry-api-uo-waitmenu-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Each pair is passed to _manager.AddMenuHook(prompt, choice, false). Registered forms are 2/4/6 arguments. false denotes a one-time hook; AutoMenu/two-argument VendorMenu use a constant hook.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel");
    // Keep the owner active while waiting for the menu.
    UO.Wait(10000);
    return null;
}
```

<a name="entry-api-uo-waitmenu-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Does not block the script until the menu appears. Hook is consumed by the manager when the menu is suitable; the result of execution by the server is not returned. For a menu use WaitingMenu, for hooks - MenuHookPresent.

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
        UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One");
        UO.Print(UO.MenuHookPresent());
        // Keep the owner active while waiting for the menu.
        UO.Wait(10000);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitmenu-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-waitmenu-uowaitmenumenucaption-elementcaption--uowaitmenuanyany"></a>
#### `UO.WaitMenu(menuCaption, elementCaption)` — `UO.WaitMenu(Any,Any)`

**Parameters:** `menuCaption` (Any/String), `elementCaption` (Any/String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-C#helper-ca2bf5c629352996).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitMenu`](EN-Runtime-Helpers-4#helper-4f492f6405e8fa07): `bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "waitmenu": bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray()); return InjectionValue.Unit;
```

<a name="entry-api-uo-waitmenu-uowaitmenumenucaption-elementcaption--uowaitmenustringstring"></a>
#### `UO.WaitMenu(menuCaption, elementCaption)` — `UO.WaitMenu(String,String)`

**Parameters:** `menuCaption` (Any/String), `elementCaption` (Any/String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](EN-Runtime-Helpers-1#helper-1dd638591e5553ef).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt, string choice)

            => bridge.WaitMenu(prompt, choice);
```

<a name="entry-api-uo-waitmenu-uowaitmenuprompt1-choice1-prompt2-choice2--uowaitmenustringstringstringstring"></a>
#### `UO.WaitMenu(prompt1, choice1, prompt2, choice2)` — `UO.WaitMenu(String,String,String,String)`

**Parameters:** `prompt1` (String), `choice1` (String), `prompt2` (String), `choice2` (String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](EN-Runtime-Helpers-2#helper-20cd9b71fe8a3996).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2);
```

<a name="entry-api-uo-waitmenu-uowaitmenuprompt1-choice1-prompt2-choice2-prompt3-choice3--uowaitmenustringstringstringstringstringstring"></a>
#### `UO.WaitMenu(prompt1, choice1, prompt2, choice2, prompt3, choice3)` — `UO.WaitMenu(String,String,String,String,String,String)`

**Parameters:** `prompt1` (String), `choice1` (String), `prompt2` (String), `choice2` (String), `prompt3` (String), `choice3` (String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](EN-Runtime-Helpers-5#helper-54212fbd911f8ed9).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2, string prompt3, string choice3)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2, prompt3, choice3);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittarget"></a>

[Українська](UO-Commands-31#entry-api-uo-waittarget) · [Русский](RU-UO-Commands-32#entry-api-uo-waittarget) · [English](EN-UO-Commands-24#entry-api-uo-waittarget) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittarget) · [Français](FR-UO-Commands-27#entry-api-uo-waittarget) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittarget) · [Español](ES-UO-Commands-26#entry-api-uo-waittarget) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waittarget) · [日本語](JA-UO-Commands-29#entry-api-uo-waittarget) · [한국어](KO-UO-Commands-27#entry-api-uo-waittarget)

<a name="entry-api-uo-waittarget-uowaittarget"></a>
## UO.WaitTarget

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-waittarget-c-signatures"></a>
### C# signatures

```csharp
void UO.WaitTarget(object? target);
void UO.WaitTarget(object? target, object? @type);
void UO.WaitTarget(object? target, object? @type, object? color);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety, object? nearest);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety, object? nearest, object? maxZ);
```

Places serial in the queue of the next target request, or selects a target using filters.

<a name="entry-api-uo-waittarget-parameters"></a>
### Parameters

- `target` — A positive allowed serial/alias is set directly, other parameters are ignored. 0 or -1 enables search; another numeric sentinel cancels the next target.
- `type` - Optional graphic/type or type mask; -1 without limitation. Named types are resolved by ResolveType/ParseTypeMask.
- `color` - Optional hue: -1 or 0xFFFF without limitation.
- `distance` — Optional maximum distance in cells; default is GetFindDistance. Parsing ResolveCompactDistance allows special values ​​according to the search setting.
- `notoriety` - Optional number/mask notoriety. A non-empty mask restricts Mobile candidates; without it, mobiles and world items are considered.
- `nearest` - Optional bool, default true: sorts by distance, then serial.
- `maxZ` — Optional maximum abs(Z-selfZ), default GetFindVertical.

<a name="entry-api-uo-waittarget-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="entry-api-uo-waittarget-behavior"></a>
### Behavior

- When searching, excludes self, serial=0, regular ignore list and selected named type filters; duplicates are removed. Direct positive serial does not pass these filters.
- The search only reads loaded objects. No matches/invalid sentinel - message and CancelNextTarget. A successful selection calls WaitTargetObject and updates TicksTarget. WaitTarget itself does not use the item, does not open the target and does not wait for the server to process it.

<a name="entry-api-uo-waittarget-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-waittarget-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.WaitTarget");
UO.WaitTarget("self");
```

<a name="entry-api-uo-waittarget-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Places serial in the queue of the next target request, or selects a target using filters.

```csharp
UO.WaitTarget("self");
```

<a name="entry-api-uo-waittarget-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- When searching, excludes self, serial=0, regular ignore list and selected named type filters; duplicates are removed. Direct positive serial does not pass these filters.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTarget(0, -1, -1, 10, 3, true, 20);
    return null;
}
```

<a name="entry-api-uo-waittarget-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The search only reads loaded objects. No matches/invalid sentinel - message and CancelNextTarget. A successful selection calls WaitTargetObject and updates TicksTarget. WaitTarget itself does not use the item, does not open the target and does not wait for the server to process it.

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
        UO.WaitTarget("lasttarget");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittarget-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-waittarget-uowaittargettarget--uowaittargetany"></a>
#### `UO.WaitTarget(target)` — `UO.WaitTarget(Any)`

**Parameters:** `target` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](EN-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](EN-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type--uowaittargetanyany"></a>
#### `UO.WaitTarget(target, type)` — `UO.WaitTarget(Any,Any)`

**Parameters:** `target` (Any), `type` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](EN-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](EN-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color--uowaittargetanyanyany"></a>
#### `UO.WaitTarget(target, type, color)` — `UO.WaitTarget(Any,Any,Any)`

**Parameters:** `target` (Any), `type` (Any), `color` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](EN-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](EN-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color-distance--uowaittargetanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance)` — `UO.WaitTarget(Any,Any,Any,Any)`

**Parameters:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](EN-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](EN-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color-distance-notoriety--uowaittargetanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety)` — `UO.WaitTarget(Any,Any,Any,Any,Any)`

**Parameters:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](EN-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](EN-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color-distance-notoriety-nearest--uowaittargetanyanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety, nearest)` — `UO.WaitTarget(Any,Any,Any,Any,Any,Any)`

**Parameters:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](EN-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](EN-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color-distance-notoriety-nearest-maxz--uowaittargetanyanyanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety, nearest, maxZ)` — `UO.WaitTarget(Any,Any,Any,Any,Any,Any,Any)`

**Parameters:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](EN-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](EN-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargetground"></a>

[Українська](UO-Commands-31#entry-api-uo-waittargetground) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargetground) · [English](EN-UO-Commands-24#entry-api-uo-waittargetground) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargetground) · [Français](FR-UO-Commands-27#entry-api-uo-waittargetground) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargetground) · [Español](ES-UO-Commands-26#entry-api-uo-waittargetground) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waittargetground) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargetground) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargetground)

<a name="entry-api-uo-waittargetground-uowaittargetground"></a>
## UO.WaitTargetGround

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-waittargetground-c-signatures"></a>
### C# signatures

```csharp
void UO.WaitTargetGround(object? @type);
void UO.WaitTargetGround(object? @type, object? color);
```

Searches for an item by graphic/hue and puts it in the queue for the next target.

<a name="entry-api-uo-waittargetground-parameters"></a>
### Parameters

- `type` — Graphic/type int, hex string or specified named type. This is not a serial item.
- `color` — Optional int hue; default -1 - any color.

<a name="entry-api-uo-waittargetground-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="entry-api-uo-waittargetground-behavior"></a>
### Behavior

- Area: ground/container selector 1 without recursive search. Bridge.FindType returns the found serial; with serial>0 bridge.WaitTargetObject is called. These methods do not directly update runtime TicksTarget.
- No item - message and CancelNextTarget. The search may change the general FindItem/FoundItems; The command does not use the found item and does not wait for cursor.

<a name="entry-api-uo-waittargetground-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-waittargetground-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.WaitTargetGround");
UO.WaitTargetGround("0x0E21");
```

<a name="entry-api-uo-waittargetground-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Searches for an item by graphic/hue and puts it in the queue for the next target.

```csharp
UO.WaitTargetGround("0x0E21");
```

<a name="entry-api-uo-waittargetground-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Area: ground/container selector 1 without recursive search. Bridge.FindType returns the found serial; with serial>0 bridge.WaitTargetObject is called. These methods do not directly update runtime TicksTarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTargetGround("0x0E21", -1);
    return null;
}
```

<a name="entry-api-uo-waittargetground-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- No item - message and CancelNextTarget. The search may change the general FindItem/FoundItems; The command does not use the found item and does not wait for cursor.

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
        UO.WaitTargetGround("0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargetground-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-waittargetground-uowaittargetgroundtype--uowaittargetgroundany"></a>
#### `UO.WaitTargetGround(type)` — `UO.WaitTargetGround(Any)`

**Parameters:** `type` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](EN-Runtime-Helpers-2#helper-2b069287c7aaf367).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](EN-Runtime-Helpers-C#helper-c58b187a00fd3fc5): `WaitTargetGround(type, new InjectionValue(-1))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetGround(InjectionValue type) => WaitTargetGround(type, new InjectionValue(-1));
```

<a name="entry-api-uo-waittargetground-uowaittargetgroundtype-color--uowaittargetgroundanyany"></a>
#### `UO.WaitTargetGround(type, color)` — `UO.WaitTargetGround(Any,Any)`

**Parameters:** `type` (Any), `color` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](EN-Runtime-Helpers-C#helper-c58b187a00fd3fc5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](EN-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No ground item found. Next target request will be canceled")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](EN-Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](EN-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(item)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetGround(InjectionValue type, InjectionValue color)

        {

            int item = bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false);

            if (item <= 0)

            {

                SystemMessage("No ground item found. Next target request will be canceled");

                bridge.CancelNextTarget();

            }

            else

                bridge.WaitTargetObject(item);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargetlast"></a>

[Українська](UO-Commands-31#entry-api-uo-waittargetlast) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargetlast) · [English](EN-UO-Commands-24#entry-api-uo-waittargetlast) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargetlast) · [Français](FR-UO-Commands-27#entry-api-uo-waittargetlast) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargetlast) · [Español](ES-UO-Commands-26#entry-api-uo-waittargetlast) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waittargetlast) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargetlast) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargetlast)

<a name="entry-api-uo-waittargetlast-uowaittargetlast"></a>
## UO.WaitTargetLast

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-waittargetlast-c-signatures"></a>
### C# signatures

```csharp
void UO.WaitTargetLast();
```

Prepares a response to the next server target via the alias lasttarget.

<a name="entry-api-uo-waittargetlast-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-waittargetlast-return-value"></a>
### Return value

void - no return value. Call on a separate line; do not use as true/false, serial or type. Metadata object? for compatible forms does not change the actual result of void.

<a name="entry-api-uo-waittargetlast-behavior"></a>
### Behavior

- The team only prepares a response: it does not use the item, skill or spell itself. The next server target receives the prepared target when processing the client frame.
- Consecutive calls form a common client queue. Objects and coordinate targets are processed one at a time; local selection windows ClientRequest*/Info/container do not consume it.
- CancelWaitTarget clears the queue. TerminateAll cleans it entirely; stopping a procedure that is still running also invalidates its own pending responses. Completing a short procedure normally does not cancel the prepared target.
- Sending a response does not guarantee action on the server: it checks the range, accessibility of the object, visibility and action rules. To control, use the game result and log.

<a name="entry-api-uo-waittargetlast-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-waittargetlast-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.WaitTargetLast");
UO.WaitTargetLast();
```

<a name="entry-api-uo-waittargetlast-1-prepare-target---direct-script"></a>
#### 1. Prepare target - direct script

**Parameters and execution flow:**

- There are no arguments; lasttarget is used.
- The command does not open the sight and perform the action itself.

```csharp
UO.WaitTargetLast();
```

<a name="entry-api-uo-waittargetlast-2-check-for-presence-of-selected-object---script-function"></a>
#### 2. Check for presence of selected object - script function

**Parameters and execution flow:**

- lasttarget must resolve to the loaded character for this skill.
- The Exists check filters out an unknown object; the choice of object type and skill validity remain script conditions.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.CancelWaitTarget();
        UO.WaitTargetLast();
        UO.UseSkill("Anatomy");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waittargetlast-3-cancel-prepared-target---script-class"></a>
#### 3. Cancel Prepared Target - Script Class

**Parameters and execution flow:**

- IsWaitTargetActive checks the response queue.
- CancelWaitTarget unpreps without closing the already open custom crosshair.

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
        UO.WaitTargetLast();
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargetlast-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-waittargetlast-uowaittargetlast--uowaittargetlast"></a>
#### `UO.WaitTargetLast()` — `UO.WaitTargetLast()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetLast`](EN-Runtime-Helpers-9#helper-9343a34c9dfd2c69).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](EN-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject("lasttarget")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetLast() => WaitTargetObject("lasttarget");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargetobject"></a>

[Українська](UO-Commands-32#entry-api-uo-waittargetobject) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargetobject) · [English](EN-UO-Commands-24#entry-api-uo-waittargetobject) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargetobject) · [Français](FR-UO-Commands-27#entry-api-uo-waittargetobject) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargetobject) · [Español](ES-UO-Commands-26#entry-api-uo-waittargetobject) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waittargetobject) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargetobject) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargetobject)

<a name="entry-api-uo-waittargetobject-uowaittargetobject"></a>
## UO.WaitTargetObject

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-waittargetobject-c-signatures"></a>
### C# signatures

```csharp
void UO.WaitTargetObject(object? objID);
void UO.WaitTargetObject(object? id1, object? id2);
```

Prepares one or two sequential serial responses to server sights.

<a name="entry-api-uo-waittargetobject-parameters"></a>
### Parameters

- `objID / id1 / id2` — Serial/ID of an item or character, number or hex/decimal string, self/backpack/lasttarget/lastobject or saved name AddObject. This is not type. Before acting on a named object, check Exists; an unresolved alias gives serial 0. A single argument specifies one goal. The numeric and string forms update TicksTarget in the same way.
- `objID` — Serial/ID of an item or character, number or hex/decimal string, self/backpack/lasttarget/lastobject or saved name AddObject. This is not type. Before acting on a named object, check Exists; an unresolved alias gives serial 0. A single argument specifies one goal. The numeric and string forms update TicksTarget in the same way.
- `id1` — Serial/ID of an item or character, number or hex/decimal string, self/backpack/lasttarget/lastobject or saved name AddObject. This is not type. Before acting on a named object, check Exists; an unresolved alias gives serial 0. The first goal of the form is with two lines.
- `id2` — Serial/ID of an item or character, number or hex/decimal string, self/backpack/lasttarget/lastobject or saved name AddObject. This is not type. Before acting on a named object, check Exists; an unresolved alias gives serial 0. The second purpose of the form is with two lines; applies to the next individual target cursor.

<a name="entry-api-uo-waittargetobject-return-value"></a>
### Return value

void - no return value. Call on a separate line; do not use as true/false, serial or type. Metadata object? for compatible forms does not change the actual result of void.

<a name="entry-api-uo-waittargetobject-behavior"></a>
### Behavior

- The team only prepares a response: it does not use the item, skill or spell itself. The next server target receives the prepared target when processing the client frame.
- Consecutive calls form a common client queue. Objects and coordinate targets are processed one at a time; local selection windows ClientRequest*/Info/container do not consume it.
- CancelWaitTarget clears the queue. TerminateAll cleans it entirely; stopping a procedure that is still running also invalidates its own pending responses. Completing a short procedure normally does not cancel the prepared target.
- Sending a response does not guarantee action on the server: it checks the range, accessibility of the object, visibility and action rules. To control, use the game result and log.

<a name="entry-api-uo-waittargetobject-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-waittargetobject-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.WaitTargetObject");
UO.WaitTargetObject("self");
```

<a name="entry-api-uo-waittargetobject-1-pre-select-yourself-for-a-skill---direct-script"></a>
#### 1. Pre-select yourself for a skill - direct script

**Parameters and execution flow:**

- id="self" - serial of your character. CancelWaitTarget removes previously prepared answers.
- UseSkill requests a skill; his server sight receives a prepared target.

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

<a name="entry-api-uo-waittargetobject-2-select-known-object-by-numeric-serial---script-function"></a>
#### 2. Select known object by numeric serial - script function

**Parameters and execution flow:**

- objectId - example serial: replace with yours. This is not a graphic/type.
- Here the target has just been prepared. The next step of the script should call an action that actually expects target.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var objectId = 0x40001234;
    if (Truth(UO.Exists(objectId)))
    {
        UO.WaitTargetObject(objectId);
        UO.Print("Object target prepared");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waittargetobject-3-two-sights-the-first-object-and-the-second-object---the-script-class"></a>
#### 3. Two sights: the first object and the second object - the script class

**Parameters and execution flow:**

- source and destination are predefined names AddObject. GetSerial returns rows matching the form id1/id2.
- The first server sight uses first, the second - second. Only suitable for action with two sequential sights; Clear an unnecessary second target before taking another action.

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
        var first = UO.GetSerial("source");
        var second = UO.GetSerial("destination");
        if (Truth(UO.Exists(first)) && Truth(UO.Exists(second)))
        {
            UO.CancelWaitTarget();
            UO.WaitTargetObject(first, second);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargetobject-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-waittargetobject-uowaittargetobjectobjid--uowaittargetobjectany"></a>
#### `UO.WaitTargetObject(objID)` — `UO.WaitTargetObject(Any)`

**Parameters:** `objID` (Any/String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-8#helper-87940edd095a8ce0).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](EN-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "waittargetobject": WaitTargetObject(Arg(0)); return InjectionValue.Unit;
```

<a name="entry-api-uo-waittargetobject-uowaittargetobjectobjid--uowaittargetobjectstring"></a>
#### `UO.WaitTargetObject(objID)` — `UO.WaitTargetObject(String)`

**Parameters:** `objID` (Any/String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](EN-Runtime-Helpers-2#helper-2ffb92e92dd69aeb).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](EN-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

<a name="entry-api-uo-waittargetobject-uowaittargetobjectid1-id2--uowaittargetobjectstringstring"></a>
#### `UO.WaitTargetObject(id1, id2)` — `UO.WaitTargetObject(String,String)`

**Parameters:** `id1` (String), `id2` (String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](EN-Runtime-Helpers-B#helper-bc82b8d5576134d1).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](EN-Runtime-Helpers-7#helper-781ec0078ea6e9dd): `WaitTargetObject(GetObject(id1), GetObject(id2))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


