[Українська](API-UO-StopAllScripts) · [Русский](RU-API-UO-StopAllScripts) · [English](EN-API-UO-StopAllScripts) · [Deutsch](DE-API-UO-StopAllScripts) · [Français](FR-API-UO-StopAllScripts) · [Italiano](IT-API-UO-StopAllScripts) · [Español](ES-API-UO-StopAllScripts) · [繁體中文](ZH-TW-API-UO-StopAllScripts) · [日本語](JA-API-UO-StopAllScripts) · [한국어](KO-API-UO-StopAllScripts)

# UO.StopAllScripts

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.StopAllScripts();
```

## 參數

沒有參數。

## 傳回值

void - 無回傳值。不要將呼叫與 true/1 進行比較。透過單獨讀取GetScriptState檢查情況；這樣讀取的結果是0（無開始）、1（運行）、2（暫停）。

## 行為

- 僅適用於目前會話的運行。未執行的開啟選項卡不是主動啟動。停止不會刪除原始檔案或斷開與伺服器的連線。
- 指數是動態的：在另一次運行完成後，頭寸可能會改變。多個API呼叫不是原子操作。這些範例是為了避免對清單進行並行變更而設計的；在操作之前再次尋找所需的運行，並且不通過UO.Wait儲存索引。
- 沒有爭論。正在運行和掛起的過程、掛起的查詢以及重新運行隊列都將被取消。呼叫腳本也會取消：不要在此命令之後放置所需的儲存/報告。其他設定檔和進程不受影響。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。無條件一般停止-直接腳本

**參數與執行流程：**

- 該命令有空括號。在調用之前執行所需的保存。控制器本身也將停止。
- 指數是動態的：在另一次運行完成後，頭寸可能會改變。多個API呼叫不是原子操作。這些範例是為了避免對清單進行並行變更而設計的；在操作之前再次尋找所需的運行，並且不通過UO.Wait儲存索引。

```csharp
UO.StopAllScripts();
```

### 2。在角色死亡時停止 - 腳本函數

**參數與執行流程：**

- Connected檢查世界的入口，Dead檢查死亡。僅當兩個條件都滿足時才調用StopAllScripts；該範例檢查它們一次。
- 指數是動態的：在另一次運行完成後，頭寸可能會改變。多個API呼叫不是原子操作。這些範例是為了避免對清單進行並行變更而設計的；在操作之前再次尋找所需的運行，並且不通過UO.Wait儲存索引。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        if (Truth(UO.Dead()))
        {
            UO.StopAllScripts();
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。一般五秒後停止-腳本類

**參數與執行流程：**

- 5000 是UO.Wait 中的毫秒，而不是StopAllScripts 參數。手動或自動控制器暫停可能會延遲執行；這不是一個獨立的計時器。
- 指數是動態的：在另一次運行完成後，頭寸可能會改變。多個API呼叫不是原子操作。這些範例是為了避免對清單進行並行變更而設計的；在操作之前再次尋找所需的運行，並且不通過UO.Wait儲存索引。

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
        var delayMs = 5000;
        UO.Wait(delayMs);
        UO.StopAllScripts();
        return null;
    }
}
```
