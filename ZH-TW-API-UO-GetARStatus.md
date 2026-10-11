[Українська](API-UO-GetARStatus) · [Русский](RU-API-UO-GetARStatus) · [English](EN-API-UO-GetARStatus) · [Deutsch](DE-API-UO-GetARStatus) · [Français](FR-API-UO-GetARStatus) · [Italiano](IT-API-UO-GetARStatus) · [Español](ES-API-UO-GetARStatus) · [繁體中文](ZH-TW-API-UO-GetARStatus) · [日本語](JA-API-UO-GetARStatus) · [한국어](KO-API-UO-GetARStatus)

# UO.GetARStatus

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetARStatus();
```

讀取目前管理器會話或全域用戶端自動重新連線的標誌。

## 參數

沒有參數。

## 傳回值

int 1 — 自動重新連線已啟用； 0 — 停用。

## 行為

- SessionControl.AutoReconnect 優先。如果缺少SessionControl，則使用Settings.GlobalSettings.Reconnect。這是一個設置，而不是當前連接的狀態或嘗試次數。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。讀取設定-直接腳本

**參數與執行流程：**

- 讀取未連接。

```csharp
var enabled = UO.GetARStatus();
UO.Print(Convert.ToString(enabled));
```

### 2。映射到連接 - 腳本函數

**參數與執行流程：**

- AR 設定和實際連接是兩個單獨的值。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enabled = UO.GetARStatus();
    var online = UO.Connected();
    UO.Print(Convert.ToString(enabled) + " " + Convert.ToString(online));
    return null;
}
```

### 3。 AR關閉時手動連接-場景類

**參數與執行流程：**

- Connect 停用自動重連時手動允許。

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
        if (Truth(UO.GetARStatus() == 0) && !(Truth(UO.Connected())))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
