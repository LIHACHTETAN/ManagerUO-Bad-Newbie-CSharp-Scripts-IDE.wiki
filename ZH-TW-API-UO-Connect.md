[Українська](API-UO-Connect) · [Русский](RU-API-UO-Connect) · [English](EN-API-UO-Connect) · [Deutsch](DE-API-UO-Connect) · [Français](FR-API-UO-Connect) · [Italiano](IT-API-UO-Connect) · [Español](ES-API-UO-Connect) · [繁體中文](ZH-TW-API-UO-Connect) · [日本語](JA-API-UO-Connect) · [한국어](KO-API-UO-Connect)

# UO.Connect

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.Connect();
```

請求連線或重新連線目前客戶端會話。

## 參數

沒有參數。

## 傳回值

void - 無回傳值。

## 行為

- 在管理器會話中，呼叫 SessionControl.RequestConnect。在獨立客戶端中，活動/準備連線保持不變。
- 對於GameScene，計劃保存重新連接，以免在更新期間更改場景。即使自動重新連線關閉，LoginScene 使用目前帳戶和儲存的密碼，開啟重新連線並使用記住的碎片/字元呼叫Connect。
- 團隊並沒有等待進入這個世界。如果進一步的操作需要連接，請在單獨等待後檢查UO.Connected。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。連接 - 直接腳本

**參數與執行流程：**

- 通話僅發起連線。

```csharp
UO.Connect();
```

### 2。無連接時連接-腳本函數

**參數與執行流程：**

- 驗證可以避免重新請求。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Connected())))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。稍後檢查狀態 - 腳本類

**參數與執行流程：**

- 等待1000毫秒並不能保證進入；輸出顯示實際的當前標誌。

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
        UO.Connect();
        await Delay(1000);
        UO.Print(Convert.ToString(UO.Connected()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
