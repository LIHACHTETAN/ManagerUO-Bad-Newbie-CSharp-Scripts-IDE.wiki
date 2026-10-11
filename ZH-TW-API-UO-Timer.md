[Українська](API-UO-Timer) · [Русский](RU-API-UO-Timer) · [English](EN-API-UO-Timer) · [Deutsch](DE-API-UO-Timer) · [Français](FR-API-UO-Timer) · [Italiano](IT-API-UO-Timer) · [Español](ES-API-UO-Timer) · [繁體中文](ZH-TW-API-UO-Timer) · [日本語](JA-API-UO-Timer) · [한국어](KO-API-UO-Timer)

# UO.Timer

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.Timer();
```

讀取目前運轉時的運轉時間（以十分之一秒為單位）。適合您自己的延遲和動作標記。

## 參數

沒有參數。

## 傳回值

int0..2147483647；單位是100毫秒。在 399 毫秒3 將返回。這是時鐘讀數，不是true/false，也不是剩餘充值。

## 行為

- 沒有參數，沒有帶參數的形式。空括號僅讀取時間：呼叫不會等待、啟動計時器或向遊戲發送資料包。
- 起源屬於該運行時實例。一個新的運行程式可能會收到一個新的時鐘；您無法比較不同運行的值或將它們儲存為絕對日期。在 UO.Wait 和腳本暫停期間，即時繼續計時。
- 十分之幾的小數部分被丟棄。大約2485.5天后，數量達到2147483647並保持在那裡，不會溢出。
- 這是您的延遲，而不是技能/咒語的伺服器冷卻時間或成功確認。該命令不允許您繞過伺服器對移動、咒語或腳本的限制。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。測量操作的持續時間 - 直接腳本

**參數與執行流程：**

- WaitAsync(250) 請求 250 毫秒；實際延遲可能會更長。兩個標記之間的差值除以10.0即可獲得秒數。指示步驟UO.Timer - 100 ms。

```csharp
var started = UO.Timer();
await Delay(250);
var elapsed = UO.Timer() - started;
var seconds = elapsed / 10.0;
UO.Print("Elapsed seconds: " + Convert.ToString(seconds));

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 2。將等待已請求的十字線限制為三秒 - 腳本功能

**參數與執行流程：**

- 極限30以該函數的單位給出。 UO.Wait(50) 在檢查之間釋放執行。 UO.Targeting 讀取視線的存在；範例不施放或瞄準。如果景象沒有出現，則循環結束。
- 即使計數器已停止在限值int，對上限的額外檢查也會結束等待。示波器狀態會重複讀取，並且在讀數之間可能會發生變化。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var started = UO.Timer();
    while (Truth(UO.Timer() - started < 30) && !(Truth(UO.Targeting())))
    {
        if (Truth(UO.Timer() >= 2147483647))
        {
            break;
        }

        await Delay(50);
    }

    if (Truth(UO.Targeting()))
    {
        UO.Print("Target cursor available");
    }
    else
    {
        UO.Print("Target wait ended");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。自訂重試間隔函數 - 腳本類

**參數與執行流程：**

- IntervalPassed(started,current,interval)在Main下完全定義。 Interval=5 — 半秒（以此時鐘為單位）。負區間、反轉和上界上的int給出false；精確地達到該區間給出true。
- 這是您的延遲，而不是技能/咒語的伺服器冷卻時間或成功確認。該命令不允許您繞過伺服器對移動、咒語或腳本的限制。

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
        var started = UO.Timer();
        await Delay(500);
        var ready = IntervalPassed(started, UO.Timer(), 5);
        if (Truth(ready))
        {
            UO.Print("Local retry interval passed");
        }

        return null;
    }

    dynamic IntervalPassed(dynamic started, dynamic current, dynamic interval)
    {
        if (Truth(interval < 0) || Truth(current < started))
        {
            return false;
        }

        if (Truth(current >= 2147483647))
        {
            return false;
        }

        return current - started >= interval;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
