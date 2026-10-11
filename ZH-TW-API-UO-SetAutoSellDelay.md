[Українська](API-UO-SetAutoSellDelay) · [Русский](RU-API-UO-SetAutoSellDelay) · [English](EN-API-UO-SetAutoSellDelay) · [Deutsch](DE-API-UO-SetAutoSellDelay) · [Français](FR-API-UO-SetAutoSellDelay) · [Italiano](IT-API-UO-SetAutoSellDelay) · [Español](ES-API-UO-SetAutoSellDelay) · [繁體中文](ZH-TW-API-UO-SetAutoSellDelay) · [日本語](JA-API-UO-SetAutoSellDelay) · [한국어](KO-API-UO-SetAutoSellDelay)

# UO.SetAutoSellDelay

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SetAutoSellDelay(object? arg0);
```

設定自動銷售延遲並儲存目前設定檔。

## 參數

- `Value` — 所需的毫秒數。負值限制為0，大於65535的值限制為數字65535。 0 停用額外延遲，但不停用自動交易本身。

## 傳回值

void - 無回傳值。作為單獨的一行調用，然後使用GetAutoSellDelay()讀取有效設定。如果沒有配置文件，setter 不會保存任何內容；此狀態下的吸氣劑給出標準的3毫秒。

## 行為

- 此設定對於目前設定檔是通用的：另一個腳本或 UI 中的變更在您下次閱讀時可見。零是一個有效的設置，不是丟失資料的標誌，也不是返回舊腳本快取的原因。
- 預設值為3毫秒。發送自動操作後，管理員設定下一次允許操作的時間。此通道不處理較早到達的供應商清單； getter 不會觸發等待，也不會發送買入/賣出本身。
- 這不是MassMove、Drag/Drop的延遲或手動交易。調度下一個延遲時套用新值；已指派的時刻不會重新計算。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。設定間隔350 ms - 直接腳本

**參數與執行流程：**

- Value=350 — 允許的自動操作之間的毫秒數。
- 該設定保存在目前設定檔中，並且對其他腳本可見。

```csharp
UO.SetAutoSellDelay(350);
UO.Print(Convert.ToString(UO.GetAutoSellDelay()));
```

### 2。刪除額外的延遲 - 腳本功能

**參數與執行流程：**

- 值=0有獨立意義；不被先前的非零值取代。
- 僅延遲發生變化。規則、清單和一般自動交易開關是單獨設定的。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetAutoSellDelay(0);
    var actual = UO.GetAutoSellDelay();
    if (Truth(actual == 0))
    {
        UO.Print("Delay disabled");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。應用計算值 - 腳本類

**參數與執行流程：**

- 請求=70000超過最大值。應用程式在設定器限制後讀取設定檔。
- 載入設定檔後，結果將為65535。若要恢復到標準延遲，請使用 3 明確呼叫 setter。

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
        var requested = 70000;
        UO.SetAutoSellDelay(requested);
        var applied = UO.GetAutoSellDelay();
        UO.Print("Requested: " + Convert.ToString(requested));
        UO.Print("Applied: " + Convert.ToString(applied));
        return null;
    }
}
```
