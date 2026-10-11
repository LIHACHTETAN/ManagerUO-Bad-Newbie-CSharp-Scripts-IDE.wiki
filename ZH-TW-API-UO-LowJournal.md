[Українська](API-UO-LowJournal) · [Русский](RU-API-UO-LowJournal) · [English](EN-API-UO-LowJournal) · [Deutsch](DE-API-UO-LowJournal) · [Français](FR-API-UO-LowJournal) · [Italiano](IT-API-UO-LowJournal) · [Español](ES-API-UO-LowJournal) · [繁體中文](ZH-TW-API-UO-LowJournal) · [日本語](JA-API-UO-LowJournal) · [한국어](KO-API-UO-LowJournal)

# UO.LowJournal

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.LowJournal();
```

傳回最小可用日誌索引。

## 參數

沒有參數。

## 傳回值
int：-1當彈匣空時；否則0是最新可用記錄的索引。 Journal/GetJournal從新記錄到舊記錄使用零索引；陽性結果 InJournal 使用不同的單次計數。

## 行為

- 新消息和清潔改變了界限。這裡的順序是從新條目到舊條目的 Journal(0)。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。檢查條目 - 直接腳本

**參數與執行流程：**

- 負邊界意味著緩衝區為空。
- 如果緩衝區不為空，Journal(0) 會讀取一個新條目。

```csharp
if (Truth(UO.LowJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。讀取邊界線 - 腳本函數

**參數與執行流程：**

- index 直接傳遞給 Journal，不減一。
- 此索引可能會隨著傳入訊息而變化；緩衝區在呼叫之間不會凍結。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var index = UO.LowJournal();
    if (Truth(index >= 0))
    {
        var text = UO.Journal(index);
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。讀取目前日誌範圍 - 腳本類

**參數與執行流程：**

- LowJournal 和 HighJournal 形成索引的邊界。這不是行數；而是行數。日誌內容可能會在呼叫之間發生變化。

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
        int first = UO.LowJournal();
        int last = UO.HighJournal();
        if (first > last)
            return null;
        for (int index = first; index <= last; index++)
            UO.Print($"{index}: {UO.Journal(index)}");
        return null;
    }
}
```
