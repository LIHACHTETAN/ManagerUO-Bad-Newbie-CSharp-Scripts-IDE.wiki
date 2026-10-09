# UO.SetAutoSellDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

設定自動銷售延遲並儲存目前設定檔。

## 完整語法

```text
UO.SetAutoSellDelay(Value:Any) -> Unit
```

## 參數

- `Value` — 所需的毫秒數。負值限制為0，大於65535的值限制為數字65535。 0 停用額外延遲，但不停用自動交易本身。

## 傳回值

Unit - 無回傳值。在單獨的線路上調用，然後使用 GetAutoSellDelay() 讀取有效設定。如果沒有設定文件，setter 不會儲存任何內容；getter在此狀態下給予標準3毫秒。

## 行為

- 此設定對於目前設定檔是通用的：另一個腳本或 UI 中的變更在下次讀取時可見。零是一個有效的設置，不是丟失資料的標誌，也不是返回舊腳本快取的原因。
- 預設值為 3 毫秒。發送自動操作後，管理員設定下一次允許操作的時間。此通道不處理較早到達的供應商清單； getter 不會觸發等待，也不會發送買入/賣出本身。
- 這不是 MassMove、Drag/Drop 或手動交易的延遲。調度下一個延遲時套用新值；已指派的時刻不會重新計算。
- 主目錄： 和 
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

設定自動銷售延遲並儲存目前設定檔。

報名表：
```text
UO.SetAutoSellDelay(Value:Any) -> Unit
```

此設定對於目前設定檔是通用的：另一個腳本或 UI 中的變更在下次讀取時可見。零是一個有效的設置，不是丟失資料的標誌，也不是返回舊腳本快取的原因。

測試片段C#：
```csharp
case "setautoselldelay":
                    state.AutoSellDelay = Math.Max(0, Arg(0));
                    bridge.SetAutoSellDelay(state.AutoSellDelay);
                    return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. SetAutoSellDelay

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

預設值為 3 毫秒。發送自動操作後，管理員設定下一次允許操作的時間。此通道不處理較早到達的供應商清單； getter 不會觸發等待，也不會發送買入/賣出訊號。

測試片段C#：
```csharp
public void SetAutoSellDelay(int value) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null) return;
            ProfileManager.CurrentProfile.BackNewbieAutoSellDelay = Math.Clamp(value, 0, ushort.MaxValue);
            ProfileManager.SaveCurrentProfile();
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SetAutoSellDelay`.

Unit - 無回傳值。在單獨的線路上調用，然後使用 GetAutoSellDelay() 讀取有效設定。如果沒有設定文件，setter 不會儲存任何內容；getter在此狀態下給予標準3毫秒。


## 範例

### 設定間隔 350 ms

```vb
# 設定間隔 350 ms
#
# 設定自動銷售延遲並儲存目前設定檔。
#
# Unit - 無回傳值。撥打單獨的線路，然後使用
# GetAutoSellDelay()讀取目前設定。如果沒有 setter 設定文件，則什麼都沒有
# 節省；該狀態的 getter 給出標準 3 毫秒。

SUB Main()
    # Value=350 - 允許的自動操作之間的毫秒數。
    # 該設定保存在目前設定檔中，並且對其他腳本可見。

    UO.SetAutoSellDelay(350)
    UO.Print(STR(UO.GetAutoSellDelay()))
END SUB
```

**參數與執行說明:**

- Value=350 - 允許的自動操作之間的毫秒數。
- 該設定保存在目前設定檔中，並且對其他腳本可見。

### 消除額外延遲

```vb
# 消除額外延遲
#
# 設定自動銷售延遲並儲存目前設定檔。
#
# Unit - 無回傳值。撥打單獨的線路，然後使用
# GetAutoSellDelay()讀取目前設定。如果沒有 setter 設定文件，則什麼都沒有
# 節省；該狀態的 getter 給出標準 3 毫秒。

SUB Main()
    # Value=0有獨立意義；不被先前的非零值取代。
    # 僅延遲發生變化。設定規則、清單和通用自動交易開關
    # 分別。

    UO.SetAutoSellDelay(0)
    VAR actual = UO.GetAutoSellDelay()
    IF actual = 0 THEN
        UO.Print('Delay disabled')
    END IF
END SUB
```

**參數與執行說明:**

- Value=0有獨立意義；不被先前的非零值取代。
- 僅延遲發生變化。規則、清單和一般自動交易開關是單獨設定的。

### 應用計算值

```vb
# 應用計算值
#
# 設定自動銷售延遲並儲存目前設定檔。
#
# Unit - 無回傳值。撥打單獨的線路，然後使用
# GetAutoSellDelay()讀取目前設定。如果沒有 setter 設定文件，則什麼都沒有
# 節省；該狀態的 getter 給出標準 3 毫秒。

SUB Main()
    # requested=70000 超出最大值。 applied在setter的限制之後讀取設定檔。
    # 載入設定檔後，結果將為 65535。若要恢復到標準延遲，請明確調用
    # setter 與 3。

    VAR requested = 70000
    UO.SetAutoSellDelay(requested)
    VAR applied = UO.GetAutoSellDelay()
    UO.Print('Requested: ' + STR(requested))
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**參數與執行說明:**

- requested=70000 超出最大值。 applied在setter的限制之後讀取設定檔。
- 載入設定檔後，結果將為 65535。若要恢復到標準延遲，請使用 3 明確呼叫 setter。

---

[ru](API-UO-SetAutoSellDelay) · [en](API-UO-SetAutoSellDelay-en) · [uk](API-UO-SetAutoSellDelay-uk) · [de](API-UO-SetAutoSellDelay-de) · [fr](API-UO-SetAutoSellDelay-fr) · [it](API-UO-SetAutoSellDelay-it) · [es](API-UO-SetAutoSellDelay-es) · [zh-tw](API-UO-SetAutoSellDelay-zh-tw) · [ja](API-UO-SetAutoSellDelay-ja) · [ko](API-UO-SetAutoSellDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
