[Українська](API-UO-AddJournalIgnore) · [Русский](RU-API-UO-AddJournalIgnore) · [English](EN-API-UO-AddJournalIgnore) · [Deutsch](DE-API-UO-AddJournalIgnore) · [Français](FR-API-UO-AddJournalIgnore) · [Italiano](IT-API-UO-AddJournalIgnore) · [Español](ES-API-UO-AddJournalIgnore) · [繁體中文](ZH-TW-API-UO-AddJournalIgnore) · [日本語](JA-API-UO-AddJournalIgnore) · [한국어](KO-API-UO-AddJournalIgnore)

# UO.AddJournalIgnore

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.AddJournalIgnore(object? arg0);
```

為 ClassicUO 遊戲日誌條目新增本機文字篩選器。

## 參數

- `Convert.ToString` - 要在日記條目文字中搜尋的非空白文字片段。

## 傳回值

`void`。該命令不傳回匹配數。

## 行為

- 文字的邊緣被切斷；不添加空行。檢查記錄時，以不區分大小寫的方式搜尋子字串。匹配的條目本地隱藏在客戶端日誌中；伺服器未收到過濾器。 `UO.ClearJournalIgnore()` 清除所有新增的文字過濾器。已顯示的項目在清除後不會恢復。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。隱藏包含此短語的新貼文。 - 直接腳本

**參數與執行流程：**

- 隱藏包含此短語的新貼文。

```csharp
UO.AddJournalIgnore("You see");
```

### 2。過濾器搜尋不區分大小寫的子字串。 - 腳本功能

**參數與執行流程：**

- 過濾器搜尋不區分大小寫的子字串。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var phrase = "vendor";
    UO.AddJournalIgnore(phrase);
    return null;
}
```

### 3。多個呼叫添加獨立的文字過濾器。 - 腳本類

**參數與執行流程：**

- 多個呼叫添加獨立的文字過濾器。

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
        UO.AddJournalIgnore("You see");
        UO.AddJournalIgnore("vendor");
        return null;
    }
}
```
