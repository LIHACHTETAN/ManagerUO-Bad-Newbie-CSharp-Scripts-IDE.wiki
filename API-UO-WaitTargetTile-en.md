# UO.WaitTargetTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Prepares a coordinate target with optional tile graphics.

## Exact syntax

```text
UO.WaitTargetTile(selector:Any) -> Unit
UO.WaitTargetTile(type:Any, x:Any, y:Any, z:Any) -> Unit
UO.WaitTargetTile(x:Any, y:Any, z:Any) -> Unit
```

## Parameters

- `selector` — Only in the form with one argument: the string "lasttile", repeating the saved point.
- `type` — Graphic/type tile, 0..65535, not serial. Zero indicates a coordinate target with no specified graphics. Present in four-argument form; in the form x/y/z is equal to 0.
- `X` — World coordinate X on the current map, 0..65535. This is not a screen pixel or gump coordinate.
- `x` — World coordinate X on the current map, 0..65535. This is not a screen pixel or gump coordinate.
- `Y` — World coordinate Y on the current map, 0..65535.
- `y` — World coordinate Y on the current map, 0..65535.
- `Z` — The height of the game point, for the network target use -128..127. This is not a floor or a layer of equipment.
- `z` — The height of the game point, for the network target use -128..127. This is not a floor or a layer of equipment.

## Returns

Unit - There is no return value. Call on a separate line; do not use as true/false, serial or type. The metadata Any for compatible forms does not change the actual result Unit.

## Behavior

- The team only prepares a response: it does not use the item, skill or spell itself. The next server target receives the prepared target when processing the client frame.
- Consecutive calls form a common client queue. Objects and coordinate targets are processed one at a time; local selection windows ClientRequest*/Info/container do not consume it.
- CancelWaitTarget clears the queue. TerminateAll cleans it entirely; stopping a procedure that is still running also invalidates its own pending responses. Completing a short procedure normally does not cancel the prepared target.
- Sending a response does not guarantee action on the server: it checks the range, accessibility of the object, visibility and action rules. To control, use the game result and log.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. WaitTargetTile

Prepares a coordinate target with optional tile graphics.

Registered forms:
```text
UO.WaitTargetTile(selector:Any) -> Unit
UO.WaitTargetTile(x:Any, y:Any, z:Any) -> Unit
UO.WaitTargetTile(type:Any, x:Any, y:Any, z:Any) -> Unit
```

The team only prepares a response: it does not use the item, skill or spell itself. The next server target receives the prepared target when processing the client frame.

Tested fragment C#:
```csharp
public void WaitTargetTile(InjectionValue selector)
        {
            string name = selector.Kind == InjectionValueKind.String
                ? (selector.String ?? string.Empty).Trim()
                : string.Empty;
            if (!name.Equals("lasttile", StringComparison.OrdinalIgnoreCase))
                throw new NativeSubrutineException("UO.WaitTargetTile(one argument) accepts only 'lasttile'.");

            int[] tile = bridge.LastTile() ?? Array.Empty<int>();
            if (tile.Length < 4)
            {
                SystemMessage("UO.WaitTargetTile: lasttile is unavailable; next target request canceled.");
                bridge.CancelNextTarget();
                return;
            }
            bridge.WaitTargetTile(tile[0], tile[1], tile[2], tile[3]);
            ticksTarget = Timer();
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitTargetTile`.

#### 2. WaitTargetTile

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Consecutive calls form a common client queue. Objects and coordinate targets are processed one at a time; local selection windows ClientRequest*/Info/container do not consume it.

Tested fragment C#:
```csharp
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)
            => WaitTargetTile(new InjectionValue(0), x, y, z);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitTargetTile`.

#### 3. WaitTargetTile

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

CancelWaitTarget clears the queue. TerminateAll cleans it entirely; stopping a procedure that is still running also invalidates its own pending responses. Completing a short procedure normally does not cancel the prepared target.

Tested fragment C#:
```csharp
public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)
        {
            bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z));
            ticksTarget = Timer();
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitTargetTile`.

#### 4. LastTile

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Sending a response does not guarantee action on the server: it checks the range, accessibility of the object, visibility and action rules. To control, use the game result and log.

Tested fragment C#:
```csharp
public int[] LastTile() => Invoke(() =>
        {
            LastTargetInfo info = _world.TargetManager.LastTargetInfo;
            return new[] { (int)info.Graphic, (int)info.X, (int)info.Y, (int)info.Z };
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `LastTile`.

#### 5. CancelNextTarget

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Sending a response does not guarantee action on the server: it checks the range, accessibility of the object, visibility and action rules. To control, use the game result and log.

Tested fragment C#:
```csharp
public void CancelNextTarget() => Invoke(() => _manager.CancelNextServerTarget(_cancellationToken));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `CancelNextTarget`.

#### 6. WaitTargetTile

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Sending a response does not guarantee action on the server: it checks the range, accessibility of the object, visibility and action rules. To control, use the game result and log.

Tested fragment C#:
```csharp
public void WaitTargetTile(int type, int x, int y, int z) => _manager.QueueTargetTile((ushort)type, (ushort)x, (ushort)y, (short)z, _cancellationToken);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `WaitTargetTile`.

Unit - There is no return value. Call on a separate line; do not use as true/false, serial or type. The metadata Any for compatible forms does not change the actual result Unit.


## Examples

### Coordinates without graphic

```vb
# Coordinates without graphic
#
# Prepares a coordinate target with optional tile graphics.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false,
# serial or type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # x=1445, y=1690, z=0; the missing type is equal to 0.
    # This is the point of the world. The command does not move the character or place the item in the gump.

    UO.CancelWaitTarget()
    UO.WaitTargetTile(1445, 1690, 0)
END SUB
```

**Parameter and execution notes:**

- x=1445, y=1690, z=0; the missing type is equal to 0.
- This is the point of the world. The command does not move the character or place the item in the gump.

### Explicitly indicate graphic tile

```vb
# Explicitly indicate graphic tile
#
# Prepares a coordinate target with optional tile graphics.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false,
# serial or type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # type=0x0CCA - example graphics; use the real type of the selected tile. x/y/z - his world
    # position.
    # Graphic and coordinates must describe the desired map object; the server checks the validity of the target.

    UO.CancelWaitTarget()
    UO.WaitTargetTile(0x0CCA, 1445, 1690, 0)
END SUB
```

**Parameter and execution notes:**

- type=0x0CCA - example graphics; use the real type of the selected tile. x/y/z is its world position.
- Graphic and coordinates must describe the desired map object; the server checks the validity of the target.

### Repeat saved point of last target

```vb
# Repeat saved point of last target
#
# Prepares a coordinate target with optional tile graphics.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false,
# serial or type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # selector only allows the string lasttile to be case insensitive. Another string or number in
    # single-argument form cause an error.
    # The last fields of the tile in TargetManager are used. Before the first choice they can be null:
    # First select the desired point in the game. Three or four arguments allow you to set it explicitly.

    UO.WaitTargetTile('lasttile')
END SUB
```

**Parameter and execution notes:**

- selector only allows the string lasttile to be case insensitive. Another string or number in one-argument form causes an error.
- The last fields of the tile in TargetManager are used. Before the first choice, they can be zero: first select the desired point in the game. Three or four arguments allow you to set it explicitly.

---

[ru](API-UO-WaitTargetTile) · [en](API-UO-WaitTargetTile-en) · [uk](API-UO-WaitTargetTile-uk) · [de](API-UO-WaitTargetTile-de) · [fr](API-UO-WaitTargetTile-fr) · [it](API-UO-WaitTargetTile-it) · [es](API-UO-WaitTargetTile-es) · [zh-tw](API-UO-WaitTargetTile-zh-tw) · [ja](API-UO-WaitTargetTile-ja) · [ko](API-UO-WaitTargetTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
