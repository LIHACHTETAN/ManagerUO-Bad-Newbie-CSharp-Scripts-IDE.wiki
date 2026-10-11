[Українська](API-UO-TradeCheck) · [Русский](RU-API-UO-TradeCheck) · [English](EN-API-UO-TradeCheck) · [Deutsch](DE-API-UO-TradeCheck) · [Français](FR-API-UO-TradeCheck) · [Italiano](IT-API-UO-TradeCheck) · [Español](ES-API-UO-TradeCheck) · [繁體中文](ZH-TW-API-UO-TradeCheck) · [日本語](JA-API-UO-TradeCheck) · [한국어](KO-API-UO-TradeCheck)

# UO.TradeCheck

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.TradeCheck(object? arg0);
dynamic UO.TradeCheck(object? arg0, object? arg1);
int UO.TradeCheck(object? arg0, object? arg1, object? arg2);
```

讀取同意標誌；三參數形式也修改自己的複選框。

## 參數

- `windowIndex` — 整數：從0到TradeCount()-1的目前視窗索引。負數或缺失索引會產生空白結果。這不是serial。
- `TradeNum` — 整數：從0到TradeCount()-1的目前視窗索引。負數或缺失索引會產生空白結果。這不是serial。
- `Num` — 僅二參數形式：1 — 自己的旗幟，2 — 夥伴的旗幟；其他意義給出0。 TradeNum 這裡從0 開始。
- `checkbox` — 僅三參數形式：0 — 您自己的旗幟，1 — 您夥伴的旗幟。別人的標誌只能讀取； 0給了另一個意義。
- `stateValue` — 僅適用於複選框=0：0/false 刪除同意，包括任何非零數字/true。如果 checkbox=1 該值將被忽略。

## 傳回值

int: 1（滿足條件）-選取的複選框被選取； 0（不滿足條件）- 已移除、窗戶缺失或側面不正確。記錄表單傳回狀態而非成功交易的指示：清除複選框回傳0。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

## 行為

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 給窗戶編號 1; TradeContainer/TradeOpponent/TradeName 和所有形式 TradeCheck - 和 0。這是該客戶端的一個明顯的兼容性：不同引擎的外部參考書使用不同的參考點。
- 讀取是使用當前世界的即時視窗在遊戲執行緒上執行的。關閉的窗戶不算數。讀取呼叫不發送資料包，也不等待回應。開啟、關閉、移至頂部視窗時，UI的順序可以改變；該號碼不是永久標識符。
- ConfirmTrade及其TradeCheck記錄僅在同意發生變化時發送資料包。別人是否同意由伺服器決定。 CancelTrade 發送取消一次。 1/true是本地狀態/處理，不保證交換完成。名稱和雙方協議並不能證明物品的成分沒有改變。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接閱讀或行動—直接腳本

**參數與執行流程：**

- UO.TradeCheck(0)和UO.TradeCheck(0,1)讀取第一個視窗的協定； UO.TradeCheck(0,2) - 別人的。沒有錄音，也沒有自動確認。

```csharp
var own = UO.TradeCheck(0);
var sameOwn = UO.TradeCheck(0, 1);
var other = UO.TradeCheck(0, 2);
UO.Print(Convert.ToString(own) + "/" + Convert.ToString(sameOwn) + "/" + Convert.ToString(other));
```

### 2。其他腳本和選項 - 腳本功能

**參數與執行流程：**

- UO.TradeCheck(0,0,false)撤回同意。 UO.TradeCheck(0,1,false) 只讀伴侶的同意： false 無法改變別人的立場。我們期待退出後的結果0。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cleared = UO.TradeCheck(0, 0, false);
    var other = UO.TradeCheck(0, 1, false);
    UO.Print(Convert.ToString(cleared) + "/" + Convert.ToString(other));
    return null;
}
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
        var accepted = BothAccepted(0);
        if (Truth(Truth(accepted) == true))
        {
            UO.Print("Both boxes are checked; server completion is not known");
        }

        return null;
    }

    dynamic BothAccepted(dynamic index)
    {
        if (Truth(index < 0) || Truth(index >= UO.TradeCount()))
        {
            return false;
        }

        var own = UO.TradeCheck(index, 1);
        var other = UO.TradeCheck(index, 2);
        return Truth(Truth(own) == true) && Truth(Truth(other) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
