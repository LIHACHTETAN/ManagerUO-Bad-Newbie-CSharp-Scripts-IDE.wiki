[Українська](API-UO-ClearChatUserIgnore) · [Русский](RU-API-UO-ClearChatUserIgnore) · [English](EN-API-UO-ClearChatUserIgnore) · [Deutsch](DE-API-UO-ClearChatUserIgnore) · [Français](FR-API-UO-ClearChatUserIgnore) · [Italiano](IT-API-UO-ClearChatUserIgnore) · [Español](ES-API-UO-ClearChatUserIgnore) · [繁體中文](ZH-TW-API-UO-ClearChatUserIgnore) · [日本語](JA-API-UO-ClearChatUserIgnore) · [한국어](KO-API-UO-ClearChatUserIgnore)

# UO.ClearChatUserIgnore

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.ClearChatUserIgnore();
```

刪除所有不區分大小寫的寄件者姓名過濾器JournalManager。

## 參數

沒有參數。

## 傳回值

void - 無回傳值。

## 行為

- 刪除過濾器不會刪除歷史條目或取消 AddJournalIgnore 文字過濾​​器。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。清除狀態-直接腳本

**參數與執行流程：**

- 刪除所有不區分大小寫的寄件者姓名過濾器JournalManager。

```csharp
UO.ClearChatUserIgnore();
```

### 2。設定後清除-腳本功能

**參數與執行流程：**

- 代表供應商重新啟用訊息顯示。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddChatUserIgnore("Vendor");
    UO.ClearChatUserIgnore();
    return null;
}
```

### 3。重新清除 - 腳本類

**參數與執行流程：**

- 清除空集是可以接受的，並且不會建立新設定。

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
        UO.ClearChatUserIgnore();
        UO.ClearChatUserIgnore();
        return null;
    }
}
```
