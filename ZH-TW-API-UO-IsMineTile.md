[Українська](API-UO-IsMineTile) · [Русский](RU-API-UO-IsMineTile) · [English](EN-API-UO-IsMineTile) · [Deutsch](DE-API-UO-IsMineTile) · [Français](FR-API-UO-IsMineTile) · [Italiano](IT-API-UO-IsMineTile) · [Español](ES-API-UO-IsMineTile) · [繁體中文](ZH-TW-API-UO-IsMineTile) · [日本語](JA-API-UO-IsMineTile) · [한국어](KO-API-UO-IsMineTile)

# UO.IsMineTile

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.IsMineTile(object? arg0, object? arg1);
```

根據本地地圖資料檢查單元格的特徵。

## 參數

- `x` — 目前卡片的 int X 個單元格；世界座標，而非螢幕像素。
- `y` — 目前卡片的 int Y 個單元格；世界座標，而非螢幕像素。

## 傳回值

數字標誌 int: 1 — 找到符合條件的物件； 0 - 不存在此類物件或單元/卡片無法存取。

## 行為

- AnyTileAt 繞過加載單元的 TNext 鏈。條件IsMineTile：靜態/多，有StaticFilters.IsRock或包含洞穴、山或岩石的名稱，不區分大小寫。
- 此檢查描述了本地圖塊資料/過濾器。它不承諾開採資源的可用性、跨國能力、採礦範圍或伺服器許可。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 根據本地地圖資料檢查單元格的特徵。

```csharp
UO.Print(UO.IsMineTile(UO.GetX(), UO.GetY()));
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- AnyTileAt 繞過加載單元的 TNext 鏈。條件IsMineTile：靜態/多，有StaticFilters.IsRock或包含洞穴、山或岩石的名稱，不區分大小寫。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsMineTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 此檢查描述了本地圖塊資料/過濾器。它不承諾開採資源的可用性、跨國能力、採礦範圍或伺服器許可。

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
        var before = UO.IsMineTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsMineTile(x, y));
        return null;
    }
}
```
