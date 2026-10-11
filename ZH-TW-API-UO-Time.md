[Українська](API-UO-Time) · [Русский](RU-API-UO-Time) · [English](EN-API-UO-Time) · [Deutsch](DE-API-UO-Time) · [Français](FR-API-UO-Time) · [Italiano](IT-API-UO-Time) · [Español](ES-API-UO-Time) · [繁體中文](ZH-TW-API-UO-Time) · [日本語](JA-API-UO-Time) · [한국어](KO-API-UO-Time)

# UO.Time

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.Time();
```

使用數字 HHMMSS 讀取計算機的本地時間。方便選擇允許的操作時間，而不是測量持續時間。

## 參數

沒有參數。

## 傳回值

int HHMMSS、0..235959 具有有效的分鐘和秒。 07:29:35 -> 72935；午夜 -> 0。零是有效時間，不是錯誤或邏輯標誌false。

## 行為

- 沒有參數，沒有帶參數的形式。空括號僅讀取時間：呼叫不會等待、啟動計時器或向遊戲發送資料包。
- RealTimeSource。現在讀取DateTime。 Now：電腦的本地日期/時間，不是UTC，不是分片時間，也不是遊戲時鐘。時區、夏令時和手動時鐘變更都會影響結果。每次通話都會捕捉到不同的時刻。
- 不保留前導零，不保留毫秒。數字上 13:00:00 減 12:59:59 給出 4041，雖然一秒鐘過去了。午夜時分，數值再次變為零。
- 不要減去日曆程式碼來計算延遲。使用 Timer() 和一次運行的兩個標記。日曆時鐘可能會倒退。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。顯示各個時間欄位 - 直接腳本

**參數與執行流程：**

- 標記被讀取一次，以免混淆不同的秒數。 Int(stamp/10000) — 小時； Int(stamp/100) MOD 100 — 分鐘； MOD 100 – 秒。簡單字串不會用零填充字段。

```csharp
var stamp = UO.Time();
var hour = stamp / 10000;
var minute = stamp / 100 % 100;
var second = stamp % 100;
UO.Print(Convert.ToString(hour) + ":" + Convert.ToString(minute) + ":" + Convert.ToString(second));
```

### 2。僅允許在晚間時段播放劇集 - 腳本功能

**參數與執行流程：**

- 180000 - 18:00:00（含）； 220000 - 22:00:00 不包括在內。一項檢查決定是否繼續 Main。日程未註冊，系列不會自動開始。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var stamp = UO.Time();
    if (Truth(stamp >= 180000) && Truth(stamp < 220000))
    {
        UO.Print("Evening batch permitted by local schedule");
    }
    else
    {
        UO.Print("Outside the local schedule");
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。考慮午夜之後的間隔 - 場景類

**參數與執行流程：**

- ClockInWindow(stamp,first,last) 接受有效的HHMMSS。 230000..20000 表示從 23:00（含）到 02:00（不含）：OR 考慮午夜。等邊界意味著空間隔。在安靜期間，主賽結束；該函數已完整給出。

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
        if (Truth(ClockInWindow(UO.Time(), 230000, 20000)))
        {
            UO.Print("Local quiet period; do not start a new batch");
            return null;
        }

        UO.Print("Outside the local quiet period");
        return null;
    }

    dynamic ClockInWindow(dynamic stamp, dynamic first, dynamic last)
    {
        if (Truth(first == last))
        {
            return false;
        }

        if (Truth(first < last))
        {
            return Truth(stamp >= first) && Truth(stamp < last);
        }

        return Truth(stamp >= first) || Truth(stamp < last);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
