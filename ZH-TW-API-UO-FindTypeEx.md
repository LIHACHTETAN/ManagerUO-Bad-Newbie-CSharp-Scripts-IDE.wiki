[Українська](API-UO-FindTypeEx) · [Русский](RU-API-UO-FindTypeEx) · [English](EN-API-UO-FindTypeEx) · [Deutsch](DE-API-UO-FindTypeEx) · [Français](FR-API-UO-FindTypeEx) · [Italiano](IT-API-UO-FindTypeEx) · [Español](ES-API-UO-FindTypeEx) · [繁體中文](ZH-TW-API-UO-FindTypeEx) · [日本語](JA-API-UO-FindTypeEx) · [한국어](KO-API-UO-FindTypeEx)

# UO.FindTypeEx

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.FindTypeEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

在容器或地面上搜尋一種圖形和顏色並返回找到的一個 ID。

## 參數

- `ObjType` - 圖形/body，而非serial 專案。 0..65534 - 特定圖形； -1 或 0xFFFF - 任意。該客戶端中的其他負面int也刪除了過濾器。
- `Color` — 色調，而非項目數。 0 - 未繪製的物件； -1 或0xFFFF - 任何hue。其他負片int也去掉濾色片。
- `Container` - 接地：UO.Ground()、0、-1、0xFFFFFFFF 或字串 ground。背包：繩子backpack或其serial。接受十進制/十六進制 serial 和名稱 AddObject。 my 選擇角色的整個庫存，包括裝備和附帶的袋子。未知名稱會導致腳本錯誤。檢查結果 serial：顯式 0 選擇地面。名稱 ground/backpack 比數字名稱更清晰，數字名稱在指令系列之間有所不同。
- `InSub` - 強制true/false（1/0）。 false - 特定容器的直接內容； true – 也裝載嵌套袋。對地球來說，遞迴不會改變任何事。 my已經選擇了角色的所有裝備。

## 傳回值

int：serial本地遍歷順序中的第一個匹配； 0 如果沒有匹配項。不是graphic、計數、陣列或bool。檢查結果 != 0，而非結果 == true 或結果 == 1。堆疊被視為一個物件；移動設備 - 一個物體和一個單元。順序並不意味著緊密，並且不能保證搜尋之間的順序。

## 行為

- 所有四個位置參數都是必要的。沒有可選參數。
- Earth 使用此腳本的 FindDistance 和 FindVertical，排除 self 並包含適當的 Item 和 Mobile。在特定容器內搜尋不適用這些距離/高度限制。在這兩種情況下，Ignore和被破壞的物體都被排除在外。
- 在旁路之前，FindItem、FindCount、FindFullQuantity 和GetFoundItems 被清除。然後他們與此搜尋相關；空搜尋留下零和一個空數組。 FindFullQuantity 總結了最大（1，金額）的項目，並透過 1 匯總了行動裝置。 FindQuantity 讀取目前數量FindItem。如果再次搜尋後仍然需要先前的列表，請儲存GetFoundItems。
- 橋會遍歷裝載的物品一次，然後如果選擇了陸地，則移動。類型、顏色和至少一個容器必須相符。即使一個物件滿足多個條件，也只計算一次。每個組合都不會重複完整地遍歷世界。
- 僅讀取客戶端收到的資料。容器未打開，地圖單元未加載，沒有傳輸。空的結果並不能證明伺服器上的箱子是空的。如果需要活動鏈接，請檢查Connected：搜尋本身會讀取本地狀態。
- 第一個本地匹配存儲在這裡；未知名稱不會將搜尋切換到背包。 Ground也接受0；您的FindDistance預設18，最大255。這些都是這個客戶的特點。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接背包內容-直接腳本

**參數與執行流程：**

- 0x0EED - 金幣，-1 - 任何hue； backpack/false 不包括嵌套袋。這三行以十六進位形式輸出第一個ID，不含0x、物件的數量、個數的總和。兩堆20和50：物件2，單元70。

```csharp
var item = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print(Hex(item));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2。全時地面搜尋功能 - 腳本功能

**參數與執行流程：**

- 半徑=5和高度=10在FindGoldNearSelf內運行。最終即使在返回或錯誤時也恢復這兩個限制。函數回傳serial金幣或0；輸出前主要檢查 != 0。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = FindGoldNearSelf(5, 10);
    if (Truth(item != 0))
    {
        UO.Print(Hex(item));
    }
    else
    {
        UO.Print("Empty");
    }

    return null;
}

dynamic FindGoldNearSelf(dynamic radius, dynamic height)
{
    var oldDistance = UO.FindDistance();
    var oldVertical = UO.FindVertical();
    try
    {
        UO.FindDistance(radius);
        UO.FindVertical(height);
        return UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldVertical);
    }
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。容器名稱和嵌套包 - 腳本類

**參數與執行流程：**

- GetSerial允许backpack；检查零可以防止随机接地选择。 AddObject 將 ID 儲存為 search_bag。 true 包括嵌套袋。 GetFoundItems 儲存一個單獨的陣列； IsObjectExists 每ID 都會重新檢查一次。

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
        var bag = UO.GetSerial("backpack");
        if (Truth(bag != "0x00000000"))
        {
            UO.AddObject("search_bag", bag);
            UO.FindTypeEx(0x0EED, -1, "search_bag", true);
            var items = UO.GetFoundItems();
            foreach (var item in items)
            {
                if (Truth(UO.IsObjectExists(item)))
                {
                    UO.Print(Hex(item));
                }
            }
        }

        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
