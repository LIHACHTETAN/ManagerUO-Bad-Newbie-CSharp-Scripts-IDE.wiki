[Українська](API-UO-GetLayerCount) · [Русский](RU-API-UO-GetLayerCount) · [English](EN-API-UO-GetLayerCount) · [Deutsch](DE-API-UO-GetLayerCount) · [Français](FR-API-UO-GetLayerCount) · [Italiano](IT-API-UO-GetLayerCount) · [Español](ES-API-UO-GetLayerCount) · [繁體中文](ZH-TW-API-UO-GetLayerCount) · [日本語](JA-API-UO-GetLayerCount) · [한국어](KO-API-UO-GetLayerCount)

# UO.GetLayerCount

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetLayerCount(object? arg0, object? arg1, object? arg2);
```

計算一個單元格中的非地球幾何記錄。

## 參數

- `X` — 目前地圖單元格的世界座標 X，而非 Gump 中的位置。
- `Y` — 目前地圖單元格的世界 Y 座標。
- `WorldNum` — 卡/面編號；使用UO.WorldNum()。僅讀取目前載入的卡片。

## 傳回值

int — GetStaticTiles 收到的三元組graphic/Z/hue 的數量。當前客戶端中考慮了Static、Multi、Item：多個相同高度的記錄分別進行統計。空方塊/另一張卡給0。這不是設備層數、樓層數、唯一高度數或bool。

## 行為

- 此命令讀取本機地圖，不會觸發移動或目標。超出地圖大小的儲存格不會被相鄰列中的儲存格取代。
- Z，graphic/type的高度，hue的顏色，標誌和設備層有不同的意義。 Null graphic 或 Z=0 可能是有效資料；檢查結果表。
- 此構圖對應於ReadStaticsXY，而不是GetLayer或ObjAtLayer。該客戶端包括動態項目和多部分。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。計算一個字元下的記錄數 - 直接腳本

**參數與執行流程：**

- count－儲存格記錄的數量；1 表示一次進入，而不是邏輯上的成功。

```csharp
var count = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print("Tile records: " + Convert.ToString(count));
```

### 2。檢查相鄰單元格 - 腳本函數

**參數與執行流程：**

- 沒有記錄並不能證明土地的通過。錄音的存在也不能證明它是一面牆。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var count = UO.GetLayerCount(x, y, UO.WorldNum());
    if (Truth(count > 0))
    {
        UO.Print("Non-land geometry exists: " + Convert.ToString(count));
    }
    else
    {
        UO.Print("No loaded non-land records");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。比較兩個地圖圖層的內容 - 腳本類

**參數與執行流程：**

- 檢查同一世界中的目前單元格和相鄰單元格。層數不是它們的高度或graphic。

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
        int x = UO.GetX();
        int y = UO.GetY();
        int world = UO.WorldNum();
        int land = UO.GetLayerCount(x, y, world);
        int nearby = UO.GetLayerCount(x + 1, y, world);
        UO.Print($"Layers here: {land}; adjacent tile: {nearby}");
        return null;
    }
}
```
