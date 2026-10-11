[Українська](API-UO-GetLandTilesArrayEx) · [Русский](RU-API-UO-GetLandTilesArrayEx) · [English](EN-API-UO-GetLandTilesArrayEx) · [Deutsch](DE-API-UO-GetLandTilesArrayEx) · [Français](FR-API-UO-GetLandTilesArrayEx) · [Italiano](IT-API-UO-GetLandTilesArrayEx) · [Español](ES-API-UO-GetLandTilesArrayEx) · [繁體中文](ZH-TW-API-UO-GetLandTilesArrayEx) · [日本語](JA-API-UO-GetLandTilesArrayEx) · [한국어](KO-API-UO-GetLandTilesArrayEx)

# UO.GetLandTilesArrayEx

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetLandTilesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

在長方形中搜尋graphic/type處的土地圖塊。

## 參數

- `Xmin` — 兩個角度的世界座標（含）； 0..65535。重新排列的角度被標準化。面積不超過1000000個單元格；無效邊界會在讀取地圖之前導致腳本錯誤。
- `Ymin` — 兩個角度的世界座標（含）； 0..65535。重新排列的角度被標準化。面積不超過1000000個單元格；無效邊界會在讀取地圖之前導致腳本錯誤。
- `Xmax` — 兩個角度的世界座標（含）； 0..65535。重新排列的角度被標準化。面積不超過1000000個單元格；無效邊界會在讀取地圖之前導致腳本錯誤。
- `Ymax` — 兩個角度的世界座標（含）； 0..65535。重新排列的角度被標準化。面積不超過1000000個單元格；無效邊界會在讀取地圖之前導致腳本錯誤。
- `WorldNum` — 地圖/構面 0..255；使用UO.WorldNum()。另一個映射給出了一個空數組。如果映射在區塊之間發生變化，則部分結果將被丟棄。
- `TileTypes` — 数值数组graphic/type；每个匹配的type均已打开。重複type不會重複條目。標量也被視為 1 type。空数组意味着一切type；包含一个 0 的数组仅搜索 0。

## 傳回值

條目數組 [graphic, X, Y, Z];所有字段int。 graphic - 地球的type，Z - 地球的基礎。沒有符合項：空數組。數量是ArrayLength(結果)，而不是結果本身。索引以 0 開頭。這不是 bool、serial 或 Pascal 記錄；沒有第七個輸出參數。

## 行為

- 讀取本地資料。搜尋不會變更 FindItem/FindCount，且不會執行移動、目標或網路指令。
- 順序：X 升序，X - Y 內升序。一個單元格的記錄保留了橋接的順序；它不按距離或高度排序。
- 搜尋以最多 32 個單元的區塊處理，軟預算約為 1 毫秒。兩次服務之間會檢查取消情況。複雜的單元格或冷讀可能會超出預算。最好劃分一個大的區域；世界可以在閱讀中改變。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。搜尋字元附近 - 直接腳本

**參數與執行流程：**

- x/y — 位置 self，map — 目前地圖。區域3×3包括邊界。在Ex中，兩個type以正常形式一被傳送。更改範例以適合您的資源；這是一個 graphic，而不是 ID 物件。

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0003;
types[1] = 0x0004;
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetLandTilesArrayEx(x, y, x + 2, y + 2, map, types);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2。重新排列角度和所有欄位的輸出 - 腳本功能

**參數與執行流程：**

- 區域2×2從較大角度轉移到較小角度。演算法本身對邊界進行標準化。 row - 一筆記錄； PrintTile 被完整聲明，僅格式化數字，不移動任何內容。 graphic - type，x/y - 座標，z - 高度，hue - 顏色。對於土地，傳遞條件hue=0：土地記錄中沒有顏色欄位。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] types = new dynamic[checked((int)(1) + 1)];
    types[0] = 0x0003;
    types[1] = 0x0004;
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetLandTilesArrayEx(x + 1, y + 1, x, y, map, types);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], 0);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。具有重試限制的重新輪詢 - 腳本類

**參數與執行流程：**

- 一個儲存格的搜尋次數不超過 3 次；嘗試之間WaitAsync(250)。每次呼叫都會建立一個新結果。零長度意味著現在沒有匹配項，而不是該物件從伺服器永久遺失。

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
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0003;
        types[1] = 0x0004;
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetLandTilesArrayEx(x, y, x, y, map, types);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
