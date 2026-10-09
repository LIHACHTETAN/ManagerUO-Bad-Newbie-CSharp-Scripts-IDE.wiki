# UO.WaitTargetLast

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

透過別名 lasttarget 準備對下一個伺服器目標的回應。

## 完整語法

```text
UO.WaitTargetLast() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

## 行為

- 團隊只準備回應：它本身不使用物品、技能或咒語。下一個伺服器目標在處理客戶端訊框時接收準備好的目標。
- 連續的呼叫形成一個公共的客戶端隊列。物件和座標目標一次處理一個；本地選擇視窗 ClientRequest*/Info/container 不消耗它。
- CancelWaitTarget 清除佇列。 TerminateAll 徹底清潔；停止仍在運作的過程也會使其自身的待處理回應無效。完成一個簡短的程序通常不會取消準備好的目標。
- 發送回應並不保證伺服器上的操作：它會檢查物件的範圍、可存取性、可見性和操作規則。要進行控制，請使用遊戲結果和日誌。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. WaitTargetLast

透過別名 lasttarget 準備對下一個伺服器目標的回應。

報名表：
```text
UO.WaitTargetLast() -> Unit
```

團隊只準備回應：它本身不使用物品、技能或咒語。下一個伺服器目標在處理客戶端訊框時接收準備好的目標。

測試片段C#：
```csharp
public void WaitTargetLast() => WaitTargetObject("lasttarget");
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitTargetLast`.

Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。


## 範例

### 準備目標

```vb
# 準備目標
#
# 透過別名 lasttarget 準備對下一個伺服器目標的回應。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false，
# serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # 沒有爭論；使用lasttarget。
    # 該命令本身不會打開瞄準器並執行操作。

    UO.WaitTargetLast()
END SUB
```

**參數與執行說明:**

- 沒有爭論；使用lasttarget。
- 該命令本身不會打開瞄準器並執行操作。

### 檢查所選物件是否存在

```vb
# 檢查所選物件是否存在
#
# 透過別名 lasttarget 準備對下一個伺服器目標的回應。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false，
# serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # lasttarget 必須解析為該技能的已載入角色。
    # Exists檢查消除未知物體；選擇物件類型和技能有效性
    # 保留腳本條件。

    IF UO.Exists('lasttarget') THEN
        UO.CancelWaitTarget()
        UO.WaitTargetLast()
        UO.UseSkill('Anatomy')
    END IF
END SUB
```

**參數與執行說明:**

- lasttarget 必須解析為該技能的已載入角色。
- Exists檢查消除未知物體；物件類型和技能有效性的選擇仍然是腳本條件。

### 取消已準備好的目標

```vb
# 取消已準備好的目標
#
# 透過別名 lasttarget 準備對下一個伺服器目標的回應。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false，
# serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # IsWaitTargetActive 檢查回應佇列。
    # CancelWaitTarget 刪除準備工作而不關閉已開啟的自訂範圍。

    UO.WaitTargetLast()
    IF UO.IsWaitTargetActive() THEN
        UO.CancelWaitTarget()
    END IF
END SUB
```

**參數與執行說明:**

- IsWaitTargetActive 檢查回應佇列。
- CancelWaitTarget 刪除準備工作而不關閉已開啟的自訂範圍。

---

[ru](API-UO-WaitTargetLast) · [en](API-UO-WaitTargetLast-en) · [uk](API-UO-WaitTargetLast-uk) · [de](API-UO-WaitTargetLast-de) · [fr](API-UO-WaitTargetLast-fr) · [it](API-UO-WaitTargetLast-it) · [es](API-UO-WaitTargetLast-es) · [zh-tw](API-UO-WaitTargetLast-zh-tw) · [ja](API-UO-WaitTargetLast-ja) · [ko](API-UO-WaitTargetLast-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
