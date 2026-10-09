# UO.MoverStop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

停止自動路線 Pathfinder。

## 完整語法

```text
UO.MoverStop() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是步數。

## 行為

- 刪除本機自動移動。已發送的步驟和伺服器確認訊息不會被撤回。
- 這不是 TerminateAll：繼續執行腳本的其餘行和其他過程。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

停止自動路線 Pathfinder。

報名表：
```text
UO.MoverStop() -> Unit
```

刪除本機自動移動。已發送的步驟和伺服器確認訊息不會被撤回。

測試片段C#：
```csharp
case "moverstop": bridge.StopMoving(); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. StopMoving

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

這不是 TerminateAll：繼續執行腳本的其餘行和其他過程。

測試片段C#：
```csharp
public void StopMoving() => Invoke(() =>
        {
            _manager.StopFollowing();
            _world.Player?.Pathfinder.StopAutoWalk();
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `StopMoving`.

Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是步數。


## 範例

### 刪除路線

```vb
# 刪除路線
#
# 停止自動路線 Pathfinder。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是數字
# 步驟。

SUB Main()
    # 沒有爭論。
    # 該命令不返回成功代碼。

    UO.MoverStop()
END SUB
```

**參數與執行說明:**

- 沒有爭論。
- 該命令不返回成功代碼。

### 僅當路線處於活動狀態時停止

```vb
# 僅當路線處於活動狀態時停止
#
# 停止自動路線 Pathfinder。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是數字
# 步驟。

SUB Main()
    # Move()讀取自動移動。
    # Print — 本機腳本訊息；這不是伺服器確認。

    IF UO.Move() THEN
        UO.MoverStop()
        UO.Print('Route stopped')
    END IF
END SUB
```

**參數與執行說明:**

- Move()讀取自動移動。
- Print — 本機腳本訊息；這不是伺服器確認。

### 停止移動並檢查位置

```vb
# 停止移動並檢查位置
#
# 停止自動路線 Pathfinder。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；這不是 true/false 也不是數字
# 步驟。

SUB Main()
    # WAIT=100 ms 允許客戶端處理接下來的事件。
    # 停止後，單獨讀取座標；延遲不保證全網收到
    # 確認。

    UO.MoverStop()
    WAIT(100)
    UO.Print(STR(UO.GetX()) + ',' + STR(UO.GetY()))
END SUB
```

**參數與執行說明:**

- WAIT=100 ms 允許客戶端處理接下來的事件。
- 停止後，單獨讀取座標；延遲並不能保證收到所有網路確認。

---

[ru](API-UO-MoverStop) · [en](API-UO-MoverStop-en) · [uk](API-UO-MoverStop-uk) · [de](API-UO-MoverStop-de) · [fr](API-UO-MoverStop-fr) · [it](API-UO-MoverStop-it) · [es](API-UO-MoverStop-es) · [zh-tw](API-UO-MoverStop-zh-tw) · [ja](API-UO-MoverStop-ja) · [ko](API-UO-MoverStop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
