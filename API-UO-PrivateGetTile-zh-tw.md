# UO.PrivateGetTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

在本機儲存格的給定範圍內搜尋第一個 graphic。

## 完整語法

```text
UO.PrivateGetTile(x:Integer, y:Integer, unknown:Integer, minTile:Integer, maxTile:Integer) -> String
```

## 參數

- `x` — Integer 目前地圖的世界座標。
- `y` — Integer 目前地圖的世界座標。
- `unknown` — 語法中保留了Integer的Legacy參數，但bridge並沒有使用它。
- `minTile` — Integer 包含 graphic 的邊界。順序不會自動改變；minTile>maxTile 未給出匹配項。
- `maxTile` — Integer 包含 graphic 的邊界。順序不會自動改變；minTile>maxTile 未給出匹配項。

## 傳回值

第一適用graphic的String "0xXXXX"；"0x0000" - 沒有符合或地圖未載入。真正的graphic=0也有這個想法。

## 行為

- PrivateGetTile 繞過 TNext-按地圖順序排列所有單元物件的鏈並進行比較 graphic>=minTile && graphic<=maxTile。僅不過濾 Static 並且不考慮 hue/高度。
- 無 Pathfinder/伺服器請求。對於精確的結構化幾何形狀，請使用 GetWorldCell/ReadStaticsXY。遺失卡片的Guard返回原no-match sentinel。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. PrivateGetTile

在本機儲存格的給定範圍內搜尋第一個 graphic。

PrivateGetTile 繞過 TNext-按地圖順序排列所有單元物件的鏈並進行比較 graphic>=minTile && graphic<=maxTile。僅不過濾 Static 並且不考慮 hue/高度。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `PrivateGetTile`.

#### 2. PrivateGetTile

PrivateGetTile 繞過 TNext-按地圖順序排列所有單元物件的鏈並進行比較 graphic>=minTile && graphic<=maxTile。僅不過濾 Static 並且不考慮 hue/高度。

第一適用graphic的String "0xXXXX"；"0x0000" - 沒有符合或地圖未載入。真正的graphic=0也有這個想法。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `PrivateGetTile`.

無 Pathfinder/伺服器請求。對於精確的結構化幾何形狀，請使用 GetWorldCell/ReadStaticsXY。遺失卡片的Guard返回原no-match sentinel。


## 範例

### 直接來電

```vb
# 直接來電
#
# 在本機儲存格的給定範圍內搜尋第一個 graphic。
#
# 第一適用graphic的String "0xXXXX"；"0x0000" - 沒有符合或地圖未載入。
# 真正的graphic=0也有這個想法。

Sub Main()
    # 在本機儲存格的給定範圍內搜尋第一個 graphic。

    # 在本機儲存格的給定範圍內搜尋第一個 graphic。
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535))
End Sub
```

**參數與執行說明:**

- 在本機儲存格的給定範圍內搜尋第一個 graphic。

### 顯式選項

```vb
# 顯式選項
#
# 在本機儲存格的給定範圍內搜尋第一個 graphic。
#
# 第一適用graphic的String "0xXXXX"；"0x0000" - 沒有符合或地圖未載入。
# 真正的graphic=0也有這個想法。

Sub Main()
    # PrivateGetTile 依map順序遍歷所有cell物件的TNext鏈並進行比較
    # graphic>=minTile && graphic<=maxTile。不僅過濾 Static，也不考慮 hue/高度。

    # PrivateGetTile 繞過 TNext-按地圖順序排列所有單元物件的鏈並進行比較 graphic>=minTile && graphic<=maxTile。僅不過濾 Static 並且不考慮 hue/高度。
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21))
End Sub
```

**參數與執行說明:**

- PrivateGetTile 繞過 TNext-按地圖順序排列所有單元物件的鏈並進行比較 graphic>=minTile && graphic<=maxTile。僅不過濾 Static 並且不考慮 hue/高度。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 在本機儲存格的給定範圍內搜尋第一個 graphic。
#
# 第一適用graphic的String "0xXXXX"；"0x0000" - 沒有符合或地圖未載入。
# 真正的graphic=0也有這個想法。

Sub Main()
    # 無 Pathfinder/伺服器請求。用於精確的結構化幾何形狀
    # GetWorldCell/ReadStaticsXY。遺失卡片的Guard返回原no-match sentinel。

    # 無 Pathfinder/伺服器請求。對於精確的結構化幾何形狀，請使用 GetWorldCell/ReadStaticsXY。遺失卡片的Guard返回原no-match sentinel。
    Dim tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535)
    If tile <> "0x0000" Then
        UO.Print(tile)
    End If
End Sub
```

**參數與執行說明:**

- 無 Pathfinder/伺服器請求。對於精確的結構化幾何形狀，請使用 GetWorldCell/ReadStaticsXY。遺失卡片的Guard返回原no-match sentinel。

---

[ru](API-UO-PrivateGetTile) · [en](API-UO-PrivateGetTile-en) · [uk](API-UO-PrivateGetTile-uk) · [de](API-UO-PrivateGetTile-de) · [fr](API-UO-PrivateGetTile-fr) · [it](API-UO-PrivateGetTile-it) · [es](API-UO-PrivateGetTile-es) · [zh-tw](API-UO-PrivateGetTile-zh-tw) · [ja](API-UO-PrivateGetTile-ja) · [ko](API-UO-PrivateGetTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
