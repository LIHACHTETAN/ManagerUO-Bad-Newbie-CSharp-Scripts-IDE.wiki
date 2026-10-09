# UO.GetPathArray

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns the path from the character's current position to X/Y without performing a move.

## Exact syntax

```text
UO.GetPathArray(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any) -> Any
```

## Parameters

- `Xdst` — Destination world coordinate X, 0..65535. This is not serial and not a position inside a gump.
- `x` — Destination world coordinate X, 0..65535. This is not serial and not a position inside a gump.
- `Ydst` — Destination world coordinate Y, 0..65535.
- `y` — Destination world coordinate Y, 0..65535.
- `Optimized` — TRUE allows diagonal transitions; FALSE leaves four straight directions in this compatible shape. This is different from the meaning of Optimized in MoveXY.
- `Accuracy` — Tolerance for X and Y in cells: both deviations must fit within it. The value is limited to the range 0..20; 0 requires exact X/Y.

## Returns

Array from `[x,y,z]` records, each field is Integer. `[0]` of the outer array is the starting point; the last entry is within the specified target tolerance. The number of steps is equal to GetArrayLength(path)-1 only for a non-empty array. An empty `[]` array means that the full valid path was not obtained (unreachable target/map, restrictions or search limit). If the starting point is already suitable, one record is returned and the number of steps is 0. The partial path is not returned.

## Behavior

- The team only calculates the route; it does not start movement or open doors. For execution use NewMoveXY/MoveXYZ and check their own result.
- The search avoids obstacles by considering adjacent moves to be of equal cost; on a constant map, the path with the least number of steps is sought. The actual patency of each rib is checked, including the height and limitations of the client’s diagonals.
- No more than 4096 opened nodes and no more than 4096 steps. The work limit can result in an empty array even if there is a long, complex path; divide long routes into sections.
- In the client, the calculation is divided into portions of up to 32 nodes with a budget check of about 1 ms between nodes. Cancellation is checked between servings. Reading the card remains on the game thread; it is not a promise of a fixed individual disk read time.
- The map may change after verification: characters move, doors close, the server corrects the situation. The resulting array is a plan for available local data, not a server confirmation.
- SetBadLocation excludes cells, SetBadObject excludes areas around suitable loaded world objects. A snapshot of your runtime lists at the time of the request is used; prohibitions from another launch are not inherited. The starting cell is not checked for standing: it is specified by the calling code. You cannot use an arbitrary Z inside a wall as a valid starting position.
- The current card, source X/Y/Z and target Z are taken from the character. Tolerance Z=255. There are no additional filters mobiles/statics and resolution of closed doors in four-argument form.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Returns the path from the character's current position to X/Y without performing a move. At this stage, `GetX`, `GetY`, `GetZ` are called. The team only calculates the route; it does not start movement or open doors. For execution use NewMoveXY/MoveXYZ and check their own result. The search avoids obstacles by considering adjacent moves to be of equal cost; on a constant map, the path with the least number of steps is sought. The actual patency of each rib is checked, including the height and limitations of the client’s diagonals. No more than 4096 opened nodes and no more than 4096 steps. The work limit can result in an empty array even if there is a long, complex path; divide long routes into sections. In the client, the calculation is divided into portions of up to 32 nodes with a budget check of about 1 ms between nodes. Cancellation is checked between servings. Reading the card remains on the game thread; it is not a promise of a fixed individual disk read time. The map may change after verification: characters move, doors close, the server corrects the situation. The resulting array is a plan for available local data, not a server confirmation. SetBadLocation excludes cells, SetBadObject excludes areas around suitable loaded world objects. A snapshot of your runtime lists at the time of the request is used; prohibitions from another launch are not inherited. The starting cell is not checked for standing: it is specified by the calling code. You cannot use an arbitrary Z inside a wall as a valid starting position. The current card, source X/Y/Z and target Z are taken from the character. Tolerance Z=255. There are no additional filters mobiles/statics and resolution of closed doors in four-argument form.

```csharp
case "getpatharray":
                    return BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self),
                        Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3), 255, Arg(2) != 0, false);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. BuildPortablePath

The `BuildPortablePath` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage, `GetX`, `GetY`, `GetZ` are called.

```csharp
return BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self),
                        Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3), 255, Arg(2) != 0, false);
                case "getpatharray3d":
                    return CompactGetPathArray3D(arguments);
                case "getlandtiledata":
                    return BuildTileData(0, Arg(0));
                case "getstatictiledata":
                    return BuildTileData(1, Arg(0));
                case "getlandtilesarray":
                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `BuildPortablePath`.

#### 3. BuildPortablePath

The `BuildPortablePath` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. Error branches throw NativeSubrutineException: conditions are given in the code.

```csharp
return BuildPortablePath(
                NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),
                NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]),
                NumberConversions.ToInt(values[6]), NumberConversions.ToInt(values[7]), NumberConversions.ToInt(values[8]),
                true, ToBoolean(values[9]),
                values.Length > 10 ? Math.Max(0, NumberConversions.ToInt(values[10])) : 0,
                values.Length > 11 ? Math.Max(0, NumberConversions.ToInt(values[11])) : 0,
                values.Length > 12 && ToBoolean(values[12]),
                values.Length > 13 && ToBoolean(values[13]),
                values.Length > 14 && ToBoolean(values[14]),
                values.Length <= 15 || ToBoolean(values[15]));
        }

        private int CompactStepQ(InjectionValue[] values)
        {
            if (values == null || values.Length < 2 || values.Length > 5)
                throw new NativeSubrutineException("UO.StepQ expects direction,run[,timeout[,queue[,waitForAck]]].");
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `BuildPortablePath`.

#### 4. BuildPortablePath

The `BuildPortablePath` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage, `GetMobiles`, `GetX`, `GetY`, `HasDoorAt`, `GetStaticTiles`, `CheckWorldStep`, `Wait` are called. The status of `BadLocations`, `BadObjects`, `MoveThroughCorner`, `MoveBetweenTwoCorners` is read or changed.

```csharp
private InjectionValue BuildPortablePath(int startX, int startY, int startZ, int finishX, int finishY, int finishZ,
            int map, int accuracy, int accuracyZ = 255, bool optimized = true, bool run = false,
            int maxSteps = 0, int maxDistance = 0, bool avoidMobiles = false, bool avoidStatics = false,
            bool allowDoors = false, bool allowDiagonal = true)
        {
            if (!PortablePathSearch.ValidPoint(startX, startY, startZ)
                || !PortablePathSearch.ValidPoint(finishX, finishY, finishZ) || map < 0 || map > byte.MaxValue)
                return new InjectionValue(Array.Empty<InjectionValue>());
            if (map != bridge.WorldNumber) return new InjectionValue(Array.Empty<InjectionValue>());
            int safeAccuracy = Math.Max(0, Math.Min(20, accuracy));
            int safeAccuracyZ = Math.Max(0, Math.Min(255, accuracyZ));
            int requestedDistance = Math.Max(Math.Abs(finishX - startX), Math.Abs(finishY - startY));
            if (maxDistance > 0 && requestedDistance > maxDistance)
                return new InjectionValue(Array.Empty<InjectionValue>());

            HashSet<(int, int)> occupiedByMobiles = avoidMobiles
                ? new HashSet<(int, int)>(bridge.GetMobiles()
                    .Where(id => id != bridge.Self)
                    .Select(id => (bridge.GetX(id), bridge.GetY(id))))
                : null;
            var staticCells = new Dictionary<(int, int), bool>();
            var doorCells = new Dictionary<(int, int, int), bool>();
            Func<int, int, bool> forbidden = null;
            if (state.BadLocations.Count != 0 || state.BadObjects.Count != 0)
            {
                if (bridge is IApiPathQueryScheduler snapshotScheduler)
                    snapshotScheduler.ExecutePathQuerySlice(() => forbidden = ScriptPathObstacles.Create(state, bridge));
                else forbidden = ScriptPathObstacles.Create(state, bridge);
            }

            int? CheckStep(int x, int y, int z, int nextX, int nextY)
            {
                if (forbidden?.Invoke(nextX, nextY) == true
                    || occupiedByMobiles != null && occupiedByMobiles.Contains((nextX, nextY))) return null;
                if (forbidden != null && x != nextX && y != nextY)
                {
                    int blockedSides = (forbidden(x, nextY) ? 1 : 0) + (forbidden(nextX, y) ? 1 : 0);
                    if (blockedSides == 1 && state.MoveThroughCorner == 0
                        || blockedSides == 2 && state.MoveBetweenTwoCorners == 0) return null;
                }
                bool doorAtCell = false;
                if (allowDoors && !doorCells.TryGetValue((nextX, nextY, z), out doorAtCell))
                {
                    doorAtCell = bridge.HasDoorAt(nextX, nextY, z, map) != 0;
                    doorCells[(nextX, nextY, z)] = doorAtCell;
                }
                if (avoidStatics)
                {
                    if (!staticCells.TryGetValue((nextX, nextY), out bool hasStatics))
                    {
                        hasStatics = bridge.GetStaticTiles(nextX, nextY, map).Length > 0;
                        staticCells[(nextX, nextY)] = hasStatics;
                    }
                    if (hasStatics && !doorAtCell) return null;
                }

                int[] step = bridge.CheckWorldStep(x, y, z, nextX, nextY, map);
                if (step.Length == 0 || step[0] == 0)
                {
                    // Preserve the explicit closed-door planning option. This is a
                    // tentative route; the movement command opens and rechecks doors.
                    return doorAtCell ? z : (int?)null;
                }
                return step.Length > 1 ? step[1] : z;
            }

            var points = PortablePathSearch.Find(startX, startY, startZ, finishX, finishY, finishZ,
                safeAccuracy, safeAccuracyZ, maxSteps, allowDiagonal && (optimized || run),
                CheckStep, () => bridge.Wait(0), slice =>
                {
                    if (bridge is IApiPathQueryScheduler scheduler) scheduler.ExecutePathQuerySlice(slice);
                    else slice();
                });
            return new InjectionValue(points.Select(point => new InjectionValue(new[] {
                new InjectionValue(point.X), new InjectionValue(point.Y), new InjectionValue(point.Z) })).ToArray());
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `BuildPortablePath`.

#### 5. GetX

The `GetX` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetX`.

#### 6. GetY

The `GetY` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetY`.

#### 7. GetZ

The `GetZ` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetZ`.

#### 8. GetMobiles

The `GetMobiles` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int[] GetMobiles() => Invoke(() => _world.Mobiles.Values
            .Where(mobile => !mobile.IsDestroyed)
            .Select(mobile => (int)mobile.Serial).ToArray());
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetMobiles`.

#### 9. HasDoorAt

The `HasDoorAt` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int HasDoorAt(int x, int y, int z, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
                return 0;
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (Math.Abs(tile.Z - z) > 20)
                    continue;

                bool isDoor = false;
                if (tile is Static staticTile)
                    isDoor = staticTile.ItemData.IsDoor;
                else if (tile is Multi multiTile)
                    isDoor = multiTile.ItemData.IsDoor;
                else if (tile is Item itemTile)
                    isDoor = itemTile.ItemData.IsDoor;

                if (isDoor)
                    return 1;
            }
            return 0;
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `HasDoorAt`.

#### 10. GetStaticTiles

The `GetStaticTiles` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int[] GetStaticTiles(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetStaticTiles: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            var result = new List<int>();
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Static or Multi or Item)
                {
                    result.Add(tile.Graphic);
                    result.Add(tile.Z);
                    result.Add(tile.Hue);
                }
            }
            return result.ToArray();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetStaticTiles`.

#### 11. CheckWorldStep

The `CheckWorldStep` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int[] CheckWorldStep(int currentX, int currentY, int currentZ, int destinationX, int destinationY, int map) => Invoke(() =>
        {
            if (_world.Map == null || _world.Player?.Pathfinder == null || _world.Player.IsDestroyed || map != _world.MapIndex)
            {
                return new[] { 0, currentZ };
            }

            // Validate before the identity shortcut and before coordinate arithmetic.
            // Otherwise an absent map cell can report success without touching terrain.
            int[,] blocks = Client.UO?.FileManager?.Maps?.MapBlocksSize;
            if ((uint)currentX > ushort.MaxValue || (uint)currentY > ushort.MaxValue
                || (uint)destinationX > ushort.MaxValue || (uint)destinationY > ushort.MaxValue
                || currentZ < sbyte.MinValue || currentZ > sbyte.MaxValue
                || blocks == null || (uint)map >= blocks.GetLength(0) || blocks.GetLength(1) < 2
                || blocks[map, 0] <= 0 || blocks[map, 1] <= 0
                || (currentX >> 3) >= blocks[map, 0] || (currentY >> 3) >= blocks[map, 1]
                || (destinationX >> 3) >= blocks[map, 0] || (destinationY >> 3) >= blocks[map, 1])
                return new[] { 0, currentZ };

            int deltaX = destinationX - currentX;
            int deltaY = destinationY - currentY;
            if (Math.Abs(deltaX) > 1 || Math.Abs(deltaY) > 1)
                return new[] { 0, currentZ };

            int dx = Math.Sign(deltaX);
            int dy = Math.Sign(deltaY);
            int direction = dx == 0
                ? (dy < 0 ? 0 : dy > 0 ? 4 : -1)
                : dy == 0
                    ? (dx > 0 ? 2 : 6)
                    : dx > 0
                        ? (dy < 0 ? 1 : 3)
                        : (dy > 0 ? 5 : 7);
            if (direction < 0) return new[] { 1, currentZ };

            Direction actualDirection = (Direction)direction;
            int x = currentX;
            int y = currentY;
            sbyte z = (sbyte)currentZ;
            bool passable = _world.Player.Pathfinder.CanWalkForQuery(ref actualDirection, ref x, ref y, ref z)
                && x == destinationX && y == destinationY;
            return new[] { passable ? 1 : 0, (int)z };
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `CheckWorldStep`.

#### 12. Wait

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

The result of the external command is Array from the records `[x,y,z]`, each field is Integer. `[0]` of the outer array is the starting point; the last entry is within the specified target tolerance. The number of steps is equal to GetArrayLength(path)-1 only for a non-empty array. An empty `[]` array means that the full valid path was not obtained (unreachable target/map, restrictions or search limit). If the starting point is already suitable, one record is returned and the number of steps is 0. The partial path is not returned.


## Examples

### Find out the number of steps

```vb
# Find out the number of steps
#
# Returns the path from the character's current position to X/Y without performing a move.
#
# Array from `[x,y,z]` records, each field is Integer. `[0]` of the outer array is the starting
# point; the last entry is within the specified target tolerance. The number of steps is equal
# to GetArrayLength(path)-1 only for a non-empty array. An empty `[]` array means that the full
# valid path was not obtained (unreachable target/map, restrictions or search limit). If the
# starting point is already suitable, one record is returned and the number of steps is 0. The
# partial path is not returned.

SUB Main()
    # Xdst - five cells to the east; Ydst former; Optimized=TRUE; Accuracy=0.
    # count includes the starting point. Subtraction of 1 is performed only after checking for a
    # non-empty array.

    # Xdst - five cells to the east; Ydst former; Optimized=TRUE; Accuracy=0.
    VAR path = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), TRUE, 0)
    VAR count = GetArrayLength(path)
    IF count > 0 THEN
        UO.Print('Steps: ' + STR(count - 1))
    ELSE
        UO.Print('Complete path is unavailable')
    END IF
END SUB
```

**Parameter and execution notes:**

- Xdst - five cells to the east; Ydst former; Optimized=TRUE; Accuracy=0.
- count includes the starting point. Subtraction of 1 is performed only after checking for a non-empty array.

### Enumerate route coordinates

```vb
# Enumerate route coordinates
#
# Returns the path from the character's current position to X/Y without performing a move.
#
# Array from `[x,y,z]` records, each field is Integer. `[0]` of the outer array is the starting
# point; the last entry is within the specified target tolerance. The number of steps is equal
# to GetArrayLength(path)-1 only for a non-empty array. An empty `[]` array means that the full
# valid path was not obtained (unreachable target/map, restrictions or search limit). If the
# starting point is already suitable, one record is returned and the number of steps is 0. The
# partial path is not returned.

SUB Main()
    # Target 1445/1690; Optimized=FALSE excludes diagonals; Accuracy=1 resolves the nearest cell in
    # the tolerance square.
    # point[0]/[1]/[2] - X/Y/Z. This is not graphic, serial or surface type.

    # Target 1445/1690; Optimized=FALSE excludes diagonals; Accuracy=1 resolves the nearest cell in the tolerance square.
    VAR path = UO.GetPathArray(1445, 1690, FALSE, 1)
    VAR i = 0
    WHILE i < GetArrayLength(path)
        VAR point = path[i]
        UO.Print(STR(point[0]) + ',' + STR(point[1]) + ',' + STR(point[2]))
        i = i + 1
    WEND
END SUB
```

**Parameter and execution notes:**

- Target 1445/1690; Optimized=FALSE excludes diagonals; Accuracy=1 resolves the nearest cell in the tolerance square.
- point[0]/[1]/[2] - X/Y/Z. This is not graphic, serial or surface type.

### Check path before individual move command

```vb
# Check path before individual move command
#
# Returns the path from the character's current position to X/Y without performing a move.
#
# Array from `[x,y,z]` records, each field is Integer. `[0]` of the outer array is the starting
# point; the last entry is within the specified target tolerance. The number of steps is equal
# to GetArrayLength(path)-1 only for a non-empty array. An empty `[]` array means that the full
# valid path was not obtained (unreachable target/map, restrictions or search limit). If the
# starting point is already suitable, one record is returned and the number of steps is 0. The
# partial path is not returned.

SUB Main()
    # The first team only counts the path. The second one checks/executes the movement again,
    # callback=0, timeout=5000.
    # If you just need to go, the preliminary GetPathArray is optional and adds work.

    # The first team only counts the path. The second one checks/executes the movement again, callback=0, timeout=5000.
    VAR x = UO.GetX() + 3
    VAR y = UO.GetY()
    VAR path = UO.GetPathArray(x, y, TRUE, 0)
    IF GetArrayLength(path) > 0 THEN
        VAR ok = UO.NewMoveXY(x, y, TRUE, 0, FALSE, 0, 5000)
        UO.Print('Movement result: ' + STR(ok))
    END IF
END SUB
```

**Parameter and execution notes:**

- The first team only counts the path. The second one checks/executes the movement again, callback=0, timeout=5000.
- If you just need to go, the preliminary GetPathArray is optional and adds work.

---

[ru](API-UO-GetPathArray) · [en](API-UO-GetPathArray-en) · [uk](API-UO-GetPathArray-uk) · [de](API-UO-GetPathArray-de) · [fr](API-UO-GetPathArray-fr) · [it](API-UO-GetPathArray-it) · [es](API-UO-GetPathArray-es) · [zh-tw](API-UO-GetPathArray-zh-tw) · [ja](API-UO-GetPathArray-ja) · [ko](API-UO-GetPathArray-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
