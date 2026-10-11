[Українська](API-UO-WaitingMenu) · [Русский](RU-API-UO-WaitingMenu) · [English](EN-API-UO-WaitingMenu) · [Deutsch](DE-API-UO-WaitingMenu) · [Français](FR-API-UO-WaitingMenu) · [Italiano](IT-API-UO-WaitingMenu) · [Español](ES-API-UO-WaitingMenu) · [繁體中文](ZH-TW-API-UO-WaitingMenu) · [日本語](JA-API-UO-WaitingMenu) · [한국어](KO-API-UO-WaitingMenu)

# UO.WaitingMenu

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.WaitingMenu();
```

讀取 _world.ServerMenus.Snapshot().Length != 0。

## 參數

沒有參數。

## 傳回值

數字標誌int：1 - ServerMenus 至少有一個選單，0 - 沒有。這是有一個選單，而不是等待腳本。

## 行為

- 讀取 _world.ServerMenus.Snapshot().Length != 0。舊版伺服器選單與常規伺服器命令和上下文選單是分開的。
- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 讀取 _world.ServerMenus.Snapshot().Length != 0。

```csharp
UO.Print(UO.WaitingMenu());
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 讀取 _world.ServerMenus.Snapshot().Length != 0。舊版伺服器選單與常規伺服器命令和上下文選單是分開的。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.WaitingMenu()))
    {
        UO.Print(UO.GetLastMenuItems());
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
        var before = UO.WaitingMenu();
        UO.Wait(500);
        var after = UO.WaitingMenu();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
