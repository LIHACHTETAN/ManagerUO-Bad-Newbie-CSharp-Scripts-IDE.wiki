# UO.WaitTargetXYZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Prepares a coordinate target with graphic=0 for the next server sight.

## Exact syntax

```text
UO.WaitTargetXYZ(X:Any, Y:Any, Z:Any) -> Unit
```

## Parameters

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

#### 1. ExecuteClientApiCompatibility

Prepares a coordinate target with graphic=0 for the next server sight.

Registered forms:
```text
UO.WaitTargetXYZ(X:Any, Y:Any, Z:Any) -> Unit
```

The team only prepares a response: it does not use the item, skill or spell itself. The next server target receives the prepared target when processing the client frame.

Tested fragment C#:
```csharp
case "waittargetxyz": WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2]); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. WaitTargetTile

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Consecutive calls form a common client queue. Objects and coordinate targets are processed one at a time; local selection windows ClientRequest*/Info/container do not consume it.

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

#### 3. WaitTargetTile

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

CancelWaitTarget clears the queue. TerminateAll cleans it entirely; stopping a procedure that is still running also invalidates its own pending responses. Completing a short procedure normally does not cancel the prepared target.

Tested fragment C#:
```csharp
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)
            => WaitTargetTile(new InjectionValue(0), x, y, z);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitTargetTile`.

#### 4. WaitTargetTile

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Sending a response does not guarantee action on the server: it checks the range, accessibility of the object, visibility and action rules. To control, use the game result and log.

Tested fragment C#:
```csharp
public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)
        {
            bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z));
            ticksTarget = Timer();
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitTargetTile`.

#### 5. LastTile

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

#### 6. CancelNextTarget

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Sending a response does not guarantee action on the server: it checks the range, accessibility of the object, visibility and action rules. To control, use the game result and log.

Tested fragment C#:
```csharp
public void CancelNextTarget() => Invoke(() => _manager.CancelNextServerTarget(_cancellationToken));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `CancelNextTarget`.

#### 7. WaitTargetTile

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Sending a response does not guarantee action on the server: it checks the range, accessibility of the object, visibility and action rules. To control, use the game result and log.

Tested fragment C#:
```csharp
public void WaitTargetTile(int type, int x, int y, int z) => _manager.QueueTargetTile((ushort)type, (ushort)x, (ushort)y, (short)z, _cancellationToken);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `WaitTargetTile`.

Unit - There is no return value. Call on a separate line; do not use as true/false, serial or type. The metadata Any for compatible forms does not change the actual result Unit.


## Examples

### Specify a point in the world

```vb
# Specify a point in the world
#
# Prepares a coordinate target with graphic=0 for the next server sight.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false,
# serial or type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # X=1445, Y=1690, Z=0. Graphic is equal to 0.
    # The response will be sent when the server coordinate sight appears.

    UO.WaitTargetXYZ(1445, 1690, 0)
END SUB
```

**Parameter and execution notes:**

- X=1445, Y=1690, Z=0. Graphic is equal to 0.
- The response will be sent when the server coordinate sight appears.

### Use point under character

```vb
# Use point under character
#
# Prepares a coordinate target with graphic=0 for the next server sight.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false,
# serial or type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # X/Y/Z are read from your own character.
    # This is a coordinate target, not object target on the character's serial. For the latter you need
    # WaitTargetSelf.

    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    UO.WaitTargetXYZ(x, y, z)
END SUB
```

**Parameter and execution notes:**

- X/Y/Z are read from your own character.
- This is a coordinate target, not object target on the character's serial. For the latter you need WaitTargetSelf.

### Prepare a point for the tool

```vb
# Prepare a point for the tool
#
# Prepares a coordinate target with graphic=0 for the next server sight.
#
# Unit - There is no return value. Call on a separate line; do not use as true/false,
# serial or type. The metadata Any for compatible forms does not change the actual result Unit.

SUB Main()
    # Replace the coordinates with the extraction point. UseType is looking for a shovel type=0x0F39 of any color in the backpack.
    # If there is no suitable tool, remove the preparation via CancelWaitTarget before
    # move on to another action.

    UO.CancelWaitTarget()
    UO.WaitTargetXYZ(1445, 1690, 0)
    UO.UseType(0x0F39, -1)
END SUB
```

**Parameter and execution notes:**

- Replace the coordinates with the extraction point. UseType is looking for a shovel type=0x0F39 of any color in the backpack.
- If there is no suitable tool, remove the preparation via CancelWaitTarget before moving on to another action.

---

[ru](API-UO-WaitTargetXYZ) · [en](API-UO-WaitTargetXYZ-en) · [uk](API-UO-WaitTargetXYZ-uk) · [de](API-UO-WaitTargetXYZ-de) · [fr](API-UO-WaitTargetXYZ-fr) · [it](API-UO-WaitTargetXYZ-it) · [es](API-UO-WaitTargetXYZ-es) · [zh-tw](API-UO-WaitTargetXYZ-zh-tw) · [ja](API-UO-WaitTargetXYZ-ja) · [ko](API-UO-WaitTargetXYZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
