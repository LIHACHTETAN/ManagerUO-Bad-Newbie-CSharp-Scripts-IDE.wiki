# UO.ClientHide

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Hides by serial a loaded item or other character only in the ClassicUO display, including containers, paperdoll and equipped items.

## Exact syntax

```text
UO.ClientHide(ObjID:Any) -> Any
```

## Parameters

- `ObjID` — Serial of the specific loaded object: Integer or hex/decimal string. This is not graphic/type. For the saved name, use GetSerial(name). The parameter is required; the sight does not appear.

## Returns

Integer 1 after sending the command bridge. The historical result does not confirm the presence of the object: even for an unknown serial or self, bridge outputs a failure, and runtime returns 1. Do not use this value as a test for successful hiding. The compatibility metadata lists Any.

## Behavior

- Exactly one argument is required. For mouse selection use UO.Hide().
- Hide(serial) acts immediately on a known loaded object. Pass serial of a specific stack/item rather than graphic/type. The selected stack is hidden entirely, regardless of Amount.
- The item remains in the container: quantity, owner, contents and server state do not change. FindType/GetContent can still find it. Hiding is not a search filter, carryover, deletion, Hiding skill, or server invisibility.
- The normal container, trade window and loot grid do not draw the hidden item and do not accept clicks/drags on it. The flag persists when the window is rebuilt and reopened while the same loaded object is in use.
- The equipped item disappears from paperdoll, from the small slot and from the character image. It remains equipped: the layer, armor and state on the server do not change. The hidden robe no longer overlaps the underwear. The character image in the manager is updated using the same flag; the list of actual equipment remains available.
- Hide does not hide his own character, land and static. The non-existent serial gives a message. Hiding the bag itself does not close the contents window that is already open, nor does it automatically hide each item that is included.
- There is no separate command Unhide in the current API. Hiding belongs to the loaded object instance: removing it from the client world and loading it again (for example, when reconnecting) resets the flag. Simply closing/opening a chest is not a guaranteed way to return an item.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. ExecuteClientApiCompatibility

Branch clienthide converts ObjID and calls bridge.ClientHide.

After transmitting the request, returns Integer 1 regardless of the failure of bridge; This is not confirmation of a cover-up.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ClientHide

Checks the loaded object and prohibits hiding your own character.

Sets a local flag for a matching object; The item data remains in the client's world.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClientHide`.

#### 3. Contains

Checks the flag when selecting an item with the mouse.

The hidden item does not intercept clicks inside the container.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `Contains`.

#### 4. AddToRenderLists

Reads the flag before drawing the item.

The hidden item is not added to drawing commands.

Исходник проекта: `src/ClassicUO.Client/Game/UI/Controls/ItemGump.cs`; функция `AddToRenderLists`.

The observed action is the same as Hide(serial), but the return value contract is different: Hide returns Unit, ClientHide returns Integer 1 after sending the request.


## Examples

### Hide item by known ID

```vb
# Hide item by known ID
#
# Hides by serial a loaded item or other character only in the ClassicUO display, including
# containers, paperdoll and equipped items.
#
# Integer 1 after sending the command bridge. The historical result does not confirm the
# presence of the object: even for an unknown serial or self, bridge outputs a failure, and
# runtime returns 1. Do not use this value as a test for successful hiding. The compatibility
# metadata lists Any.

SUB Main()
    # ObjID is a specific item, not his type. It disappears from the display, remaining in its
    # container.

    # Replace 0x40001234 with the actual serial of the loaded item.
    VAR item = 0x40001234
    IF UO.Exists(item) THEN
        UO.ClientHide(item)
    END IF
END SUB
```

**Parameter and execution notes:**

- ObjID is a specific item, not his type. It disappears from the display, remaining in its container.

### Hide found stack

```vb
# Hide found stack
#
# Hides by serial a loaded item or other character only in the ClassicUO display, including
# containers, paperdoll and equipped items.
#
# Integer 1 after sending the command bridge. The historical result does not confirm the
# presence of the object: even for an unknown serial or self, bridge outputs a failure, and
# runtime returns 1. Do not use this value as a test for successful hiding. The compatibility
# metadata lists Any.

SUB Main()
    # FindType is looking for graphic 0x0EED of any color in backpack. The returned serial is
    # transferred to ClientHide; the entire stack is hidden entirely.

    # FindType is looking for graphic 0x0EED of any color in backpack. The returned serial is transferred to ClientHide; the entire stack is hidden entirely.
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item <> "" THEN
        UO.ClientHide(item)
        UO.Print("Amount is still: " + CStr(UO.GetQuantity(item)))
    END IF
END SUB
```

**Parameter and execution notes:**

- FindType is looking for graphic 0x0EED of any color in backpack. The returned serial is transferred to ClientHide; the entire stack is hidden entirely.

### Use named object

```vb
# Use named object
#
# Hides by serial a loaded item or other character only in the ClassicUO display, including
# containers, paperdoll and equipped items.
#
# Integer 1 after sending the command bridge. The historical result does not confirm the
# presence of the object: even for an unknown serial or self, bridge outputs a failure, and
# runtime returns 1. Do not use this value as a test for successful hiding. The compatibility
# metadata lists Any.

SUB Main()
    # GetSerial resolves the previously saved name decoration. The item must first be loaded, such
    # as opening its container.

    VAR item = UO.GetSerial("decoration")
    IF UO.Exists(item) AND item <> UO.GetSerial("self") THEN
        # We do not check ClientHide(...) = 1: this is not a confirmation of the action.
        UO.ClientHide(item)
    END IF
END SUB
```

**Parameter and execution notes:**

- GetSerial resolves the previously saved name decoration. The item must first be loaded, such as opening its container.

---

[ru](API-UO-ClientHide) · [en](API-UO-ClientHide-en) · [uk](API-UO-ClientHide-uk) · [de](API-UO-ClientHide-de) · [fr](API-UO-ClientHide-fr) · [it](API-UO-ClientHide-it) · [es](API-UO-ClientHide-es) · [zh-tw](API-UO-ClientHide-zh-tw) · [ja](API-UO-ClientHide-ja) · [ko](API-UO-ClientHide-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
