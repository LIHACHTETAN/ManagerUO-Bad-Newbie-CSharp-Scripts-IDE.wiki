[Українська](API-UO-SetSilentMode) · [Русский](RU-API-UO-SetSilentMode) · [English](EN-API-UO-SetSilentMode) · [Deutsch](DE-API-UO-SetSilentMode) · [Français](FR-API-UO-SetSilentMode) · [Italiano](IT-API-UO-SetSilentMode) · [Español](ES-API-UO-SetSilentMode) · [繁體中文](ZH-TW-API-UO-SetSilentMode) · [日本語](JA-API-UO-SetSilentMode) · [한국어](KO-API-UO-SetSilentMode)

# UO.SetSilentMode

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SetSilentMode(object? arg0);
```

更改本地標誌SilentMode運行時。

## 參數

- `Value` - 0 關閉；任何非零整數包括。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 將 SilentMode 儲存為 0/1。 GumpLinesResult讀取標誌：使用0將非空結果GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription另外列印到文字視窗中並開啟它；使用1，此附加顯示被抑制。傳回的數組不會改變。其他Print聲音和伺服器訊息不會被抑制。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 將 SilentMode 儲存為 0/1。 GumpLinesResult讀取標誌：使用0將非空結果GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription另外列印到文字視窗中並開啟它；使用1，此附加顯示被抑制。傳回的數組不會改變。其他Print聲音和伺服器訊息不會被抑制。

```csharp
UO.SetSilentMode(1);
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 將 SilentMode 儲存為 0/1。 GumpLinesResult讀取標誌：使用0將非空結果GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription另外列印到文字視窗中並開啟它；使用1，此附加顯示被抑制。傳回的數組不會改變。其他Print聲音和伺服器訊息不會被抑制。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(0);
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 將 SilentMode 儲存為 0/1。 GumpLinesResult讀取標誌：使用0將非空結果GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription另外列印到文字視窗中並開啟它；使用1，此附加顯示被抑制。傳回的數組不會改變。其他Print聲音和伺服器訊息不會被抑制。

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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetSilentMode(value);
    }
}
```
