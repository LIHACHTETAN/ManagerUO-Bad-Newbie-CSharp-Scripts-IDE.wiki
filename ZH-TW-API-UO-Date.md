[Українська](API-UO-Date) · [Русский](RU-API-UO-Date) · [English](EN-API-UO-Date) · [Deutsch](DE-API-UO-Date) · [Français](FR-API-UO-Date) · [Italiano](IT-API-UO-Date) · [Español](ES-API-UO-Date) · [繁體中文](ZH-TW-API-UO-Date) · [日本語](JA-API-UO-Date) · [한국어](KO-API-UO-Date)

# UO.Date

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.Date();
```

讀取編號為YYMMDD的電腦本地日曆日期。對於命名一系列日常活動或偵測日期變更很有用。

## 參數

沒有參數。

## 傳回值

intYYMMDD：2026-09-30->260930。沒有儲存分隔符號或前導零。它不是持續時間，不是 Unix 時間，也不是 true/false。

## 行為

- 沒有參數，沒有帶參數的形式。空括號僅讀取時間：呼叫不會等待、啟動計時器或向遊戲發送資料包。
- RealTimeSource。現在讀取DateTime。 Now：電腦的本地日期/時間，不是UTC，不是分片時間，也不是遊戲時鐘。時區、夏令時和手動時鐘變更都會影響結果。每次通話都會捕捉到不同的時刻。
- 僅保留年份的最後兩位數字：2000-01-01 和2100-01-01 都給出101。不同的世紀並沒有什麼不同。單獨呼叫 Date 和 Time 可能會在午夜的兩側降落。
- 不要減去日曆程式碼來計算延遲。使用 Timer() 和一次運行的兩個標記。日曆時鐘可能會倒退。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。命名每日資源收集系列-直接腳本

**參數與執行流程：**

- 不帶參數的呼叫結果保存一次。 sessionLabel 是類似 Harves-260930 的字串。 Print 僅顯示名稱：檔案未創建，資源收集未啟動。

```csharp
var dateStamp = UO.Date();
var sessionLabel = "harvest-" + Convert.ToString(dateStamp);
UO.Print(sessionLabel);
```

### 2。當地時間變更時結束系列 - 腳本功能

**參數與執行流程：**

- originalDate 儲存原始日期。 Timer 將觀察限制為 60 秒，UO.Wait(1000) 大約每秒檢查一次。更改日期結束 Main。該範例不會無限期地等待午夜，也不會聲明伺服器上的日期已更改。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var originalDate = UO.Date();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 60.0))
    {
        if (Truth(UO.Date() != originalDate))
        {
            UO.Print("Local date changed; end this batch");
            return null;
        }

        await Delay(1000);
    }

    UO.Print("No date change observed within one minute");
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。選擇年月日-腳本類

**參數與執行流程：**

- MonthPart（戳記）完整顯示：除法向下捨入，MOD 100 提取月份。天——最後兩位數字； shortYear——不完整的年份。對於260930，我們得到26，9，30。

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
        var stamp = UO.Date();
        var month = MonthPart(stamp);
        var day = stamp % 100;
        var shortYear = stamp / 10000;
        UO.Print(Convert.ToString(shortYear) + "/" + Convert.ToString(month) + "/" + Convert.ToString(day));
        return null;
    }

    dynamic MonthPart(dynamic stamp)
    {
        return stamp / 100 % 100;
    }
}
```
