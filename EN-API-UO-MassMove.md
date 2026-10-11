[Українська](API-UO-MassMove) · [Русский](RU-API-UO-MassMove) · [English](EN-API-UO-MassMove) · [Deutsch](DE-API-UO-MassMove) · [Français](FR-API-UO-MassMove) · [Italiano](IT-API-UO-MassMove) · [Español](ES-API-UO-MassMove) · [繁體中文](ZH-TW-API-UO-MassMove) · [日本語](JA-API-UO-MassMove) · [한국어](KO-API-UO-MassMove)

# UO.MassMove

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.MassMove();
void UO.MassMove(object? arg0);
void UO.MassMove(object? arg0, object? arg1);
void UO.MassMove(object? arg0, object? arg1, object? arg2);
void UO.MassMove(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MassMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Enables a one-time mass transfer of items of the selected type. After Activate MassMove, drag one suitable item with the mouse: the source container is determined from it. Other items of this type from the same source follow automatically. The third parameter is TYPE/Graphic, not the item's ID. All forms include waiting for the first manual transfer; the explicit destination specifies where it will go.

## Parameters

- `delay` — The first parameter is the delay between transfer requests in milliseconds, an integer from 0 to 2147483647. 350 means 0,35 seconds. With 0 no more than one next carry is sent per game frame. No delay is added to GrabDelay. A negative value disables the mode and clears the queue; for switching off, a clear UO.MassMove() notation is preferred.
- `quantity` - The second parameter is the TOTAL limit of individual items (items), including the first manual transfer. One stack/stack is considered one item, regardless of the quantity inside. 50 means up to 50 whole stacks or 50 single items. The stack is NOT split at this limit. 0 or no parameter - all suitable items. Negative values ​​are not allowed.
- `type` - The third parameter is the item type code (Graphic/Type), the integer 0..65535, for example 0x0EED or the string "0x0EED" for gold. This is NOT serial/ID and NOT the name AddObject. 0 or absence determines the type by the first manual transfer. With an explicit type, dragging another type does not activate the queue; The mode continues to wait for a suitable item.
- `destination` — The fourth parameter is the purpose. Serial of the chest (number/hex-string) or stored name AddObject selects the container; X/Y is a place inside its window. backpack, self and my select the current character's backpack, also with coordinates inside the backpack. ground or 0 selects land: X/Y/Z - absolute position on the map, all three parameters are required. lastcontainer — last opened container; lastobject, lasttarget, lastcorpse, finditem, laststatus are valid if they point to an available container. receiving and catchbag select the installed SetCatchBag container, and if it is not installed, the backpack. self/my here means the backpack, although GetX(self) reads the character's position. Names are compared in a case-insensitive manner; an unknown or not yet set name gives an error rather than dropping the item to the ground. Without destination, the location is remembered from the first manual reset: you can put the sample either inside the container or on the ground. For the earth, the world X/Y/Z of the first reset is remembered.
- `x` — Fifth parameter. For a container, the coordinate inside the container; -1 or 65535 means automatic placement. For land, the absolute map coordinate, from 0 to 65535. For a form without X/Y/Z, -1 is used in an explicit container.
- `y` — Sixth parameter. For a container - the coordinate inside the container, -1/65535 for automatic placement; for the ground - the absolute map coordinate 0..65535. For a form without coordinates in an explicit container, use -1.
- `z` — The seventh parameter is the destination height, integer -128..127. The container usually contains 0; on the ground indicate the actual height. In the short form, the height and X/Y are taken from the manual transfer.

## Return value

void: no value. Activate MassMove means to enable manual transfer waiting. The total line reports the number of individual items for which requests were sent, including the first one. A stack is considered one item; the result does not confirm the acceptance of each request by the server.

## Behavior

- Forms with 0, 1, 2, 3, 4 and 7 arguments are registered. X/Y/Z are specified only together. Forms with 5, 6 or 8 arguments are not supported. Order: delay, quantity, type, destination, x, y, z.
- Activate the BEFORE mouse capture mode. The first manual transfer is considered one item: the stack from 1000 is transferred entirely and consumes only one space from the limit 50. The enabled mode takes full stacks without a split dialog. If part of the stack was taken before inclusion, the transfer is rejected: put the part back and start again.
- One activation refers to one manual transfer. After selecting a sample, the selection mode turns off; the remaining queue is processed automatically. A normal call to MoveItem from another script does not count as manual sample selection.
- The Graphic type is compared. Color is not filtered in this command. Only the direct contents of the source container are processed; The enclosed bags do not open. New items that appear after the queue is created are not added to it. If the sample was lying on the ground, loaded objects of the same type within the capture radius are taken into account.
- Quantity is the upper limit of requests. The command does not automatically retry transfers rejected by the server. If the server fails, the destination is unavailable, the character dies, or the inability to take the next item, the operation is terminated. When the cursor is busy, the queue waits up to 5 seconds to become free.
- UO.MassMove() turns off the mode and cancels the remaining queue. UO.TerminateAll() and leaving the character also cancel it. A request that has already been sent is not rolled back by cancellation. The queue is executed by the client after the command returns; the next line of the script does not mean that the server has already completed the transfer.
- To completely migrate different types of content, use EmptyContainer. To carry one specific item - MoveItem. The eight arguments source, type, color, destination, x, y, z, delay refer to MoveItems, not MassMove.
- Repeatedly calling the same command correctly, while the mode is still waiting for the first mouse drag, turns off the waiting: Deactivate MassMove/MassPriceMove appears directly in the game window. The next call turns the mode back on. After the first transfer, use the no-argument form to stop the remaining queue. Requests that have already been sent are not rolled back.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Enable mouse transfer without limiting the number - direct script

**Parameters and execution flow:**

- delay=350: The next requests are separated by at least 350 ms. quantity=0: There is no upper user limit.
- type, destination and X/Y/Z are not transmitted. After Activate MassMove, drag the sample from the bag to the chest: the type and source are taken from it, the destination is from the drop location.
- If the sample is gold, the loaded gold stacks of the same original container are moved. Items of other types remain. Print only explains the subsequent manual action.

```csharp
UO.MassMove(350, 0);
UO.Print("Drag one sample item to the destination container");
```

### 2. Transfer 50 whole stacks from 100 - script function

**Parameters and execution flow:**

- delay sets 350 ms. total is passed to the second quantity parameter and limits the ENTIRE operation 50 to individual items.
- If the source contains 100 stacks of the same type, 50 entire stacks will be transferred: the first manual one and another 49. Each stack may contain a different amount; it does not affect the counter. If these are single items, 50 single items are transferred.
- There are no other options: the first capture and assignment are selected by the mouse after calling.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var delay = 350;
    var total = 50;
    UO.MassMove(delay, total);
    return null;
}
```

### 3. Select the type of gold and set the chest in advance - scenario class

**Parameters and execution flow:**

- goldType - TYPE gold, not ID a separate stack. AddObject saves the serial of the chest in the chest; replace 0x40005678 with your ID.
- delay=350 ms, quantity=50 individual items, type=0x0EED, destination=chest. The limit includes the first pile and no more than 49; the whole thing.
- x=-1 and y=-1 set automatic placement in the chest, z=0. These are all seven parameters.
- The queue will begin after manually dragging the gold. His original bag will become the source. An explicit chest replaces the mouse reset location; an item of another type does not start the queue.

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
        var goldType = "0x0EED";
        UO.AddObject("chest", "0x40005678");
        UO.MassMove(350, 50, goldType, "chest", -1, -1, 0);
        UO.Print("Now drag one gold stack from the source bag");
        return null;
    }
}
```

### 4. Select a sample with the mouse, but set the ground in advance - direct script

**Parameters and execution flow:**

- delay=350 ms, quantity=0 — all suitable items. type=0 takes the type from the future manual transfer.
- destination=0 means land, so the full triple x,y,z is given. GetX/GetY/GetZ here returns the character's current position.
- After calling, pick up and drop the sample with the mouse. The command will send it and other matching items to the specified coordinates, even if the mouse was over the container. The server checks the availability of land.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
UO.MassMove(350, 0, 0, 0, x, y, z);
```

### 5. Move up to ten items of a known type into a backpack - script function

**Parameters and execution flow:**

- delay=500 — half a second; quantity=10 - ten individual items/stacks for the entire operation.
- type=0x0F7A – graphic type of the item. Please indicate your type; serial number of the form 0x40001234 is not allowed here.
- destination=backpack — character’s backpack. The coordinates are not transmitted, so x=-1, y=-1, z=0 are used inside it.
- The source is selected by first manually transferring a suitable item. If the source is already a backpack, choose a different source bag for useful carry.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MassMove(500, 10, "0x0F7A", "backpack");
    UO.Print("Drag one matching item from the source chest");
    return null;
}
```

### 6. Select a place inside a chest based on an item already lying - scenario class

**Parameters and execution flow:**

- First, manually place the item in the desired location in the chest. The first AddObject selects the chest itself and stores it ID in the chest. The second one selects the item inside it and stores ID in position_sample.
- GetX/GetY for an item inside a container returns its coordinates inside that container. They do not depend on where the chest window is located on the screen.
- delay=350 ms, quantity=50 integer items, type=0 determined by future manual transfer from the source, destination=chest.
- x and y define the selected location inside the chest, the last z=0. The position_sample object only serves to read coordinates; the source and type being migrated are determined by subsequent manual migration.
- For a backpack, replace chest with backpack or self. For land, use ground and map coordinates such as UO.GetX(), UO.GetY(), UO.GetZ() without arguments for the character's current position.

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
        UO.Print("Select the destination chest");
        UO.AddObject("chest");
        UO.Print("Select an item already at the desired position inside that chest");
        UO.AddObject("position_sample");
        var x = UO.GetX("position_sample");
        var y = UO.GetY("position_sample");
        UO.MassMove(350, 50, 0, "chest", x, y, 0);
        UO.Print("Drag one source item to start the transfer");
        return null;
    }
}
```

### 7. From the chest to the ground: select a place with the mouse - direct script

**Parameters and execution flow:**

- delay=350 — at least 350 ms between subsequent requests. quantity=50 - up to 50 individual items/entire stacks, including a sample; these are not 50 units from the same stack.
- After Activate MassMove, pick up the item in the open chest and place it on the ground with your mouse. Its type and original chest are determined by the pattern; world X/Y/Z destinations are remembered at the location of this reset.
- The remaining loaded items of the same type from this chest are sent to the same point on the ground. The contents of nested bags and other types are not affected. For all matching items, replace 50 with 0.
- MassMove has no return value. The procedure ends after the mode is enabled, the queue continues to work in the client. The final message counts requests sent, not server confirmations. To cancel the remaining queue, call UO.MassMove().

```csharp
UO.MassMove(350, 50);
UO.Print("Drag one item from the chest onto the ground");
```
