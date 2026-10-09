# UO.Grab

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Transfers an item to the specified/receiving container, or opens the item selection.

## Exact syntax

```text
UO.Grab() -> Integer
UO.Grab(Count:Any, ObjID:Any) -> Any
UO.Grab(amount:Any, item:Any, container:Any) -> Integer
UO.Grab(amount:Any, item:Any, container:Any, timeout:Any) -> Integer
UO.Grab(amount:Integer, id:Integer) -> Integer
UO.Grab(amount:Integer, id:String) -> Integer
UO.Grab(amount:String, id:String) -> Integer
UO.Grab(id:Any) -> Integer
```

## Parameters

- `id` — Serial/item alias. Without arguments, interactive selection begins; with one argument exactly 1 unit of this item is taken.
- `item` — Serial/item alias. Without arguments, interactive selection begins; with one argument exactly 1 unit of this item is taken.
- `ObjID` — Serial/item alias. Without arguments, interactive selection begins; with one argument exactly 1 unit of this item is taken.
- `amount` — In the forms 2..4, the quantity is the first argument, then item. 0 means the entire stack according to the rules of MoveItem; do not change the order with the form Grab(item).
- `Count` — In the forms 2..4, the quantity is the first argument, then item. 0 means the entire stack according to the rules of MoveItem; do not change the order with the form Grab(item).
- `container` — Forms 3/4 only: explicit assignment. Without it - state.ReceivingContainer, if >0, otherwise backpack. The lines self/my/backpack in the destination mean a backpack; ground - ground.
- `timeout` — Only the form 4, milliseconds. Sent to CompactMoveItem awaiting confirmation; coordinates ground are taken from self, container - 0xFFFF/0xFFFF/0.

## Returns

Integer Boolean: 1 - the interactive choice is accepted, or the transfer is accepted/confirmed according to the selected form; 0 - failure/no suitable item. A no-argument result does not mean that the item has already been transferred.

## Behavior

- CompactGrab retains the historical form Grab(item)=1 unit. Forms without timeout use CompactMoveItem without forcing a confirmation wait; the form with timeout specifies wait=true.
- Serial 0 immediately gives 0. Unresolved/inappropriate objects are checked further by MoveItem. Server rules, stack amount and the current container affect the result. Three/four arguments are not drop coordinates.
- amount<=0 requests the whole stack. In the timeout form, negative timeout becomes 0 and at least one local observation runs; polling waits 10 ms. Partial-stack confirmation checks source quantity reduction; whole-stack confirmation checks its destination and, on ground, X/Y/Z. These are world-state observations, not a matched fresh protocol acknowledgement; an already matching state can succeed immediately. Timeout returns 0 after the request may already have been sent.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. CompactGrab

Transfers an item to the specified/receiving container, or opens the item selection.

CompactGrab retains the historical form Grab(item)=1 unit. Forms without timeout use CompactMoveItem without forcing a confirmation wait; the form with timeout specifies wait=true.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `CompactGrab`.

#### 2. CompactMoveItem

CompactGrab retains the historical form Grab(item)=1 unit. Forms without timeout use CompactMoveItem without forcing a confirmation wait; the form with timeout specifies wait=true.

Serial 0 immediately gives 0. Unresolved/inappropriate objects are checked further by MoveItem. Server rules, stack amount and the current container affect the result. Three/four arguments are not drop coordinates.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `CompactMoveItem`.

#### 3. RequestInteractiveGrabTarget

Serial 0 immediately gives 0. Unresolved/inappropriate objects are checked further by MoveItem. Server rules, stack amount and the current container affect the result. Three/four arguments are not drop coordinates.

Integer Boolean: 1 - the interactive choice is accepted, or the transfer is accepted/confirmed according to the selected form; 0 - failure/no suitable item. A no-argument result does not mean that the item has already been transferred.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `RequestInteractiveGrabTarget`.

#### 4. WaitForMoveConfirmation

amount<=0 requests the whole stack. In the timeout form, negative timeout becomes 0 and at least one local observation runs; polling waits 10 ms. Partial-stack confirmation checks source quantity reduction; whole-stack confirmation checks its destination and, on ground, X/Y/Z. These are world-state observations, not a matched fresh protocol acknowledgement; an already matching state can succeed immediately. Timeout returns 0 after the request may already have been sent.

amount<=0 requests the whole stack. In the timeout form, negative timeout becomes 0 and at least one local observation runs; polling waits 10 ms. Partial-stack confirmation checks source quantity reduction; whole-stack confirmation checks its destination and, on ground, X/Y/Z. These are world-state observations, not a matched fresh protocol acknowledgement; an already matching state can succeed immediately. Timeout returns 0 after the request may already have been sent.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitForMoveConfirmation`.

Serial 0 immediately gives 0. Unresolved/inappropriate objects are checked further by MoveItem. Server rules, stack amount and the current container affect the result. Three/four arguments are not drop coordinates.


## Examples

### Direct call

```vb
# Direct call
#
# Transfers an item to the specified/receiving container, or opens the item selection.
#
# Integer Boolean: 1 - interactive selection accepted, or transfer accepted/confirmed according to
# selected form; 0 - failure/no suitable item. An inconclusive result does not mean
# that the item has already been transferred.

Sub Main()
    # Transfers an item to the specified/receiving container, or opens the item selection.

    # Transfers an item to the specified/receiving container, or opens the item selection.
    Dim accepted = UO.Grab()
    UO.Print(accepted)
End Sub
```

**Parameter and execution notes:**

- Transfers an item to the specified/receiving container, or opens the item selection.

### Explicit option

```vb
# Explicit option
#
# Transfers an item to the specified/receiving container, or opens the item selection.
#
# Integer Boolean: 1 - interactive selection accepted, or transfer accepted/confirmed according to
# selected form; 0 - failure/no suitable item. An inconclusive result does not mean
# that the item has already been transferred.

Sub Main()
    # CompactGrab retains the historical form Grab(item)=1 unit. Forms without timeout use
    # CompactMoveItem without forced waiting for confirmation; the form with timeout specifies wait=true.

    # CompactGrab retains the historical form Grab(item)=1 unit. Forms without timeout use CompactMoveItem without forcing a confirmation wait; the form with timeout specifies wait=true.
    If UO.Exists("lastobject") Then
        UO.Print(UO.Grab("lastobject"))
    End If
End Sub
```

**Parameter and execution notes:**

- CompactGrab retains the historical form Grab(item)=1 unit. Forms without timeout use CompactMoveItem without forcing a confirmation wait; the form with timeout specifies wait=true.

### Complete helper function

```vb
# Complete helper function
#
# Transfers an item to the specified/receiving container, or opens the item selection.
#
# Integer Boolean: 1 - interactive selection accepted, or transfer accepted/confirmed according to
# selected form; 0 - failure/no suitable item. An inconclusive result does not mean
# that the item has already been transferred.

Sub Main()
    # Serial 0 immediately gives 0. Unresolved/inappropriate objects are checked further by MoveItem.
    # Server rules, stack amount and the current container affect the result. Three/four arguments
    # are not drop coordinates.

    # Serial 0 immediately gives 0. Unresolved/inappropriate objects are checked further by MoveItem. Server rules, stack amount and the current container affect the result. Three/four arguments are not drop coordinates.
    If UO.Exists("lastobject") Then
        UO.Print(UO.Grab(0, "lastobject", "backpack", 2000))
    End If
End Sub
```

**Parameter and execution notes:**

- Serial 0 immediately gives 0. Unresolved/inappropriate objects are checked further by MoveItem. Server rules, stack amount and the current container affect the result. Three/four arguments are not drop coordinates.

---

[ru](API-UO-Grab) · [en](API-UO-Grab-en) · [uk](API-UO-Grab-uk) · [de](API-UO-Grab-de) · [fr](API-UO-Grab-fr) · [it](API-UO-Grab-it) · [es](API-UO-Grab-es) · [zh-tw](API-UO-Grab-zh-tw) · [ja](API-UO-Grab-ja) · [ko](API-UO-Grab-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
