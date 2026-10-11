[Українська](API-UO-SetReceivingContainer) · [Русский](RU-API-UO-SetReceivingContainer) · [English](EN-API-UO-SetReceivingContainer) · [Deutsch](DE-API-UO-SetReceivingContainer) · [Français](FR-API-UO-SetReceivingContainer) · [Italiano](IT-API-UO-SetReceivingContainer) · [Español](ES-API-UO-SetReceivingContainer) · [繁體中文](ZH-TW-API-UO-SetReceivingContainer) · [日本語](JA-API-UO-SetReceivingContainer) · [한국어](KO-API-UO-SetReceivingContainer)

# UO.SetReceivingContainer

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SetReceivingContainer();
void UO.SetReceivingContainer(object? arg0);
```

設定未來 Grab 的接收容器。

## 參數

- `id` - 可選serial/別名。 “my”/“backpack”-當前背包。正數ID被保留，不進行存在性檢查；0/負數/無參數清除設定。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 字串已解析為GetObject，但特殊的 my/backpack 除外。橋接器.SetReceivingContainer 分配狀態.ReceivingContainer。此呼叫不會傳輸該項目。
- 清除後，Grab 在沒有明確目的的情況下使用背包。正值ID本身並不能確認容器已載入或可供伺服器存取。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 設定未來 Grab 的接收容器。

```csharp
UO.SetReceivingContainer("backpack");
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 字串已解析為GetObject，但特殊的 my/backpack 除外。橋接器.SetReceivingContainer 分配狀態.ReceivingContainer。此呼叫不會傳輸該項目。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetReceivingContainer();
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 清除後，Grab 在沒有明確目的的情況下使用背包。正值ID本身並不能確認容器已載入或可供伺服器存取。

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
        var bag = UO.GetSerial("lastcontainer");
        if (Truth(UO.IsContainer(bag)))
        {
            UO.SetReceivingContainer(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
