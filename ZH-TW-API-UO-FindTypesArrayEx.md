[Українська](API-UO-FindTypesArrayEx) · [Русский](RU-API-UO-FindTypesArrayEx) · [English](EN-API-UO-FindTypesArrayEx) · [Deutsch](DE-API-UO-FindTypesArrayEx) · [Français](FR-API-UO-FindTypesArrayEx) · [Italiano](IT-API-UO-FindTypesArrayEx) · [Español](ES-API-UO-FindTypesArrayEx) · [繁體中文](ZH-TW-API-UO-FindTypesArrayEx) · [日本語](JA-API-UO-FindTypesArrayEx) · [한국어](KO-API-UO-FindTypesArrayEx)

# UO.FindTypesArrayEx

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.FindTypesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

在一次遍歷中，它會搜尋不同的圖形、顏色和容器，並返回找到的 ID。完整清單可透過GetFoundItems閱讀。

## 參數

- `ObjTypes` - 圖形/body，而非serial 專案。 0..65534 - 特定圖形； -1 或 0xFFFF - 任意。該客戶端中的其他負面int也刪除了過濾器。
- `Colors` — 色調，而非項目數。 0 - 未繪製的物件； -1 或0xFFFF - 任何hue。其他負片int也去掉濾色片。
- `Containers` - 接地：UO.Ground()、0、-1、0xFFFFFFFF 或字串 ground。背包：繩子backpack或其serial。接受十進制/十六進制 serial 和名稱 AddObject。 my 選擇角色的整個庫存，包括裝備和附帶的袋子。未知名稱會導致腳本錯誤。檢查結果 serial：顯式 0 選擇地面。名稱 ground/backpack 比數字名稱更清晰，數字名稱在指令系列之間有所不同。
- `InSub` - 強制true/false（1/0）。 false - 特定容器的直接內容； true – 也裝載嵌套袋。對地球來說，遞迴不會改變任何事。 my已經選擇了角色的所有裝備。

## 傳回值

int：serial本地遍歷順序中的第一個匹配； 0 如果沒有匹配項。不是graphic、計數、陣列或bool。檢查結果 != 0，而非結果 == true 或結果 == 1。堆疊被視為一個物件；移動設備 - 一個物體和一個單元。順序並不意味著緊密，並且不能保證搜尋之間的順序。

## 行為

- 陣列已傳遞；單一值也被視為只有一個元素的陣列。宣告變數值[1]建立索引0和1：填入每個索引。類型和顏色是獨立的選項，而不是按索引配對。任何位置的“任何”遮罩或類型/顏色的空數組都會刪除此過濾器。一個空的容器陣列選擇角色的庫存。容器的重複和交叉不會重複ID。
- 所有四個位置參數都是必要的。沒有可選參數。
- Earth 使用此腳本的 FindDistance 和 FindVertical，排除 self 並包含適當的 Item 和 Mobile。在特定容器內搜尋不適用這些距離/高度限制。在這兩種情況下，Ignore和被破壞的物體都被排除在外。
- 在旁路之前，FindItem、FindCount、FindFullQuantity 和GetFoundItems 被清除。然後他們與此搜尋相關；空搜尋留下零和一個空數組。 FindFullQuantity 總結了最大（1，金額）的項目，並透過 1 匯總了行動裝置。 FindQuantity 讀取目前數量FindItem。如果再次搜尋後仍然需要先前的列表，請儲存GetFoundItems。
- 橋會遍歷裝載的物品一次，然後如果選擇了陸地，則移動。類型、顏色和至少一個容器必須相符。即使一個物件滿足多個條件，也只計算一次。每個組合都不會重複完整地遍歷世界。
- 僅讀取客戶端收到的資料。容器未打開，地圖單元未加載，沒有傳輸。空的結果並不能證明伺服器上的箱子是空的。如果需要活動鏈接，請檢查Connected：搜尋本身會讀取本地狀態。
- 第一個本地匹配存儲在這裡；未知名稱不會將搜尋切換到背包。 Ground也接受0；您的FindDistance預設18，最大255。這些都是這個客戶的特點。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。地上兩張圖——直接腳本

**參數與執行流程：**

- 类型包含金色0x0EED和黑珍珠0x0F7A；一种颜色=-1 - 任何hue，一种Ground - 地球。 false 不會改變地球上的任何東西。目前的搜尋限制適用。 ID，輸出物體數量和單位總和。

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0EED;
types[1] = 0x0F7A;
dynamic[] colors = new dynamic[checked((int)(0) + 1)];
colors[0] = -1;
dynamic[] containers = new dynamic[checked((int)(0) + 1)];
containers[0] = UO.Ground();
var first = UO.FindTypesArrayEx(types, colors, containers, false);
UO.Print(Hex(first));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2。背包裡和地上的金子——腳本功能

**參數與執行流程：**

- 類型 - 僅金；顏色 - 任意 hue。貨櫃 - backpack 和陸運； true 包括嵌套袋。來自兩個區域的物件/堆疊和單元均被輸出，每個物件被計數一次。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] types = new dynamic[checked((int)(0) + 1)];
    types[0] = 0x0EED;
    dynamic[] colors = new dynamic[checked((int)(0) + 1)];
    colors[0] = -1;
    dynamic[] containers = new dynamic[checked((int)(1) + 1)];
    containers[0] = "backpack";
    containers[1] = UO.Ground();
    UO.FindTypesArrayEx(types, colors, containers, true);
    UO.Print(Convert.ToString(UO.FindCount()));
    UO.Print(Convert.ToString(UO.FindFullQuantity()));
    return null;
}
```

### 3。帶有結果清單的完整功能 - 腳本類

**參數與執行流程：**

- SearchTypesIn(container,firstType,secondType) 回傳一個 Array<int>，而內建指令回傳單一 int ID。上面的完整函數填入數組，遞歸搜尋並立即複製GetFoundItems。 Main檢查每個儲存的ID並輸出它。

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
        var items = SearchTypesIn("backpack", 0x0EED, 0x0F7A);
        foreach (var item in items)
        {
            if (Truth(UO.IsObjectExists(item)))
            {
                UO.Print(Hex(item));
            }
        }

        return null;
    }

    dynamic SearchTypesIn(dynamic container, dynamic firstType, dynamic secondType)
    {
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = container;
        UO.FindTypesArrayEx(types, colors, containers, true);
        return UO.GetFoundItems();
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
