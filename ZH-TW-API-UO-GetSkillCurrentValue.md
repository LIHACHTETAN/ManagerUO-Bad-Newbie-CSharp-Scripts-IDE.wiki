[Українська](API-UO-GetSkillCurrentValue) · [Русский](RU-API-UO-GetSkillCurrentValue) · [English](EN-API-UO-GetSkillCurrentValue) · [Deutsch](DE-API-UO-GetSkillCurrentValue) · [Français](FR-API-UO-GetSkillCurrentValue) · [Italiano](IT-API-UO-GetSkillCurrentValue) · [Español](ES-API-UO-GetSkillCurrentValue) · [繁體中文](ZH-TW-API-UO-GetSkillCurrentValue) · [日本語](JA-API-UO-GetSkillCurrentValue) · [한국어](KO-API-UO-GetSkillCurrentValue)

# UO.GetSkillCurrentValue

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
double UO.GetSkillCurrentValue(object? arg0);
```

讀取帶有修飾符的技能的有效值。

## 參數

- `SkillName` - 所需技能：客戶端資料中的名稱，例如“採礦”或“動物傳說”，或從 0 到 Skills.Length−1 的十進制索引，數字或字串。名稱的大小寫並不重要，尾隨空格將被刪除，_ 將被替換為空格。此索引不是主題的ID或1的索引。數字字串始終表示索引。

## 傳回值

double (Double) - 0,1增量的技能點，例如95,1，而非951。 ValueFixed字段被10直接除以Double。 0 表示零技能或沒有角色/技能。結果不是bool。舊版 SkillVal/BaseVal 有不同的尺寸 - 不要混合這些系列。

## 行為

- 根據已經接收到的數據，透過遊戲執行緒上的Invoke進行讀取；不發送網路資料包。該技能未被使用或訓練。兩個請求 - 兩個單獨的快照。
- 所需技能：客戶端資料中的名稱，例如“採礦”或“動物傳說”，或從 0 到 Skills.Length−1 的十進制索引、數字或字串。名稱的大小寫並不重要，尾隨空格將被刪除，_ 將被替換為空格。此索引不是主題的ID或1的索引。數字字串始終表示索引。
- ExecuteClientApiCompatibility 選擇指令分支。 Text 讀取技能選擇器，Arg 讀取數字和模式。不可轉換的參數可能會使呼叫失敗並出現轉換錯誤。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。讀取並輸出-直接腳本

**參數與執行流程：**

- 在範例中，選擇器和錄製時的模式均已明確指定。第一行按名稱選擇技能或按數字選擇特徵。 Print 僅顯示結果。

```csharp
var selector = "Mining";
var value = UO.GetSkillCurrentValue(selector);
UO.Print(Convert.ToString(value));
```

### 2。應用條件或比較 - 腳本函數

**參數與執行流程：**

- 以閾值95.1和模式0/1/2為例。 −1 在改變模式之前被檢查。寫入後，只讀取本機副本；它不等待伺服器回應。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillCurrentValue("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 所有幫助程序代碼都在 Main 下面給出。選擇器選擇技能/特性，模式設定錄製模式。 ReadValue/ReadMode 傳回原數； ApplyMode 檢查參數，執行操作，且不傳回值。閱讀範例中的UO.Wait(1000)將兩張圖片分開。

## 技能

[技能](ZH-TW-Skill-Catalog)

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
        var before = ReadValue("Animal_Lore");
        await Delay(1000);
        var after = ReadValue("Animal Lore");
        UO.Print(Convert.ToString(after - before));
        return null;
    }

    dynamic ReadValue(dynamic selector)
    {
        return UO.GetSkillCurrentValue(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
