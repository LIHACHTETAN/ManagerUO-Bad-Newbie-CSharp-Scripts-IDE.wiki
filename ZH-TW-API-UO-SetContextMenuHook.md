[Українська](API-UO-SetContextMenuHook) · [Русский](RU-API-UO-SetContextMenuHook) · [English](EN-API-UO-SetContextMenuHook) · [Deutsch](DE-API-UO-SetContextMenuHook) · [Français](FR-API-UO-SetContextMenuHook) · [Italiano](IT-API-UO-SetContextMenuHook) · [Español](ES-API-UO-SetContextMenuHook) · [繁體中文](ZH-TW-API-UO-SetContextMenuHook) · [日本語](JA-API-UO-SetContextMenuHook) · [한국어](KO-API-UO-SetContextMenuHook)

# UO.SetContextMenuHook

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SetContextMenuHook(object? arg0, object? arg1);
```

註冊上下文選單項目的一次性選擇。

## 參數

- `MenuID` — 選單物件的序列，簡化為uint； 0 適合任何 serial。這不是伺服器阿甘ID。
- `EntryNumber`－零點索引；負值將停用掛起的上下文掛鉤。 0..GetArrayLength(UO.GetContextMenu())-1。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Bridge將資料傳遞到_manager.SetContextMenuHook，其中儲存_contextMenuSerial/_contextMenuEntry。 ProcessMenuHooks 處理程序等待現有的符合上下文選單。
- 如果SelectYokoItem成功，則字段被清除為0/-1。此設定器不需要選單：單獨使用RequestContextMenu。呼叫本身不會阻止或確認伺服器操作。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 註冊上下文選單項目的一次性選擇。

```csharp
UO.SetContextMenuHook(0, 0);
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge將資料傳遞到_manager.SetContextMenuHook，其中儲存_contextMenuSerial/_contextMenuEntry。 ProcessMenuHooks 處理程序等待現有的符合上下文選單。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    UO.SetContextMenuHook(UO.Hex2Int(id), 0);
    UO.RequestContextMenu(id);
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 如果SelectYokoItem成功，則字段被清除為0/-1。此設定器不需要選單：單獨使用RequestContextMenu。呼叫本身不會阻止或確認伺服器操作。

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
        UO.SetContextMenuHook(0, -1);
        UO.Print(UO.GetContextMenu());
        return null;
    }
}
```
