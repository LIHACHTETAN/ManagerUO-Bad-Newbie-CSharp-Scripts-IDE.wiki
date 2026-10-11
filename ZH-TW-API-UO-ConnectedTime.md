[Українська](API-UO-ConnectedTime) · [Русский](RU-API-UO-ConnectedTime) · [English](EN-API-UO-ConnectedTime) · [Deutsch](DE-API-UO-ConnectedTime) · [Français](FR-API-UO-ConnectedTime) · [Italiano](IT-API-UO-ConnectedTime) · [Español](ES-API-UO-ConnectedTime) · [繁體中文](ZH-TW-API-UO-ConnectedTime) · [日本語](JA-API-UO-ConnectedTime) · [한국어](KO-API-UO-ConnectedTime)

# UO.ConnectedTime

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.ConnectedTime();
```

返回角色最後一次成功進入世界的日曆標記。協助您了解在繼續執行相同任務之前等待或暫停期間連線是否已變更。

## 參數

沒有參數。

## 傳回值

double：從 1899-12-30 的天數，小數部分 - 一天中的時間（OLE 自動化日期）。 0表示該會話擁有者尚未進入世界。斷開連接後，保留最後的輸入標記。它不是 bool 或以秒為單位的持續時間。

## 行為

- 沒有爭論。對於相同會話擁有者的腳本，歷史記錄是常見的：延遲啟動、暫停和關閉IDE 不會變更標記。新的會話流程開始新的故事；它不是所有連接的日誌。
- 如果角色沒有出現在世界中，則登入嘗試失敗不被視為登入成功。反覆離線檢查不會改變關機時間。對於目前狀態，請使用 UO.Connected() 而不是非零日期。
- 時鐘取自電腦的本機時鐘。差值乘以 86400 得出日曆秒數；改變時鐘/時區可能會導致結果偏差。對於超時，請使用單調 Timer()。單一呼叫不形成原子快照；相同的標記不是唯一的ID連接。
- UO.Wait 需要毫秒。連線遺失時自動暫停和手動暫停會延遲範例的執行：只有在暫停解除後，逾時檢查才會繼續。這些命令不會自行取消暫停，也不會啟用自動重新連線。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。請求第一個輸入 - 直接腳本

**參數與執行流程：**

- 0 檢查此特定過程中是否缺少輸入。 Connect 使用已儲存的設定文件，僅要求登入。此範例故意不恢復已終止的連線。
- UO.Wait 需要毫秒。連線遺失時自動暫停和手動暫停會延遲範例的執行：只有在暫停解除後，逾時檢查才會繼續。這些命令不會自行取消暫停，也不會啟用自動重新連線。

```csharp
if (Truth(UO.ConnectedTime() == 0))
{
    UO.Connect();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。新登入後重設預期目標 - 腳本功能

**參數與執行流程：**

- 30.0 — 以 Timer 秒为单位监控预算； 250 — 间隔UO.Wait，以毫秒为单位。更改入口标记后，CancelWaitTarget清除之前的延迟目标。如果沒有新輸入，則循環結束，不執行此操作。
- UO.Wait 需要毫秒。連線遺失時自動暫停和手動暫停會延遲範例的執行：只有在暫停解除後，逾時檢查才會繼續。這些命令不會自行取消暫停，也不會啟用自動重新連線。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var login = UO.ConnectedTime();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 30.0))
    {
        if (Truth(UO.Connected()) && Truth(UO.ConnectedTime() != login))
        {
            UO.CancelWaitTarget();
            return null;
        }

        await Delay(250);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。繼續之前測試連線 - 腳本類

**參數與執行流程：**

- SameConnection（登入）返回bool。我們保存標記，等待500毫秒，然後如果沒有連接或輸入發生變化則禁止繼續。這是重新測試，並不保證未來伺服器的可用性。
- UO.Wait 需要毫秒。連線遺失時自動暫停和手動暫停會延遲範例的執行：只有在暫停解除後，逾時檢查才會繼續。這些命令不會自行取消暫停，也不會啟用自動重新連線。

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
        var login = UO.ConnectedTime();
        await Delay(500);
        if (!(Truth(SameConnection(login))))
        {
            return null;
        }

        UO.AddToSystemJournal("Same connection; continue this batch");
        return null;
    }

    dynamic SameConnection(dynamic login)
    {
        return Truth(login != 0) && Truth(UO.Connected()) && Truth(UO.ConnectedTime() == login);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
