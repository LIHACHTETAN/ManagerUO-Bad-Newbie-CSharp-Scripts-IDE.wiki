[Українська](API-UO-SetStatLockState) · [Русский](RU-API-UO-SetStatLockState) · [English](EN-API-UO-SetStatLockState) · [Deutsch](DE-API-UO-SetStatLockState) · [Français](FR-API-UO-SetStatLockState) · [Italiano](IT-API-UO-SetStatLockState) · [Español](ES-API-UO-SetStatLockState) · [繁體中文](ZH-TW-API-UO-SetStatLockState) · [日本語](JA-API-UO-SetStatLockState) · [한국어](KO-API-UO-SetStatLockState)

# UO.SetStatLockState

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SetStatLockState(object? arg0, object? arg1);
```

請求更改特徵模式。

## 參數

- `statNum` - 強制特徵編號：0 - 轉換ToString、1 - DEX、2 - INT。這不是它的目前值，也不是字串的名稱。
- `statState` — 強制模式：0 — 增加，1 — 減少，2 — 阻止。這是三個程式碼，不是 bool； true/false 不會取代所有模式的名稱。

## 傳回值

void - 無回傳值。結果不能用作成功/錯誤或與 true 進行比較。隨後的讀取顯示的是本機模型，而不是伺服器的確認。

## 行為

- 有效請求透過GameActions發送一個資料包並立即更改本地模式。伺服器可以應用自己的限制；不能保證技能或統計資料的提高。如果沒有包，未知的技能、無效的索引/模式和遺失的字元將被忽略。
- 強制特徵編號：0 - 轉換.ToString、1 - DEX、2 - INT。這不是它的目前值，也不是字串的名稱。
- ExecuteClientApiCompatibility 選擇指令分支。 Text 讀取技能選擇器，Arg 讀取數字和模式。不可轉換的參數可能會使呼叫失敗並出現轉換錯誤。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。讀取並輸出-直接腳本

**參數與執行流程：**

- 在範例中，選擇器和錄製時的模式均已明確指定。第一行按名稱選擇技能或按數字選擇特徵。 Print 僅顯示結果。

```csharp
var selector = 0;
var mode = 2;
UO.SetStatLockState(selector, mode);
UO.Print(Convert.ToString(UO.GetStatLockState(selector)));
```

### 2。應用條件或比較 - 腳本函數

**參數與執行流程：**

- 以閾值95.1和模式0/1/2為例。 −1 在改變模式之前被檢查。寫入後，只讀取本機副本；它不等待伺服器回應。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var selector = 0;
    var before = UO.GetStatLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SetStatLockState(selector, 0);
        UO.Print(Convert.ToString(UO.GetStatLockState(selector)));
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
        ApplyMode(0, 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetStatLockState(selector) < 0))
        {
            return;
        }

        UO.SetStatLockState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
