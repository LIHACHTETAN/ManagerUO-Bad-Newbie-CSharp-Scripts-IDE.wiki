[Українська](API-UO-SetJournalLine) · [Русский](RU-API-UO-SetJournalLine) · [English](EN-API-UO-SetJournalLine) · [Deutsch](DE-API-UO-SetJournalLine) · [Français](FR-API-UO-SetJournalLine) · [Italiano](IT-API-UO-SetJournalLine) · [Español](ES-API-UO-SetJournalLine) · [繁體中文](ZH-TW-API-UO-SetJournalLine) · [日本語](JA-API-UO-SetJournalLine) · [한국어](KO-API-UO-SetJournalLine)

# UO.SetJournalLine

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SetJournalLine(object? arg0);
void UO.SetJournalLine(object? arg0, object? arg1);
```

更改一行文字；一種單獨的單一參數形式指定搜尋的下限。

## 參數

- `index` — 對於表單（索引，文字）：0 中的目前索引，其中 0 是新行。對於表單（索引）：從內部緩衝區開頭跳過的舊行數，而不是索引Journal； 0 取消限制。負的單一參數界限僅限於 0。
- `StringIndex` — 相容的雙參數日誌記錄中的索引名稱：0 中的目前索引 Journal。
- `text` — 現有行的新文本，包括空白行。需採用文字替換形式。
- `Text` — 相容註冊中的相同文字值。

## 傳回值

void - 無回傳值。如果索引無效，則雙參數形式不會改變任何內容。單參數形式不會更改文字。

## 行為

- 替換是本地的，沒有任何內容發送到伺服器。保留作者/時間欄位。已選擇的文字快照保持不變，直到Journal或重複搜尋。
- 單參數綁定是一種已棄用的擴展：當前緩衝區中舊行的數量；當記錄被驅逐/刪除時，其含義就會發生變化。對於操作之間的可靠邊界，請使用 InJournalBetweenTimes 現在()。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。標記最後一行 - 直接腳本

**參數與執行流程：**

- 0 — 新線；第二個參數是新的全文。
- 這會更改本地緩衝區。在讀取和寫入之間，可能會有新訊息到達；索引不是常數ID。

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.SetJournalLine(0, "[read] " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。用空字串替換文字 - 腳本函數

**參數與執行流程：**

- 空白行會取代文本，但不會刪除條目或其作者。
- 跳過無效索引。即使使用 text=""，exists 也可以是 true。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetJournalLine(0, "");
    var text = UO.Journal(0);
    var exists = UO.LineIndex() >= 0;
    UO.Print(Convert.ToString(exists));
    return null;
}
```

### 3。刪除搜尋限制 - 腳本類

**參數與執行流程：**

- 一個參數 0 表示不要跳過舊行；這是指令的另一種形式。
- 搜尋不受限制且不區分大小寫。此表格不取代任何文字。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.SetJournalLine(0);
        var found = UO.InJournal("notice", -1);
        UO.Print(Convert.ToString(found));
        return null;
    }
}
```
