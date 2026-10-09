# UO.GetAutoSellDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從客戶檔案中讀取當前的自動銷售延遲。

## 完整語法

```text
UO.GetAutoSellDelay() -> Any
```

## 參數

沒有參數。

## 傳回值

Integer - 目前延遲（以毫秒為單位）。 setter所記錄的值僅限於0…65535。 0表示無額外延遲；這不是錯誤。如果沒有載入的設定文件，則傳回 3。讀取不會返回商品數量或確認交易。

## 行為

- 此設定對於目前設定檔是通用的：另一個腳本或 UI 中的變更在下次讀取時可見。零是一個有效的設置，不是丟失資料的標誌，也不是返回舊腳本快取的原因。
- 預設值為 3 毫秒。發送自動操作後，管理員設定下一次允許操作的時間。此通道不處理較早到達的供應商清單； getter 不會觸發等待，也不會發送買入/賣出本身。
- 這不是 MassMove、Drag/Drop 或手動交易的延遲。調度下一個延遲時套用新值；已指派的時刻不會重新計算。
- 主目錄： 和 

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

從客戶檔案中讀取當前的自動銷售延遲。此階段稱為`GetAutoSellDelay`。此設定對於目前設定檔是通用的：另一個腳本或 UI 中的變更在下次讀取時可見。零是一個有效的設置，不是丟失資料的標誌，也不是返回舊腳本快取的原因。預設值為 3 毫秒。發送自動操作後，管理員設定下一次允許操作的時間。此通道不處理較早到達的供應商清單； getter 不會觸發等待，也不會發送買入/賣出訊號。這不是 MassMove、Drag/Drop 或手動交易的延遲。調度下一個延遲時套用新值；已指派的時刻不會重新計算。主目錄： 和 

```csharp
case "getautoselldelay":
                    return new InjectionValue(bridge.GetAutoSellDelay());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetAutoSellDelay

`GetAutoSellDelay` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetAutoSellDelay() => Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoSellDelay ?? 3);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetAutoSellDelay`.

外部指令的結果：Integer - 目前延遲（以毫秒為單位）。 setter所記錄的值僅限於0…65535。 0表示無額外延遲；這不是錯誤。如果沒有載入的設定文件，則傳回 3。讀取不會返回商品數量或確認交易。


## 範例

### 顯示當前延遲時間

```vb
# 顯示當前延遲時間
#
# 從客戶檔案中讀取當前的自動銷售延遲。
#
# Integer - 目前延遲（以毫秒為單位）。 setter所記錄的值僅限於0…65535。 0表示無額外延遲；這不是錯誤。如果沒有載入的設定文件，則傳回
# 3。讀取不會返回商品數量或確認交易。

SUB Main()
    # 沒有爭論。 delay — 時間（以毫秒為單位）。
    # 該值反映了調用時的設定檔。儲存的VAR以後不會更新。

    # 沒有爭論。 delay — 時間（以毫秒為單位）。
    VAR delay = UO.GetAutoSellDelay()
    UO.Print('Delay ms: ' + STR(delay))
END SUB
```

**參數與執行說明:**

- 沒有爭論。 delay — 時間（以毫秒為單位）。
- 該值反映了調用時的設定檔。儲存的VAR以後不會更新。

### 更改設定並讀取極限值

```vb
# 更改設定並讀取極限值
#
# 從客戶檔案中讀取當前的自動銷售延遲。
#
# Integer - 目前延遲（以毫秒為單位）。 setter所記錄的值僅限於0…65535。 0表示無額外延遲；這不是錯誤。如果沒有載入的設定文件，則傳回
# 3。讀取不會返回商品數量或確認交易。

SUB Main()
    # setter 接收 70000 ms；允許的最大值為 65535。此範例更改設定檔設定。
    # 載入設定檔時，actual 必須包含 65535。 Getter 傳回實際的約束值而不是原始參數 70000。

    # setter 接收 70000 ms；允許的最大值為 65535。此範例更改設定檔設定。
    UO.SetAutoSellDelay(70000)
    VAR actual = UO.GetAutoSellDelay()
    UO.Print(STR(actual))
END SUB
```

**參數與執行說明:**

- setter 接收 70000 ms；允許的最大值為 65535。此範例更改設定檔設定。
- 載入設定檔時，actual 必須包含 65535。 Getter 傳回實際的約束值而不是原始參數 70000。

### 區分零延遲和非零延遲

```vb
# 區分零延遲和非零延遲
#
# 從客戶檔案中讀取當前的自動銷售延遲。
#
# Integer - 目前延遲（以毫秒為單位）。 setter所記錄的值僅限於0…65535。 0表示無額外延遲；這不是錯誤。如果沒有載入的設定文件，則傳回
# 3。讀取不會返回商品數量或確認交易。

SUB Main()
    # 明確檢查零。此範例不會變更設定檔。
    # 零延遲並不意味著操作已完成。交易結果請查看遊戲物件。

    # 明確檢查零。此範例不會變更設定檔。
    VAR current = UO.GetAutoSellDelay()
    IF current = 0 THEN
        UO.Print('No additional delay')
    ELSE
        UO.Print('Delay: ' + STR(current) + ' ms')
    END IF
END SUB
```

**參數與執行說明:**

- 明確檢查零。此範例不會變更設定檔。
- 零延遲並不意味著操作已完成。交易結果請查看遊戲物件。

---

[ru](API-UO-GetAutoSellDelay) · [en](API-UO-GetAutoSellDelay-en) · [uk](API-UO-GetAutoSellDelay-uk) · [de](API-UO-GetAutoSellDelay-de) · [fr](API-UO-GetAutoSellDelay-fr) · [it](API-UO-GetAutoSellDelay-it) · [es](API-UO-GetAutoSellDelay-es) · [zh-tw](API-UO-GetAutoSellDelay-zh-tw) · [ja](API-UO-GetAutoSellDelay-ja) · [ko](API-UO-GetAutoSellDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
