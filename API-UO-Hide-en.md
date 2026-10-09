# UO.Hide

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Removes a loaded item or other character from the ClassicUO screen. Helps remove interfering objects; works with items inside containers and trade, equipped items on paperdoll and in its small equipment slots.

## Exact syntax

```text
UO.Hide() -> Unit
UO.Hide(serial:Any) -> Unit
```

## Parameters

- `serial` — Numeric serial or its hex/decimal string. This is not type. For a named object, first obtain the numeric string via GetSerial(name). Without an argument, a local target appears.

## Returns

Unit - There is no return value. The result cannot be assigned as serial, graphic/type, quantity or true/false. The information is output to the interface/log rather than returned to the script.

## Behavior

- Hide() opens a local sight and immediately returns control to the script. Click on the item on paperdoll, an item in an open container, or an object in the world. Escape cancels the selection.
- Hide(serial) acts immediately on a known loaded object. Pass serial of a specific stack/item rather than graphic/type. The selected stack is hidden entirely, regardless of Amount.
- The item remains in the container: quantity, owner, contents and server state do not change. FindType/GetContent can still find it. Hiding is not a search filter, carryover, deletion, Hiding skill, or server invisibility.
- The normal container, trade window and loot grid do not draw the hidden item and do not accept clicks/drags on it. The flag persists when the window is rebuilt and reopened while the same loaded object is in use.
- The equipped item disappears from paperdoll, from the small slot and from the character image. It remains equipped: the layer, armor and state on the server do not change. The hidden robe no longer overlaps the underwear. The character image in the manager is updated using the same flag; the list of actual equipment remains available.
- Hide does not hide his own character, land and static. The non-existent serial gives a message. Hiding the bag itself does not close the contents window that is already open, nor does it automatically hide each item that is included.
- There is no separate command Unhide in the current API. Hiding belongs to the loaded object instance: removing it from the client world and loading it again (for example, when reconnecting) resets the flag. Simply closing/opening a chest is not a guaranteed way to return an item.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. Hide

Calls RequestInteractiveHideTarget without argument; with serial calls ClientHide.

Returns Unit. The command does not call the Hiding skill.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Hide`.

#### 2. ClientHide

On the game thread, checks the existence of the object and the prohibition of self.

Sets IsLocallyHiddenByScript; the object remains in World.Items/World.Mobiles.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClientHide`.

#### 3. RequestInteractiveHideTarget

Creates a local crosshair with a selection handler.

After selection, checks the object and sets the same flag; the call itself does not block the script.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RequestInteractiveHideTarget`.

#### 4. Contains

The container window reads the flag of the current object when checking for a mouse hit.

The hidden item is not selected. Individual handlers also reject late double-click and capture.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `Contains`.

#### 5. AddToRenderLists

Checks for local hiding before generating drawing commands.

When hidden, returns false; world clipping AllowedToDraw is not used as a container filter.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `AddToRenderLists`.

#### 6. Contains

The loot grid item checks for the same flag and the existence of the item.

A hidden or deleted object does not accept clicks; AddToRenderLists uses the same check for rendering.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Gumps/GridLootGump.cs`; функция `Contains`.

#### 7. HideLocally

Sets a local flag and requests an update to paperdoll of the owner of the equipped item.

The hidden item is no longer selected by the mouse. Equipment data and the server do not change.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `HideLocally`.

#### 8. AddToRenderLists

The image of the equipped item checks a local flag before drawing and handling the mouse.

The hidden item is not drawn, selected, or dragged; the small slot uses the same check.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/PaperDollInteractable.cs`; функция `AddToRenderLists`.

#### 9. IsCovered

Determines which clothing overlaps the bottom layers.

A locally hidden item is not considered to be occluding. FindItemByLayer still returns the actual equipped equipment.

Исходник проекта: `src/ClassicUO.Client/Game/GameObjects/Views/MobileView.cs`; функция `IsCovered`.

Windows does not maintain a separate stale list of hidden serial. The flag is read from the object each time it is accessed.


## Examples

### Hide an item in an open chest

```vb
# Hide an item in an open chest
#
# Removes a loaded item or other character from the ClassicUO screen. Helps remove clutter
# object; works with items inside containers and trade, equipped items on paperdoll and in
# its small equipment slots.
#
# Unit - There is no return value. The result cannot be assigned as serial, graphic/type,
# quantity or true/false. The information is output to the interface/log rather than returned to the script.

SUB Main()
    # There are no parameters. After clicking, only the selected item disappears; contents of the chest on the server
    # doesn't change.

    # Open the chest, then target one stack that's in the way.
    # The call does not wait for a click: the following lines are executed immediately.
    UO.Hide()
    UO.Print("Select an item to hide locally")
END SUB
```

**Parameter and execution notes:**

- There are no parameters. After clicking, only the selected item disappears; The contents of the chest on the server do not change.

### Hide a found stack in a backpack

```vb
# Hide a found stack in a backpack
#
# Removes a loaded item or other character from the ClassicUO screen. Helps remove clutter
# object; works with items inside containers and trade, equipped items on paperdoll and in
# its small equipment slots.
#
# Unit - There is no return value. The result cannot be assigned as serial, graphic/type,
# quantity or true/false. The information is output to the interface/log rather than returned to the script.

SUB Main()
    # Hide gets ID of the search result, not 0x0EED. If there is no result, the call is not executed.
    # Unit from Hide cannot be compared with true/false.

    # 0x0EED - graphic gold; -1 - any color; backpack - search area.
    # FindType returns serial as a string; an empty string means "not found".
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item = "" THEN
        UO.Print("No loaded matching item")
        RETURN
    END IF
    UO.Hide(item)
    # This is a local display: the amount of gold has not decreased.
    UO.Print("Stack amount: " + CStr(UO.GetQuantity(item)))
END SUB
```

**Parameter and execution notes:**

- Hide gets ID of the search result, not 0x0EED. If there is no result, the call is not executed. Unit from Hide cannot be compared with true/false.

### Hide a specific item from a saved object

```vb
# Hide a specific item from a saved object
#
# Removes a loaded item or other character from the ClassicUO screen. Helps remove clutter
# object; works with items inside containers and trade, equipped items on paperdoll and in
# its small equipment slots.
#
# Unit - There is no return value. The result cannot be assigned as serial, graphic/type,
# quantity or true/false. The information is output to the interface/log rather than returned to the script.

SUB Main()
    # The named object is first resolved via GetSerial. Checking Exists means the presence in
    # memory rather than successful hiding or transferability.

    # Before starting, save the object with the name decoration through AddObject.
    VAR item = UO.GetSerial("decoration")
    IF UO.Exists(item) AND item <> UO.GetSerial("self") THEN
        # GetSerial gives the numeric string hex. Hide accepts it as serial.
        UO.Hide(item)
    ELSE
        UO.Print("Select a loaded object other than self")
    END IF
END SUB
```

**Parameter and execution notes:**

- The named object is first resolved via GetSerial. Checking Exists means presence in memory, not successful hiding or availability for migration.

### Remove the robe from the image, leaving it on

```vb
# Remove the robe from the image, leaving it on
#
# Removes a loaded item or other character from the ClassicUO screen. Helps remove clutter
# object; works with items inside containers and trade, equipped items on paperdoll and in
# its small equipment slots.
#
# Unit - There is no return value. The result cannot be assigned as serial, graphic/type,
# quantity or true/false. The information is output to the interface/log rather than returned to the script.

SUB Main()
    # 22 is the layer number, not serial or type. First ObjAtLayer gets serial, then Hide hides
    # image of this exact thing. Removal and transfer of the item are not performed; reopening
    # paperdoll does not cancel hiding.

    # 22 (0x16) - layer Robe for your character.
    # ObjAtLayer returns serial of the equipped item or 0 if the layer is empty.
    VAR robe = UO.ObjAtLayer(22)
    IF robe = 0 THEN
        UO.Print("No robe equipped")
        RETURN
    END IF
    # Hide receives ID things. The character himself and his equipment do not change on the server.
    UO.Hide(robe)
    # On paperdoll you can now see the underwear. The robe remains in layer 22.
END SUB
```

**Parameter and execution notes:**

- 22 is the layer number, not serial or type. First ObjAtLayer receives serial, then Hide hides the image of this particular thing. Removal and transfer of the item are not performed; reopening paperdoll does not unhide it.

---

[ru](API-UO-Hide) · [en](API-UO-Hide-en) · [uk](API-UO-Hide-uk) · [de](API-UO-Hide-de) · [fr](API-UO-Hide-fr) · [it](API-UO-Hide-it) · [es](API-UO-Hide-es) · [zh-tw](API-UO-Hide-zh-tw) · [ja](API-UO-Hide-ja) · [ko](API-UO-Hide-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
