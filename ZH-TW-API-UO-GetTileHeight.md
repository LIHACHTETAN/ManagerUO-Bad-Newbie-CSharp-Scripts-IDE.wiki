[Українська](API-UO-GetTileHeight) · [Русский](RU-API-UO-GetTileHeight) · [English](EN-API-UO-GetTileHeight) · [Deutsch](DE-API-UO-GetTileHeight) · [Français](FR-API-UO-GetTileHeight) · [Italiano](IT-API-UO-GetTileHeight) · [Español](ES-API-UO-GetTileHeight) · [繁體中文](ZH-TW-API-UO-GetTileHeight) · [日本語](JA-API-UO-GetTileHeight) · [한국어](KO-API-UO-GetTileHeight)

# UO.GetTileHeight

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.GetTileHeight(object? arg0, object? arg1);
```

從tiledata條目中讀取高度graphic。

## 參數

- `group` - 0 - 土地表； 1 — 靜態graphic表。此實作將任何非空組視為第二個表；使用0或1。
- `tileId` —tiledata 中的圖形/type 條目，通常是整數0…65535。這不是物件的 serial 或單元格內的靜態索引。

## 傳回值

int 是來自tiledata 的圖形高度，以Z 為單位。这是图形的高度尺寸，而不是其基础Z的世界坐标。对于地面、缺失条目或零高度，返回0。身高本身並不能證明越野能力。

## 行為

- 此指令讀取參考條目graphic；不需要世界座標。即使 tileId 相同，group=0 和 group=1 選擇不同的表。
- 該屬性是從 graphic 資料中讀取的，而不是從特定項目的當前狀態中讀取的。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。讀取已知靜態graphic的屬性 - 直接腳本

**參數與執行流程：**

- group=1 選擇靜態tiledata; tileId=0x0CCA - graphic 樹。
- value 包含 Returns 部分中所述的結果；其意義與serial不一致。

```csharp
var value = UO.GetTileHeight(1, 0x0CCA);
UO.Print("Tiledata height: " + Convert.ToString(value));
```

### 2。讀取找到的項目的屬性graphic - 腳本函數

**參數與執行流程：**

- FindType 回傳serial。 GetType 將其轉換為數字graphic。
- group=1 用於專案；在 tileId graphic 中傳輸，而非項目。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileHeight(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。讀取角色下地面的屬性-場景類

**參數與執行流程：**

- 前兩個參數GetLandscapeTile是當前世界X/Y；第三個是當前地圖。
- land[0] 包含 graphic 土地。 group=0 選擇土地圖塊資料。對於GetTileLayer/GetTileHeight，地面給出0。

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileHeight(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
