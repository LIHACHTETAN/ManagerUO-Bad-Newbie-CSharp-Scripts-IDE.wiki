[Українська](API-UO-GetAutoSellDelay) · [Русский](RU-API-UO-GetAutoSellDelay) · [English](EN-API-UO-GetAutoSellDelay) · [Deutsch](DE-API-UO-GetAutoSellDelay) · [Français](FR-API-UO-GetAutoSellDelay) · [Italiano](IT-API-UO-GetAutoSellDelay) · [Español](ES-API-UO-GetAutoSellDelay) · [繁體中文](ZH-TW-API-UO-GetAutoSellDelay) · [日本語](JA-API-UO-GetAutoSellDelay) · [한국어](KO-API-UO-GetAutoSellDelay)

# UO.GetAutoSellDelay

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetAutoSellDelay();
```

從客戶檔案中讀取當前的自動銷售延遲。

## 參數

沒有參數。

## 傳回值

int — 目前延遲（以毫秒為單位）。 setter寫入的值僅限於0…65535。 0表示沒有額外延遲；這不是錯誤。如果沒有載入的設定文件，則傳回3。讀取不會返回商品數量或確認交易。

## 行為

- 此設定對於目前設定檔是通用的：另一個腳本或 UI 中的變更在您下次閱讀時可見。零是一個有效的設置，不是丟失資料的標誌，也不是返回舊腳本快取的原因。
- 預設值為3毫秒。發送自動操作後，管理員設定下一次允許操作的時間。此通道不處理較早到達的供應商清單； getter 不會觸發等待，也不會發送買入/賣出本身。
- 這不是MassMove、Drag/Drop的延遲或手動交易。調度下一個延遲時套用新值；已指派的時刻不會重新計算。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。顯示目前延遲-直接腳本

**參數與執行流程：**

- 沒有爭論。延遲——以毫秒為單位的時間。
- 該值反映了調用時的設定檔。儲存的 var 以後不會更新。

```csharp
var delay = UO.GetAutoSellDelay();
UO.Print("Delay ms: " + Convert.ToString(delay));
```

### 2。更改設定並讀取限值 - 腳本功能

**參數與執行流程：**

- setter 獲得 70000 毫秒；允許的最大值為65535。此範例更改設定檔設定。
- 載入設定檔時，實際必須包含65535。 Getter 傳回實際的約束值而非原始參數70000。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetAutoSellDelay(70000);
    var actual = UO.GetAutoSellDelay();
    UO.Print(Convert.ToString(actual));
    return null;
}
```

### 3。區分零延遲和非零延遲－場景類

**參數與執行流程：**

- 明確檢查零。此範例不會變更設定檔。
- 零延遲並不意味著操作已完成。交易結果請查看遊戲物件。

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
        var current = UO.GetAutoSellDelay();
        if (Truth(current == 0))
        {
            UO.Print("No additional delay");
        }
        else
        {
            UO.Print("Delay: " + Convert.ToString(current) + " ms");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
