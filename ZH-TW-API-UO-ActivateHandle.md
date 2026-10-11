[Українська](API-UO-ActivateHandle) · [Русский](RU-API-UO-ActivateHandle) · [English](EN-API-UO-ActivateHandle) · [Deutsch](DE-API-UO-ActivateHandle) · [Français](FR-API-UO-ActivateHandle) · [Italiano](IT-API-UO-ActivateHandle) · [Español](ES-API-UO-ActivateHandle) · [繁體中文](ZH-TW-API-UO-ActivateHandle) · [日本語](JA-API-UO-ActivateHandle) · [한국어](KO-API-UO-ActivateHandle)

# UO.ActivateHandle

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.ActivateHandle();
```

請求 Windows/SDL 將目前用戶端視窗置於最前面。沒有爭論或結果。這是一個視窗命令，而不是一個專案、技能或目標應用程式；實際焦點取決於視窗系統。

## 參數

沒有參數。

## 傳回值

`void`。該呼叫僅請求啟動視窗；它不承認視窗系統將其帶到前台。

## 行為

- 客戶端透過SDL升起遊戲視圖視窗。該命令不會發送遊戲資料包或在世界中執行操作。最小化的視窗或視窗系統的限制可能會妨礙實際焦點。
- RequireGameView 需要 Client.Game。如果 ClassicUO 圖形視窗未打開，則橋會拋出 InvalidOperationException。 SDL_RaiseWindow 請求提升現有視窗；關於焦點的決定留給視窗系統。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。請求將客戶端視窗置於前台。 - 直接腳本

**參數與執行流程：**

- 請求將客戶端視窗置於前台。

```csharp
UO.ActivateHandle();
```

### 2。連接到遊戲之前不要請求視窗焦點。 - 腳本功能

**參數與執行流程：**

- 連接到遊戲之前不要請求視窗焦點。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.ActivateHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。將視窗操作包裝到可重複使用的過程。 - 腳本類

**參數與執行流程：**

- 將視窗操作包裝到可重複使用的過程。
- 透過輔助過程執行請求。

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
        RunAction();
        return null;
    }

    void RunAction()
    {
        UO.ActivateHandle();
    }
}
```
