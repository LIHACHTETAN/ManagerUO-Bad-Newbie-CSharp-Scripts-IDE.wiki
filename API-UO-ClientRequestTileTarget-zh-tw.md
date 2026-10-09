# UO.ClientRequestTileTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

開啟本地十字線以手動選擇點/圖塊或物件。

## 完整語法

```text
UO.ClientRequestTileTarget() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

## 行為

- 此runtime的先前結果被重置。該命令立即返回，無需等待單擊。
- 在WaitForClientTargetResponse或ClientTargetResponsePresent之後透過ClientTargetResponse讀取結果。
- 停止正在運行的過程會刪除最近幀中屬於它的範圍。如果另一個請求已經替換了遊標，則取消它不受影響。
- 一個客戶端介面十字準線不能同時用於兩個獨立的手動選擇。在處理完前一個請求之前，請勿啟動新請求。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

開啟本地十字線以手動選擇點/圖塊或物件。此階段稱為`RequestClientTarget`。此runtime的先前結果被重置。該命令立即返回，無需等待單擊。在WaitForClientTargetResponse或ClientTargetResponsePresent之後透過ClientTargetResponse讀取結果。停止正在運行的過程會刪除最近幀中屬於它的範圍。如果另一個請求已經替換了遊標，則取消它不受影響。一個客戶端介面十字準線不能同時用於兩個獨立的手動選擇。在處理完前一個請求之前，請勿啟動新請求。

```csharp
case "clientrequesttiletarget": bridge.RequestClientTarget(true); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. RequestClientTarget

`RequestClientTarget` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`ReleaseObjectSelection`。

```csharp
public void RequestClientTarget(bool tileTarget)
        {
            int request = Interlocked.Increment(ref _clientTargetRequest);
            _clientTargetResponsePresent = false;
            _clientTargetResponse = Array.Empty<int>();
            Invoke(() =>
            {
                _clientTargetCancellation.Unregister();
                Action<GameObject> callback = target =>
                {
                    if (request != Volatile.Read(ref _clientTargetRequest))
                        return;
                    _clientTargetCancellation.Unregister();
                    if (target == null || (!tileTarget && !(target is Entity)))
                        _clientTargetResponse = Array.Empty<int>();
                    else
                    {
                        int serial = target is Entity entity ? (int)entity.Serial : 0;
                        _clientTargetResponse = new[] { serial, (int)target.Graphic, target.X, target.Y, target.Z };
                    }
                    _clientTargetResponsePresent = true;
                };
                _world.TargetManager.SetTargeting(callback, 0, TargetType.Neutral);
                // Cancellation may run on a worker thread. Queue ownership-checked
                // cleanup without waiting for the game thread or clearing a newer cursor.
                _clientTargetCancellation = _cancellationToken.Register(
                    () => _manager.ReleaseObjectSelection(callback));
            });
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `RequestClientTarget`.

外部指令的結果：Unit - 無回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。


## 範例

### 選擇一個項目或角色

```vb
# 選擇一個項目或角色
#
# 開啟本地十字線以手動選擇點/圖塊或物件。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # 5000 — 按一下等待逾時（以毫秒為單位）。新的查詢會重置先前的結果。
    # 五個欄位的陣列指示選定的物件。 result[0] - serial，而非 type。

    # 5000 — 按一下等待逾時（以毫秒為單位）。新的查詢會重置先前的結果。
    UO.ClientRequestObjectTarget()
    IF UO.WaitForClientTargetResponse(5000) THEN
        VAR result = UO.ClientTargetResponse()
        IF GetArrayLength(result) = 5 THEN
            UO.Print('Serial: ' + UO.Int2Hex(result[0]))
        ELSE
            UO.Print('Selection cancelled')
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- 5000 — 按一下等待逾時（以毫秒為單位）。新的查詢會重置先前的結果。
- 五個欄位的陣列指示選定的物件。 result[0] - serial，而非 type。

### 讀取所選圖塊的座標

```vb
# 讀取所選圖塊的座標
#
# 開啟本地十字線以手動選擇點/圖塊或物件。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # result[1] — graphic, result[2]/[3]/[4] — X/Y/Z。在世界瓷磚 serial result[0] 相等 0.
    # 類型、座標和 serial 是單獨的欄位。該數組中沒有靜態層索引。

    # result[1] — graphic, result[2]/[3]/[4] — X/Y/Z。在世界瓷磚 serial result[0] 相等 0.
    UO.ClientRequestTileTarget()
    IF UO.WaitForClientTargetResponse(5000) THEN
        VAR result = UO.ClientTargetResponse()
        IF GetArrayLength(result) = 5 THEN
            UO.Print('Type: ' + UO.Int2Hex(result[1]))
            UO.Print(STR(result[2]) + ',' + STR(result[3]) + ',' + STR(result[4]))
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- result[1] — graphic, result[2]/[3]/[4] — X/Y/Z。在世界瓷磚 serial result[0] 相等 0.
- 類型、座標和 serial 是單獨的欄位。該數組中沒有靜態層索引。

### 取消是一個回應，但不是一個對象

```vb
# 取消是一個回應，但不是一個對象
#
# 開啟本地十字線以手動選擇點/圖塊或物件。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # CancelTarget取消本地選擇；callback 傳回空結果。
    # ClientTargetResponsePresent 給出 1，但陣列的長度是 0。在未檢查長度的情況下，請勿造訪 result[0]。

    # CancelTarget取消本地選擇；callback 傳回空結果。
    UO.ClientRequestObjectTarget()
    UO.CancelTarget()
    IF UO.ClientTargetResponsePresent() THEN
        VAR result = UO.ClientTargetResponse()
        UO.Print('Fields: ' + STR(GetArrayLength(result)))
    END IF
END SUB
```

**參數與執行說明:**

- CancelTarget取消本地選擇；callback 傳回空結果。
- ClientTargetResponsePresent 給出 1，但陣列的長度是 0。在未檢查長度的情況下，請勿造訪 result[0]。

---

[ru](API-UO-ClientRequestTileTarget) · [en](API-UO-ClientRequestTileTarget-en) · [uk](API-UO-ClientRequestTileTarget-uk) · [de](API-UO-ClientRequestTileTarget-de) · [fr](API-UO-ClientRequestTileTarget-fr) · [it](API-UO-ClientRequestTileTarget-it) · [es](API-UO-ClientRequestTileTarget-es) · [zh-tw](API-UO-ClientRequestTileTarget-zh-tw) · [ja](API-UO-ClientRequestTileTarget-ja) · [ko](API-UO-ClientRequestTileTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
