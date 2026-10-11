[Українська](API-UO-SetWarMode) · [Русский](RU-API-UO-SetWarMode) · [English](EN-API-UO-SetWarMode) · [Deutsch](DE-API-UO-SetWarMode) · [Français](FR-API-UO-SetWarMode) · [Italiano](IT-API-UO-SetWarMode) · [Español](ES-API-UO-SetWarMode) · [繁體中文](ZH-TW-API-UO-SetWarMode) · [日本語](JA-API-UO-SetWarMode) · [한국어](KO-API-UO-SetWarMode)

# UO.SetWarMode

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SetWarMode(object? arg0);
```

請求角色的戰鬥或和平模式。

## 參數

- `Value` - 0 - 和平模式；任何非零整數都是戰鬥模式。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- WarMode 將模式傳遞給GameActions。 ToggleWarMode：0 停用，任何非零值啟用。沒有玩家就沒有行動。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 請求角色的戰鬥或和平模式。

```csharp
UO.SetWarMode(1);
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- WarMode 將模式傳遞給GameActions。 ToggleWarMode：0 停用，任何非零值啟用。沒有玩家就沒有行動。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetWarMode(0);
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetWarMode(mode);
    }
}
```
