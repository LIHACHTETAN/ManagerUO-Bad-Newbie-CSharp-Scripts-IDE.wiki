# UO.GetWorldCell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取所選區域中的擴展地面記錄、地面記錄和載入的世界項目。

## 完整語法

```text
UO.GetWorldCell(x:Any, y:Any) -> Any
UO.GetWorldCell(x:Any, y:Any, map:Any) -> Any
```

## 參數

- `x` — 目前載入地圖的 X 單元格；世界座標，而不是阿甘內的位置。
- `y` — 目前載入地圖的 Y 單元格；世界座標，而不是阿甘內的位置。
- `map` — 卡號。如果所選表單中不存在此參數，則使用目前對應。真正的客戶端僅從目前載入的地圖中讀取圖塊。

## 傳回值

Array 記錄。每個 result[i] 元素具有以下格式：

一筆記錄的 11 欄位中的 Array；索引以 0 開頭：

- `[0] kind` - String："land"、"static" 或 "object"。
- `[1] serial` - Integer：serial動態項；對於 land/static 等於 0。
- `[2] graphic` - Integer：type 圖形。
- `[3] x`、`[4] y` - Integer：單元格的世界座標。
- `[5] z` - Integer：世界基準高度。
- `[6] hue` - Integer：顏色，靠近地面的0。
- `[7] flags` - Integer：低位 32 標誌位 tiledata。
- `[8] name` - String：名稱來自 tiledata。
- `[9] layer` - Integer：tiledata的一層設備，靠近地面的0；不是靜態索引。
- `[10] height` - Integer：距離tiledata高度graphic，靠近地面0；不座標Z。

GetArrayLength(result) - 記錄數，而不是儲存格數，也不是路線步驟數。結果可能為空。一台x/y可以有多個不同Z的條目。條目"object"有serial；條目 "static" 沒有合適的 serial。

## 行為

- 數據指的是目前載入的地圖。另一張卡片或無法存取的儲存格會導致空數組。直接圖塊查詢也可能報告地圖不符；GetWorldCell 和 GetWorldTilesArray 立即傳回一個空數組，沒有這樣的訊息。
- 數組索引以 0 開頭。在讀取該欄位之前檢查 GetArrayLength。 Z表示世界高度；layer 是 tiledata 裝置的屬性，index 是單元條目的序號。
- 靜態部分使用GetStaticTiles：目前選擇的還有Multi/Item。世界 Item 也可能以 "object" 和 serial 的形式出現；不要將每個條目視為唯一的項目。
- GetWorldTilesArray 限制面積 1 000 000 細胞。超出或超出座標 0…65535/map 外部 0…255 導致命令錯誤，而不是部分數組。對於頻繁輪詢，請選擇較小的區域。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. GetWorldCell

讀取所選區域中的擴展地面記錄、地面記錄和載入的世界項目。

報名表：
```text
UO.GetWorldCell(x:Any, y:Any) -> Any
UO.GetWorldCell(x:Any, y:Any, map:Any) -> Any
```

數據指的是目前載入的地圖。另一張卡片或無法存取的儲存格會導致空數組。直接圖塊查詢也可能報告地圖不符；GetWorldCell 和 GetWorldTilesArray 立即傳回一個空數組，沒有這樣的訊息。

測試片段C#：
```csharp
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y)
            => GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetWorldCell`.

#### 2. GetWorldCell

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

數組索引以 0 開頭。在讀取該欄位之前檢查 GetArrayLength。 Z表示世界高度；layer 是 tiledata 裝置的屬性，index 是單元條目的序號。

測試片段C#：
```csharp
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y, InjectionValue map)
            => BuildWorldCell(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), true);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetWorldCell`.

Array 記錄。每個 result[i] 元素具有以下格式：

一筆記錄的 11 欄位中的 Array；索引以 0 開頭：

- `[0] kind` - String："land"、"static" 或 "object"。
- `[1] serial` - Integer：serial動態項；對於 land/static 等於 0。
- `[2] graphic` - Integer：type 圖形。
- `[3] x`、`[4] y` - Integer：單元格的世界座標。
- `[5] z` - Integer：世界基準高度。
- `[6] hue` - Integer：顏色，靠近地面的0。
- `[7] flags` - Integer：低位 32 標誌位 tiledata。
- `[8] name` - String：名稱來自 tiledata。
- `[9] layer` - Integer：tiledata的一層設備，靠近地面的0；不是靜態索引。
- `[10] height` - Integer：距離tiledata高度graphic，靠近地面0；不座標Z。

GetArrayLength(result) - 記錄數，而不是儲存格數，也不是路線步驟數。結果可能為空。一台x/y可以有多個不同Z的條目。條目"object"有serial；條目 "static" 沒有合適的 serial。


## 範例

### 統計並列記錄

```vb
# 統計並列記錄
#
# 讀取擴展的地面記錄、地上記錄和載入的世界項目
# 選定的區域。
#
# Array 記錄。 result[i]的每個元素具有以下格式：
#
# 一筆記錄的 11 欄位中的 Array；索引以 0 開頭：
#
# - `[0] kind` - String："land"、"static" 或 "object"。
# - `[1] serial` - Integer：serial動態項；對於 land/static 等於 0。
# - `[2] graphic` - Integer：type 圖形。
# - `[3] x`、`[4] y` - Integer：單元格的世界座標。
# - `[5] z` - Integer：世界中底座的高度。
# - `[6] hue` - Integer：顏色，靠近地面的0。
# - `[7] flags` - Integer：tiledata 標誌的低位 32 位元。
# - `[8] name` - String：來自 tiledata 的名稱。
# - `[9] layer` - Integer：從tiledata開始的一層設備，靠近地面0；不是靜態索引。
# - `[10] height` - Integer：距離tiledata的高度graphic，靠近地面0；不是座標Z。
#
# GetArrayLength(result) - 記錄數，而不是儲存格數，也不是路線步驟數。結果
# 可能為空。一個x/y可以有多個不同Z的記錄。條目 "object"
# 有serial；條目 "static" 沒有合適的 serial。

SUB Main()
    # GetWorldCell 讀取一個儲存格；本例中的 GetWorldTilesArray 讀取方形 3×3
    # 包括邊界。
    # cells[i] 是一個巢狀陣列。 tile[0] - 類別，[2] - graphic，[5] - Z。

    VAR cells = UO.GetWorldCell(UO.GetX(), UO.GetY())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        UO.Print(tile[0] + ': ' + CStr(tile[2]) + ', Z=' + CStr(tile[5]))
        i = i + 1
    WEND
END SUB
```

**參數與執行說明:**

- GetWorldCell 讀取一個儲存格；本範例中的 GetWorldTilesArray 讀取啟用邊框的方塊 3×3。
- cells[i] 是一個巢狀陣列。 tile[0] - 類別，[2] - graphic，[5] - Z。

### 僅顯示具有 serial 項目的條目

```vb
# 僅顯示具有 serial 項目的條目
#
# 讀取擴展的地面記錄、地上記錄和載入的世界項目
# 選定的區域。
#
# Array 記錄。 result[i]的每個元素具有以下格式：
#
# 一筆記錄的 11 欄位中的 Array；索引以 0 開頭：
#
# - `[0] kind` - String："land"、"static" 或 "object"。
# - `[1] serial` - Integer：serial動態項；對於 land/static 等於 0。
# - `[2] graphic` - Integer：type 圖形。
# - `[3] x`、`[4] y` - Integer：單元格的世界座標。
# - `[5] z` - Integer：世界中底座的高度。
# - `[6] hue` - Integer：顏色，靠近地面的0。
# - `[7] flags` - Integer：tiledata 標誌的低位 32 位元。
# - `[8] name` - String：來自 tiledata 的名稱。
# - `[9] layer` - Integer：從tiledata開始的一層設備，靠近地面0；不是靜態索引。
# - `[10] height` - Integer：距離tiledata的高度graphic，靠近地面0；不是座標Z。
#
# GetArrayLength(result) - 記錄數，而不是儲存格數，也不是路線步驟數。結果
# 可能為空。一個x/y可以有多個不同Z的記錄。條目 "object"
# 有serial；條目 "static" 沒有合適的 serial。

SUB Main()
    # 該區域是透過座標而不是容器來選擇的。
    # 檢查 kind="object" 將串列項目與接地/靜電分開； [1] 包含 serial。

    VAR cells = UO.GetWorldCell(UO.GetX(), UO.GetY())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        IF tile[0] = 'object' THEN
            UO.Print('Object serial: ' + CStr(tile[1]))
        END IF
        i = i + 1
    WEND
END SUB
```

**參數與執行說明:**

- 該區域是透過座標而不是容器來選擇的。
- 檢查 kind="object" 將串列項目與接地/靜電分開； [1] 包含 serial。

### 選擇字元高度的條目

```vb
# 選擇字元高度的條目
#
# 讀取擴展的地面記錄、地上記錄和載入的世界項目
# 選定的區域。
#
# Array 記錄。 result[i]的每個元素具有以下格式：
#
# 一筆記錄的 11 欄位中的 Array；索引以 0 開頭：
#
# - `[0] kind` - String："land"、"static" 或 "object"。
# - `[1] serial` - Integer：serial動態項；對於 land/static 等於 0。
# - `[2] graphic` - Integer：type 圖形。
# - `[3] x`、`[4] y` - Integer：單元格的世界座標。
# - `[5] z` - Integer：世界中底座的高度。
# - `[6] hue` - Integer：顏色，靠近地面的0。
# - `[7] flags` - Integer：tiledata 標誌的低位 32 位元。
# - `[8] name` - String：來自 tiledata 的名稱。
# - `[9] layer` - Integer：從tiledata開始的一層設備，靠近地面0；不是靜態索引。
# - `[10] height` - Integer：距離tiledata的高度graphic，靠近地面0；不是座標Z。
#
# GetArrayLength(result) - 記錄數，而不是儲存格數，也不是路線步驟數。結果
# 可能為空。一個x/y可以有多個不同Z的記錄。條目 "object"
# 有serial；條目 "static" 沒有合適的 serial。

SUB Main()
    # tile[5] 和 GetZ() 以相同的世界高度單位進行比較。
    # 等式Z過濾了基數，但不代表整個樓層都可以通過或匹配。

    VAR cells = UO.GetWorldCell(UO.GetX(), UO.GetY())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        IF tile[5] = UO.GetZ() THEN
            UO.Print(tile[8])
        END IF
        i = i + 1
    WEND
END SUB
```

**參數與執行說明:**

- tile[5] 和 GetZ() 以相同的世界高度單位進行比較。
- 等式Z過濾了基數，但不代表整個樓層都可以通過或匹配。

---

[ru](API-UO-GetWorldCell) · [en](API-UO-GetWorldCell-en) · [uk](API-UO-GetWorldCell-uk) · [de](API-UO-GetWorldCell-de) · [fr](API-UO-GetWorldCell-fr) · [it](API-UO-GetWorldCell-it) · [es](API-UO-GetWorldCell-es) · [zh-tw](API-UO-GetWorldCell-zh-tw) · [ja](API-UO-GetWorldCell-ja) · [ko](API-UO-GetWorldCell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
