[Українська](API-UO-OpenIDE) · [Русский](RU-API-UO-OpenIDE) · [English](EN-API-UO-OpenIDE) · [Deutsch](DE-API-UO-OpenIDE) · [Français](FR-API-UO-OpenIDE) · [Italiano](IT-API-UO-OpenIDE) · [Español](ES-API-UO-OpenIDE) · [繁體中文](ZH-TW-API-UO-OpenIDE) · [日本語](JA-API-UO-OpenIDE) · [한국어](KO-API-UO-OpenIDE)

# UO.OpenIDE

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.OpenIDE();
void UO.OpenIDE(object? arg0);
```

## 參數

- `filePath` — 可選路徑。空白/空白－開啟編輯器而不選擇檔案；相對值從_manager.AutoloadPath解析，絕對值被保留。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Bridge.OpenIDE 準備要求的路徑，然後呼叫 Invoke YokoScriptEditorGump.Open(_world,請求)。文件中的腳本不是由 OpenIDE 指令執行。
- 編輯器是一個圖形窗口，而不是外部應用程式Launch。讀取/顯示檔案取決於路徑和編輯器邏輯的存在。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 打開圖形編輯器C#IDE。

```csharp
UO.OpenIDE();
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge.OpenIDE 準備要求的路徑，然後呼叫 Invoke YokoScriptEditorGump.Open(_world,請求)。文件中的腳本不是由 OpenIDE 指令執行。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.OpenIDE("Example.csx");
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 編輯器是一個圖形窗口，而不是外部應用程式Launch。讀取/顯示檔案取決於路徑和編輯器邏輯的存在。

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
        var path = "C:\\UO Scripts\\Example.csx";
        UO.OpenIDE(path);
        return null;
    }
}
```
