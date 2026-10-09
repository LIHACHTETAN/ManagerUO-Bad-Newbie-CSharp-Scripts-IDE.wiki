# UO.ChangeJournalLength

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

變更保留的客戶端日誌歷史記錄限制。

## 完整語法

```text
UO.ChangeJournalLength(newLength:Any) -> Unit
```

## 參數

- `newLength` — 要轉換為 Integer 的記錄數。 Runtime以下範圍至1；JournalManager 限制高於 Constants.MAX_JOURNAL_HISTORY_COUNT。

## 傳回值

Unit - 沒有回傳值。

## 行為

- 儲存state.JournalLength，然後呼叫SetJournalLength。 JournalManager 透過刪除最舊的條目直至新的限制來減少現有歷史記錄。過濾條目和日誌顯示是獨立的機制。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteLegacyManualAlias

變更保留的客戶端日誌歷史記錄限制。此階段稱為`SetJournalLength`。 `JournalLength` 的狀態被讀取或改變。儲存state.JournalLength，然後呼叫SetJournalLength。 JournalManager 透過刪除最舊的條目直至新的限制來減少現有歷史記錄。過濾條目和日誌顯示是獨立的機制。

```csharp
case "changejournallength": state.JournalLength = Math.Max(1, Arg(0, 100)); bridge.SetJournalLength(state.JournalLength); break;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. SetJournalLength

`SetJournalLength` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`SetJournalLength`。

```csharp
public void SetJournalLength(int length) => Invoke(() => _manager.SetJournalLength(length));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SetJournalLength`.

#### 3. SetYokoHistoryLimit

`SetYokoHistoryLimit` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
internal static void SetYokoHistoryLimit(int length)
        {
            _yokoHistoryLimit = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);
            while (Entries.Count > _yokoHistoryLimit)
                Entries.RemoveFromFront();
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; 功能 `SetYokoHistoryLimit`.

#### 4. SetJournalLength

`SetJournalLength` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
internal void SetJournalLength(int length)
        {
            _journalLength = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);
            JournalManager.SetYokoHistoryLimit(_journalLength);
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 功能 `SetJournalLength`.

外部指令的結果：Unit - 無回傳值。


## 範例

### 100 記錄的歷史記錄

```vb
# 100 記錄的歷史記錄
#
# 變更保留的客戶端日誌歷史記錄限制。
#
# Unit - 沒有回傳值。

SUB Main()
    # 新的限制限制了保存的記錄數量。

    # 新的限制限制了保存的記錄數量。
    UO.ChangeJournalLength(100)
END SUB
```

**參數與執行說明:**

- 新的限制限制了保存的記錄數量。

### 歷史最少

```vb
# 歷史最少
#
# 變更保留的客戶端日誌歷史記錄限制。
#
# Unit - 沒有回傳值。

SUB Main()
    # 當限制減少時，舊條目將被刪除。

    # 當限制減少時，舊條目將被刪除。
    UO.ChangeJournalLength(1)
END SUB
```

**參數與執行說明:**

- 當限制減少時，舊條目將被刪除。

### 零輸入

```vb
# 零輸入
#
# 變更保留的客戶端日誌歷史記錄限制。
#
# Unit - 沒有回傳值。

SUB Main()
    # 零被標準化為 1 而不是清除日誌。

    # 零被標準化為 1 而不是清除日誌。
    UO.ChangeJournalLength(0)
END SUB
```

**參數與執行說明:**

- 零被標準化為 1 而不是清除日誌。

---

[ru](API-UO-ChangeJournalLength) · [en](API-UO-ChangeJournalLength-en) · [uk](API-UO-ChangeJournalLength-uk) · [de](API-UO-ChangeJournalLength-de) · [fr](API-UO-ChangeJournalLength-fr) · [it](API-UO-ChangeJournalLength-it) · [es](API-UO-ChangeJournalLength-es) · [zh-tw](API-UO-ChangeJournalLength-zh-tw) · [ja](API-UO-ChangeJournalLength-ja) · [ko](API-UO-ChangeJournalLength-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
