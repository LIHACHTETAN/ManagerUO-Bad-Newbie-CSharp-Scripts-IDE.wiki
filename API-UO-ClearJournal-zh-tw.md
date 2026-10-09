# UO.ClearJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從共用本機日誌中刪除行。

## 完整語法

```text
UO.ClearJournal() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無回傳值。不傳回刪除的行數。重置點擊計數器和當前腳本選擇。

## 行為

- 共用緩衝區可供所有腳本使用：已刪除的行不再存在。先前由其他腳本儲存的快照可能會保留，但它們的索引將變為 -1。
- 如果沒有文字過濾器，整個緩衝區 Classic UO 都會被清除，包括 System。本機日誌檔案和伺服器訊息不會被刪除。
- 主目錄：

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

從共用本機日誌中刪除行。共用緩衝區可供所有腳本使用：已刪除的行不再存在。先前由其他腳本儲存的快照可能會保留，但它們的索引將變為 -1。如果沒有文字過濾器，整個緩衝區 Classic UO 都會被清除，包括 System。本機日誌檔案和伺服器訊息不會被刪除。主目錄：

```csharp
case "clearjournal": DeleteJournal(); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. DeleteJournal

`DeleteJournal` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`DeleteJournal`。

```csharp
public void DeleteJournal()
        {
            bridge.DeleteJournal();
            SelectJournalEntry(null);
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `DeleteJournal`.

#### 3. DeleteJournal

`DeleteJournal` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void DeleteJournal(InjectionValue text) => DeleteJournal((string)text);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `DeleteJournal`.

#### 4. DeleteJournal

`DeleteJournal` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`DeleteJournal`。

```csharp
public void DeleteJournal(string text)
        {
            bridge.DeleteJournal(text);
            SelectJournalEntry(null);
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `DeleteJournal`.

#### 5. DeleteJournal

`DeleteJournal` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void DeleteJournal() => Invoke(() =>
        {
            JournalManager.Entries.Clear();
            _journalLine = 0;
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `DeleteJournal`.

#### 6. DeleteJournal

`DeleteJournal` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void DeleteJournal(string text) => Invoke(() =>
        {
            string[] patterns = SplitPatterns(text);
            for (int i = JournalManager.Entries.Count - 1; i >= 0; --i)
            {
                if (Matches(JournalManager.Entries[i].Text, patterns))
                {
                    JournalManager.Entries.RemoveAt(i);
                }
            }
            _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count);
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `DeleteJournal`.

外部指令的結果：Unit - 無回傳值。不傳回刪除的行數。重置點擊計數器和當前腳本選擇。


## 範例

### 清除選定的日誌區域

```vb
# 清除選定的日誌區域
#
# 從共用本機日誌中刪除行。
#
# Unit - 無回傳值。不傳回刪除的行數。重置點擊計數器和當前腳本選擇。

SUB Main()
    # 沒有爭論。共享緩衝區的所有行都被刪除。
    # 最後搜尋計數器變成0；Print 清除後可能會新增一行。

    # 沒有爭論。共享緩衝區的所有行都被刪除。
    UO.ClearJournal()
    VAR count = UO.LineCount()
    UO.Print('Search matches after clear: ' + STR(count))
END SUB
```

**參數與執行說明:**

- 沒有爭論。共享緩衝區的所有行都被刪除。
- 最後搜尋計數器變成0；Print 清除後可能會新增一行。

### 等待前清除

```vb
# 等待前清除
#
# 從共用本機日誌中刪除行。
#
# Unit - 無回傳值。不傳回刪除的行數。重置點擊計數器和當前腳本選擇。

SUB Main()
    # 清除發生在保存時間戳之前。 1000 - 以毫秒為單位的有限等待。
    # 時間戳通常足以排除舊訊息；清理也會影響其他腳本。

    # 清除發生在保存時間戳之前。 1000 - 以毫秒為單位的有限等待。
    UO.ClearJournal()
    VAR started = Now()
    VAR found = UO.WaitJournalLine(started, 'notice', 1000)
    UO.Print(STR(found))
END SUB
```

**參數與執行說明:**

- 清除發生在保存時間戳之前。 1000 - 以毫秒為單位的有限等待。
- 時間戳通常足以排除舊訊息；清理也會影響其他腳本。

### 檢查重置所選條目

```vb
# 檢查重置所選條目
#
# 從共用本機日誌中刪除行。
#
# Unit - 無回傳值。不傳回刪除的行數。重置點擊計數器和當前腳本選擇。

SUB Main()
    # 透過目前腳本index=-1清除後，即使只是刪除了部分緩衝區。
    # 變數text儲存之前讀取的副本，而GetFoundedText已經被清除。

    # 透過目前腳本index=-1清除後，即使只是刪除了部分緩衝區。
    VAR text = UO.Journal(0)
    UO.ClearJournal()
    VAR index = UO.LineIndex()
    UO.Print(STR(index))
END SUB
```

**參數與執行說明:**

- 透過目前腳本index=-1清除後，即使只是刪除了部分緩衝區。
- 變數text儲存之前讀取的副本，而GetFoundedText已經被清除。

---

[ru](API-UO-ClearJournal) · [en](API-UO-ClearJournal-en) · [uk](API-UO-ClearJournal-uk) · [de](API-UO-ClearJournal-de) · [fr](API-UO-ClearJournal-fr) · [it](API-UO-ClearJournal-it) · [es](API-UO-ClearJournal-es) · [zh-tw](API-UO-ClearJournal-zh-tw) · [ja](API-UO-ClearJournal-ja) · [ko](API-UO-ClearJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
