# UO.CheckLOS

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

CheckPortableLineOfSight を介して、2 つのマップ ポイント間のラインのローカル通過可能性をチェックします。

## 正確な構文

```text
UO.CheckLOS(Xfrom:Any, Yfrom:Any, Zfrom:Any, Xto:Any, Yto:Any, Zto:Any, WorldNum:Any) -> Any
```

## パラメーター

- `Xfrom` — 元の X: 0..65535。
- `Yfrom` — 元の Y: 0..65535。
- `Zfrom` — オリジナルのZ、Integer。
- `Xto` — 最終 X: 0..65535。
- `Yto` — 最終 Y: 0..65535。
- `Zto` — 最終的なZ、Integer。
- `WorldNum` — 0..255. 長さがゼロでない射線は、現在の _world.Map/World.Map だけを読みます。CheckWorldStep は WorldNum == _world.MapIndex と生存中の Player.Pathfinder を必要とし、他の facet は読み込み・問い合わせしません。地図・プレイヤー・pathfinder 不在や不可のステップは 0。X/Y が同じならセルループを省略し、X/Y が 0..65535、WorldNum が 0..255、abs(Zfrom-Zto)<=20 なら、地図不在や別地図番号でも 1 です。幾何や到達可能性の証明ではありません。サーバーの LOS 判断ではなくローカル検査です。

## 戻り値

Integer 1 - ローカルビームは X/Y に到達し、最終的な高さは Zto と 20 以下の差です。 0 - 無効な座標、障害物、またはチェック制限。

## 動作

- ビームは、Bresenham アルゴリズム (最大 4096 ステップ) を使用して移動します。各セルでは、BadLocations、CheckWorldStep、および返された高さが考慮されます。
- LosOptions != 0 の場合、CheckLosCell が追加で使用されます。ビット 0x100 は、対角線の両側の正方形をチェックします。ローカル ジオメトリ チェックでは、特定のサーバーの LOS ルールは検証されず、何も移動されません。
- 下位バイト（value & 0xFF）がアルゴリズム 1..4 を選び、その他は CheckLosCell で 3 を使います。1/2 は Wall と Impassable、3 は NoShoot も遮断します。4 は 0x200 のときだけ NoShoot を有効にし、0x400 のときだけ Window 障害物を無視します。0x100 は全アルゴリズムで斜めの各ステップの両側セルも検査します。value=0 は追加 CheckLosCell・対角検査を無効にしますが、BadLocations と CheckWorldStep は残ります。4+0x100+0x200+0x400 は custom と三つのフラグです。setter は元の Integer を保存し、正規化しません。
- 長さがゼロでない射線は、現在の _world.Map/World.Map だけを読みます。CheckWorldStep は WorldNum == _world.MapIndex と生存中の Player.Pathfinder を必要とし、他の facet は読み込み・問い合わせしません。地図・プレイヤー・pathfinder 不在や不可のステップは 0。X/Y が同じならセルループを省略し、X/Y が 0..65535、WorldNum が 0..255、abs(Zfrom-Zto)<=20 なら、地図不在や別地図番号でも 1 です。幾何や到達可能性の証明ではありません。サーバーの LOS 判断ではなくローカル検査です。
- CheckLosCell はセル内の読み込み済み Land/Static/Multi/Item を調べます。Impassable Land は abs(rayZ-land.Z)<=20 で遮断します。Static/Multi/Item のフラグは tile.Z-2 .. tile.Z+max(1,Height)+2 で適用し、custom で許可した Window は Wall/Impassable/NoShoot より先に除外します。X/Y は Bresenham、最大 4096 ステップです。Z は CheckWorldStep の表面結果を使い、Zto へ線形補間しません。終点の高さ許容差は 20 です。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

CheckPortableLineOfSight を介して、2 つのマップ ポイント間のラインのローカル通過可能性をチェックします。ビームは、Bresenham アルゴリズム、最大 4096 ステップを使用して移動します。各セルでは、BadLocations、CheckWorldStep、および返された高さが考慮されます。 LosOptions != 0 CheckLosCellを追加使用する場合ビット 0x100 は、対角線の両側のセルをチェックします。ローカル ジオメトリ チェックでは、特定のサーバーの LOS ルールは検証されず、何も移動されません。

```csharp
case "checklos": return new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. CheckPortableLineOfSight

`CheckPortableLineOfSight` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階では、`CheckWorldStep`、`CheckLosCell` が呼び出されます。 `BadLocations`、`LosOptions`のステータスを読み取りまたは変更します。

下位バイト（value & 0xFF）がアルゴリズム 1..4 を選び、その他は CheckLosCell で 3 を使います。1/2 は Wall と Impassable、3 は NoShoot も遮断します。4 は 0x200 のときだけ NoShoot を有効にし、0x400 のときだけ Window 障害物を無視します。0x100 は全アルゴリズムで斜めの各ステップの両側セルも検査します。value=0 は追加 CheckLosCell・対角検査を無効にしますが、BadLocations と CheckWorldStep は残ります。4+0x100+0x200+0x400 は custom と三つのフラグです。setter は元の Integer を保存し、正規化しません。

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

長さがゼロでない射線は、現在の _world.Map/World.Map だけを読みます。CheckWorldStep は WorldNum == _world.MapIndex と生存中の Player.Pathfinder を必要とし、他の facet は読み込み・問い合わせしません。地図・プレイヤー・pathfinder 不在や不可のステップは 0。X/Y が同じならセルループを省略し、X/Y が 0..65535、WorldNum が 0..255、abs(Zfrom-Zto)<=20 なら、地図不在や別地図番号でも 1 です。幾何や到達可能性の証明ではありません。サーバーの LOS 判断ではなくローカル検査です。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `CheckPortableLineOfSight`.

#### 3. CheckWorldStep

`CheckWorldStep` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

長さがゼロでない射線は、現在の _world.Map/World.Map だけを読みます。CheckWorldStep は WorldNum == _world.MapIndex と生存中の Player.Pathfinder を必要とし、他の facet は読み込み・問い合わせしません。地図・プレイヤー・pathfinder 不在や不可のステップは 0。X/Y が同じならセルループを省略し、X/Y が 0..65535、WorldNum が 0..255、abs(Zfrom-Zto)<=20 なら、地図不在や別地図番号でも 1 です。幾何や到達可能性の証明ではありません。サーバーの LOS 判断ではなくローカル検査です。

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

CheckLosCell はセル内の読み込み済み Land/Static/Multi/Item を調べます。Impassable Land は abs(rayZ-land.Z)<=20 で遮断します。Static/Multi/Item のフラグは tile.Z-2 .. tile.Z+max(1,Height)+2 で適用し、custom で許可した Window は Wall/Impassable/NoShoot より先に除外します。X/Y は Bresenham、最大 4096 ステップです。Z は CheckWorldStep の表面結果を使い、Zto へ線形補間しません。終点の高さ許容差は 20 です。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `CheckWorldStep`.

#### 4. CheckLosCell

`CheckLosCell` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

下位バイト（value & 0xFF）がアルゴリズム 1..4 を選び、その他は CheckLosCell で 3 を使います。1/2 は Wall と Impassable、3 は NoShoot も遮断します。4 は 0x200 のときだけ NoShoot を有効にし、0x400 のときだけ Window 障害物を無視します。0x100 は全アルゴリズムで斜めの各ステップの両側セルも検査します。value=0 は追加 CheckLosCell・対角検査を無効にしますが、BadLocations と CheckWorldStep は残ります。4+0x100+0x200+0x400 は custom と三つのフラグです。setter は元の Integer を保存し、正規化しません。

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

CheckLosCell はセル内の読み込み済み Land/Static/Multi/Item を調べます。Impassable Land は abs(rayZ-land.Z)<=20 で遮断します。Static/Multi/Item のフラグは tile.Z-2 .. tile.Z+max(1,Height)+2 で適用し、custom で許可した Window は Wall/Impassable/NoShoot より先に除外します。X/Y は Bresenham、最大 4096 ステップです。Z は CheckWorldStep の表面結果を使い、Zto へ線形補間しません。終点の高さ許容差は 20 です。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `CheckLosCell`.

外部コマンドの結果: Integer 1 - ローカル光線は X/Y に達し、最終的な高さは Zto と 20 以下の差です。 0 - 無効な座標、障害物、またはチェック制限。


## 使用例

### 現在のセル上の行

```vb
# 現在のセル上の行
#
# CheckPortableLineOfSight を介して、2 つのマップ ポイント間のラインのローカル通過可能性をチェックします。
#
# Integer 1 - ローカルビームは X/Y に到達し、最終的な高さは Zto と 20 以下の差です。 0 - 無効な座標、障害物、またはチェック制限。

SUB Main()
    # 有効な X/Y/map で同一のポイントが通過します。

    # 有効な X/Y/map で同一のポイントが通過します。
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR visible = UO.CheckLOS(x,y,z,x,y,z,UO.WorldNum())
    UO.Print(STR(visible))
END SUB
```

**パラメーターと実行の説明:**

- 有効な X/Y/map で同一のポイントが通過します。

### 隣接するセルを確認する

```vb
# 隣接するセルを確認する
#
# CheckPortableLineOfSight を介して、2 つのマップ ポイント間のラインのローカル通過可能性をチェックします。
#
# Integer 1 - ローカルビームは X/Y に到達し、最終的な高さは Zto と 20 以下の差です。 0 - 無効な座標、障害物、またはチェック制限。

SUB Main()
    # 隣接するセルの高さと透過率はローカル マップから読み取られます。

    # 隣接するセルの高さと透過率はローカル マップから読み取られます。
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR clear = UO.CheckLOS(x,y,z,x+1,y,z,UO.WorldNum())
    UO.Print(STR(clear))
END SUB
```

**パラメーターと実行の説明:**

- 隣接するセルの高さと透過率はローカル マップから読み取られます。

### 無効な座標

```vb
# 無効な座標
#
# CheckPortableLineOfSight を介して、2 つのマップ ポイント間のラインのローカル通過可能性をチェックします。
#
# Integer 1 - ローカルビームは X/Y に到達し、最終的な高さは Zto と 20 以下の差です。 0 - 無効な座標、障害物、またはチェック制限。

SUB Main()
    # 負の X は、マップを通過せずに 0 の結果で拒否されます。

    # 負の X は、マップを通過せずに 0 の結果で拒否されます。
    VAR clear = UO.CheckLOS(-1,0,0,0,0,0,0)
    UO.Print(STR(clear))
END SUB
```

**パラメーターと実行の説明:**

- 負の X は、マップを通過せずに 0 の結果で拒否されます。

---

[ru](API-UO-CheckLOS) · [en](API-UO-CheckLOS-en) · [uk](API-UO-CheckLOS-uk) · [de](API-UO-CheckLOS-de) · [fr](API-UO-CheckLOS-fr) · [it](API-UO-CheckLOS-it) · [es](API-UO-CheckLOS-es) · [zh-tw](API-UO-CheckLOS-zh-tw) · [ja](API-UO-CheckLOS-ja) · [ko](API-UO-CheckLOS-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
