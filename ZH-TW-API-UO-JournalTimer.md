[Українська](API-UO-JournalTimer) · [Русский](RU-API-UO-JournalTimer) · [English](EN-API-UO-JournalTimer) · [Deutsch](DE-API-UO-JournalTimer) · [Français](FR-API-UO-JournalTimer) · [Italiano](IT-API-UO-JournalTimer) · [Español](ES-API-UO-JournalTimer) · [繁體中文](ZH-TW-API-UO-JournalTimer) · [日本語](JA-API-UO-JournalTimer) · [한국어](KO-API-UO-JournalTimer)

# UO.JournalTimer

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.JournalTimer(object? arg0);
```

讀取目前索引處的行的時間戳字段，而不更改所選條目。

## 參數

- `index` - 必填 int - 目前索引：0 表示最新行，1 - 上一行。當訊息到達時索引會移動。這不是serial，也不是ID模式的變體，也不是InJournal的正結果。

## 傳回值

int — 從運行時開始以毫秒為單位記錄標籤，與 Now() 相容。 0 用於運行前錄製； -1 無效索引/時間。這不是記錄的時代，也不是十分之一秒UO.Timer()。

## 行為

- 每次呼叫都會讀取目前位置。為了使相同記錄的文字和欄位保持一致，首先是 Journal(index)，然後是 GetFoundedText/Line*。空值可能是真實資料。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。新記錄字段-直接腳本

**參數與執行流程：**

- 0 是新行的索引。檢查緩衝區是否存在。
- int — 從運行時開始以毫秒為單位記錄標籤，與 Now() 相容。 0 用於運行前錄製； -1 無效索引/時間。這不是記錄的時代，也不是十分之一秒UO.Timer()。

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.JournalTimer(0);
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
        var value = UO.JournalTimer(1);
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
        var value = UO.JournalTimer(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```
