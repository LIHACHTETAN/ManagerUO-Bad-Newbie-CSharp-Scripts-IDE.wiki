# UO.TargetToTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Immediately responds to an already active server target with tile coordinates.

## Exact syntax

```text
UO.TargetToTile(Tile:Any, X:Any, Y:Any, Z:Any) -> Unit
```

## Parameters

- `Tile` — Graphic/type tile, 0..65535, not serial. Zero indicates a coordinate target with no specified graphics.
- `X` — World coordinate X on the current map, 0..65535. This is not a screen pixel or gump coordinate.
- `x` — World coordinate X on the current map, 0..65535. This is not a screen pixel or gump coordinate.
- `Y` — World coordinate Y on the current map, 0..65535.
- `y` — World coordinate Y on the current map, 0..65535.
- `Z` — The height of the game point, for the network target use -128..127. This is not a floor or a layer of equipment.
- `z` — The height of the game point, for the network target use -128..127. This is not a floor or a layer of equipment.

## Returns

Unit - There is no return value. Call on a separate line; do not use as true/false, serial or type. The metadata Any for compatible forms does not change the actual result Unit.

## Behavior

- Without an active server cursor, it does nothing and does not create a deferred response. For preliminary preparation, use WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Local ClientRequest* and other callback sights are not processed by this command.
- A target with graphic=0 requires a crosshair; The object sight does not accept the ground.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Immediately responds to an already active server target with tile coordinates.

Registered forms:
```text
UO.TargetToTile(Tile:Any, X:Any, Y:Any, Z:Any) -> Unit
```

Without an active server cursor, it does nothing and does not create a deferred response. For preliminary preparation, use WaitTargetObject/WaitTargetTile/WaitTargetXYZ.

Tested fragment C#:
```csharp
case "targettotile":
                    bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3)); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. TargetToTile

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Local ClientRequest* and other callback sights are not processed by this command.

Tested fragment C#:
```csharp
public void TargetToTile(int type, int x, int y, int z) => Invoke(() =>
        {
            if (_world.TargetManager.IsServerTarget)
                _world.TargetManager.Target((ushort)type, (ushort)x, (ushort)y, (short)z);
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `TargetToTile`.

Unit - There is no return value. Call on a separate line; do not use as true/false, serial or type. The metadata Any for compatible forms does not change the actual result Unit.


## Examples

### Reply to open sight

```vb
# Reply to open sight
#
# Immediately responds to an already active server target with tile coordinates.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false,
# serial or type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # The parameters set an example of a real point: replace the coordinates and graphic with the desired values.
    # Nothing is added to the future scope queue.

    IF UO.TargetPresent() THEN
        UO.TargetToTile(0x0CCA, 1445, 1690, 0)
    END IF
END SUB
```

**Parameter and execution notes:**

- The parameters set an example of a real point: replace the coordinates and graphic with the desired values.
- Nothing is added to the future scope queue.

### First wait for the sight

```vb
# First wait for the sight
#
# Immediately responds to an already active server target with tile coordinates.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false,
# serial or type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # 3000 — maximum wait in milliseconds; the action requested by the sight must be performed
    # earlier.
    # The command is called only after the sight appears; the game action can then end
    # server failure.

    IF UO.WaitForTarget(3000) THEN
        UO.TargetToTile(0x0CCA, 1445, 1690, 0)
    ELSE
        UO.Print('Target timeout')
    END IF
END SUB
```

**Parameter and execution notes:**

- 3000 — maximum wait in milliseconds; The action that requested the sight must be performed previously.
- The command is called only after the sight appears; the game action may then end in server failure.

### Check if there is a deferred response

```vb
# Check if there is a deferred response
#
# Immediately responds to an already active server target with tile coordinates.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false,
# serial or type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # CancelTarget closes the old scope and clears the queue.
    # In the absence of a new scope, the challenge does not create anticipation. The queue output remains 0 if different
    # The script didn't change it.

    UO.CancelTarget()
    UO.TargetToTile(0x0CCA, 1445, 1690, 0)
    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
END SUB
```

**Parameter and execution notes:**

- CancelTarget closes the old scope and clears the queue.
- In the absence of a new scope, the challenge does not create anticipation. The queue output remains 0 unless another script has changed it.

---

[ru](API-UO-TargetToTile) · [en](API-UO-TargetToTile-en) · [uk](API-UO-TargetToTile-uk) · [de](API-UO-TargetToTile-de) · [fr](API-UO-TargetToTile-fr) · [it](API-UO-TargetToTile-it) · [es](API-UO-TargetToTile-es) · [zh-tw](API-UO-TargetToTile-zh-tw) · [ja](API-UO-TargetToTile-ja) · [ko](API-UO-TargetToTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
