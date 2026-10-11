[Українська](API-UO-ShowJournal) · [Русский](RU-API-UO-ShowJournal) · [English](EN-API-UO-ShowJournal) · [Deutsch](DE-API-UO-ShowJournal) · [Français](FR-API-UO-ShowJournal) · [Italiano](IT-API-UO-ShowJournal) · [Español](ES-API-UO-ShowJournal) · [繁體中文](ZH-TW-API-UO-ShowJournal) · [日本語](JA-API-UO-ShowJournal) · [한국어](KO-API-UO-ShowJournal)

# UO.ShowJournal

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.ShowJournal();
```

開啟本機客戶端日誌視窗。

## 參數

沒有參數。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ShowJournal 呼叫 GameActions.OpenJournal(_world)。記錄不會被清除，文字也不會傳送到伺服器。
- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 開啟本機客戶端日誌視窗。

```csharp
UO.ShowJournal();
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ShowJournal 呼叫 GameActions.OpenJournal(_world)。記錄不會被清除，文字也不會傳送到伺服器。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print("Journal example");
    UO.ShowJournal();
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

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
        UO.ShowJournal();
        UO.Print(UO.LineCount());
        return null;
    }
}
```
