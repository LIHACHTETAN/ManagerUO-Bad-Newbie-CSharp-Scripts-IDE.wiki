[Українська](API-UO-GetTileXYM) · [Русский](RU-API-UO-GetTileXYM) · [English](EN-API-UO-GetTileXYM) · [Deutsch](DE-API-UO-GetTileXYM) · [Français](FR-API-UO-GetTileXYM) · [Italiano](IT-API-UO-GetTileXYM) · [Español](ES-API-UO-GetTileXYM) · [繁體中文](ZH-TW-API-UO-GetTileXYM) · [日本語](JA-API-UO-GetTileXYM) · [한국어](KO-API-UO-GetTileXYM)

# UO.GetTileXYM

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetTileXYM(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

從目前載入的遊戲卡的單元格的物件鏈中讀取符合的graphicID。

## 參數

- `x` — 座標 X 單元格，int。
- `y` — 座標 Y 單元格，int。
- `map`－卡號；必須符合 World.MapIndex，且 World.Map 必須存在。
- `tileStart` — 下部啟用的圖形邊框。
- `tileEnd` — 圖形的上包含邊框。反向範圍不會重新排列，也不會產生匹配項。
- `uoPath` - 相容性參數轉換為string，但目前橋不使用它，且不載入其他資料夾UO。

## 傳回值

具有平面四邊形的陣列 int [graphic,x,y,z,graphic,x,y,z,...]。地圖錯誤給出一個空數組和一條訊息；沒有匹配也會導致空數組。

## 行為

- 遵循世界地圖。GetTile(x,y).TNext 並檢查 tileStart<=Graphic<=tileEnd。物件類型不會單獨過濾：它是一個單元鏈，而不僅僅是靜態資料。
- 此命令讀取客戶端載入的幾何圖形。不會載入來自另一個地圖/構面的資料。 uoPath參數不用於下載檔案；條目數等於陣列長度/4。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。目前單元格的所有圖形都是直接腳本

**參數與執行流程：**

- 每個條目佔用四個int。

```csharp
var tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,"");
UO.Print(Convert.ToString(ArrayLength(tiles)/4));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2。列印graphic和高度 - 腳本函數

**參數與執行流程：**

- 索引 i 和 i+3 對應於同一記錄的graphic 和 z。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 0, 65535, "");
    for (int i = (int)(0); i <= ArrayLength(tiles) - 1; i += (int)(4))
    {
        UO.Print(Convert.ToString(tiles[i]) + " " + Convert.ToString(tiles[i + 3]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3。反向範圍 - 腳本類

**參數與執行流程：**

- 範圍 100..99 不包含任何 graphic 並產生一個空數組。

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
        var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 100, 99, "");
        UO.Print(Convert.ToString(ArrayLength(tiles)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
