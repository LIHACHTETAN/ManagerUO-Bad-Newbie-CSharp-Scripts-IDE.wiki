# UO.Drop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Performs a complete transfer of the specified item, by default to the ground under the character.

## Exact syntax

```text
UO.Drop(ObjID:Any, Count:Any, X:Any, Y:Any, Z:Any) -> Any
UO.Drop(object:Any) -> Integer
UO.Drop(object:Any, count:Any) -> Integer
UO.Drop(object:Any, count:Any, destination:Any) -> Integer
```

## Parameters

- `object` — Serial of a specific item/character: number, hex/decimal string, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus, or saved name AddObject. This is not type. The object must be loaded; Please check Exists before proceeding.
- `ObjID` — Serial of a specific item/character: number, hex/decimal string, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus, or saved name AddObject. This is not type. The object must be loaded; Please check Exists before proceeding.
- `count` — The number of units inside one stack. 0 or a negative value means the entire stack; the positive is limited by the quantity available. It is NOT the number of stacks that limits MassMove. In short form without count is equal to 0.
- `Count` — The number of units inside one stack. 0 or a negative value means the entire stack; the positive is limited by the quantity available. It is NOT the number of stacks that limits MassMove. In short form without count is equal to 0.
- `destination` — Only in the form with three arguments: Serial container or set name AddObject; backpack/self/my choose a backpack, receiving/catchbag - SetCatchBag, and without a backpack. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus are valid when resolved to the correct container. ground or 0 clearly selects land; -1 is the previous backpack selector. An unknown or unspecified name causes an error before the item is captured. Without a destination argument, the backpack is used.
- `X` — Only in five-argument form: world X destination on earth.
- `Y` — World Y for five-argument form.
- `Z` — World height for five-argument form.

## Returns

Integer 1 - the full transfer request was accepted by the client; 0 - failed. The five-argument compatible form has a metadata of Any, but actually also returns Integer 1/0. This is not a reset to the previously taken DragItem: use DropItem for it.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- Registered forms with 1, 2, 3 and 5 arguments. There is no form with four arguments.
- Drop(item) transfers the entire stack to the ground below it; Drop(item,count) specifies units; Drop(item,count,destination) allows container.
- Drop(item,count,X,Y,Z) always means land. For a container with gump coordinates, use MoveItem.
- Lifting restrictions, DropCheckCoord and server checks apply. The team does not wait for separate confirmation of delivery.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteLegacyManualAlias

Performs a complete transfer of the specified item, by default to the ground under the character. Registered forms with 1, 2, 3 and 5 arguments. There is no form with four arguments. Drop(item) transfers the entire stack to the ground below it; Drop(item,count) specifies units; Drop(item,count,destination) allows container. Drop(item,count,X,Y,Z) always means land. For a container with gump coordinates, use MoveItem. Lifting restrictions, DropCheckCoord and server checks apply. The team does not wait for separate confirmation of delivery.

```csharp
case "drop":
                    if (arguments.Length > 0)
                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));
                    return InjectionValue.False;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. ExecuteClientApiCompatibility

The `ExecuteClientApiCompatibility` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
case "drop": return new InjectionValue(MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4)) ? 1 : 0);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 3. MoveItemChecked

The `MoveItemChecked` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage, `GetX`, `GetY`, `MoveItem` are called. The status of `DropCheckCoord` is read or changed.

```csharp
private bool MoveItemChecked(int id, int amount, int targetContainer, int x, int y, int z)
        {
            if (id == 0)
                return false;
            if (targetContainer == 0 && state.DropCheckCoord != 0)
            {
                int playerX = bridge.GetX(bridge.Self);
                int playerY = bridge.GetY(bridge.Self);
                if (Math.Max(Math.Abs(x - playerX), Math.Abs(y - playerY)) > 2)
                {
                    SystemMessage("Drop cancelled: destination is more than 2 tiles away (DropCheckCoord is enabled).");
                    return false;
                }
            }

            return bridge.MoveItem(id, amount, targetContainer, x, y, z) != 0;
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `MoveItemChecked`.

#### 4. GetX

The `GetX` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetX`.

#### 5. GetY

The `GetY` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetY`.

#### 6. MoveItem

The `MoveItem` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
return MoveItem(id, amount, destination);
        }
        public int MoveItem(int id, int amount, int targetContainerId)
        {
            bool moved = Invoke(() =>
            {
                // Keep the implicit grab-bag default for bridge callers, but never
                // silently redirect an explicitly requested missing destination.
                int destination = targetContainerId;
                if (destination == 0)
                    destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0);
                if (destination == 0)
                    destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0);
                return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0);
            }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `MoveItem`.

#### 7. MoveItem

The `MoveItem` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. The status of `GrabDelay` is read or changed.

```csharp
public int MoveItem(int id, int amount, int targetContainerId)
        {
            bool moved = Invoke(() =>
            {
                // Keep the implicit grab-bag default for bridge callers, but never
                // silently redirect an explicitly requested missing destination.
                int destination = targetContainerId;
                if (destination == 0)
                    destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0);
                if (destination == 0)
                    destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0);
                return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0);
            });
            if (moved && State.GrabDelay > 0)
            {
                Wait(State.GrabDelay);
            }
            return moved ? 1 : 0;
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `MoveItem`.

#### 8. MoveItem

The `MoveItem` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. The status of `GrabDelay` is read or changed.

```csharp
public int MoveItem(int id, int amount, int targetContainerId, int x, int y, int z)
        {
            bool moved = Invoke(() => TryMoveItemRequest(id, amount, targetContainerId, x, y, z));
            if (moved && State.GrabDelay > 0)
            {
                Wait(State.GrabDelay);
            }
            return moved ? 1 : 0;
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `MoveItem`.

Result of the external command: Integer 1 - the full transfer request was accepted by the client; 0 - failed. The five-argument compatible form has a metadata of Any, but actually also returns Integer 1/0. This is not a reset to the previously taken DragItem: use DropItem for it.


## Examples

### The whole stack is under your feet

```vb
# The whole stack is under your feet
#
# Performs a complete transfer of the specified item, by default to the ground under the
# character.
#
# Integer 1 - the full transfer request was accepted by the client; 0 - failed. The
# five-argument compatible form has a metadata of Any, but actually also returns Integer 1/0.
# This is not a reset to the previously taken DragItem: use DropItem for it.
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

SUB Main()
    # object=loot via AddObject, count=0 by default.
    # Destination - the character's current point on the ground.

    # object=loot via AddObject, count=0 by default.
    VAR ok = UO.Drop('loot')
END SUB
```

**Parameter and execution notes:**

- object=loot via AddObject, count=0 by default.
- Destination - the character's current point on the ground.

### Five units in a backpack

```vb
# Five units in a backpack
#
# Performs a complete transfer of the specified item, by default to the ground under the
# character.
#
# Integer 1 - the full transfer request was accepted by the client; 0 - failed. The
# five-argument compatible form has a metadata of Any, but actually also returns Integer 1/0.
# This is not a reset to the previously taken DragItem: use DropItem for it.
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

SUB Main()
    # count=5 units of one stack; destination=backpack.
    # The third argument here is a container, not X.

    # count=5 units of one stack; destination=backpack.
    VAR ok = UO.Drop('loot', 5, 'backpack')
END SUB
```

**Parameter and execution notes:**

- count=5 units of one stack; destination=backpack.
- The third argument here is a container, not X.

### A clear point on the ground

```vb
# A clear point on the ground
#
# Performs a complete transfer of the specified item, by default to the ground under the
# character.
#
# Integer 1 - the full transfer request was accepted by the client; 0 - failed. The
# five-argument compatible form has a metadata of Any, but actually also returns Integer 1/0.
# This is not a reset to the previously taken DragItem: use DropItem for it.
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

SUB Main()
    # Replace ObjID with your serial; Count=0 entire stack; X/Y/Z=1445/1690/0.
    # For this form, the third value is X. No preliminary Drag is needed.

    # Replace ObjID with your serial; Count=0 entire stack; X/Y/Z=1445/1690/0.
    VAR ok = UO.Drop(0x40001234, 0, 1445, 1690, 0)
END SUB
```

**Parameter and execution notes:**

- Replace ObjID with your serial; Count=0 entire stack; X/Y/Z=1445/1690/0.
- For this form, the third value is X. No preliminary Drag is needed.

---

[ru](API-UO-Drop) · [en](API-UO-Drop-en) · [uk](API-UO-Drop-uk) · [de](API-UO-Drop-de) · [fr](API-UO-Drop-fr) · [it](API-UO-Drop-it) · [es](API-UO-Drop-es) · [zh-tw](API-UO-Drop-zh-tw) · [ja](API-UO-Drop-ja) · [ko](API-UO-Drop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
