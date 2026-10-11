[Українська](API-UO-ClientPrintEx) · [Русский](RU-API-UO-ClientPrintEx) · [English](EN-API-UO-ClientPrintEx) · [Deutsch](DE-API-UO-ClientPrintEx) · [Français](FR-API-UO-ClientPrintEx) · [Italiano](IT-API-UO-ClientPrintEx) · [Español](ES-API-UO-ClientPrintEx) · [繁體中文](ZH-TW-API-UO-ClientPrintEx) · [日本語](JA-API-UO-ClientPrintEx) · [한국어](KO-API-UO-ClientPrintEx)

# UO.ClientPrintEx

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.ClientPrintEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

在載入的物件上方建立只有您可見的銘文：例如，所選目標的標記或角色上方的警告。這不是角色的講話或遊戲視窗底部的消息。

## 參數

- `SenderID` 是物件的序列，而不是 graphic/type 或座標。三參數形式的UO.CharPrint還可以理解self、lasttarget和儲存的物件名稱。對於UO.ClientPrintEx中的SenderID，請使用數字，例如UO.Hex2Int(UO.GetSerial("self")）；字串別名不會被解析為物件。
- `Color` 是UO hue，而不是RGB。取該數字的最低有效16位； 0x0044就是一個例子。 -1 變成 0xFFFF 而不是「任何顏色」的意思。這裡沒有使用顏色ConColor。
- `Font` — 字型編號UO，而非磅值或 Windows 字型名稱。數量限制在0..255範圍內；特定字體的可用性取決於遊戲檔案。在範例中，3 是普通字體編號。

## 傳回值

對返回類型為`void`的方法的呼叫被編寫為獨立語句C#；無法分配或檢查結果。完成聲明並不構成遊戲伺服器的確認。

## 行為

- 該物件必須存在於載入的世界中且不能被刪除；不會繪製空白文字或遺失的目標。該命令不會從伺服器下載物件。伺服器和其他玩家不會收到此訊息。沒有遊戲窗口，世界上就看不到銘文；它不能取代管理器的系統日誌。
- UO.CharPrint(color, msg) 選擇他的角色。 UO.CharPrint(id, color, msg) 選擇指定物件。兩種形式都使用字體3。 UO.ClientPrintEx 需要按 SenderID、Color、Font、Text 順序排列的所有四個參數。
- 字體編號是 UO，而不是磅值或 Windows 字體名稱。數量限制在0..255範圍內；特定字體的可用性取決於遊戲檔案。在範例中，3 是普通字體編號。
- GetSerial 傳回十六進位字串。 Hex2Int 將其轉換為 int，然後與數字0 進行比較；字串「0x00000000」不能被檢查為數字0。
- [UO.Print](ZH-TW-API-UO-Print) · [UO.CharPrint](ZH-TW-API-UO-CharPrint) · [UO.ClientPrintEx](ZH-TW-API-UO-ClientPrintEx) · [UO.AddToSystemJournalEx](ZH-TW-API-UO-AddToSystemJournalEx)

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。 UO.ClientPrintEx - 1 - 直接脚本

**參數與執行流程：**

- 第一種形式 CharPrint 將 Ready 置於其字元上方。 ClientPrintEx透過UO.Hex2Int(UO.GetSerial("self")接收它serial）並明確地將字體傳遞給3。銘文不包含任何遊戲模式。
- GetSerial 傳回十六進位字串。 Hex2Int 將其轉換為 int，然後與數字0 進行比較；字串「0x00000000」不能被檢查為數字0。

```csharp
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

### 2。 UO.ClientPrintEx — 2 — 腳本函數

**參數與執行流程：**

- 目標 — 最後一個目標的serial。零意味著在此範例中沒有要標記的人。選定目標 - 僅本機簽章：目標未受到攻擊且活動伺服器目標未填入。
- GetSerial 傳回十六進位字串。 Hex2Int 將其轉換為 int，然後與數字0 進行比較；字串「0x00000000」不能被檢查為數字0。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 UO.ClientPrintEx - 3 - 場景類

**參數與執行流程：**

- ShowWeightWarning 在下面完整聲明。她將重量與已知的正極限進行比較，只有在超載時才重寫她的角色；不會扔掉任何東西。轉換。 ToString 將權重轉換為文字。
- GetSerial 傳回十六進位字串。 Hex2Int 將其轉換為 int，然後與數字0 進行比較；字串「0x00000000」不能被檢查為數字0。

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
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
