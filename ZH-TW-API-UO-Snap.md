[Українська](API-UO-Snap) · [Русский](RU-API-UO-Snap) · [English](EN-API-UO-Snap) · [Deutsch](DE-API-UO-Snap) · [Français](FR-API-UO-Snap) · [Italiano](IT-API-UO-Snap) · [Español](ES-API-UO-Snap) · [繁體中文](ZH-TW-API-UO-Snap) · [日本語](JA-API-UO-Snap) · [한국어](KO-API-UO-Snap)

# UO.Snap

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.Snap();
int UO.Snap(object? arg0);
int UO.Snap(object? arg0, object? arg1);
int UO.Snap(object? arg0, object? arg1, object? arg2);
```

儲存客戶端圖形視窗的快照。

## 參數

- `name` — 可選檔名。 .jpg/.jpeg 選擇JPEG，其他/無選擇PNG。名稱中的目錄被刪除；僅使用基本名稱。
- `file` — 可選檔名。 .jpg/.jpeg 選擇JPEG，其他/無選擇PNG。名稱中的目錄被刪除；僅使用基本名稱。
- `quality` — 可選 int，預設為100，僅限於1..100。影響JPEG； PNG 不使用有損質量。
- `includeUI` - 可選bool，預設true。 false 在沒有 UI 的情況下繪製世界/光線。

## 傳回值

數位標誌int：1 - 影像檔案已儲存，0 - 擷取/寫入錯誤。如果沒有圖形窗口，RequireGameView會在TakeScreenshot之前拋出錯誤。

## 行為

- TakeScreenshot寫入ExecutablePath/Data/Client/Screenshots，清除無效的名稱字符，如果為空則自動按日期選擇名稱，如果存在現有文件則添加_2/_3。不使用任意絕對路徑。
- 用UI讀取後台緩衝區；沒有 UI 創建 RenderTarget2D 並渲染世界。 JPEG暫時設定FNA_GRAPHICS_JPEG_SAVE_QUALITY並恢復；PNGSaveAsPng。 TakeScreenshot 內的錯誤被記錄並給出為 0。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 儲存客戶端圖形視窗的快照。

```csharp
UO.Print(UO.Snap());
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- TakeScreenshot寫入ExecutablePath/Data/Client/Screenshots，清除無效的名稱字符，如果為空則自動按日期選擇名稱，如果存在現有文件則添加_2/_3。不使用任意絕對路徑。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Snap("manual-example.jpg", 85));
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 用UI讀取後台緩衝區；沒有 UI 創建 RenderTarget2D 並渲染世界。 JPEG暫時設定FNA_GRAPHICS_JPEG_SAVE_QUALITY並恢復；PNGSaveAsPng。 TakeScreenshot 內的錯誤被記錄並給出為 0。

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
        UO.Print(UO.Snap("manual-world.png", 100, false));
        return null;
    }
}
```
