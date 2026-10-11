[Українська](API-UO-HighJournal) · [Русский](RU-API-UO-HighJournal) · [English](EN-API-UO-HighJournal) · [Deutsch](DE-API-UO-HighJournal) · [Français](FR-API-UO-HighJournal) · [Italiano](IT-API-UO-HighJournal) · [Español](ES-API-UO-HighJournal) · [繁體中文](ZH-TW-API-UO-HighJournal) · [日本語](JA-API-UO-HighJournal) · [한국어](KO-API-UO-HighJournal)

# UO.HighJournal

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.HighJournal();
```

傳回最大可用日誌索引。

## 參數

沒有參數。

## 傳回值
int：-1當彈匣空時；否則儲存的記錄數減去1就是最舊的可用記錄的索引。 Journal/GetJournal從新記錄到舊記錄使用零索引；陽性結果 InJournal 使用不同的單次計數。

## 行為

- 新消息和清潔改變了界限。這裡的順序是從新條目到舊條目的 Journal(0)。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。檢查條目 - 直接腳本

**參數與執行流程：**

- 負邊界意味著緩衝區為空。
- 如果緩衝區不為空，Journal(0) 會讀取一個新條目。

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。可用行數 - 腳本函數

**參數與執行流程：**

- 當日誌為空時HighJournal=-1，所以total=0。 LowJournal 描述下界，而不是行數。
- 這是本地儲存的行總數； LineCount指的是最後一次搜尋。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var total = UO.HighJournal() + 1;
    UO.Print("Rows: " + Convert.ToString(total));
    return null;
}
```

### 3。讀取邊框線 - 腳本類

**參數與執行流程：**

- index 直接傳遞給 Journal，不減一。
- 此索引可能會隨著傳入訊息而變化；緩衝區在呼叫之間不會凍結。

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
        var index = UO.HighJournal();
        if (Truth(index >= 0))
        {
            var text = UO.Journal(index);
            UO.Print(text);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
