[Українська](API-UO-GetStatLockState) · [Русский](RU-API-UO-GetStatLockState) · [English](EN-API-UO-GetStatLockState) · [Deutsch](DE-API-UO-GetStatLockState) · [Français](FR-API-UO-GetStatLockState) · [Italiano](IT-API-UO-GetStatLockState) · [Español](ES-API-UO-GetStatLockState) · [繁體中文](ZH-TW-API-UO-GetStatLockState) · [日本語](JA-API-UO-GetStatLockState) · [한국어](KO-API-UO-GetStatLockState)

# UO.GetStatLockState

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.GetStatLockState(object? arg0);
```

讀取局部特徵變化模式。

## 參數

- `statNum` - 強制特徵編號：0 - 轉換ToString、1 - DEX、2 - INT。這不是它的目前值，也不是字串的名稱。

## 傳回值

int：0 - 增加，1 - 減少，2 - 阻塞。這是模式碼，不是true/false。對於 0..2 以外的數字，傳回 −1。如果字元缺失，有效數字預設回傳0；這不是伺服器狀態的確認。

## 行為

- 根據已經接收到的數據，透過遊戲執行緒上的Invoke進行讀取；不發送網路資料包。該技能未被使用或訓練。兩個請求 - 兩個單獨的快照。
- 強制特徵編號：0 - 轉換.ToString、1 - DEX、2 - INT。這不是它的目前值，也不是字串的名稱。
- ExecuteClientApiCompatibility 選擇指令分支。 Text 讀取技能選擇器，Arg 讀取數字和模式。不可轉換的參數可能會使呼叫失敗並出現轉換錯誤。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。讀取並輸出-直接腳本

**參數與執行流程：**

- 在範例中，選擇器和錄製時的模式均已明確指定。第一行按名稱選擇技能或按數字選擇特徵。 Print 僅顯示結果。

```csharp
var selector = 0;
var mode = UO.GetStatLockState(selector);
UO.Print(Convert.ToString(mode));
```

### 2。應用條件或比較 - 腳本函數

**參數與執行流程：**

- 以閾值95.1和模式0/1/2為例。 −1 在改變模式之前被檢查。寫入後，只讀取本機副本；它不等待伺服器回應。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var mode = UO.GetStatLockState(0);
    if (Truth(mode == 2))
    {
        UO.Print("Locked");
    }
    else
    {
        if (Truth(mode == -1))
        {
            UO.Print("Unknown selector");
        }
        else
        {
            UO.Print("Mode: " + Convert.ToString(mode));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 所有幫助程序代碼都在 Main 下面給出。選擇器選擇技能/特性，模式設定錄製模式。 ReadValue/ReadMode 傳回原數； ApplyMode 檢查參數，執行操作，且不傳回值。閱讀範例中的UO.Wait(1000)將兩張圖片分開。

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
        var before = ReadMode(0);
        await Delay(1000);
        var after = ReadMode(0);
        UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        return null;
    }

    dynamic ReadMode(dynamic selector)
    {
        return UO.GetStatLockState(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
