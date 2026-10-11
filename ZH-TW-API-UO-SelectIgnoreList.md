[Українська](API-UO-SelectIgnoreList) · [Русский](RU-API-UO-SelectIgnoreList) · [English](EN-API-UO-SelectIgnoreList) · [Deutsch](DE-API-UO-SelectIgnoreList) · [Français](FR-API-UO-SelectIgnoreList) · [Italiano](IT-API-UO-SelectIgnoreList) · [Español](ES-API-UO-SelectIgnoreList) · [繁體中文](ZH-TW-API-UO-SelectIgnoreList) · [日本語](JA-API-UO-SelectIgnoreList) · [한국어](KO-API-UO-SelectIgnoreList)

# UO.SelectIgnoreList

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SelectIgnoreList(object? arg0);
```

切換活動的命名搜尋過濾器。在不刪除已儲存的規則的情況下更改挖掘、排序和定位之間的例外集非常有用。該命令本身不執行搜尋。

## 參數

- `list` — 任意非空名稱，例如「loot_skip」。該名稱不區分大小寫。這不是物品的名稱，不是serial容器的名稱，也不是FindList的名稱。空字串“”在這裡也是可以接受的：禁用命名規則。

## 傳回值

void - 無值。在沒有 var 結果 = 且沒有檢查 =true 的情況下在單獨的行上使用。此命令改變本機過濾器；不傳回項目數量，也不向伺服器發送任何內容。

## 行為

- 不存在的名稱會選擇空過濾器。已故的AddIgnoreList這個名字將在接下來的搜索中開始行動。正常Ignore(serial)無論選擇如何都會繼續運作。
- 命名清單包含規則graphic/type + hue，常規Ignore包含特定的serial。這些是不同的過濾器：當搜尋支援它們時，它們就會被組合起來。物件保持可見並可直接存取UseObject/MoveItem；這不是Hide或禁止行動。
- 列表名稱不區分大小寫；邊緣空間被移除。一個命名清單處於活動狀態，最初是預設的。 AddIgnoreList 不會自動選擇它。 SelectIgnoreList("") 僅停用指定的過濾器。
- 這些規則適用於新搜索，包括新增後上傳的項目。在新的搜尋之前，不會重新計算已接收到的陣列和先前的結果FindCount。除非您想排除所有內容，否則請勿選擇具有規則 -1,-1 的清單。
- 考慮過濾器 FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx 和擴展樣本 GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true，如果提供的話，會繞過和 serial， 和 type/hue。完整列表 GetContent/GetEquipment, GetWorldItems() 沒有爭論和言語 FindMobile（人類，附近，...）不要使用這些規則。
- GetIgnoreList 僅傳回明確新增的serial；指定清單的行不包含在此陣列中。 IgnoreReset 清除整個serial-過濾器，IgnoreOff(serial) 刪除一個serial-異常；命名的規則將被保留。不帶參數的ClearIgnoreList() 會清除兩個視圖。
- 该状态属于客户端配置文件脚本的一般状态；该更改会影响具有此状态的其他脚本。這些設定包含在已儲存的快照中。更改规则后，另一个脚本已经可以使用之前拍摄的快照执行搜索 - 下一次搜索将看到更新。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。切換排序模式-直接腳本

**參數與執行流程：**

- SORT 和 sort 是一個列表。搜尋選擇第一個允許的背包物件；保存名稱並不會轉移它。

```csharp
UO.AddIgnoreList("sort", 0x0EED);
UO.SelectIgnoreList("SORT");
var item = UO.FindType(-1, -1, "backpack");
if (Truth(item != ""))
{
    UO.AddObject("sort_candidate", item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。關閉規則type，保存規則集本身 - 腳本功能

**參數與執行流程：**

- 空白行僅停用指定的過濾器。要稍後恢復它，請再次傳遞設定名稱。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SelectIgnoreList("");
    var gold = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(gold != ""))
    {
        UO.AddObject("gold_candidate", gold);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。選擇名稱後準備過濾器 - 腳本類

**參數與執行流程：**

- 在加入規則之前後面是空的。添加後，即使金幣剛出現，也不會再通過下一次搜尋。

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
        UO.SelectIgnoreList("later");
        UO.AddIgnoreList("later", 0x0EED);
        var item = UO.FindType(0x0EED, -1, "ground");
        if (Truth(item == ""))
        {
            UO.Print("Gold is excluded by the selected rule");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
