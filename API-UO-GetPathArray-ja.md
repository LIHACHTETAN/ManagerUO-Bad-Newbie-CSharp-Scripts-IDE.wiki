# UO.GetPathArray

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

移動を実行せずに、キャラクターの現在位置から X/Y までのパスを返します。

## 正確な構文

```text
UO.GetPathArray(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any) -> Any
```

## パラメーター

- `Xdst` — 目的地のワールド座標 X、0..65535。これは serial ではなく、ガンプ内のポジションでもありません。
- `x` — 目的地のワールド座標 X、0..65535。これは serial ではなく、ガンプ内のポジションでもありません。
- `Ydst` — 目的地のワールド座標 Y、0..65535。
- `y` — 目的地のワールド座標 Y、0..65535。
- `Optimized` — TRUE では斜めの遷移が可能です。 FALSE は、互換性のある形状で 4 つの直線方向を残します。 MoveXYにおけるOptimizedの意味とは異なります。
- `Accuracy` — セル内の X および Y の許容値: 両方の偏差がその範囲内に収まる必要があります。値は 0..20 の範囲に制限されます。 0 には正確な X/Y が必要です。

## 戻り値

`[x,y,z]` レコードの Array、各フィールドは Integer です。外側の配列の `[0]` が開始点です。最後のエントリは、指定されたターゲット許容値内にあります。ステップ数は、空でない配列の場合のみ GetArrayLength(path)-1 と等しくなります。空の `[]` 配列は、完全な有効なパスが取得されなかったことを意味します (到達不能なターゲット/マップ、制限または検索制限)。開始点がすでに適切である場合、1 つのレコードが返され、ステップ数は 0 になります。部分パスは返されません。

## 動作

- チームはルートを計算するだけです。動き始めたり、ドアが開いたりすることはありません。実行にはNewMoveXY/MoveXYZを使用し、自身の結果を確認してください。
- 探索では、隣接する移動が等しいコストであるとみなして障害物を回避します。一定のマップ上で、ステップ数が最小のパスが検索されます。クライアントの対角線の高さと制限を含め、各肋骨の実際の開通性がチェックされます。
- 開いたノードは 4096 を超えず、ステップも 4096 を超えてはなりません。長く複雑なパスがある場合でも、作業制限により空の配列が作成される可能性があります。長いルートをセクションに分割します。
- クライアントでは、計算は最大 32 ノードの部分に分割され、ノード間で約 1 ミリ秒のバジェット チェックが行われます。キャンセルはサービングの間にチェックされます。カードの読み取りはゲーム スレッドに残ります。個々のディスクの固定読み取り時間を保証するものではありません。
- 検証後にマップが変更される場合があります。キャラクターが移動したり、ドアが閉まり、サーバーが状況を修正したりします。結果として得られる配列は、使用可能なローカル データの計画であり、サーバーの確認ではありません。
- SetBadLocation はセルを除外し、SetBadObject は適切なロードされたワールド オブジェクトの周囲の領域を除外します。リクエスト時の runtime リストのスナップショットが使用されます。別の起動からの禁止は継承されません。開始セルが立っているかどうかはチェックされません。開始セルは呼び出しコードによって指定されます。壁内の任意の Z を有効な開始位置として使用することはできません。
- 現在のカード、ソース X/Y/Z およびターゲット Z はキャラクターから取得されます。公差 Z=255。追加のフィルター mobiles/statics や、4 つの引数形式でのクローズド ドアの解決はありません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

移動を実行せずに、キャラクターの現在位置から X/Y までのパスを返します。この段階では、`GetX`、`GetY`、`GetZ` が呼び出されます。チームはルートを計算するだけです。動き始めたり、ドアが開いたりすることはありません。実行にはNewMoveXY/MoveXYZを使用し、自身の結果を確認してください。探索では、隣接する移動が等しいコストであるとみなして障害物を回避します。一定のマップ上で、ステップ数が最小のパスが検索されます。クライアントの対角線の高さと制限を含め、各肋骨の実際の開通性がチェックされます。開いたノードは 4096 を超えず、ステップも 4096 を超えません。長く複雑なパスがある場合でも、作業制限により空の配列が作成される可能性があります。長いルートをセクションに分割します。クライアントでは、計算は最大 32 ノードの部分に分割され、ノード間で約 1 ミリ秒のバジェット チェックが行われます。キャンセルはサービングの間にチェックされます。カードの読み取りはゲーム スレッドに残ります。個々のディスクの固定読み取り時間を保証するものではありません。検証後にマップが変更される場合があります。キャラクターが移動したり、ドアが閉まり、サーバーが状況を修正したりします。結果として得られる配列は、使用可能なローカル データの計画であり、サーバーの確認ではありません。 SetBadLocation はセルを除外し、SetBadObject は適切なロードされたワールド オブジェクトの周囲の領域を除外します。リクエスト時の runtime リストのスナップショットが使用されます。別の起動からの禁止は継承されません。開始セルが立っているかどうかはチェックされません。開始セルは呼び出しコードによって指定されます。壁内の任意の Z を有効な開始位置として使用することはできません。現在のカード、ソース X/Y/Z およびターゲット Z はキャラクターから取得されます。公差 Z=255。追加のフィルター mobiles/statics や、4 つの引数形式でのクローズド ドアの解決はありません。

```csharp
case "getpatharray":
                    return BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self),
                        Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3), 255, Arg(2) != 0, false);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. BuildPortablePath

`BuildPortablePath` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階では、`GetX`、`GetY`、`GetZ` が呼び出されます。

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

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `BuildPortablePath`.

#### 3. BuildPortablePath

`BuildPortablePath` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。エラー分岐は NativeSubrutineException をスローします: 条件はコードで指定されます。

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

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `BuildPortablePath`.

#### 4. BuildPortablePath

`BuildPortablePath` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階では、`GetMobiles`、`GetX`、`GetY`、`HasDoorAt`、`GetStaticTiles`、`CheckWorldStep`、`Wait`と呼ばれます。 `BadLocations`、`BadObjects`、`MoveThroughCorner`、`MoveBetweenTwoCorners`のステータスを読み取りまたは変更します。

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

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `BuildPortablePath`.

#### 5. GetX

`GetX` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetX`.

#### 6. GetY

`GetY` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetY`.

#### 7. GetZ

`GetZ` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetZ`.

#### 8. GetMobiles

`GetMobiles` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int[] GetMobiles() => Invoke(() => _world.Mobiles.Values
            .Where(mobile => !mobile.IsDestroyed)
            .Select(mobile => (int)mobile.Serial).ToArray());
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetMobiles`.

#### 9. HasDoorAt

`HasDoorAt` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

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

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `HasDoorAt`.

#### 10. GetStaticTiles

`GetStaticTiles` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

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

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetStaticTiles`.

#### 11. CheckWorldStep

`CheckWorldStep` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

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

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `CheckWorldStep`.

#### 12. Wait

`Wait` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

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

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Wait`.

外部コマンドの結果は、レコード `[x,y,z]` からの Array で、各フィールドは Integer です。外側の配列の `[0]` が開始点です。最後のエントリは、指定されたターゲット許容値内にあります。ステップ数は、空でない配列の場合のみ GetArrayLength(path)-1 と等しくなります。空の `[]` 配列は、完全な有効なパスが取得されなかったことを意味します (到達不能なターゲット/マップ、制限または検索制限)。開始点がすでに適切である場合、1 つのレコードが返され、ステップ数は 0 になります。部分パスは返されません。


## 使用例

### 歩数を調べてみる

```vb
# 歩数を調べてみる
#
# 移動を実行せずに、キャラクターの現在位置から X/Y までのパスを返します。
#
# `[x,y,z]` レコードの Array、各フィールドは Integer です。外側の配列の `[0]`
# が開始点です。最後のエントリは、指定されたターゲット許容値内にあります。ステップ数は、空でない配列の場合のみ GetArrayLength(path)-1 と等しくなります。空の `[]`
# 配列は、完全な有効なパスが取得されなかったことを意味します (到達不能なターゲット/マップ、制限または検索制限)。開始点がすでに適切である場合、1 つのレコードが返され、ステップ数は 0
# になります。部分パスは返されません。

SUB Main()
    # Xdst - 東に 5 セル。 Ydst前。 Optimized=TRUE; Accuracy=0。
    # count には開始点が含まれます。 1 の減算は、空でない配列をチェックした後にのみ実行されます。

    # Xdst - 東に 5 セル。 Ydst前。 Optimized=TRUE; Accuracy=0。
    VAR path = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), TRUE, 0)
    VAR count = GetArrayLength(path)
    IF count > 0 THEN
        UO.Print('Steps: ' + STR(count - 1))
    ELSE
        UO.Print('Complete path is unavailable')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Xdst - 東に 5 セル。 Ydst前。 Optimized=TRUE; Accuracy=0。
- count には開始点が含まれます。 1 の減算は、空でない配列をチェックした後にのみ実行されます。

### ルート座標を列挙する

```vb
# ルート座標を列挙する
#
# 移動を実行せずに、キャラクターの現在位置から X/Y までのパスを返します。
#
# `[x,y,z]` レコードの Array、各フィールドは Integer です。外側の配列の `[0]`
# が開始点です。最後のエントリは、指定されたターゲット許容値内にあります。ステップ数は、空でない配列の場合のみ GetArrayLength(path)-1 と等しくなります。空の `[]`
# 配列は、完全な有効なパスが取得されなかったことを意味します (到達不能なターゲット/マップ、制限または検索制限)。開始点がすでに適切である場合、1 つのレコードが返され、ステップ数は 0
# になります。部分パスは返されません。

SUB Main()
    # ターゲット 1445/1690; Optimized=FALSE は対角線を除外します。 Accuracy=1 は、公差平方内の最も近いセルを解決します。
    # point[0]/[1]/[2] - X/Y/Z。 graphic、serial、サーフェスタイプではありません。

    # ターゲット 1445/1690; Optimized=FALSE は対角線を除外します。 Accuracy=1 は、公差平方内の最も近いセルを解決します。
    VAR path = UO.GetPathArray(1445, 1690, FALSE, 1)
    VAR i = 0
    WHILE i < GetArrayLength(path)
        VAR point = path[i]
        UO.Print(STR(point[0]) + ',' + STR(point[1]) + ',' + STR(point[2]))
        i = i + 1
    WEND
END SUB
```

**パラメーターと実行の説明:**

- ターゲット 1445/1690; Optimized=FALSE は対角線を除外します。 Accuracy=1 は、公差平方内の最も近いセルを解決します。
- point[0]/[1]/[2] - X/Y/Z。 graphic、serial、サーフェスタイプではありません。

### 個々の移動コマンドの前にパスを確認する

```vb
# 個々の移動コマンドの前にパスを確認する
#
# 移動を実行せずに、キャラクターの現在位置から X/Y までのパスを返します。
#
# `[x,y,z]` レコードの Array、各フィールドは Integer です。外側の配列の `[0]`
# が開始点です。最後のエントリは、指定されたターゲット許容値内にあります。ステップ数は、空でない配列の場合のみ GetArrayLength(path)-1 と等しくなります。空の `[]`
# 配列は、完全な有効なパスが取得されなかったことを意味します (到達不能なターゲット/マップ、制限または検索制限)。開始点がすでに適切である場合、1 つのレコードが返され、ステップ数は 0
# になります。部分パスは返されません。

SUB Main()
    # 最初のチームはパスのみをカウントします。 2 つ目は、動作を再度確認/実行します (callback=0、timeout=5000)。
    # 単に行く必要がある場合は、予備の GetPathArray はオプションであり、作業が追加されます。

    # 最初のチームはパスのみをカウントします。 2 つ目は、動作を再度確認/実行します (callback=0、timeout=5000)。
    VAR x = UO.GetX() + 3
    VAR y = UO.GetY()
    VAR path = UO.GetPathArray(x, y, TRUE, 0)
    IF GetArrayLength(path) > 0 THEN
        VAR ok = UO.NewMoveXY(x, y, TRUE, 0, FALSE, 0, 5000)
        UO.Print('Movement result: ' + STR(ok))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 最初のチームはパスのみをカウントします。 2 つ目は、動作を再度確認/実行します (callback=0、timeout=5000)。
- 単に行く必要がある場合は、予備の GetPathArray はオプションであり、作業が追加されます。

---

[ru](API-UO-GetPathArray) · [en](API-UO-GetPathArray-en) · [uk](API-UO-GetPathArray-uk) · [de](API-UO-GetPathArray-de) · [fr](API-UO-GetPathArray-fr) · [it](API-UO-GetPathArray-it) · [es](API-UO-GetPathArray-es) · [zh-tw](API-UO-GetPathArray-zh-tw) · [ja](API-UO-GetPathArray-ja) · [ko](API-UO-GetPathArray-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
