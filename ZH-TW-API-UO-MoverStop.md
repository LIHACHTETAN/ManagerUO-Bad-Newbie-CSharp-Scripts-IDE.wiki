[Українська](API-UO-MoverStop) · [Русский](RU-API-UO-MoverStop) · [English](EN-API-UO-MoverStop) · [Deutsch](DE-API-UO-MoverStop) · [Français](FR-API-UO-MoverStop) · [Italiano](IT-API-UO-MoverStop) · [Español](ES-API-UO-MoverStop) · [繁體中文](ZH-TW-API-UO-MoverStop) · [日本語](JA-API-UO-MoverStop) · [한국어](KO-API-UO-MoverStop)

# UO.MoverStop

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.MoverStop();
```

停止探路者的自動路線。

## 參數

沒有參數。

## 傳回值

void - 無回傳值。使用單獨的線路撥打電話；它不是 true/false 或步數。

## 行為

- 刪除本機自動移動。已發送的步驟和伺服器確認訊息不會被撤回。
- 這不是 TerminateAll：繼續執行剩餘的腳本行和其他過程。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。刪除路由 - 直接腳本

**參數與執行流程：**

- 沒有爭論。
- 該命令不返回成功代碼。

```csharp
UO.MoverStop();
```

### 2。僅當路線處於活動狀態時停止 - 腳本功能

**參數與執行流程：**

- Move()讀取自動移動。
- Print－本機腳本訊息；這不是伺服器確認。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Move()))
    {
        UO.MoverStop();
        UO.Print("Route stopped");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。停止移動並檢查位置 - 腳本類

**參數與執行流程：**

- UO.Wait=100 ms 允許客戶端處理接下來的事件。
- 停止後，單獨讀取座標；延遲並不能保證收到所有網路確認。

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
        UO.MoverStop();
        await Delay(100);
        UO.Print(Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
