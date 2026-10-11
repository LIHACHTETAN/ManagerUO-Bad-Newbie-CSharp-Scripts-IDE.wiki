[Українська](API-UO-Count) · [Русский](RU-API-UO-Count) · [English](EN-API-UO-Count) · [Deutsch](DE-API-UO-Count) · [Français](FR-API-UO-Count) · [Italiano](IT-API-UO-Count) · [Español](ES-API-UO-Count) · [繁體中文](ZH-TW-API-UO-Count) · [日本語](JA-API-UO-Count) · [한국어](KO-API-UO-Count)

# UO.Count

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.Count(object? arg0);
int UO.Count(object? arg0, object? arg1);
int UO.Count(object? arg0, object? arg1, object? arg2);
```

執行搜尋並彙總找到的項目的單位。

## 參數

- `type` - 項目的圖形/type（例如0x0EED），而不是serial。 -1 或0xFFFF - 任何type。
- `ObjType` - 項目的圖形/type（例如0x0EED），而不是serial。 -1 或0xFFFF - 任何type。
- `color`——項目的色調； -1 或 0xFFFF - 任何顏色。在Count(type)和CountGround(type)中，預設為1。
- `Color`——項目的色調； -1 或 0xFFFF - 任何顏色。在Count(type)和CountGround(type)中，預設為1。
- `container` - 在 Count(type,color,container): my 或數字 -1 - 其根所有者的所有項目 self （包括設備和隨附的包）； backpack/serial — 指定容器的內容物是遞歸的； UO.Ground(), 明確的 0/"0", ground 或者 1 — 地面上的物品和移動設備。在 CountEx 數字 -1 和 0xFFFFFFFF 也指地球，具體的 serial - 僅直接內容。 CountEx 接受 backpack 和名字 AddObject;未知名稱會導致腳本錯誤。檢查您收到了什麼 serial 呼叫前：顯式 null 選擇地面而不是遺失容器。
- `Container` - 在 Count(type,color,container): my 或數字 -1 - 其根所有者的所有項目 self （包括設備和隨附的包）； backpack/serial — 指定容器的內容物是遞歸的； UO.Ground(), 明確的 0/"0", ground 或者 1 — 地面上的物品和移動設備。在 CountEx 數字 -1 和 0xFFFFFFFF 也指地球，具體的 serial - 僅直接內容。 CountEx 接受 backpack 和名字 AddObject;未知名稱會導致腳本錯誤。檢查您收到了什麼 serial 呼叫前：顯式 null 選擇地面而不是遺失容器。

## 傳回值

int — 找到的物品的總和 max(1, 數量)；每個手機都會增加1。 0 沒有匹配項。這是單位數，不是堆疊數。 FindItem、FindCount、FindFullQuantity、GetFoundItems同時更新。

## 行為

- Count，帶有一個或兩個參數，搜尋self擁有的物品，包括設備和嵌套包。 CountGround 始終搜尋土地，包括相符的手機，但不包括self。
- Count(type,顏色,serial) 繞過嵌套袋，CountEx(type,顏色,serial) - 僅直接內容。限制 FindDistance/FindVertical適用於土地； Ignore 適用於找到的物件。
- 結果取決於已收到的容器中的內容。沒有自動開啟或伺服器請求完整庫存。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。計算黃金單位 - 直接腳本

**參數與執行流程：**

- type=0x0EED，顏色=-1。區域－背包；考慮遞歸差異Count/CountEx。
- 距1000 dast 單位一英尺=1000，而非1。

```csharp
var units = UO.Count(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

### 2。分別顯示物件的單位和數量 - 腳本功能

**參數與執行流程：**

- FindCount 在 Count 之後、另一次搜尋前立即讀取。
- 兩堆50產生2物品和100單位。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.Count(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

### 3。僅當數量足夠時才繼續 - 場景類

**參數與執行流程：**

- 100 是本例中的單位閾值。
- 這是快照檢查，而不是專案預訂。審核和轉移之間的數量可能會發生變化。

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
        var units = UO.Count(0x0EED, -1, "backpack");
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
