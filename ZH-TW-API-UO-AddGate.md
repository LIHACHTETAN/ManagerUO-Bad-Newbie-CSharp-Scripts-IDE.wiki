[Українська](API-UO-AddGate) · [Русский](RU-API-UO-AddGate) · [English](EN-API-UO-AddGate) · [Deutsch](DE-API-UO-AddGate) · [Français](FR-API-UO-AddGate) · [Italiano](IT-API-UO-AddGate) · [Español](ES-API-UO-AddGate) · [繁體中文](ZH-TW-API-UO-AddGate) · [日本語](JA-API-UO-AddGate) · [한국어](KO-API-UO-AddGate)

# UO.AddGate

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.AddGate(object? arg0);
```

## 參數

- `bookSerial` 是相容腳本儲存為舊清單條目的識別碼值。在目前運行時，該值被序列化為字串；該命令不會檢查世界中是否存在物件。

## 傳回值

`void`。該團隊未確認該書的可用性或遊戲入口網站的創建。

## 行為

- 該值被加入到目前運行時狀態的清單`AddGate`中。在 ClassicUO 中，此相容性清單不會觸發遊戲操作，並且沒有記錄的公共 getter 可供讀取。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。將 ID 儲存為遺留數據，無需打開大門。 - 直接腳本

**參數與執行流程：**

- 將 ID 儲存為遺留數據，無需打開大門。

```csharp
UO.AddGate("0x40012345");
```

### 2。使用傳遞給相容腳本的字串中的值。 - 腳本功能

**參數與執行流程：**

- 使用傳遞給相容腳本的字串中的值。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bookSerial = "0x40012345";
    UO.AddGate(bookSerial);
    return null;
}
```

### 3。將值寫入運行時列表AddGate。 - 脚本类

**參數與執行流程：**

- 將值寫入運行時列表AddGate。
- 呼叫儲存相容性資料；他在世界上不使用這本書。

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
        RememberGateBook("0x40012345");
        return null;
    }

    void RememberGateBook(dynamic bookSerial)
    {
        UO.AddGate(bookSerial);
    }
}
```
