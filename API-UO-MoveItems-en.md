# UO.MoveItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Transfers all suitable items directly from one container to another or to the ground. Items are selected by graphic and hue; each stack is transferred entirely. This is carrying things, not the character walking and not the interactive inclusion of MassMove.

## Exact syntax

```text
UO.MoveItems(Container:Any, ItemsType:Any, ItemsColor:Any, MoveIntoID:Any, X:Any, Y:Any, Z:Any, DelayMS:Any) -> Any
```

## Parameters

- `Container` — Serial of the original container, such as backpack, "backpack", name AddObject, or hex-ID. The content must already be downloaded. 0 is not a valid source; ground does not select things around the character. For a backpack, specify backpack, not self.
- `ItemsType` — Graphic of an item, for example 0x0EED - gold. Not ID things and not the body of mobile. Negative number or 0xFFFF - all types. Array/type mask is not accepted.
- `ItemsColor` — Hue things. -1 (or another negative number) and 0xFFFF - any; 0 - only hue 0. Not serial and not notoriety.
- `MoveIntoID` — Serial of the destination container or object alias. For your backpack - backpack. For land - the number 0 (also ground/"ground"/UO.Ground()). The source and destination must be different. -1 is not short for backpack in this command. Self - serial mobile, and not automatically replacing his backpack.
- `X` — If the container is non-zero, the position is INSIDE its gump; -1,-1 leave the placement to the server. On the ground, the world coordinates are 0..65535, both are required and non-negative. Not the screen pixels of the game world and not the end point of the route.
- `Y` — If the container is non-zero, the position is INSIDE its gump; -1,-1 leave the placement to the server. On the ground, the world coordinates are 0..65535, both are required and non-negative. Not the screen pixels of the game world and not the end point of the route.
- `Z` — The height of the world when laid out on the ground; use the actual altitude of the site (protocol range -128..127). In the container example, 0 is indicated. This is not an equipment layer index.
- `DelayMS` — Delay between accepted requests in milliseconds. In reality, max(GrabDelay, max(0, DelayMS)); there is also a wait after the last transfer sent. 350 does not mean 350 items and does not guarantee confirmation within 350 ms.

## Returns

The Any registration actually returns Integer 1/TRUE if at least one transfer request is accepted, otherwise 0/FALSE. This is not a number of items or a guarantee that ALL matches will be carried over. Check the content after the server responds. An emergency cancellation interrupts the procedure and is not required to return FALSE.

## Behavior

- All eight arguments are required. A list of direct children of the original container is created once; There is no recursive traversal. Once a bag is included in the list, it is moved as one item along with its contents, rather than being unpacked.
- Takes the entire current stack of each match. The limit on the number of items or units is not set by this command; for such scenarios see [UO.MassMove](API-UO-MassMove-en). Ignore is not used as an additional filter for this sample.
- Before each action, it re-checks that the item is still in its original container. Prohibition of nesting a container in itself/descendant and unavailability of the item may result in a skip. A queue is not a transaction: actions already submitted are not rolled back.
- If source=0, identical source/destination or ground with negative X/Y returns 0 and reports an error. The server determines the resolution, range, capacity and final result. Do not perform other operations with lifted items at the same time.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. ExecuteClientApiCompatibility

In the branch, MoveItems converts eight arguments and calls bridge.MoveItems.

The script itself does not build a route and does not walk.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. MoveContainerItems

Selects direct content by type/hue; for each available item, requests a transfer and tolerates a delay.

Counts selected and sent items; outward MoveItems returns only Sent > 0 as 1/0.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MoveContainerItems`.

#### 3. TryMoveItemRequest

Checks the item/assignment, picks up the entire stack and sends DropItem.

The coordinates depend on whether the container is serial or ground=0.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `TryMoveItemRequest`.

The examples specify existing containers and explicit coordinates; final content is confirmed by server updates.


## Examples

### Collect gold from the selected chest into your backpack

```vb
SUB Main()
    # Open the original chest in advance and select it target.
    VAR source = ASC(UO.GetSerial("lasttarget"), 0)
    IF source = 0 OrElse source = backpack OrElse NOT UO.Exists(source) THEN
        RETURN
    END IF
    # source, gold type, any hue, backpack, auto X/Y, Z, delay ms.
    VAR sent = UO.MoveItems(source, 0x0EED, -1, backpack, -1, -1, 0, 350)
    IF sent = FALSE THEN
        UO.Print("No gold transfer request was accepted")
    END IF
END SUB
```

**Parameter and execution notes:**

- 0x0EED - type gold; -1 to ItemsColor - any hue. -1,-1 after backpack is an automatic position in the gump, not the ground. 350 ms - the minimum desired delay, taking into account GrabDelay. All straight stacks of gold are taken whole.

### Place the bandages in the specified location of the chest gumpa

```vb
SUB Main()
    # Open the destination chest and select it target before starting.
    VAR destination = ASC(UO.GetSerial("lasttarget"), 0)
    IF destination = 0 OrElse destination = backpack OrElse NOT UO.Exists(destination) THEN
        RETURN
    END IF
    # 30,40 - coordinates INSIDE the destination window.
    VAR sent = UO.MoveItems(backpack, 0x0E21, -1, destination, 30, 40, 0, 350)
    IF sent <> 0 THEN
        UO.Print("Transfer requested; verify the destination contents")
    END IF
END SUB
```

**Parameter and execution notes:**

- 0x0E21 - bandages, not the human body. backpack - source, destination - serial chest. All matches are sent to one point 30,40; the server can merge the stacks or adjust the position.

### Place all straight stacks of the selected type side by side on the ground

```vb
FUNCTION DropTypeBesideMe(itemType)
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN FALSE
    END IF
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    # 0 - earth. X/Y/Z are the coordinates of the world, not the gump.
    RETURN UO.MoveItems(backpack, itemType, -1, 0, x, y, z, 350)
END FUNCTION

SUB Main()
    # Example lays out gold. Before starting, check the free cell X+1/Y.
    IF NOT DropTypeBesideMe(0x0EED) THEN
        UO.Print("No ground drop request was accepted")
    END IF
END SUB
```

**Parameter and execution notes:**

- itemType specifies the type, not the quantity; all of its straight stacks are carried in a backpack. X+1/Y/Z is an example of an adjacent point at the same height: for a slope/wall, select the correct coordinate. 0 assignment is required for world mode. TRUE only speaks about the accepted request, not about the released backpack.

---

[ru](API-UO-MoveItems) · [en](API-UO-MoveItems-en) · [uk](API-UO-MoveItems-uk) · [de](API-UO-MoveItems-de) · [fr](API-UO-MoveItems-fr) · [it](API-UO-MoveItems-it) · [es](API-UO-MoveItems-es) · [zh-tw](API-UO-MoveItems-zh-tw) · [ja](API-UO-MoveItems-ja) · [ko](API-UO-MoveItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
