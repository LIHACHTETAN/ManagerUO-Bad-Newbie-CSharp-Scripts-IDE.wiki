[Українська](API-UO-WarMode) · [Русский](RU-API-UO-WarMode) · [English](EN-API-UO-WarMode) · [Deutsch](DE-API-UO-WarMode) · [Français](FR-API-UO-WarMode) · [Italiano](IT-API-UO-WarMode) · [Español](ES-API-UO-WarMode) · [繁體中文](ZH-TW-API-UO-WarMode) · [日本語](JA-API-UO-WarMode) · [한국어](KO-API-UO-WarMode)

# UO.WarMode

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.WarMode();
void UO.WarMode(object? arg0);
```

讀取或查詢角色的戰鬥模式。

## 參數

- `mode` - 可選 int：0 停用，任何非零值啟用。沒有參數的形式只能讀取。

## 傳回值

無參數數字標誌int：1 - 當前玩家處於戰鬥模式，0 - 和平模式/無玩家。使用模式 - null，沒有結果。

## 行為

- WarMode() 在本機讀取 Player.InWarMode。 WarMode(mode) 使用所選模式呼叫GameActions.ToggleWarMode；如果沒有 Player，則不會執行請求。
- 不要將帶有參數的表單的結果指派給變數。立即重讀並不是在線確認。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 讀取或查詢角色的戰鬥模式。

```csharp
var active = UO.WarMode();
UO.Print(active);
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- WarMode() 在本機讀取 Player.InWarMode。 WarMode(mode) 使用所選模式呼叫GameActions.ToggleWarMode；如果沒有 Player，則不會執行請求。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WarMode(1);
    UO.Wait(250);
    UO.Print(UO.WarMode());
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 不要將帶有參數的表單的結果指派給變數。立即重讀並不是在線確認。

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
        var before = UO.WarMode();
        UO.WarMode(0);
        UO.Print(before);
        return null;
    }
}
```
