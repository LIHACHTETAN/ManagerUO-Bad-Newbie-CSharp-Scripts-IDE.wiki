# UO.Picking

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks whether the client's cursor is occupied by a picked up item.

## Exact syntax

```text
UO.Picking() -> Integer
```

## Parameters

No parameters.

## Returns

Integer 1 — ItemHold.Enabled installed; 0 - not installed. This is a client state, not ID or server delivery confirmation. An object picked up by a mouse or other script is taken into account.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- Reading does not pick up or drop an object.
- For your own transfer, also check the result Drag/DragItem; someone else's busy cursor does not mean that the desired item was successfully taken.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. Picking

Checks whether the client's cursor is occupied by a picked up item.

Registered forms:
```text
UO.Picking() -> Integer
```

Reading does not pick up or drop an object.

Tested fragment C#:
```csharp
public int Picking() => bridge.Picking();
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Picking`.

#### 2. Picking

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

For your own transfer, also check the result Drag/DragItem; someone else's busy cursor does not mean that the desired item was successfully taken.

Tested fragment C#:
```csharp
public int Picking() => Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Picking`.

Integer 1 — ItemHold.Enabled installed; 0 - not installed. This is a client state, not ID or server delivery confirmation. An object picked up by a mouse or other script is taken into account.


## Examples

### Show status

```vb
# Show status
#
# Checks whether the client's cursor is occupied by a picked up item.
#
# Integer 1 — ItemHold.Enabled installed; 0 - not installed. This is the client's state, not ID and not
# server delivery confirmation. An object picked up by a mouse or other script is taken into account.

SUB Main()
    # There are no arguments.
    # Outputs 1 or 0.

    UO.Print(STR(UO.Picking()))
END SUB
```

**Parameter and execution notes:**

- There are no arguments.
- Outputs 1 or 0.

### Check occupied hands before gripping

```vb
# Check occupied hands before gripping
#
# Checks whether the client's cursor is occupied by a picked up item.
#
# Integer 1 — ItemHold.Enabled installed; 0 - not installed. This is the client's state, not ID and not
# server delivery confirmation. An object picked up by a mouse or other script is taken into account.

SUB Main()
    # One argument Drag means the entire stack and timeout=0.
    # Picking checks the client's shared cursor. Do not run two independent migrations at the same time.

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

### Wait for free cursor with limit

```vb
# Wait for free cursor with limit
#
# Checks whether the client's cursor is occupied by a picked up item.
#
# Integer 1 — ItemHold.Enabled installed; 0 - not installed. This is the client's state, not ID and not
# server delivery confirmation. An object picked up by a mouse or other script is taken into account.

SUB Main()
    # The check is repeated up to twenty times with pauses of 50 ms.
    # The command does not release the cursor or cancel someone else's move.

    VAR tries = 0
    WHILE UO.Picking() AND tries < 20
        WAIT(50)
        tries = tries + 1
    WEND
    IF UO.Picking() THEN
        UO.Print('Cursor is still occupied')
    END IF
END SUB
```

**Parameter and execution notes:**

- The check is repeated up to twenty times with pauses of 50 ms.
- The command does not release the cursor or cancel someone else's move.

---

[ru](API-UO-Picking) · [en](API-UO-Picking-en) · [uk](API-UO-Picking-uk) · [de](API-UO-Picking-de) · [fr](API-UO-Picking-fr) · [it](API-UO-Picking-it) · [es](API-UO-Picking-es) · [zh-tw](API-UO-Picking-zh-tw) · [ja](API-UO-Picking-ja) · [ko](API-UO-Picking-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
