[Українська](API-UO-SetMulPath) · [Русский](RU-API-UO-SetMulPath) · [English](EN-API-UO-SetMulPath) · [Deutsch](DE-API-UO-SetMulPath) · [Français](FR-API-UO-SetMulPath) · [Italiano](IT-API-UO-SetMulPath) · [Español](ES-API-UO-SetMulPath) · [繁體中文](ZH-TW-API-UO-SetMulPath) · [日本語](JA-API-UO-SetMulPath) · [한국어](KO-API-UO-SetMulPath)

# UO.SetMulPath

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SetMulPath(object? arg0);
```

在運行時保存路徑字串mulPath。

## 參數

- `pathValue` — 透過 ToString 發送文字；儲存為已傳送。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 分配 mulPath = ToString 或空字串。該函數不會開啟文件，不會重新載入地圖數據，也不會檢查路徑可用性。
- 這是目前運行時的兼容性儲存。項目私有mulPath/showZ沒有消費者；該更改不會重新載入資源或更改高度顯示。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 在運行時保存路徑字串mulPath。

```csharp
UO.SetMulPath("C:\\Ultima Online");
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 分配 mulPath = ToString 或空字串。該函數不會開啟文件，不會重新載入地圖數據，也不會檢查路徑可用性。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetMulPath("");
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 這是目前運行時的兼容性儲存。項目私有mulPath/showZ沒有消費者；該更改不會重新載入資源或更改高度顯示。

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
        ApplyValue("C:\\Ultima Online");
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetMulPath(value);
    }
}
```
