[Українська](API-UO-AddToSystemJournalEx) · [Русский](RU-API-UO-AddToSystemJournalEx) · [English](EN-API-UO-AddToSystemJournalEx) · [Deutsch](DE-API-UO-AddToSystemJournalEx) · [Français](FR-API-UO-AddToSystemJournalEx) · [Italiano](IT-API-UO-AddToSystemJournalEx) · [Español](ES-API-UO-AddToSystemJournalEx) · [繁體中文](ZH-TW-API-UO-AddToSystemJournalEx) · [日本語](JA-API-UO-AddToSystemJournalEx) · [한국어](KO-API-UO-AddToSystemJournalEx)

# UO.AddToSystemJournalEx

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.AddToSystemJournalEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

將本機行輸出到遊戲視窗並記錄指定設計的近似顯示。對於可區分的腳本診斷訊息很有用。

## 參數

- `TextColor` — 0xRRGGBB 格式的文字顏色，而非 UO hue。不使用 Alpha 通道。範例 0xFF8800 - 橘色；引擎從UO調色盤中選擇最接近的顏色。
- `BGColor` - 負數 - 預設背景；非負 - RGB 0xRRGGBB。請求的背景被寫入IDE的輸出，但線後面的單獨彩色矩形不會在遊戲視窗中繪製。
- `FontSize` — 請求的大小（以點為單位）：值 <= 0 替換為 10，然後套用範圍 4..72。遊戲字體數量以整數計算：(size + 1) / 3；遊戲視窗中沒有確切的桌面尺寸。
- `FontName` — 用於寫入設計資訊以輸出 IDE 的字體名稱。邊緣周圍的空白被刪除；空值表示 Consolas。此命令不會將任意 Windows 字型載入到遊戲視窗中。

## 傳回值

對返回類型為`void`的方法的呼叫被編寫為獨立語句C#；無法分配或檢查結果。完成聲明並不構成遊戲伺服器的確認。

## 行為

- 所有五個參數都是必需的：Text、TextColor、BGColor、FontSize、FontName。文字在本地可見；在IDE中，額外保存了請求的設計。背景顏色和字體名稱是設計提示，不能保證準確重現。 ConColor 不會改變顯式傳遞的RGB。
- 該訊息將發送到遊戲視窗的左下區域和本地日誌。輸出 IDE 中提供了副本。在管理員的常規日誌中，啟用腳本訊息過濾器：該條目在沒有遊戲視窗的情況下可用。伺服器系統訊息過濾器不會選擇此類記錄。網路語音包不傳送。頭部上方的銘文是UO.CharPrint。
- [UO.Print](ZH-TW-API-UO-Print) · [UO.CharPrint](ZH-TW-API-UO-CharPrint) · [UO.ClientPrintEx](ZH-TW-API-UO-ClientPrintEx) · [UO.AddToSystemJournalEx](ZH-TW-API-UO-AddToSystemJournalEx)

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。 UO.AddToSystemJournalEx - 1 - 直接脚本

**參數與執行流程：**

- 橘色訊息，預設背景 - 1，大小12：這使得遊戲字體4。 Consolas 儲存在IDE資訊中。由於遊戲調色板的原因，顏色可能與確切的RGB有所不同。

```csharp
UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas");
```

### 2。 UO.AddToSystemJournalEx — 2 — 腳本函數

**參數與執行流程：**

- 0x112233 的正 BGColor 值將後台請求儲存在IDE 中。使用FontSize=0 10時，空的FontName就變成Consolas。在遊戲視窗中，背景不會根據此參數被繪製。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddToSystemJournalEx("Formatting details", 0x33AAFF, 0x112233, 0, "");
    return null;
}
```

### 3。 UO.AddToSystemJournalEx - 3 - 場景類

**參數與執行流程：**

- ReportCount是一個完全聲明的過程。它僅報告數量的變化，選擇綠色RGB表示增加，選擇紅色表示減少。傳回新數量以供下次比較；結果屬於ReportCount，而不是AddToSystemJournalEx。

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
        var previous = 10;
        previous = ReportCount(previous, 12);
        return null;
    }

    dynamic ReportCount(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            var textColor = 0xCC3333;
            if (Truth(current > previous))
            {
                textColor = 0x33AA66;
            }

            UO.AddToSystemJournalEx("Count: " + Convert.ToString(current), textColor, -1, 10, "Consolas");
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
