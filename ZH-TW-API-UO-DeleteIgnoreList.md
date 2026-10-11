[Українська](API-UO-DeleteIgnoreList) · [Русский](RU-API-UO-DeleteIgnoreList) · [English](EN-API-UO-DeleteIgnoreList) · [Deutsch](DE-API-UO-DeleteIgnoreList) · [Français](FR-API-UO-DeleteIgnoreList) · [Italiano](IT-API-UO-DeleteIgnoreList) · [Español](ES-API-UO-DeleteIgnoreList) · [繁體中文](ZH-TW-API-UO-DeleteIgnoreList) · [日本語](JA-API-UO-DeleteIgnoreList) · [한국어](KO-API-UO-DeleteIgnoreList)

# UO.DeleteIgnoreList

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.DeleteIgnoreList(object? arg0);
void UO.DeleteIgnoreList(object? arg0, object? arg1);
void UO.DeleteIgnoreList(object? arg0, object? arg1, object? arg2);
```

刪除整個命名過濾器或其中選定的規則。當需要允許特定的 type 或 hue 返回搜尋時使用，保留其他例外。

## 參數

- `list` — 任意非空名稱，例如「loot_skip」。該名稱不區分大小寫。這不是物品的名稱，不是serial容器的名稱，也不是FindList的名稱。
- `type` - 項目的圖形/type 或body mobile。例如，0x0EED是黃金，0x0191是女性人體。數字或數字字串（“0x0EED”，“3821”）； -1/其他負數/0xFFFF - 任何type。不允許大於65535的值。對於多個type，新增多個規則。如果沒有轉移，則刪除整個清單；如果不加顏色就通過了，所有的規則就是這個type。
- `color` - 色調：0 - 僅未著色，0x0044 - 精確顏色的範例；負數或 0xFFFF - 任意。不允許大於65535的值。在添加中預設為1。一條規則內的類型和hue透過AND條件連接；不同的規則 - 或。刪除時，設定精確的規則遮罩； -1 刪除「任何顏色」規則而不是所有單獨的顏色。

## 傳回值

void - 無值。在沒有 var 結果 = 且沒有檢查 =true 的情況下在單獨的行上使用。此命令改變本機過濾器；不傳回項目數量，也不向伺服器發送任何內容。

## 行為

- 數字3821和字串「0x0EED」代表一個type。刪除不存在的規則不會改變任何內容。即使清單本身被刪除，所選清單的名稱也會保留；它變得空了。
- 命名清單包含規則graphic/type + hue，常規Ignore包含特定的serial。這些是不同的過濾器：當搜尋支援它們時，它們就會被組合起來。物件保持可見並可直接存取UseObject/MoveItem；這不是Hide或禁止行動。
- 列表名稱不區分大小寫；邊緣空間被移除。一個命名清單處於活動狀態，最初是預設的。 AddIgnoreList 不會自動選擇它。 SelectIgnoreList("") 僅停用指定的過濾器。
- 這些規則適用於新搜索，包括新增後上傳的項目。在新的搜尋之前，不會重新計算已接收到的陣列和先前的結果FindCount。除非您想排除所有內容，否則請勿選擇具有規則 -1,-1 的清單。
- 考慮過濾器 FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx 和擴展樣本 GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true，如果提供的話，會繞過和 serial， 和 type/hue。完整列表 GetContent/GetEquipment, GetWorldItems() 沒有爭論和言語 FindMobile（人類，附近，...）不要使用這些規則。
- GetIgnoreList 僅傳回明確新增的serial；指定清單的行不包含在此陣列中。 IgnoreReset 清除整個serial-過濾器，IgnoreOff(serial) 刪除一個serial-異常；命名的規則將被保留。不帶參數的ClearIgnoreList() 會清除兩個視圖。
- 该状态属于客户端配置文件脚本的一般状态；该更改会影响具有此状态的其他脚本。這些設定包含在已儲存的快照中。更改规则后，另一个脚本已经可以使用之前拍摄的快照执行搜索 - 下一次搜索将看到更新。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。刪除整個集合 - 直接腳本

**參數與執行流程：**

- 僅刪除暫時的。其他列表和Ignore(serial)被保留。

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.SelectIgnoreList("temporary");
UO.DeleteIgnoreList("temporary");
var gold = UO.FindType(0x0EED, -1, "ground");
```

### 2。允許一個type的所有著色 - 腳本函數

**參數與執行流程：**

- 兩條長袍規則都已被刪除，但黃金規則仍然存在。一般規則-1，type-任何其他類型，如果添加，本身不會被刪除。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddIgnoreList("sort", 0x1F03, 0);
    UO.AddIgnoreList("sort", 0x1F03, 0x0044);
    UO.AddIgnoreList("sort", 0x0EED);
    UO.DeleteIgnoreList("sort", 0x1F03);
    UO.SelectIgnoreList("sort");
    return null;
}
```

### 3。僅刪除精確顏色規則 - 腳本類

**參數與執行流程：**

- 68 = 0x0044：數的形式相同。未染色的長袍仍然被排除在外。如果這個type還有hue=-1的規則，則會繼續排除顏色68。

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
        UO.AddIgnoreList("robes", 0x1F03, 0);
        UO.AddIgnoreList("robes", 0x1F03, 0x0044);
        UO.DeleteIgnoreList("robes", "0x1F03", 68);
        UO.SelectIgnoreList("robes");
        var robe = UO.FindType(0x1F03, 0x0044, "backpack");
        return null;
    }
}
```
