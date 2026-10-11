[Українська](API-UO-GetJournalColor) · [Русский](RU-API-UO-GetJournalColor) · [English](EN-API-UO-GetJournalColor) · [Deutsch](DE-API-UO-GetJournalColor) · [Français](FR-API-UO-GetJournalColor) · [Italiano](IT-API-UO-GetJournalColor) · [Español](ES-API-UO-GetJournalColor) · [繁體中文](ZH-TW-API-UO-GetJournalColor) · [日本語](JA-API-UO-GetJournalColor) · [한국어](KO-API-UO-GetJournalColor)

# UO.GetJournalColor

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
string UO.GetJournalColor(object? arg0);
```

讀取目前索引處行的 hue 字段，而不更改所選條目。

## 參數

- `index` - 必填 int - 目前索引：0 表示最新行，1 - 上一行。當訊息到達時索引會移動。這不是serial，也不是ID模式的變體，也不是InJournal的正結果。

## 傳回值

string - UO hue 為 0x0044；若索引0x0000不正確。這不是RGB。

## 行為

- 每次呼叫都會讀取目前位置。為了使相同記錄的文字和欄位保持一致，首先是 Journal(index)，然後是 GetFoundedText/Line*。空值可能是真實資料。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。新記錄字段-直接腳本

**參數與執行流程：**

- 0 是新行的索引。檢查緩衝區是否存在。
- string - UO hue 為 0x0044；若索引0x0000不正確。這不是RGB。

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.GetJournalColor(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。上一個記錄字段 - 腳本函數

**參數與執行流程：**

- 1是上一行，不是serial=1。
- 搜尋選擇的條目GetFoundedText/Line* 不會更改。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.GetJournalColor(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。在下一步操作之前儲存值 - 腳本類

**參數與執行流程：**

- value 在呼叫時複製該欄位。等待不會更新變數。
- 如需再次讀取目前行0，請再次呼叫該指令；這可能已經是另一個條目了。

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
        var value = UO.GetJournalColor(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```
