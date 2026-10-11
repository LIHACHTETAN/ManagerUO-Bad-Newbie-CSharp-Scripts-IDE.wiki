[Українська](API-UO-AddRecall) · [Русский](RU-API-UO-AddRecall) · [English](EN-API-UO-AddRecall) · [Deutsch](DE-API-UO-AddRecall) · [Français](FR-API-UO-AddRecall) · [Italiano](IT-API-UO-AddRecall) · [Español](ES-API-UO-AddRecall) · [繁體中文](ZH-TW-API-UO-AddRecall) · [日本語](JA-API-UO-AddRecall) · [한국어](KO-API-UO-AddRecall)

# UO.AddRecall

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.AddRecall(object? arg0);
```

## 參數

- `bookSerial` 是相容腳本儲存為舊清單條目的識別碼值。運行時將傳遞的值序列化為字串。

## 傳回值

`void`。該呼叫不會傳回結果，也不會確認該書是否存在。

## 行為

- 該值被加入到目前運行時狀態的清單`AddRecall`中。在 ClassicUO 中，此相容性清單本身不會發送遊戲命令，並且沒有記錄的公共 getter 可供讀取。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。將值儲存為相容性數據，不執行 Recall。 - 直接腳本

**參數與執行流程：**

- 將值儲存為相容性數據，不執行 Recall。

```csharp
UO.AddRecall("0x40012345");
```

### 2。通过字符串变量传递标识符。 - 腳本功能

**參數與執行流程：**

- 透過字串變數傳遞標識符。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bookSerial = "0x40012345";
    UO.AddRecall(bookSerial);
    return null;
}
```

### 3。每個呼叫都會在目前運行時的AddRecall新增一個單獨的條目。 - 腳本類

**參數與執行流程：**

- 每個呼叫都會在目前運行時的AddRecall新增一個單獨的條目。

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
        UO.AddRecall("0x40012345");
        UO.AddRecall("0x40012346");
        return null;
    }
}
```
