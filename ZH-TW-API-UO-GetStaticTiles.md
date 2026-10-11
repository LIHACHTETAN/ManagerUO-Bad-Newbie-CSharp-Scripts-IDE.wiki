[Українська](API-UO-GetStaticTiles) · [Русский](RU-API-UO-GetStaticTiles) · [English](EN-API-UO-GetStaticTiles) · [Deutsch](DE-API-UO-GetStaticTiles) · [Français](FR-API-UO-GetStaticTiles) · [Italiano](IT-API-UO-GetStaticTiles) · [Español](ES-API-UO-GetStaticTiles) · [繁體中文](ZH-TW-API-UO-GetStaticTiles) · [日本語](JA-API-UO-GetStaticTiles) · [한국어](KO-API-UO-GetStaticTiles)

# UO.GetStaticTiles

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetStaticTiles(object? arg0, object? arg1, object? arg2);
```

讀取目前地圖的一個儲存格中地面以上的條目。

## 參數

- `x` — 目前載入地圖的 X 單元格；世界座標，而非阿甘內的位置。
- `y` — 目前載入地圖的 Y 單元格；世界座標，而非阿甘內的位置。
- `map` — 卡號。如果所選表單中不存在此參數，則使用目前對應。真正的客戶端僅從目前載入的地圖中讀取圖塊。

## 傳回值

數組是int-三元組`[graphic0, z0, hue0, graphic1, z1, hue1, …]`的平面序列。條目數等於數組長度/3。對於 i 表示法，graphic 在`[i*3]` 中，Z 在`[i*3+1]` 中，hue 在`[i*3+2]` 中。空數組意味著沒有條目或無法存取的卡片/單元。此處不傳回序號和層數。

## 行為

- 數據指的是目前載入的地圖。另一張卡片或無法存取的儲存格會導致空數組。直接圖塊查詢也可能報告地圖不符； GetWorldCell和GetWorldTilesArray立即傳回一個空數組，沒有這樣的訊息。
- 數組索引以 0 開頭。在讀取字段之前檢查ArrayLength。 Z表示世界海拔高度； Layer 是來自tiledata 的裝置屬性，index 則是單元條目的序號。
- 目前的橋列出了單元鏈中的靜態、多和世界項目。命令名稱不僅僅將結果限制為 statics.mul 條目。鏈序不保證 Z 排序。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。計算單元格記錄 - 直接腳本

**參數與執行流程：**

- x/y/map 選擇目前儲存格。
- 數組的長度就是字段的數量。除以 3 即可得到條目數。

```csharp
var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
var count = ArrayLength(tiles) / 3;
UO.Print("Tile records: " + Convert.ToString(count));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2。循環遍歷graphic和所有條目的高度 - 腳本函數

**參數與執行流程：**

- offset 是下一個三元組的第一個字段的索引，增加3。
- offset+2 檢查可保護整個記錄不被讀取。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
    var offset = 0;
    while (Truth(offset + 2 < ArrayLength(tiles)))
    {
        UO.Print("Type: " + Convert.ToString(tiles[offset]) + ", Z: " + Convert.ToString(tiles[offset + 1]));
        offset = offset + 3;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。閱讀第一個條目的hue - 腳本類

**參數與執行流程：**

- x+1 選擇相鄰單元格。
- tiles[2] — 第一個條目的顏色；這不是第三塊磁磚。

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
        var tiles = UO.GetStaticTiles(UO.GetX() + 1, UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(tiles) >= 3))
        {
            var hue = tiles[2];
            UO.Print("First tile hue: " + Convert.ToString(hue));
        }
        else
        {
            UO.Print("No tile records");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
