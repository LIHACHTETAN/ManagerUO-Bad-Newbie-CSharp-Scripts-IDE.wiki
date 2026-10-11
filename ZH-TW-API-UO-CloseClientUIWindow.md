[Українська](API-UO-CloseClientUIWindow) · [Русский](RU-API-UO-CloseClientUIWindow) · [English](EN-API-UO-CloseClientUIWindow) · [Deutsch](DE-API-UO-CloseClientUIWindow) · [Français](FR-API-UO-CloseClientUIWindow) · [Italiano](IT-API-UO-CloseClientUIWindow) · [Español](ES-API-UO-CloseClientUIWindow) · [繁體中文](ZH-TW-API-UO-CloseClientUIWindow) · [日本語](JA-API-UO-CloseClientUIWindow) · [한국어](KO-API-UO-CloseClientUIWindow)

# UO.CloseClientUIWindow

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.CloseClientUIWindow(object? arg0, object? arg1);
```

關閉特定物件的指定類型的本機用戶端視窗。例如，您可以刪除角色的紙娃娃、他的狀態或背包視窗。該命令不會關閉遊戲用戶端，也不會回應伺服器的 Gump 按鈕。

## 參數

- `UIWindowType` — 強制數字視窗代碼：0 — 紙娃娃（裝備），1 — 角色狀態，2 — 個人資料，3 — 容器。這是四個代碼的單獨列表，不是 graphic/type 主體，也不是 ID 伺服器口令。其他號碼找不到該視窗。
- `ID` — 窗口所属对象的序列：0..2 类型的self/serial 字符，3 类型的backpack/serial 容器。接受數字、十六進位字串或可解析的物件別名。這不是列表InfoGumps中的視窗號。未知的对象别名将转换为 0。

## 傳回值

void - 沒有價值。该调用写在单独的一行上，没有 var result = 和 if UO.CloseClientUIWindow(...)。如果沒有合適的開啟窗口，則不會發生任何事情；該命令不返回true/false。

## 行為

- 這兩個參數都是必要的。視窗類別和LocalSerial都會進行比較。用(3,self)呼叫並不代表背包：背包需要backpack。
- 繞過會影響此類開啟的、尚未銷毀的視窗/serial；遊戲執行緒上所有符合的視窗都關閉。其餘視窗保持開啟狀態。
- 介面關閉，物品不會從容器中移除，角色也不會從世界上消失。可以安全地重複一遍：如果視窗已經關閉，則沒有匹配項。
- 對於伺服器端對話框，研究[UO.CloseSimpleGump](ZH-TW-API-UO-CloseSimpleGump)和[UO.NumGumpButton](ZH-TW-API-UO-NumGumpButton)；該指令的程式碼0..3 不適用於此處。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。刪除你的紙娃娃 - 直接腳本

**參數與執行流程：**

- 僅您角色的裝備視窗會關閉；他的狀態、個人資料和背包仍然是單獨的視窗。

```csharp
UO.CloseClientUIWindow(0, "self");
```

### 2。使用完東西後關閉背包視窗-腳本功能

**參數與執行流程：**

- 如果背包沒有打開，該動作不會改變任何東西。此命令不會移動項目，也不傳回結果。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()) && Truth(UO.Exists("backpack")))
    {
        UO.CloseClientUIWindow(3, "backpack");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。刪除所選角色的狀態和個人資料 - 場景類別

**參數與執行流程：**

- 1 - 狀態，2 - 個人資料。 id 是所選用mobile 的serial。 ASC(text,0) 這裡將字串serial解析為備用0的數字。使用者過程不承諾任何有關視窗存在的資訊；兩個呼叫都有單位。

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
        var selected = Asc(UO.GetSerial("lasttarget"), 0);
        CloseMobilePanels(selected);
        return null;
    }

    void CloseMobilePanels(dynamic id)
    {
        if (Truth(id == 0) || !(Truth(UO.Exists(id))))
        {
            return;
        }

        UO.CloseClientUIWindow(1, id);
        UO.CloseClientUIWindow(2, id);
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
