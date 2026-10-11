[Українська](API-UO-DeleteJournal) · [Русский](RU-API-UO-DeleteJournal) · [English](EN-API-UO-DeleteJournal) · [Deutsch](DE-API-UO-DeleteJournal) · [Français](FR-API-UO-DeleteJournal) · [Italiano](IT-API-UO-DeleteJournal) · [Español](ES-API-UO-DeleteJournal) · [繁體中文](ZH-TW-API-UO-DeleteJournal) · [日本語](JA-API-UO-DeleteJournal) · [한국어](KO-API-UO-DeleteJournal)

# UO.DeleteJournal

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.DeleteJournal();
void UO.DeleteJournal(object? arg0);
```

從共用本機日誌中刪除行。

## 參數

- `text` — 透過 | 搜尋到的子字串或多個替代項，例如 success|failed。每個替代項邊緣的空格將被刪除，空替代項將被跳過。這是純文本，而不是正規表示式。使用非空模板。僅對DeleteJournal可選：傳輸時，以不區分大小寫的方式刪除匹配的字串；如果沒有參數，整個緩衝區將被刪除。

## 傳回值

void - 無回傳值。不傳回刪除的行數。重置點擊計數器和當前腳本選擇。

## 行為

- 共用緩衝區可供所有腳本使用：已刪除的行不再存在。先前由其他腳本保存的快照可能會保留，但它們的索引將變為-1。
- 如果沒有文字過濾器，整個 Classic UO 緩衝區都會被清除，包括 System.本地日誌檔案和伺服器訊息不會被刪除。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。清除選定的日誌區域 - 直接腳本

**參數與執行流程：**

- 沒有爭論。共享緩衝區的所有行都被刪除。
- 最後的搜尋計數器變成0； Print 清除後可以新增一行。

```csharp
UO.DeleteJournal();
var count = UO.LineCount();
UO.Print("Search matches after clear: " + Convert.ToString(count));
```

### 2。等待前清除 - 腳本函數

**參數與執行流程：**

- 清除發生在保存時間戳之前。 1000 - 以毫秒為單位的有限等待。
- 時間戳通常足以排除舊訊息；清理也會影響其他腳本。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DeleteJournal();
    var started = Now();
    var found = UO.WaitJournalLine(started, "notice", 1000);
    UO.Print(Convert.ToString(found));
    return null;
}
```

### 3。檢查重置所選條目 - 腳本類

**參數與執行流程：**

- 透過目前腳本清理後index=-1，即使只刪除了部分緩衝區。
- 文字變數儲存了先前讀取的副本，而GetFoundedText已經被清除。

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
        var text = UO.Journal(0);
        UO.DeleteJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```

### 4。僅刪除匹配的文字 - 直接腳本

**參數與執行流程：**

- 文字包含兩個子字串。其中任何行都會被刪除，而不考慮大小寫；其餘訊息仍然存在。
- 如果刪除後沒有新的符合訊息，found=0。此實作中的空模式會匹配所有字串。

```csharp
UO.DeleteJournal("notice|warning");
var found = UO.InJournal("notice|warning", -1);
UO.Print(Convert.ToString(found));
```
