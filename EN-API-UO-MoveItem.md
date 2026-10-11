[Українська](API-UO-MoveItem) · [Русский](RU-API-UO-MoveItem) · [English](EN-API-UO-MoveItem) · [Deutsch](DE-API-UO-MoveItem) · [Français](FR-API-UO-MoveItem) · [Italiano](IT-API-UO-MoveItem) · [Español](ES-API-UO-MoveItem) · [繁體中文](ZH-TW-API-UO-MoveItem) · [日本語](JA-API-UO-MoveItem) · [한국어](KO-API-UO-MoveItem)

# UO.MoveItem

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.MoveItem(object? arg0);
int UO.MoveItem(object? arg0, object? arg1);
int UO.MoveItem(object? arg0, object? arg1, object? arg2);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

Transfers one specific item/stack via serial: capture and drop into a container or onto the ground.

## Parameters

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

## Return value

int 1 — the client accepted the capture and reset request; 0—request failed. When waitConfirmation=true, one additionally requires an observable change in container/coordinates or a decrease in the original stack. This is not the serial of the new stack or the number of transferred items. The server may refuse to operate.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

## Behavior

- All argument lengths from 1 to 8 are supported. Given x, you can omit y/z: the default values ​​described are used for them.
- The known destination name is resolved before capture. For ground, use ground/0 explicitly; a typo in the name should not throw the item onto the floor.
- The item can be in a chest, bag, or backpack: ground sets the destination on the ground, regardless of the original container. The first argument specifies the serial of the item itself, not the chest or type. The team performs the tackle itself; There is no need to first grab the item with the mouse.
- When DropCheckCoord is turned on, dumping to the ground beyond two cells is rejected. The server additionally checks the availability of space. X/Y are map cells, not gump pixels; Z—height of the selected surface, including negative. For a container, X/Y still means the location inside its gump.
- Waiting for confirmation uses the state of the client's world: for a partial stack - a decrease in quantity, for a whole - a container, for the ground another X/Y/Z. Inside the container, the exact location of the gump is not confirmed by this expectation; disappearing/merging stacks can complicate verification.
- This is not a confirmation of a separate transaction ID. If the item was already in the same container, matching the container does not prove a new move within the gump.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. The entire item in the backpack is a direct script

**Parameters and execution flow:**

- loot - name AddObject; amount is missing and equal to 0, destination is backpack.
- One item/stack is transferred, not all items of a given type.

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

### 2. Part of the stack to a specific chest location - script function

**Parameters and execution flow:**

- amount=10 units of one stack, chest is the name of the container, x/y=60/70 inside the gump, z=0.
- The quantity does not have the "ten stacks" value adopted by MassMove.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.MoveItem("loot", 10, "chest", 60, 70, 0);
    return null;
}
```

### 3. The land under the character is a scenario class

**Parameters and execution flow:**

- ground explicitly selects land; missing X/Y/Z are taken from the character.
- For another point, pass its world coordinates, taking into account the range and DropCheckCoord.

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
        var ok = UO.MoveItem("loot", 0, "ground");
        return null;
    }
}
```

### 4. From the chest to the ground next to the character - direct script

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

### 5. Request Observable Confirmation - Script Function

**Parameters and execution flow:**

- timeout=1500 ms is used because waitConfirmation=true. x/y=-1 — automatic place.
- 0 may indicate a timeout for a request that has already been sent. Don't repeat the transfer blindly; Please check the current condition of the item first.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
