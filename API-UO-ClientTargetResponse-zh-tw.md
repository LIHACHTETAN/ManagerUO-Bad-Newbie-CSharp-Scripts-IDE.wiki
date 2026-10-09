# UO.ClientTargetResponse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將最後一個本地 ClientRequest* 的結果複製到陣列中。

## 完整語法

```text
UO.ClientTargetResponse() -> Any
```

## 參數

沒有參數。

## 傳回值

Array 滿分五分 Integer: [0]=serial 目的 （0 接近地面/靜態），[1]=graphic/type, [2]=X, [3]=Y, [4]=Z。在選擇之前、透過新請求重設之後、或在取消或不適當的選擇時傳回空數組。沒有任何 hue, map、靜態圖層索引和屬性 land/static。這不是具有命名字段的對象。

## 行為

- 讀取不會消耗結果：可以再次讀取結果。新的 ClientRequest* 取代了它。
- 在存取索引之前，請務必檢查 GetArrayLength(result)=5。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

將最後一個本地 ClientRequest* 的結果複製到陣列中。此階段稱為`ClientTargetResponse`。讀取不會消耗結果：可以再次讀取結果。新的 ClientRequest* 取代了它。在存取索引之前，請務必檢查 GetArrayLength(result)=5。

```csharp
case "clienttargetresponse":
                    return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. ClientTargetResponse

`ClientTargetResponse` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int[] ClientTargetResponse() => _clientTargetResponse.ToArray();
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ClientTargetResponse`.

外部命令總結： Array 滿分五分 Integer: [0]=serial 目的 （0 接近地面/靜態），[1]=graphic/type, [2]=X, [3]=Y, [4]=Z。在選擇之前、透過新請求重設之後、或在取消或不適當的選擇時傳回空數組。沒有任何 hue, map、靜態圖層索引和屬性 land/static。這不是具有命名字段的對象。


## 範例

### 選擇一個項目或角色

```vb
# 選擇一個項目或角色
#
# 將最後一個本地 ClientRequest* 的結果複製到陣列中。
#
# Array 滿分五分 Integer: [0]=serial 目的 （0 接近地面/靜態），[1]=graphic/type, [2]=X, [3]=Y,
# [4]=Z。在選擇之前、透過新請求重設之後、或在取消或不適當的選擇時傳回空數組。沒有任何 hue, map、靜態圖層索引和屬性 land/static。這不是具有命名字段的對象。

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
# 將最後一個本地 ClientRequest* 的結果複製到陣列中。
#
# Array 滿分五分 Integer: [0]=serial 目的 （0 接近地面/靜態），[1]=graphic/type, [2]=X, [3]=Y,
# [4]=Z。在選擇之前、透過新請求重設之後、或在取消或不適當的選擇時傳回空數組。沒有任何 hue, map、靜態圖層索引和屬性 land/static。這不是具有命名字段的對象。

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
# 將最後一個本地 ClientRequest* 的結果複製到陣列中。
#
# Array 滿分五分 Integer: [0]=serial 目的 （0 接近地面/靜態），[1]=graphic/type, [2]=X, [3]=Y,
# [4]=Z。在選擇之前、透過新請求重設之後、或在取消或不適當的選擇時傳回空數組。沒有任何 hue, map、靜態圖層索引和屬性 land/static。這不是具有命名字段的對象。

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

[ru](API-UO-ClientTargetResponse) · [en](API-UO-ClientTargetResponse-en) · [uk](API-UO-ClientTargetResponse-uk) · [de](API-UO-ClientTargetResponse-de) · [fr](API-UO-ClientTargetResponse-fr) · [it](API-UO-ClientTargetResponse-it) · [es](API-UO-ClientTargetResponse-es) · [zh-tw](API-UO-ClientTargetResponse-zh-tw) · [ja](API-UO-ClientTargetResponse-ja) · [ko](API-UO-ClientTargetResponse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
