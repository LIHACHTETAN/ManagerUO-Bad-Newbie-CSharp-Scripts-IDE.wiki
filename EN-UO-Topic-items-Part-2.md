[Українська](UO-Topic-items-Part-2) · [Русский](RU-UO-Topic-items-Part-2) · [English](EN-UO-Topic-items-Part-2) · [Deutsch](DE-UO-Topic-items-Part-2) · [Français](FR-UO-Topic-items-Part-2) · [Italiano](IT-UO-Topic-items-Part-2) · [Español](ES-UO-Topic-items-Part-2) · [繁體中文](ZH-TW-UO-Topic-items-Part-2) · [日本語](JA-UO-Topic-items-Part-2) · [한국어](KO-UO-Topic-items-Part-2)

# Items — 2

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## Reference parts

[1](EN-UO-Topic-items) · [2](EN-UO-Topic-items-Part-2)

## Complete command reference

---

<a name="uo-moveitem"></a>
## UO.MoveItem

[Українська](UO-Topic-items-Part-2#uo-moveitem) · [Русский](RU-UO-Topic-items-Part-2#uo-moveitem) · [English](EN-UO-Topic-items-Part-2#uo-moveitem) · [Deutsch](DE-UO-Topic-items-Part-2#uo-moveitem) · [Français](FR-UO-Topic-items-Part-2#uo-moveitem) · [Italiano](IT-UO-Topic-items-Part-2#uo-moveitem) · [Español](ES-UO-Topic-items-Part-2#uo-moveitem) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-moveitem) · [日本語](JA-UO-Topic-items-Part-2#uo-moveitem) · [한국어](KO-UO-Topic-items-Part-2#uo-moveitem)

<a name="uo-moveitem-c-signatures"></a>
### C# signatures

```csharp
int UO.MoveItem(object? id);
int UO.MoveItem(object? id, object? amount);
int UO.MoveItem(object? id, object? amount, object? targetContainer);
int UO.MoveItem(object? item, object? amount, object? container, object? x);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y);
int UO.MoveItem(object? id, object? amount, object? targetContainer, object? x, object? y, object? z);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y, object? z, object? timeout);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y, object? z, object? timeout, object? waitConfirmation);
```

Transfers one specific item/stack via serial: capture and drop into a container or onto the ground.

<a name="uo-moveitem-parameters"></a>
### Parameters

- `id` — Serial of a specific item/character: number, hex/decimal string, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus or saved name AddObject. This is not type. The object must be loaded; check Exists before taking action.
- `item` — Serial of a specific item/character: number, hex/decimal string, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus or saved name AddObject. This is not type. The object must be loaded; check Exists before taking action.
- `amount` — Number of units inside one stack. 0 or a negative value means the entire stack; the positive is limited by the quantity available. It is NOT the number of stacks that limits MassMove. Default is 0.
- `targetContainer` — Serial of the container or set name AddObject; backpack/self/my choose a backpack, receiving/catchbag - SetCatchBag, and without it a backpack. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus are valid when resolved to the correct container. ground or 0 explicitly selects land; -1—the same backpack selector. An unknown or unspecified name causes an error before the item is captured. Without a destination argument, the backpack is used.
- `container` — Serial of the container or set name AddObject; backpack/self/my choose a backpack, receiving/catchbag - SetCatchBag, and without it a backpack. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus are valid when resolved to the correct container. ground or 0 explicitly selects land; -1—the same backpack selector. An unknown or unspecified name causes an error before the item is captured. Without a destination argument, the backpack is used.
- `x` — With a container — X in the gump, default 65535 (automatic). When on the ground - world X, default character X.
- `y` — Y in the gump or world Y; defaults to 65535 for container or Y character for land.
- `z` — Height, by default 0 in a container or Z of a character on the ground.
- `timeout` — Seventh argument: maximum wait in ms, default 1000; a negative value is equivalent to 0. Only used with the eighth waitConfirmation=true.
- `waitConfirmation` — Eighth argument: true/1 includes the expectation of an observed change in the world; false/0 (default) returns the result of sending the request.

<a name="uo-moveitem-return-value"></a>
### Return value

int 1 — the client accepted the capture and reset request; 0—request failed. When waitConfirmation=true, one additionally requires an observable change in container/coordinates or a decrease in the original stack. This is not the serial of the new stack or the number of transferred items. The server may refuse to operate.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-moveitem-behavior"></a>
### Behavior

- All argument lengths from 1 to 8 are supported. Given x, you can omit y/z: the default values ​​described are used for them.
- The known destination name is resolved before capture. For ground, use ground/0 explicitly; a typo in the name should not throw the item onto the floor.
- The item can be in a chest, bag, or backpack: ground sets the destination on the ground, regardless of the original container. The first argument specifies the serial of the item itself, not the chest or type. The team performs the tackle itself; There is no need to first grab the item with the mouse.
- When DropCheckCoord is turned on, dumping to the ground beyond two cells is rejected. The server additionally checks the availability of space. X/Y are map cells, not gump pixels; Z—height of the selected surface, including negative. For a container, X/Y still means the location inside its gump.
- Waiting for confirmation uses the state of the client's world: for a partial stack - a decrease in quantity, for a whole - a container, for the ground another X/Y/Z. Inside the container, the exact location of the gump is not confirmed by this expectation; disappearing/merging stacks can complicate verification.
- This is not a confirmation of a separate transaction ID. If the item was already in the same container, matching the container does not prove a new move within the gump.

<a name="uo-moveitem-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-moveitem-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.MoveItem("lasttarget");
UO.Print("MoveItem: " + Convert.ToString(result));
```

<a name="uo-moveitem-1-the-entire-item-in-the-backpack-is-a-direct-script"></a>
#### 1. The entire item in the backpack is a direct script

**Parameters and execution flow:**

- loot - name AddObject; amount is missing and equal to 0, destination is backpack.
- One item/stack is transferred, not all items of a given type.

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

<a name="uo-moveitem-2-part-of-the-stack-to-a-specific-chest-location---script-function"></a>
#### 2. Part of the stack to a specific chest location - script function

**Parameters and execution flow:**

- amount=10 units of one stack, chest is the name of the container, x/y=60/70 inside the gump, z=0.
- The quantity does not have the "ten stacks" value adopted by MassMove.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.MoveItem("loot", 10, "chest", 60, 70, 0);
    return null;
}
```

<a name="uo-moveitem-3-the-land-under-the-character-is-a-scenario-class"></a>
#### 3. The land under the character is a scenario class

**Parameters and execution flow:**

- ground explicitly selects land; missing X/Y/Z are taken from the character.
- For another point, pass its world coordinates, taking into account the range and DropCheckCoord.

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
        var ok = UO.MoveItem("loot", 0, "ground");
        return null;
    }
}
```

<a name="uo-moveitem-4-from-the-chest-to-the-ground-next-to-the-character---direct-script"></a>
#### 4. From the chest to the ground next to the character - direct script

**Parameters and execution flow:**

- ground_item — saved serial of the selected item in an open chest. The original chest is not passed as a separate parameter. amount=0 takes the entire stack; for example, 10 will take up to ten units of this stack.
- ground clearly selects land. x/y — absolute coordinates of the cell one cell along X from the character; z is taken from the character and is suitable if the adjacent surface is at the same height. On a staircase, table, or other floor, set the actual Z of the desired surface.
- sent=1 means sending a request by the client; without the eighth parameter, server confirmation is not expected. The value 0 means the request failed. This is the numeric flag int 1/0: check sent != 0 or sent == 0; comparison with bool is not valid.
- To reset directly at your feet, UO.MoveItem('ground_item', 0, 'ground') is enough: all three coordinates will be taken from the character. To place it inside a chest, instead of ground, specify the serial/name of the chest and the coordinates of its gump.

```csharp
UO.AddObject("ground_item");
var x = UO.GetX() + 1;
var y = UO.GetY();
var z = UO.GetZ();
var sent = UO.MoveItem("ground_item", 0, "ground", x, y, z);
if (Truth(sent == 1))
{
    UO.Print("Ground move request sent");
}
else
{
    UO.Print("Ground move request was not sent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moveitem-5-request-observable-confirmation---script-function"></a>
#### 5. Request Observable Confirmation - Script Function

**Parameters and execution flow:**

- timeout=1500 ms is used because waitConfirmation=true. x/y=-1 — automatic place.
- 0 may indicate a timeout for a request that has already been sent. Don't repeat the transfer blindly; Please check the current condition of the item first.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.MoveItem("loot", 0, "backpack", -1, -1, 0, 1500, true);
    if (Truth(ok == 0))
    {
        UO.Print("Move was rejected or not confirmed");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveitem-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-moveitem-uomoveitemid--uomoveitemany"></a>
#### `UO.MoveItem(id)` — `UO.MoveItem(Any)`

**Parameters:** `id` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](EN-Runtime-Helpers-8#helper-868ad4e4b2e9184f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](EN-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id })`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id)

            => CompactMoveItem(new[] { id });
```

<a name="uo-moveitem-uomoveitemid-amount--uomoveitemanyany"></a>
#### `UO.MoveItem(id, amount)` — `UO.MoveItem(Any,Any)`

**Parameters:** `id` (Any), `amount` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](EN-Runtime-Helpers-4#helper-401eee3cd0f92b94).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](EN-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount })`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount)

            => CompactMoveItem(new[] { id, amount });
```

<a name="uo-moveitem-uomoveitemid-amount-targetcontainer--uomoveitemanyanyany"></a>
#### `UO.MoveItem(id, amount, targetContainer)` — `UO.MoveItem(Any,Any,Any)`

**Parameters:** `id` (Any), `amount` (Any), `targetContainer` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](EN-Runtime-Helpers-8#helper-8a3ec2864d6ecb61).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](EN-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount, targetContainer })`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)

            => CompactMoveItem(new[] { id, amount, targetContainer });
```

<a name="uo-moveitem-uomoveitemitem-amount-container-x--uomoveitemanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x)` — `UO.MoveItem(Any,Any,Any,Any)`

**Parameters:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](Runtime-Helpers-B.md#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](EN-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="uo-moveitem-uomoveitemitem-amount-container-x-y--uomoveitemanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y)` — `UO.MoveItem(Any,Any,Any,Any,Any)`

**Parameters:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](Runtime-Helpers-B.md#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](EN-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="uo-moveitem-uomoveitemid-amount-targetcontainer-x-y-z--uomoveitemanyanyanyanyanyany"></a>
#### `UO.MoveItem(id, amount, targetContainer, x, y, z)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any)`

**Parameters:** `id` (Any), `amount` (Any), `targetContainer` (Any), `x` (Any), `y` (Any), `z` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](EN-Runtime-Helpers-C#helper-c6ff602978ef5c0f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](EN-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount, targetContainer, x, y, z })`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)

            => CompactMoveItem(new[] { id, amount, targetContainer, x, y, z });
```

<a name="uo-moveitem-uomoveitemitem-amount-container-x-y-z-timeout--uomoveitemanyanyanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y, z, timeout)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any,Any)`

**Parameters:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any), `z` (Any), `timeout` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](Runtime-Helpers-B.md#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](EN-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="uo-moveitem-uomoveitemitem-amount-container-x-y-z-timeout-waitconfirmation--uomoveitemanyanyanyanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y, z, timeout, waitConfirmation)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameters:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any), `z` (Any), `timeout` (Any), `waitConfirmation` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](Runtime-Helpers-B.md#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](EN-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveitems"></a>
## UO.MoveItems

[Українська](UO-Topic-items-Part-2#uo-moveitems) · [Русский](RU-UO-Topic-items-Part-2#uo-moveitems) · [English](EN-UO-Topic-items-Part-2#uo-moveitems) · [Deutsch](DE-UO-Topic-items-Part-2#uo-moveitems) · [Français](FR-UO-Topic-items-Part-2#uo-moveitems) · [Italiano](IT-UO-Topic-items-Part-2#uo-moveitems) · [Español](ES-UO-Topic-items-Part-2#uo-moveitems) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-moveitems) · [日本語](JA-UO-Topic-items-Part-2#uo-moveitems) · [한국어](KO-UO-Topic-items-Part-2#uo-moveitems)

<a name="uo-moveitems-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.MoveItems(object? container, object? itemsType, object? itemsColor, object? moveIntoID, object? x, object? y, object? z, object? delayMS);
```

Transfers all suitable items directly from one container to another or to the ground. Items are selected by graphic and hue; each stack is transferred entirely. This is carrying things, not character walking or interactive activation of MassMove.

<a name="uo-moveitems-parameters"></a>
### Parameters

- `container` — Serial of the source container, such as backpack, "backpack", name AddObject, or hex-ID. The content must already be downloaded. 0 is not a valid source; ground does not select things around the character. For a backpack, use backpack rather than self.
- `itemsType` - Graphic item, for example 0x0EED - gold. Not ID things and not the mobile body. Negative number or 0xFFFF - all types. Array/type mask is not accepted.
- `itemsColor` — Hue things. -1 (or other negative number) and 0xFFFF - any; 0 - only hue 0. Not serial and not notoriety.
- `moveIntoID` — Serial of the destination container or object alias. For your backpack - backpack. For land - the number 0 (also ground/"ground"/UO.Ground()). The source and destination must be different. -1 is not short for backpack in this command. Self - serial mobile rather than automatically replacing his backpack.
- `x` — For a non-zero container, the position INSIDE its gump; -1,-1 leave the placement to the server. On the ground - world coordinates 0..65535, both are required and non-negative. Not the screen pixels of the game world and not the end point of the route.
- `y` — For a non-zero container, the position INSIDE its gump; -1,-1 leave the placement to the server. On the ground - world coordinates 0..65535, both are required and non-negative. Not the screen pixels of the game world and not the end point of the route.
- `z` — Height of the world when laid out on the ground; use the actual altitude of the site (protocol range -128..127). In the container example, indicate 0. This is not an equipment layer index.
- `delayMS` — Delay between accepted requests in milliseconds. In reality, max(GrabDelay, max(0, DelayMS)); there is also a wait after the last transfer sent. 350 does not mean 350 items and does not guarantee confirmation in 350 ms.

<a name="uo-moveitems-return-value"></a>
### Return value

Registration object? actually returns int 1/true if at least one transfer request is accepted, otherwise 0/false. This is not a number of items or a guarantee that ALL matches will be carried over. Check the content after the server responds. An emergency cancellation aborts the procedure and is not required to return false.

<a name="uo-moveitems-behavior"></a>
### Behavior

- All eight arguments are required. A list of direct children of the original container is created once; There is no recursive traversal. Once a bag is included in the list, it is moved as one item along with its contents, rather than being unpacked.
- Takes the entire current stack of each match. The limit on the number of items or units is not set by this command; for such scenarios see [UO.MassMove](EN-UO-Topic-items#uo-massmove). Ignore is not used as an additional filter for this sample.
- Before each action, it re-checks that the item is still in its original container. Prohibition of nesting a container in itself/descendant and unavailability of the item may result in a skip. A queue is not a transaction: actions already submitted are not rolled back.
- If source=0, identical source/destination or ground with negative X/Y, returns 0 and reports an error. The server determines the resolution, range, capacity and final result. Do not perform other operations with lifted items at the same time.

<a name="uo-moveitems-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-moveitems-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.MoveItems("lasttarget", 0x0EED, -1, "backpack", -1, -1, 0, 350);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveitems-1-collect-gold-from-a-selected-chest-into-a-backpack---direct-script"></a>
#### 1. Collect gold from a selected chest into a backpack - direct script

**Parameters and execution flow:**

- 0x0EED - type of gold; -1 to ItemsColor — any hue. -1,-1 after backpack - automatic position in the gump, not the ground. 350 ms - the minimum desired delay, taking into account GrabDelay. All straight stacks of gold are taken whole.

```csharp
var source = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(source == 0) || Truth(source == UO.Backpack()) || !(Truth(UO.Exists(source))))
{
    return null;
}
var sent = UO.MoveItems(source, 0x0EED, -1, "backpack", -1, -1, 0, 350);
if (Truth(Truth(sent) == false))
{
    UO.Print("No gold transfer request was accepted");
}

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moveitems-2-place-bandages-in-the-specified-location-of-the-chest-gump---script-function"></a>
#### 2. Place bandages in the specified location of the chest gump - script function

**Parameters and execution flow:**

- 0x0E21 - bandages, not a human body. backpack - source, destination - serial of the chest. All matches are directed to one point 30,40; the server can merge the stacks or adjust the position.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var destination = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(destination == 0) || Truth(destination == UO.Backpack()) || !(Truth(UO.Exists(destination))))
    {
        return null;
    }

    var sent = UO.MoveItems("backpack", 0x0E21, -1, destination, 30, 40, 0, 350);
    if (Truth(sent != 0))
    {
        UO.Print("Transfer requested; verify the destination contents");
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

<a name="uo-moveitems-3-place-all-straight-stacks-of-the-selected-type-side-by-side-on-the-ground---scenario-class"></a>
#### 3. Place all straight stacks of the selected type side by side on the ground - scenario class

**Parameters and execution flow:**

- itemType specifies the type, not the quantity; all of its straight stacks are carried in a backpack. X+1/Y/Z is an example of an adjacent point at the same height: for a slope/wall, select the correct coordinate. 0 assignment is required for world mode. true only indicates an accepted request, not a freed backpack.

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
        if (!(Truth(DropTypeBesideMe(0x0EED))))
        {
            UO.Print("No ground drop request was accepted");
        }

        return null;
    }

    dynamic DropTypeBesideMe(dynamic itemType)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        var x = UO.GetX() + 1;
        var y = UO.GetY();
        var z = UO.GetZ();
        return UO.MoveItems("backpack", itemType, -1, 0, x, y, z, 350);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveitems-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-moveitems-uomoveitemscontainer-itemstype-itemscolor-moveintoid-x-y-z-delayms--uomoveitemsanyanyanyanyanyanyanyany"></a>
#### `UO.MoveItems(container, itemsType, itemsColor, moveIntoID, x, y, z, delayMS)` — `UO.MoveItems(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameters:** `container` (Any), `itemsType` (Any), `itemsColor` (Any), `moveIntoID` (Any), `x` (Any), `y` (Any), `z` (Any), `delayMS` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-4#helper-4bd96a4eb4b62879).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItems`](EN-Runtime-Helpers-7#helper-7261a5608a571268): `bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "moveitems": return new InjectionValue(bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-name"></a>
## UO.Name

[Українська](UO-Topic-items-Part-2#uo-name) · [Русский](RU-UO-Topic-items-Part-2#uo-name) · [English](EN-UO-Topic-items-Part-2#uo-name) · [Deutsch](DE-UO-Topic-items-Part-2#uo-name) · [Français](FR-UO-Topic-items-Part-2#uo-name) · [Italiano](IT-UO-Topic-items-Part-2#uo-name) · [Español](ES-UO-Topic-items-Part-2#uo-name) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-name) · [日本語](JA-UO-Topic-items-Part-2#uo-name) · [한국어](KO-UO-Topic-items-Part-2#uo-name)

<a name="uo-name-c-signatures"></a>
### C# signatures

```csharp
string UO.Name();
```

Reads the character's name.

<a name="uo-name-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-name-return-value"></a>
### Return value

string is a name known to the client. An empty string means an empty/unknown value or no object. This is not serial or a profile path. The game name/title is not translated by language IDE.

<a name="uo-name-behavior"></a>
### Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-name-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-name-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Name();
UO.Print("Name: " + Convert.ToString(result));
```

<a name="uo-name-1-show-text-after-login---direct-script"></a>
#### 1. Show text after login - direct script

**Parameters and execution flow:**

- There are no parameters: self is read.
- The empty string is handled explicitly; this is not the text "0".

```csharp
var text = UO.Name();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-name-2-add-text-to-log-message---script-function"></a>
#### 2. Add text to log message - script function

**Parameters and execution flow:**

- Your character is read, the value is stored as a line.
- The + operator joins strings; Convert.ToString is not needed for this result.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Name();
    UO.Print("Player имя: " + text);
    return null;
}
```

<a name="uo-name-3-compare-two-snapshots---scenario-class"></a>
#### 3. Compare two snapshots - scenario class

**Parameters and execution flow:**

- Both calls refer to self; UO.Wait sets the pause 1000 ms.
- The difference may mean updating data or leaving the world. The example does not change the name or title.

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
        var previous = UO.Name();
        await Delay(1000);
        var current = UO.Name();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-name-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-name-uoname--uoname"></a>
#### `UO.Name()` — `UO.Name()`

**Parameters:** No parameters.

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Name]`](Runtime-Helpers-3.md#helper-32330721e3724d05).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](EN-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetName(bridge.Self)
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddText`](EN-Runtime-Helpers-6#helper-69230d5b0add3341).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-picking"></a>
## UO.Picking

[Українська](UO-Topic-items-Part-2#uo-picking) · [Русский](RU-UO-Topic-items-Part-2#uo-picking) · [English](EN-UO-Topic-items-Part-2#uo-picking) · [Deutsch](DE-UO-Topic-items-Part-2#uo-picking) · [Français](FR-UO-Topic-items-Part-2#uo-picking) · [Italiano](IT-UO-Topic-items-Part-2#uo-picking) · [Español](ES-UO-Topic-items-Part-2#uo-picking) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-picking) · [日本語](JA-UO-Topic-items-Part-2#uo-picking) · [한국어](KO-UO-Topic-items-Part-2#uo-picking)

<a name="uo-picking-c-signatures"></a>
### C# signatures

```csharp
int UO.Picking();
```

Checks whether the client's cursor is occupied by a picked up item.

<a name="uo-picking-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-picking-return-value"></a>
### Return value

int 1 - ItemHold.Enabled set; 0 - not installed. This is a client state, not ID or server delivery confirmation. An object picked up by a mouse or other script is taken into account.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-picking-behavior"></a>
### Behavior

- Reading does not pick up or drop an object.
- For your own transfer, also check the result of Drag/DragItem; someone else's busy cursor does not mean that the desired item was successfully taken.

<a name="uo-picking-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-picking-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Picking();
UO.Print("Picking: " + Convert.ToString(result));
```

<a name="uo-picking-1-show-status---direct-script"></a>
#### 1. Show status - direct script

**Parameters and execution flow:**

- There are no arguments.
- 1 or 0 is displayed.

```csharp
UO.Print(Convert.ToString(UO.Picking()));
```

<a name="uo-picking-2-check-occupied-hands-before-grip---script-function"></a>
#### 2. Check occupied hands before grip - script function

**Parameters and execution flow:**

- One Drag argument means the entire stack and timeout=0.
- Picking checks the client's shared cursor. Do not run two independent migrations at the same time.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Picking() == 0))
    {
        if (Truth(UO.Drag("loot")))
        {
            var dropped = UO.DropItem("backpack", -1, -1, 0);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-picking-3-wait-for-free-cursor-with-limit---script-class"></a>
#### 3. Wait for free cursor with limit - script class

**Parameters and execution flow:**

- The check is repeated up to twenty times with pauses of 50 ms.
- The command does not release the cursor or cancel someone else's move.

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
        var tries = 0;
        while (Truth(UO.Picking()) && Truth(tries < 20))
        {
            await Delay(50);
            tries = tries + 1;
        }

        if (Truth(UO.Picking()))
        {
            UO.Print("Cursor is still occupied");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-picking-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-picking-uopicking--uopicking"></a>
#### `UO.Picking()` — `UO.Picking()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Picking`](EN-Runtime-Helpers-7#helper-7252ce62bf60c66b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Picking`](EN-Runtime-Helpers-A#helper-a3ba5525b22895dd): `bridge.Picking()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Picking() => bridge.Picking();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-receiveobjectname"></a>
## UO.ReceiveObjectName

[Українська](UO-Topic-items-Part-2#uo-receiveobjectname) · [Русский](RU-UO-Topic-items-Part-2#uo-receiveobjectname) · [English](EN-UO-Topic-items-Part-2#uo-receiveobjectname) · [Deutsch](DE-UO-Topic-items-Part-2#uo-receiveobjectname) · [Français](FR-UO-Topic-items-Part-2#uo-receiveobjectname) · [Italiano](IT-UO-Topic-items-Part-2#uo-receiveobjectname) · [Español](ES-UO-Topic-items-Part-2#uo-receiveobjectname) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-receiveobjectname) · [日本語](JA-UO-Topic-items-Part-2#uo-receiveobjectname) · [한국어](KO-UO-Topic-items-Part-2#uo-receiveobjectname)

<a name="uo-receiveobjectname-c-signatures"></a>
### C# signatures

```csharp
void UO.ReceiveObjectName(object? id);
void UO.ReceiveObjectName(object? id, object? timeout);
```

Requests the name of an object with a single-click request.

<a name="uo-receiveobjectname-parameters"></a>
### Parameters

- `id` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.
- `timeout` — Optional int, milliseconds; default is 0. A negative value does not add anticipation.

<a name="uo-receiveobjectname-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-receiveobjectname-behavior"></a>
### Behavior

- Bridge.ReceiveObjectName calls Click(id), then waits until max(0,timeout) until GetName(id) is empty; pause no more than 25 ms. An already well-known name ends the wait immediately.
- Without timeout, only Click is executed. There is no return name: read GetName separately; the end of the wait can mean timeout.

<a name="uo-receiveobjectname-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-receiveobjectname-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.ReceiveObjectName");
UO.ReceiveObjectName("lasttarget");
```

<a name="uo-receiveobjectname-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests the name of an object with a single-click request.

```csharp
UO.ReceiveObjectName("lasttarget");
```

<a name="uo-receiveobjectname-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge.ReceiveObjectName calls Click(id), then waits until max(0,timeout) until GetName(id) is empty; pause no more than 25 ms. An already well-known name ends the wait immediately.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.ReceiveObjectName("lasttarget", 1000);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-receiveobjectname-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Without timeout, only Click is executed. There is no return name: read GetName separately; the end of the wait can mean timeout.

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
            UO.ReceiveObjectName(id, 1000);
            UO.Print(UO.GetName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-receiveobjectname-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-receiveobjectname-uoreceiveobjectnameid--uoreceiveobjectnameany"></a>
#### `UO.ReceiveObjectName(id)` — `UO.ReceiveObjectName(Any)`

**Parameters:** `id` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ReceiveObjectName`](EN-Runtime-Helpers-C#helper-cd2f61ecfb215ff7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReceiveObjectName`](EN-Runtime-Helpers-6#helper-6ede7c066513a832): `bridge.ReceiveObjectName(GetObject(id), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void ReceiveObjectName(InjectionValue id) => bridge.ReceiveObjectName(GetObject(id), 0);
```

<a name="uo-receiveobjectname-uoreceiveobjectnameid-timeout--uoreceiveobjectnameanyany"></a>
#### `UO.ReceiveObjectName(id, timeout)` — `UO.ReceiveObjectName(Any,Any)`

**Parameters:** `id` (Any), `timeout` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ReceiveObjectName`](EN-Runtime-Helpers-1#helper-13660913ea1708f6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReceiveObjectName`](EN-Runtime-Helpers-6#helper-6ede7c066513a832): `bridge.ReceiveObjectName(GetObject(id), NumberConversions.ToInt(timeout))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void ReceiveObjectName(InjectionValue id, InjectionValue timeout) => bridge.ReceiveObjectName(GetObject(id), NumberConversions.ToInt(timeout));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ticksuse"></a>
## UO.TicksUse

[Українська](UO-Topic-items-Part-2#uo-ticksuse) · [Русский](RU-UO-Topic-items-Part-2#uo-ticksuse) · [English](EN-UO-Topic-items-Part-2#uo-ticksuse) · [Deutsch](DE-UO-Topic-items-Part-2#uo-ticksuse) · [Français](FR-UO-Topic-items-Part-2#uo-ticksuse) · [Italiano](IT-UO-Topic-items-Part-2#uo-ticksuse) · [Español](ES-UO-Topic-items-Part-2#uo-ticksuse) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-ticksuse) · [日本語](JA-UO-Topic-items-Part-2#uo-ticksuse) · [한국어](KO-UO-Topic-items-Part-2#uo-ticksuse)

<a name="uo-ticksuse-c-signatures"></a>
### C# signatures

```csharp
int UO.TicksUse();
```

Reads the saved mark TicksUse.

<a name="uo-ticksuse-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-ticksuse-return-value"></a>
### Return value

int — mark UO.Timer in tenths of a second from the start of runtime. 0 - the mark has not yet been set or the event occurred in the first tenth of a second; it is not milliseconds or calendar time.

<a name="uo-ticksuse-behavior"></a>
### Behavior

- Returns the field ticksUse. It is updated by UseObject; it is not automatic observation of all manual/server activities. The command itself does not change the mark.
- UO.Timer() - the mark calculates the age in tenths of a second. Marks are not compared between different runtimes.

<a name="uo-ticksuse-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-ticksuse-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.TicksUse();
UO.Print("TicksUse: " + Convert.ToString(result));
```

<a name="uo-ticksuse-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads the saved mark TicksUse.

```csharp
var stamp = UO.TicksUse();
UO.Print(stamp);
```

<a name="uo-ticksuse-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Returns the field ticksUse. It is updated by UseObject; it is not automatic observation of all manual/server activities. The command itself does not change the mark.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var stamp = UO.TicksUse();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

<a name="uo-ticksuse-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- UO.Timer() - the mark calculates the age in tenths of a second. Marks are not compared between different runtimes.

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
        var before = UO.TicksUse();
        UO.Wait(250);
        var after = UO.TicksUse();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ticksuse-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-ticksuse-uoticksuse--uoticksuse"></a>
#### `UO.TicksUse()` — `UO.TicksUse()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksUse`](EN-Runtime-Helpers-8#helper-852f23a33a98af54).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int TicksUse() => ticksUse;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-updateobject"></a>
## UO.UpdateObject

[Українська](UO-Topic-items-Part-2#uo-updateobject) · [Русский](RU-UO-Topic-items-Part-2#uo-updateobject) · [English](EN-UO-Topic-items-Part-2#uo-updateobject) · [Deutsch](DE-UO-Topic-items-Part-2#uo-updateobject) · [Français](FR-UO-Topic-items-Part-2#uo-updateobject) · [Italiano](IT-UO-Topic-items-Part-2#uo-updateobject) · [Español](ES-UO-Topic-items-Part-2#uo-updateobject) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-updateobject) · [日本語](JA-UO-Topic-items-Part-2#uo-updateobject) · [한국어](KO-UO-Topic-items-Part-2#uo-updateobject)

<a name="uo-updateobject-c-signatures"></a>
### C# signatures

```csharp
void UO.UpdateObject(object? id);
```

Requests an update to an already loaded object.

<a name="uo-updateobject-parameters"></a>
### Parameters

- `id` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.

<a name="uo-updateobject-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-updateobject-behavior"></a>
### Behavior

- For Mobile it is called RequestMobileStatus(..., true), for Item - SingleClick. If serial is not present in both local tables, there is no action. This is not downloading an unknown object or confirming an update.
- Bridge sends the request on the game thread. Server rules apply; There is no built-in waiting for confirmation.

<a name="uo-updateobject-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-updateobject-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.UpdateObject");
UO.UpdateObject(UO.GetSerial("lasttarget"));
```

<a name="uo-updateobject-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests an update to an already loaded object.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UpdateObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-updateobject-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- For Mobile it is called RequestMobileStatus(..., true), for Item - SingleClick. If serial is not present in both local tables, there is no action. This is not downloading an unknown object or confirming an update.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UpdateObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-updateobject-3-full-helper-function---script-class"></a>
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
            UO.UpdateObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-updateobject-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-updateobject-uoupdateobjectid--uoupdateobjectany"></a>
#### `UO.UpdateObject(id)` — `UO.UpdateObject(Any)`

**Parameters:** `id` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.UpdateObject`](EN-Runtime-Helpers-0#helper-0d345d055a27ec35).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UpdateObject`](EN-Runtime-Helpers-9#helper-92590b11e4e0afa5): `bridge.UpdateObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void UpdateObject(InjectionValue id) => bridge.UpdateObject(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-usefromground"></a>
## UO.UseFromGround

[Українська](UO-Topic-items-Part-2#uo-usefromground) · [Русский](RU-UO-Topic-items-Part-2#uo-usefromground) · [English](EN-UO-Topic-items-Part-2#uo-usefromground) · [Deutsch](DE-UO-Topic-items-Part-2#uo-usefromground) · [Français](FR-UO-Topic-items-Part-2#uo-usefromground) · [Italiano](IT-UO-Topic-items-Part-2#uo-usefromground) · [Español](ES-UO-Topic-items-Part-2#uo-usefromground) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-usefromground) · [日本語](JA-UO-Topic-items-Part-2#uo-usefromground) · [한국어](KO-UO-Topic-items-Part-2#uo-usefromground)

<a name="uo-usefromground-c-signatures"></a>
### C# signatures

```csharp
int UO.UseFromGround(object? @type);
int UO.UseFromGround(object? @type, object? color);
```

Searches for an object of the given graphic on the ground/in the world and immediately calls its application. Typically used for nearby objects, such as opening a backpack. An important feature of this runtime: the search is based on FindType and can also find mobile with the same body; This is not strictly an item-only selection. For items with an explicit radius and closest selection, use UseType(..., ground, ...).

<a name="uo-usefromground-parameters"></a>
### Parameters

- `type` — Mandatory graphic. For example, 0x0E75 is a backpack. Number or numeric hex string; negative number/0xFFFF — any graphic. Body values ​​such as 0x0190 (male) and 0x0191 (female) can select mobile; do not substitute them for the type of the item. Two types are not transmitted at the same time by this form.
- `color` - Optional hue, default - 1 (any). Negative number/0xFFFF - any, 0 - only hue 0. There are no other parameters: container, distance, nearest and maxZ are not added to this command.

<a name="uo-usefromground-return-value"></a>
### Return value

int - serial of the first object found, passed to UseObject, or 0. This is not the number of objects, not graphic and not true/false. The object may be found, but the server may not allow it to be used. Check id != 0 and the expected game effect separately.

<a name="uo-usefromground-behavior"></a>
### Behavior

- Uses the current FindDistance and FindVertical, takes into account Ignore. The search container is fixed to ground, nested content is not traversed. Mobiles exclude self; there is no separate restriction on life/visibility/notoriety.
- Updates FindItem/FindCount/GetFoundItems with all search matches, but only applies the first result. The closest one is not guaranteed; world objects are checked before mobiles.
- Does not pick up an item in the backpack, does not move the character, does not wait for a server response or the end of the target. If there is no match, prints a message. To search without an action, use [UO.FindType](EN-UO-Topic-search-Part-2#uo-findtype).

<a name="uo-usefromground-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-usefromground-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.UseFromGround(0x0E75);
UO.Print("UseFromGround: " + Convert.ToString(result));
```

<a name="uo-usefromground-1-open-a-lying-backpack-of-a-standard-type---direct-script"></a>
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

<a name="uo-usefromground-2-apply-a-backpack-of-the-desired-color-nearby-at-the-same-height---script-function"></a>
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

<a name="uo-usefromground-3-full-function-with-explicit-search-radius---script-class"></a>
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
<a name="uo-usefromground-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-usefromground-uousefromgroundtype--uousefromgroundany"></a>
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

<a name="uo-usefromground-uousefromgroundtype-color--uousefromgroundanyany"></a>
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

---

<a name="uo-useitemonmobile"></a>
## UO.UseItemOnMobile

[Українська](UO-Topic-items-Part-2#uo-useitemonmobile) · [Русский](RU-UO-Topic-items-Part-2#uo-useitemonmobile) · [English](EN-UO-Topic-items-Part-2#uo-useitemonmobile) · [Deutsch](DE-UO-Topic-items-Part-2#uo-useitemonmobile) · [Français](FR-UO-Topic-items-Part-2#uo-useitemonmobile) · [Italiano](IT-UO-Topic-items-Part-2#uo-useitemonmobile) · [Español](ES-UO-Topic-items-Part-2#uo-useitemonmobile) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-useitemonmobile) · [日本語](JA-UO-Topic-items-Part-2#uo-useitemonmobile) · [한국어](KO-UO-Topic-items-Part-2#uo-useitemonmobile)

<a name="uo-useitemonmobile-c-signatures"></a>
### C# signatures

```csharp
void UO.UseItemOnMobile(object? itemSerial, object? targetSerial);
```

Prepares the character's target and uses the item.

<a name="uo-useitemonmobile-parameters"></a>
### Parameters

- `itemSerial` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.
- `targetSerial` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.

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

<a name="uo-useitemonmobile-3-full-helper-function---script-class"></a>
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
<a name="uo-useitemonmobile-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-useitemonmobile-uouseitemonmobileitemserial-targetserial--uouseitemonmobileanyany"></a>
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

---

<a name="uo-useobject"></a>
## UO.UseObject

[Українська](UO-Topic-items-Part-2#uo-useobject) · [Русский](RU-UO-Topic-items-Part-2#uo-useobject) · [English](EN-UO-Topic-items-Part-2#uo-useobject) · [Deutsch](DE-UO-Topic-items-Part-2#uo-useobject) · [Français](FR-UO-Topic-items-Part-2#uo-useobject) · [Italiano](IT-UO-Topic-items-Part-2#uo-useobject) · [Español](ES-UO-Topic-items-Part-2#uo-useobject) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-useobject) · [日本語](JA-UO-Topic-items-Part-2#uo-useobject) · [한국어](KO-UO-Topic-items-Part-2#uo-useobject)

<a name="uo-useobject-c-signatures"></a>
### C# signatures

```csharp
void UO.UseObject(object? objID);
```

Requests the use of an object by serial. Bridge calls GameActions.DoubleClick; The item is not searched by type.

<a name="uo-useobject-parameters"></a>
### Parameters

- `objID` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.

<a name="uo-useobject-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-useobject-behavior"></a>
### Behavior

- GetObject allows alias; unknown name gives -1. After the call, runtime updates TicksUse with the value of UO.Timer; This is the moment of the request, not the server's confirmation.
- Bridge sends the request on the game thread. Server rules apply; There is no built-in waiting for confirmation.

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

<a name="uo-useobject-3-full-helper-function---script-class"></a>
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
<a name="uo-useobject-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-useobject-uouseobjectobjid--uouseobjectany"></a>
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

<a name="uo-useobject-uouseobjectobjid--uouseobjectinteger"></a>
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

<a name="uo-useobject-uouseobjectobjid--uouseobjectstring"></a>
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

---

<a name="uo-usetype"></a>
## UO.UseType

[Українська](UO-Topic-items-Part-2#uo-usetype) · [Русский](RU-UO-Topic-items-Part-2#uo-usetype) · [English](EN-UO-Topic-items-Part-2#uo-usetype) · [Deutsch](DE-UO-Topic-items-Part-2#uo-usetype) · [Français](FR-UO-Topic-items-Part-2#uo-usetype) · [Italiano](IT-UO-Topic-items-Part-2#uo-usetype) · [Español](ES-UO-Topic-items-Part-2#uo-usetype) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-usetype) · [日本語](JA-UO-Topic-items-Part-2#uo-usetype) · [한국어](KO-UO-Topic-items-Part-2#uo-usetype)

<a name="uo-usetype-c-signatures"></a>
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

<a name="uo-usetype-parameters"></a>
### Parameters

- `type` — Graphic of the item: number or hex string; for example, 0x0F0C is a type of healing potion, 0x0E75 is a backpack. This is not a serial or a body character. A negative number or 0xFFFF allows any type; for meaningful action, accurate graphic is better.
- `color` — Hue of the item, default - 1 (any). Any negative number or 0xFFFF removes the filter; 0 chooses the unpainted item. Not notoriety and not the color of the text.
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

<a name="uo-usetype-3-use-an-item-from-a-pre-selected-container---scenario-class"></a>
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
<a name="uo-usetype-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-usetype-uousetypetype--uousetypeinteger"></a>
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

<a name="uo-usetype-uousetypetype--uousetypestring"></a>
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

<a name="uo-usetype-uousetypetype-color--uousetypeanyany"></a>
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

<a name="uo-usetype-uousetypetype-color--uousetypeintegerinteger"></a>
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

<a name="uo-usetype-uousetypetype-color--uousetypeintegerstring"></a>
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

<a name="uo-usetype-uousetypetype-color--uousetypestringinteger"></a>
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

<a name="uo-usetype-uousetypetype-color--uousetypestringstring"></a>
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

<a name="uo-usetype-uousetypetype-color-container--uousetypeanyanyany"></a>
#### `UO.UseType(type, color, container)` — `UO.UseType(Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `container` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](Runtime-Helpers-E.md#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](EN-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a name="uo-usetype-uousetypetype-color-container-distance--uousetypeanyanyanyany"></a>
#### `UO.UseType(type, color, container, distance)` — `UO.UseType(Any,Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](Runtime-Helpers-E.md#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](EN-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a name="uo-usetype-uousetypetype-color-container-distance-nearest--uousetypeanyanyanyanyany"></a>
#### `UO.UseType(type, color, container, distance, nearest)` — `UO.UseType(Any,Any,Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `nearest` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](Runtime-Helpers-E.md#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](EN-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a name="uo-usetype-uousetypetype-color-container-distance-nearest-maxz--uousetypeanyanyanyanyanyany"></a>
#### `UO.UseType(type, color, container, distance, nearest, maxZ)` — `UO.UseType(Any,Any,Any,Any,Any,Any)`

**Parameters:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](Runtime-Helpers-E.md#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](EN-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-useworldobject"></a>
## UO.UseWorldObject

[Українська](UO-Topic-items-Part-2#uo-useworldobject) · [Русский](RU-UO-Topic-items-Part-2#uo-useworldobject) · [English](EN-UO-Topic-items-Part-2#uo-useworldobject) · [Deutsch](DE-UO-Topic-items-Part-2#uo-useworldobject) · [Français](FR-UO-Topic-items-Part-2#uo-useworldobject) · [Italiano](IT-UO-Topic-items-Part-2#uo-useworldobject) · [Español](ES-UO-Topic-items-Part-2#uo-useworldobject) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-useworldobject) · [日本語](JA-UO-Topic-items-Part-2#uo-useworldobject) · [한국어](KO-UO-Topic-items-Part-2#uo-useworldobject)

<a name="uo-useworldobject-c-signatures"></a>
### C# signatures

```csharp
void UO.UseWorldObject(object? serialOrName);
```

Enables serialOrName through GetObject and calls UseObject. The string name is an object alias, not a graphic/type name.

<a name="uo-useworldobject-parameters"></a>
### Parameters

- `serialOrName` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.

<a name="uo-useworldobject-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-useworldobject-behavior"></a>
### Behavior

- Registered in metadata directly to UserObject. This is a common use of serial, not searching the entire server world.
- Bridge sends the request on the game thread. Server rules apply; There is no built-in waiting for confirmation.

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

<a name="uo-useworldobject-3-full-helper-function---script-class"></a>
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
<a name="uo-useworldobject-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-useworldobject-uouseworldobjectserialorname--uouseworldobjectany"></a>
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

---

<a name="uo-userobject"></a>
## UO.UserObject

[Українська](UO-Topic-items-Part-2#uo-userobject) · [Русский](RU-UO-Topic-items-Part-2#uo-userobject) · [English](EN-UO-Topic-items-Part-2#uo-userobject) · [Deutsch](DE-UO-Topic-items-Part-2#uo-userobject) · [Français](FR-UO-Topic-items-Part-2#uo-userobject) · [Italiano](IT-UO-Topic-items-Part-2#uo-userobject) · [Español](ES-UO-Topic-items-Part-2#uo-userobject) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-userobject) · [日本語](JA-UO-Topic-items-Part-2#uo-userobject) · [한국어](KO-UO-Topic-items-Part-2#uo-userobject)

<a name="uo-userobject-c-signatures"></a>
### C# signatures

```csharp
void UO.UserObject(object? serialOrName);
```

Enables serialOrName through GetObject and calls UseObject. The string name is an object alias, not a graphic/type name.

<a name="uo-userobject-parameters"></a>
### Parameters

- `serialOrName` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.

<a name="uo-userobject-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-userobject-behavior"></a>
### Behavior

- Same usage path as UO.UseWorldObject. The command does not create a custom object or add the name AddObject.
- Bridge sends the request on the game thread. Server rules apply; There is no built-in waiting for confirmation.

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

<a name="uo-userobject-3-full-helper-function---script-class"></a>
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
<a name="uo-userobject-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-userobject-uouserobjectserialorname--uouserobjectany"></a>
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
