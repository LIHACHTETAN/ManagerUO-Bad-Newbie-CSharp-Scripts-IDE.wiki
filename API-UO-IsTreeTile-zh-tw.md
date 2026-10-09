# UO.IsTreeTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

根據本地地圖資料檢查單元格的特徵。

## 完整語法

```text
UO.IsTreeTile(x:Any, y:Any) -> Integer
```

## 參數

- `x` — Integer X 目前卡的小區；世界座標，而不是螢幕像素。
- `y` — Integer Y 目前卡的小區；世界座標，而不是螢幕像素。

## 傳回值

Integer Boolean：1 — 找到符合條件的物件；0 - 不存在此類物件或單元/卡片無法存取。

## 行為

- AnyTileAt 繞過載入單元的 TNext 鏈。條件IsTreeTile：Static/Multi，被StaticFilters.IsTree辨識。
- 此檢查描述了本地 tiledata/過濾器。它不承諾開採資源的可用性、跨國能力、採礦範圍或伺服器許可。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. IsTreeTile

根據本地地圖資料檢查單元格的特徵。

AnyTileAt 繞過載入單元的 TNext 鏈。條件IsTreeTile：Static/Multi，被StaticFilters.IsTree辨識。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `IsTreeTile`.

#### 2. IsTreeTile

AnyTileAt 繞過載入單元的 TNext 鏈。條件IsTreeTile：Static/Multi，被StaticFilters.IsTree辨識。

此檢查描述了本地 tiledata/過濾器。它不承諾開採資源的可用性、跨國能力、採礦範圍或伺服器許可。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `IsTreeTile`.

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
    UO.Print(UO.IsTreeTile(UO.GetX(), UO.GetY()))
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
    # AnyTileAt 繞過載入單元的 TNext 鏈。條件 IsTreeTile：Static/Multi，
    # 認出了StaticFilters.IsTree。

    # AnyTileAt 繞過載入單元的 TNext 鏈。條件IsTreeTile：Static/Multi，被StaticFilters.IsTree辨識。
    Dim x = UO.GetX() + 1
    Dim y = UO.GetY()
    If UO.IsTreeTile(x, y) Then
        UO.Print("Local tile predicate matched")
    End If
End Sub
```

**參數與執行說明:**

- AnyTileAt 繞過載入單元的 TNext 鏈。條件IsTreeTile：Static/Multi，被StaticFilters.IsTree辨識。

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
    Dim before = UO.IsTreeTile(x, y)
    UO.Wait(500)
    UO.Print(before = UO.IsTreeTile(x, y))
End Sub
```

**參數與執行說明:**

- 此檢查描述了本地 tiledata/過濾器。它不承諾開採資源的可用性、跨國能力、採礦範圍或伺服器許可。

---

[ru](API-UO-IsTreeTile) · [en](API-UO-IsTreeTile-en) · [uk](API-UO-IsTreeTile-uk) · [de](API-UO-IsTreeTile-de) · [fr](API-UO-IsTreeTile-fr) · [it](API-UO-IsTreeTile-it) · [es](API-UO-IsTreeTile-es) · [zh-tw](API-UO-IsTreeTile-zh-tw) · [ja](API-UO-IsTreeTile-ja) · [ko](API-UO-IsTreeTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
