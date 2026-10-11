[Українська](API-UO-AddIgnoreList) · [Русский](RU-API-UO-AddIgnoreList) · [English](EN-API-UO-AddIgnoreList) · [Deutsch](DE-API-UO-AddIgnoreList) · [Français](FR-API-UO-AddIgnoreList) · [Italiano](IT-API-UO-AddIgnoreList) · [Español](ES-API-UO-AddIgnoreList) · [繁體中文](ZH-TW-API-UO-AddIgnoreList) · [日本語](JA-API-UO-AddIgnoreList) · [한국어](KO-API-UO-AddIgnoreList)

# UO.AddIgnoreList

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.AddIgnoreList(object? arg0, object? arg1);
void UO.AddIgnoreList(object? arg0, object? arg1, object? arg2);
```

準備一組在搜尋時應跳過的命名事物：例如，不要選擇金色或不要選擇某種顏色的事物。此規則由type和hue指定，因此它適用於所有合適的對象，包括後來出現的對象。設定完成後，透過SelectIgnoreList啟用撥號。

## 參數

- `list` — 任意非空名稱，例如「loot_skip」。該名稱不區分大小寫。這不是物品的名稱，不是serial容器的名稱，也不是FindList的名稱。
- `type` - 項目的圖形/type 或body mobile。例如，0x0EED是黃金，0x0191是女性人體。數字或數字字串（“0x0EED”，“3821”）； -1/其他負數/0xFFFF - 任何type。不允許大於65535的值。對於多個type，新增多個規則。
- `color` - 色調：0 - 僅未著色，0x0044 - 精確顏色的範例；負數或 0xFFFF - 任意。不允许大于65535的值。在添加中默认为1。一條規則內的類型和hue透過AND條件連接；不同的規則 - 或。

## 傳回值

void - 無值。在沒有 var 結果 = 且沒有檢查 =true 的情況下在單獨的行上使用。此命令改變本機過濾器；不傳回項目數量，也不向伺服器發送任何內容。

## 行為

- 新增至由 FIRST 參數指定的列表，無論目前選擇的列表為何。重複的數字相同的對不會重複。
- 命名清單包含規則graphic/type + hue，常規Ignore包含特定的serial。這些是不同的過濾器：當搜尋支援它們時，它們就會被組合起來。物件保持可見並可直接存取UseObject/MoveItem；這不是Hide或禁止行動。
- 列表名稱不區分大小寫；邊緣空間被移除。一個命名清單處於活動狀態，最初是預設的。 AddIgnoreList 不會自動選擇它。 SelectIgnoreList("") 僅停用指定的過濾器。
- 這些規則適用於新搜索，包括新增後上傳的項目。在新的搜尋之前，不會重新計算已接收到的陣列和先前的結果FindCount。除非您想排除所有內容，否則請勿選擇具有規則 -1,-1 的清單。
- 考慮過濾器 FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx 和擴展樣本 GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true，如果提供的話，會繞過和 serial， 和 type/hue。完整列表 GetContent/GetEquipment, GetWorldItems() 沒有爭論和言語 FindMobile（人類，附近，...）不要使用這些規則。
- GetIgnoreList 僅傳回明確新增的serial；指定清單的行不包含在此陣列中。 IgnoreReset 清除整個serial-過濾器，IgnoreOff(serial) 刪除一個serial-異常；命名的規則將被保留。不帶參數的ClearIgnoreList() 會清除兩個視圖。
- 该状态属于客户端配置文件脚本的一般状态；该更改会影响具有此状态的其他脚本。這些設定包含在已儲存的快照中。更改规则后，另一个脚本已经可以使用之前拍摄的快照执行搜索 - 下一次搜索将看到更新。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。在地面搜索時跳過所有金堆 - 直接腳本

**參數與執行流程：**

- loot_skip — 設定名稱。缺少的顏色意味著任何hue。 FindType 傳回十六進位字串ID 或空字串；這裡結果儲存在next_loot下，且專案沒有移動。尋找土地也可以找到mobile。

```csharp
UO.AddIgnoreList("loot_skip", 0x0EED);
UO.SelectIgnoreList("loot_skip");
var item = UO.FindType(-1, -1, "ground");
if (Truth(item == ""))
{
    UO.Print("No unignored ground object found");
    return null;
}
UO.AddObject("next_loot", item);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。僅排除一種顏色的長袍 - 腳本功能

**參數與執行流程：**

- 0x1F03 - graphic 長袍； 0x0044 是受保護顏色的例子。另一個hue搜尋的Robu允許。這是透過過濾搜尋來防止選擇，而不是透過已知的 ID 直接進行MoveItem。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddIgnoreList("keep_colored", 0x1F03, 0x0044);
    UO.SelectIgnoreList("keep_colored");
    var robe = UO.FindType(0x1F03, -1, "backpack");
    if (Truth(robe != ""))
    {
        UO.AddObject("candidate_robe", robe);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。建立兩個獨立的集合並包含一個 - 腳本類

**參數與執行流程：**

- 規則儲存在兩個清單中。要同時排除黃金和長袍，請將兩個 type 添加到同一列表中。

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
        UO.AddIgnoreList("skip_gold", 0x0EED);
        UO.AddIgnoreList("skip_robes", 0x1F03);
        UO.SelectIgnoreList("skip_gold");
        UO.SelectIgnoreList("skip_robes");
        return null;
    }
}
```
