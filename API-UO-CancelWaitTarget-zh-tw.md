# UO.CancelWaitTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

清除準備好的十字準線響應。

## 完整語法

```text
UO.CancelWaitTarget() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

## 行為

- 已發送到伺服器的回覆不會被撤回。
- 開啟的遊標保持活動狀態；稍後可以手動處理。
- 此佇列對於客戶端來說是公共的：它的清除適用於所有流程的準備回應。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

清除準備好的十字準線響應。此階段稱為`CancelWaitTarget`。已發送到伺服器的回覆不會被撤回。開啟的遊標保持活動狀態；稍後可以手動處理。此佇列對於客戶端來說是公共的：它的清除適用於所有流程的準備回應。

```csharp
case "cancelwaittarget": bridge.CancelWaitTarget(); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. CancelWaitTarget

`CancelWaitTarget` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void CancelWaitTarget() => Invoke(_manager.ClearPendingTargets);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `CancelWaitTarget`.

外部指令的結果：Unit - 無回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。


## 範例

### 去除準備工作

```vb
# 去除準備工作
#
# 清除準備好的十字準線響應。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # 沒有爭論。
    # 對 self 的待處理回應被刪除。

    # 沒有爭論。
    UO.WaitTargetSelf()
    UO.CancelWaitTarget()
END SUB
```

**參數與執行說明:**

- 沒有爭論。
- 對 self 的待處理回應被刪除。

### 替換之前準備好的點

```vb
# 替換之前準備好的點
#
# 清除準備好的十字準線響應。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # 1445/1690/0 是世界上新點的範例。
    # 在設定新目標之前，舊的答案將會被刪除。

    # 1445/1690/0 是世界上新點的範例。
    UO.CancelWaitTarget()
    UO.WaitTargetXYZ(1445, 1690, 0)
END SUB
```

**參數與執行說明:**

- 1445/1690/0 是世界上新點的範例。
- 在設定新目標之前，舊的答案將會被刪除。

### 超時後拒絕

```vb
# 超時後拒絕
#
# 清除準備好的十字準線響應。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # WAIT=1000 ms 是此範例的限制。
    # 檢查的是剩餘隊列，不是技能成功。如果沒有伺服器十字線，下一個外部命令將不會收到舊的回應。

    # WAIT=1000 ms 是此範例的限制。
    UO.WaitTargetSelf()
    UO.UseSkill('Anatomy')
    WAIT(1000)
    IF UO.IsWaitTargetActive() THEN
        UO.CancelWaitTarget()
    END IF
END SUB
```

**參數與執行說明:**

- WAIT=1000 ms 是此範例的限制。
- 檢查的是剩餘隊列，不是技能成功。如果沒有伺服器十字線，下一個外部命令將不會收到舊的回應。

---

[ru](API-UO-CancelWaitTarget) · [en](API-UO-CancelWaitTarget-en) · [uk](API-UO-CancelWaitTarget-uk) · [de](API-UO-CancelWaitTarget-de) · [fr](API-UO-CancelWaitTarget-fr) · [it](API-UO-CancelWaitTarget-it) · [es](API-UO-CancelWaitTarget-es) · [zh-tw](API-UO-CancelWaitTarget-zh-tw) · [ja](API-UO-CancelWaitTarget-ja) · [ko](API-UO-CancelWaitTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
