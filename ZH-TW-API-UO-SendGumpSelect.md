[Українська](API-UO-SendGumpSelect) · [Русский](RU-API-UO-SendGumpSelect) · [English](EN-API-UO-SendGumpSelect) · [Deutsch](DE-API-UO-SendGumpSelect) · [Français](FR-API-UO-SendGumpSelect) · [Italiano](IT-API-UO-SendGumpSelect) · [Español](ES-API-UO-SendGumpSelect) · [繁體中文](ZH-TW-API-UO-SendGumpSelect) · [日本語](JA-API-UO-SendGumpSelect) · [한국어](KO-API-UO-SendGumpSelect)

# UO.SendGumpSelect

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.SendGumpSelect(object? arg0);
int UO.SendGumpSelect(object? arg0, object? arg1);
int UO.SendGumpSelect(object? arg0, object? arg1, object? arg2);
int UO.SendGumpSelect(object? arg0, object? arg1, object? arg2, object? arg3);
```

發送所選伺服器口令的 ButtonID。

## 參數

- `triggerId` - int 或數字字串 - 伺服器 ButtonID。 0通常表示關閉/拒絕，但具體動作由伺服器決定。樹中不需要可見的 ButtonID。
- `gumpIndex` — 強制 int — 活動伺服器口令的索引，從 0 到 GetGumpsCount()-1。這不是 GumpID/serial。負數和列表外的索引無效。開啟、關閉和重新排序視窗可以更改索引；行動前檢查GetGumpID/GetGumpSerial。僅以兩個參數形式使用（gumpIndex、triggerId）。
- `serial` — 在3/4 參數形式中，數字32 位元serial。 0 或 -1 禁用過濾器 serial；其餘數字（包括最高有效位的負數）將被精確比較。
- `gumpId` — 在 3/4 參數形式中，數字 32 位元 GumpID。 0 或 -1 停用 GumpID 過濾器。允許使用十六進位字串；此處不允許使用名稱 AddObject。
- `timeout` — 可選的第四個參數，等待匹配對的 int 毫秒 ID。預設 0 - 立即嘗試一次；負數有限 0。複查間隔 20 多發性硬化症。

## 傳回值

int — 1，如果找到即時伺服器口令並呼叫回應； 0 如果在逾時之前沒有找到視窗。不回傳選取的ID，也不等待伺服器確認結果。

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。
- 一個參數選擇此腳本之前選擇的 Gump；如果關閉/未選擇 - 目前清單的最後一個元素。兩個參數指定嚴格索引。三/四 - 一對附過濾器的ID。
- 選擇和呼叫回應發生在一個遊戲線程請求中。透過停止該過程來取消等待。不要將直接伺服器回應與頁面變更混淆：SwitchPage 按鈕需要NumGumpButton。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。回覆選定視窗-直接腳本

**參數與執行流程：**

- SelectGump 選擇類型/serial 0x12345678 或報告缺席； 100 - 按鈕ID。
- 如果不再有選定的窗口，則單一參數形式將使用最後一個可用的窗口。為了嚴格識別，請使用兩個 ID 的表格。

```csharp
UO.SelectGump(0x12345678);
var sent = UO.SendGumpSelect(100);
UO.Print(Convert.ToString(sent));
```

### 2。回覆第一個清單項目 - 腳本功能

**參數與執行流程：**

- 0是索引，100是ButtonID。它不是serial=0，也不是GumpID=100。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sent = UO.SendGumpSelect(0, 100);
    if (Truth(sent == 0))
    {
        UO.Print("No gump at index zero");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。從快照中專門回覆視窗 - 腳本類

**參數與執行流程：**

- 資訊[0] - serial，訊息[1] - GumpID，100 - 按鈕ID。更改索引不會將回應重新導向到不同的類型/所有者。
- Serial/GumpID值0/-1是無約束過濾器；相同的對不能區分重新打開的實例。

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var sent = UO.SendGumpSelect(info[0], info[1], 100);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4。期望特定類型 - 直接腳本

**參數與執行流程：**

- 0 禁用過濾器serial； 0x87654321 — 精確ID，具有最高有效位； 100 — 按鈕； 2000 — 最長等待時間（以毫秒為單位）。不用作無條件通配符。

```csharp
var sent = UO.SendGumpSelect(0, 0x87654321, 100, 2000);
UO.Print(Convert.ToString(sent));
```
