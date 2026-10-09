# UO.CancelTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

取消活動遊標並清除準備好的十字線響應。

## 完整語法

```text
UO.CancelTarget() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

## 行為

- 已發送到伺服器的回覆不會被撤回。
- 局部callback範圍取消；對於活動伺服器目標，會傳送目標取消。
- 此佇列對於客戶端來說是公共的：它的清除適用於所有流程的準備回應。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. CancelTarget

取消活動遊標並清除準備好的十字線響應。錯誤分支拋出NativeSubrutineException：程式碼中給出了條件。已發送到伺服器的回覆不會被撤回。本地callback瞄準鏡被取消；對於活動伺服器目標，會發送目標取消。此佇列對於客戶端來說是公共的：它的清除適用於所有流程的準備回應。

```csharp
else CancelTarget();
                    break;
                case "unsetcatchbag": UnsetReceivingContainer(); break;
                case "version": SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}"); break;
                case "boxhack":
                case "fixtalk":
                case "fixwalk":
                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");
                    break;
                case "shutdownwindows":
                    throw new NativeSubrutineException("shutdownwindows is intentionally blocked: scripts may not shut down Windows.");
                default:
                    throw new NativeSubrutineException($"{name}: unknown or unregistered legacy API route.");
            }
            return InjectionValue.Unit;
        }

        private static bool LegacyListEntryMatches(string entry, IReadOnlyList<InjectionValue> expected,
            bool valueStartsWithListName = true)
        {
            string[] fields = (entry ?? string.Empty).Split('|');
            if (expected == null || expected.Count == 0)
                return true;
            int offset = valueStartsWithListName ? 0 : 1;
            if (fields.Length < expected.Count + offset)
                return false;
            for (int index = 0; index < expected.Count; index++)
                if (!fields[index + offset].Equals(expected[index].ToString(),
                        StringComparison.OrdinalIgnoreCase))
                    return false;
            return true;
        }

        public void WaitGump(string triggerId)
        {
            string text = (triggerId ?? string.Empty).Trim();
            if (text.Contains('|') || text.Contains(','))
            {
                InjectionValue[] chain = text.Split(new[] { '|', ',' }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `CancelTarget`.

#### 2. CancelTarget

`CancelTarget` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段呼叫`GetWaitTargetQueue`、`IsTargeting`、`CancelTarget`。

```csharp
public void CancelTarget()
        {
            var waitTargetQueue = bridge.GetWaitTargetQueue();
            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
            else
                SystemMessage("Error: no target to cancel");
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `CancelTarget`.

#### 3. GetWaitTargetQueue

`GetWaitTargetQueue` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`GetPendingTargetSerials`。

```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetWaitTargetQueue`.

#### 4. IsTargeting

`IsTargeting` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `IsTargeting`.

#### 5. CancelTarget

`CancelTarget` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`ClearPendingTargets`。

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `CancelTarget`.

外部指令的結果：Unit - 無回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。


## 範例

### 去除準備工作

```vb
# 去除準備工作
#
# 取消活動遊標並清除準備好的十字線響應。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # 沒有爭論。
    # 對 self 的待處理回應被刪除。

    # 沒有爭論。
    UO.WaitTargetSelf()
    UO.CancelTarget()
END SUB
```

**參數與執行說明:**

- 沒有爭論。
- 對 self 的待處理回應被刪除。

### 替換之前準備好的點

```vb
# 替換之前準備好的點
#
# 取消活動遊標並清除準備好的十字線響應。
#
# Unit - 沒有回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。相容表單的元資料 Any 不會變更實際結果 Unit。

SUB Main()
    # 1445/1690/0 是世界上新點的範例。
    # 在設定新目標之前，舊的答案將會被刪除。

    # 1445/1690/0 是世界上新點的範例。
    UO.CancelTarget()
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
# 取消活動遊標並清除準備好的十字線響應。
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
        UO.CancelTarget()
    END IF
END SUB
```

**參數與執行說明:**

- WAIT=1000 ms 是此範例的限制。
- 檢查的是剩餘隊列，不是技能成功。如果沒有伺服器十字線，下一個外部命令將不會收到舊的回應。

---

[ru](API-UO-CancelTarget) · [en](API-UO-CancelTarget-en) · [uk](API-UO-CancelTarget-uk) · [de](API-UO-CancelTarget-de) · [fr](API-UO-CancelTarget-fr) · [it](API-UO-CancelTarget-it) · [es](API-UO-CancelTarget-es) · [zh-tw](API-UO-CancelTarget-zh-tw) · [ja](API-UO-CancelTarget-ja) · [ko](API-UO-CancelTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
