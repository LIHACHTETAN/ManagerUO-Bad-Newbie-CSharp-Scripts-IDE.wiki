# UO.GetTileXYM

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從目前載入的遊戲卡的cell的物件鏈中讀取相符的graphic ID。

## 完整語法

```text
UO.GetTileXYM(x:Any, y:Any, map:Any, tileStart:Any, tileEnd:Any, uoPath:Any) -> Any
```

## 參數

- `x` — 單元格的座標為 X，Integer。
- `y` — 單元格的座標為 Y，Integer。
- `map` — 卡號；必須符合 World.MapIndex，且 World.Map 必須存在。
- `tileStart` — 啟用下限 Graphic。
- `tileEnd` — 包含上限 Graphic。反向範圍不會重新排列，也不會產生匹配項。
- `uoPath` — 相容性設定轉換為String，但目前bridge不使用它，並且不載入其他UO資料夾。

## 傳回值

Array Integer 平四 [graphic、x、y、z、graphic、x、y、z，...]。地圖錯誤給出一個空數組和一條訊息；沒有匹配也會導致空數組。

## 行為

- 沿著 World.Map.GetTile(x,y).TNext 進行並檢查 tileStart<=Graphic<=tileEnd。物件類型不會單獨過濾：這是一個單元鏈，而不僅僅是 statics。
- 此命令讀取客戶端載入的幾何圖形。不載入其他 map/facet 的資料。 uoPath參數不用於下載檔案；條目數等於陣列長度/4。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetTileXYM

從目前載入的遊戲卡的cell的物件鏈中讀取相符的graphic ID。此階段稱為`GetTileXYM`。沿著 World.Map.GetTile(x,y).TNext 進行並檢查 tileStart<=Graphic<=tileEnd。物件類型不會單獨過濾：這是一個單元鏈，而不僅僅是 statics。此命令讀取客戶端載入的幾何圖形。不載入其他 map/facet 的資料。 uoPath參數不用於下載檔案；條目數等於陣列長度/4。

```csharp
public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)
            => ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetTileXYM`.

#### 2. GetTileXYM

`GetTileXYM` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int[] GetTileXYM(int x, int y, int map, int tileStart, int tileEnd, string uoPath) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetTileXYM: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            var result = new List<int>();
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile.Graphic < tileStart || tile.Graphic > tileEnd)
                    continue;
                result.Add(tile.Graphic);
                result.Add(tile.X);
                result.Add(tile.Y);
                result.Add(tile.Z);
            }
            return result.ToArray();
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetTileXYM`.

外部指令的結果：Array Integer，平四[graphic，x，y，z，graphic，x，y，z，...]。地圖錯誤給出一個空數組和一條訊息；沒有匹配也會導致空數組。


## 範例

### 目前單元格的所有圖形

```vb
# 目前單元格的所有圖形
#
# 從目前載入的遊戲卡的cell的物件鏈中讀取相符的graphic ID。
#
# Array Integer 平四 [graphic、x、y、z、graphic、x、y、z，...]。地圖錯誤給出一個空數組和一條訊息；沒有匹配也會導致空數組。

SUB Main()
    # 每個條目需要四個 Integer。

    # 每個條目需要四個 Integer。
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,'')
    UO.Print(STR(GetArrayLength(tiles)/4))
END SUB
```

**參數與執行說明:**

- 每個條目需要四個 Integer。

### 列印graphic和高度

```vb
# 列印graphic和高度
#
# 從目前載入的遊戲卡的cell的物件鏈中讀取相符的graphic ID。
#
# Array Integer 平四 [graphic、x、y、z、graphic、x、y、z，...]。地圖錯誤給出一個空數組和一條訊息；沒有匹配也會導致空數組。

SUB Main()
    # 索引i和i+3對應於一筆記錄的graphic和z。

    # 索引i和i+3對應於一筆記錄的graphic和z。
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,'')
    FOR i = 0 TO GetArrayLength(tiles)-1 STEP 4
        UO.Print(STR(tiles[i])+' '+STR(tiles[i+3]))
    NEXT
END SUB
```

**參數與執行說明:**

- 索引i和i+3對應於一筆記錄的graphic和z。

### 反向範圍

```vb
# 反向範圍
#
# 從目前載入的遊戲卡的cell的物件鏈中讀取相符的graphic ID。
#
# Array Integer 平四 [graphic、x、y、z、graphic、x、y、z，...]。地圖錯誤給出一個空數組和一條訊息；沒有匹配也會導致空數組。

SUB Main()
    # 範圍 100..99 不包含任何 graphic 並產生空數組。

    # 範圍 100..99 不包含任何 graphic 並產生空數組。
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),100,99,'')
    UO.Print(STR(GetArrayLength(tiles)))
END SUB
```

**參數與執行說明:**

- 範圍 100..99 不包含任何 graphic 並產生空數組。

---

[ru](API-UO-GetTileXYM) · [en](API-UO-GetTileXYM-en) · [uk](API-UO-GetTileXYM-uk) · [de](API-UO-GetTileXYM-de) · [fr](API-UO-GetTileXYM-fr) · [it](API-UO-GetTileXYM-it) · [es](API-UO-GetTileXYM-es) · [zh-tw](API-UO-GetTileXYM-zh-tw) · [ja](API-UO-GetTileXYM-ja) · [ko](API-UO-GetTileXYM-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
