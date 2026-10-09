# UO.CheckLOS

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

CheckPortableLineOfSight를 통해 두 지도 지점 사이의 선의 로컬 통과 가능성을 확인합니다.

## 정확한 구문

```text
UO.CheckLOS(Xfrom:Any, Yfrom:Any, Zfrom:Any, Xto:Any, Yto:Any, Zto:Any, WorldNum:Any) -> Any
```

## 매개변수

- `Xfrom` — 원본 X: 0..65535.
- `Yfrom` — 원본 Y: 0..65535.
- `Zfrom` — 원본 Z, Integer.
- `Xto` — 최종 X: 0..65535.
- `Yto` — 최종 Y: 0..65535.
- `Zto` — 최종 Z, Integer.
- `WorldNum` — 0..255. 길이가 0이 아닌 광선은 현재 로드한 _world.Map/World.Map만 읽습니다. CheckWorldStep는 WorldNum == _world.MapIndex와 유효한 Player.Pathfinder를 요구하며 다른 facet을 로드하거나 조회하지 않습니다. 지도·플레이어·pathfinder가 없거나 불가능한 단계면 0입니다. X/Y가 같으면 셀 루프를 건너뛰며 X/Y가 0..65535, WorldNum이 0..255, abs(Zfrom-Zto)<=20이면 지도 없이 또는 다른 지도 번호로도 1입니다. 기하·도달 가능성을 증명하지 않으며 서버 LOS 판단이 아닌 로컬 검사입니다.

## 반환값

Integer 1 - 로컬 빔이 X/Y에 도달했으며 최종 높이는 Zto와 20만큼 다릅니다. 0 - 유효하지 않은 좌표, 장애물 또는 확인 한계.

## 동작

- 빔은 Bresenham 알고리즘을 사용하여 최대 4096 단계로 이동합니다. 각 셀에서 BadLocations, CheckWorldStep 및 반환된 높이가 고려됩니다.
- LosOptions != 0의 경우 CheckLosCell가 추가로 사용됩니다. 비트 0x100는 대각선의 양쪽 사각형을 확인합니다. 로컬 지오메트리 검사는 특정 서버의 LOS 규칙을 검증하지 않으며 아무것도 이동하지 않습니다.
- 낮은 바이트(value & 0xFF)가 알고리즘 1..4를 선택하고 다른 값은 CheckLosCell에서 3을 사용합니다. 1/2는 Wall·Impassable, 3은 NoShoot도 차단합니다. 4는 0x200일 때만 NoShoot를 켜고 0x400일 때만 Window 장애물을 건너뜁니다. 0x100은 모든 알고리즘에서 대각선 각 단계의 양옆 셀도 검사합니다. value=0은 추가 CheckLosCell·대각선 검사를 끄지만 BadLocations·CheckWorldStep은 유지합니다. 4+0x100+0x200+0x400은 custom과 세 플래그를 선택합니다. setter는 정규화하지 않고 원래 Integer를 저장합니다.
- 길이가 0이 아닌 광선은 현재 로드한 _world.Map/World.Map만 읽습니다. CheckWorldStep는 WorldNum == _world.MapIndex와 유효한 Player.Pathfinder를 요구하며 다른 facet을 로드하거나 조회하지 않습니다. 지도·플레이어·pathfinder가 없거나 불가능한 단계면 0입니다. X/Y가 같으면 셀 루프를 건너뛰며 X/Y가 0..65535, WorldNum이 0..255, abs(Zfrom-Zto)<=20이면 지도 없이 또는 다른 지도 번호로도 1입니다. 기하·도달 가능성을 증명하지 않으며 서버 LOS 판단이 아닌 로컬 검사입니다.
- CheckLosCell는 셀의 로드된 Land/Static/Multi/Item을 검사합니다. Impassable Land는 abs(rayZ-land.Z)<=20이면 차단합니다. Static/Multi/Item 플래그는 tile.Z-2 .. tile.Z+max(1,Height)+2에서 적용하며 custom에서 허용한 Window는 Wall/Impassable/NoShoot 검사 전에 건너뜁니다. X/Y는 Bresenham으로 최대 4096단계이며 Z는 CheckWorldStep 표면 결과를 따르고 Zto로 선형 보간하지 않습니다. 최종 높이 허용차는 20입니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

CheckPortableLineOfSight를 통해 두 지도 지점 사이의 선의 로컬 통과 가능성을 확인합니다. 빔은 Bresenham 알고리즘을 사용하여 최대 4096 단계로 이동합니다. 각 셀에서 BadLocations, CheckWorldStep 및 반환된 높이가 고려됩니다. LosOptions != 0 CheckLosCell를 추가로 사용한 경우; 비트 0x100는 대각선의 양쪽 측면 셀을 확인합니다. 로컬 지오메트리 검사는 특정 서버의 LOS 규칙을 검증하지 않으며 아무것도 이동하지 않습니다.

```csharp
case "checklos": return new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. CheckPortableLineOfSight

`CheckPortableLineOfSight` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `CheckWorldStep`, `CheckLosCell`가 호출됩니다. `BadLocations`, `LosOptions`의 상태를 읽거나 변경합니다.

낮은 바이트(value & 0xFF)가 알고리즘 1..4를 선택하고 다른 값은 CheckLosCell에서 3을 사용합니다. 1/2는 Wall·Impassable, 3은 NoShoot도 차단합니다. 4는 0x200일 때만 NoShoot를 켜고 0x400일 때만 Window 장애물을 건너뜁니다. 0x100은 모든 알고리즘에서 대각선 각 단계의 양옆 셀도 검사합니다. value=0은 추가 CheckLosCell·대각선 검사를 끄지만 BadLocations·CheckWorldStep은 유지합니다. 4+0x100+0x200+0x400은 custom과 세 플래그를 선택합니다. setter는 정규화하지 않고 원래 Integer를 저장합니다.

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

길이가 0이 아닌 광선은 현재 로드한 _world.Map/World.Map만 읽습니다. CheckWorldStep는 WorldNum == _world.MapIndex와 유효한 Player.Pathfinder를 요구하며 다른 facet을 로드하거나 조회하지 않습니다. 지도·플레이어·pathfinder가 없거나 불가능한 단계면 0입니다. X/Y가 같으면 셀 루프를 건너뛰며 X/Y가 0..65535, WorldNum이 0..255, abs(Zfrom-Zto)<=20이면 지도 없이 또는 다른 지도 번호로도 1입니다. 기하·도달 가능성을 증명하지 않으며 서버 LOS 판단이 아닌 로컬 검사입니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `CheckPortableLineOfSight`.

#### 3. CheckWorldStep

`CheckWorldStep` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

길이가 0이 아닌 광선은 현재 로드한 _world.Map/World.Map만 읽습니다. CheckWorldStep는 WorldNum == _world.MapIndex와 유효한 Player.Pathfinder를 요구하며 다른 facet을 로드하거나 조회하지 않습니다. 지도·플레이어·pathfinder가 없거나 불가능한 단계면 0입니다. X/Y가 같으면 셀 루프를 건너뛰며 X/Y가 0..65535, WorldNum이 0..255, abs(Zfrom-Zto)<=20이면 지도 없이 또는 다른 지도 번호로도 1입니다. 기하·도달 가능성을 증명하지 않으며 서버 LOS 판단이 아닌 로컬 검사입니다.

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

CheckLosCell는 셀의 로드된 Land/Static/Multi/Item을 검사합니다. Impassable Land는 abs(rayZ-land.Z)<=20이면 차단합니다. Static/Multi/Item 플래그는 tile.Z-2 .. tile.Z+max(1,Height)+2에서 적용하며 custom에서 허용한 Window는 Wall/Impassable/NoShoot 검사 전에 건너뜁니다. X/Y는 Bresenham으로 최대 4096단계이며 Z는 CheckWorldStep 표면 결과를 따르고 Zto로 선형 보간하지 않습니다. 최종 높이 허용차는 20입니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `CheckWorldStep`.

#### 4. CheckLosCell

`CheckLosCell` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

낮은 바이트(value & 0xFF)가 알고리즘 1..4를 선택하고 다른 값은 CheckLosCell에서 3을 사용합니다. 1/2는 Wall·Impassable, 3은 NoShoot도 차단합니다. 4는 0x200일 때만 NoShoot를 켜고 0x400일 때만 Window 장애물을 건너뜁니다. 0x100은 모든 알고리즘에서 대각선 각 단계의 양옆 셀도 검사합니다. value=0은 추가 CheckLosCell·대각선 검사를 끄지만 BadLocations·CheckWorldStep은 유지합니다. 4+0x100+0x200+0x400은 custom과 세 플래그를 선택합니다. setter는 정규화하지 않고 원래 Integer를 저장합니다.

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

CheckLosCell는 셀의 로드된 Land/Static/Multi/Item을 검사합니다. Impassable Land는 abs(rayZ-land.Z)<=20이면 차단합니다. Static/Multi/Item 플래그는 tile.Z-2 .. tile.Z+max(1,Height)+2에서 적용하며 custom에서 허용한 Window는 Wall/Impassable/NoShoot 검사 전에 건너뜁니다. X/Y는 Bresenham으로 최대 4096단계이며 Z는 CheckWorldStep 표면 결과를 따르고 Zto로 선형 보간하지 않습니다. 최종 높이 허용차는 20입니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `CheckLosCell`.

외부 명령의 결과: Integer 1 - 로컬 광선이 X/Y에 도달했으며 최종 높이는 Zto와 20만큼 다릅니다. 0 - 유효하지 않은 좌표, 장애물 또는 확인 한계.


## 예제

### 현재 셀의 줄

```vb
# 현재 셀의 줄
#
# CheckPortableLineOfSight를 통해 두 지도 지점 사이의 선의 로컬 통과 가능성을 확인합니다.
#
# Integer 1 - 로컬 빔이 X/Y에 도달했으며 최종 높이는 Zto와 20만큼 다릅니다. 0 - 유효하지 않은 좌표, 장애물 또는 확인 한계.

SUB Main()
    # 동일한 지점은 유효한 X/Y/map를 통과합니다.

    # 동일한 지점은 유효한 X/Y/map를 통과합니다.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR visible = UO.CheckLOS(x,y,z,x,y,z,UO.WorldNum())
    UO.Print(STR(visible))
END SUB
```

**매개변수 및 실행 설명:**

- 동일한 지점은 유효한 X/Y/map를 통과합니다.

### 인접한 셀 확인 중

```vb
# 인접한 셀 확인 중
#
# CheckPortableLineOfSight를 통해 두 지도 지점 사이의 선의 로컬 통과 가능성을 확인합니다.
#
# Integer 1 - 로컬 빔이 X/Y에 도달했으며 최종 높이는 Zto와 20만큼 다릅니다. 0 - 유효하지 않은 좌표, 장애물 또는 확인 한계.

SUB Main()
    # 이웃 셀의 높이와 투자율은 로컬 지도에서 읽습니다.

    # 이웃 셀의 높이와 투자율은 로컬 지도에서 읽습니다.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR clear = UO.CheckLOS(x,y,z,x+1,y,z,UO.WorldNum())
    UO.Print(STR(clear))
END SUB
```

**매개변수 및 실행 설명:**

- 이웃 셀의 높이와 투자율은 로컬 지도에서 읽습니다.

### 잘못된 좌표

```vb
# 잘못된 좌표
#
# CheckPortableLineOfSight를 통해 두 지도 지점 사이의 선의 로컬 통과 가능성을 확인합니다.
#
# Integer 1 - 로컬 빔이 X/Y에 도달했으며 최종 높이는 Zto와 20만큼 다릅니다. 0 - 유효하지 않은 좌표, 장애물 또는 확인 한계.

SUB Main()
    # 음수 X는 맵을 통과하지 않고 0의 결과로 거부됩니다.

    # 음수 X는 맵을 통과하지 않고 0의 결과로 거부됩니다.
    VAR clear = UO.CheckLOS(-1,0,0,0,0,0,0)
    UO.Print(STR(clear))
END SUB
```

**매개변수 및 실행 설명:**

- 음수 X는 맵을 통과하지 않고 0의 결과로 거부됩니다.

---

[ru](API-UO-CheckLOS) · [en](API-UO-CheckLOS-en) · [uk](API-UO-CheckLOS-uk) · [de](API-UO-CheckLOS-de) · [fr](API-UO-CheckLOS-fr) · [it](API-UO-CheckLOS-it) · [es](API-UO-CheckLOS-es) · [zh-tw](API-UO-CheckLOS-zh-tw) · [ja](API-UO-CheckLOS-ja) · [ko](API-UO-CheckLOS-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
