# UO.MassPriceMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Enables mass transfer of items from one TYPE with automatic pricing in its vendor's inventory. The source is determined by the first manual transfer. Each stack is transferred as a whole and is considered one item; after his price request, the client responds and only then continues the queue.

## Exact syntax

```text
UO.MassPriceMove() -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

## Parameters

- `delay` — The first parameter is the delay between transfer requests in milliseconds, an integer from 0 to 2147483647. 350 means 0,35 seconds. With 0, no more than one next transfer is sent per game frame. No delay is added to GrabDelay. A negative value disables the mode and clears the queue; for shutdown, the clear notation UO.MassPriceMove() is preferred.
- `quantity` — The second parameter is the TOTAL limit of individual object items (items), including the first manual transfer. One stack/stack counts as one item, regardless of the quantity inside. 50 means up to 50 entire stacks or 50 single items. The stack is NOT split at this limit. 0 - all suitable items. Negative values ​​are not allowed.
- `type` — The third parameter is the item type code (Graphic/Type), an integer 0..65535, for example 0x0EED or the string "0x0EED" for gold. This is NOT serial/ID and NOT the name AddObject. 0 determines the type by the first manual transfer. With an explicit type, dragging another type does not activate the queue; The mode continues to wait for a suitable item.
- `price` — The fourth required parameter is the whole price 0..2147483647 for each full exposed item/stack. 0 means free, no shutdown. Negative price is rejected.
- `destination` — The fifth optional parameter is serial or the saved name of the container in your vendor's inventory. If absent, it is taken from the manual reset. An ordinary backpack, a chest on the ground and destination=0 are deviated here: it is impossible to set a price on the ground.
- `x` — The sixth parameter is X inside the vendor container: -1 or 65535 for automatic placement, otherwise 0..65535. Indicated only together with Y and Z.
- `y` — The seventh parameter is Y inside the vendor container: -1/65535 for automatic placement, otherwise 0..65535. Indicated only together with X and Z.
- `z` — The eighth parameter is the height -128..127, usually 0 inside the container. Without explicit X/Y/Z, with a given destination, -1,-1,0 are used; When assigning manually, the reset location is taken.

## Returns

Unit: no value. Activate MassPriceMove includes waiting for manual sample. Transfer and price messages indicate requests submitted and not a guarantee of server acceptance.

## Behavior

- Forms with 0, 4, 5 or 8 arguments. Exact order: delay, quantity, type, price, destination, x, y, z. Partial coordinate triples are not supported.
- First, call the command, then pick up and drag the entire appropriate item. Type 0 remembers it TYPE; an explicit type skips manual wraps of other types. The source is always taken from the first suitable item.
- The quantity includes the first manual item. 50 means 50 full stacks from 100, not 50 units from the stack. 0 - all suitable straight objects. Color is not filtered and nested containers are not expanded.
- The AllPrice price request recognition rules apply, including ASCII/Unicode and 10-second wait. Pause delay - minimum interval: a slow server increases it so as not to confuse prices.
- General mode AllPrice does not need to be enabled. The price of this operation takes precedence over AllPrice. Changing the price of AllPrice or manually transferring additional items during the queue is not recommended: an unknown response or server failure interrupts the queue.
- MassPriceMove() turns off the current transfer queue and cancels the pending price response; the general AllPrice, if it was enabled separately, is retained. TerminateAll() turns off both modes. This is the same queue with MassMove: the new activation replaces the old one.
- If the price request is not recognized, the command leaves the dialog for manual entry and stops further transfers. Server failure, death, map change, and unavailable item/container also stop working.
- Repeatedly calling the same command correctly, while the mode is still waiting for the first mouse drag, turns off the waiting: Deactivate MassMove/MassPriceMove appears directly in the game window. The next call turns the mode back on. After the first transfer, use the no-argument form to stop the remaining queue. Requests that have already been sent are not rolled back.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Enables mass transfer of items from one TYPE with automatic pricing in your vendor's inventory. The source is determined by the first manual transfer. Each stack is transferred as a whole and is considered one item; after his price request, the client responds and only then continues the queue.

Registered forms:
```text
UO.MassPriceMove() -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

Forms with 0, 4, 5 or 8 arguments. Exact order: delay, quantity, type, price, destination, x, y, z. Partial coordinate triples are not supported.

Verified fragment C#:
```csharp
case "masspricemove":
                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);
                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),
                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),
                        NumberConversions.ToInt(arguments[3]),
                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,
                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,
                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,
                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);
                    break;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. MassPriceMove

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

First, call the command, then pick up and drag the entire appropriate item. Type 0 remembers it TYPE; an explicit type skips manual wraps of other types. The source is always taken from the first suitable item.

Tested fragment C#:
```csharp
public void MassPriceMove(int delayMs, int quantity, int type, int price, int destination, int x, int y, int z)
            => Invoke(() =>
            {
                _manager.CancelVendorPrices();
                _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z, price);
            });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `MassPriceMove`.

Unit: no value. Activate MassPriceMove includes waiting for manual sample. Transfer and price messages indicate requests submitted and not a guarantee of server acceptance.


## Examples

### Move 50 stacks with price, determining the type with the mouse

```vb
# Move 50 stacks with price, determining the type with the mouse
#
# Enables mass transfer of items of one TYPE with automatic pricing in inventory
# your vendor. The source is determined by the first manual transfer. Each stack is transferred entirely
# and is considered one item; after asking for a price, the client responds and only then continues
# queue.
#
# Unit: no value. Activate MassPriceMove includes waiting for manual sample. Messages about
# transfer and price mean requests sent, and not a guarantee of acceptance by the server.

# delay=350 ms; quantity=50 individual items, including the first manual; type=0 remembers TYPE
# sample; price=125 for each item in its entirety.
# destination and coordinates are missing: drag the sample directly into your vendor's inventory.
# If the original stacks are 100, a maximum of 50 full stacks are transferred. Each receives a price of 125
# after the server request.

SUB StockVendor()
    UO.MassPriceMove(350, 50, 0, 125)
    UO.Print('Drag one complete stack into your vendor bag')
END SUB
```

**Parameter and execution notes:**

- delay=350 ms; quantity=50 individual items, including the first manual; type=0 remembers TYPE sample; price=125 for every item in its entirety.
- destination and coordinates are missing: drag the sample directly into your vendor's inventory.
- If the original stacks are 100, a maximum of 50 full stacks are transferred. Each receives a price of 125 after a server request.

### All items of known type into the selected vendor bag

```vb
# All items of known type into the selected vendor bag
#
# Enables mass transfer of items of one TYPE with automatic pricing in inventory
# your vendor. The source is determined by the first manual transfer. Each stack is transferred entirely
# and is considered one item; after asking for a price, the client responds and only then continues
# queue.
#
# Unit: no value. Activate MassPriceMove includes waiting for manual sample. Messages about
# transfer and price mean requests sent, and not a guarantee of acceptance by the server.

# AddObject prompts you to select a vendor bag and saves it as vendor_bag. This is ID destination;
# type remains the code 0x0F7A.
# delay=500, quantity=0 no limit, type=0x0F7A, price=250, destination=vendor_bag.
# X/Y/Z missing: -1,-1,0. To start the queue manually drag one item
# appropriate type; from it the original bag is determined.

SUB StockKnownType()
    UO.AddObject('vendor_bag')
    UO.MassPriceMove(500, 0, '0x0F7A', 250, 'vendor_bag')
    UO.Print('Now drag one matching item from the source')
END SUB
```

**Parameter and execution notes:**

- AddObject prompts you to select a vendor bag and saves it as vendor_bag. This is ID destination; type remains the code 0x0F7A.
- delay=500, quantity=0 no limit, type=0x0F7A, price=250, destination=vendor_bag.
- X/Y/Z missing: -1,-1,0. To start a queue, manually drag one item of the appropriate type; from it the original bag is determined.

### Specify all eight parameters and place inside the bag

```vb
# Specify all eight parameters and place inside the bag
#
# Enables mass transfer of items of one TYPE with automatic pricing in inventory
# your vendor. The source is determined by the first manual transfer. Each stack is transferred entirely
# and is considered one item; after asking for a price, the client responds and only then continues
# queue.
#
# Unit: no value. Activate MassPriceMove includes waiting for manual sample. Messages about
# transfer and price mean requests sent, and not a guarantee of acceptance by the server.

# delay=350 ms; quantity=10 full items; type=itemType=0x0EED; price=1000 for each full
# stack
# destination=vendorBag - real ID bags from your vendor, replace the example. This is the fifth parameter
# not the fourth.
# x=60, y=70 - space inside this bag, z=0. These are not the character's coordinates on the map.
# Once called, manually drag and drop the appropriate sample from the source. If the server rejects
# placement, further requests will be terminated.

SUB StockAtPosition()
    VAR itemType = '0x0EED'
    VAR vendorBag = '0x40005678'
    UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0)
END SUB
```

**Parameter and execution notes:**

- delay=350 ms; quantity=10 full items; type=itemType=0x0EED; price=1000 for each full stack.
- destination=vendorBag - real ID bags from your vendor, replace the example. This is the fifth parameter, not the fourth.
- x=60, y=70 - space inside this bag, z=0. These are not the character's coordinates on the map.
- Once called, manually drag and drop the appropriate sample from the source. If the server rejects the placement, further requests are stopped.

### Cancel queue and pending price response

```vb
# Cancel queue and pending price response
#
# Enables mass transfer of items of one TYPE with automatic pricing in inventory
# your vendor. The source is determined by the first manual transfer. Each stack is transferred entirely
# and is considered one item; after asking for a price, the client responds and only then continues
# queue.
#
# Unit: no value. Activate MassPriceMove includes waiting for manual sample. Messages about
# transfer and price mean requests sent, and not a guarantee of acceptance by the server.

# With no arguments, the command turns off the shared bulk transfer queue and clears its pending queue.
# price response.
# Prices and transfers already accepted by the server are not rolled back. To stop other procedures and
# separately included AllPrice use UO.TerminateAll().

SUB StopVendorTransfer()
    UO.MassPriceMove()
END SUB
```

**Parameter and execution notes:**

- With no arguments, the command turns off the general bulk transfer queue and clears its pending price response.
- Prices and transfers already accepted by the server are not rolled back. To stop other procedures and separately enabled AllPrice, use UO.TerminateAll().

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-MassPriceMove) · [en](API-UO-MassPriceMove-en) · [uk](API-UO-MassPriceMove-uk) · [de](API-UO-MassPriceMove-de) · [fr](API-UO-MassPriceMove-fr) · [it](API-UO-MassPriceMove-it) · [es](API-UO-MassPriceMove-es) · [zh-tw](API-UO-MassPriceMove-zh-tw) · [ja](API-UO-MassPriceMove-ja) · [ko](API-UO-MassPriceMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
