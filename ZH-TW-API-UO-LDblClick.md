[Українська](API-UO-LDblClick) · [Русский](RU-API-UO-LDblClick) · [English](EN-API-UO-LDblClick) · [Deutsch](DE-API-UO-LDblClick) · [Français](FR-API-UO-LDblClick) · [Italiano](IT-API-UO-LDblClick) · [Español](ES-API-UO-LDblClick) · [繁體中文](ZH-TW-API-UO-LDblClick) · [日本語](JA-API-UO-LDblClick) · [한국어](KO-API-UO-LDblClick)

# UO.LDblClick

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.LDblClick(object? arg0, object? arg1);
```

合成雙擊滑鼠：左鍵。

## 參數

- `x` — ClassicUO 視窗像素中的 int X，而非世界座標。
- `y` — ClassicUO 視窗像素中的 int Y，而非世界座標。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後MouseButton 向下/向上兩次。雙擊之間沒有停頓。
- 需要開啟輸入焦點的 ClassicUO 圖形視窗；否則RequireGameInput拋出InvalidOperationException。 user32 mouse_event 在 Windows 上可用。點下的按鈕/物件取決於目前介面。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 合成雙擊滑鼠：左鍵。

```csharp
UO.LDblClick(100, 100);
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後MouseButton 向下/向上兩次。雙擊之間沒有停頓。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 120;
    var y = 140;
    UO.LDblClick(x, y);
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 需要開啟輸入焦點的 ClassicUO 圖形視窗；否則RequireGameInput拋出InvalidOperationException。 user32 mouse_event 在 Windows 上可用。點下的按鈕/物件取決於目前介面。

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LDblClick(x, y);
    }
}
```
