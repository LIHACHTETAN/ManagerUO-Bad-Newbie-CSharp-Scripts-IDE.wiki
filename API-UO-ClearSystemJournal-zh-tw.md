# UO.ClearSystemJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

刪除作者姓名為 System 的行。

## 完整語法

```text
UO.ClearSystemJournal() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無回傳值。不傳回刪除的行數。重置點擊計數器和當前腳本選擇。

## 行為

- 共用緩衝區可供所有腳本使用：已刪除的行不再存在。先前由其他腳本儲存的快照可能會保留，但它們的索引將變為 -1。
- System 由作者姓名識別，不區分大小寫；這是通用日誌過濾器 ClassicUO。
- 主目錄：

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

刪除作者姓名為 System 的行。此階段稱為`DeleteSystemJournal`。共用緩衝區可供所有腳本使用：已刪除的行不再存在。先前由其他腳本儲存的快照可能會保留，但它們的索引將變為 -1。 System 由作者姓名識別，不區分大小寫；這是通用日誌過濾器ClassicUO。主目錄：

```csharp
case "clearsystemjournal": bridge.DeleteSystemJournal(); SelectJournalEntry(null); return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. SelectJournalEntry

`SelectJournalEntry` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
private void SelectJournalEntry(JournalEntrySnapshot entry)
        {
            selectedJournalEntry = entry;
            foundedTextIndex = entry?.Index ?? -1;
            foundedTextId = -1;
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `SelectJournalEntry`.

#### 3. DeleteSystemJournal

`DeleteSystemJournal` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void DeleteSystemJournal() => Invoke(() =>
        {
            for (int i = JournalManager.Entries.Count - 1; i >= 0; --i)
            {
                if (string.Equals(JournalManager.Entries[i].Name, "System", StringComparison.OrdinalIgnoreCase))
                {
                    JournalManager.Entries.RemoveAt(i);
                }
            }
            _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count);
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `DeleteSystemJournal`.

外部指令的結果：Unit - 無回傳值。不傳回刪除的行數。重置點擊計數器和當前腳本選擇。


## 範例

### 清除選定的日誌區域

```vb
# 清除選定的日誌區域
#
# 刪除作者姓名為 System 的行。
#
# Unit - 無回傳值。不傳回刪除的行數。重置點擊計數器和當前腳本選擇。

SUB Main()
    # 沒有爭論。僅刪除 System 行。
    # 最後搜尋計數器變成0；Print 清除後可能會新增一行。

    # 沒有爭論。僅刪除 System 行。
    UO.ClearSystemJournal()
    VAR count = UO.LineCount()
    UO.Print('Search matches after clear: ' + STR(count))
END SUB
```

**參數與執行說明:**

- 沒有爭論。僅刪除 System 行。
- 最後搜尋計數器變成0；Print 清除後可能會新增一行。

### 等待前清除

```vb
# 等待前清除
#
# 刪除作者姓名為 System 的行。
#
# Unit - 無回傳值。不傳回刪除的行數。重置點擊計數器和當前腳本選擇。

SUB Main()
    # 清除發生在保存時間戳之前。 1000 - 以毫秒為單位的有限等待。
    # 時間戳通常足以排除舊訊息；清理也會影響其他腳本。

    # 清除發生在保存時間戳之前。 1000 - 以毫秒為單位的有限等待。
    UO.ClearSystemJournal()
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
# 刪除作者姓名為 System 的行。
#
# Unit - 無回傳值。不傳回刪除的行數。重置點擊計數器和當前腳本選擇。

SUB Main()
    # 透過目前腳本index=-1清除後，即使只是刪除了部分緩衝區。
    # 變數text儲存之前讀取的副本，而GetFoundedText已經被清除。

    # 透過目前腳本index=-1清除後，即使只是刪除了部分緩衝區。
    VAR text = UO.Journal(0)
    UO.ClearSystemJournal()
    VAR index = UO.LineIndex()
    UO.Print(STR(index))
END SUB
```

**參數與執行說明:**

- 透過目前腳本index=-1清除後，即使只是刪除了部分緩衝區。
- 變數text儲存之前讀取的副本，而GetFoundedText已經被清除。

---

[ru](API-UO-ClearSystemJournal) · [en](API-UO-ClearSystemJournal-en) · [uk](API-UO-ClearSystemJournal-uk) · [de](API-UO-ClearSystemJournal-de) · [fr](API-UO-ClearSystemJournal-fr) · [it](API-UO-ClearSystemJournal-it) · [es](API-UO-ClearSystemJournal-es) · [zh-tw](API-UO-ClearSystemJournal-zh-tw) · [ja](API-UO-ClearSystemJournal-ja) · [ko](API-UO-ClearSystemJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
