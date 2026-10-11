[Українська](API-UO-ConfirmTrade) · [Русский](RU-API-UO-ConfirmTrade) · [English](EN-API-UO-ConfirmTrade) · [Deutsch](DE-API-UO-ConfirmTrade) · [Français](FR-API-UO-ConfirmTrade) · [Italiano](IT-API-UO-ConfirmTrade) · [Español](ES-API-UO-ConfirmTrade) · [繁體中文](ZH-TW-API-UO-ConfirmTrade) · [日本語](JA-API-UO-ConfirmTrade) · [한국어](KO-API-UO-ConfirmTrade)

# UO.ConfirmTrade

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.ConfirmTrade(object? arg0);
```

在選定的交易所上設定自訂同意標誌。

## 參數

- `TradeNum` — 整數：從 1 到 TradeCount() 的目前視窗號。 0 和負值是不允許的。這不是serial。

## 傳回值

int: 1（條件滿足）－找到視窗並開啟自己的協定（或已開啟）； 0（不滿足條件）- 無視窗。不確認伺服器傳輸項目。再次致電並不會取消同意。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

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
var result = UO.ConfirmTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。其他腳本和選項 - 腳本功能

**參數與執行流程：**

- ConfirmTrade及其TradeCheck記錄僅在同意發生變化時發送資料包。別人是否同意由伺服器決定。 CancelTrade 發送取消一次。 1/true是本地狀態/處理，不保證交換完成。名稱和雙方協議並不能證明物品的成分沒有改變。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tradeNumber = 2;
    if (Truth(UO.TradeCount() >= tradeNumber))
    {
        var result = UO.ConfirmTrade(tradeNumber);
        UO.Print(Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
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
        var expectedPartner = UO.GetTradeOpponent(1);
        var result = ApplyToPartner(1, expectedPartner);
        UO.Print(Convert.ToString(result));
        return null;
    }

    dynamic ApplyToPartner(dynamic tradeNumber, dynamic expectedPartner)
    {
        if (Truth(expectedPartner == 0))
        {
            return false;
        }

        if (Truth(UO.GetTradeOpponent(tradeNumber) != expectedPartner))
        {
            return false;
        }

        return UO.ConfirmTrade(tradeNumber);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
