# UO.CheckLOS

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

透過 CheckPortableLineOfSight 檢查兩個地圖點之間的線路的局部通過性。

## 完整語法

```text
UO.CheckLOS(Xfrom:Any, Yfrom:Any, Zfrom:Any, Xto:Any, Yto:Any, Zto:Any, WorldNum:Any) -> Any
```

## 參數

- `Xfrom` — 原版X：0..65535。
- `Yfrom` — 原版Y：0..65535。
- `Zfrom` — 原廠Z、Integer。
- `Xto` — 最終X：0..65535。
- `Yto` — 最終Y：0..65535。
- `Zto` — 最終Z，Integer。
- `WorldNum` — 0..255. 非零長度射線只讀取目前載入的 _world.Map/World.Map；CheckWorldStep 要求 WorldNum == _world.MapIndex 且 Player.Pathfinder 有效。不載入或查詢其他 facet；沒有地圖/角色/pathfinder 或無可用步驟時為 0。相同 X/Y 例外會略過整個格子迴圈：X/Y 在 0..65535、WorldNum 在 0..255、abs(Zfrom-Zto)<=20 時，即使沒載入地圖或指定其他地圖也傳回 1。這不證明幾何資料或可達性。結果是本機檢查，不是伺服器 LOS 決定。

## 傳回值

Integer 1——局部梁達到X/Y，最終高度與Zto相差不超過20；0 - 無效座標、障礙物或檢查限制。

## 行為

- 光束使用 Bresenham 演算法行進，最大步長為 4096。在每個像元上，都會考慮 BadLocations、CheckWorldStep 和返回的高度。
- 對於LosOptions != 0，額外使用CheckLosCell；位元 0x100 檢查對角線兩側的正方形。本機幾何檢查不會驗證特定伺服器的 LOS 規則，並且不會移動任何內容。
- 低位元組（value & 0xFF）選擇演算法 1..4；其他值在 CheckLosCell 使用演算法 3。1/2 阻擋 Wall 與 Impassable，3 也阻擋 NoShoot；4 僅在有 0x200 時啟用 NoShoot，僅在有 0x400 時略過 Window 障礙。0x100 對任何演算法都額外檢查每個斜向步驟的兩個側邊格。value=0 停用額外 CheckLosCell/斜向檢查，但保留 BadLocations 與 CheckWorldStep。例如 4+0x100+0x200+0x400 選擇 custom 及三個旗標；setter 儲存原始 Integer，不會正規化演算法。
- 非零長度射線只讀取目前載入的 _world.Map/World.Map；CheckWorldStep 要求 WorldNum == _world.MapIndex 且 Player.Pathfinder 有效。不載入或查詢其他 facet；沒有地圖/角色/pathfinder 或無可用步驟時為 0。相同 X/Y 例外會略過整個格子迴圈：X/Y 在 0..65535、WorldNum 在 0..255、abs(Zfrom-Zto)<=20 時，即使沒載入地圖或指定其他地圖也傳回 1。這不證明幾何資料或可達性。結果是本機檢查，不是伺服器 LOS 決定。
- CheckLosCell 檢查格子中已載入的 Land/Static/Multi/Item。abs(rayZ-land.Z)<=20 時，Impassable Land 阻擋。Static/Multi/Item 旗標僅在 tile.Z-2 .. tile.Z+max(1,Height)+2 高度範圍生效；custom 允許的 Window 會先略過 Wall/Impassable/NoShoot 判斷。X/Y 射線使用 Bresenham，最多 4096 步；Z 跟隨 CheckWorldStep 表面結果，不向 Zto 線性內插，終點高度容許差為 20。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

透過 CheckPortableLineOfSight 檢查兩個地圖點之間的線路的局部通過性。光束使用 Bresenham 演算法行進，最大步長為 4096。在每個像元上，都會考慮 BadLocations、CheckWorldStep 和返回的高度。當另外使用LosOptions != 0 CheckLosCell；位元 0x100 檢查對角線的兩側單元。本機幾何檢查不會驗證特定伺服器的 LOS 規則，並且不會移動任何內容。

```csharp
case "checklos": return new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. CheckPortableLineOfSight

`CheckPortableLineOfSight` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段呼叫`CheckWorldStep`、`CheckLosCell`。 `BadLocations`、`LosOptions` 的狀態被讀取或改變。

低位元組（value & 0xFF）選擇演算法 1..4；其他值在 CheckLosCell 使用演算法 3。1/2 阻擋 Wall 與 Impassable，3 也阻擋 NoShoot；4 僅在有 0x200 時啟用 NoShoot，僅在有 0x400 時略過 Window 障礙。0x100 對任何演算法都額外檢查每個斜向步驟的兩個側邊格。value=0 停用額外 CheckLosCell/斜向檢查，但保留 BadLocations 與 CheckWorldStep。例如 4+0x100+0x200+0x400 選擇 custom 及三個旗標；setter 儲存原始 Integer，不會正規化演算法。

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

非零長度射線只讀取目前載入的 _world.Map/World.Map；CheckWorldStep 要求 WorldNum == _world.MapIndex 且 Player.Pathfinder 有效。不載入或查詢其他 facet；沒有地圖/角色/pathfinder 或無可用步驟時為 0。相同 X/Y 例外會略過整個格子迴圈：X/Y 在 0..65535、WorldNum 在 0..255、abs(Zfrom-Zto)<=20 時，即使沒載入地圖或指定其他地圖也傳回 1。這不證明幾何資料或可達性。結果是本機檢查，不是伺服器 LOS 決定。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `CheckPortableLineOfSight`.

#### 3. CheckWorldStep

`CheckWorldStep` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

非零長度射線只讀取目前載入的 _world.Map/World.Map；CheckWorldStep 要求 WorldNum == _world.MapIndex 且 Player.Pathfinder 有效。不載入或查詢其他 facet；沒有地圖/角色/pathfinder 或無可用步驟時為 0。相同 X/Y 例外會略過整個格子迴圈：X/Y 在 0..65535、WorldNum 在 0..255、abs(Zfrom-Zto)<=20 時，即使沒載入地圖或指定其他地圖也傳回 1。這不證明幾何資料或可達性。結果是本機檢查，不是伺服器 LOS 決定。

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

CheckLosCell 檢查格子中已載入的 Land/Static/Multi/Item。abs(rayZ-land.Z)<=20 時，Impassable Land 阻擋。Static/Multi/Item 旗標僅在 tile.Z-2 .. tile.Z+max(1,Height)+2 高度範圍生效；custom 允許的 Window 會先略過 Wall/Impassable/NoShoot 判斷。X/Y 射線使用 Bresenham，最多 4096 步；Z 跟隨 CheckWorldStep 表面結果，不向 Zto 線性內插，終點高度容許差為 20。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `CheckWorldStep`.

#### 4. CheckLosCell

`CheckLosCell` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

低位元組（value & 0xFF）選擇演算法 1..4；其他值在 CheckLosCell 使用演算法 3。1/2 阻擋 Wall 與 Impassable，3 也阻擋 NoShoot；4 僅在有 0x200 時啟用 NoShoot，僅在有 0x400 時略過 Window 障礙。0x100 對任何演算法都額外檢查每個斜向步驟的兩個側邊格。value=0 停用額外 CheckLosCell/斜向檢查，但保留 BadLocations 與 CheckWorldStep。例如 4+0x100+0x200+0x400 選擇 custom 及三個旗標；setter 儲存原始 Integer，不會正規化演算法。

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

CheckLosCell 檢查格子中已載入的 Land/Static/Multi/Item。abs(rayZ-land.Z)<=20 時，Impassable Land 阻擋。Static/Multi/Item 旗標僅在 tile.Z-2 .. tile.Z+max(1,Height)+2 高度範圍生效；custom 允許的 Window 會先略過 Wall/Impassable/NoShoot 判斷。X/Y 射線使用 Bresenham，最多 4096 步；Z 跟隨 CheckWorldStep 表面結果，不向 Zto 線性內插，終點高度容許差為 20。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `CheckLosCell`.

外部指令結果：Integer 1 - 本地光線已到達X/Y，最終高度與Zto相差不超過20；0 - 無效座標、障礙物或檢查限制。


## 範例

### 目前儲存格上的行

```vb
# 目前儲存格上的行
#
# 透過 CheckPortableLineOfSight 檢查兩個地圖點之間的線路的局部通過性。
#
# Integer 1——局部梁達到X/Y，最終高度與Zto相差不超過20；0 - 無效座標、障礙物或檢查限制。

SUB Main()
    # 相同的點在有效的 X/Y/map 處通過。

    # 相同的點在有效的 X/Y/map 處通過。
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR visible = UO.CheckLOS(x,y,z,x,y,z,UO.WorldNum())
    UO.Print(STR(visible))
END SUB
```

**參數與執行說明:**

- 相同的點在有效的 X/Y/map 處通過。

### 檢查相鄰單元格

```vb
# 檢查相鄰單元格
#
# 透過 CheckPortableLineOfSight 檢查兩個地圖點之間的線路的局部通過性。
#
# Integer 1——局部梁達到X/Y，最終高度與Zto相差不超過20；0 - 無效座標、障礙物或檢查限制。

SUB Main()
    # 從本地地圖讀取相鄰單元格的高度和滲透率。

    # 從本地地圖讀取相鄰單元格的高度和滲透率。
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR clear = UO.CheckLOS(x,y,z,x+1,y,z,UO.WorldNum())
    UO.Print(STR(clear))
END SUB
```

**參數與執行說明:**

- 從本地地圖讀取相鄰單元格的高度和滲透率。

### 座標無效

```vb
# 座標無效
#
# 透過 CheckPortableLineOfSight 檢查兩個地圖點之間的線路的局部通過性。
#
# Integer 1——局部梁達到X/Y，最終高度與Zto相差不超過20；0 - 無效座標、障礙物或檢查限制。

SUB Main()
    # 負的 X 被拒絕，結果為 0，而不通過映射。

    # 負的 X 被拒絕，結果為 0，而不通過映射。
    VAR clear = UO.CheckLOS(-1,0,0,0,0,0,0)
    UO.Print(STR(clear))
END SUB
```

**參數與執行說明:**

- 負的 X 被拒絕，結果為 0，而不通過映射。

---

[ru](API-UO-CheckLOS) · [en](API-UO-CheckLOS-en) · [uk](API-UO-CheckLOS-uk) · [de](API-UO-CheckLOS-de) · [fr](API-UO-CheckLOS-fr) · [it](API-UO-CheckLOS-it) · [es](API-UO-CheckLOS-es) · [zh-tw](API-UO-CheckLOS-zh-tw) · [ja](API-UO-CheckLOS-ja) · [ko](API-UO-CheckLOS-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
