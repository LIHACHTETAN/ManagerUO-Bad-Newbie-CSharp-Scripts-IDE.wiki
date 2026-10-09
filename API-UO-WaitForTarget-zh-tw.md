# UO.WaitForTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

等待活動目標遊標在超時時間內出現。

## 完整語法

```text
UO.WaitForTarget(MaxWaitTimeMS:Any) -> Any
```

## 參數

- `MaxWaitTimeMS` — 最長等待時間（以毫秒為單位）。零和負值會立即進行檢查；這不是無休止的等待。

## 傳回值

Integer 1 — 驗證期間遊標處於活動狀態； 0 - 無遊標逾時。當地的callback瞄準鏡也滿足了這個測試。這並不是對準備好的WaitTarget的使用的確認：自動回應可能在檢查之前已經用完遊標。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 檢查在腳本執行緒中暫停最多 25 毫秒，並且可以透過停止來中斷。
- 該方法本身不會建立十字準線或選擇目標。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

等待活動目標遊標在超時時間內出現。

報名表：
```text
UO.WaitForTarget(MaxWaitTimeMS:Any) -> Any
```

檢查在腳本執行緒中暫停最多 25 毫秒，並且可以透過停止來中斷。

測試片段C#：
```csharp
case "waitfortarget": return new InjectionValue(bridge.WaitUntilTargeting(Arg(0)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. WaitUntilTargeting

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

該方法本身不會建立十字準線或選擇目標。

測試片段C#：
```csharp
public int WaitUntilTargeting(int maxWaitMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, maxWaitMs));
            do
            {
                if (IsTargeting() != 0) return 1;
                if (DateTime.UtcNow >= deadline) return 0;
                Wait(Math.Min(25, Math.Max(1, maxWaitMs)));
            } while (true);
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `WaitUntilTargeting`.

Integer 1 — 驗證期間遊標處於活動狀態； 0 - 無遊標逾時。當地的callback瞄準鏡也滿足了這個測試。這並不是對準備好的WaitTarget的使用的確認：自動回應可能在檢查之前已經用完遊標。


## 範例

### 期待技能視線

```vb
# 期待技能視線
#
# 等待活動目標遊標在超時時間內出現。
#
# Integer 1 — 測試期間遊標處於活動狀態； 0 - 無遊標逾時。當地的
# callback瞄準鏡也滿足了這項測試。這不是使用證明
# WaitTarget編寫：自動回應可能在檢查之前就已經用完遊標了。

SUB Main()
    # MaxWaitTimeMS=3000，則選擇self。
    # WaitTargetSelf 未預設：此範例明確回答。

    UO.UseSkill('Anatomy')
    IF UO.WaitForTarget(3000) THEN
        UO.TargetToObject('self')
    END IF
END SUB
```

**參數與執行說明:**

- MaxWaitTimeMS=3000，則選擇self。
- WaitTargetSelf 未預設：此範例明確回答。

### 一張支票

```vb
# 一張支票
#
# 等待活動目標遊標在超時時間內出現。
#
# Integer 1 — 測試期間遊標處於活動狀態； 0 - 無遊標逾時。當地的
# callback瞄準鏡也滿足了這項測試。這不是使用證明
# WaitTarget編寫：自動回應可能在檢查之前就已經用完遊標了。

SUB Main()
    # MaxWaitTimeMS=0.
    # ready - 1 或 0；沒有長時間的停頓。

    VAR ready = UO.WaitForTarget(0)
    UO.Print(STR(ready))
END SUB
```

**參數與執行說明:**

- MaxWaitTimeMS=0.
- ready - 1 或 0；沒有長時間的停頓。

### 處理超時

```vb
# 處理超時
#
# 等待活動目標遊標在超時時間內出現。
#
# Integer 1 — 測試期間遊標處於活動狀態； 0 - 無遊標逾時。當地的
# callback瞄準鏡也滿足了這項測試。這不是使用證明
# WaitTarget編寫：自動回應可能在檢查之前就已經用完遊標了。

SUB Main()
    # 500 - 半秒。
    # 缺少視線可能意味著動作或其自動處理失敗：檢查
    # 遊戲雜誌。

    IF UO.WaitForTarget(500) = 0 THEN
        UO.CancelWaitTarget()
        UO.Print('Cursor did not arrive')
    END IF
END SUB
```

**參數與執行說明:**

- 500 - 半秒。
- 沒有視線可能意味著操作失敗或正在自動處理：檢查遊戲日誌。

---

[ru](API-UO-WaitForTarget) · [en](API-UO-WaitForTarget-en) · [uk](API-UO-WaitForTarget-uk) · [de](API-UO-WaitForTarget-de) · [fr](API-UO-WaitForTarget-fr) · [it](API-UO-WaitForTarget-it) · [es](API-UO-WaitForTarget-es) · [zh-tw](API-UO-WaitForTarget-zh-tw) · [ja](API-UO-WaitForTarget-ja) · [ko](API-UO-WaitForTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
