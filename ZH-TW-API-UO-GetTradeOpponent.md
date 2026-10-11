[Українська](API-UO-GetTradeOpponent) · [Русский](RU-API-UO-GetTradeOpponent) · [English](EN-API-UO-GetTradeOpponent) · [Deutsch](DE-API-UO-GetTradeOpponent) · [Français](FR-API-UO-GetTradeOpponent) · [Italiano](IT-API-UO-GetTradeOpponent) · [Español](ES-API-UO-GetTradeOpponent) · [繁體中文](ZH-TW-API-UO-GetTradeOpponent) · [日本語](JA-API-UO-GetTradeOpponent) · [한국어](KO-API-UO-GetTradeOpponent)

# UO.GetTradeOpponent

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetTradeOpponent(object? arg0);
```

傳回夥伴角色的數字 serial。

## 參數

- `TradeNum` — 整數：從 1 到 TradeCount() 的目前視窗號。 0 和負值是不允許的。這不是serial。

## 傳回值

int：來自LocalSerial窗口的serial字符； 0 如果沒有窗戶。不是容器，也不是bool；檢查！ = 0。

## 行為

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 給窗戶編號 1; TradeContainer/TradeOpponent/TradeName 和所有形式 TradeCheck - 和 0。這是該客戶端的一個明顯的兼容性：不同引擎的外部參考書使用不同的參考點。
- 讀取是使用當前世界的即時視窗在遊戲執行緒上執行的。關閉的窗戶不算數。讀取呼叫不發送資料包，也不等待回應。開啟、關閉、移至頂部視窗時，UI的順序可以改變；該號碼不是永久標識符。
- ConfirmTrade及其TradeCheck記錄僅在同意發生變化時發送資料包。別人是否同意由伺服器決定。 CancelTrade 發送取消一次。 1/true是本地狀態/處理，不保證交換完成。名稱和雙方協議並不能證明物品的成分沒有改變。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接閱讀或行動—直接腳本

**參數與執行流程：**

- 呼叫一次，結果儲存在 value/result 中。 0 是第一個索引，1 是第一個數字（請參閱此指令的語法）。 HEX 顯示數字serial； Convert.ToString — 數字或字串。

```csharp
var value = UO.GetTradeOpponent(1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2。其他腳本和選項 - 腳本功能

**參數與執行流程：**

- Total — 視窗數量的快照；索引 - 目前索引/編號。枚舉示例沒有證實任何事情。在 GetTradeContainer 中，兩個呼叫讀取第一個視窗 (1) 的容器 (1) ​​和其他人的 (2)。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var total = UO.TradeCount();
    for (int index = (int)(1); index <= total - 0; index += (int)(1))
    {
        var value = UO.GetTradeOpponent(index);
        UO.Print(Convert.ToString(index) + ": " + Hex(value));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 3。具有所有功能的完整助手 - 腳本類

**參數與執行流程：**

- 助手是完整給的，實際上是從 Main 調用的。 Range/ID 檢查降低了錯誤的風險，但多個呼叫不是原子的：視窗可以在它們之間改變。對於動作 expectedPartner — 已儲存serial 角色；這不是對交易價格或內容的評論。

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
        var value = ReadTradeValue(1);
        UO.Print(Hex(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 1) || Truth(index >= total + 1))
        {
            return 0;
        }

        return UO.GetTradeOpponent(index);
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
