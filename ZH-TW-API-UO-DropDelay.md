[Українська](API-UO-DropDelay) · [Русский](RU-API-UO-DropDelay) · [English](EN-API-UO-DropDelay) · [Deutsch](DE-API-UO-DropDelay) · [Français](FR-API-UO-DropDelay) · [Italiano](IT-API-UO-DropDelay) · [Español](ES-API-UO-DropDelay) · [繁體中文](ZH-TW-API-UO-DropDelay) · [日本語](JA-API-UO-DropDelay) · [한국어](KO-API-UO-DropDelay)

# UO.DropDelay

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.DropDelay();
dynamic UO.DropDelay(object? arg0);
```

讀取或更改專案傳輸使用的GrabDelay運行時延遲。

## 參數

- `value` — 可選延遲（以毫秒為單位）；橋接限制為50..10000。

## 傳回值

沒有目前 GrabDelay 的 int 參數。即使兩個表單的元資料都包含 object?，條目表單也會傳回 null。

## 行為

- SetDropDelay和GetDropDelay使用狀態。 GrabDelay。此設定指定客戶端傳輸延遲，而不是由伺服器確認傳輸完成。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。讀取延遲 - 直接腳本

**參數與執行流程：**

- 讀取返回毫秒。

```csharp
var ms = UO.DropDelay();
UO.Print(Convert.ToString(ms));
```

### 2。設定延遲 - 腳本函數

**參數與執行流程：**

- 該條目設定250毫秒。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DropDelay(250);
    return null;
}
```

### 3。邊框底部 - 腳本類

**參數與執行流程：**

- 歸零限制為50 ms，之後恢復為先前的值。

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
        var previous = UO.DropDelay();
        UO.DropDelay(0);
        UO.Print(Convert.ToString(UO.DropDelay()));
        UO.DropDelay(previous);
        return null;
    }
}
```
