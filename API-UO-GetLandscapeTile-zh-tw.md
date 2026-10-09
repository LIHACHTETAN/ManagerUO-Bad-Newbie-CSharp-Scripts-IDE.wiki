# UO.GetLandscapeTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取目前卡的一格的土地。

## 完整語法

```text
UO.GetLandscapeTile(x:Any, y:Any, map:Any) -> Any
```

## 參數

- `x` — 目前載入地圖的 X 單元格；世界座標，而不是阿甘內的位置。
- `y` — 目前載入地圖的 Y 單元格；世界座標，而不是阿甘內的位置。
- `map` — 卡號。如果所選表單中不存在此參數，則使用目前對應。真正的客戶端僅從目前載入的地圖中讀取圖塊。

## 傳回值

Array 從三個 Integer：`[0] graphic` - type 落地；`[1] z`——地球的世界高度；`[2] flags` — tiledata 標誌的低階 32 位。如果卡片/牌不可用或沒有土地，則傳回空數組 `[]`。這是一個平面記錄，而不是三個圖塊的列表。

## 行為

- 數據指的是目前載入的地圖。另一張卡片或無法存取的儲存格會導致空數組。直接圖塊查詢也可能報告地圖不符；GetWorldCell 和 GetWorldTilesArray 立即傳回一個空數組，沒有這樣的訊息。
- 數組索引以 0 開頭。在讀取該欄位之前檢查 GetArrayLength。 Z表示世界高度；layer 是 tiledata 裝置的屬性，index 是單元條目的序號。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetLandscapeTile

讀取目前卡的一格的土地。此階段稱為`GetLandscapeTile`。數據指的是目前載入的地圖。另一張卡片或無法存取的儲存格會導致空數組。直接圖塊查詢也可能報告地圖不符；GetWorldCell 和 GetWorldTilesArray 立即傳回一個空數組，沒有這樣的訊息。數組索引以 0 開頭。請在閱讀該欄位之前檢查 GetArrayLength。 Z表示世界高度；layer 是 tiledata 裝置的屬性，index 是單元條目的序號。

```csharp
public InjectionValue GetLandscapeTile(InjectionValue x, InjectionValue y, InjectionValue map)
            => ToArray(bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetLandscapeTile`.

#### 2. GetLandscapeTile

`GetLandscapeTile` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int[] GetLandscapeTile(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetLandscapeTile: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land land)
                    return new[] { (int)land.Graphic, (int)land.Z, unchecked((int)(ulong)land.TileData.Flags) };
            }
            return Array.Empty<int>();
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetLandscapeTile`.

外部隊伍成績：Array，三個Integer中：`[0] graphic` - type落地；`[1] z`——地球的世界高度；`[2] flags` — tiledata 標誌的低階 32。如果卡片/牌不可用或沒有土地，則傳回空數組 `[]`。這是一個平面記錄，而不是三個圖塊的列表。


## 範例

### 顯示角色下方的地面

```vb
# 顯示角色下方的地面
#
# 讀取目前卡的一格的土地。
#
# Array 從三個 Integer：`[0] graphic` - type 落地；`[1] z`——地球的世界高度；`[2] flags` — tiledata 標誌的低階 32
# 位。如果卡片/牌不可用或沒有土地，則傳回空數組 `[]`。這是一個平面記錄，而不是三個圖塊的列表。

SUB Main()
    # x/y取自角色位置；map=WorldNum() 選擇目前卡。
    # 在建立索引之前會檢查三個欄位是否存在；land[0] - graphic，land[1] - Z。

    # x/y取自角色位置；map=WorldNum() 選擇目前卡。
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        UO.Print('Graphic: ' + CStr(land[0]))
        UO.Print('Ground Z: ' + CStr(land[1]))
    ELSE
        UO.Print('Land is unavailable')
    END IF
END SUB
```

**參數與執行說明:**

- x/y取自角色位置；map=WorldNum() 選擇目前卡。
- 在建立索引之前會檢查三個欄位是否存在；land[0] - graphic，land[1] - Z。

### 比較相鄰單元格的高度

```vb
# 比較相鄰單元格的高度
#
# 讀取目前卡的一格的土地。
#
# Array 從三個 Integer：`[0] graphic` - type 落地；`[1] z`——地球的世界高度；`[2] flags` — tiledata 標誌的低階 32
# 位。如果卡片/牌不可用或沒有土地，則傳回空數組 `[]`。這是一個平面記錄，而不是三個圖塊的列表。

SUB Main()
    # x+1 為相鄰小區，y 和 map 被保留。
    # deltaZ 比較土地和人物。這不是通過性測試：橋樑和靜力學是分開計算的。

    # x+1 為相鄰小區，y 和 map 被保留。
    VAR land = UO.GetLandscapeTile(UO.GetX() + 1, UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR deltaZ = land[1] - UO.GetZ()
        UO.Print('Ground height difference: ' + CStr(deltaZ))
    END IF
END SUB
```

**參數與執行說明:**

- x+1 為相鄰小區，y 和 map 被保留。
- deltaZ 比較土地和人物。這不是通過性測試：橋樑和靜力學是分開計算的。

### 讀出發現的土地的名稱

```vb
# 讀出發現的土地的名稱
#
# 讀取目前卡的一格的土地。
#
# Array 從三個 Integer：`[0] graphic` - type 落地；`[1] z`——地球的世界高度；`[2] flags` — tiledata 標誌的低階 32
# 位。如果卡片/牌不可用或沒有土地，則傳回空數組 `[]`。這是一個平面記錄，而不是三個圖塊的列表。

SUB Main()
    # group=0 選擇地；land[0] - graphic。
    # GetTileName 傳回文本，而 GetLandscapeTile 傳回陣列。

    # group=0 選擇地；land[0] - graphic。
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR name = UO.GetTileName(0, land[0])
        UO.Print(name)
    END IF
END SUB
```

**參數與執行說明:**

- group=0 選擇地；land[0] - graphic。
- GetTileName 傳回文本，而 GetLandscapeTile 傳回陣列。

---

[ru](API-UO-GetLandscapeTile) · [en](API-UO-GetLandscapeTile-en) · [uk](API-UO-GetLandscapeTile-uk) · [de](API-UO-GetLandscapeTile-de) · [fr](API-UO-GetLandscapeTile-fr) · [it](API-UO-GetLandscapeTile-it) · [es](API-UO-GetLandscapeTile-es) · [zh-tw](API-UO-GetLandscapeTile-zh-tw) · [ja](API-UO-GetLandscapeTile-ja) · [ko](API-UO-GetLandscapeTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
