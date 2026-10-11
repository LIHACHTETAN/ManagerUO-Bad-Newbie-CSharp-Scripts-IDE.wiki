[Українська](API-UO-GetMapCell) · [Русский](RU-API-UO-GetMapCell) · [English](EN-API-UO-GetMapCell) · [Deutsch](DE-API-UO-GetMapCell) · [Français](FR-API-UO-GetMapCell) · [Italiano](IT-API-UO-GetMapCell) · [Español](ES-API-UO-GetMapCell) · [繁體中文](ZH-TW-API-UO-GetMapCell) · [日本語](JA-API-UO-GetMapCell) · [한국어](KO-API-UO-GetMapCell)

# UO.GetMapCell

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetMapCell(object? arg0, object? arg1, object? arg2);
```

在一個地圖方塊中讀取graphic、高度和土地標誌。

## 參數

- `X` — 目前地圖單元格的世界座標 X，而非 Gump 中的位置。
- `Y` — 目前地圖單元格的世界 Y 座標。
- `WorldNum` — 卡/面編號；使用UO.WorldNum()。僅讀取目前載入的卡片。

## 傳回值

三個數組 int: [0] graphic/type 土地， [1] 全球的 Z 陸地基地， [2] 青少年組 32 tiledata 標誌位。無法存取的儲存格或其他卡片會導致空數組。這不是 serial, bool 或帕斯卡記錄；不要使用 .Tile/ 欄位。Z。對於字段數調用 ArrayLength(cell).

## 行為

- 此命令讀取本機地圖，不會觸發移動或目標。超出地圖大小的儲存格不會被相鄰列中的儲存格取代。
- Z，graphic/type的高度，hue的顏色，標誌和設備層有不同的意義。 Null graphic 或 Z=0 可能是有效資料；檢查結果表。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。讀字下地——直接腳本

**參數與執行流程：**

- X/Y取自self，WorldNum為當前卡。單元格儲存一次呼叫的所有欄位。
- 索引以 0 開頭。 cell[1]是高度，不代表搜尋成功；在索引之前檢查空數組。

```csharp
var cell = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum());
if (Truth(ArrayLength(cell) == 3))
{
    UO.Print("Type: " + Convert.ToString(cell[0]));
    UO.Print("Land Z: " + Convert.ToString(cell[1]));
    UO.Print("Flags: " + Convert.ToString(cell[2]));
}
else
{
    UO.Print("Map cell unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。比較兩個相鄰單元格 - 腳本函數

**參數與執行流程：**

- 第二次呼叫讀取東邊的方塊，兩者都使用同一張卡。
- 地面高度的差異並不能證明通過性：牆壁、靜力學和其他物體是單獨檢查的。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var here = UO.GetMapCell(x, y, map);
    var east = UO.GetMapCell(x + 1, y, map);
    if (Truth(ArrayLength(here) == 3) && Truth(ArrayLength(east) == 3))
    {
        UO.Print("Land difference: " + Convert.ToString(east[1] - here[1]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。比較地球的底部與平均表面 - 腳本類

**參數與執行流程：**

- GetMapCell 讀取 Land.Z； GetSurfaceZ 讀取 Land.AverageZ。
- 兩個值都是高度。在傾斜的地面上，它們可能會有所不同；這不是房子地板的高度。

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
        var map = UO.WorldNum();
        var cell = UO.GetMapCell(x, y, map);
        if (Truth(ArrayLength(cell) == 3))
        {
            var average = UO.GetSurfaceZ(x, y, map);
            UO.Print("Base: " + Convert.ToString(cell[1]) + ", average: " + Convert.ToString(average));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
