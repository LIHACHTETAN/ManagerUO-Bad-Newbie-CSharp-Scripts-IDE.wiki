[Українська](API-UO-GetPing) · [Русский](RU-API-UO-GetPing) · [English](EN-API-UO-GetPing) · [Deutsch](DE-API-UO-GetPing) · [Français](FR-API-UO-GetPing) · [Italiano](IT-API-UO-GetPing) · [Español](ES-API-UO-GetPing) · [繁體中文](ZH-TW-API-UO-GetPing) · [日本語](JA-API-UO-GetPing) · [한국어](KO-API-UO-GetPing)

# UO.GetPing

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.GetPing();
int UO.GetPing(object? arg0);
```

讀取遊戲伺服器回應延遲。不帶參數，使用最後一個維度；逾時請求新的回應。

## 參數

- `timeout` — 超時 / timeoutMS — 一次嘗試的等待時間（以毫秒為單位），轉換為 int。負值限制為零。使用0可以發送請求，但不需要回應；這不是無限超時。

## 傳回值

int，毫秒。值 >= 0 – 測量值； 0毫秒也可以接受。 -1 - 無測量：對於帶有參數的表單，請求未完成或未按時收到回應。這不是bool；0不能算是失敗，而-1不能算是成功。

## 行為

- GetPing() 不發送任何內容並立即讀取最後一個ServerPing。舊值本身並不能證明連接現在正常工作。這是最後一次伺服器回顯測量，不是平滑/備份 TCP 指示器 ping，也不是 ICMP Ping（主機）。 GetPing（超時）等待新的回應，然後讀取最後的伺服器測量。
- 等待會延遲呼叫腳本而不是確認遊戲操作。該命令不會重新連接，也不會更改網路設定。伺服器可能不會回應 echo: failure 本身並不能證明連線已中斷。時間還取決於流調度；不要對每一幀調用主動檢查。停止腳本會中斷等待。
- [UO.GetPing](ZH-TW-API-UO-GetPing) · [UO.CheckLag](ZH-TW-API-UO-CheckLag) · [UO.IsOnline](ZH-TW-API-UO-IsOnline)

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。 GetPing - 1 - 直接脚本

**參數與執行流程：**

- 無需新的網路請求即可讀取快取。此範例選擇 50 或 200 毫秒，以閾值 250 毫秒等待腳本本身。未知維度單獨處理。這些數字是範例設置，而不是通用伺服器限制。

```csharp
var pingMs = UO.GetPing();
if (Truth(pingMs < 0))
{
    UO.Print("No server latency sample");
    return null;
}
var delayMs = 50;
if (Truth(pingMs > 250))
{
    delayMs = 200;
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。 GetPing — 2 — 腳本函數

**參數與執行流程：**

- 1000 — 等待新回應的最長等待時間（以毫秒為單位）。在-1，程序結束。如果測量成功，則請求隱藏；迴聲回應並不能證明該技能的成功使用。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var pingMs = UO.GetPing(1000);
    if (Truth(pingMs == -1))
    {
        UO.Print("No fresh server response");
        return null;
    }

    UO.UseSkill("Hiding");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 GetPing - 3 - 場景類

**參數與執行流程：**

- MeanPing（樣本，timeoutMs）完整顯示：3嘗試500毫秒；不成功的測量被排除在平均值之外。如果沒有成功，則回傳-1。樣品僅限1–10； UO.Wait(100) 降低嘗試之間的請求率。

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
        var meanMs = await MeanPing(3, 500);
        if (Truth(meanMs < 0))
        {
            UO.Print("No successful samples");
        }
        else
        {
            UO.Print("Measured mean, ms: " + Convert.ToString(meanMs));
        }

        return null;
    }

    async Task<dynamic> MeanPing(dynamic samples, dynamic timeoutMs)
    {
        if (Truth(samples < 1) || Truth(samples > 10))
        {
            return -1;
        }

        var total = 0;
        var count = 0;
        for (int i = (int)(1); i <= samples; i += (int)(1))
        {
            var current = UO.GetPing(timeoutMs);
            if (Truth(current >= 0))
            {
                total = total + current;
                count = count + 1;
            }

            await Delay(100);
        }

        if (Truth(count == 0))
        {
            return -1;
        }

        return total / count;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
