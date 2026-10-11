[Українська](API-UO-GetDistance) · [Русский](RU-API-UO-GetDistance) · [English](EN-API-UO-GetDistance) · [Deutsch](DE-API-UO-GetDistance) · [Français](FR-API-UO-GetDistance) · [Italiano](IT-API-UO-GetDistance) · [Español](ES-API-UO-GetDistance) · [繁體中文](ZH-TW-API-UO-GetDistance) · [日本語](JA-API-UO-GetDistance) · [한국어](KO-API-UO-GetDistance)

# UO.GetDistance

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.GetDistance(object? arg0);
int UO.GetDistance(object? arg0, object? arg1);
int UO.GetDistance(object? arg0, object? arg1, object? arg2);
int UO.GetDistance(object? arg0, object? arg1, object? arg2, object? arg3);
```

根據最大 X/Y 差異測量單元格中的距離。這是沒有尋路的幾何估計。

## 參數

- `id` — 一個參數：serial 或載入物件的別名，也就是您想要取得的距離。
- `ObjID` — 一個參數：serial 或載入物件的別名，也就是您想要取得的距離。
- `x` — 兩個參數：世界目的地。開頭是GetX(self)、GetY(self)。
- `y` — 兩個參數：世界目的地。開頭是GetX(self)、GetY(self)。
- `id1` - 三參數形式 - serial/座標作為原點的物件的別名。
- `x1` — 四參數形式，原點座標。此形式不需要任何物件。
- `y1` — 四參數形式，原點座標。此形式不需要任何物件。
- `x2` — 在具有三/四個參數的表單中，結束座標。不要將它們與第二個物件的 serial 混淆。
- `y2` — 在具有三/四個參數的表單中，結束座標。不要將它們與第二個物件的 serial 混淆。

## 傳回值

int - max(abs(x2-x1), abs(y2-y1))：到相鄰單元格的水平、垂直和對角線距離為1。不考慮高度Z和障礙物。對於未知的serial，單一參數形式傳回0；對於沒有字元的現有物件 - 65535。對於未知的 id1，三參數形式使用 (0,0)，因此首先檢查 Exists(id1)。

## 行為

- 單物件形式使用目前 World.RangeSize 範圍中心和移動生物步驟佇列中的最後一個位置。在移動過程中，結果可能與 GetX/GetY 的計算結果不同。
- 座標表格與傳遞的數字一起使用。對於遊戲座標，使用範圍0..65535；不支援極端 int 值和差異溢出座標。
- 團隊不承諾目標一定能夠達成。要移動，您需要 MoveXY/NewMoveXY 並檢查其結果；牆壁可以使實際路徑更長。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。檢查目標範圍 - 直接腳本

**參數與執行流程：**

- 目标是serial，而不是type。 Exists 檢查可防止未知物體的零被誤認為是近距離目標。
- distance<=2 檢查 X/Y 範圍。可見性和透過性分別進行檢查。

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(target)))
{
    var distance = UO.GetDistance(target);
    if (Truth(distance <= 2))
    {
        UO.Print("Target is within two tiles");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。兩點之間的距離 - 腳本函數

**參數與執行流程：**

- x1=100，y1=200，x2=103，y2=204。差別是3和4。
- 結果是4，不是7，也不是歐幾裡得5。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var distance = UO.GetDistance(100, 200, 103, 204);
    UO.Print(Convert.ToString(distance));
    return null;
}
```

### 3。從物件和角色開始 - 腳本類

**參數與執行流程：**

- 兩個 x/y 參數使用 self 的目前位置。三個參數 id1/x2/y2 讓您明確指定起始物件。
- 在恆定位置，兩個量都等於 3。座標必須保持在地圖邊界內。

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
        var x = UO.GetX() + 3;
        var y = UO.GetY() + 1;
        var fromSelf = UO.GetDistance(x, y);
        var fromObject = UO.GetDistance("self", x, y);
        UO.Print(Convert.ToString(fromSelf) + " / " + Convert.ToString(fromObject));
        return null;
    }
}
```
