# UO.IsWaterTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

根據本地地圖資料檢查單元格的特徵。

## 完整語法

```text
UO.IsWaterTile(x:Any, y:Any) -> Integer
```

## 參數

- `x` — Integer X 目前卡的小區；世界座標，而不是螢幕像素。
- `y` — Integer Y 目前卡的小區；世界座標，而不是螢幕像素。

## 傳回值

Integer Boolean：1 — 找到符合條件的物件；0 - 不存在此類物件或單元/卡片無法存取。

## 行為

- AnyTileAt 繞過載入單元的 TNext 鏈。條件 IsWaterTile：帶有 TileData.IsWet 的 Land 或帶有有效 static、graphic 和 IsWet 標誌的物件。
- 此檢查描述了本地 tiledata/過濾器。它不承諾開採資源的可用性、跨國能力、採礦範圍或伺服器許可。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. IsWaterTile

根據本地地圖資料檢查單元格的特徵。

AnyTileAt 繞過載入單元的 TNext 鏈。條件 IsWaterTile：帶有 TileData.IsWet 的 Land 或帶有有效 static、graphic 和 IsWet 標誌的物件。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `IsWaterTile`.

#### 2. IsWaterTile

AnyTileAt 繞過載入單元的 TNext 鏈。條件 IsWaterTile：帶有 TileData.IsWet 的 Land 或帶有有效 static、graphic 和 IsWet 標誌的物件。

此檢查描述了本地 tiledata/過濾器。它不承諾開採資源的可用性、跨國能力、採礦範圍或伺服器許可。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `IsWaterTile`.

#### 3. AnyTileAt

此檢查描述了本地 tiledata/過濾器。它不承諾開採資源的可用性、跨國能力、採礦範圍或伺服器許可。

Integer Boolean：1 — 找到符合條件的物件；0 - 不存在此類物件或單元/卡片無法存取。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `AnyTileAt`.

此檢查描述了本地 tiledata/過濾器。它不承諾開採資源的可用性、跨國能力、採礦範圍或伺服器許可。


## 範例

### 直接來電

```vb
# 直接來電
#
# 根據本地地圖資料檢查單元格的特徵。
#
# Integer Boolean：1 — 找到符合條件的物件；0 - 沒有這樣的物件或
# 手機/卡不可用。

Sub Main()
    # 根據本地地圖資料檢查單元格的特徵。

    # 根據本地地圖資料檢查單元格的特徵。
    UO.Print(UO.IsWaterTile(UO.GetX(), UO.GetY()))
End Sub
```

**參數與執行說明:**

- 根據本地地圖資料檢查單元格的特徵。

### 顯式選項

```vb
# 顯式選項
#
# 根據本地地圖資料檢查單元格的特徵。
#
# Integer Boolean：1 — 找到符合條件的物件；0 - 沒有這樣的物件或
# 手機/卡不可用。

Sub Main()
    # AnyTileAt 繞過載入單元的 TNext 鏈。條件 IsWaterTile：Land 與 TileData.IsWet
    # 或具有有效 static graphic 和標誌 IsWet 的物件。

    # AnyTileAt 繞過載入單元的 TNext 鏈。條件 IsWaterTile：帶有 TileData.IsWet 的 Land 或帶有有效 static、graphic 和 IsWet 標誌的物件。
    Dim x = UO.GetX() + 1
    Dim y = UO.GetY()
    If UO.IsWaterTile(x, y) Then
        UO.Print("Local tile predicate matched")
    End If
End Sub
```

**參數與執行說明:**

- AnyTileAt 繞過載入單元的 TNext 鏈。條件 IsWaterTile：帶有 TileData.IsWet 的 Land 或帶有有效 static、graphic 和 IsWet 標誌的物件。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 根據本地地圖資料檢查單元格的特徵。
#
# Integer Boolean：1 — 找到符合條件的物件；0 - 沒有這樣的物件或
# 手機/卡不可用。

Sub Main()
    # 此檢查描述了本地 tiledata/過濾器。它不承諾開採資源的可用性，
    # 採礦的通過性、範圍或伺服器許可。

    # 此檢查描述了本地 tiledata/過濾器。它不承諾開採資源的可用性、跨國能力、採礦範圍或伺服器許可。
    Dim x = UO.GetX()
    Dim y = UO.GetY()
    Dim before = UO.IsWaterTile(x, y)
    UO.Wait(500)
    UO.Print(before = UO.IsWaterTile(x, y))
End Sub
```

**參數與執行說明:**

- 此檢查描述了本地 tiledata/過濾器。它不承諾開採資源的可用性、跨國能力、採礦範圍或伺服器許可。

---

[ru](API-UO-IsWaterTile) · [en](API-UO-IsWaterTile-en) · [uk](API-UO-IsWaterTile-uk) · [de](API-UO-IsWaterTile-de) · [fr](API-UO-IsWaterTile-fr) · [it](API-UO-IsWaterTile-it) · [es](API-UO-IsWaterTile-es) · [zh-tw](API-UO-IsWaterTile-zh-tw) · [ja](API-UO-IsWaterTile-ja) · [ko](API-UO-IsWaterTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
