[Українська](API-UO-FillInfoWindow) · [Русский](RU-API-UO-FillInfoWindow) · [English](EN-API-UO-FillInfoWindow) · [Deutsch](DE-API-UO-FillInfoWindow) · [Français](FR-API-UO-FillInfoWindow) · [Italiano](IT-API-UO-FillInfoWindow) · [Español](ES-API-UO-FillInfoWindow) · [繁體中文](ZH-TW-API-UO-FillInfoWindow) · [日本語](JA-API-UO-FillInfoWindow) · [한국어](KO-API-UO-FillInfoWindow)

# UO.FillInfoWindow

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.FillInfoWindow(object? arg0);
```

向文字視窗新增一行並顯示它。

## 參數

- `S`——行文本；該值被轉換為string。

## 傳回值

void - 無回傳值。

## 行為

- 先前累積的行將保留至 MaxTextWindowLines 限制。
- TextPrint 新增一行並顯示 YokoTextWindowGump 本身； TextOpen 確保開啟狀態。當緩衝區溢位時，最舊的行將被刪除。這是一個單獨的文字窗口，不是伺服器指南，也不是UO.GetInfo。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。顯示行 - 直接腳本

**參數與執行流程：**

- 文字被傳送到客戶端文字視窗。

```csharp
UO.FillInfoWindow("Status ready");
```

### 2。來自變數的文字 - 腳本函數

**參數與執行流程：**

- 此串由本地電流 HP 組成。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillInfoWindow(status);
    return null;
}
```

### 3。連續兩行 - 腳本類

**參數與執行流程：**

- 第二個命令在第一個命令之後新增第二個命令。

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
        UO.FillInfoWindow("first");
        UO.FillInfoWindow("second");
        return null;
    }
}
```
