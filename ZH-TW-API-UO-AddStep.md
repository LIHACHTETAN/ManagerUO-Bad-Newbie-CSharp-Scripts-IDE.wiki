[Українська](API-UO-AddStep) · [Русский](RU-API-UO-AddStep) · [English](EN-API-UO-AddStep) · [Deutsch](DE-API-UO-AddStep) · [Français](FR-API-UO-AddStep) · [Italiano](IT-API-UO-AddStep) · [Español](ES-API-UO-AddStep) · [繁體中文](ZH-TW-API-UO-AddStep) · [日本語](JA-API-UO-AddStep) · [한국어](KO-API-UO-AddStep)

# UO.AddStep

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.AddStep(object? arg0);
```

## 參數

- `directions` 是運行時轉換為文字並新增至相容性清單`AddStep` 的值。方向本身是不可解釋的。

## 傳回值

`void`。該呼叫不傳回值，也不確認移動。

## 行為

- 每次呼叫都會將參數的字串表示形式加入到目前運行時狀態的清單 `AddStep` 中。此遺留條目不發送運動命令，並且在當前實作中沒有公共 getter。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。將值寫入遺留清單；角色不動。 - 直接腳本

**參數與執行流程：**

- 將值寫入遺留清單；角色不動。

```csharp
UO.AddStep(2);
```

### 2。傳遞文字值：它儲存為記錄而不是作為指令執行。 - 腳本功能

**參數與執行流程：**

- 傳遞文字值：它儲存為記錄而不是作為指令執行。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var legacyValue = "east";
    UO.AddStep(legacyValue);
    return null;
}
```

### 3。每個呼叫都會在目前運行時的AddStep新增一個單獨的條目。 - 腳本類

**參數與執行流程：**

- 每個呼叫都會在目前運行時的AddStep新增一個單獨的條目。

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
        UO.AddStep(1);
        UO.AddStep(2);
        return null;
    }
}
```
