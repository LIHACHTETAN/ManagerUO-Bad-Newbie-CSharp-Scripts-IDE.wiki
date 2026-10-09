# UO.CheckLOS

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks the local passability of a line between two map points via CheckPortableLineOfSight.

## Exact syntax

```text
UO.CheckLOS(Xfrom:Any, Yfrom:Any, Zfrom:Any, Xto:Any, Yto:Any, Zto:Any, WorldNum:Any) -> Any
```

## Parameters

- `Xfrom` — Original X: 0..65535.
- `Yfrom` — Original Y: 0..65535.
- `Zfrom` — Original Z, Integer.
- `Xto` — Final X: 0..65535.
- `Yto` — Final Y: 0..65535.
- `Zto` — Final Z, Integer.
- `WorldNum` — 0..255. A nonzero-length ray reads only the currently loaded _world.Map/World.Map and requires WorldNum == _world.MapIndex plus a live Player.Pathfinder through CheckWorldStep. Another facet is not loaded or queried; missing map/player/pathfinder or an unavailable step returns 0. The same-X/Y exception skips the entire cell loop: with X/Y in 0..65535, WorldNum in 0..255 and abs(Zfrom-Zto)<=20 it returns 1 even without a loaded map or with another map number. That result is not evidence of geometry or reachability. All results are local client checks, not the server’s LOS decision.

## Returns

Integer 1 - the local beam has reached X/Y and the final height differs from Zto by no more than 20; 0 - invalid coordinates, obstacle or check limit.

## Behavior

- The beam travels using the Bresenham algorithm, maximum 4096 steps. On each cell, BadLocations, CheckWorldStep and the returned height are taken into account.
- For LosOptions != 0, CheckLosCell is additionally used; bit 0x100 checks both side squares of the diagonal. The local geometry check does not validate the LOS rules of a particular server and does not move anything.
- The low byte (value & 0xFF) selects algorithm 1..4; other low-byte values use algorithm 3 in CheckLosCell. Algorithms 1/2 block Wall and Impassable, algorithm 3 also blocks NoShoot, and algorithm 4 enables NoShoot only with 0x200 and skips Window obstacles only with 0x400. Bit 0x100 additionally checks both side cells of each diagonal ray step, for any selected algorithm. value=0 disables all extra CheckLosCell/diagonal checks, while BadLocations and CheckWorldStep still apply. For example 4+0x100+0x200+0x400 selects custom checks with all three flags; the setter stores the original Integer, not a normalized algorithm.
- A nonzero-length ray reads only the currently loaded _world.Map/World.Map and requires WorldNum == _world.MapIndex plus a live Player.Pathfinder through CheckWorldStep. Another facet is not loaded or queried; missing map/player/pathfinder or an unavailable step returns 0. The same-X/Y exception skips the entire cell loop: with X/Y in 0..65535, WorldNum in 0..255 and abs(Zfrom-Zto)<=20 it returns 1 even without a loaded map or with another map number. That result is not evidence of geometry or reachability. All results are local client checks, not the server’s LOS decision.
- CheckLosCell scans loaded Land/Static/Multi/Item records in one cell. Impassable Land blocks when abs(rayZ-land.Z)<=20. Static/Multi/Item blocking flags apply only when rayZ is within tile.Z-2 .. tile.Z+max(1,Height)+2; a custom allowed Window is skipped before Wall/Impassable/NoShoot tests. The XY ray uses Bresenham, at most 4096 steps; Z follows CheckWorldStep surface results, not linear interpolation toward Zto, and the final height tolerance is 20.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Checks the local passability of a line between two map points via CheckPortableLineOfSight. The beam travels using the Bresenham algorithm, maximum 4096 steps. On each cell, BadLocations, CheckWorldStep and the returned height are taken into account. When LosOptions != 0 CheckLosCell is additionally used; bit 0x100 checks both side cells of the diagonal. The local geometry check does not validate the LOS rules of a particular server and does not move anything.

```csharp
case "checklos": return new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. CheckPortableLineOfSight

The `CheckPortableLineOfSight` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage, `CheckWorldStep`, `CheckLosCell` are called. The status of `BadLocations`, `LosOptions` is read or changed.

The low byte (value & 0xFF) selects algorithm 1..4; other low-byte values use algorithm 3 in CheckLosCell. Algorithms 1/2 block Wall and Impassable, algorithm 3 also blocks NoShoot, and algorithm 4 enables NoShoot only with 0x200 and skips Window obstacles only with 0x400. Bit 0x100 additionally checks both side cells of each diagonal ray step, for any selected algorithm. value=0 disables all extra CheckLosCell/diagonal checks, while BadLocations and CheckWorldStep still apply. For example 4+0x100+0x200+0x400 selects custom checks with all three flags; the setter stores the original Integer, not a normalized algorithm.

```csharp
private bool CheckPortableLineOfSight(int fromX, int fromY, int fromZ, int toX, int toY, int toZ, int map)
        {
            if (fromX < 0 || fromX > ushort.MaxValue || fromY < 0 || fromY > ushort.MaxValue
                || toX < 0 || toX > ushort.MaxValue || toY < 0 || toY > ushort.MaxValue
                || map < 0 || map > byte.MaxValue)
                return false;
            int x = fromX;
            int y = fromY;
            int z = fromZ;
            int dx = Math.Abs(toX - fromX);
            int dy = Math.Abs(toY - fromY);
            int sx = fromX < toX ? 1 : -1;
            int sy = fromY < toY ? 1 : -1;
            int error = dx - dy;
            for (int guard = 0; guard < 4096 && (x != toX || y != toY); guard++)
            {
                int oldX = x;
                int oldY = y;
                int twice = error * 2;
                if (twice > -dy) { error -= dy; x += sx; }
                if (twice < dx) { error += dx; y += sy; }
                if (state.BadLocations.Contains(x + "," + y)) return false;
                int[] step = bridge.CheckWorldStep(oldX, oldY, z, x, y, map);
                if (step.Length == 0 || step[0] == 0) return false;
                if (step.Length > 1) z = step[1];

                int losOptions = state.LosOptions;
                if (losOptions != 0)
                {
                    if (bridge.CheckLosCell(x, y, z, map, losOptions) == 0)
                        return false;

                    // Sphere corner-check compatibility: for diagonal ray steps,
                    // optionally require both adjacent cardinal cells to remain clear.
                    if ((losOptions & 0x100) != 0 && x != oldX && y != oldY)
                    {
                        if (bridge.CheckLosCell(x, oldY, z, map, losOptions) == 0
                            || bridge.CheckLosCell(oldX, y, z, map, losOptions) == 0)
                            return false;
                    }
                }
            }
            return x == toX && y == toY && Math.Abs((long)z - toZ) <= 20;
        }
```

A nonzero-length ray reads only the currently loaded _world.Map/World.Map and requires WorldNum == _world.MapIndex plus a live Player.Pathfinder through CheckWorldStep. Another facet is not loaded or queried; missing map/player/pathfinder or an unavailable step returns 0. The same-X/Y exception skips the entire cell loop: with X/Y in 0..65535, WorldNum in 0..255 and abs(Zfrom-Zto)<=20 it returns 1 even without a loaded map or with another map number. That result is not evidence of geometry or reachability. All results are local client checks, not the server’s LOS decision.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `CheckPortableLineOfSight`.

#### 3. CheckWorldStep

The `CheckWorldStep` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

A nonzero-length ray reads only the currently loaded _world.Map/World.Map and requires WorldNum == _world.MapIndex plus a live Player.Pathfinder through CheckWorldStep. Another facet is not loaded or queried; missing map/player/pathfinder or an unavailable step returns 0. The same-X/Y exception skips the entire cell loop: with X/Y in 0..65535, WorldNum in 0..255 and abs(Zfrom-Zto)<=20 it returns 1 even without a loaded map or with another map number. That result is not evidence of geometry or reachability. All results are local client checks, not the server’s LOS decision.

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

CheckLosCell scans loaded Land/Static/Multi/Item records in one cell. Impassable Land blocks when abs(rayZ-land.Z)<=20. Static/Multi/Item blocking flags apply only when rayZ is within tile.Z-2 .. tile.Z+max(1,Height)+2; a custom allowed Window is skipped before Wall/Impassable/NoShoot tests. The XY ray uses Bresenham, at most 4096 steps; Z follows CheckWorldStep surface results, not linear interpolation toward Zto, and the final height tolerance is 20.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `CheckWorldStep`.

#### 4. CheckLosCell

The `CheckLosCell` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

The low byte (value & 0xFF) selects algorithm 1..4; other low-byte values use algorithm 3 in CheckLosCell. Algorithms 1/2 block Wall and Impassable, algorithm 3 also blocks NoShoot, and algorithm 4 enables NoShoot only with 0x200 and skips Window obstacles only with 0x400. Bit 0x100 additionally checks both side cells of each diagonal ray step, for any selected algorithm. value=0 disables all extra CheckLosCell/diagonal checks, while BadLocations and CheckWorldStep still apply. For example 4+0x100+0x200+0x400 selects custom checks with all three flags; the setter stores the original Integer, not a normalized algorithm.

```csharp
public int CheckLosCell(int x, int y, int z, int map, int options) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
                return 0;

            int algorithm = options & 0xFF;
            if (algorithm < 1 || algorithm > 4)
                algorithm = 3;
            bool useNoShoot = algorithm == 3 || (algorithm == 4 && (options & 0x200) != 0);
            bool allowWindow = algorithm == 4 && (options & 0x400) != 0;

            bool Blocks(StaticTiles data, int tileZ)
            {
                int height = Math.Max(1, (int)data.Height);
                bool overlapsRay = z >= tileZ - 2 && z <= tileZ + height + 2;
                if (!overlapsRay)
                    return false;
                if (data.IsWindow && allowWindow)
                    return false;
                return data.IsWall || data.IsImpassable || useNoShoot && data.IsNoShoot;
            }

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land land)
                {
                    if (land.TileData.IsImpassable && Math.Abs(z - land.Z) <= 20)
                        return 0;
                    continue;
                }

                if (tile is Static staticTile && Blocks(staticTile.ItemData, staticTile.Z))
                    return 0;
                if (tile is Multi multi && Blocks(multi.ItemData, multi.Z))
                    return 0;
                if (tile is Item item && Blocks(item.ItemData, item.Z))
                    return 0;
            }

            return 1;
        });
```

CheckLosCell scans loaded Land/Static/Multi/Item records in one cell. Impassable Land blocks when abs(rayZ-land.Z)<=20. Static/Multi/Item blocking flags apply only when rayZ is within tile.Z-2 .. tile.Z+max(1,Height)+2; a custom allowed Window is skipped before Wall/Impassable/NoShoot tests. The XY ray uses Bresenham, at most 4096 steps; Z follows CheckWorldStep surface results, not linear interpolation toward Zto, and the final height tolerance is 20.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `CheckLosCell`.

Result of the external command: Integer 1 - the local ray has reached X/Y and the final height differs from Zto by no more than 20; 0 - invalid coordinates, obstacle or check limit.


## Examples

### Line on the current cell

```vb
# Line on the current cell
#
# Checks the local passability of a line between two map points via CheckPortableLineOfSight.
#
# Integer 1 - the local beam has reached X/Y and the final height differs from Zto by no more
# than 20; 0 - invalid coordinates, obstacle or check limit.

SUB Main()
    # Identical points pass at valid X/Y/map.

    # Identical points pass at valid X/Y/map.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR visible = UO.CheckLOS(x,y,z,x,y,z,UO.WorldNum())
    UO.Print(STR(visible))
END SUB
```

**Parameter and execution notes:**

- Identical points pass at valid X/Y/map.

### Checking an adjacent cell

```vb
# Checking an adjacent cell
#
# Checks the local passability of a line between two map points via CheckPortableLineOfSight.
#
# Integer 1 - the local beam has reached X/Y and the final height differs from Zto by no more
# than 20; 0 - invalid coordinates, obstacle or check limit.

SUB Main()
    # The height and permeability of the neighboring cell are read from the local map.

    # The height and permeability of the neighboring cell are read from the local map.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR clear = UO.CheckLOS(x,y,z,x+1,y,z,UO.WorldNum())
    UO.Print(STR(clear))
END SUB
```

**Parameter and execution notes:**

- The height and permeability of the neighboring cell are read from the local map.

### Invalid coordinate

```vb
# Invalid coordinate
#
# Checks the local passability of a line between two map points via CheckPortableLineOfSight.
#
# Integer 1 - the local beam has reached X/Y and the final height differs from Zto by no more
# than 20; 0 - invalid coordinates, obstacle or check limit.

SUB Main()
    # A negative X is rejected with a result of 0 without passing through the map.

    # A negative X is rejected with a result of 0 without passing through the map.
    VAR clear = UO.CheckLOS(-1,0,0,0,0,0,0)
    UO.Print(STR(clear))
END SUB
```

**Parameter and execution notes:**

- A negative X is rejected with a result of 0 without passing through the map.

---

[ru](API-UO-CheckLOS) · [en](API-UO-CheckLOS-en) · [uk](API-UO-CheckLOS-uk) · [de](API-UO-CheckLOS-de) · [fr](API-UO-CheckLOS-fr) · [it](API-UO-CheckLOS-it) · [es](API-UO-CheckLOS-es) · [zh-tw](API-UO-CheckLOS-zh-tw) · [ja](API-UO-CheckLOS-ja) · [ko](API-UO-CheckLOS-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
