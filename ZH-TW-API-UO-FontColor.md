[Українська](API-UO-FontColor) · [Русский](RU-API-UO-FontColor) · [English](EN-API-UO-FontColor) · [Deutsch](DE-API-UO-FontColor) · [Français](FR-API-UO-FontColor) · [Italiano](IT-API-UO-FontColor) · [Español](ES-API-UO-FontColor) · [繁體中文](ZH-TW-API-UO-FontColor) · [日本語](JA-API-UO-FontColor) · [한국어](KO-API-UO-FontColor)

# UO.FontColor

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.FontColor(object? arg0);
```

將 hue 設定為此腳本的後續本地 UO.UOAMessage。不改變角色的語音顏色、正常UO.Print、InfoFindList或IDE主題。

## 參數

- `color` — 強制數字索引 hue 0..65535，例如 0x0044。這不是RGB。裡面存有int，當輸出減少到ushort時； -1並不意味著重置，而是變成65535。新運行時間的初始值為0x03B2。沒有論證就沒有形式。

## 傳回值

void：無結果、舊顏色或成功標誌。若要稍後恢復設置，請將選定的 hue 儲存在腳本變數中。

## 行為

- 只改變狀態。 FontColor，不列印訊息或發送網路封包。
- 有效到同一運行時間的下一個FontColor。另一個獨立的腳本有它自己的狀態。 UO.Print(text,color)直接設定顏色，不讀取FontColor。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。突出顯示庫存警報 - 直接腳本

**參數與執行流程：**

- 0x0021 — 索引hue；最終的色調取決於客戶的色調檔案。訊息本地可見；它不是由角色說出來的。

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。通用顏色通知程式 - 腳本函數

**參數與執行流程：**

- 完整通知接受文本和hue。最後安裝的 hue 保留用於該運行時的下一個 UOAMessage。這裡沒有內建的 FontColor() 可供閱讀。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

### 3。恢復為已知基色 - 腳本類

**參數與執行流程：**

- 0x03B2 — 新運行時的初始值FontColor。最後根據正常完成/錯誤處理準確地返回選定的基礎；它不會恢復未知的先前值。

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
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```
