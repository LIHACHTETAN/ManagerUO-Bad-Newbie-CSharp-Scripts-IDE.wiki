# UO.SetJournalLine

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

更改一行文字；一種單獨的單一參數形式指定搜尋的下限。

## 完整語法

```text
UO.SetJournalLine(StringIndex:Any, Text:Any) -> Unit
UO.SetJournalLine(index:Integer) -> Unit
UO.SetJournalLine(index:Integer, text:String) -> Unit
```

## 參數

- `index` — 對於 (index,text) 形式：目前索引來自 0，其中 0 是新行。對於(index)形式：從內部緩衝區開始處要跳過的舊行數，而不是索引Journal；0 取消限制。負的單參數界限僅限於 0。
- `StringIndex` — 在相容的雙參數註冊中命名為 index：來自 0 的當前索引 Journal。
- `text` — 現有行的新文本，包括空白行。需採用文字替換形式。
- `Text` — 相容註冊中text的相同值。

## 傳回值

Unit - 無回傳值。如果索引無效，則雙參數形式不會改變任何內容。單參數形式不會更改文字。

## 行為

- 替換是本地的，沒有任何內容發送到伺服器。保留作者/時間欄位。已選擇的文字快照保持不變，直到 Journal 或重複搜尋。
- 單參數綁定是一種已棄用的擴展：當前緩衝區中舊行的數量；當記錄被驅逐/刪除時，其含義就會發生變化。為了獲得動作之間的可靠邊界，請將 InJournalBetweenTimes 與 Now() 結合使用。
- 雙參數形式的主要參考：  。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. SetJournalLine

更改一行文字；一種單獨的單一參數形式指定搜尋的下限。

報名表：
```text
UO.SetJournalLine(index:Integer) -> Unit
UO.SetJournalLine(index:Integer, text:String) -> Unit
UO.SetJournalLine(StringIndex:Any, Text:Any) -> Unit
```

替換是本地的，沒有任何內容發送到伺服器。保留作者/時間欄位。已選擇的文字快照保持不變，直到 Journal 或重複搜尋。

測試片段C#：
```csharp
public void SetJournalLine(int index) => bridge.SetJournalLine(index);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `SetJournalLine`.

#### 2. SetJournalLine

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

單參數綁定是一種已棄用的擴展：當前緩衝區中舊行的數量；當記錄被驅逐/刪除時，其含義就會發生變化。為了獲得動作之間的可靠邊界，請將 InJournalBetweenTimes 與 Now() 結合使用。

測試片段C#：
```csharp
public void SetJournalLine(int index, string text) => bridge.SetJournalLine(index, text);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `SetJournalLine`.

#### 3. ExecuteClientApiCompatibility

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

雙參數形式的主要參考：  。

測試片段C#：
```csharp
case "setjournalline":
                    if (arguments.Length > 1) bridge.SetJournalLine(Arg(0), Text(1));
                    else bridge.SetJournalLine(Arg(0));
                    return InjectionValue.Unit;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 4. SetJournalLine

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

雙參數形式的主要參考：  。

測試片段C#：
```csharp
public void SetJournalLine(int index) => _journalLine = Math.Max(0, index);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SetJournalLine`.

#### 5. SetJournalLine

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

雙參數形式的主要參考：  。

測試片段C#：
```csharp
public void SetJournalLine(int index, string text) => Invoke(() =>
        {
            JournalEntry entry = GetJournalEntryUnsafe(index);
            if (entry != null)
            {
                entry.Text = text ?? string.Empty;
            }
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SetJournalLine`.

Unit - 無回傳值。如果索引無效，則雙參數形式不會改變任何內容。單參數形式不會更改文字。


## 範例

### 標記最後一行

```vb
# 標記最後一行
#
# 更改一行文字；一種單獨的單一參數形式指定搜尋的下限。
#
# Unit - 無回傳值。如果索引無效，則雙參數形式不執行任何操作
# 變化。單參數形式不會更改文字。

SUB Main()
    # 0－新線；第二個參數是新的全文。
    # 這會更改本地緩衝區。在讀取和寫入之間，可能會有新訊息到達；無索引
    # 是常數 ID。

    IF UO.HighJournal() >= 0 THEN
        VAR text = UO.Journal(0)
        UO.SetJournalLine(0, '[read] ' + text)
    END IF
END SUB
```

**參數與執行說明:**

- 0－新線；第二個參數是新的全文。
- 這會更改本地緩衝區。在讀取和寫入之間，可能會有新訊息到達；索引不是常數 ID。

### 將文字替換為空字串

```vb
# 將文字替換為空字串
#
# 更改一行文字；一種單獨的單一參數形式指定搜尋的下限。
#
# Unit - 無回傳值。如果索引無效，則雙參數形式不執行任何操作
# 變化。單參數形式不會更改文字。

SUB Main()
    # 空白行會取代文本，但不會刪除條目或其作者。
    # 跳過無效索引。即使 text=""，exists 也可以是 TRUE。

    UO.SetJournalLine(0, '')
    VAR text = UO.Journal(0)
    VAR exists = UO.LineIndex() >= 0
    UO.Print(STR(exists))
END SUB
```

**參數與執行說明:**

- 空白行會取代文本，但不會刪除條目或其作者。
- 跳過無效索引。即使 text=""，exists 也可以是 TRUE。

### 刪除搜尋限制

```vb
# 刪除搜尋限制
#
# 更改一行文字；一種單獨的單一參數形式指定搜尋的下限。
#
# Unit - 無回傳值。如果索引無效，則雙參數形式不執行任何操作
# 變化。單參數形式不會更改文字。

SUB Main()
    # 一個參數 0 表示不要跳過舊行；這是命令的另一種形式。
    # 搜尋不受限制且不區分大小寫。此表格不取代任何文字。

    UO.SetJournalLine(0)
    VAR found = UO.InJournal('notice', -1)
    UO.Print(STR(found))
END SUB
```

**參數與執行說明:**

- 一個參數 0 表示不要跳過舊行；這是命令的另一種形式。
- 搜尋不受限制且不區分大小寫。此表格不取代任何文字。

---

[ru](API-UO-SetJournalLine) · [en](API-UO-SetJournalLine-en) · [uk](API-UO-SetJournalLine-uk) · [de](API-UO-SetJournalLine-de) · [fr](API-UO-SetJournalLine-fr) · [it](API-UO-SetJournalLine-it) · [es](API-UO-SetJournalLine-es) · [zh-tw](API-UO-SetJournalLine-zh-tw) · [ja](API-UO-SetJournalLine-ja) · [ko](API-UO-SetJournalLine-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
