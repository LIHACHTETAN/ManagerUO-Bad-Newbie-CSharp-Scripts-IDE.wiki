# UO.MassMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Enables a one-time mass transfer of items of the selected type. After Activate MassMove, drag one suitable item with the mouse: the source container is determined from it. Other items of this type from the same source follow automatically. The third parameter is TYPE/Graphic, not ID of the item. All forms include waiting for the first manual transfer; the explicit destination specifies where it will go.

## Exact syntax

```text
UO.MassMove() -> Unit
UO.MassMove(delay:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

## Parameters

- `delay` — The first parameter is the delay between transfer requests in milliseconds, an integer from 0 to 2147483647. 350 means 0,35 seconds. With 0, no more than one next transfer is sent per game frame. No delay is added to GrabDelay. A negative value disables the mode and clears the queue; for shutdown, the clear notation UO.MassMove() is preferred.
- `quantity` — The second parameter is the TOTAL limit of individual object items (items), including the first manual transfer. One stack/stack counts as one item, regardless of the quantity inside. 50 means up to 50 entire stacks or 50 single items. The stack is NOT split at this limit. 0 or no parameter - all suitable items. Negative values ​​are not allowed.
- `type` — The third parameter is the item type code (Graphic/Type), an integer 0..65535, for example 0x0EED or the string "0x0EED" for gold. This is NOT serial/ID and NOT the name AddObject. 0 or absence determines the type by the first manual transfer. With an explicit type, dragging another type does not activate the queue; The mode continues to wait for a suitable item.
- `destination` — The fourth parameter is destination. Chest Serial (number/hex-string) or saved name AddObject selects a container; X/Y - a place inside his window. backpack, self and my select the current character's backpack, also with the coordinates inside the backpack. ground or 0 selects land: X/Y/Z - absolute position on the map, all three parameters are required. lastcontainer - last opened container; lastobject, lasttarget, lastcorpse, finditem, laststatus are valid if they point to an available container. receiving and catchbag select the installed SetCatchBag container, and if it is not installed, the backpack. self/my here means exactly the backpack, although GetX(self) reads the character's position. Names are compared in a case-insensitive manner; an unknown or not yet set name gives an error rather than dropping the item to the ground. Without destination, the location is remembered from the first manual reset: you can put the sample either inside the container or on the ground. For the earth, the world X/Y/Z of the first reset is remembered.
- `x` — Fifth parameter. For a container, the coordinate inside the container; -1 or 65535 means automatic placement. For the ground - the absolute map coordinate, from 0 to 65535. For a form without X/Y/Z, -1 is used in the explicit container.
- `y` — Sixth parameter. For a container - the coordinate inside the container, -1/65535 for automatic placement; for the ground - the absolute map coordinate 0..65535. For a form without coordinates in an explicit container, -1 is used.
- `z` — The seventh parameter is the destination height, integer -128..127. The container usually contains 0; on the ground indicate the actual height. In the short form, the height and X/Y are taken from the manual transfer.

## Returns

Unit: no value. Activate MassMove means enabling manual transfer waiting. The total line reports the number of individual items for which requests were sent, including the first one. The stack is considered one item; the result does not confirm the acceptance of each request by the server.

## Behavior

- Registered forms with 0, 1, 2, 3, 4 and 7 arguments. X/Y/Z can only be specified together. Forms with 5, 6, or 8 arguments are not supported. Order: delay, quantity, type, destination, x, y, z.
- UO.MassMove(350, 0) and the console command massmove 350 0 enable the mode. With the standard client prefix in game chat, enter ,massmove 350 0. A command can be assigned to a key through the action of the macro Basic Command.
- Activate the BEFORE mouse capture mode. The first manual transfer counts as one item: the entire stack of 1000 is transferred and only consumes one space from the 50 limit. The enabled mode takes full stacks without a split dialog. If part of the stack was taken before inclusion, the transfer is rejected: put the part back and start again.
- One activation refers to one manual transfer. After selecting a sample, the selection mode turns off; the remaining queue is processed automatically. Simply calling MoveItem from another script does not count as manual sample selection.
- The type Graphic is compared. Color is not filtered in this command. Only the direct contents of the source container are processed; The enclosed bags do not open. New items that appear after the queue is created are not added to it. If the sample was lying on the ground, loaded objects of the same type within the capture radius are taken into account.
- Quantity is the upper limit of requests. The command does not automatically retry transfers rejected by the server. If the server fails, the destination is unavailable, the character dies, or the inability to take the next item, the operation is terminated. When the cursor is busy, the queue waits up to 5 seconds to become free.
- UO.MassMove() turns off the mode and cancels the remaining queue. UO.TerminateAll() and exiting the character also cancel it. A request that has already been sent is not rolled back by cancellation. The queue is executed by the client after the command returns; the next line of the script does not mean that the server has already completed the transfer.
- To completely migrate different types of content, use EmptyContainer. To transfer one specific item - MoveItem. The eight arguments source, type, color, destination, x, y, z, delay refer to MoveItems, not MassMove.
- Repeatedly calling the same command correctly, while the mode is still waiting for the first mouse drag, turns off the waiting: Deactivate MassMove/MassPriceMove appears directly in the game window. The next call turns the mode back on. After the first transfer, use the no-argument form to stop the remaining queue. Requests that have already been sent are not rolled back.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Enables a one-time mass transfer of items of the selected type. After Activate MassMove, drag one suitable item with the mouse: the source container is determined from it. Other items of this type from the same source follow automatically. The third parameter is TYPE/Graphic, not ID of the item. All forms include waiting for the first manual transfer; the explicit destination specifies where it will go.

Registered forms:
```text
UO.MassMove() -> Unit
UO.MassMove(delay:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

Registered forms with 0, 1, 2, 3, 4 and 7 arguments. X/Y/Z can only be specified together. Forms with 5, 6, or 8 arguments are not supported. Order: delay, quantity, type, destination, x, y, z.

Tested fragment C#:
```csharp
case "massmove":
                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);
                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),
                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,
                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,
                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,
                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,
                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,
                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);
                    break;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. MassMove

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

UO.MassMove(350, 0) and the console command massmove 350 0 enable the mode. With the standard client prefix in game chat, enter ,massmove 350 0. A command can be assigned to a key through the macro action Basic Command.

Tested fragment C#:
```csharp
public void MassMove(int delayMs, int quantity, int type, int destination, int x, int y, int z)
            => Invoke(() => _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `MassMove`.

Unit: no value. Activate MassMove means enabling manual transfer waiting. The total line reports the number of individual items for which requests were sent, including the first one. The stack is considered one item; the result does not confirm the acceptance of each request by the server.


## Examples

### Enable mouse drag without limit

```vb
# Enable mouse drag without limit
#
# Enables a one-time mass transfer of items of the selected type. After Activate MassMove
# drag one suitable item with the mouse: the initial container is determined from it. The rest
# items of this type from the same source follow automatically. Third parameter -
# TYPE/Graphic, not ID item. All forms include waiting for the first manual transfer; explicit
# the destination determines where he will go.
#
# Unit: no value. Activate MassMove means enabling manual transfer waiting. Final
# The line reports the number of individual items for which requests were sent, including the first one. Stack
# counts as one item; the result does not confirm the acceptance of each request by the server.

# delay=350: The following requests are separated by at least 350 ms. quantity=0: top custom
# there is no limit.
# type, destination and X/Y/Z are not transmitted. After Activate MassMove drag the sample from the bag to
# chest: type and source are taken from it, destination - from the dump location.
# If the sample is gold, the loaded gold stacks of the same original container are moved.
# Items of other types remain. Print only explains the subsequent manual action.

SUB SortGold()
    UO.MassMove(350, 0)
    UO.Print('Drag one sample item to the destination container')
END SUB
```

**Parameter and execution notes:**

- delay=350: The following requests are separated by at least 350 ms. quantity=0: There is no upper user limit.
- type, destination and X/Y/Z are not transmitted. After Activate MassMove, drag the sample from the bag to the chest: the type and source are taken from it, the destination is from the drop location.
- If the sample is gold, the loaded gold stacks of the same original container are moved. Items of other types remain. Print only explains the subsequent manual action.

### Move 50 entire stacks from 100

```vb
# Move 50 entire stacks from 100
#
# Enables a one-time mass transfer of items of the selected type. After Activate MassMove
# drag one suitable item with the mouse: the initial container is determined from it. The rest
# items of this type from the same source follow automatically. Third parameter -
# TYPE/Graphic, not ID item. All forms include waiting for the first manual transfer; explicit
# the destination determines where he will go.
#
# Unit: no value. Activate MassMove means enabling manual transfer waiting. Final
# The line reports the number of individual items for which requests were sent, including the first one. Stack
# counts as one item; the result does not confirm the acceptance of each request by the server.

# delay sets 350 ms. total is passed to the second parameter quantity and limits the ENTIRE operation
# 50 separate items.
# If the source contains 100 stacks of the same type, the entire 50 stacks will be transferred: the first
# manual and also 49. Each stack may contain a different amount; it does not affect the counter. If
# These are single items, 50 single items are carried.
# There are no other options: the first capture and assignment are selected by the mouse after calling.

SUB MoveFifty()
    VAR delay = 350
    VAR total = 50
    UO.MassMove(delay, total)
END SUB
```

**Parameter and execution notes:**

- delay sets 350 ms. total is passed to the second parameter quantity and limits the ENTIRE operation of 50 to individual items.
- If the source contains 100 stacks of the same type, the entire 50 stacks will be transferred: the first manual one and another 49. Each stack may contain a different amount; it does not affect the counter. If these are single items, 50 single items are transferred.
- There are no other options: the first capture and assignment are selected by the mouse after calling.

### Select the type of gold and set the chest in advance

```vb
# Select the type of gold and set the chest in advance
#
# Enables a one-time mass transfer of items of the selected type. After Activate MassMove
# drag one suitable item with the mouse: the initial container is determined from it. The rest
# items of this type from the same source follow automatically. Third parameter -
# TYPE/Graphic, not ID item. All forms include waiting for the first manual transfer; explicit
# the destination determines where he will go.
#
# Unit: no value. Activate MassMove means enabling manual transfer waiting. Final
# The line reports the number of individual items for which requests were sent, including the first one. Stack
# counts as one item; the result does not confirm the acceptance of each request by the server.

# goldType - TYPE gold, not ID a separate stack. AddObject saves serial chest to chest;
# replace 0x40005678 with your ID.
# delay=350 ms, quantity=50 individual items, type=0x0EED, destination=chest. The limit includes
# the first stack and no more 49; the whole thing.
# x=-1 and y=-1 set automatic placement in the chest, z=0. These are all seven parameters.
# The queue will begin after manually dragging the gold. His original bag will become the source.
# An explicit chest replaces the mouse reset location; an item of another type does not start the queue.

SUB MoveGoldToChest()
    VAR goldType = '0x0EED'
    UO.AddObject('chest', '0x40005678')
    UO.MassMove(350, 50, goldType, 'chest', -1, -1, 0)
    UO.Print('Now drag one gold stack from the source bag')
END SUB
```

**Parameter and execution notes:**

- goldType - TYPE gold, not ID a separate stack. AddObject saves serial chest to chest; replace 0x40005678 with your ID.
- delay=350 ms, quantity=50 individual items, type=0x0EED, destination=chest. The limit includes the first stack and no more than 49; the whole thing.
- x=-1 and y=-1 set automatic placement in the chest, z=0. These are all seven parameters.
- The queue will begin after manually dragging the gold. His original bag will become the source. An explicit chest replaces the mouse reset location; an item of another type does not start the queue.

### Select a sample with the mouse, but set the ground in advance

```vb
# Select a sample with the mouse, but set the ground in advance
#
# Enables a one-time mass transfer of items of the selected type. After Activate MassMove
# drag one suitable item with the mouse: the initial container is determined from it. The rest
# items of this type from the same source follow automatically. Third parameter -
# TYPE/Graphic, not ID item. All forms include waiting for the first manual transfer; explicit
# the destination determines where he will go.
#
# Unit: no value. Activate MassMove means enabling manual transfer waiting. Final
# The line reports the number of individual items for which requests were sent, including the first one. Stack
# counts as one item; the result does not confirm the acceptance of each request by the server.

# delay=350 ms, quantity=0 - all suitable items. type=0 takes the type from the future manual
# transfer.
# destination=0 means earth, so the complete triple x,y,z is indicated. GetX/GetY/GetZ here
# return the character's current position.
# After calling, pick up and drop the sample with the mouse. The team will send him and the rest suitable
# items to the specified coordinates, even if the mouse was over the container. Server checks
# availability of land.

SUB MoveToGround()
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    UO.MassMove(350, 0, 0, 0, x, y, z)
END SUB
```

**Parameter and execution notes:**

- delay=350 ms, quantity=0 - all suitable items. type=0 takes the type from the future manual transfer.
- destination=0 means earth, so the complete triple x,y,z is indicated. GetX/GetY/GetZ here returns the character's current position.
- After calling, pick up and drop the sample with the mouse. The command will send it and other matching items to the specified coordinates, even if the mouse was over the container. The server checks the availability of land.

### Carry up to ten items of a known type into a backpack

```vb
# Carry up to ten items of a known type into a backpack
#
# Enables a one-time mass transfer of items of the selected type. After Activate MassMove
# drag one suitable item with the mouse: the initial container is determined from it. The rest
# items of this type from the same source follow automatically. Third parameter -
# TYPE/Graphic, not ID item. All forms include waiting for the first manual transfer; explicit
# the destination determines where he will go.
#
# Unit: no value. Activate MassMove means enabling manual transfer waiting. Final
# The line reports the number of individual items for which requests were sent, including the first one. Stack
# counts as one item; the result does not confirm the acceptance of each request by the server.

# delay=500 - half a second; quantity=10 - ten individual items/stacks for the entire operation.
# type=0x0F7A - graphic type of the item. Please indicate your type; serial number of the species 0x40001234 here
# unacceptable.
# destination=backpack — character’s backpack. The coordinates are not transmitted, so inside it
# x=-1, y=-1, z=0 are used.
# The source is selected by first manually transferring a suitable item. If the source is already a backpack,
# choose a different source bag for a useful carry.

SUB MoveTenToBackpack()
    UO.MassMove(500, 10, '0x0F7A', 'backpack')
    UO.Print('Drag one matching item from the source chest')
END SUB
```

**Parameter and execution notes:**

- delay=500 - half a second; quantity=10 - ten individual items/stacks for the entire operation.
- type=0x0F7A - graphic type of the item. Please indicate your type; Serial number of the form 0x40001234 is not allowed here.
- destination=backpack — character’s backpack. The coordinates are not transmitted, so x=-1, y=-1, z=0 are used inside it.
- The source is selected by first manually transferring a suitable item. If the source is already a backpack, choose a different source bag for useful carry.

### Stop remaining transfer

```text
UO.MassMove()
```

**Parameter and execution notes:**

- No arguments: this form is specifically designed to turn off the mode and cancel the queue.
- Assign a string to a separate key via Basic Command. To stop other procedures at the same time, use UO.TerminateAll().
- Requests already sent to the server are not recalled. Stopped mode does not automatically restart after the next manual drag.

### Select a place inside the chest based on an item already lying there

```vb
# Select a place inside the chest based on an item already lying there
#
# Enables a one-time mass transfer of items of the selected type. After Activate MassMove
# drag one suitable item with the mouse: the initial container is determined from it. The rest
# items of this type from the same source follow automatically. Third parameter -
# TYPE/Graphic, not ID item. All forms include waiting for the first manual transfer; explicit
# the destination determines where he will go.
#
# Unit: no value. Activate MassMove means enabling manual transfer waiting. Final
# The line reports the number of individual items for which requests were sent, including the first one. Stack
# counts as one item; the result does not confirm the acceptance of each request by the server.

# First, manually place the item in the desired location in the chest. The first AddObject chooses the chest itself
# and saves it ID to chest. The second one selects the item inside it and stores ID in
# position_sample.
# GetX/GetY for an item inside a container returns its coordinates inside that container.
# They do not depend on where the chest window is located on the screen.
# delay=350 ms, quantity=50 integer items, type=0 is determined by future manual transfer from
# source, destination=chest.
# x and y set the selected location inside the chest, the latter z=0. Item position_sample serves
# read-only coordinates; the source and transported type are determined by subsequent manual
# transfer.
# For a backpack, replace chest with backpack or self. For ground use ground and coordinates
# cards, for example UO.GetX(), UO.GetY(), UO.GetZ() without arguments for the current position of the character.

SUB CopyContainerPosition()
    UO.Print('Select the destination chest')
    UO.AddObject('chest')
    UO.Print('Select an item already at the desired position inside that chest')
    UO.AddObject('position_sample')
    VAR x = UO.GetX('position_sample')
    VAR y = UO.GetY('position_sample')
    UO.MassMove(350, 50, 0, 'chest', x, y, 0)
    UO.Print('Drag one source item to start the transfer')
END SUB
```

**Parameter and execution notes:**

- First, manually place the item in the desired location in the chest. The first AddObject selects the chest itself and stores it ID in chest. The second one selects the item inside it and stores ID into position_sample.
- GetX/GetY for an item inside a container returns its coordinates inside that container. They do not depend on where the chest window is located on the screen.
- delay=350 ms, quantity=50 integer items, type=0 is determined by future manual transfer from the source, destination=chest.
- x and y set the selected location inside the chest, the latter z=0. The item position_sample is used only for reading coordinates; the source and type being migrated are determined by subsequent manual migration.
- For a backpack, replace chest with backpack or self. For land use ground and map coordinates like UO.GetX(), UO.GetY(), UO.GetZ() with no arguments for the character's current position.

### From chest to ground: select location with mouse

```vb
# From chest to ground: select location with mouse
#
# Enables a one-time mass transfer of items of the selected type. After Activate MassMove
# drag one suitable item with the mouse: the initial container is determined from it. The rest
# items of this type from the same source follow automatically. Third parameter -
# TYPE/Graphic, not ID item. All forms include waiting for the first manual transfer; explicit
# the destination determines where he will go.
#
# Unit: no value. Activate MassMove means enabling manual transfer waiting. Final
# The line reports the number of individual items for which requests were sent, including the first one. Stack
# counts as one item; the result does not confirm the acceptance of each request by the server.

# delay=350 - at least 350 ms between subsequent requests. quantity=50 - up to 50 individual
# items/whole stacks, including sample; these are not 50 units from one stack.
# After Activate MassMove, take the item in the open chest and place it on the ground with the mouse. His type
# and the original chest are determined by the sample; world X/Y/Z destinations are remembered locally
# this reset.
# The remaining loaded items of the same type from this chest are sent to the same point
# land. The contents of nested bags and other types are not affected. For all suitable items
# Instead of 50, enter 0.
# MassMove has no return value. The procedure ends after turning on the mode, turn
# continues to work in the client. The final message counts the requests sent, not
# server confirmation. To cancel the remaining queue, call UO.MassMove().

SUB ChestToGroundByMouse()
    ' Arm the mode before picking up the first item.
    UO.MassMove(350, 50)
    ' Drag one stack from the chest onto a nearby world tile.
    UO.Print('Drag one item from the chest onto the ground')
END SUB
```

**Parameter and execution notes:**

- delay=350 - at least 350 ms between subsequent requests. quantity=50 - up to 50 individual items/entire stacks, including a sample; these are not 50 units from one stack.
- After Activate MassMove, take the item in the open chest and place it on the ground with the mouse. Its type and original chest are determined by the pattern; world X/Y/Z destinations are remembered at the location of this reset.
- The remaining loaded items of the same type from this chest are sent to the same point on the ground. The contents of nested bags and other types are not affected. For all applicable items, replace 50 with 0.
- MassMove has no return value. The procedure ends after the mode is enabled, the queue continues to work in the client. The final message counts requests sent, not server confirmations. To cancel the remaining queue, call UO.MassMove().

---

[ru](API-UO-MassMove) · [en](API-UO-MassMove-en) · [uk](API-UO-MassMove-uk) · [de](API-UO-MassMove-de) · [fr](API-UO-MassMove-fr) · [it](API-UO-MassMove-it) · [es](API-UO-MassMove-es) · [zh-tw](API-UO-MassMove-zh-tw) · [ja](API-UO-MassMove-ja) · [ko](API-UO-MassMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
