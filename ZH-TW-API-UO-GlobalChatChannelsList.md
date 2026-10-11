[Українська](API-UO-GlobalChatChannelsList) · [Русский](RU-API-UO-GlobalChatChannelsList) · [English](EN-API-UO-GlobalChatChannelsList) · [Deutsch](DE-API-UO-GlobalChatChannelsList) · [Français](FR-API-UO-GlobalChatChannelsList) · [Italiano](IT-API-UO-GlobalChatChannelsList) · [Español](ES-API-UO-GlobalChatChannelsList) · [繁體中文](ZH-TW-API-UO-GlobalChatChannelsList) · [日本語](JA-API-UO-GlobalChatChannelsList) · [한국어](KO-API-UO-GlobalChatChannelsList)

# UO.GlobalChatChannelsList

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GlobalChatChannelsList();
```

Bridge 回傳ChatManager.Channels.Keys.OrderBy(name => name)。

## 參數

沒有參數。

## 傳回值

通道名稱字串數組，按名稱排序。空的本機表會產生空數組。

## 行為

- Bridge 回傳ChatManager.Channels.Keys.OrderBy(name => name)。該列表對於客戶端來說是已知的，並且在伺服器更新之前可能不完整。
- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- Bridge 回傳ChatManager.Channels.Keys.OrderBy(name => name)。

```csharp
var channels = UO.GlobalChatChannelsList();
UO.Print(UO.GetArrayLength(channels));
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge 回傳ChatManager.Channels.Keys.OrderBy(name => name)。該列表對於客戶端來說是已知的，並且在伺服器更新之前可能不完整。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var channels = UO.GlobalChatChannelsList();
    if (Truth(UO.GetArrayLength(channels) > 0))
    {
        UO.Print(channels[0]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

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
        var before = UO.GlobalChatChannelsList();
        UO.Wait(500);
        var after = UO.GlobalChatChannelsList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
