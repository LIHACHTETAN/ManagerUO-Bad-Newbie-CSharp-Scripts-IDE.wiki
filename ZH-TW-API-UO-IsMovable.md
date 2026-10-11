[Українська](API-UO-IsMovable) · [Русский](RU-API-UO-IsMovable) · [English](EN-API-UO-IsMovable) · [Deutsch](DE-API-UO-IsMovable) · [Français](FR-API-UO-IsMovable) · [Italiano](IT-API-UO-IsMovable) · [Español](ES-API-UO-IsMovable) · [繁體中文](ZH-TW-API-UO-IsMovable) · [日本語](JA-API-UO-IsMovable) · [한국어](KO-API-UO-IsMovable)

# UO.IsMovable

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.IsMovable(object? arg0);
```

使用經典 UO 選擇規則檢查已知項目的可移植性的本地跡象。

## 參數

- `ObjID` — 特定对象的强制 serial/ID：int，十六进制字符串或别名 self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse或名稱AddObject。這不是graphic/type。未指定的名稱解析為0；該指令不會開啟任何新目標。

## 傳回值

int 1 - 物品沒有被移除，不是多件，也沒有被當地重量/地面物品的可移動規則阻擋。 int 0 - mobile，地面上有多個未知/移除的物體或被阻擋的物體。 1 不保證成功Drag/MoveItem：範圍、存取、遊標狀態和最終伺服器決策將單獨檢查。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

## 行為

- 讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。
- 結果指的是閱讀的那一刻。在UO.Wait或其他操作之後，物件及其標誌可能會發生變化。
- 在地面上，當某個項目的tiledata條目的權重大於90並且缺少可移動伺服器標誌時，該項目被視為已鎖定。权重 90 及更小不需要此标志。
- 在容器內，阻擋地面物品的規則不適用。這裡tiledata的權重是一個服務屬性，不是GetQuantity，也不是角色目前的權重。
- 其他客戶文件可能有不同的重量描述。這描述了該客戶端的實際規則GameActions.PickUp。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。檢查最後一項，無需移動 - 直接腳本

**參數與執行流程：**

- item — 最後使用的項目的serial。可動產的數量並不是其數量。
- 此範例不會取得任何內容，也不會將任何內容傳送到伺服器。

```csharp
var item = UO.GetSerial("lastobject");
var movable = UO.IsMovable(item);
UO.Print("Locally movable 1/0: " + Convert.ToString(movable));
```

### 2。分別估計符號和距離 - 腳本函數

**參數與執行流程：**

- 對於地面上的物體，GetDistance 顯示客戶的已知範圍。
- 即使可移動=1，該專案也可能離得太遠。肯定的結果並不表示伺服器允許傳輸。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)))
    {
        var movable = UO.IsMovable(item);
        var distance = UO.GetDistance(item);
        UO.Print("Movable: " + Convert.ToString(movable));
        UO.Print("Distance: " + Convert.ToString(distance));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。檢查整個找到的堆疊 - 腳本類

**參數與執行流程：**

- FindType選擇背包中任一顏色的serial金色。
- IsMovable 檢查整個專案。 GetQuantity分別讀取單元數；結果 IsMovable 不會取代該計數器。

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.IsMovable(item)))
            {
                var units = UO.GetQuantity(item);
                UO.Print("Selected stack units: " + Convert.ToString(units));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
