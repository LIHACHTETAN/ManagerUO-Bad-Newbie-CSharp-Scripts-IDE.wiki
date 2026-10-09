# UO.GetStaticTiles

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取目前地圖的一個單元格中地面以上的條目。

## 完整語法

```text
UO.GetStaticTiles(x:Any, y:Any, map:Any) -> Any
```

## 參數

- `x` — 目前載入地圖的 X 單元格；世界座標，而不是阿甘內的位置。
- `y` — 目前載入地圖的 Y 單元格；世界座標，而不是阿甘內的位置。
- `map` — 卡號。如果所選表單中不存在此參數，則使用目前對應。真正的客戶端僅從目前載入的地圖中讀取圖塊。

## 傳回值

Array 是 Integer 三元組 `[graphic0, z0, hue0, graphic1, z1, hue1, …]` 的平坦序列。條目數等於數組長度/3。對於條目 i，graphic 在 `[i*3]` 中，Z 在 `[i*3+1]` 中，hue 在 `[i*3+2]` 中。空數組意味著沒有條目或無法存取的卡片/單元。這裡不回傳Serial和層數。

## 行為

- 數據指的是目前載入的地圖。另一張卡片或無法存取的儲存格會導致空數組。直接圖塊查詢也可能報告地圖不符；GetWorldCell 和 GetWorldTilesArray 立即傳回一個空數組，沒有這樣的訊息。
- 數組索引以 0 開頭。在讀取該欄位之前檢查 GetArrayLength。 Z表示世界高度；layer 是 tiledata 裝置的屬性，index 是單元條目的序號。
- 目前的bridge在單元鏈中列出了Static、Multi和世界Item。命令名稱不僅僅將結果限制為 statics.mul 記錄。鏈序不保證依 Z 排序。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetStaticTiles

讀取目前地圖的一個單元格中地面以上的條目。此階段稱為`GetStaticTiles`。數據指的是目前載入的地圖。另一張卡片或無法存取的儲存格會導致空數組。直接圖塊查詢也可能報告地圖不符；GetWorldCell 和 GetWorldTilesArray 立即傳回一個空數組，沒有這樣的訊息。數組索引以 0 開頭。請在閱讀該欄位之前檢查 GetArrayLength。 Z表示世界高度；layer 是 tiledata 裝置的屬性，index 是單元條目的序號。目前的bridge在電池鏈中列出了Static、Multi和世界Item。命令名稱不僅將結果限制為 statics.mul 記錄。鏈序不保證依 Z 排序。

```csharp
public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)
            => ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetStaticTiles`.

#### 2. GetStaticTiles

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

外部指令的結果：Array 是 Integer 三元組 `[graphic0, z0, hue0, graphic1, z1, hue1, …]` 的平坦序列。條目數等於數組長度/3。對於條目 i，graphic 在 `[i*3]` 中，Z 在 `[i*3+1]` 中，hue 在 `[i*3+2]` 中。空數組意味著沒有條目或無法存取的卡片/單元。這裡不回傳Serial和層數。


## 範例

### 計算單元格條目數

```vb
# 計算單元格條目數
#
# 讀取目前地圖的一個單元格中地面以上的條目。
#
# Array 是 Integer 三元組 `[graphic0, z0, hue0, graphic1, z1, hue1, …]` 的平坦序列。條目數等於數組長度/3。對於條目
# i，graphic 在 `[i*3]` 中，Z 在 `[i*3+1]` 中，hue 在 `[i*3+2]` 中。空數組意味著沒有條目或無法存取的卡片/單元。這裡不回傳Serial和層數。

SUB Main()
    # x/y/map 選擇目前儲存格。
    # 數組的長度就是字段的數量。除以 3 即可得到記錄數。

    # x/y/map 選擇目前儲存格。
    VAR tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR count = GetArrayLength(tiles) / 3
    UO.Print('Tile records: ' + CStr(count))
END SUB
```

**參數與執行說明:**

- x/y/map 選擇目前儲存格。
- 數組的長度就是字段的數量。除以 3 即可得到記錄數。

### 迭代 graphic 和所有記錄的高度

```vb
# 迭代 graphic 和所有記錄的高度
#
# 讀取目前地圖的一個單元格中地面以上的條目。
#
# Array 是 Integer 三元組 `[graphic0, z0, hue0, graphic1, z1, hue1, …]` 的平坦序列。條目數等於數組長度/3。對於條目
# i，graphic 在 `[i*3]` 中，Z 在 `[i*3+1]` 中，hue 在 `[i*3+2]` 中。空數組意味著沒有條目或無法存取的卡片/單元。這裡不回傳Serial和層數。

SUB Main()
    # offset 是下一個三元組的第一個欄位的索引，增加 3。
    # offset+2 檢查保護整個記錄的讀取。

    # offset 是下一個三元組的第一個欄位的索引，增加 3。
    VAR tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR offset = 0
    WHILE offset + 2 < GetArrayLength(tiles)
        UO.Print('Type: ' + CStr(tiles[offset]) + ', Z: ' + CStr(tiles[offset + 1]))
        offset = offset + 3
    WEND
END SUB
```

**參數與執行說明:**

- offset 是下一個三元組的第一個欄位的索引，增加 3。
- offset+2 檢查保護整個記錄的讀取。

### 讀取 hue 第一個條目

```vb
# 讀取 hue 第一個條目
#
# 讀取目前地圖的一個單元格中地面以上的條目。
#
# Array 是 Integer 三元組 `[graphic0, z0, hue0, graphic1, z1, hue1, …]` 的平坦序列。條目數等於數組長度/3。對於條目
# i，graphic 在 `[i*3]` 中，Z 在 `[i*3+1]` 中，hue 在 `[i*3+2]` 中。空數組意味著沒有條目或無法存取的卡片/單元。這裡不回傳Serial和層數。

SUB Main()
    # x+1 選取相鄰儲存格。
    # tiles[2] — 第一筆記錄的顏色；這不是第三塊磁磚。

    # x+1 選取相鄰儲存格。
    VAR tiles = UO.GetStaticTiles(UO.GetX() + 1, UO.GetY(), UO.WorldNum())
    IF GetArrayLength(tiles) >= 3 THEN
        VAR hue = tiles[2]
        UO.Print('First tile hue: ' + CStr(hue))
    ELSE
        UO.Print('No tile records')
    END IF
END SUB
```

**參數與執行說明:**

- x+1 選取相鄰儲存格。
- tiles[2] — 第一筆記錄的顏色；這不是第三塊磁磚。

---

[ru](API-UO-GetStaticTiles) · [en](API-UO-GetStaticTiles-en) · [uk](API-UO-GetStaticTiles-uk) · [de](API-UO-GetStaticTiles-de) · [fr](API-UO-GetStaticTiles-fr) · [it](API-UO-GetStaticTiles-it) · [es](API-UO-GetStaticTiles-es) · [zh-tw](API-UO-GetStaticTiles-zh-tw) · [ja](API-UO-GetStaticTiles-ja) · [ko](API-UO-GetStaticTiles-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
