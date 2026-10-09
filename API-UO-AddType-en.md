# UO.AddType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Stores a friendly name for the graphic type of an object or body mobile. For example, after UO.AddType("bandage", 0x0E21), you can search for or use bandages through the name "bandage" without repeating the numeric type on each line. This is a name → Graphic mapping setting, not creating an item or remembering one specific ID.

## Exact syntax

```text
UO.AddType(name:Any) -> Unit
UO.AddType(name:Any, type:Any) -> Unit
```

## Parameters

- `name` — The required string in quotes is your type name. Edge spaces are removed, case is not important: "Bandage" and "bandage" are one entry. Empty string, numeric name, word any, character | and control characters are prohibited. This is a parameter value, not a new variable or UO command: subsequent calls also require quotes.
- `type` — Optional Integer 0..65535: Graphic/type, for example 0x0E21 or 3617. A string with a decimal/hexadecimal number or the name of an already saved type is acceptable; the latter copies its current number, does not create a connection between names. ID of the form 0x40001001, negative number, fraction and unknown name are not accepted. If there is no argument, a selection cursor appears: click on the loaded item, including inside the container, or mobile. Graphic of the selected object is saved; ground surface and static tile are not suitable.

## Returns

Unit - There is no return value. Write on a separate line, without VAR result = and without comparison with True/1. The command does not return the selected type, serial, or a success flag. When canceling with the mouse, the old entry is retained; if there was no name before, it remains undefined. The next line of script runs after a normal cancel, so don't automatically trigger the action assuming the user has definitely selected a new item.

## Behavior

- The form AddType(name, type) stores the number immediately, without a cursor and without a network action. A repeat with the same name replaces its type. An erroneous value does not destroy the previous entry. The form AddType(name) is waiting to be selected; Esc, replacing the cursor with another action, or an inappropriate target leaves the entry unchanged. Forcibly stopping the script interrupts the wait and frees only the cursor that belongs to it.
- Type names are kept separate from AddObject: the same word can represent type in FindType and serial in UseObject. AddType("supply", 0x0E21) does not by itself make UseObject("supply") valid. For a specific item, use AddObject/GetSerial; for a family of items - AddType and parameter type.
- Names are resolved in the parameters type for FindType (all forms), FindTypeEx, FindTypesArrayEx, FindList, FindNotoriety, GetWorldItems, UseType, UseFromGround, Count, CountGround, CountEx, EquipT, WaitTargetType, WaitTargetGround and WaitTargetObjectType. In masks of types GetMobiles/FindAnyType/WaitTarget you can combine names via | or array; the notoriety rules remain separate. The words human/near and other FindMobile filters are not overridden.
- Graphic options MassMove, MassPriceMove, AllPrice, MoveItems, AddIgnoreList/DeleteIgnoreList, SetBadObject, WaitTargetTile, full Target, GetStaticArt and Morph are also supported. This is not a replacement for any numeric arguments: quantity, price, color, layer, coordinates, distance, serial and Basic GetType do not read this table. Wildcard -1 and 0xFFFF in search commands retain their own meaning; AddType does not change the search conditions.
- Only Graphic is saved, no color, quantity, container, item name, layer or properties. Two items of the same type of different colors require a separate color in the search. The entry does not confirm that the item currently exists, is available, or that the server will allow the action.
- In the client, the table refers to the current state Basic of this profile and is included in the normal saving of the profile. A new clean profile does not receive other people's names. The names are available to scripts that use this state; The dictionary is protected during simultaneous reading and writing. Correct old entries AddType with a number are transferred automatically; the old name-only entry did not contain the selected type and cannot be restored.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. ExecuteLegacyManualAlias

Processes exactly one or two positions of AddType and transfers them to AddType.

The command returns Unit; no longer adds unused rows to a common list.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. AddType

Checks the string name. In the second form, it allows a number/ready name; the first one asks for IApiTypeSelectionBridge.SelectType.

Saves the entry only after a correct value or selection. Cancellation does not erase the previous Graphic.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `AddType`.

#### 3. SelectType

Uses SelectObject with the cursor belonging to the request. Reads Graphic of the selected live object Entity on the game stream.

Returns nullable Integer: Graphic or no choice. This is an internal result, not a UO.AddType result.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SelectType`.

#### 4. ResolveType

In specific parameters, type first looks for the string name in state.Types, otherwise uses a numeric conversion.

Returns Graphic. Does not change the general conversion of numbers, serial and Basic functions.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ResolveType`.

#### 5. ParseTypeMask

Allows names inside strings with | and arrays, then applies the existing mask parsing.

Does not mix the type table with notoriety; the unknown mask does not turn into a search for all objects.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseTypeMask`.

Names are resolved in the graphics options, then the normal rules of the corresponding command apply. Creating a name does not perform a game action.


## Examples

### Pick up one stack of gold found

```vb
SUB Main()
    # The name refers to the type of all such stacks, not just one ID.
    UO.AddType("gold_stack", 0x0EED)
    VAR item = UO.FindType("gold_stack", -1, "ground", 2)
    IF item = "" THEN
        UO.Print("No loaded gold stack within 2 tiles")
        RETURN
    END IF
    # 0 means the entire stack; the search result is a specific serial.
    VAR moved = UO.MoveItem(item, 0, "backpack")
    IF moved = 0 THEN
        UO.Print("Move request failed")
    END IF
END SUB
```

**Parameter and execution notes:**

- gold_stack - name; 0x0EED - Graphic gold. FindType: -1 - any color, ground - earth, 2 - search radius. The string serial or an empty string is returned.
- MoveItem receives the found serial, 0 for the entire stack, and backpack as the destination. This is one stack, not all the stacks in the radius. The availability of the transfer and the actual result depend on the server; the type definition itself does not carry anything.

### Use the bandage only if you are low on health

```vb
SUB Main()
    UO.AddType("bandage", "0x0E21")
    IF UO.Life() >= UO.MaxHP() THEN
        RETURN
    END IF
    VAR bandage = UO.FindType("bandage", -1, "backpack", -1, TRUE)
    IF bandage = "" THEN
        UO.Print("No loaded bandages in backpack")
        RETURN
    END IF
    # First it's self's turn, then using the found item.
    UO.WaitTargetObject("self")
    UO.UseObject(bandage)
END SUB
```

**Parameter and execution notes:**

- The string number 0x0E21 is stored as Integer Graphic. Life/MaxHP compares HP character. FindType searches for any color recursively in the backpack; -1 to distance uses standard search behavior.
- self is the purpose of application, bandage after FindType is a variable with serial. The target's queue is prepared before using the item. The script sends the usage and does not assert that the treatment has already completed; The timer/treatment rules depend on the server.

### Assign your tool to the mouse, apply it as a separate procedure

```vb
SUB Main()
    # The only setting here is to click on the tool in the container.
    # Esc retains the same assignment; there is no automatic action.
    UO.AddType("my_tool")
END SUB

SUB UseSavedTool()
    # Run separately after successfully setting up my_tool.
    VAR used = UO.UseType("my_tool", -1, "backpack")
    IF used = 0 THEN
        UO.Print("No matching loaded tool in backpack")
    END IF
END SUB
```

**Parameter and execution notes:**

- Main only lists name, so the cursor opens. The tool type is saved, not its ID and not its color. UseSavedTool is a normal standalone procedure BASIC, not a built-in command.
- UseType searches for an instance of a saved type of any color in the backpack and uses it; returns Integer serial or 0 if missing. If the name was never defined, it is an argument error, not the result of 0. After unassignment, Main does not call UseSavedTool.

---

[ru](API-UO-AddType) · [en](API-UO-AddType-en) · [uk](API-UO-AddType-uk) · [de](API-UO-AddType-de) · [fr](API-UO-AddType-fr) · [it](API-UO-AddType-it) · [es](API-UO-AddType-es) · [zh-tw](API-UO-AddType-zh-tw) · [ja](API-UO-AddType-ja) · [ko](API-UO-AddType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
