[Українська](API-UO-IsWaitTargetActive) · [Русский](RU-API-UO-IsWaitTargetActive) · [English](EN-API-UO-IsWaitTargetActive) · [Deutsch](DE-API-UO-IsWaitTargetActive) · [Français](FR-API-UO-IsWaitTargetActive) · [Italiano](IT-API-UO-IsWaitTargetActive) · [Español](ES-API-UO-IsWaitTargetActive) · [繁體中文](ZH-TW-API-UO-IsWaitTargetActive) · [日本語](JA-API-UO-IsWaitTargetActive) · [한국어](KO-API-UO-IsWaitTargetActive)

# UO.IsWaitTargetActive

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.IsWaitTargetActive();
```

檢查準備好的回應是否保留在目標佇列中。

## 參數

沒有參數。

## 傳回值

int 1 - 存在未取消的物件、方塊的延遲目標或取消下一個瞄準； 0 - 隊列為空。它沒有打開的遊標；對於遊標，使用 TargetPresent/Targeting。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

## 行為

- 讀取整個客戶端佇列。如果多個過程同時運行，則每個過程的回應都會被考慮在內。
- 零僅表示沒有待處理的回應。它並不確認在伺服器上成功使用技能或咒語。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。檢查準備-直接腳本

**參數與執行流程：**

- 預計在 WaitTargetSelf 之後和伺服器目標 1 之前。
- CancelWaitTarget 清空隊列；下一個測試給出0。

```csharp
UO.WaitTargetSelf();
UO.Print(Convert.ToString(UO.IsWaitTargetActive()));
UO.CancelWaitTarget();
```

### 2。有界地等待響應被花費 - 腳本函數

**參數與執行流程：**

- 該檢查沒有參數。 UO.Wait=50毫秒，最大20期望。
- 如果答案仍然存在，則取消。單獨新增對伺服器操作結果的檢查。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.IsWaitTargetActive()) && Truth(attempts < 20))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    if (Truth(UO.IsWaitTargetActive()))
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。顯示隊列和視線之間的差異 - 腳本類

**參數與執行流程：**

- 第一行顯示延遲響應，第二行顯示視線狀態。
- 沒有遊標的佇列和沒有佇列的遊標都是可以的；這些值不可互換。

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
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        UO.Print("Cursor: " + Convert.ToString(UO.TargetPresent()));
        return null;
    }
}
```
