[Українська](API-UO-AddChatUserIgnore) · [Русский](RU-API-UO-AddChatUserIgnore) · [English](EN-API-UO-AddChatUserIgnore) · [Deutsch](DE-API-UO-AddChatUserIgnore) · [Français](FR-API-UO-AddChatUserIgnore) · [Italiano](IT-API-UO-AddChatUserIgnore) · [Español](ES-API-UO-AddChatUserIgnore) · [繁體中文](ZH-TW-API-UO-AddChatUserIgnore) · [日本語](JA-API-UO-AddChatUserIgnore) · [한국어](KO-API-UO-AddChatUserIgnore)

# UO.AddChatUserIgnore

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.AddChatUserIgnore(object? arg0);
```

將寄件者姓名新增至本機日誌訊息過濾清單。過濾器在此客戶端上運行，不會向伺服器發送請求。

## 參數

- `UserName` 是日誌發送者的名稱。空值或包含空格的值將被忽略；邊緣空間被移除。

## 傳回值

`void`。該命令不會傳回新增成功的訊息。

## 行為

- 寄件者姓名比較不區分大小寫。來自符合名稱的訊息被本機日誌過濾器隱藏；這不會阻止伺服器上的玩家。 `UO.ClearChatUserIgnore()` 清除整個本地名稱清單。清除過濾器不會恢復已從顯示中排除的記錄。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。在目前租用戶中隱藏此名稱下的新日誌條目。 - 直接腳本

**參數與執行流程：**

- 在目前租用戶中隱藏此名稱下的新日誌條目。

```csharp
UO.AddChatUserIgnore("ExampleVendor");
```

### 2。透過字串變數傳遞名稱。 - 腳本功能

**參數與執行流程：**

- 透過字串變數傳遞名稱。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sender = "ExampleVendor";
    UO.AddChatUserIgnore(sender);
    return null;
}
```

### 3。將兩個名字加入本地過濾器；該呼叫不會在伺服器上阻止它們。 - 腳本類

**參數與執行流程：**

- 將兩個名字加入本地過濾器；該呼叫不會在伺服器上阻止它們。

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
        UO.AddChatUserIgnore("ExampleVendor");
        UO.AddChatUserIgnore("ExamplePlayer");
        return null;
    }
}
```
