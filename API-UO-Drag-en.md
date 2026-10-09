# UO.Drag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Raises a specific item to the cursor; a separate four-argument form drags the mouse in the Windows window.

## Exact syntax

```text
UO.Drag(fromX:Integer, fromY:Integer, toX:Integer, toY:Integer) -> Unit
UO.Drag(id:Any) -> Integer
UO.Drag(id:Any, amount:Any) -> Integer
UO.Drag(id:Any, amount:Any, timeout:Any) -> Integer
```

## Parameters

- `id` — Serial of a specific item/character: number, hex/decimal string, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus, or saved name AddObject. This is not type. The object must be loaded; Please check Exists before proceeding.
- `amount` — The number of units inside one stack. 0 or a negative value means the entire stack; the positive is limited by the quantity available. It is NOT the number of stacks that limits MassMove. If absent, equal to 0.
- `timeout` — Optional third argument: wait for observable Picking until the specified number of milliseconds; default 0. A negative value is equal to 0.
- `fromX` — Only the form of four Integer: the initial X of the mouse in the pixels of the client window.
- `fromY` — Initial mouse Y in client window pixels.
- `toX` — The final X of the mouse in pixels.
- `toY` — The final Y of the mouse in pixels.

## Returns

With 1..3 arguments Integer: 1 - the lift request was accepted by the client (with timeout>0 a busy cursor was also observed); 0 - lift rejected or timeout expired. With four arguments Unit: no return value. This is not a ID item.

## Behavior

- For game transfer, the preferred form is id[,amount[,timeout]] and the subsequent DropItem or a single MoveItem.
- The fromX/fromY/toX/toY form uses the Windows mouse events: move, press, move, release. It has no server confirmation and depends on the actual content/focus of the window.
- A busy cursor does not equal a successful transfer to the destination. Capture and release are separate actions.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. Drag

Raises a specific item to the cursor; a separate four-argument form drags the mouse in the Windows window. For game transfer, the preferred form is id[,amount[,timeout]] and the subsequent DropItem or a single MoveItem. The fromX/fromY/toX/toY form uses the Windows mouse events: move, press, move, release. It has no server confirmation and depends on the actual content/focus of the window. A busy cursor does not equal a successful transfer to the destination. Capture and release are separate actions.

```csharp
public int Drag(InjectionValue id) => Drag(id, InjectionValue.Zero, InjectionValue.Zero);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Drag`.

#### 2. Drag

The `Drag` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int Drag(InjectionValue id, InjectionValue amount) => Drag(id, amount, InjectionValue.Zero);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Drag`.

#### 3. Drag

The `Drag` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage, `DragItem`, `Picking`, `Wait` are called.

```csharp
public int Drag(InjectionValue id, InjectionValue amount, InjectionValue timeout)
        {
            int serial = GetObject(id);
            if (serial == 0)
                return 0;
            int requestedAmount = NumberConversions.ToInt(amount);
            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));
            int result = bridge.DragItem(serial, requestedAmount);
            if (result == 0 || timeoutMs <= 0)
                return result;

            DateTime deadline = DateTime.UtcNow.AddMilliseconds(timeoutMs);
            do
            {
                if (bridge.Picking() != 0)
                    return 1;
                if (DateTime.UtcNow >= deadline)
                    break;
                bridge.Wait(10);
            }
            while (true);

            SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.");
            return 0;
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Drag`.

#### 4. Drag

The `Drag` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `Drag` are called.

```csharp
public void Drag(int fromX, int fromY, int toX, int toY) => bridge.Drag(fromX, fromY, toX, toY);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Drag`.

#### 5. DragItem

The `DragItem` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int DragItem(int id, int amount)
        {
            bool picked = Invoke(() =>
            {
                Item item = _world.Items.Get((uint)id);
                if (item == null) return false;
                ushort moveAmount = amount <= 0 ? item.Amount : (ushort)Math.Min(item.Amount, amount);
                return GameActions.PickUp(_world, item.Serial, 0, 0, moveAmount);
            });
            _draggedItem = picked ? id : 0;
            return picked ? 1 : 0;
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `DragItem`.

#### 6. Picking

The `Picking` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int Picking() => Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Picking`.

#### 7. Wait

The `Wait` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Wait`.

#### 8. Drag

The `Drag` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void Drag(int fromX, int fromY, int toX, int toY) => Invoke(() =>
        {
            WarpMouse(fromX, fromY);
            mouse_event(0x0002, 0, 0, 0, UIntPtr.Zero);
            try { WarpMouse(toX, toY); }
            finally { mouse_event(0x0004, 0, 0, 0, UIntPtr.Zero); }
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Drag`.

Result of the external command: With 1..3 arguments Integer: 1 - the lift request was accepted by the client (with timeout>0 a busy cursor was also observed); 0 - lift rejected or timeout expired. With four arguments Unit: no return value. This is not a ID item.


## Examples

### Pick up the entire stack and put it in your backpack

```vb
# Pick up the entire stack and put it in your backpack
#
# Raises a specific item to the cursor; a separate four-argument form drags the mouse in the
# Windows window.
#
# With 1..3 arguments Integer: 1 - the lift request was accepted by the client (with timeout>0 a
# busy cursor was also observed); 0 - lift rejected or timeout expired. With four arguments
# Unit: no return value. This is not a ID item.

SUB Main()
    # loot - serial via AddObject. amount=0 means the entire stack; -1/-1 sets an automatic place in
    # the gump.
    # DropItem completes the capture of the same runtime. One means the request was sent, not the
    # server's confirmation.

    # loot - serial via AddObject. amount=0 means the entire stack; -1/-1 sets an automatic place in the gump.
    IF UO.Drag('loot', 0) THEN
        VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        UO.Print('Drop request: ' + STR(dropped))
    END IF
END SUB
```

**Parameter and execution notes:**

- loot - serial via AddObject. amount=0 means the entire stack; -1/-1 sets an automatic place in the gump.
- DropItem completes the capture of the same runtime. One means the request was sent, not the server's confirmation.

### Take part of the stack with limited wait

```vb
# Take part of the stack with limited wait
#
# Raises a specific item to the cursor; a separate four-argument form drags the mouse in the
# Windows window.
#
# With 1..3 arguments Integer: 1 - the lift request was accepted by the client (with timeout>0 a
# busy cursor was also observed); 0 - lift rejected or timeout expired. With four arguments
# Unit: no return value. This is not a ID item.

SUB Main()
    # amount=10 - up to ten units of one stack; timeout=500 ms.
    # 44/55 - coordinates inside the backpack, not a map. If the item cannot be taken, DropItem is
    # not called.

    # amount=10 - up to ten units of one stack; timeout=500 ms.
    IF UO.Drag('loot', 10, 500) THEN
        VAR dropped = UO.DropItem('backpack', 44, 55, 0)
    END IF
END SUB
```

**Parameter and execution notes:**

- amount=10 - up to ten units of one stack; timeout=500 ms.
- 44/55 - coordinates inside the backpack, not a map. If the item cannot be taken, DropItem is not called.

### Check occupied hands before gripping

```vb
# Check occupied hands before gripping
#
# Raises a specific item to the cursor; a separate four-argument form drags the mouse in the
# Windows window.
#
# With 1..3 arguments Integer: 1 - the lift request was accepted by the client (with timeout>0 a
# busy cursor was also observed); 0 - lift rejected or timeout expired. With four arguments
# Unit: no return value. This is not a ID item.

SUB Main()
    # One argument Drag means the entire stack and timeout=0.
    # Picking checks the client's shared cursor. Do not run two independent migrations at the same
    # time.

    # One argument Drag means the entire stack and timeout=0.
    IF UO.Picking() = 0 THEN
        IF UO.Drag('loot') THEN
            VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        END IF
    END IF
END SUB
```

**Parameter and execution notes:**

- One argument Drag means the entire stack and timeout=0.
- Picking checks the client's shared cursor. Do not run two independent migrations at the same time.

### Four mouse coordinates

```vb
# Four mouse coordinates
#
# Raises a specific item to the cursor; a separate four-argument form drags the mouse in the
# Windows window.
#
# With 1..3 arguments Integer: 1 - the lift request was accepted by the client (with timeout>0 a
# busy cursor was also observed); 0 - lift rejected or timeout expired. With four arguments
# Unit: no return value. This is not a ID item.

SUB Main()
    # These are the window pixels: start (100,120), end (260,180). There is no serial, amount or
    # timeout.
    # Use only when the required elements are in these places; For items, addressing by serial is
    # more reliable.

    # These are the window pixels: start (100,120), end (260,180). There is no serial, amount or timeout.
    UO.Drag(100, 120, 260, 180)
END SUB
```

**Parameter and execution notes:**

- These are the window pixels: start (100,120), end (260,180). There is no serial, amount or timeout.
- Use only when the required elements are in these places; For items, addressing by serial is more reliable.

---

[ru](API-UO-Drag) · [en](API-UO-Drag-en) · [uk](API-UO-Drag-uk) · [de](API-UO-Drag-de) · [fr](API-UO-Drag-fr) · [it](API-UO-Drag-it) · [es](API-UO-Drag-es) · [zh-tw](API-UO-Drag-zh-tw) · [ja](API-UO-Drag-ja) · [ko](API-UO-Drag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
