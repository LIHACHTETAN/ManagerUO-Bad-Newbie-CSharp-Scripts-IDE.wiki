[Українська](API-UO-ShutdownWindows) · [Русский](RU-API-UO-ShutdownWindows) · [English](EN-API-UO-ShutdownWindows) · [Deutsch](DE-API-UO-ShutdownWindows) · [Français](FR-API-UO-ShutdownWindows) · [Italiano](IT-API-UO-ShutdownWindows) · [Español](ES-API-UO-ShutdownWindows) · [繁體中文](ZH-TW-API-UO-ShutdownWindows) · [日本語](JA-API-UO-ShutdownWindows) · [한국어](KO-API-UO-ShutdownWindows)

# UO.ShutdownWindows

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.ShutdownWindows(object? arg0);
```

始終拒絕透過腳本關閉 Windows 的嘗試。

## 參數

- `state` - 舊參數儲存在簽名中，但未使用：任何呼叫都會被阻止。

## 傳回值

沒有正常結果：NativeSubrutineException，並顯示訊息「shutdownwindows 被故意阻止：腳本可能無法關閉 Windows」。

## 行為

- ExecuteLegacyManualAlias 立即拋出異常。不執行任何關閉、重新啟動或啟動外部程序的操作。
- 所有三個範例都故意顯示禁止的呼叫並在運行時失敗。它們不能作為成功關閉的條件。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 始終拒絕透過腳本關閉 Windows 的嘗試。

```csharp
UO.ShutdownWindows(0);
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias 立即拋出異常。不執行任何關閉、重新啟動或啟動外部程序的操作。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ShutdownWindows(1);
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 所有三個範例都故意顯示禁止的呼叫並在運行時失敗。它們不能作為成功關閉的條件。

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
        UO.Print("The next command is expected to fail");
        UO.ShutdownWindows(0);
        return null;
    }
}
```
