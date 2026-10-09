# UO.WaitForClientTargetResponse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

等待本地選擇ClientRequestObjectTarget/ClientRequestTileTarget完成。

## 完整語法

```text
UO.WaitForClientTargetResponse(MaxWaitTimeMS:Any) -> Any
```

## 參數

- `MaxWaitTimeMS` — 最長時間（以毫秒為單位）。 0 和負值給予一次檢查，無需無限期等待。

## 傳回值

Integer 1 - 已收到回應，包括取消；0 - 逾時已過期。對於1，仍然檢查ClientTargetResponse的長度。對於 0，遊標本身不會自動關閉。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 等待在腳本線程中以最多 25 毫秒的間隔發生，並透過停止腳本來中斷。
- 如果沒有先前的 ClientRequest*，則不會開始新的選擇。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

等待本地選擇ClientRequestObjectTarget/ClientRequestTileTarget完成。

報名表：
```text
UO.WaitForClientTargetResponse(MaxWaitTimeMS:Any) -> Any
```

等待在腳本線程中以最多 25 毫秒的間隔發生，並透過停止腳本來中斷。

測試片段C#：
```csharp
case "waitforclienttargetresponse": return new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. WaitForClientTargetResponse

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

如果沒有先前的 ClientRequest*，則不會開始新的選擇。

測試片段C#：
```csharp
public int WaitForClientTargetResponse(int maxWaitMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, maxWaitMs));
            do
            {
                if (_clientTargetResponsePresent) return 1;
                if (DateTime.UtcNow >= deadline) return 0;
                Wait(Math.Min(25, Math.Max(1, maxWaitMs)));
            } while (true);
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `WaitForClientTargetResponse`.

Integer 1 - 已收到回應，包括取消；0 - 逾時已過期。對於1，仍然檢查ClientTargetResponse的長度。對於 0，遊標本身不會自動關閉。


## 範例

### 選擇一個項目或角色

```vb
# 選擇一個項目或角色
#
# 等待本地選擇ClientRequestObjectTarget/ClientRequestTileTarget完成。
#
# Integer 1 - 已收到回應，包括取消；0 - 逾時已過期。使用 1 都是一樣的
# 檢查長度ClientTargetResponse。對於 0，遊標本身不會自動關閉。

SUB Main()
    # 5000 — 按一下等待逾時（以毫秒為單位）。新的查詢會重置先前的結果。
    # 五個欄位的陣列指示選定的物件。 result[0] - serial，而非 type。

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
# 等待本地選擇ClientRequestObjectTarget/ClientRequestTileTarget完成。
#
# Integer 1 - 已收到回應，包括取消；0 - 逾時已過期。使用 1 都是一樣的
# 檢查長度ClientTargetResponse。對於 0，遊標本身不會自動關閉。

SUB Main()
    # result[1] — graphic, result[2]/[3]/[4] — X/Y/Z。在世界瓷磚 serial result[0] 相等 0.
    # 類型、座標和 serial 是單獨的欄位。該數組中沒有靜態層索引。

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
# 等待本地選擇ClientRequestObjectTarget/ClientRequestTileTarget完成。
#
# Integer 1 - 已收到回應，包括取消；0 - 逾時已過期。使用 1 都是一樣的
# 檢查長度ClientTargetResponse。對於 0，遊標本身不會自動關閉。

SUB Main()
    # CancelTarget取消本地選擇；callback 傳回空結果。
    # ClientTargetResponsePresent 給出 1，但陣列的長度是 0。未經許可請勿造訪 result[0]
    # 長度檢查。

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

[ru](API-UO-WaitForClientTargetResponse) · [en](API-UO-WaitForClientTargetResponse-en) · [uk](API-UO-WaitForClientTargetResponse-uk) · [de](API-UO-WaitForClientTargetResponse-de) · [fr](API-UO-WaitForClientTargetResponse-fr) · [it](API-UO-WaitForClientTargetResponse-it) · [es](API-UO-WaitForClientTargetResponse-es) · [zh-tw](API-UO-WaitForClientTargetResponse-zh-tw) · [ja](API-UO-WaitForClientTargetResponse-ja) · [ko](API-UO-WaitForClientTargetResponse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
