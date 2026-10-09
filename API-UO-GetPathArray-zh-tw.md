# UO.GetPathArray

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

返回從角色目前位置到 X/Y 的路徑，而不執行移動。

## 完整語法

```text
UO.GetPathArray(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any) -> Any
```

## 參數

- `Xdst` — 目的地世界座標 X、0..65535。這不是 serial 也不是阿甘內的位置。
- `x` — 目的地世界座標 X、0..65535。這不是 serial 也不是阿甘內的位置。
- `Ydst` — 目的地世界座標 Y、0..65535。
- `y` — 目的地世界座標 Y、0..65535。
- `Optimized` — TRUE 允許對角線過渡；FALSE 在這個相容的形狀中留下了四個直線方向。這與MoveXY中Optimized的意思不同。
- `Accuracy` — 單元格中 X 和 Y 的公差：兩個偏差都必須在其範圍內。值限制在 0..20範圍內；0 需要精確的 X/Y。

## 傳回值

Array來自`[x,y,z]`記錄，每個欄位是Integer。外層數組的`[0]`為起點；最後一個條目在指定的目標容差範圍內。僅對於非空數組，步數等於 GetArrayLength(path)-1。空的 `[]` 陣列意味著未獲得完整的有效路徑（無法到達的目標/地圖、限製或搜尋限制）。如果起點已經合適，則傳回一筆記錄，步數為0。不返回部分路徑。

## 行為

- 團隊只計算路線；它不會開始移動或打開門。使用 NewMoveXY/MoveXYZ 執行並檢查它們自己的結果。
- 搜尋透過考慮相鄰移動具有相同的成本來避免障礙；在恆定地圖上，尋找步數最少的路徑。檢查每根肋骨的實際通暢情況，包括客戶對角線的高度和限制。
- 開啟的節點不超過 4096，步數不超過 4096。即使路徑又長又複雜，工作限制也可能導致陣列為空；將長路線分成幾段。
- 在客戶端中，計算被分割成最多 32 節點的部分，節點之間的預算檢查約為 1 毫秒。兩次服務之間會檢查取消情況。讀取卡片仍保留在遊戲線程中；它不承諾固定的單一磁碟讀取時間。
- 驗證後地圖可能會發生變化：角色移動、門關閉、伺服器修正情況。產生的陣列是可用本地資料的計劃，而不是伺服器確認。
- SetBadLocation 排除單元格，SetBadObject 排除適當載入的世界物件周圍的區域。使用請求時您的 runtime 清單的快照；其他發射的禁令不會被繼承。不檢查起始單元格的狀態：它由呼叫程式碼指定。您不能使用牆內的任一 Z 作為有效的起始位置。
- 目前卡、來源X/Y/Z和目標Z取自角色。公差Z=255。沒有附加過濾器 mobiles/statics 和四參數形式的閉門解析。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

返回從角色目前位置到 X/Y 的路徑，而不執行移動。此階段呼叫`GetX`、`GetY`、`GetZ`。團隊只計算路線；它不會開始移動或打開門。使用 NewMoveXY/MoveXYZ 執行並檢查它們自己的結果。搜尋透過考慮相鄰移動具有相同的成本來避免障礙；在恆定地圖上，尋找步數最少的路徑。檢查每根肋骨的實際通暢情況，包括客戶對角線的高度和限制。開啟的節點不超過 4096，步數不超過 4096。即使路徑又長又複雜，工作限制也可能導致陣列為空；將長路線分成幾段。在客戶端中，計算被劃分為最多 32 節點的部分，節點之間的預算檢查約為 1 毫秒。兩次服務之間會檢查取消情況。讀取卡片仍保留在遊戲線程中；它不承諾固定的單一磁碟讀取時間。驗證後地圖可能會發生變化：角色移動、門關閉、伺服器修正情況。產生的陣列是可用本地資料的計劃，而不是伺服器確認。 SetBadLocation 排除單元格，SetBadObject 排除適當載入的世界物件周圍的區域。使用請求時您的 runtime 清單的快照；其他發射的禁令不會被繼承。不檢查起始單元格的狀態：它由呼叫程式碼指定。您不能使用牆內的任一 Z 作為有效的起始位置。目前卡、來源X/Y/Z和目標Z取自角色。公差Z=255。沒有附加過濾器 mobiles/statics 和四參數形式的閉門解析。

```csharp
case "getpatharray":
                    return BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self),
                        Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3), 255, Arg(2) != 0, false);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. BuildPortablePath

`BuildPortablePath` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段呼叫`GetX`、`GetY`、`GetZ`。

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

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `BuildPortablePath`.

#### 3. BuildPortablePath

`BuildPortablePath` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。錯誤分支拋出 NativeSubrutineException：程式碼中給出了條件。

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

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `BuildPortablePath`.

#### 4. BuildPortablePath

`BuildPortablePath` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段調用`GetMobiles`、`GetX`、`GetY`、`HasDoorAt`、`GetStaticTiles`、`CheckWorldStep`、`Wait`。 `BadLocations`、`BadObjects`、`MoveThroughCorner`、`MoveBetweenTwoCorners` 的狀態被讀取或更改。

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

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `BuildPortablePath`.

#### 5. GetX

`GetX` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetX`.

#### 6. GetY

`GetY` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetY`.

#### 7. GetZ

`GetZ` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetZ`.

#### 8. GetMobiles

`GetMobiles` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int[] GetMobiles() => Invoke(() => _world.Mobiles.Values
            .Where(mobile => !mobile.IsDestroyed)
            .Select(mobile => (int)mobile.Serial).ToArray());
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetMobiles`.

#### 9. HasDoorAt

`HasDoorAt` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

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

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `HasDoorAt`.

#### 10. GetStaticTiles

`GetStaticTiles` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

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

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetStaticTiles`.

#### 11. CheckWorldStep

`CheckWorldStep` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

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

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `CheckWorldStep`.

#### 12. Wait

`Wait` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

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

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Wait`.

外部指令的結果是`[x,y,z]`記錄中的Array，每個欄位是Integer。外層數組的`[0]`為起點；最後一個條目在指定的目標容差範圍內。僅對於非空數組，步數等於 GetArrayLength(path)-1。空的 `[]` 陣列意味著未獲得完整的有效路徑（無法到達的目標/地圖、限製或搜尋限制）。如果起點已經合適，則傳回一筆記錄，步數為0。不返回部分路徑。


## 範例

### 找出步數

```vb
# 找出步數
#
# 返回從角色目前位置到 X/Y 的路徑，而不執行移動。
#
# Array來自`[x,y,z]`記錄，每個欄位是Integer。外層數組的`[0]`為起點；最後一個條目在指定的目標容差範圍內。僅對於非空數組，步數等於
# GetArrayLength(path)-1。空的 `[]`
# 陣列意味著未獲得完整的有效路徑（無法到達的目標/地圖、限製或搜尋限制）。如果起點已經合適，則傳回一筆記錄，步數為0。不返回部分路徑。

SUB Main()
    # Xdst - 東邊五個單元； Ydst 前者； Optimized=TRUE; Accuracy=0。
    # count 包括起點。僅在檢查非空數組後才執行 1 的減法。

    # Xdst - 東邊五個單元； Ydst 前者； Optimized=TRUE; Accuracy=0。
    VAR path = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), TRUE, 0)
    VAR count = GetArrayLength(path)
    IF count > 0 THEN
        UO.Print('Steps: ' + STR(count - 1))
    ELSE
        UO.Print('Complete path is unavailable')
    END IF
END SUB
```

**參數與執行說明:**

- Xdst - 東邊五個單元； Ydst 前者； Optimized=TRUE; Accuracy=0。
- count 包括起點。僅在檢查非空數組後才執行 1 的減法。

### 列舉路線座標

```vb
# 列舉路線座標
#
# 返回從角色目前位置到 X/Y 的路徑，而不執行移動。
#
# Array來自`[x,y,z]`記錄，每個欄位是Integer。外層數組的`[0]`為起點；最後一個條目在指定的目標容差範圍內。僅對於非空數組，步數等於
# GetArrayLength(path)-1。空的 `[]`
# 陣列意味著未獲得完整的有效路徑（無法到達的目標/地圖、限製或搜尋限制）。如果起點已經合適，則傳回一筆記錄，步數為0。不返回部分路徑。

SUB Main()
    # 目標 1445/1690;Optimized=FALSE 不包括對角線；Accuracy=1 解析公差平方中最近的單元格。
    # point[0]/[1]/[2] - X/Y/Z。這不是 graphic、serial 或表面類型。

    # 目標 1445/1690;Optimized=FALSE 不包括對角線；Accuracy=1 解析公差平方中最近的單元格。
    VAR path = UO.GetPathArray(1445, 1690, FALSE, 1)
    VAR i = 0
    WHILE i < GetArrayLength(path)
        VAR point = path[i]
        UO.Print(STR(point[0]) + ',' + STR(point[1]) + ',' + STR(point[2]))
        i = i + 1
    WEND
END SUB
```

**參數與執行說明:**

- 目標 1445/1690;Optimized=FALSE 不包括對角線；Accuracy=1 解析公差平方中最近的單元格。
- point[0]/[1]/[2] - X/Y/Z。這不是 graphic、serial 或表面類型。

### 在單獨的移動命令之前檢查路徑

```vb
# 在單獨的移動命令之前檢查路徑
#
# 返回從角色目前位置到 X/Y 的路徑，而不執行移動。
#
# Array來自`[x,y,z]`記錄，每個欄位是Integer。外層數組的`[0]`為起點；最後一個條目在指定的目標容差範圍內。僅對於非空數組，步數等於
# GetArrayLength(path)-1。空的 `[]`
# 陣列意味著未獲得完整的有效路徑（無法到達的目標/地圖、限製或搜尋限制）。如果起點已經合適，則傳回一筆記錄，步數為0。不返回部分路徑。

SUB Main()
    # 第一隊只計算路徑。第二個再次檢查/執行運動，callback=0，timeout=5000。
    # 如果只是需要走，初步的GetPathArray是可選的，增加了工作量。

    # 第一隊只計算路徑。第二個再次檢查/執行運動，callback=0，timeout=5000。
    VAR x = UO.GetX() + 3
    VAR y = UO.GetY()
    VAR path = UO.GetPathArray(x, y, TRUE, 0)
    IF GetArrayLength(path) > 0 THEN
        VAR ok = UO.NewMoveXY(x, y, TRUE, 0, FALSE, 0, 5000)
        UO.Print('Movement result: ' + STR(ok))
    END IF
END SUB
```

**參數與執行說明:**

- 第一隊只計算路徑。第二個再次檢查/執行運動，callback=0，timeout=5000。
- 如果只是需要走，初步的GetPathArray是可選的，增加了工作量。

---

[ru](API-UO-GetPathArray) · [en](API-UO-GetPathArray-en) · [uk](API-UO-GetPathArray-uk) · [de](API-UO-GetPathArray-de) · [fr](API-UO-GetPathArray-fr) · [it](API-UO-GetPathArray-it) · [es](API-UO-GetPathArray-es) · [zh-tw](API-UO-GetPathArray-zh-tw) · [ja](API-UO-GetPathArray-ja) · [ko](API-UO-GetPathArray-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
