[Українська](API-UO-IsWorldCellPassable) · [Русский](RU-API-UO-IsWorldCellPassable) · [English](EN-API-UO-IsWorldCellPassable) · [Deutsch](DE-API-UO-IsWorldCellPassable) · [Français](FR-API-UO-IsWorldCellPassable) · [Italiano](IT-API-UO-IsWorldCellPassable) · [Español](ES-API-UO-IsWorldCellPassable) · [繁體中文](ZH-TW-API-UO-IsWorldCellPassable) · [日本語](JA-API-UO-IsWorldCellPassable) · [한국어](KO-API-UO-IsWorldCellPassable)

# UO.IsWorldCellPassable

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.IsWorldCellPassable(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

檢查到相鄰世界單元的一個轉換並返回可通過的標誌以及高度。

## 參數

- `CurrX` — 源單元的強制世界 X 座標。載入地圖內的整數0..65535；這不是阿甘座標。
- `CurrY` — 源單元的強制世界 Y 座標。載入地圖內的整數0..65535；這不是阿甘座標。
- `CurrZ` — 強制初始高度−128..127。這是世界的高度，而不是樓層數。無效高度將被拒絕且不會被修剪。
- `DestX` — 目標單元格的強制世界 X 座標。載入地圖內的整數0..65535；這不是阿甘座標。
- `DestY` — 目標單元格的強制世界 Y 座標。載入地圖內的整數0..65535；這不是阿甘座標。
- `DestZ` - 所需的輸入備用Z，通常為 CurrZ。這不是var：變數不會改變，也不會設定所需的樓層。從結果中讀取計算出的高度[1]。這座橋總是返回它的高度；為了與 Pascal 形式相容，需要該參數。
- `WorldNum` — 強制卡號：UO.WorldNum()。僅檢查目前已知尺寸的地圖；其他地圖將無法載入。

## 傳回值

兩個int的陣列：[0] - 可通過性，1（滿足條件），0（不滿足條件）； [1] - 計算Z。只有第一個元素是合乎邏輯的。數組本身無法與true進行比較。高度0/負值可以接受；對於 [0]=0 ，高度並不能證明可達性。拒絕參數回傳 [0, CurrZ]。

## 行為

- 無移動、門開啟、十字準線或網路資料包。讀取現有的局部幾何圖形；伺服器稍後可能會拒絕該步驟。兩個請求可能會看到不同的狀態。
- 相鄰單元格被接受（X/Y 差異不再 1）。一個更遙遠的目標，離開地圖，缺乏角色/地圖和 IsDestroyed 結算前拒絕。如需完整行程，請使用 GetPathArray 或者 NewMoveXY.
- 相同的有效 X/Y 給出 [1, CurrZ]，無需碰撞檢查：無需步驟。這並不是考驗逃出牢籠的能力。角色的狀況和目前的探路者規則會影響相鄰的步驟；如果沒有載入幾何體，它可能會被拒絕。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。檢查東邊的單元格 - 直接腳本

**參數與執行流程：**

- x/y/z為起始位置，x+1/y為相鄰單元格，第六個參數z為備用Z，最後一個為目前卡。在使用 result[1] 之前檢查 result[0]。

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var result = UO.IsWorldCellPassable(x,y,z,x+1,y,z,UO.WorldNum());
if (Truth(Truth(result[0]) == true))
{
    UO.Print("Passable, Z=" + Convert.ToString(result[1]));
}
else
{
    UO.Print("Blocked");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。讀取 Z 而不更改輸入參數 - 腳本函數

**參數與執行流程：**

- 呼叫後proposedZ仍為0。 targetZ取自結果[1]，而非取自參數。如果失敗，則此範例不會推斷身高。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var proposedZ = 0;
    var result = UO.IsWorldCellPassable(x, y, z, x, y + 1, proposedZ, UO.WorldNum());
    if (Truth(result[0] == 1))
    {
        var targetZ = result[1];
        UO.Print("Input=" + Convert.ToString(proposedZ) + "; result=" + Convert.ToString(targetZ));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。全功能IsCellOpen——腳本類

**參數與執行流程：**

- Main 下面的完整助手接受來源 X/Y/Z、目標 X/Y 和映射。它添加所需的第六個參數並僅返回 int 1/0，而不是數組。因此，IsCellOpen的結果可以與true進行比較。該代碼不會移動角色。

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
        var x = UO.GetX();
        var y = UO.GetY();
        var openCell = IsCellOpen(x, y, UO.GetZ(), x + 1, y + 1, UO.WorldNum());
        if (Truth(Truth(openCell) == true))
        {
            UO.Print("Diagonal cell is locally passable");
        }

        return null;
    }

    dynamic IsCellOpen(dynamic x, dynamic y, dynamic z, dynamic toX, dynamic toY, dynamic map)
    {
        var cellResult = UO.IsWorldCellPassable(x, y, z, toX, toY, z, map);
        if (Truth(ArrayLength(cellResult) != 2))
        {
            return 0;
        }

        return cellResult[0];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
