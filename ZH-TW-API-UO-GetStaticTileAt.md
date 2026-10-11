[Українська](API-UO-GetStaticTileAt) · [Русский](RU-API-UO-GetStaticTileAt) · [English](EN-API-UO-GetStaticTileAt) · [Deutsch](DE-API-UO-GetStaticTileAt) · [Français](FR-API-UO-GetStaticTileAt) · [Italiano](IT-API-UO-GetStaticTileAt) · [Español](ES-API-UO-GetStaticTileAt) · [繁體中文](ZH-TW-API-UO-GetStaticTileAt) · [日本語](JA-API-UO-GetStaticTileAt) · [한국어](KO-API-UO-GetStaticTileAt)

# UO.GetStaticTileAt

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetStaticTileAt(object? arg0, object? arg1, object? arg2);
dynamic UO.GetStaticTileAt(object? arg0, object? arg1, object? arg2, object? arg3);
```

傳回所選儲存格上方一筆記錄的擴充記錄。

## 參數

- `x` — 目前載入地圖的 X 單元格；世界座標，而非阿甘內的位置。
- `y` — 目前載入地圖的 Y 單元格；世界座標，而非阿甘內的位置。
- `map` — 卡號。如果所選表單中不存在此參數，則使用目前對應。真正的客戶端僅從目前載入的地圖中讀取圖塊。
- `index` — 結果GetStaticTiles 中記錄的序號，從0 開始。這不是graphic，不是Z，也不是一層裝備。在3參數的形式中，索引排在第三位；以4參數的形式表示第三個地圖，第四個索引。

## 傳回值

一筆記錄的11字段數組；索引以 0 開頭：

- `[0] kind` — string：「陸地」、「靜態」或「object」。
- `[1] serial` - int：serial動態項；對於陸地/靜態是0。
- `[2] graphic` - int：type 圖形。
- `[3] x`, `[4] y` — int：單元格的世界座標。
- `[5] z` - int：世界上底面的高度。
- `[6] hue` - int：顏色，靠近地面0。
- `[7] flags` - int：tiledata 標誌的低 32 位。
- `[8] name` - string：來自tiledata的名稱。
- `[9] layer` - int：來自tiledata的設備層，靠近地面0；不是靜態索引。
- `[10] height` - int：距tiledata的高度graphic，近地面0；不是座標Z。

空數組`[]`表示沒有條目或無法存取的卡片/單元。對於GetStaticTileAt，負/太大的索引也會產生`[]`；索引溢位不會選擇其他人的條目。

## 行為

- 數據指的是目前載入的地圖。另一張卡片或無法存取的儲存格會導致空數組。直接圖塊查詢也可能報告地圖不符； GetWorldCell和GetWorldTilesArray立即傳回一個空數組，沒有這樣的訊息。
- 數組索引以 0 開頭。在讀取字段之前檢查ArrayLength。 Z表示世界海拔高度； Layer 是來自tiledata 的裝置屬性，index 則是單元條目的序號。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。分別讀取type、Z和圖層 - 直接腳本

**參數與執行流程：**

- x/y——字元位置；卡片會自動降低並被選擇。對於GetStaticTileAt索引=0表示第一個條目。
- [2]、[5]、[9]欄位意義不同；檢查11的長度後，所有內容都是唯讀的。

```csharp
var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
if (Truth(ArrayLength(tile) == 11))
{
    UO.Print("Type: " + Convert.ToString(tile[2]));
    UO.Print("World Z: " + Convert.ToString(tile[5]));
    UO.Print("Equipment layer: " + Convert.ToString(tile[9]));
}
else
{
    UO.Print("Tile is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。取得姓名和身高graphic - 腳本函數

**參數與執行流程：**

- 使用相同的座標；GetStaticTileAt 讀取索引 =0。
- tile[8] 是標題字串，tile[10] 是tiledata 的高度尺寸，而不是Z 基礎。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
    if (Truth(ArrayLength(tile) == 11))
    {
        UO.Print(tile[8]);
        UO.Print("Graphic height: " + Convert.ToString(tile[10]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。透過type和座標準備目標-場景類

**參數與執行流程：**

- WaitTargetTile 從字段2…5 接收graphic、x、y、z。
- 這只是為下一個目標做準備。此範例不會觸發工具或咒語。對於靜態數據，serial=0 不應作為項目的 ID 傳遞。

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
        var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
        if (Truth(ArrayLength(tile) == 11))
        {
            UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5]);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
