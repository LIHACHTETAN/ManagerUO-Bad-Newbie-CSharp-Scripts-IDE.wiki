# UO.MoveItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Transfers one specific item/stack along serial: capture and drop into a container or onto the ground.

## Exact syntax

```text
UO.MoveItem(id:Any) -> Integer
UO.MoveItem(id:Any, amount:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any, x:Any, y:Any, z:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any, waitConfirmation:Any) -> Integer
```

## Parameters

- `id` — Serial of a specific item/character: number, hex/decimal string, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus, or saved name AddObject. This is not type. The object must be loaded; Please check Exists before proceeding.
- `item` — Serial of a specific item/character: number, hex/decimal string, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus, or saved name AddObject. This is not type. The object must be loaded; Please check Exists before proceeding.
- `amount` — The number of units inside one stack. 0 or a negative value means the entire stack; the positive is limited by the quantity available. It is NOT the number of stacks that limits MassMove. Default 0.
- `targetContainer` — Serial container or set name AddObject; backpack/self/my choose a backpack, receiving/catchbag - SetCatchBag, and without a backpack. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus are valid when resolved to the correct container. ground or 0 clearly selects land; -1 is the previous backpack selector. An unknown or unspecified name causes an error before the item is captured. Without a destination argument, the backpack is used.
- `container` — Serial container or set name AddObject; backpack/self/my choose a backpack, receiving/catchbag - SetCatchBag, and without a backpack. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus are valid when resolved to the correct container. ground or 0 clearly selects land; -1 is the previous backpack selector. An unknown or unspecified name causes an error before the item is captured. Without a destination argument, the backpack is used.
- `x` — With a container - X in gump, by default 65535 (automatically). On the ground - world X, default character X.
- `y` — Y in a gump or world Y; default 65535 for container or Y character for land.
- `z` — Height, by default 0 in a container or Z of a character on the ground.
- `timeout` — Seventh argument: maximum wait in ms, default 1000; a negative value is equal to 0. Used only with the eighth waitConfirmation=true.
- `waitConfirmation` — The eighth argument: true/1 includes the expectation of an observed change in the world; false/0 (default) returns the result of sending a request.

## Returns

Integer 1 - the client accepted the capture and reset request; 0 - The request could not be completed. When waitConfirmation=true the unit additionally requires an observable change in container/coordinates or a decrease in the original stack. This is not the serial of the new stack and not the number of transferred items. The server may refuse to operate.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- All argument lengths from 1 to 8 are supported. When x is specified, you can omit y/z: for them the described default values ​​apply.
- The known destination name is resolved before capture. For land use ground/0 explicitly; a typo in the name should not throw the item onto the floor.
- The item can be in a chest, bag or backpack: ground sets the destination on the ground regardless of the original container. The first argument specifies serial of the item itself, not the chest or type. The team performs the tackle itself; There is no need to first grab the item with the mouse.
- When DropCheckCoord is enabled, dumping to the ground beyond two cells is rejected. The server additionally checks the availability of space. X/Y - map cells, not gump pixels; Z — height of the selected surface, including negative. For a container, X/Y still means a place inside its gump.
- Waiting for confirmation uses the state of the client's world: for a partial stack - a decrease in quantity, for a whole - a container, for the ground another X/Y/Z. Inside the container, the exact location of the gump is not confirmed by this expectation; stack disappearance/merging can complicate verification.
- This is not a confirmation of individual transaction ID. If the item was already in the same container, matching the container does not prove a new move within the gump.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. MoveItem

Transfers one specific item/stack along serial: capture and drop into a container or onto the ground.

Registered forms:
```text
UO.MoveItem(id:Any) -> Integer
UO.MoveItem(id:Any, amount:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any, x:Any, y:Any, z:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any, waitConfirmation:Any) -> Integer
```

All argument lengths from 1 to 8 are supported. When x is specified, you can omit y/z: for them the described default values ​​apply.

Tested fragment C#:
```csharp
public int MoveItem(InjectionValue id)
            => CompactMoveItem(new[] { id });
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `MoveItem`.

#### 2. MoveItem

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The known destination name is resolved before capture. For land use ground/0 explicitly; a typo in the name should not throw the item onto the floor.

Tested fragment C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount)
            => CompactMoveItem(new[] { id, amount });
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `MoveItem`.

#### 3. MoveItem

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The item can be in a chest, bag or backpack: ground sets the destination on the ground regardless of the original container. The first argument specifies serial of the item itself, not the chest or type. The team performs the tackle itself; There is no need to first grab the item with the mouse.

Tested fragment C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)
            => CompactMoveItem(new[] { id, amount, targetContainer });
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `MoveItem`.

#### 4. MoveItem

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

When DropCheckCoord is turned on, dumping to the ground beyond two cells is rejected. The server additionally checks the availability of space. X/Y - map cells, not gump pixels; Z — height of the selected surface, including negative. For a container, X/Y still means a place inside its gump.

Tested fragment C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)
            => CompactMoveItem(new[] { id, amount, targetContainer, x, y, z });
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `MoveItem`.

#### 5. Register

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Waiting for confirmation uses the state of the client's world: for a partial stack - a decrease in quantity, for a whole - a container, for the ground another X/Y/Z. Inside the container, the exact location of the gump is not confirmed by this expectation; stack disappearance/merging can complicate verification.

Tested fragment C#:
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Register`.

#### 6. Register

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

This is not a confirmation of individual transaction ID. If the item was already in the same container, matching the container does not prove a new move within the gump.

Tested fragment C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Register`.

#### 7. Register

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

This is not a confirmation of individual transaction ID. If the item was already in the same container, matching the container does not prove a new move within the gump.

Tested fragment C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
            // MoveItem(item,amount,container,x[,y[,z[,timeout[,waitConfirmation]]]])
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Register`.

#### 8. Register

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

This is not a confirmation of individual transaction ID. If the item was already in the same container, matching the container does not prove a new move within the gump.

Tested fragment C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
            // MoveItem(item,amount,container,x[,y[,z[,timeout[,waitConfirmation]]]])
            foreach (int arity in new[] { 4, 5, 7, 8 })
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Register`.

#### 9. Register

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

This is not a confirmation of individual transaction ID. If the item was already in the same container, matching the container does not prove a new move within the gump.

Tested fragment C#:
```csharp
                string[] names = { "item", "amount", "container", "x", "y", "z", "timeout", "waitConfirmation" };
                metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", capturedArity,
                    values => new InjectionValue(CompactMoveItem(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactMoveItem", names, capturedArity,
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Register`.

Integer 1 - the client accepted the capture and reset request; 0 - The request could not be completed. When waitConfirmation=true the unit additionally requires an observable change in container/coordinates or a decrease in the original stack. This is not the serial of the new stack and not the number of transferred items. The server may refuse to operate.


## Examples

### The whole item in the backpack

```vb
# The whole item in the backpack
#
# Transfers one specific item/stack along serial: capture and drop into a container or onto the ground.
#
# Integer 1 - the client accepted the capture and reset request; 0 - The request could not be completed. When
# waitConfirmation=true unit additionally requires an observable change
# container/coordinates or reducing the original stack. This is not serial of the new stack and not a number
# transferred items. The server may refuse to operate.

SUB Main()
    # loot - name AddObject; amount is absent and equal to 0, purpose - backpack.
    # One item/stack is transferred, not all items of a given type.

    VAR ok = UO.MoveItem('loot')
    UO.Print('Move request: ' + STR(ok))
END SUB
```

**Parameter and execution notes:**

- loot - name AddObject; amount is absent and equal to 0, purpose - backpack.
- One item/stack is transferred, not all items of a given type.

### Part of the stack to a specific chest location

```vb
# Part of the stack to a specific chest location
#
# Transfers one specific item/stack along serial: capture and drop into a container or onto the ground.
#
# Integer 1 - the client accepted the capture and reset request; 0 - The request could not be completed. When
# waitConfirmation=true unit additionally requires an observable change
# container/coordinates or reducing the original stack. This is not serial of the new stack and not a number
# transferred items. The server may refuse to operate.

SUB Main()
    # amount=10 units of one stack, chest - container name, x/y=60/70 inside a gump, z=0.
    # The quantity does not have the “ten stacks” value adopted by MassMove.

    VAR ok = UO.MoveItem('loot', 10, 'chest', 60, 70, 0)
END SUB
```

**Parameter and execution notes:**

- amount=10 units of one stack, chest - container name, x/y=60/70 inside a gump, z=0.
- The quantity does not have the “ten stacks” value adopted by MassMove.

### The ground under the character

```vb
# The ground under the character
#
# Transfers one specific item/stack along serial: capture and drop into a container or onto the ground.
#
# Integer 1 - the client accepted the capture and reset request; 0 - The request could not be completed. When
# waitConfirmation=true unit additionally requires an observable change
# container/coordinates or reducing the original stack. This is not serial of the new stack and not a number
# transferred items. The server may refuse to operate.

SUB Main()
    # ground clearly chooses land; missing X/Y/Z are taken from the character.
    # For another point, pass its world coordinates, taking into account the range and DropCheckCoord.

    VAR ok = UO.MoveItem('loot', 0, 'ground')
END SUB
```

**Parameter and execution notes:**

- ground clearly chooses land; missing X/Y/Z are taken from the character.
- For another point, pass its world coordinates, taking into account the range and DropCheckCoord.

### From the chest to the ground next to the character

```vb
# From the chest to the ground next to the character
#
# Transfers one specific item/stack along serial: capture and drop into a container or onto the ground.
#
# Integer 1 - the client accepted the capture and reset request; 0 - The request could not be completed. When
# waitConfirmation=true unit additionally requires an observable change
# container/coordinates or reducing the original stack. This is not serial of the new stack and not a number
# transferred items. The server may refuse to operate.

SUB Main()
    # ground_item - saved serial of the selected item in an open chest. Original chest
    # is not passed as a separate parameter. amount=0 takes the entire stack; for example, 10 will take up to ten
    # units of this stack.
    # ground clearly chooses land. x/y - absolute cell coordinates per cell along X from
    # character; z is taken from the character and is suitable if the adjacent surface is at the same height. On
    # stairs, table or other floor, set the actual Z of the desired surface.
    # sent=1 means sending a request by the client; without the eighth parameter, server confirmation is not possible
    # expected. The value 0 means the request failed. This is a check of 1/0, so
    # valid sent = TRUE and sent = FALSE.
    # To reset directly under your feet, UO.MoveItem('ground_item', 0, 'ground') is enough: all
    # three coordinates will be taken from the character. To place inside a chest, instead of ground, specify
    # serial/chest name and gump coordinates.

    ' Select the item inside the open chest, not the chest itself.
    UO.AddObject('ground_item')
    ' World tile coordinates; use the actual height of the destination surface.
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    ' amount=0 moves the complete stack. No preceding Drag is needed.
    VAR sent = UO.MoveItem('ground_item', 0, 'ground', x, y, z)
    IF sent = 1 THEN
        UO.Print('Ground move request sent')
    ELSE
        UO.Print('Ground move request was not sent')
    END IF
END SUB
```

**Parameter and execution notes:**

- ground_item - saved serial of the selected item in an open chest. The original chest is not passed as a separate parameter. amount=0 takes the entire stack; for example, 10 will take up to ten units of this stack.
- ground clearly chooses land. x/y - absolute cell coordinates one cell along X from the character; z is taken from the character and is suitable if the adjacent surface is at the same height. On a staircase, table or other floor, set the actual Z of the desired surface.
- sent=1 means sending a request by the client; without the eighth parameter, server confirmation is not expected. The value 0 means the request failed. This is a 1/0 check, so sent = TRUE and sent = FALSE are valid.
- To drop directly at your feet, UO.MoveItem('ground_item', 0, 'ground') is enough: all three coordinates will be taken from the character. To place it inside a chest, instead of ground, specify serial/the name of the chest and the coordinates of its gump.

### Request observable confirmation

```vb
# Request observable confirmation
#
# Transfers one specific item/stack along serial: capture and drop into a container or onto the ground.
#
# Integer 1 - the client accepted the capture and reset request; 0 - The request could not be completed. When
# waitConfirmation=true unit additionally requires an observable change
# container/coordinates or reducing the original stack. This is not serial of the new stack and not a number
# transferred items. The server may refuse to operate.

SUB Main()
    # timeout=1500 ms is used because waitConfirmation=TRUE. x/y=-1 - automatic place.
    # 0 could mean a request that has already been sent has timed out. Don't repeat the transfer blindly; first
    # check the current condition of the item.

    VAR ok = UO.MoveItem('loot', 0, 'backpack', -1, -1, 0, 1500, TRUE)
    IF ok = 0 THEN
        UO.Print('Move was rejected or not confirmed')
    END IF
END SUB
```

**Parameter and execution notes:**

- timeout=1500 ms is used because waitConfirmation=TRUE. x/y=-1 - automatic place.
- 0 could mean a request that has already been sent has timed out. Don't repeat the transfer blindly; Please check the current condition of the item first.

---

[ru](API-UO-MoveItem) · [en](API-UO-MoveItem-en) · [uk](API-UO-MoveItem-uk) · [de](API-UO-MoveItem-de) · [fr](API-UO-MoveItem-fr) · [it](API-UO-MoveItem-it) · [es](API-UO-MoveItem-es) · [zh-tw](API-UO-MoveItem-zh-tw) · [ja](API-UO-MoveItem-ja) · [ko](API-UO-MoveItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
