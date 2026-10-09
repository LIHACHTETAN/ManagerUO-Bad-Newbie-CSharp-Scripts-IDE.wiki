# UO.GetPathArray

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

이동을 수행하지 않고 캐릭터의 현재 위치에서 X/Y까지의 경로를 반환합니다.

## 정확한 구문

```text
UO.GetPathArray(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any) -> Any
```

## 매개변수

- `Xdst` — 대상 세계 좌표 X, 0..65535. 이것은 serial도 아니고 검프 내부의 위치도 아닙니다.
- `x` — 대상 세계 좌표 X, 0..65535. 이것은 serial도 아니고 검프 내부의 위치도 아닙니다.
- `Ydst` — 대상 세계 좌표 Y, 0..65535.
- `y` — 대상 세계 좌표 Y, 0..65535.
- `Optimized` — TRUE는 대각선 전환을 허용합니다. FALSE는 이 호환 가능한 모양에 4개의 직선 방향을 남깁니다. 이는 MoveXY의 Optimized 의미와 다릅니다.
- `Accuracy` — 셀의 X 및 Y에 대한 공차: 두 편차가 모두 그 안에 맞아야 합니다. 값은 0..20 범위로 제한됩니다. 0에는 정확한 X/Y가 필요합니다.

## 반환값

`[x,y,z]` 레코드의 Array, 각 필드는 Integer입니다. 외부 배열의 `[0]`가 시작점입니다. 마지막 항목은 지정된 목표 허용오차 내에 있습니다. 단계 수는 비어 있지 않은 배열의 경우에만 GetArrayLength(path)-1와 같습니다. 빈 `[]` 배열은 유효한 전체 경로를 얻지 못했음을 의미합니다(도달할 수 없는 대상/맵, 제한 사항 또는 검색 제한). 시작점이 이미 적합한 경우 하나의 레코드가 반환되고 단계 수는 0입니다. 부분 경로는 반환되지 않습니다.

## 동작

- 팀은 경로만 계산합니다. 움직이거나 문을 열지 않습니다. 실행하려면 NewMoveXY/MoveXYZ를 사용하고 자체 결과를 확인하세요.
- 검색은 인접한 이동을 동일한 비용으로 고려하여 장애물을 피합니다. 상수 맵에서는 단계 수가 가장 적은 경로를 찾습니다. 고객의 대각선 높이와 한계를 포함하여 각 갈비뼈의 실제 개방성을 확인합니다.
- 열린 노드는 4096개 이하, 단계는 4096개 이하입니다. 길고 복잡한 경로가 있더라도 작업 제한으로 인해 빈 배열이 생성될 수 있습니다. 긴 경로를 여러 섹션으로 나눕니다.
- 클라이언트에서 계산은 노드 간 약 1 ms의 예산 확인을 통해 최대 32 노드 부분으로 나뉩니다. 취소는 서빙 사이에 확인됩니다. 카드 읽기는 게임 스레드에 남아 있습니다. 고정된 개별 디스크 읽기 시간을 약속하는 것은 아닙니다.
- 확인 후 지도가 변경될 수 있습니다. 캐릭터가 움직이고, 문이 닫히고, 서버가 상황을 수정합니다. 결과 배열은 서버 확인이 아닌 사용 가능한 로컬 데이터에 대한 계획입니다.
- SetBadLocation는 셀을 제외하고, SetBadObject는 로드된 적합한 월드 객체 주변 영역을 제외합니다. 요청 당시 runtime 목록의 스냅샷이 사용됩니다. 다른 출시의 금지 사항은 상속되지 않습니다. 시작 셀은 대기 상태인지 확인되지 않습니다. 호출 코드에 의해 지정됩니다. 벽 내부의 임의의 Z를 유효한 시작 위치로 사용할 수 없습니다.
- 현재 카드, 소스 X/Y/Z 및 대상 Z는 캐릭터에서 가져옵니다. 공차 Z=255. 추가 필터 mobiles/statics 및 4인수 형식의 닫힌 문의 해상도는 없습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

이동을 수행하지 않고 캐릭터의 현재 위치에서 X/Y까지의 경로를 반환합니다. 이 단계에서는 `GetX`, `GetY`, `GetZ`가 호출됩니다. 팀은 경로만 계산합니다. 움직이거나 문을 열지 않습니다. 실행하려면 NewMoveXY/MoveXYZ를 사용하고 자체 결과를 확인하세요. 검색은 인접한 이동을 동일한 비용으로 고려하여 장애물을 피합니다. 상수 맵에서는 단계 수가 가장 적은 경로를 찾습니다. 고객의 대각선 높이와 한계를 포함하여 각 갈비뼈의 실제 개방성을 확인합니다. 열린 노드는 4096 이하, 4096 단계 이하입니다. 길고 복잡한 경로가 있더라도 작업 제한으로 인해 빈 배열이 생성될 수 있습니다. 긴 경로를 여러 섹션으로 나눕니다. 클라이언트에서 계산은 노드 간 약 1ms의 예산 확인을 통해 최대 32 노드 부분으로 나뉩니다. 취소는 서빙 사이에 확인됩니다. 카드 읽기는 게임 스레드에 남아 있습니다. 고정된 개별 디스크 읽기 시간을 약속하는 것은 아닙니다. 확인 후 지도가 변경될 수 있습니다. 캐릭터가 움직이고, 문이 닫히고, 서버가 상황을 수정합니다. 결과 배열은 서버 확인이 아닌 사용 가능한 로컬 데이터에 대한 계획입니다. SetBadLocation는 ​​셀을 제외하고, SetBadObject는 로드된 적합한 월드 객체 주변 영역을 제외합니다. 요청 당시 runtime 목록의 스냅샷이 사용됩니다. 다른 출시의 금지 사항은 상속되지 않습니다. 시작 셀은 대기 상태인지 확인되지 않습니다. 호출 코드에 의해 지정됩니다. 벽 내부의 임의 Z를 유효한 시작 위치로 사용할 수 없습니다. 현재 카드, 소스 X/Y/Z 및 대상 Z는 캐릭터에서 가져옵니다. 공차 Z=255. 추가 필터 mobiles/statics 및 4인수 형식의 닫힌 문의 해상도는 없습니다.

```csharp
case "getpatharray":
                    return BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self),
                        Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3), 255, Arg(2) != 0, false);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. BuildPortablePath

`BuildPortablePath` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `GetX`, `GetY`, `GetZ`가 호출됩니다.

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

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `BuildPortablePath`.

#### 3. BuildPortablePath

`BuildPortablePath` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 오류 분기에서는 NativeSubrutineException가 발생합니다. 조건은 코드에 제공됩니다.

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

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `BuildPortablePath`.

#### 4. BuildPortablePath

`BuildPortablePath` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `GetMobiles`, `GetX`, `GetY`, `HasDoorAt`, `GetStaticTiles`, `CheckWorldStep`, `Wait`가 호출됩니다. `BadLocations`, `BadObjects`, `MoveThroughCorner`, `MoveBetweenTwoCorners`의 상태를 읽거나 변경합니다.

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

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `BuildPortablePath`.

#### 5. GetX

`GetX` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetX`.

#### 6. GetY

`GetY` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetY`.

#### 7. GetZ

`GetZ` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetZ`.

#### 8. GetMobiles

`GetMobiles` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int[] GetMobiles() => Invoke(() => _world.Mobiles.Values
            .Where(mobile => !mobile.IsDestroyed)
            .Select(mobile => (int)mobile.Serial).ToArray());
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetMobiles`.

#### 9. HasDoorAt

`HasDoorAt` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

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

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `HasDoorAt`.

#### 10. GetStaticTiles

`GetStaticTiles` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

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

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetStaticTiles`.

#### 11. CheckWorldStep

`CheckWorldStep` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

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

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `CheckWorldStep`.

#### 12. Wait

`Wait` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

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

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Wait`.

외부 명령의 결과는 `[x,y,z]` 레코드의 Array이고 각 필드는 Integer입니다. 외부 배열의 `[0]`가 시작점입니다. 마지막 항목은 지정된 목표 허용오차 내에 있습니다. 단계 수는 비어 있지 않은 배열의 경우에만 GetArrayLength(path)-1와 같습니다. 빈 `[]` 배열은 유효한 전체 경로를 얻지 못했음을 의미합니다(도달할 수 없는 대상/맵, 제한 사항 또는 검색 제한). 시작점이 이미 적합한 경우 하나의 레코드가 반환되고 단계 수는 0입니다. 부분 경로는 반환되지 않습니다.


## 예제

### 걸음 수를 알아보세요.

```vb
# 걸음 수를 알아보세요.
#
# 이동을 수행하지 않고 캐릭터의 현재 위치에서 X/Y까지의 경로를 반환합니다.
#
# `[x,y,z]` 레코드의 Array, 각 필드는 Integer입니다. 외부 배열의 `[0]`가 시작점입니다. 마지막 항목은 지정된 목표 허용오차 내에 있습니다. 단계
# 수는 비어 있지 않은 배열의 경우에만 GetArrayLength(path)-1와 같습니다. 빈 `[]` 배열은 유효한 전체 경로를 얻지 못했음을 의미합니다(도달할 수
# 없는 대상/맵, 제한 사항 또는 검색 제한). 시작점이 이미 적합한 경우 하나의 레코드가 반환되고 단계 수는 0입니다. 부분 경로는 반환되지 않습니다.

SUB Main()
    # Xdst - 동쪽에 5개 셀; Ydst 이전; Optimized=TRUE; Accuracy=0.
    # count에는 시작점이 포함됩니다. 1의 빼기는 비어 있지 않은 배열을 확인한 후에만 수행됩니다.

    # Xdst - 동쪽에 5개 셀; Ydst 이전; Optimized=TRUE; Accuracy=0.
    VAR path = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), TRUE, 0)
    VAR count = GetArrayLength(path)
    IF count > 0 THEN
        UO.Print('Steps: ' + STR(count - 1))
    ELSE
        UO.Print('Complete path is unavailable')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Xdst - 동쪽에 5개 셀; Ydst 이전; Optimized=TRUE; Accuracy=0.
- count에는 시작점이 포함됩니다. 1의 빼기는 비어 있지 않은 배열을 확인한 후에만 수행됩니다.

### 경로 좌표 열거

```vb
# 경로 좌표 열거
#
# 이동을 수행하지 않고 캐릭터의 현재 위치에서 X/Y까지의 경로를 반환합니다.
#
# `[x,y,z]` 레코드의 Array, 각 필드는 Integer입니다. 외부 배열의 `[0]`가 시작점입니다. 마지막 항목은 지정된 목표 허용오차 내에 있습니다. 단계
# 수는 비어 있지 않은 배열의 경우에만 GetArrayLength(path)-1와 같습니다. 빈 `[]` 배열은 유효한 전체 경로를 얻지 못했음을 의미합니다(도달할 수
# 없는 대상/맵, 제한 사항 또는 검색 제한). 시작점이 이미 적합한 경우 하나의 레코드가 반환되고 단계 수는 0입니다. 부분 경로는 반환되지 않습니다.

SUB Main()
    # 대상 1445/1690; Optimized=FALSE는 대각선을 제외합니다. Accuracy=1는 공차 사각형에서 가장 가까운 셀을 확인합니다.
    # point[0]/[1]/[2] - X/Y/Z. 이것은 graphic, serial 또는 표면 유형이 아닙니다.

    # 대상 1445/1690; Optimized=FALSE는 대각선을 제외합니다. Accuracy=1는 공차 사각형에서 가장 가까운 셀을 확인합니다.
    VAR path = UO.GetPathArray(1445, 1690, FALSE, 1)
    VAR i = 0
    WHILE i < GetArrayLength(path)
        VAR point = path[i]
        UO.Print(STR(point[0]) + ',' + STR(point[1]) + ',' + STR(point[2]))
        i = i + 1
    WEND
END SUB
```

**매개변수 및 실행 설명:**

- 대상 1445/1690; Optimized=FALSE는 대각선을 제외합니다. Accuracy=1는 공차 사각형에서 가장 가까운 셀을 확인합니다.
- point[0]/[1]/[2] - X/Y/Z. 이것은 graphic, serial 또는 표면 유형이 아닙니다.

### 개별 이동 명령 전 경로 확인

```vb
# 개별 이동 명령 전 경로 확인
#
# 이동을 수행하지 않고 캐릭터의 현재 위치에서 X/Y까지의 경로를 반환합니다.
#
# `[x,y,z]` 레코드의 Array, 각 필드는 Integer입니다. 외부 배열의 `[0]`가 시작점입니다. 마지막 항목은 지정된 목표 허용오차 내에 있습니다. 단계
# 수는 비어 있지 않은 배열의 경우에만 GetArrayLength(path)-1와 같습니다. 빈 `[]` 배열은 유효한 전체 경로를 얻지 못했음을 의미합니다(도달할 수
# 없는 대상/맵, 제한 사항 또는 검색 제한). 시작점이 이미 적합한 경우 하나의 레코드가 반환되고 단계 수는 0입니다. 부분 경로는 반환되지 않습니다.

SUB Main()
    # 첫 번째 팀은 경로만 계산합니다. 두 번째는 움직임을 다시 확인/실행합니다(callback=0, timeout=5000).
    # 그냥 가야한다면 예비 GetPathArray는 선택 사항이며 작업을 추가합니다.

    # 첫 번째 팀은 경로만 계산합니다. 두 번째는 움직임을 다시 확인/실행합니다(callback=0, timeout=5000).
    VAR x = UO.GetX() + 3
    VAR y = UO.GetY()
    VAR path = UO.GetPathArray(x, y, TRUE, 0)
    IF GetArrayLength(path) > 0 THEN
        VAR ok = UO.NewMoveXY(x, y, TRUE, 0, FALSE, 0, 5000)
        UO.Print('Movement result: ' + STR(ok))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 첫 번째 팀은 경로만 계산합니다. 두 번째는 움직임을 다시 확인/실행합니다(callback=0, timeout=5000).
- 그냥 가야한다면 예비 GetPathArray는 선택 사항이며 작업을 추가합니다.

---

[ru](API-UO-GetPathArray) · [en](API-UO-GetPathArray-en) · [uk](API-UO-GetPathArray-uk) · [de](API-UO-GetPathArray-de) · [fr](API-UO-GetPathArray-fr) · [it](API-UO-GetPathArray-it) · [es](API-UO-GetPathArray-es) · [zh-tw](API-UO-GetPathArray-zh-tw) · [ja](API-UO-GetPathArray-ja) · [ko](API-UO-GetPathArray-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
