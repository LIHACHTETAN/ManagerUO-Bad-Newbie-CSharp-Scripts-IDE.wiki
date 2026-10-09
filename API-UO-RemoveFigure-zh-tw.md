# UO.RemoveFigure

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

按 ID 刪除本機地圖圖形。

## 完整語法

```text
UO.RemoveFigure(FigureID:Any) -> Any
```

## 參數

- `FigureID` — Integer ID，由 AddFigure 回傳。這不是物品的 serial，也不是 ID gump 物品。

## 傳回值

Integer — bridge.RemoveMapFigure: 1/0 基於遠處人物存在的結果。無論 bridge 的結果如何，Runtime 記錄都會被刪除。

## 行為

- 先呼叫bridge.RemoveMapFigure，然後呼叫state.MapFigures.Remove(id)，然後回傳bridge結果。未知 ID 不會建立形狀，也不會觸發伺服器操作。
- 地圖上的局部圖形不是世界的物件。其他形狀和伺服器幾何形狀不會改變。
- WorldMapGump 將圖形存在行程內的靜態字典。同一世界/設定檔的腳本、聊天與巨集共用 GetPersistentState 及 ID 計數器；不同 Manager 行程不共用圖形。World.Clear/YokoScripts.Clear 與載入設定檔狀態不清除或還原此字典（僅還原 UserStatics）。因此圖形可能在同一行程切換世界/設定檔後保留，並依 worldNum 篩選；新狀態可能重用既有圖形 ID。ClearFigures 明確清除圖形與目前狀態的記錄。成功表示資料已儲存或刪除，不代表已畫在地圖上。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

按 ID 刪除本機地圖圖形。

先呼叫bridge.RemoveMapFigure，然後呼叫state.MapFigures.Remove(id)，然後回傳bridge結果。未知 ID 不會建立形狀，也不會觸發伺服器操作。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. RemoveMapFigure

先呼叫bridge.RemoveMapFigure，然後呼叫state.MapFigures.Remove(id)，然後回傳bridge結果。未知 ID 不會建立形狀，也不會觸發伺服器操作。

Integer — bridge.RemoveMapFigure: 1/0 基於遠處人物存在的結果。無論 bridge 的結果如何，Runtime 記錄都會被刪除。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `RemoveMapFigure`.

#### 3. GetPersistentState

WorldMapGump 將圖形存在行程內的靜態字典。同一世界/設定檔的腳本、聊天與巨集共用 GetPersistentState 及 ID 計數器；不同 Manager 行程不共用圖形。World.Clear/YokoScripts.Clear 與載入設定檔狀態不清除或還原此字典（僅還原 UserStatics）。因此圖形可能在同一行程切換世界/設定檔後保留，並依 worldNum 篩選；新狀態可能重用既有圖形 ID。ClearFigures 明確清除圖形與目前狀態的記錄。成功表示資料已儲存或刪除，不代表已畫在地圖上。

WorldMapGump 將圖形存在行程內的靜態字典。同一世界/設定檔的腳本、聊天與巨集共用 GetPersistentState 及 ID 計數器；不同 Manager 行程不共用圖形。World.Clear/YokoScripts.Clear 與載入設定檔狀態不清除或還原此字典（僅還原 UserStatics）。因此圖形可能在同一行程切換世界/設定檔後保留，並依 worldNum 篩選；新狀態可能重用既有圖形 ID。ClearFigures 明確清除圖形與目前狀態的記錄。成功表示資料已儲存或刪除，不代表已畫在地圖上。

專案來源: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 功能 `GetPersistentState`.

地圖上的局部圖形不是世界的物件。其他形狀和伺服器幾何形狀不會改變。


## 範例

### 直接來電

```vb
# 直接來電
#
# 按 ID 刪除本機地圖圖形。
#
# Integer — bridge.RemoveMapFigure: 1/0 基於遠處人物存在的結果。 Runtime-記錄
# 無論 bridge 的結果如何，都會被刪除。

Sub Main()
    # 按 ID 刪除本機地圖圖形。

    # 按 ID 刪除本機地圖圖形。
    UO.Print(UO.RemoveFigure(1))
End Sub
```

**參數與執行說明:**

- 按 ID 刪除本機地圖圖形。

### 顯式選項

```vb
# 顯式選項
#
# 按 ID 刪除本機地圖圖形。
#
# Integer — bridge.RemoveMapFigure: 1/0 基於遠處人物存在的結果。 Runtime-記錄
# 無論 bridge 的結果如何，都會被刪除。

Sub Main()
    # 先呼叫bridge.RemoveMapFigure，然後呼叫state.MapFigures.Remove(id)，然後返回
    # bridge-結果。未知 ID 不會建立形狀，也不會觸發伺服器操作。

    # 先呼叫bridge.RemoveMapFigure，然後呼叫state.MapFigures.Remove(id)，然後回傳bridge結果。未知 ID 不會建立形狀，也不會觸發伺服器操作。
    Dim figure(10)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = UO.GetX() + 1
    figure[5] = UO.GetY() + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    figure[10] = "Example"
    Dim id = UO.AddFigure(figure)
    If id > 0 Then
        UO.Print(UO.RemoveFigure(id))
    End If
End Sub
```

**參數與執行說明:**

- 先呼叫bridge.RemoveMapFigure，然後呼叫state.MapFigures.Remove(id)，然後回傳bridge結果。未知 ID 不會建立形狀，也不會觸發伺服器操作。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 按 ID 刪除本機地圖圖形。
#
# Integer — bridge.RemoveMapFigure: 1/0 基於遠處人物存在的結果。 Runtime-記錄
# 無論 bridge 的結果如何，都會被刪除。

Sub Main()
    # 地圖上的局部圖形不是世界的物件。其他形狀和伺服器幾何形狀不是
    # 正在改變。

    # 地圖上的局部圖形不是世界的物件。其他形狀和伺服器幾何形狀不會改變。
    Dim id = 1
    Dim first = UO.RemoveFigure(id)
    Dim second = UO.RemoveFigure(id)
    UO.Print(STR(first) & " " & STR(second))
End Sub
```

**參數與執行說明:**

- 地圖上的局部圖形不是世界的物件。其他形狀和伺服器幾何形狀不會改變。

---

[ru](API-UO-RemoveFigure) · [en](API-UO-RemoveFigure-en) · [uk](API-UO-RemoveFigure-uk) · [de](API-UO-RemoveFigure-de) · [fr](API-UO-RemoveFigure-fr) · [it](API-UO-RemoveFigure-it) · [es](API-UO-RemoveFigure-es) · [zh-tw](API-UO-RemoveFigure-zh-tw) · [ja](API-UO-RemoveFigure-ja) · [ko](API-UO-RemoveFigure-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
