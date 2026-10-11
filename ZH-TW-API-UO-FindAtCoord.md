[Українська](API-UO-FindAtCoord) · [Русский](RU-API-UO-FindAtCoord) · [English](EN-API-UO-FindAtCoord) · [Deutsch](DE-API-UO-FindAtCoord) · [Français](FR-API-UO-FindAtCoord) · [Italiano](IT-API-UO-FindAtCoord) · [Español](ES-API-UO-FindAtCoord) · [繁體中文](ZH-TW-API-UO-FindAtCoord) · [日本語](JA-API-UO-FindAtCoord) · [한국어](KO-API-UO-FindAtCoord)

# UO.FindAtCoord

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.FindAtCoord(object? arg0, object? arg1);
```

在目前地圖的一個精確的 X/Y 圖塊上搜尋載入的世界物件。

## 參數

- `X` — 水平世界座標，int 0..65535。強制的;這些不是容器視窗像素。
- `Y`是垂直世界坐标，int0..65535。必需的。 Z、地图、type 或半径没有其他选项。

## 傳回值

int - serial 該客戶端結果清單中的第一個符合項。 0：無匹配項、字元缺失/刪除或座標位於0..65535 之外。這是物件的 ID，而不是 type、數量或 bool。所有32位均被保存；檢查 != 0，而非 == true 且不 > 0。同樣的ID被寫入FindItem()。

## 行為

- 檢查地面和行動裝置上未刪除的物品，包括該儲存格上的角色本人。容器和磨損物品的內容被排除在外：它們的X/Y不能被視為世界座標。系列不包括在列表Ignore 中。
- 給定 X/Y 處的所有 Z 高度都是適當的。 FindDistance 和 FindVertical 不將此搜尋限製到確切的儲存格。只有當前世界的載入物件是可見的；景觀、靜態和其他地圖不會載入。資料包未發送，目標未打開，物品未移動。
- 每次呼叫都會先清除先前的搜尋。 FindCount() 對物件進行計數，FindFullQuantity() 將堆疊中的單位求和（Mobile 加 1），GetFoundItems() 傳回在 serial 中找到的內容。首先搜尋 Item，然後搜尋 Mobile；在集合中，套用目前的枚舉順序。儲存清單以供下次搜尋以取代結果。
- 上面的選擇順序和過濾器描述了該客戶端的實作。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。取得一個ID - 直接腳本

**參數與執行流程：**

- 1445 和 1690 是世界上的 X/Y 的例子：用您的手機替換它們。 id保存一個serial；HEX 以十六進位輸出。 != 0 檢查結果是否存在，而非數量。

```csharp
var id = UO.FindAtCoord(1445, 1690);
if (Truth(id != 0))
{
    UO.Print(Hex(id));
}
else
{
    UO.Print("No loaded object");
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。查看字元方塊上的所有物件 - 腳本功能

**參數與執行流程：**

- x/y 是從字元中讀取的； ids 儲存目前搜尋的清單。每個id代表一個對象，包括整個堆疊。 GetType(id) 讀取graphic/body。未選擇或使用項目。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX("self");
    var y = UO.GetY("self");
    UO.FindAtCoord(x, y);
    var ids = UO.GetFoundItems();
    foreach (var id in ids)
    {
        UO.Print(Hex(id) + " type=" + Hex(UO.GetType(id)));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 3。全功能CountGraphicAt——腳本類

**參數與執行流程：**

- CountGraphicAt(x, y, graphic) 搜尋一個單元格一次，迭代保存的 ID 併計算具有所需圖形的物件。 graphic=0x0EED – 黄金。傳回物件/堆疊的數量，不是個數和，也不是true/false；一疊就是一。該函數在Main之後完全定義。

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
        var count = CountGraphicAt(1445, 1690, 0x0EED);
        UO.Print("Objects/stacks: " + Convert.ToString(count));
        return null;
    }

    dynamic CountGraphicAt(dynamic x, dynamic y, dynamic graphic)
    {
        UO.FindAtCoord(x, y);
        var ids = UO.GetFoundItems();
        var count = 0;
        foreach (var id in ids)
        {
            if (Truth(UO.GetType(id) == graphic))
            {
                count += 1;
            }
        }

        return count;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
