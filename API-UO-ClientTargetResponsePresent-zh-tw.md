# UO.ClientTargetResponsePresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

檢查是否收到對最後一個本地選擇請求的回應。

## 完整語法

```text
UO.ClientTargetResponsePresent() -> Any
```

## 參數

沒有參數。

## 傳回值

Integer 1 - callback 已回复，包括取消；0 - 新選擇尚未完成。值 1 不保證物件的存在：取消時，ClientTargetResponse 傳回空的 Array。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 並不意味著存在伺服器視線，也不描述 WaitTarget 佇列。
- 讀取結果並不會清除該標誌；它由下一個 ClientRequest* 重置。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

檢查是否收到對最後一個本地選擇請求的回應。此階段稱為`ClientTargetResponsePresent`。並不意味著存在伺服器視線，也不描述 WaitTarget 佇列。讀取結果並不會清除該標誌；它由下一個 ClientRequest* 重置。

```csharp
case "clienttargetresponsepresent": return new InjectionValue(bridge.ClientTargetResponsePresent());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. ClientTargetResponsePresent

`ClientTargetResponsePresent` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int ClientTargetResponsePresent() => _clientTargetResponsePresent ? 1 : 0;
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ClientTargetResponsePresent`.

外部命令結果： Integer 1 - callback 已回應，包括取消；0 - 新選擇尚未完成。值 1 不保證物件的存在：取消時，ClientTargetResponse 傳回空的 Array。


## 範例

### 選擇一個項目或角色

```vb
# 選擇一個項目或角色
#
# 檢查是否收到對最後一個本地選擇請求的回應。
#
# Integer 1 - callback 已回复，包括取消；0 - 新選擇尚未完成。值 1 不保證物件的存在：取消時，ClientTargetResponse 傳回空的 Array。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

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
# 檢查是否收到對最後一個本地選擇請求的回應。
#
# Integer 1 - callback 已回复，包括取消；0 - 新選擇尚未完成。值 1 不保證物件的存在：取消時，ClientTargetResponse 傳回空的 Array。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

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
# 檢查是否收到對最後一個本地選擇請求的回應。
#
# Integer 1 - callback 已回复，包括取消；0 - 新選擇尚未完成。值 1 不保證物件的存在：取消時，ClientTargetResponse 傳回空的 Array。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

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

[ru](API-UO-ClientTargetResponsePresent) · [en](API-UO-ClientTargetResponsePresent-en) · [uk](API-UO-ClientTargetResponsePresent-uk) · [de](API-UO-ClientTargetResponsePresent-de) · [fr](API-UO-ClientTargetResponsePresent-fr) · [it](API-UO-ClientTargetResponsePresent-it) · [es](API-UO-ClientTargetResponsePresent-es) · [zh-tw](API-UO-ClientTargetResponsePresent-zh-tw) · [ja](API-UO-ClientTargetResponsePresent-ja) · [ko](API-UO-ClientTargetResponsePresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
