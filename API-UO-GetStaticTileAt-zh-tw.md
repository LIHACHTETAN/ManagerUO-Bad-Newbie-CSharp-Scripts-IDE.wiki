# UO.GetStaticTileAt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

傳回所選儲存格上方單一記錄的擴充記錄。

## 完整語法

```text
UO.GetStaticTileAt(x:Any, y:Any, index:Any) -> Any
UO.GetStaticTileAt(x:Any, y:Any, map:Any, index:Any) -> Any
```

## 參數

- `x` — 目前載入地圖的 X 單元格；世界座標，而不是阿甘內的位置。
- `y` — 目前載入地圖的 Y 單元格；世界座標，而不是阿甘內的位置。
- `map` — 卡號。如果所選表單中不存在此參數，則使用目前對應。真正的客戶端僅從目前載入的地圖中讀取圖塊。
- `index` — 結果中記錄的序號為GetStaticTiles，以0開頭。這不是graphic，不是Z，也不是一層設備。從3參數的形式來看，index位居第三；以 4 的形式，參數 map 第三個，index 第四個。

## 傳回值

一筆記錄的 11 欄位中的 Array；索引以 0 開頭：

- `[0] kind` - String："land"、"static" 或 "object"。
- `[1] serial` - Integer：serial動態項；對於 land/static 等於 0。
- `[2] graphic` - Integer：type 圖形。
- `[3] x`、`[4] y` - Integer：單元格的世界座標。
- `[5] z` - Integer：世界基準高度。
- `[6] hue` - Integer：顏色，靠近地面的0。
- `[7] flags` - Integer：低位 32 標誌位 tiledata。
- `[8] name` - String：tiledata 的名稱。
- `[9] layer` - Integer：tiledata的一層設備，靠近地面的0；不是靜態索引。
- `[10] height` - Integer：graphic距離tiledata的高度，靠近地面0；不是座標Z。

空的 `[]` 陣列意味著沒有條目或無法存取的卡片/單元。對於GetStaticTileAt，負/太大的index也給出`[]`；索引溢位不會選擇其他人的條目。

## 行為

- 數據指的是目前載入的地圖。另一張卡片或無法存取的儲存格會導致空數組。直接圖塊查詢也可能報告地圖不符；GetWorldCell 和 GetWorldTilesArray 立即傳回一個空數組，沒有這樣的訊息。
- 數組索引以 0 開頭。在讀取該欄位之前檢查 GetArrayLength。 Z表示世界高度；layer 是 tiledata 裝置的屬性，index 是單元條目的序號。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetStaticTileAt

傳回所選儲存格上方單一記錄的擴充記錄。數據指的是目前載入的地圖。另一張卡片或無法存取的儲存格會導致空數組。直接圖塊查詢也可能報告地圖不符；GetWorldCell 和 GetWorldTilesArray 立即傳回一個空數組，沒有這樣的訊息。數組索引以 0 開頭。在讀取該欄位之前檢查 GetArrayLength。 Z表示世界高度；layer 是 tiledata 裝置的屬性，index 是單元條目的序號。

```csharp
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue index)
            => GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetStaticTileAt`.

#### 2. GetStaticTileAt

`GetStaticTileAt` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`GetStaticTiles`。

```csharp
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index)
        {
            int cellX = NumberConversions.ToInt(x);
            int cellY = NumberConversions.ToInt(y);
            int[] statics = bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map)) ?? Array.Empty<int>();
            int tileIndex = NumberConversions.ToInt(index);
            if (tileIndex < 0 || tileIndex >= statics.Length / 3)
                return new InjectionValue(Array.Empty<InjectionValue>());
            int offset = tileIndex * 3;
            return offset + 2 < statics.Length
                ? BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)
                : new InjectionValue(Array.Empty<InjectionValue>());
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetStaticTileAt`.

#### 3. GetStaticTiles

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

外部指令結果：一筆記錄的11欄位中的Array；索引以 0 開頭：

- `[0] kind` - String："land"、"static" 或 "object"。
- `[1] serial` - Integer：serial動態項；對於 land/static 等於 0。
- `[2] graphic` - Integer：type 圖形。
- `[3] x`、`[4] y` - Integer：單元格的世界座標。
- `[5] z` - Integer：世界基準高度。
- `[6] hue` - Integer：顏色，靠近地面的0。
- `[7] flags` - Integer：低位 32 標誌位 tiledata。
- `[8] name` - String：tiledata 的名稱。
- `[9] layer` - Integer：tiledata的一層設備，靠近地面的0；不是靜態索引。
- `[10] height` - Integer：graphic距離tiledata的高度，靠近地面0；不是座標Z。

空的 `[]` 陣列意味著沒有條目或無法存取的卡片/單元。對於GetStaticTileAt，負/太大的index也給出`[]`；索引溢位不會選擇其他人的條目。


## 範例

### 分別讀取type、Z和圖層

```vb
# 分別讀取type、Z和圖層
#
# 傳回所選儲存格上方單一記錄的擴充記錄。
#
# 一筆記錄的 11 欄位中的 Array；索引以 0 開頭：
#
# - `[0] kind` - String："land"、"static" 或 "object"。
# - `[1] serial` - Integer：serial動態項；對於 land/static 等於 0。
# - `[2] graphic` - Integer：type 圖形。
# - `[3] x`、`[4] y` - Integer：單元格的世界座標。
# - `[5] z` - Integer：世界基準高度。
# - `[6] hue` - Integer：顏色，靠近地面的0。
# - `[7] flags` - Integer：低位 32 標誌位 tiledata。
# - `[8] name` - String：tiledata 的名稱。
# - `[9] layer` - Integer：tiledata的一層設備，靠近地面的0；不是靜態索引。
# - `[10] height` - Integer：graphic距離tiledata的高度，靠近地面0；不是座標Z。
#
# 空的 `[]` 陣列意味著沒有條目或無法存取的卡片/單元。對於GetStaticTileAt，負/太大的index也給出`[]`；索引溢位不會選擇其他人的條目。

SUB Main()
    # x/y — 字元位置；卡片會自動降低並被選擇。對於 GetStaticTileAt，index=0 表示第一個條目。
    # [2]、[5]、[9]欄位意義不同；檢查 11 的長度後，所有內容都是唯讀的。

    # x/y — 字元位置；卡片會自動降低並被選擇。對於 GetStaticTileAt，index=0 表示第一個條目。
    VAR tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0)
    IF GetArrayLength(tile) = 11 THEN
        UO.Print('Type: ' + CStr(tile[2]))
        UO.Print('World Z: ' + CStr(tile[5]))
        UO.Print('Equipment layer: ' + CStr(tile[9]))
    ELSE
        UO.Print('Tile is unavailable')
    END IF
END SUB
```

**參數與執行說明:**

- x/y — 字元位置；卡片會自動降低並被選擇。對於 GetStaticTileAt，index=0 表示第一個條目。
- [2]、[5]、[9]欄位意義不同；檢查 11 的長度後，所有內容都是唯讀的。

### 取得姓名和身高 graphic

```vb
# 取得姓名和身高 graphic
#
# 傳回所選儲存格上方單一記錄的擴充記錄。
#
# 一筆記錄的 11 欄位中的 Array；索引以 0 開頭：
#
# - `[0] kind` - String："land"、"static" 或 "object"。
# - `[1] serial` - Integer：serial動態項；對於 land/static 等於 0。
# - `[2] graphic` - Integer：type 圖形。
# - `[3] x`、`[4] y` - Integer：單元格的世界座標。
# - `[5] z` - Integer：世界基準高度。
# - `[6] hue` - Integer：顏色，靠近地面的0。
# - `[7] flags` - Integer：低位 32 標誌位 tiledata。
# - `[8] name` - String：tiledata 的名稱。
# - `[9] layer` - Integer：tiledata的一層設備，靠近地面的0；不是靜態索引。
# - `[10] height` - Integer：graphic距離tiledata的高度，靠近地面0；不是座標Z。
#
# 空的 `[]` 陣列意味著沒有條目或無法存取的卡片/單元。對於GetStaticTileAt，負/太大的index也給出`[]`；索引溢位不會選擇其他人的條目。

SUB Main()
    # 使用相同的座標；GetStaticTileAt 讀作 index=0。
    # tile[8] 是名稱字串，tile[10] 是從 tiledata 開始的高度尺寸，而不是 Z 底座的高度尺寸。

    # 使用相同的座標；GetStaticTileAt 讀作 index=0。
    VAR tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0)
    IF GetArrayLength(tile) = 11 THEN
        UO.Print(tile[8])
        UO.Print('Graphic height: ' + CStr(tile[10]))
    END IF
END SUB
```

**參數與執行說明:**

- 使用相同的座標；GetStaticTileAt 讀作 index=0。
- tile[8] 是名稱字串，tile[10] 是從 tiledata 開始的高度尺寸，而不是 Z 底座的高度尺寸。

### 使用 type 和座標準備目標

```vb
# 使用 type 和座標準備目標
#
# 傳回所選儲存格上方單一記錄的擴充記錄。
#
# 一筆記錄的 11 欄位中的 Array；索引以 0 開頭：
#
# - `[0] kind` - String："land"、"static" 或 "object"。
# - `[1] serial` - Integer：serial動態項；對於 land/static 等於 0。
# - `[2] graphic` - Integer：type 圖形。
# - `[3] x`、`[4] y` - Integer：單元格的世界座標。
# - `[5] z` - Integer：世界基準高度。
# - `[6] hue` - Integer：顏色，靠近地面的0。
# - `[7] flags` - Integer：低位 32 標誌位 tiledata。
# - `[8] name` - String：tiledata 的名稱。
# - `[9] layer` - Integer：tiledata的一層設備，靠近地面的0；不是靜態索引。
# - `[10] height` - Integer：graphic距離tiledata的高度，靠近地面0；不是座標Z。
#
# 空的 `[]` 陣列意味著沒有條目或無法存取的卡片/單元。對於GetStaticTileAt，負/太大的index也給出`[]`；索引溢位不會選擇其他人的條目。

SUB Main()
    # WaitTargetTile 從欄位 2…5 接收 graphic、x、y、z。
    # 這只是為下一個target做準備。此範例不會觸發工具或咒語。靜態的 serial=0 不應作為專案的 ID 傳遞。

    # WaitTargetTile 從欄位 2…5 接收 graphic、x、y、z。
    VAR tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0)
    IF GetArrayLength(tile) = 11 THEN
        UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5])
    END IF
END SUB
```

**參數與執行說明:**

- WaitTargetTile 從欄位 2…5 接收 graphic、x、y、z。
- 這只是為下一個target做準備。此範例不會觸發工具或咒語。靜態的 serial=0 不應作為專案的 ID 傳遞。

---

[ru](API-UO-GetStaticTileAt) · [en](API-UO-GetStaticTileAt-en) · [uk](API-UO-GetStaticTileAt-uk) · [de](API-UO-GetStaticTileAt-de) · [fr](API-UO-GetStaticTileAt-fr) · [it](API-UO-GetStaticTileAt-it) · [es](API-UO-GetStaticTileAt-es) · [zh-tw](API-UO-GetStaticTileAt-zh-tw) · [ja](API-UO-GetStaticTileAt-ja) · [ko](API-UO-GetStaticTileAt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
