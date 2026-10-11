[Українська](UO-Topic-items-Part-2) · [Русский](RU-UO-Topic-items-Part-2) · [English](EN-UO-Topic-items-Part-2) · [Deutsch](DE-UO-Topic-items-Part-2) · [Français](FR-UO-Topic-items-Part-2) · [Italiano](IT-UO-Topic-items-Part-2) · [Español](ES-UO-Topic-items-Part-2) · [繁體中文](ZH-TW-UO-Topic-items-Part-2) · [日本語](JA-UO-Topic-items-Part-2) · [한국어](KO-UO-Topic-items-Part-2)

# Items — 2

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## Reference parts

[1](EN-UO-Topic-items) · [2](EN-UO-Topic-items-Part-2)

## Complete command reference

---

<a name="uo-useitemonmobile"></a>
## UO.UseItemOnMobile

[Українська](UO-Topic-items-Part-2#uo-useitemonmobile) · [Русский](RU-UO-Topic-items-Part-2#uo-useitemonmobile) · [English](EN-UO-Topic-items-Part-2#uo-useitemonmobile) · [Deutsch](DE-UO-Topic-items-Part-2#uo-useitemonmobile) · [Français](FR-UO-Topic-items-Part-2#uo-useitemonmobile) · [Italiano](IT-UO-Topic-items-Part-2#uo-useitemonmobile) · [Español](ES-UO-Topic-items-Part-2#uo-useitemonmobile) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-useitemonmobile) · [日本語](JA-UO-Topic-items-Part-2#uo-useitemonmobile) · [한국어](KO-UO-Topic-items-Part-2#uo-useitemonmobile)

<a name="uo-useitemonmobile-c-signatures"></a>
### C# signatures

```csharp
void UO.UseItemOnMobile(object? arg0, object? arg1);
```

Prepares the character's target and uses the item.

<a name="uo-useitemonmobile-parameters"></a>
### Parameters

- `ItemSerial` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.
- `TargetSerial` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.

<a name="uo-useitemonmobile-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-useitemonmobile-behavior"></a>
### Behavior

- ExecuteClientApiCompatibility first calls bridge.WaitTargetObject(TargetSerial), then bridge.UseObject(ItemSerial). Arguments are not swapped. These direct bridge calls do not update the TicksTarget/TicksUse runtime.
- Does not check target/item type and does not wait for cursor. Preparing the target before use prevents a quickly arriving target from being missed, but the server still determines whether the action is valid.

<a name="uo-useitemonmobile-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-useitemonmobile-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.UseItemOnMobile");
UO.UseItemOnMobile("0x40001234", "self");
```

<a name="uo-useitemonmobile-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Prepares the character's target and uses the item.

```csharp
UO.UseItemOnMobile("0x40001234", "self");
```

<a name="uo-useitemonmobile-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteClientApiCompatibility first calls bridge.WaitTargetObject(TargetSerial), then bridge.UseObject(ItemSerial). Arguments are not swapped. These direct bridge calls do not update the TicksTarget/TicksUse runtime.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-useitemonmobile-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Does not check target/item type and does not wait for cursor. Preparing the target before use prevents a quickly arriving target from being missed, but the server still determines whether the action is valid.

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

---

<a name="uo-useobject"></a>
## UO.UseObject

[Українська](UO-Topic-items-Part-2#uo-useobject) · [Русский](RU-UO-Topic-items-Part-2#uo-useobject) · [English](EN-UO-Topic-items-Part-2#uo-useobject) · [Deutsch](DE-UO-Topic-items-Part-2#uo-useobject) · [Français](FR-UO-Topic-items-Part-2#uo-useobject) · [Italiano](IT-UO-Topic-items-Part-2#uo-useobject) · [Español](ES-UO-Topic-items-Part-2#uo-useobject) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-useobject) · [日本語](JA-UO-Topic-items-Part-2#uo-useobject) · [한국어](KO-UO-Topic-items-Part-2#uo-useobject)

<a name="uo-useobject-c-signatures"></a>
### C# signatures

```csharp
void UO.UseObject(object? arg0);
```

Requests the use of an object by serial. Bridge calls GameActions.DoubleClick; The item is not searched by type.

<a name="uo-useobject-parameters"></a>
### Parameters

- `id` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.
- `ObjID` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.
- `serialOrName` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.

<a name="uo-useobject-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-useobject-behavior"></a>
### Behavior

- GetObject allows alias; unknown name gives -1. After the call, runtime updates TicksUse with the value of UO.Timer; This is the moment of the request, not the server's confirmation.
- Bridge sends the request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

<a name="uo-useobject-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-useobject-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.UseObject");
UO.UseObject(UO.GetSerial("lasttarget"));
```

<a name="uo-useobject-1-direct-call---direct-script"></a>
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

<a name="uo-useobject-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- GetObject allows alias; unknown name gives -1. After the call, runtime updates TicksUse with the value of UO.Timer; This is the moment of the request, not the server's confirmation.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-useobject-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Bridge sends the request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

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

---

<a name="uo-usetype"></a>
## UO.UseType

[Українська](UO-Topic-items-Part-2#uo-usetype) · [Русский](RU-UO-Topic-items-Part-2#uo-usetype) · [English](EN-UO-Topic-items-Part-2#uo-usetype) · [Deutsch](DE-UO-Topic-items-Part-2#uo-usetype) · [Français](FR-UO-Topic-items-Part-2#uo-usetype) · [Italiano](IT-UO-Topic-items-Part-2#uo-usetype) · [Español](ES-UO-Topic-items-Part-2#uo-usetype) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-usetype) · [日本語](JA-UO-Topic-items-Part-2#uo-usetype) · [한국어](KO-UO-Topic-items-Part-2#uo-usetype)

<a name="uo-usetype-c-signatures"></a>
### C# signatures

```csharp
int UO.UseType(object? arg0);
int UO.UseType(object? arg0, object? arg1);
int UO.UseType(object? arg0, object? arg1, object? arg2);
int UO.UseType(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.UseType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.UseType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Finds one item of the desired graphic/type and applies it. For example, drink a potion from a backpack, open a nearby backpack, or use an item from a selected container. This command does not search for or move the character. If the item requires a target cursor, the target must be prepared separately.

<a name="uo-usetype-parameters"></a>
### Parameters

- `type` — Graphic of the item: number or hex string; for example, 0x0F0C is a type of healing potion, 0x0E75 is a backpack. This is not a serial or a body character. A negative number or 0xFFFF allows any type; for meaningful action, accurate graphic is better.
- `ObjType` — Graphic of the item: number or hex string; for example, 0x0F0C is a type of healing potion, 0x0E75 is a backpack. This is not a serial or a body character. A negative number or 0xFFFF allows any type; for meaningful action, accurate graphic is better.
- `color` — Hue of the item, default - 1 (any). Any negative number or 0xFFFF removes the filter; 0 chooses the unpainted item. Not notoriety and not the color of the text.
- `Color` — Hue of the item, default - 1 (any). Any negative number or 0xFFFF removes the filter; 0 chooses the unpainted item. Not notoriety and not the color of the text.
- `container` — Default -1: your backpack and loaded subcontainers. "my" means the same thing. "backpack" or the explicit serial of the container specifies the root of the recursive traversal. ground/"ground"/UO.Ground(), numeric 0/1 denote only objects of the world. Self is not a synonym for backpack; use an explicit backpack. An unknown/null object alias can be resolved as a knapsack: first check the transferred container using Exists.
- `distance` — Maximum geometric X/Y range, not path length. The default or negative argument is FindDistance. 0 means the same cell. For items in a container, the client takes into account the distance to the owner.
- `nearest` — Default true: select the closest thing, if equal, the smaller one serial. false: First found in traversal without sorting. Not the number of items or the running mode.
- `maxZ` — Maximum absolute difference between the world height Z and the character. The default or negative argument is FindVertical. 0 requires the same Z. For the item in the bag, the height of the outer container on the ground or the owner character is used; internal gump coordinates are not considered world coordinates. This is a height filter, not a walkability or line of sight check.

<a name="uo-usetype-return-value"></a>
### Return value

int - serial of the item for which UseObject is called; 0 if there are no matches. Even registration with ReturnKind object? actually returns a number. This is not true/false or confirmation of use by the server: check used != 0 rather than used == true. A separate check for status, content, or log is required for the effect to be successful.

<a name="uo-usetype-behavior"></a>
### Behavior

- From 1 to 6 arguments. To set the range, also specify color and container. To specify maxZ, complete all six positions. Array type, mask via | and additional goals are not accepted by this command.
- Regular forms with int/string and extended forms use CompactUseType: items only, Ignore, distance and height; containers are traversed recursively over already loaded content. The loading container does not open automatically. FindItem/FindCount/GetFoundItems are not updated by this branch.
- The height of shared owners and containers is calculated once per call to avoid repeating the traversal for each stack. A circular or excessively deep chain of containers (128 links without a root found) is not used as a height match.
- Maintained a common compatible registration of two object?: it routes a call to bridge.UseType using FindType over the knapsack, updating Find* and selecting the first result. For a predictable compact form, use int/string rather than implicit conversions of inappropriate value types.
- UseObject sends a cast action, but the command does not wait for target, healing, drinking, opening a window, or server failure. The search range does not extend the range of use allowed by the server.
- If there is no match, the compact form prints the message and returns 0. If there is no character/connection, the result should not be considered permission to act. For precise ID use [UO.UseObject](EN-UO-Topic-items-Part-2#uo-useobject).

<a name="uo-usetype-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-usetype-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.UseType(0x0F0C);
UO.Print("UseType: " + Convert.ToString(result));
```

<a name="uo-usetype-1-apply-a-healing-potion-from-a-backpack---direct-script"></a>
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

<a name="uo-usetype-2-open-the-nearest-backpack-on-the-ground-within-two-cells---script-function"></a>
#### 2. Open the nearest backpack on the ground within two cells - script function

**Parameters and execution flow:**

- 0x0E75 - type of backpack, -1 - any hue, ground - objects of the world. 2 - cells X/Y, true - closest, 4 - difference Z. Return bag - ID. Access to content is determined by the server; the team does not pick up the backpack.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-usetype-3-use-an-item-from-a-pre-selected-container---scenario-class"></a>
#### 3. Use an item from a pre-selected container - scenario class

**Parameters and execution flow:**

- itemType - graphic things, source - a separate serial container. The helper returns serial/0 the same as UseType. Even a found item may be prohibited by the server from being used from someone else’s or a remote container.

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

---

<a name="uo-useworldobject"></a>
## UO.UseWorldObject

[Українська](UO-Topic-items-Part-2#uo-useworldobject) · [Русский](RU-UO-Topic-items-Part-2#uo-useworldobject) · [English](EN-UO-Topic-items-Part-2#uo-useworldobject) · [Deutsch](DE-UO-Topic-items-Part-2#uo-useworldobject) · [Français](FR-UO-Topic-items-Part-2#uo-useworldobject) · [Italiano](IT-UO-Topic-items-Part-2#uo-useworldobject) · [Español](ES-UO-Topic-items-Part-2#uo-useworldobject) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-useworldobject) · [日本語](JA-UO-Topic-items-Part-2#uo-useworldobject) · [한국어](KO-UO-Topic-items-Part-2#uo-useworldobject)

<a name="uo-useworldobject-c-signatures"></a>
### C# signatures

```csharp
void UO.UseWorldObject(object? arg0);
```

Enables serialOrName through GetObject and calls UseObject. The string name is an object alias, not a graphic/type name.

<a name="uo-useworldobject-parameters"></a>
### Parameters

- `id` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.
- `ObjID` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.
- `serialOrName` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.

<a name="uo-useworldobject-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-useworldobject-behavior"></a>
### Behavior

- Registered in metadata directly to UserObject. This is a common use of serial, not searching the entire server world.
- Bridge sends the request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

<a name="uo-useworldobject-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-useworldobject-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.UseWorldObject");
UO.UseWorldObject(UO.GetSerial("lasttarget"));
```

<a name="uo-useworldobject-1-direct-call---direct-script"></a>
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

<a name="uo-useworldobject-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Registered in metadata directly to UserObject. This is a common use of serial, not searching the entire server world.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-useworldobject-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Bridge sends the request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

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

---

<a name="uo-userobject"></a>
## UO.UserObject

[Українська](UO-Topic-items-Part-2#uo-userobject) · [Русский](RU-UO-Topic-items-Part-2#uo-userobject) · [English](EN-UO-Topic-items-Part-2#uo-userobject) · [Deutsch](DE-UO-Topic-items-Part-2#uo-userobject) · [Français](FR-UO-Topic-items-Part-2#uo-userobject) · [Italiano](IT-UO-Topic-items-Part-2#uo-userobject) · [Español](ES-UO-Topic-items-Part-2#uo-userobject) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-userobject) · [日本語](JA-UO-Topic-items-Part-2#uo-userobject) · [한국어](KO-UO-Topic-items-Part-2#uo-userobject)

<a name="uo-userobject-c-signatures"></a>
### C# signatures

```csharp
void UO.UserObject(object? arg0);
```

Enables serialOrName through GetObject and calls UseObject. The string name is an object alias, not a graphic/type name.

<a name="uo-userobject-parameters"></a>
### Parameters

- `id` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.
- `ObjID` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.
- `serialOrName` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.

<a name="uo-userobject-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-userobject-behavior"></a>
### Behavior

- Same usage path as UO.UseWorldObject. The command does not create a custom object or add the name AddObject.
- Bridge sends the request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

<a name="uo-userobject-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-userobject-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.UserObject");
UO.UserObject(UO.GetSerial("lasttarget"));
```

<a name="uo-userobject-1-direct-call---direct-script"></a>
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

<a name="uo-userobject-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Same usage path as UO.UseWorldObject. The command does not create a custom object or add the name AddObject.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-userobject-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Bridge sends the request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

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
