[Українська](UO-Topic-search) · [Русский](RU-UO-Topic-search) · [English](EN-UO-Topic-search) · [Deutsch](DE-UO-Topic-search) · [Français](FR-UO-Topic-search) · [Italiano](IT-UO-Topic-search) · [Español](ES-UO-Topic-search) · [繁體中文](ZH-TW-UO-Topic-search) · [日本語](JA-UO-Topic-search) · [한국어](KO-UO-Topic-search)

# 搜尋

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

選擇搜尋區域和篩選器，處理結果、找到的項目清單和例外。檢查命令卡上的「未找到」值：serial、數量和清單 - 結果不同。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| 搜尋項目 | [UO.FindType](ZH-TW-UO-Topic-search#uo-findtype) · [UO.FindTypeEx](ZH-TW-UO-Topic-search#uo-findtypeex) · [UO.FindTypesArrayEx](ZH-TW-UO-Topic-search#uo-findtypesarrayex) · [UO.FindAnyType](ZH-TW-UO-Topic-search#uo-findanytype) |
|搜尋手機 | [UO.FindMobile](ZH-TW-UO-Topic-search#uo-findmobile) · [UO.FindType](ZH-TW-UO-Topic-search#uo-findtype) ​​|
|搜尋玩家 | [UO.FindMobile](ZH-TW-UO-Topic-search#uo-findmobile) · [UO.FindType](ZH-TW-UO-Topic-search#uo-findtype) ​​|
|搜尋NPC | [UO.FindMobile](ZH-TW-UO-Topic-search#uo-findmobile) · [UO.FindType](ZH-TW-UO-Topic-search#uo-findtype) ​​|
|搜尋怪物 | [UO.FindMobile](ZH-TW-UO-Topic-search#uo-findmobile) · [UO.FindType](ZH-TW-UO-Topic-search#uo-findtype) ​​|
|依序列搜尋 | [UO.Exists](ZH-TW-UO-Topic-items#uo-exists) · [UO.GetSerial](ZH-TW-UO-Topic-items#uo-getserial) ​​|
| 按類型搜尋 | [UO.FindType](ZH-TW-UO-Topic-search#uo-findtype) · [UO.FindTypeEx](ZH-TW-UO-Topic-search#uo-findtypeex) · [UO.FindTypesArrayEx](ZH-TW-UO-Topic-search#uo-findtypesarrayex) |
| 依 Notoriety 搜尋 | [UO.FindByNotoriety](ZH-TW-UO-Topic-search#uo-findbynotoriety) · [UO.FindNotoriety](ZH-TW-UO-Topic-search#uo-findnotoriety) ​​|
|依距離搜尋 | [UO.FindDistance](ZH-TW-UO-Topic-search#uo-finddistance) · [UO.FindType](ZH-TW-UO-Topic-search#uo-findtype) ​​|
|依座標搜尋 | [UO.FindAtCoord](ZH-TW-UO-Topic-search#uo-findatcoord) |
| 依 Z 搜尋 | [UO.FindVertical](ZH-TW-UO-Topic-search#uo-findvertical) · [UO.FindType](ZH-TW-UO-Topic-search#uo-findtype) ​​|
|搜尋Ground | [UO.FindType](ZH-TW-UO-Topic-search#uo-findtype) · [UO.CountGround](ZH-TW-UO-Topic-search#uo-countground) ​​|
|搜尋貨櫃 | [UO.FindTypeEx](ZH-TW-UO-Topic-search#uo-findtypeex) · [UO.OpenContainer](ZH-TW-UO-Topic-containers#uo-opencontainer) ​​|
| FindList | [UO.AddFindList](ZH-TW-UO-Topic-search#uo-addfindlist) · [UO.FindList](ZH-TW-UO-Topic-search#uo-findlist) · [UO.GetFindedList](ZH-TW-UO-Topic-search#uo-getfindedlist) · [UO.GetFoundItems](ZH-TW-UO-Topic-search#uo-getfounditems) · [UO.FindItem](ZH-TW-UO-Topic-search#uo-finditem) · [UO.FindCount](ZH-TW-UO-Topic-search#uo-findcount) · [UO.FindQuantity](ZH-TW-UO-Topic-search#uo-findquantity) · [UO.FindFullQuantity](ZH-TW-UO-Topic-search#uo-findfullquantity) |
| Ignore Lists | [UO.Ignore](ZH-TW-UO-Topic-search-Part-2#uo-ignore) · [UO.IgnoreOff](ZH-TW-UO-Topic-search-Part-2#uo-ignoreoff) · [UO.IgnoreReset](ZH-TW-UO-Topic-search-Part-2#uo-ignorereset) · [UO.AddIgnoreList](ZH-TW-UO-Topic-search#uo-addignorelist) · [UO.SelectIgnoreList](ZH-TW-UO-Topic-search-Part-2#uo-selectignorelist) |
| Bad Objects | [UO.SetBadObject](ZH-TW-UO-Topic-search-Part-2#uo-setbadobject) · [UO.ClearBadObjectList](ZH-TW-UO-Topic-search#uo-clearbadobjectlist) |
| Bad Locations | [UO.SetBadLocation](ZH-TW-UO-Topic-search-Part-2#uo-setbadlocation) · [UO.ClearBadLocationList](ZH-TW-UO-Topic-search#uo-clearbadlocationlist) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 搜尋項目

[UO.FindType](ZH-TW-UO-Topic-search#uo-findtype) · [UO.FindTypeEx](ZH-TW-UO-Topic-search#uo-findtypeex) · [UO.FindTypesArrayEx](ZH-TW-UO-Topic-search#uo-findtypesarrayex) · [UO.FindAnyType](ZH-TW-UO-Topic-search#uo-findanytype) · [UO.FindAtCoord](ZH-TW-UO-Topic-search#uo-findatcoord) · [UO.FindItem](ZH-TW-UO-Topic-search#uo-finditem) · [UO.FindCount](ZH-TW-UO-Topic-search#uo-findcount) · [UO.FindQuantity](ZH-TW-UO-Topic-search#uo-findquantity) · [UO.FindFullQuantity](ZH-TW-UO-Topic-search#uo-findfullquantity) · [UO.Count](ZH-TW-UO-Topic-search#uo-count) · [UO.CountEx](ZH-TW-UO-Topic-search#uo-countex) · [UO.CountGround](ZH-TW-UO-Topic-search#uo-countground) · [UO.GetWorldItems](ZH-TW-UO-Topic-search#uo-getworlditems) · [UO.GetFoundItems](ZH-TW-UO-Topic-search#uo-getfounditems) · [UO.GetFindedList](ZH-TW-UO-Topic-search#uo-getfindedlist)

### 搜尋手機

[UO.FindMobile](ZH-TW-UO-Topic-search#uo-findmobile) · [UO.FindMan](ZH-TW-UO-Topic-search#uo-findman) · [UO.FindByNotoriety](ZH-TW-UO-Topic-search#uo-findbynotoriety) · [UO.FindNotoriety](ZH-TW-UO-Topic-search#uo-findnotoriety)

### 按距離/Z 搜尋

[UO.FindDistance](ZH-TW-UO-Topic-search#uo-finddistance) · [UO.FindVertical](ZH-TW-UO-Topic-search#uo-findvertical)

### FindList

[UO.AddFindList](ZH-TW-UO-Topic-search#uo-addfindlist) · [UO.ClearFindList](ZH-TW-UO-Topic-search#uo-clearfindlist) · [UO.DeleteFindList](ZH-TW-UO-Topic-search#uo-deletefindlist) · [UO.FindList](ZH-TW-UO-Topic-search#uo-findlist) · [UO.InfoFindList](ZH-TW-UO-Topic-search-Part-2#uo-infofindlist) · [UO.MFGI](ZH-TW-UO-Topic-search-Part-2#uo-mfgi)

### Ignore 列表

[UO.Ignore](ZH-TW-UO-Topic-search-Part-2#uo-ignore) · [UO.IgnoreOff](ZH-TW-UO-Topic-search-Part-2#uo-ignoreoff) · [UO.IgnoreReset](ZH-TW-UO-Topic-search-Part-2#uo-ignorereset) · [UO.AddIgnoreList](ZH-TW-UO-Topic-search#uo-addignorelist) · [UO.ClearIgnoreList](ZH-TW-UO-Topic-search#uo-clearignorelist) · [UO.DeleteIgnoreList](ZH-TW-UO-Topic-search#uo-deleteignorelist) · [UO.SelectIgnoreList](ZH-TW-UO-Topic-search-Part-2#uo-selectignorelist) · [UO.GetIgnoreList](ZH-TW-UO-Topic-search#uo-getignorelist)

### 壞對象

[UO.SetBadObject](ZH-TW-UO-Topic-search-Part-2#uo-setbadobject) · [UO.ClearBadObjectList](ZH-TW-UO-Topic-search#uo-clearbadobjectlist)

### 不好的地點

[UO.SetBadLocation](ZH-TW-UO-Topic-search-Part-2#uo-setbadlocation) · [UO.ClearBadLocationList](ZH-TW-UO-Topic-search#uo-clearbadlocationlist)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.FindType

[參數、結果及所有場景](ZH-TW-UO-Topic-search#uo-findtype)

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold == ""))
{
    UO.Print("Gold was not found in the loaded backpack");
}
else
{
    UO.Print("Gold serial: " + gold);
    UO.Info(gold);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.FindFullQuantity

[參數、結果及所有場景](ZH-TW-UO-Topic-search#uo-findfullquantity)

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindFullQuantity();
UO.Print(Convert.ToString(value));
```

## 參考章節

[1](ZH-TW-UO-Topic-search) · [2](ZH-TW-UO-Topic-search-Part-2)

## 完整指令說明

---

<a name="uo-addfindlist"></a>
## UO.AddFindList

[Українська](UO-Topic-search#uo-addfindlist) · [Русский](RU-UO-Topic-search#uo-addfindlist) · [English](EN-UO-Topic-search#uo-addfindlist) · [Deutsch](DE-UO-Topic-search#uo-addfindlist) · [Français](FR-UO-Topic-search#uo-addfindlist) · [Italiano](IT-UO-Topic-search#uo-addfindlist) · [Español](ES-UO-Topic-search#uo-addfindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-addfindlist) · [日本語](JA-UO-Topic-search#uo-addfindlist) · [한국어](KO-UO-Topic-search#uo-addfindlist)

<a name="uo-addfindlist-c-簽章"></a>
### C# 簽章

```csharp
void UO.AddFindList(object? arg0, object? arg1);
void UO.AddFindList(object? arg0, object? arg1, object? arg2);
```

將規則 type/hue 加入 UO.FindList 的命名集。此集合可讓您重複搜尋多種類型的物件或手機，並按新增順序設定類型的優先順序。

<a name="uo-addfindlist-參數"></a>
### 參數

- `list` — 規則集的名稱，例如「loot」。傳遞不帶 | 的字串：此字元用作記錄內的分隔符號。該名稱不區分大小寫。這不是 serial 容器或找到的項目數組。
- `type` - 某項目或 body mobile 的圖形/type，而非其 serial。通常為int0..65535，包括0x0EED； -1或0xFFFF表示搜尋時任意type。為每個條目提供一個值。透過單獨的呼叫添加多種類型。
- `color` — 物體/物體的色調，而非 RGB。 int0..65535; 0 - 常規 hue 0、-1 或 0xFFFF - 任意。在AddFindList中，搜尋時跳過顏色意味著任意hue。

<a name="uo-addfindlist-傳回值"></a>
### 傳回值

void：無回傳值。不要將呼叫分配給變量，也不要在 true/1 上測試它。定義的狀態可以推斷UO.InfoFindList()；搜尋本身是透過UO.FindList()單獨啟動的。

<a name="uo-addfindlist-行為"></a>
### 行為

- 定义处于给定脚本运行时的状态。獨立的其他運行時有自己的一套；關閉IDE視窗不會清除這些規則。這不是設定檔或全域遊戲物件列表。
- AddFindList 將條目追加到最後；重複的內容不會被刪除。若要重新配置您的套件，請先呼叫 ClearFindList(“name”)。更改定義不會清除已收到的FindItem/FindCount/GetFoundItems。
- 此記錄儲存文字欄位。數位文字0x0EED儲存為“3821”，字串“0x0EED”儲存為“0x0EED”。搜尋將兩個選項轉換為數字，DeleteFindList 比較儲存的文字。新增和刪除時使用相同的形式。
- FindList 中的未知名稱不是空的註冊集：引擎嘗試將其解析為數字類型清單。非數字名稱會導致轉換錯誤。刪除最後一個條目後，在搜尋該名稱之前建立新集。
- 參數立即儲存；數字type/hue 檢查在FindList 執行。 AddFindList 不會搜尋、攜帶物品或將serial 加到Ignore。

<a name="uo-addfindlist-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-addfindlist-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.AddFindList");
UO.AddFindList("simple_loot", 0x0EED);
```

<a name="uo-addfindlist-1準備你自己的戰利品集並獲得結果---直接腳本"></a>
#### 1。準備你自己的戰利品集並獲得結果 - 直接腳本

**參數與執行流程：**

- 0x0EED 是金色，0x0F7A 是該組的第二個graphic。對於其他伺服器數據，替換圖形。上面給出了完整的BuildLoot過程。
- FindCount(item) 讀取特定堆疊的單元數； GetFoundItems 包含不同的serial。此範例不執行任何傳輸。

```csharp
BuildLoot();
var first = UO.FindList("loot", "ground", 2, -1, false, 5, false);
if (Truth(first == ""))
{
    UO.Print("No matching loot nearby");
    return null;
}
var items = UO.GetFoundItems();
foreach (var item in items)
{
    UO.Print(UO.GetName(item) + " | stack: " + Convert.ToString(UO.FindCount(item)));
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addfindlist-2僅搜尋背包中所需顏色的物品---腳本功能"></a>
#### 2。僅搜尋背包中所需顏色的物品 - 腳本功能

**參數與執行流程：**

- 0x0044過濾器hue；這不是serial。 backpack 搜尋背包中的直接內容。 AddObject 在此運行時以名稱保存所選物件。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("colored");
    UO.AddFindList("colored", 0x0EED, 0x0044);
    var first = UO.FindList("colored", "backpack");
    if (Truth(first != ""))
    {
        UO.AddObject("colored_item", first);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addfindlist-3身體類型和多個惡名值---腳本類"></a>
#### 3。身體類型和多個惡名值 - 腳本類

**參數與執行流程：**

- 在每個條目中，缺少的顏色表示任何hue。 「5|6」行允許兩個惡名代碼；此過濾器排除常規項目。搜尋不會攻擊或啟動Follow。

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
        UO.ClearFindList("watch");
        UO.AddFindList("watch", 0x0190);
        UO.AddFindList("watch", 0x0191);
        var nearby = UO.FindList("watch", "ground", 12, "5|6", true, 10);
        if (Truth(nearby != ""))
        {
            UO.AddObject("watched_mobile", nearby);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-addignorelist"></a>
## UO.AddIgnoreList

[Українська](UO-Topic-search#uo-addignorelist) · [Русский](RU-UO-Topic-search#uo-addignorelist) · [English](EN-UO-Topic-search#uo-addignorelist) · [Deutsch](DE-UO-Topic-search#uo-addignorelist) · [Français](FR-UO-Topic-search#uo-addignorelist) · [Italiano](IT-UO-Topic-search#uo-addignorelist) · [Español](ES-UO-Topic-search#uo-addignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-addignorelist) · [日本語](JA-UO-Topic-search#uo-addignorelist) · [한국어](KO-UO-Topic-search#uo-addignorelist)

<a name="uo-addignorelist-c-簽章"></a>
### C# 簽章

```csharp
void UO.AddIgnoreList(object? arg0, object? arg1);
void UO.AddIgnoreList(object? arg0, object? arg1, object? arg2);
```

準備一組在搜尋時應跳過的命名事物：例如，不要選擇金色或不要選擇某種顏色的事物。此規則由type和hue指定，因此它適用於所有合適的對象，包括後來出現的對象。設定完成後，透過SelectIgnoreList啟用撥號。

<a name="uo-addignorelist-參數"></a>
### 參數

- `list` — 任意非空名稱，例如「loot_skip」。該名稱不區分大小寫。這不是物品的名稱，不是serial容器的名稱，也不是FindList的名稱。
- `type` - 項目的圖形/type 或body mobile。例如，0x0EED是黃金，0x0191是女性人體。數字或數字字串（“0x0EED”，“3821”）； -1/其他負數/0xFFFF - 任何type。不允許大於65535的值。對於多個type，新增多個規則。
- `color` - 色調：0 - 僅未著色，0x0044 - 精確顏色的範例；負數或 0xFFFF - 任意。不允许大于65535的值。在添加中默认为1。一條規則內的類型和hue透過AND條件連接；不同的規則 - 或。

<a name="uo-addignorelist-傳回值"></a>
### 傳回值

void - 無值。在沒有 var 結果 = 且沒有檢查 =true 的情況下在單獨的行上使用。此命令改變本機過濾器；不傳回項目數量，也不向伺服器發送任何內容。

<a name="uo-addignorelist-行為"></a>
### 行為

- 新增至由 FIRST 參數指定的列表，無論目前選擇的列表為何。重複的數字相同的對不會重複。
- 命名清單包含規則graphic/type + hue，常規Ignore包含特定的serial。這些是不同的過濾器：當搜尋支援它們時，它們就會被組合起來。物件保持可見並可直接存取UseObject/MoveItem；這不是Hide或禁止行動。
- 列表名稱不區分大小寫；邊緣空間被移除。一個命名清單處於活動狀態，最初是預設的。 AddIgnoreList 不會自動選擇它。 SelectIgnoreList("") 僅停用指定的過濾器。
- 這些規則適用於新搜索，包括新增後上傳的項目。在新的搜尋之前，不會重新計算已接收到的陣列和先前的結果FindCount。除非您想排除所有內容，否則請勿選擇具有規則 -1,-1 的清單。
- 考慮過濾器 FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx 和擴展樣本 GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true，如果提供的話，會繞過和 serial， 和 type/hue。完整列表 GetContent/GetEquipment, GetWorldItems() 沒有爭論和言語 FindMobile（人類，附近，...）不要使用這些規則。
- GetIgnoreList 僅傳回明確新增的serial；指定清單的行不包含在此陣列中。 IgnoreReset 清除整個serial-過濾器，IgnoreOff(serial) 刪除一個serial-異常；命名的規則將被保留。不帶參數的ClearIgnoreList() 會清除兩個視圖。
- 该状态属于客户端配置文件脚本的一般状态；该更改会影响具有此状态的其他脚本。這些設定包含在已儲存的快照中。更改规则后，另一个脚本已经可以使用之前拍摄的快照执行搜索 - 下一次搜索将看到更新。

<a name="uo-addignorelist-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-addignorelist-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.AddIgnoreList");
UO.AddIgnoreList("simple_skip", 0x0EED);
```

<a name="uo-addignorelist-1在地面搜索時跳過所有金堆---直接腳本"></a>
#### 1。在地面搜索時跳過所有金堆 - 直接腳本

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

<a name="uo-addignorelist-2僅排除一種顏色的長袍---腳本功能"></a>
#### 2。僅排除一種顏色的長袍 - 腳本功能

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

<a name="uo-addignorelist-3建立兩個獨立的集合並包含一個---腳本類"></a>
#### 3。建立兩個獨立的集合並包含一個 - 腳本類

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

---

<a name="uo-clearbadlocationlist"></a>
## UO.ClearBadLocationList

[Українська](UO-Topic-search#uo-clearbadlocationlist) · [Русский](RU-UO-Topic-search#uo-clearbadlocationlist) · [English](EN-UO-Topic-search#uo-clearbadlocationlist) · [Deutsch](DE-UO-Topic-search#uo-clearbadlocationlist) · [Français](FR-UO-Topic-search#uo-clearbadlocationlist) · [Italiano](IT-UO-Topic-search#uo-clearbadlocationlist) · [Español](ES-UO-Topic-search#uo-clearbadlocationlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearbadlocationlist) · [日本語](JA-UO-Topic-search#uo-clearbadlocationlist) · [한국어](KO-UO-Topic-search#uo-clearbadlocationlist)

<a name="uo-clearbadlocationlist-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClearBadLocationList();
```

刪除SetBadLocation保存的所有對。

<a name="uo-clearbadlocationlist-參數"></a>
### 參數

沒有參數。

<a name="uo-clearbadlocationlist-傳回值"></a>
### 傳回值

void - 無回傳值。使用單獨的線路撥打電話；它不是 true/false 或步數。

<a name="uo-clearbadlocationlist-行為"></a>
### 行為

- 不改變伺服器上的地圖、人物或障礙物。僅清除應用程式運行時清單。
- 已接收到的路徑數組和運行路徑的禁止快照不會改變。對於新結果，重複路徑請求或再次開始移動。列表SetBadObject單獨清除。

<a name="uo-clearbadlocationlist-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-clearbadlocationlist-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClearBadLocationList");
UO.ClearBadLocationList();
```

<a name="uo-clearbadlocationlist-1清除清單---直接腳本"></a>
#### 1。清除清單 - 直接腳本

**參數與執行流程：**

- 沒有參數。
- 沒有回傳值。

```csharp
UO.ClearBadLocationList();
```

<a name="uo-clearbadlocationlist-2開始一套新的禁令腳本功能"></a>
#### 2。開始一套新的禁令－腳本功能

**參數與執行流程：**

- 首先，刪除先前的對，然後新增新的對。
- 這不是物理障礙或對客戶端卡的更改。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadLocationList();
    UO.SetBadLocation(1445, 1690);
    return null;
}
```

<a name="uo-clearbadlocationlist-3清理後重複計算-場景類"></a>
#### 3。清理後重複計算-場景類

**參數與執行流程：**

- 目標是東邊四個單元格，Optimized=true，Accuracy=0。
- 清除後的空數組可能是由於常見的阻塞或搜尋限製造成的。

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
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
        if (Truth(ArrayLength(path) == 0))
        {
            UO.Print("No complete path under current constraints");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-clearbadobjectlist"></a>
## UO.ClearBadObjectList

[Українська](UO-Topic-search#uo-clearbadobjectlist) · [Русский](RU-UO-Topic-search#uo-clearbadobjectlist) · [English](EN-UO-Topic-search#uo-clearbadobjectlist) · [Deutsch](DE-UO-Topic-search#uo-clearbadobjectlist) · [Français](FR-UO-Topic-search#uo-clearbadobjectlist) · [Italiano](IT-UO-Topic-search#uo-clearbadobjectlist) · [Español](ES-UO-Topic-search#uo-clearbadobjectlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearbadobjectlist) · [日本語](JA-UO-Topic-search#uo-clearbadobjectlist) · [한국어](KO-UO-Topic-search#uo-clearbadobjectlist)

<a name="uo-clearbadobjectlist-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClearBadObjectList();
```

刪除目前運行時由SetBadObject新增的所有type/hue/半徑規則。

<a name="uo-clearbadobjectlist-參數"></a>
### 參數

沒有參數。

<a name="uo-clearbadobjectlist-傳回值"></a>
### 傳回值

void - 無回傳值。使用單獨的線路撥打電話；它不是 true/false 或步數。

<a name="uo-clearbadobjectlist-行為"></a>
### 行為

- 沒有參數。當列表為空時再次呼叫是安全的。
- 不清潔SetBadLocation或移除自然障礙物。新的移動或路徑請求使用已清除的清單；先前啟動的路線會儲存自己的快照。

<a name="uo-clearbadobjectlist-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-clearbadobjectlist-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClearBadObjectList");
UO.ClearBadObjectList();
```

<a name="uo-clearbadobjectlist-1重設專案規則---直接腳本"></a>
#### 1。重設專案規則 - 直接腳本

**參數與執行流程：**

- 沒有爭論；通話記錄在單獨的線路上。
- 沒有結果true/false，也沒有刪除的規則數。

```csharp
UO.ClearBadObjectList();
```

<a name="uo-clearbadobjectlist-2替換規則集---腳本函數"></a>
#### 2。替換規則集 - 腳本函數

**參數與執行流程：**

- 清除後，只加入任意顏色的type=0x398C。
- Radius=2 排除下一條路線中適當物品周圍的 5×5 正方形。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, -1, 2);
    return null;
}
```

<a name="uo-clearbadobjectlist-3完全重置應用程式禁止後重新計算路徑---腳本類"></a>
#### 3。完全重置應用程式禁止後重新計算路徑 - 腳本類

**參數與執行流程：**

- 這兩個列表是獨立的：呼叫兩個命令來重置兩者。
- 東邊的三個方塊是目標的一個例子。保留地圖通行性、海拔高度和搜尋限制；空數組仍然是有效結果。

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
        UO.ClearBadObjectList();
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-clearfindlist"></a>
## UO.ClearFindList

[Українська](UO-Topic-search#uo-clearfindlist) · [Русский](RU-UO-Topic-search#uo-clearfindlist) · [English](EN-UO-Topic-search#uo-clearfindlist) · [Deutsch](DE-UO-Topic-search#uo-clearfindlist) · [Français](FR-UO-Topic-search#uo-clearfindlist) · [Italiano](IT-UO-Topic-search#uo-clearfindlist) · [Español](ES-UO-Topic-search#uo-clearfindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearfindlist) · [日本語](JA-UO-Topic-search#uo-clearfindlist) · [한국어](KO-UO-Topic-search#uo-clearfindlist)

<a name="uo-clearfindlist-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClearFindList();
void UO.ClearFindList(object? arg0);
```

刪除目前運行時的一個命名搜尋集或所有集AddFindList的定義。在重新配置過濾器之前使用，以防止規則堆積。

<a name="uo-clearfindlist-參數"></a>
### 參數

- `list` — 规则集的名称，例如“loot”。传递不带 | 的字符串：此字符用作记录内的分隔符。該名稱不區分大小寫。这不是 serial 容器或找到的项目数组。如果缺少参数，则删除此运行时中 AddFindList 的所有定义。

<a name="uo-clearfindlist-傳回值"></a>
### 傳回值

void：無回傳值。不要將呼叫分配給變量，也不要在 true/1 上測試它。定義的狀態可以推斷UO.InfoFindList()；搜尋本身是透過UO.FindList()單獨啟動的。

<a name="uo-clearfindlist-行為"></a>
### 行為

- 定义处于给定脚本运行时的状态。獨立的其他運行時有自己的一套；關閉IDE視窗不會清除這些規則。這不是設定檔或全域遊戲物件列表。
- AddFindList 將條目追加到最後；重複的內容不會被刪除。若要重新配置您的套件，請先呼叫 ClearFindList(“name”)。更改定義不會清除已收到的FindItem/FindCount/GetFoundItems。
- 此記錄儲存文字欄位。數位文字0x0EED儲存為“3821”，字串“0x0EED”儲存為“0x0EED”。搜尋將兩個選項轉換為數字，DeleteFindList 比較儲存的文字。新增和刪除時使用相同的形式。
- FindList 中的未知名稱不是空的註冊集：引擎嘗試將其解析為數字類型清單。非數字名稱會導致轉換錯誤。刪除最後一個條目後，在搜尋該名稱之前建立新集。
- 不存在的名稱是安全的：不會刪除任何內容。此指令不會刪除遊戲物品、清除Ignore或取消移動。

<a name="uo-clearfindlist-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-clearfindlist-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClearFindList");
UO.ClearFindList();
```

<a name="uo-clearfindlist-1重新配置一套---直接腳本"></a>
#### 1。重新配置一套 - 直接腳本

**參數與執行流程：**

- 在BuildLoot內，僅清除戰利品。該腳本的其他命名集將被保留。

```csharp
BuildLoot();
BuildLoot();
UO.InfoFindList();

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}
```

<a name="uo-clearfindlist-2更換季節性套裝保留備用---腳本功能"></a>
#### 2。更換季節性套裝，保留備用 - 腳本功能

**參數與執行流程：**

- SEASON寄存器並不重要。儲備剩餘；現在季節只有新的type/hue。清理後，首先新增記錄，然後允許按名稱搜尋。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddFindList("reserve", 0x0EED);
    UO.AddFindList("season", 0x0F7A);
    UO.ClearFindList("SEASON");
    UO.AddFindList("season", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="uo-clearfindlist-3新腳本模式之前完全重置---腳本類"></a>
#### 3。新腳本模式之前完全重置 - 腳本類

**參數與執行流程：**

- ClearFindList() 影響目前運行時的所有定義，因此自命名形式通常更適合庫過程。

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
        UO.AddFindList("old_loot", 0x0EED);
        UO.AddFindList("old_watch", 0x0190);
        UO.AddFindList("old_watch", 0x0191);
        UO.ClearFindList();
        UO.AddFindList("current", 0x0F7A, -1);
        var found = UO.FindList("current", "backpack");
        if (Truth(found != ""))
        {
            UO.AddObject("current_supply", found);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-clearignorelist"></a>
## UO.ClearIgnoreList

[Українська](UO-Topic-search#uo-clearignorelist) · [Русский](RU-UO-Topic-search#uo-clearignorelist) · [English](EN-UO-Topic-search#uo-clearignorelist) · [Deutsch](DE-UO-Topic-search#uo-clearignorelist) · [Français](FR-UO-Topic-search#uo-clearignorelist) · [Italiano](IT-UO-Topic-search#uo-clearignorelist) · [Español](ES-UO-Topic-search#uo-clearignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearignorelist) · [日本語](JA-UO-Topic-search#uo-clearignorelist) · [한국어](KO-UO-Topic-search#uo-clearignorelist)

<a name="uo-clearignorelist-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClearIgnoreList();
void UO.ClearIgnoreList(object? arg0);
```

重置搜尋例外。有名字 - 只有一套type/hue。無參數 - 所有命名集和所有透過 Ignore 新增的 serial。使用乾淨的規則開始新的排序很有用。

<a name="uo-clearignorelist-參數"></a>
### 參數

- `list` — 任意非空名稱，例如「loot_skip」。該名稱不區分大小寫。這不是物品的名稱，不是serial容器的名稱，也不是FindList的名稱。選修的。它的缺失意味著全面重置，而不僅僅是活動清單。

<a name="uo-clearignorelist-傳回值"></a>
### 傳回值

void - 無值。在沒有 var 結果 = 且沒有檢查 =true 的情況下在單獨的行上使用。此命令改變本機過濾器；不傳回項目數量，也不向伺服器發送任何內容。

<a name="uo-clearignorelist-行為"></a>
### 行為

- ClearIgnoreList("name") 的結果與 DeleteIgnoreList("name") 等效。這裡不允許有空字串；要停用而不刪除，請使用 SelectIgnoreList("")。
- 命名清單包含規則graphic/type + hue，常規Ignore包含特定的serial。這些是不同的過濾器：當搜尋支援它們時，它們就會被組合起來。物件保持可見並可直接存取UseObject/MoveItem；這不是Hide或禁止行動。
- 列表名稱不區分大小寫；邊緣空間被移除。一個命名清單處於活動狀態，最初是預設的。 AddIgnoreList 不會自動選擇它。 SelectIgnoreList("") 僅停用指定的過濾器。
- 這些規則適用於新搜索，包括新增後上傳的項目。在新的搜尋之前，不會重新計算已接收到的陣列和先前的結果FindCount。除非您想排除所有內容，否則請勿選擇具有規則 -1,-1 的清單。
- 考慮過濾器 FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx 和擴展樣本 GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true，如果提供的話，會繞過和 serial， 和 type/hue。完整列表 GetContent/GetEquipment, GetWorldItems() 沒有爭論和言語 FindMobile（人類，附近，...）不要使用這些規則。
- GetIgnoreList 僅傳回明確新增的serial；指定清單的行不包含在此陣列中。 IgnoreReset 清除整個serial-過濾器，IgnoreOff(serial) 刪除一個serial-異常；命名的規則將被保留。不帶參數的ClearIgnoreList() 會清除兩個視圖。
- 该状态属于客户端配置文件脚本的一般状态；该更改会影响具有此状态的其他脚本。這些設定包含在已儲存的快照中。更改规则后，另一个脚本已经可以使用之前拍摄的快照执行搜索 - 下一次搜索将看到更新。

<a name="uo-clearignorelist-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-clearignorelist-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClearIgnoreList");
UO.ClearIgnoreList();
```

<a name="uo-clearignorelist-1清除臨時設置保留其餘內容---直接腳本"></a>
#### 1。清除臨時設置，保留其餘內容 - 直接腳本

**參數與執行流程：**

- 暫時除去，保留繼續排除長袍。常規清單serial未清除。

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.AddIgnoreList("keep", 0x1F03);
UO.ClearIgnoreList("temporary");
UO.SelectIgnoreList("keep");
```

<a name="uo-clearignorelist-2開始搜索沒有先前的異常---腳本功能"></a>
#### 2。開始搜索，沒有先前的異常 - 腳本功能

**參數與執行流程：**

- 如果沒有參數，兩種類型的異常都會拋出。舊變數/陣列不會被清除。新的FindType重新產生結果。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearIgnoreList();
    var item = UO.FindType(0x0EED, -1, "ground");
    if (Truth(item != ""))
    {
        UO.AddObject("fresh_gold", item);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clearignorelist-3替換設定內容---腳本類"></a>
#### 3。替換設定內容 - 腳本類

**參數與執行流程：**

- 在新增規則之前，舊的排序規則已被刪除：所有金色，只有長袍上的0x0044顏色。在單獨的命令之間，另一個腳本可能會看到中間狀態。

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
        UO.ClearIgnoreList("sorting");
        UO.AddIgnoreList("sorting", 0x0EED);
        UO.AddIgnoreList("sorting", 0x1F03, 0x0044);
        UO.SelectIgnoreList("sorting");
        return null;
    }
}
```

---

<a name="uo-count"></a>
## UO.Count

[Українська](UO-Topic-search#uo-count) · [Русский](RU-UO-Topic-search#uo-count) · [English](EN-UO-Topic-search#uo-count) · [Deutsch](DE-UO-Topic-search#uo-count) · [Français](FR-UO-Topic-search#uo-count) · [Italiano](IT-UO-Topic-search#uo-count) · [Español](ES-UO-Topic-search#uo-count) · [繁體中文](ZH-TW-UO-Topic-search#uo-count) · [日本語](JA-UO-Topic-search#uo-count) · [한국어](KO-UO-Topic-search#uo-count)

<a name="uo-count-c-簽章"></a>
### C# 簽章

```csharp
int UO.Count(object? arg0);
int UO.Count(object? arg0, object? arg1);
int UO.Count(object? arg0, object? arg1, object? arg2);
```

執行搜尋並彙總找到的項目的單位。

<a name="uo-count-參數"></a>
### 參數

- `type` - 項目的圖形/type（例如0x0EED），而不是serial。 -1 或0xFFFF - 任何type。
- `ObjType` - 項目的圖形/type（例如0x0EED），而不是serial。 -1 或0xFFFF - 任何type。
- `color`——項目的色調； -1 或 0xFFFF - 任何顏色。在Count(type)和CountGround(type)中，預設為1。
- `Color`——項目的色調； -1 或 0xFFFF - 任何顏色。在Count(type)和CountGround(type)中，預設為1。
- `container` - 在 Count(type,color,container): my 或數字 -1 - 其根所有者的所有項目 self （包括設備和隨附的包）； backpack/serial — 指定容器的內容物是遞歸的； UO.Ground(), 明確的 0/"0", ground 或者 1 — 地面上的物品和移動設備。在 CountEx 數字 -1 和 0xFFFFFFFF 也指地球，具體的 serial - 僅直接內容。 CountEx 接受 backpack 和名字 AddObject;未知名稱會導致腳本錯誤。檢查您收到了什麼 serial 呼叫前：顯式 null 選擇地面而不是遺失容器。
- `Container` - 在 Count(type,color,container): my 或數字 -1 - 其根所有者的所有項目 self （包括設備和隨附的包）； backpack/serial — 指定容器的內容物是遞歸的； UO.Ground(), 明確的 0/"0", ground 或者 1 — 地面上的物品和移動設備。在 CountEx 數字 -1 和 0xFFFFFFFF 也指地球，具體的 serial - 僅直接內容。 CountEx 接受 backpack 和名字 AddObject;未知名稱會導致腳本錯誤。檢查您收到了什麼 serial 呼叫前：顯式 null 選擇地面而不是遺失容器。

<a name="uo-count-傳回值"></a>
### 傳回值

int — 找到的物品的總和 max(1, 數量)；每個手機都會增加1。 0 沒有匹配項。這是單位數，不是堆疊數。 FindItem、FindCount、FindFullQuantity、GetFoundItems同時更新。

<a name="uo-count-行為"></a>
### 行為

- Count，帶有一個或兩個參數，搜尋self擁有的物品，包括設備和嵌套包。 CountGround 始終搜尋土地，包括相符的手機，但不包括self。
- Count(type,顏色,serial) 繞過嵌套袋，CountEx(type,顏色,serial) - 僅直接內容。限制 FindDistance/FindVertical適用於土地； Ignore 適用於找到的物件。
- 結果取決於已收到的容器中的內容。沒有自動開啟或伺服器請求完整庫存。

<a name="uo-count-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-count-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Count(0x0EED, -1, "backpack");
UO.Print("Count: " + Convert.ToString(result));
```

<a name="uo-count-1計算黃金單位---直接腳本"></a>
#### 1。計算黃金單位 - 直接腳本

**參數與執行流程：**

- type=0x0EED，顏色=-1。區域－背包；考慮遞歸差異Count/CountEx。
- 距1000 dast 單位一英尺=1000，而非1。

```csharp
var units = UO.Count(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-count-2分別顯示物件的單位和數量---腳本功能"></a>
#### 2。分別顯示物件的單位和數量 - 腳本功能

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

<a name="uo-count-3僅當數量足夠時才繼續---場景類"></a>
#### 3。僅當數量足夠時才繼續 - 場景類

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

---

<a name="uo-countex"></a>
## UO.CountEx

[Українська](UO-Topic-search#uo-countex) · [Русский](RU-UO-Topic-search#uo-countex) · [English](EN-UO-Topic-search#uo-countex) · [Deutsch](DE-UO-Topic-search#uo-countex) · [Français](FR-UO-Topic-search#uo-countex) · [Italiano](IT-UO-Topic-search#uo-countex) · [Español](ES-UO-Topic-search#uo-countex) · [繁體中文](ZH-TW-UO-Topic-search#uo-countex) · [日本語](JA-UO-Topic-search#uo-countex) · [한국어](KO-UO-Topic-search#uo-countex)

<a name="uo-countex-c-簽章"></a>
### C# 簽章

```csharp
int UO.CountEx(object? arg0, object? arg1, object? arg2);
```

執行搜尋並彙總找到的項目的單位。

<a name="uo-countex-參數"></a>
### 參數

- `type` - 項目的圖形/type（例如0x0EED），而不是serial。 -1 或0xFFFF - 任何type。
- `ObjType` - 項目的圖形/type（例如0x0EED），而不是serial。 -1 或0xFFFF - 任何type。
- `color`——項目的色調； -1 或 0xFFFF - 任何顏色。在Count(type)和CountGround(type)中，預設為1。
- `Color`——項目的色調； -1 或 0xFFFF - 任何顏色。在Count(type)和CountGround(type)中，預設為1。
- `container` - 在 Count(type,color,container): my 或數字 -1 - 其根所有者的所有項目 self （包括設備和隨附的包）； backpack/serial — 指定容器的內容物是遞歸的； UO.Ground(), 明確的 0/"0", ground 或者 1 — 地面上的物品和移動設備。在 CountEx 數字 -1 和 0xFFFFFFFF 也指地球，具體的 serial - 僅直接內容。 CountEx 接受 backpack 和名字 AddObject;未知名稱會導致腳本錯誤。檢查您收到了什麼 serial 呼叫前：顯式 null 選擇地面而不是遺失容器。
- `Container` - 在 Count(type,color,container): my 或數字 -1 - 其根所有者的所有項目 self （包括設備和隨附的包）； backpack/serial — 指定容器的內容物是遞歸的； UO.Ground(), 明確的 0/"0", ground 或者 1 — 地面上的物品和移動設備。在 CountEx 數字 -1 和 0xFFFFFFFF 也指地球，具體的 serial - 僅直接內容。 CountEx 接受 backpack 和名字 AddObject;未知名稱會導致腳本錯誤。檢查您收到了什麼 serial 呼叫前：顯式 null 選擇地面而不是遺失容器。

<a name="uo-countex-傳回值"></a>
### 傳回值

int — 找到的物品的總和 max(1, 數量)；每個手機都會增加1。 0 沒有匹配項。這是單位數，不是堆疊數。 FindItem、FindCount、FindFullQuantity、GetFoundItems同時更新。

<a name="uo-countex-行為"></a>
### 行為

- Count，帶有一個或兩個參數，搜尋self擁有的物品，包括設備和嵌套包。 CountGround 始終搜尋土地，包括相符的手機，但不包括self。
- Count(type,顏色,serial) 繞過嵌套袋，CountEx(type,顏色,serial) - 僅直接內容。限制 FindDistance/FindVertical適用於土地； Ignore 適用於找到的物件。
- 結果取決於已收到的容器中的內容。沒有自動開啟或伺服器請求完整庫存。

<a name="uo-countex-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-countex-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.CountEx(0x0EED, -1, "backpack");
UO.Print("CountEx: " + Convert.ToString(result));
```

<a name="uo-countex-1計算黃金單位---直接腳本"></a>
#### 1。計算黃金單位 - 直接腳本

**參數與執行流程：**

- type=0x0EED，顏色=-1。區域－背包；考慮遞歸差異Count/CountEx。
- 距1000 dast 單位一英尺=1000，而非1。

```csharp
var units = UO.CountEx(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-countex-2分別顯示物件的單位和數量---腳本功能"></a>
#### 2。分別顯示物件的單位和數量 - 腳本功能

**參數與執行流程：**

- FindCount 在 Count 之後、另一次搜尋前立即讀取。
- 兩堆50產生2物品和100單位。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.CountEx(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="uo-countex-3僅當數量足夠時才繼續---場景類"></a>
#### 3。僅當數量足夠時才繼續 - 場景類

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
        var units = UO.CountEx(0x0EED, -1, "backpack");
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

---

<a name="uo-countground"></a>
## UO.CountGround

[Українська](UO-Topic-search#uo-countground) · [Русский](RU-UO-Topic-search#uo-countground) · [English](EN-UO-Topic-search#uo-countground) · [Deutsch](DE-UO-Topic-search#uo-countground) · [Français](FR-UO-Topic-search#uo-countground) · [Italiano](IT-UO-Topic-search#uo-countground) · [Español](ES-UO-Topic-search#uo-countground) · [繁體中文](ZH-TW-UO-Topic-search#uo-countground) · [日本語](JA-UO-Topic-search#uo-countground) · [한국어](KO-UO-Topic-search#uo-countground)

<a name="uo-countground-c-簽章"></a>
### C# 簽章

```csharp
int UO.CountGround(object? arg0);
int UO.CountGround(object? arg0, object? arg1);
```

執行搜尋並彙總找到的項目的單位。

<a name="uo-countground-參數"></a>
### 參數

- `type` - 項目的圖形/type（例如0x0EED），而不是serial。 -1 或0xFFFF - 任何type。
- `ObjType` - 項目的圖形/type（例如0x0EED），而不是serial。 -1 或0xFFFF - 任何type。
- `color`——項目的色調； -1 或 0xFFFF - 任何顏色。在Count(type)和CountGround(type)中，預設為1。
- `Color`——項目的色調； -1 或 0xFFFF - 任何顏色。在Count(type)和CountGround(type)中，預設為1。

<a name="uo-countground-傳回值"></a>
### 傳回值

int — 找到的物品的總和 max(1, 數量)；每個手機都會增加1。 0 沒有匹配項。這是單位數，不是堆疊數。 FindItem、FindCount、FindFullQuantity、GetFoundItems同時更新。

<a name="uo-countground-行為"></a>
### 行為

- Count，帶有一個或兩個參數，搜尋self擁有的物品，包括設備和嵌套包。 CountGround 始終搜尋土地，包括相符的手機，但不包括self。
- Count(type,顏色,serial) 繞過嵌套袋，CountEx(type,顏色,serial) - 僅直接內容。限制 FindDistance/FindVertical適用於土地； Ignore 適用於找到的物件。
- 結果取決於已收到的容器中的內容。沒有自動開啟或伺服器請求完整庫存。

<a name="uo-countground-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-countground-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.CountGround(0x0EED, -1);
UO.Print("CountGround: " + Convert.ToString(result));
```

<a name="uo-countground-1計算黃金單位---直接腳本"></a>
#### 1。計算黃金單位 - 直接腳本

**參數與執行流程：**

- type=0x0EED，顏色=-1。區域是角色旁邊的土地。
- 距1000 dast 單位一英尺=1000，而非1。

```csharp
var units = UO.CountGround(0x0EED, -1);
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-countground-2分別顯示物件的單位和數量---腳本功能"></a>
#### 2。分別顯示物件的單位和數量 - 腳本功能

**參數與執行流程：**

- FindCount 在 Count 之後、另一次搜尋前立即讀取。
- 兩堆50產生2物品和100單位。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.CountGround(0x0EED, -1);
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="uo-countground-3僅當數量足夠時才繼續---場景類"></a>
#### 3。僅當數量足夠時才繼續 - 場景類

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
        var units = UO.CountGround(0x0EED, -1);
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

---

<a name="uo-deletefindlist"></a>
## UO.DeleteFindList

[Українська](UO-Topic-search#uo-deletefindlist) · [Русский](RU-UO-Topic-search#uo-deletefindlist) · [English](EN-UO-Topic-search#uo-deletefindlist) · [Deutsch](DE-UO-Topic-search#uo-deletefindlist) · [Français](FR-UO-Topic-search#uo-deletefindlist) · [Italiano](IT-UO-Topic-search#uo-deletefindlist) · [Español](ES-UO-Topic-search#uo-deletefindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-deletefindlist) · [日本語](JA-UO-Topic-search#uo-deletefindlist) · [한국어](KO-UO-Topic-search#uo-deletefindlist)

<a name="uo-deletefindlist-c-簽章"></a>
### C# 簽章

```csharp
void UO.DeleteFindList(object? arg0);
void UO.DeleteFindList(object? arg0, object? arg1);
void UO.DeleteFindList(object? arg0, object? arg1, object? arg2);
```

刪除與指定清單、list/type或list/type/color前綴相符的所有定義。允許您刪除一種類型的項目或特定的hue，同時保留其餘的設定規則。

<a name="uo-deletefindlist-參數"></a>
### 參數

- `list` — 規則集的名稱，例如「loot」。傳遞不帶 | 的字串：此字元用作記錄內的分隔符號。該名稱不區分大小寫。這不是 serial 容器或找到的項目數組。
- `type` - 某項目或 body mobile 的圖形/type，而非其 serial。通常為int0..65535，包括0x0EED； -1或0xFFFF表示搜尋時任意type。為每個條目提供一個值。透過單獨的呼叫添加多種類型。刪除時，比較欄位文字；跳過會刪除所有名稱條目。
- `color` — 物體/物體的色調，而非 RGB。 int0..65535; 0 - 常規 hue 0、-1 或 0xFFFF - 任意。在AddFindList中，搜尋時跳過顏色意味著任意hue。對於刪除，這是一個文字字段，而不是通配符：-1 僅刪除明確儲存的 -1 的條目。忽略顏色會刪除所有清單/type 條目，無論hue 為何。

<a name="uo-deletefindlist-傳回值"></a>
### 傳回值

void：無回傳值。不要將呼叫分配給變量，也不要在 true/1 上測試它。定義的狀態可以推斷UO.InfoFindList()；搜尋本身是透過UO.FindList()單獨啟動的。

<a name="uo-deletefindlist-行為"></a>
### 行為

- 定义处于给定脚本运行时的状态。獨立的其他運行時有自己的一套；關閉IDE視窗不會清除這些規則。這不是設定檔或全域遊戲物件列表。
- AddFindList 將條目追加到最後；重複的內容不會被刪除。若要重新配置您的套件，請先呼叫 ClearFindList(“name”)。更改定義不會清除已收到的FindItem/FindCount/GetFoundItems。
- 此記錄儲存文字欄位。數位文字0x0EED儲存為“3821”，字串“0x0EED”儲存為“0x0EED”。搜尋將兩個選項轉換為數字，DeleteFindList 比較儲存的文字。新增和刪除時使用相同的形式。
- FindList 中的未知名稱不是空的註冊集：引擎嘗試將其解析為數字類型清單。非數字名稱會導致轉換錯誤。刪除最後一個條目後，在搜尋該名稱之前建立新集。
- DeleteFindList(list,type,-1) 不會刪除二參數記錄 AddFindList(list,type)：它沒有第三個欄位。匹配的重複項全部刪除；不存在的匹配不會改變任何事情。

<a name="uo-deletefindlist-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-deletefindlist-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.AddFindList("simple_loot", 0x0EED);
UO.Print("Calling UO.DeleteFindList");
UO.DeleteFindList("simple_loot");
```

<a name="uo-deletefindlist-1排除同一類型的所有顏色---直接腳本"></a>
#### 1。排除同一類型的所有顏色 - 直接腳本

**參數與執行流程：**

- 兩個參數刪除兩個黃金條目：任何hue和hue0x0044。

```csharp
UO.ClearFindList("loot");
UO.AddFindList("loot", 0x0EED, -1);
UO.AddFindList("loot", 0x0EED, 0x0044);
UO.AddFindList("loot", 0x0F7A);
UO.DeleteFindList("loot", 0x0EED);
var found = UO.FindList("loot", "backpack");
if (Truth(found != ""))
{
    UO.AddObject("remaining_supply", found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-deletefindlist-2只刪除一個hue---腳本函數"></a>
#### 2。只刪除一個hue - 腳本函數

**參數與執行流程：**

- 三個參數：顏色、graphic金色、特定hue。剩下的就是hue0。在其他集合中，這個graphic不會被刪除。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("colors");
    UO.AddFindList("colors", 0x0EED, 0);
    UO.AddFindList("colors", 0x0EED, 0x0044);
    UO.DeleteFindList("colors", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="uo-deletefindlist-3刪除整個集並建立替換---腳本類"></a>
#### 3。刪除整個集並建立替換 - 腳本類

**參數與執行流程：**

- 一個參數會刪除所有舊條目。如果規則是由「0x0190」行指定的，則刪除同一行的規則或按名稱刪除該群組。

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
        UO.AddFindList("old", 0x0190);
        UO.AddFindList("old", 0x0191);
        UO.DeleteFindList("OLD");
        UO.AddFindList("new_watch", 0x0190, -1);
        UO.AddFindList("new_watch", 0x0191, -1);
        UO.InfoFindList();
        return null;
    }
}
```

---

<a name="uo-deleteignorelist"></a>
## UO.DeleteIgnoreList

[Українська](UO-Topic-search#uo-deleteignorelist) · [Русский](RU-UO-Topic-search#uo-deleteignorelist) · [English](EN-UO-Topic-search#uo-deleteignorelist) · [Deutsch](DE-UO-Topic-search#uo-deleteignorelist) · [Français](FR-UO-Topic-search#uo-deleteignorelist) · [Italiano](IT-UO-Topic-search#uo-deleteignorelist) · [Español](ES-UO-Topic-search#uo-deleteignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-deleteignorelist) · [日本語](JA-UO-Topic-search#uo-deleteignorelist) · [한국어](KO-UO-Topic-search#uo-deleteignorelist)

<a name="uo-deleteignorelist-c-簽章"></a>
### C# 簽章

```csharp
void UO.DeleteIgnoreList(object? arg0);
void UO.DeleteIgnoreList(object? arg0, object? arg1);
void UO.DeleteIgnoreList(object? arg0, object? arg1, object? arg2);
```

刪除整個命名過濾器或其中選定的規則。當需要允許特定的 type 或 hue 返回搜尋時使用，保留其他例外。

<a name="uo-deleteignorelist-參數"></a>
### 參數

- `list` — 任意非空名稱，例如「loot_skip」。該名稱不區分大小寫。這不是物品的名稱，不是serial容器的名稱，也不是FindList的名稱。
- `type` - 項目的圖形/type 或body mobile。例如，0x0EED是黃金，0x0191是女性人體。數字或數字字串（“0x0EED”，“3821”）； -1/其他負數/0xFFFF - 任何type。不允許大於65535的值。對於多個type，新增多個規則。如果沒有轉移，則刪除整個清單；如果不加顏色就通過了，所有的規則就是這個type。
- `color` - 色調：0 - 僅未著色，0x0044 - 精確顏色的範例；負數或 0xFFFF - 任意。不允許大於65535的值。在添加中預設為1。一條規則內的類型和hue透過AND條件連接；不同的規則 - 或。刪除時，設定精確的規則遮罩； -1 刪除「任何顏色」規則而不是所有單獨的顏色。

<a name="uo-deleteignorelist-傳回值"></a>
### 傳回值

void - 無值。在沒有 var 結果 = 且沒有檢查 =true 的情況下在單獨的行上使用。此命令改變本機過濾器；不傳回項目數量，也不向伺服器發送任何內容。

<a name="uo-deleteignorelist-行為"></a>
### 行為

- 數字3821和字串「0x0EED」代表一個type。刪除不存在的規則不會改變任何內容。即使清單本身被刪除，所選清單的名稱也會保留；它變得空了。
- 命名清單包含規則graphic/type + hue，常規Ignore包含特定的serial。這些是不同的過濾器：當搜尋支援它們時，它們就會被組合起來。物件保持可見並可直接存取UseObject/MoveItem；這不是Hide或禁止行動。
- 列表名稱不區分大小寫；邊緣空間被移除。一個命名清單處於活動狀態，最初是預設的。 AddIgnoreList 不會自動選擇它。 SelectIgnoreList("") 僅停用指定的過濾器。
- 這些規則適用於新搜索，包括新增後上傳的項目。在新的搜尋之前，不會重新計算已接收到的陣列和先前的結果FindCount。除非您想排除所有內容，否則請勿選擇具有規則 -1,-1 的清單。
- 考慮過濾器 FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx 和擴展樣本 GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true，如果提供的話，會繞過和 serial， 和 type/hue。完整列表 GetContent/GetEquipment, GetWorldItems() 沒有爭論和言語 FindMobile（人類，附近，...）不要使用這些規則。
- GetIgnoreList 僅傳回明確新增的serial；指定清單的行不包含在此陣列中。 IgnoreReset 清除整個serial-過濾器，IgnoreOff(serial) 刪除一個serial-異常；命名的規則將被保留。不帶參數的ClearIgnoreList() 會清除兩個視圖。
- 该状态属于客户端配置文件脚本的一般状态；该更改会影响具有此状态的其他脚本。這些設定包含在已儲存的快照中。更改规则后，另一个脚本已经可以使用之前拍摄的快照执行搜索 - 下一次搜索将看到更新。

<a name="uo-deleteignorelist-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-deleteignorelist-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.AddIgnoreList("simple_skip", 0x0EED);
UO.Print("Calling UO.DeleteIgnoreList");
UO.DeleteIgnoreList("simple_skip");
```

<a name="uo-deleteignorelist-1刪除整個集合---直接腳本"></a>
#### 1。刪除整個集合 - 直接腳本

**參數與執行流程：**

- 僅刪除暫時的。其他列表和Ignore(serial)被保留。

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.SelectIgnoreList("temporary");
UO.DeleteIgnoreList("temporary");
var gold = UO.FindType(0x0EED, -1, "ground");
```

<a name="uo-deleteignorelist-2允許一個type的所有著色---腳本函數"></a>
#### 2。允許一個type的所有著色 - 腳本函數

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

<a name="uo-deleteignorelist-3僅刪除精確顏色規則---腳本類"></a>
#### 3。僅刪除精確顏色規則 - 腳本類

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

---

<a name="uo-findanytype"></a>
## UO.FindAnyType

[Українська](UO-Topic-search#uo-findanytype) · [Русский](RU-UO-Topic-search#uo-findanytype) · [English](EN-UO-Topic-search#uo-findanytype) · [Deutsch](DE-UO-Topic-search#uo-findanytype) · [Français](FR-UO-Topic-search#uo-findanytype) · [Italiano](IT-UO-Topic-search#uo-findanytype) · [Español](ES-UO-Topic-search#uo-findanytype) · [繁體中文](ZH-TW-UO-Topic-search#uo-findanytype) · [日本語](JA-UO-Topic-search#uo-findanytype) · [한국어](KO-UO-Topic-search#uo-findanytype)

<a name="uo-findanytype-c-簽章"></a>
### C# 簽章

```csharp
int UO.FindAnyType(object? arg0, object? arg1);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30, object? arg31);
```

尋找與給定 graphic 實體之一最接近的載入 mobile。用於搜尋特定類型的生物。團隊不會尋找箱子中或地面上的物品：他們需要FindType/FindList。

<a name="uo-findanytype-參數"></a>
### 參數

- `distance` — 單元格中的水平半徑（含）：5 允許距離 0..5。距離為 max(abs(dx),abs(dy))，因此相鄰對角線也是 1。預設情況下或如果數字為負數，則採用UO.FindDistance()而非無限搜尋。 0 留下相同的 X/Y 單元。不是路線的長度；此參數不檢查障礙物和地板。
- `type` — mobile 主體的圖形，不是 serial 也不是 graphic 物件。數字0..65534或十六進位字串，例如0x003B。多個值組合為OR：數字5、字串「5|6」或數字/數字字串的平面數組。您可以混合平面數組和單一參數。值的順序不設定優先權。排除非數字標記；完全錯誤的遮罩什麼也找不到。嵌套數組不是數字，會被視為無效元素而被忽略；不支援多維遮罩。
- `type2` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type3` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type4` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type5` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type6` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type7` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type8` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type9` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type10` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type11` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type12` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type13` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type14` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type15` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type16` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type17` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type18` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type19` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type20` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type21` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type22` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type23` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type24` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type25` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type26` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type27` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type28` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type29` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type30` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `type31` — 可選附加遮罩type；與type相同的形狀。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。

<a name="uo-findanytype-傳回值"></a>
### 傳回值

int — serial 已選擇 mobile 或者 0，如果沒有合適的。這 ID，而不是 graphic/type，找到的物體數量或 true/false：使用 if （找到！= 0) { ... }, 找到 == true。成立 ID 可以轉移 UO.AddObject, UO.Attack 或者 UO.Follow，但是每個遊戲動作都是單獨調用的。

<a name="uo-findanytype-行為"></a>
### 行為

- 搜尋僅讀取客戶端已下載的手機；已銷毀的記錄和 Ignore 被排除在外。呼叫本身不打開目標，不攻擊，不去目標，也不向伺服器請求遠端物件。
- 距離是幾何 max(abs(dx),abs(dy))，而不是路線長度。鄰近並不能保證沒有牆壁或可以到達另一層樓。返回時情況可能會改變。
- 生命、隱身和視線不會自動檢查。如果它們很重要，請將 GetMobiles 與 aliveOnly/visibleOnly 或您自己的支票一起使用。擁有敵方狀態的伺服器並不能使任何NPC符合資格。
- 不改變 FindItem、FindCount 或 GetFoundItems。這些欄位可能包含先前其他命令的結果：直接使用傳回的ID。
- 從2到32參數：距離和到31掩碼type。平面數組允許您傳遞更多值。 type之後的每個後續值仍然是body/type，而不是hue或惡名。
- 此指令沒有Z、惡名、玩家種族或服裝類別過濾器。不排除Self：如果您自己的graphic包含在面罩中，並且self不在Ignore中，則您可以在0的距離處獲得您的serial。
- 選擇最接近的一個；較小的serial允許相等的距離。 -1/any/0xFFFF/沒有特定類型的空遮罩給出0：此指令需要至少一個明確type。接近特定的 type 通配符將被忽略。

<a name="uo-findanytype-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-findanytype-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.FindAnyType(10, 0x003B);
UO.Print("FindAnyType: " + Convert.ToString(result));
```

<a name="uo-findanytype-1儲存所需類型的最近的生物---直接腳本"></a>
#### 1。儲存所需類型的最近的生物 - 直接腳本

**參數與執行流程：**

- 0x003B - body，而非 ID。返回特定找到的 mobile 的生物 - ID。團隊不檢查Z、健康狀況或攻擊性。

```csharp
var creature = UO.FindAnyType(10, 0x003B);
if (Truth(creature != 0))
{
    UO.AddObject("creature", creature);
    UO.Print("Distance: " + Convert.ToString(UO.GetDistance(creature)));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findanytype-2視圖數組和附加視圖---腳本函數"></a>
#### 2。視圖數組和附加視圖 - 腳本函數

**參數與執行流程：**

- 主體和單獨的0x000C組合在一起。如果找到 self，此範例將簡單地跳過該操作；他並不是在尋找下一個候選人。若要在請求本身中排除 self，請使用適當的過濾器GetMobiles。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] bodies = new dynamic[checked((int)(0) + 1)];
    bodies[0] = 0x003B;
    var creature = UO.FindAnyType(18, bodies, 0x000C);
    if (Truth(creature != 0) && Truth(creature != Asc(UO.GetSerial("self"), 0)))
    {
        UO.AddObject("observed_creature", creature);
    }

    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findanytype-3返回到最近所需視圖的距離---腳本類"></a>
#### 3。返回到最近所需視圖的距離 - 腳本類

**參數與執行流程：**

- body - graphic，半徑 - 搜尋限制X/Y。助手返回距離或它自己的代碼-1；UO.FindAnyType本身返回serial或0。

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
        var distance = DistanceToBody(0x003B, 8);
        if (Truth(distance >= 0) && Truth(distance <= 3))
        {
            UO.Print("Creature is within three cells");
        }

        return null;
    }

    dynamic DistanceToBody(dynamic body, dynamic radius)
    {
        var found = UO.FindAnyType(radius, body);
        if (Truth(found == 0))
        {
            return -1;
        }

        return UO.GetDistance(found);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findatcoord"></a>
## UO.FindAtCoord

[Українська](UO-Topic-search#uo-findatcoord) · [Русский](RU-UO-Topic-search#uo-findatcoord) · [English](EN-UO-Topic-search#uo-findatcoord) · [Deutsch](DE-UO-Topic-search#uo-findatcoord) · [Français](FR-UO-Topic-search#uo-findatcoord) · [Italiano](IT-UO-Topic-search#uo-findatcoord) · [Español](ES-UO-Topic-search#uo-findatcoord) · [繁體中文](ZH-TW-UO-Topic-search#uo-findatcoord) · [日本語](JA-UO-Topic-search#uo-findatcoord) · [한국어](KO-UO-Topic-search#uo-findatcoord)

<a name="uo-findatcoord-c-簽章"></a>
### C# 簽章

```csharp
int UO.FindAtCoord(object? arg0, object? arg1);
```

在目前地圖的一個精確的 X/Y 圖塊上搜尋載入的世界物件。

<a name="uo-findatcoord-參數"></a>
### 參數

- `X` — 水平世界座標，int 0..65535。強制的;這些不是容器視窗像素。
- `Y`是垂直世界坐标，int0..65535。必需的。 Z、地图、type 或半径没有其他选项。

<a name="uo-findatcoord-傳回值"></a>
### 傳回值

int - serial 該客戶端結果清單中的第一個符合項。 0：無匹配項、字元缺失/刪除或座標位於0..65535 之外。這是物件的 ID，而不是 type、數量或 bool。所有32位均被保存；檢查 != 0，而非 == true 且不 > 0。同樣的ID被寫入FindItem()。

<a name="uo-findatcoord-行為"></a>
### 行為

- 檢查地面和行動裝置上未刪除的物品，包括該儲存格上的角色本人。容器和磨損物品的內容被排除在外：它們的X/Y不能被視為世界座標。系列不包括在列表Ignore 中。
- 給定 X/Y 處的所有 Z 高度都是適當的。 FindDistance 和 FindVertical 不將此搜尋限製到確切的儲存格。只有當前世界的載入物件是可見的；景觀、靜態和其他地圖不會載入。資料包未發送，目標未打開，物品未移動。
- 每次呼叫都會先清除先前的搜尋。 FindCount() 對物件進行計數，FindFullQuantity() 將堆疊中的單位求和（Mobile 加 1），GetFoundItems() 傳回在 serial 中找到的內容。首先搜尋 Item，然後搜尋 Mobile；在集合中，套用目前的枚舉順序。儲存清單以供下次搜尋以取代結果。
- 上面的選擇順序和過濾器描述了該客戶端的實作。

<a name="uo-findatcoord-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-findatcoord-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.FindAtCoord(1445, 1690);
UO.Print("FindAtCoord: " + Convert.ToString(result));
```

<a name="uo-findatcoord-1取得一個id---直接腳本"></a>
#### 1。取得一個ID - 直接腳本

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

<a name="uo-findatcoord-2查看字元方塊上的所有物件---腳本功能"></a>
#### 2。查看字元方塊上的所有物件 - 腳本功能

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

<a name="uo-findatcoord-3全功能countgraphicat腳本類"></a>
#### 3。全功能CountGraphicAt——腳本類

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

---

<a name="uo-findbynotoriety"></a>
## UO.FindByNotoriety

[Українська](UO-Topic-search#uo-findbynotoriety) · [Русский](RU-UO-Topic-search#uo-findbynotoriety) · [English](EN-UO-Topic-search#uo-findbynotoriety) · [Deutsch](DE-UO-Topic-search#uo-findbynotoriety) · [Français](FR-UO-Topic-search#uo-findbynotoriety) · [Italiano](IT-UO-Topic-search#uo-findbynotoriety) · [Español](ES-UO-Topic-search#uo-findbynotoriety) · [繁體中文](ZH-TW-UO-Topic-search#uo-findbynotoriety) · [日本語](JA-UO-Topic-search#uo-findbynotoriety) · [한국어](KO-UO-Topic-search#uo-findbynotoriety)

<a name="uo-findbynotoriety-c-簽章"></a>
### C# 簽章

```csharp
int UO.FindByNotoriety(object? arg0, object? arg1);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30, object? arg31);
```

尋找具有指定惡名狀態之一的最接近的其他角色/NPC。當您需要先選擇敵人、盟友或觀察目標，然後再分別決定是攻擊還是跟隨它時，這很有用。

<a name="uo-findbynotoriety-參數"></a>
### 參數

- `distance` — 單元格中的水平半徑（含）：5 允許距離 0..5。距離為 max(abs(dx),abs(dy))，因此相鄰對角線也是 1。預設情況下或如果數字為負數，則採用UO.FindDistance()而非無限搜尋。 0 留下相同的 X/Y 單元。不是路線的長度；此參數不檢查障礙物和地板。
- `notoriety` — 與從伺服器接收的角色的關係狀態： 0 - 未知， 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 - 刀槍不入。數字表示一種狀態； ”5|6" 或數字數組 - 以上任何一個。這不是衣服或班級的顏色。負數（通常 -1), 0xFFFF、「any」、空字串或空數組分別停用此過濾器。沒有有效數字的無效字串找不到任何人。狀態的順序不設定優先順序。篩選 5 選擇敵人，而不是自動選擇任何人 NPC/怪物;實際值取決於伺服器。多個值組合為 OR： 數字 5， 線 ”5|6" 或數字/數字字串的平面數組。您可以混合平面數組和單獨的參數。值的順序不具有優先權。排除非數字標記；完全錯誤的遮罩不會找到任何內容。嵌套數組不是數字，會被視為錯誤元素而被忽略；不支援多維遮罩。
- `notoriety2` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety3` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety4` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety5` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety6` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety7` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety8` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety9` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety10` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety11` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety12` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety13` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety14` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety15` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety16` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety17` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety18` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety19` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety20` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety21` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety22` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety23` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety24` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety25` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety26` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety27` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety28` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety29` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety30` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。
- `notoriety31` - 可選的附加惡名面具；與惡名的形式相同。透過 OR 與先前的組合，不設定單獨的半徑、hue、Z 或優先權。

<a name="uo-findbynotoriety-傳回值"></a>
### 傳回值

int — serial 已選擇 mobile 或者 0，如果沒有合適的。這 ID，而不是 graphic/type，找到的物體數量或 true/false：使用 if （找到！= 0) { ... }, 找到 == true。成立 ID 可以轉移 UO.AddObject, UO.Attack 或者 UO.Follow，但是每個遊戲動作都是單獨調用的。

<a name="uo-findbynotoriety-行為"></a>
### 行為

- 搜尋僅讀取客戶端已下載的手機；已銷毀的記錄和 Ignore 被排除在外。呼叫本身不打開目標，不攻擊，不去目標，也不向伺服器請求遠端物件。
- 距離是幾何 max(abs(dx),abs(dy))，而不是路線長度。鄰近並不能保證沒有牆壁或可以到達另一層樓。返回時情況可能會改變。
- 生命、隱身和視線不會自動檢查。如果它們很重要，請將 GetMobiles 與 aliveOnly/visibleOnly 或您自己的支票一起使用。擁有敵方狀態的伺服器並不能使任何NPC符合資格。
- 不改變 FindItem、FindCount 或 GetFoundItems。這些欄位可能包含先前其他命令的結果：直接使用傳回的ID。
- 至少有兩個論點：距離、惡名。最大32：半徑和最大31掩模。對於更多值，請將平面數組作為一個參數傳遞。刪除過濾器：-1/any/0xFFFF/空字串或空數組。如果特定代碼彼此相鄰列出，則它們保留限制。
- 不包括self。符合UO.FindVertical()作為差值Z的限制；此指令中沒有參數maxZ。在相等的情況下，始終選擇最接近的一個 - 較小的一個serial。惡名之後的爭論仍是惡名，不是最近的，也不是body。

<a name="uo-findbynotoriety-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-findbynotoriety-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.FindByNotoriety(12, "5|6");
UO.Print("FindByNotoriety: " + Convert.ToString(result));
```

<a name="uo-findbynotoriety-1選擇最近的目標並儲存其名稱---直接腳本"></a>
#### 1。選擇最近的目標並儲存其名稱 - 直接腳本

**參數與執行流程：**

- 保存的對手可以稍後使用；這個例子不攻擊。即使目標在 X/Y 上很接近，當前 FindVertical 也適用。

```csharp
var found = UO.FindByNotoriety(12, "5|6");
if (Truth(found != 0))
{
    UO.AddObject("opponent", found);
    UO.Print("Selected: " + UO.GetName(found));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findbynotoriety-2數組中的狀態列表加上單獨的程式碼---腳本函數"></a>
#### 2。數組中的狀態列表加上單獨的程式碼 - 腳本函數

**參數與執行流程：**

- 允許包含敵人，單獨的6添加兇手。狀態是組合的，而不是按優先順序排序的。此範例請求對發現的活著的mobile進行攻擊；伺服器規則決定什麼是可接受的。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] allowed = new dynamic[checked((int)(0) + 1)];
    allowed[0] = 5;
    var found = UO.FindByNotoriety(8, allowed, 6);
    if (Truth(found != 0) && !(Truth(UO.IsDead(found))))
    {
        UO.Attack(found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findbynotoriety-3完整的等高搜尋功能-腳本類"></a>
#### 3。完整的等高搜尋功能-腳本類

**參數與執行流程：**

- radius — 單元格中 X/Y 的半徑。 FindVertical(0)需要相同的Z；這不是地板或牆壁檢查。函數傳回ID/0，最後儲存腳本其他部分的設定。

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
        var found = FindOpponentAtSameLevel(10);
        if (Truth(found != 0))
        {
            UO.AddObject("same_level", found);
        }

        return null;
    }

    dynamic FindOpponentAtSameLevel(dynamic radius)
    {
        var previous = UO.FindVertical();
        try
        {
            UO.FindVertical(0);
            return UO.FindByNotoriety(radius, "5|6");
        }
        finally
        {
            UO.FindVertical(previous);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findcount"></a>
## UO.FindCount

[Українська](UO-Topic-search#uo-findcount) · [Русский](RU-UO-Topic-search#uo-findcount) · [English](EN-UO-Topic-search#uo-findcount) · [Deutsch](DE-UO-Topic-search#uo-findcount) · [Français](FR-UO-Topic-search#uo-findcount) · [Italiano](IT-UO-Topic-search#uo-findcount) · [Español](ES-UO-Topic-search#uo-findcount) · [繁體中文](ZH-TW-UO-Topic-search#uo-findcount) · [日本語](JA-UO-Topic-search#uo-findcount) · [한국어](KO-UO-Topic-search#uo-findcount)

<a name="uo-findcount-c-簽章"></a>
### C# 簽章

```csharp
int UO.FindCount();
int UO.FindCount(object? arg0);
```

如果傳遞 ID，則讀取指定堆疊中 1 的數量。不帶參數的形式保留單獨的意義：上次搜尋的物件數。

<a name="uo-findcount-參數"></a>
### 參數

- `id` — Serial/ID 具體對象： int、十進制/十六進位字串或已建立的別名 self, backpack, lasttarget, lastobject 或姓名 AddObject。這不是 graphic/type。可選參數。傳送時 ID 讀取該特定項目的當前金額。 finditem 別名明確地選擇第一個搜尋結果。如果沒有參數，則傳回找到的物件的數量。

<a name="uo-findcount-傳回值"></a>
### 傳回值

int: FindCount(id) — 指定堆疊中的單元數量（數量）；常規單品給出 1、未知/已刪除項目、錯誤別名或手機給出 0. FindCount（） 沒有 ID — 上次搜尋中的物件數量：無論數量如何，一個堆疊都被視為一個物件。例如，每層三疊 20, 50 和 100: FindCount()=3, FindCount(ID 第二堆）=50, FindFullQuantity()=170.

<a name="uo-findcount-行為"></a>
### 行為

- FindCount(id)相當於讀取GetQuantity(id)，不會觸發搜索，也不會修改FindItem/FindCount()/FindFullQuantity/GetFoundItems。
- ID 表示特定項目的serial，而不是type。下次呼叫 FindCount(id) 時會反映數量的變化。移除物品中的數量為0；它不會自動搜尋另一個堆疊。
- 保留了不帶參數的原始相容性：FindCount() 計算物件。 FindQuantity() 讀取找到的一個堆疊，FindFullQuantity() 對上次搜尋的單位求和。
- 該數據屬於該腳本最後一次正常搜尋的數據。 FindType 與 1–5 參數、FindTypeEx、Count/CountEx/CountGround 替換結果。更改此快照不需要高級過濾字元命令。
- 沒有匹配項的新搜尋將清除 FindItem、FindCount 和 FindFullQuantity，並清除 GetFoundItems。單獨讀取結果不會觸發新的搜尋。

<a name="uo-findcount-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-findcount-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
UO.FindType(0x0EED, -1, "backpack");
var result = UO.FindCount();
UO.Print("FindCount: " + Convert.ToString(result));
```

<a name="uo-findcount-1透過-id-確定特定堆疊中的數量---直接腳本"></a>
#### 1。透過 ID 確定特定堆疊中的數量 - 直接腳本

**參數與執行流程：**

- id=0x40001234 是serial 堆疊的範例。將項目的 ID 替換為您的。
- 一堆50單位將返回50；單一項目 - 1；未知ID - 0。

```csharp
var amount = UO.FindCount("0x40001234");
UO.Print("Units: " + Convert.ToString(amount));
```

<a name="uo-findcount-2尋找一個項目並讀取其數量---腳本函數"></a>
#### 2。尋找一個項目並讀取其數量 - 腳本函數

**參數與執行流程：**

- FindType收到type金幣0x0EED，任意hue=-1，區域backpack並回傳serial。
- 回傳的serial項傳遞到FindCount。 type 0x0EED 本身無法在這裡傳輸。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var units = UO.FindCount(item);
        UO.Print(Convert.ToString(units));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findcount-3最後一個目標和保存的名稱中的數量是場景類"></a>
#### 3。最後一個目標和保存的名稱中的數量是場景類

**參數與執行流程：**

- lasttarget 必須表示一個物件。 AddObject 將此serial 儲存在名稱 selected_stack 下。
- FindCount 將名稱解析為 ID 並讀取金額。如果選擇了角色目標，則回傳0。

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
        var item = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(item)))
        {
            UO.AddObject("selected_stack", item);
            UO.Print(Convert.ToString(UO.FindCount("selected_stack")));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-findcount-4測量黃金搜尋結果---直接腳本"></a>
#### 4。測量黃金搜尋結果 - 直接腳本

**參數與執行流程：**

- type=0x0EED – 金；顏色=-1 — 任何hue； backpack - 僅背包的直接內容以此形式FindType。
- int — 找到的項目/字元數，0 沒有匹配項。一疊 1000 單位算一個物體。這不是單位的總和；而是單位的總和。它需要FindFullQuantity。

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindCount();
UO.Print(Convert.ToString(value));
```

<a name="uo-findcount-5比較項目和單位---腳本函數"></a>
#### 5。比較項目和單位 - 腳本函數

**參數與執行流程：**

- 所有四個讀取都屬於一次搜索，直到在其間調用另一次搜索。
- 例如兩疊50：物品=2，第一疊=50，所有單位=100；第一個ID包含一個堆疊的唯一ID。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findcount-6儲存結果直到下一次搜尋---腳本類"></a>
#### 6。儲存結果直到下一次搜尋 - 腳本類

**參數與執行流程：**

- 第一個type是金，第二個0x0F7A是一種單獨類型的試劑。新團隊改變了整體鏡頭。
- 保存的仍然是第一次搜尋的號碼。即使沒有匹配，第二個讀數也適用於試劑。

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindCount();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindCount()));
        return null;
    }
}
```

---

<a name="uo-finddistance"></a>
## UO.FindDistance

[Українська](UO-Topic-search#uo-finddistance) · [Русский](RU-UO-Topic-search#uo-finddistance) · [English](EN-UO-Topic-search#uo-finddistance) · [Deutsch](DE-UO-Topic-search#uo-finddistance) · [Français](FR-UO-Topic-search#uo-finddistance) · [Italiano](IT-UO-Topic-search#uo-finddistance) · [Español](ES-UO-Topic-search#uo-finddistance) · [繁體中文](ZH-TW-UO-Topic-search#uo-finddistance) · [日本語](JA-UO-Topic-search#uo-finddistance) · [한국어](KO-UO-Topic-search#uo-finddistance)

<a name="uo-finddistance-c-簽章"></a>
### C# 簽章

```csharp
int UO.FindDistance();
void UO.FindDistance(object? arg0);
```

讀取或修改預設水平搜尋半徑。

<a name="uo-finddistance-參數"></a>
### 參數

- `value` - 可選int。不帶爭論——閱讀；值——設定。值限制在0..255範圍內；負數變為0而非無限制。在新的運行時中：18；恢復的狀態可能包含不同的值。小數被截斷為零；數字字串 double/0x 也是可接受的。使用int來避免隱式轉換。

<a name="uo-finddistance-傳回值"></a>
### 傳回值

不含參數：int是目前限制（單元格中的距離），找不到ID、物件數量或bool。 0的意思是零極限，不是失敗。有值：void——無值；這不是 true/false 或舊設定。安裝後，讀取FindDistance()以找出儲存的值。

<a name="uo-finddistance-行為"></a>
### 行為

- 距離：距離客戶端範圍目前參考點的max(abs(dx),abs(dy))；對角線的正方形算 1。邊框已開啟。對於0，只有位於相同 X/Y 上的物件才適用。對於移動移動設備，距離會考慮步驟隊列的最終位置。
- 該設定儲存在目前腳本的執行時間；它的過程使用單一值。獨立的運行時有單獨的設定。讀取和寫入不會觸發搜尋、清除FindItem/FindCount/GetFoundItems、傳送封包、移動角色或載入遠端物件。
- FindTypeEx 和 FindTypesArrayEx 在地面搜尋時使用這些限制，但不在容器內搜尋。其餘過濾器是type、hue、Ignore 以及是否存在已載入物件。 FindAtCoord 忽略這兩個限制。在擴展命令中，明確距離/maxZ可以覆蓋設定；此類參數中的 -1 表示採用該設置，而不是將設定本身設為 -1。 FindList 在搜尋容器時也會過濾Z；指定的容器例外不適用於它。
- 在臨時搜尋之前，請儲存該值並將其恢復到Finally。安裝不會自動取消。最後可以正常完成並捕捉腳本錯誤；緊急停止不能用作清潔機制。

<a name="uo-finddistance-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-finddistance-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.FindDistance();
UO.Print("FindDistance: " + Convert.ToString(result));
```

<a name="uo-finddistance-1讀取設定和範圍限制---直接腳本"></a>
#### 1。讀取、設定和範圍限制 - 直接腳本

**參數與執行流程：**

- previous 儲存實際設定。 value:=5 設定正常限值； 1000 顯示255 的極限。 Print 將結果作為不帶參數的單獨呼叫讀取。終於恢復以前的樣子了。

```csharp
var previous = UO.FindDistance();
try
{
    UO.FindDistance(5);
    UO.Print(Convert.ToString(UO.FindDistance()));
    UO.FindDistance(1000);
    UO.Print(Convert.ToString(UO.FindDistance()));
}
finally
{
    UO.FindDistance(previous);
}
```

<a name="uo-finddistance-2臨時地面搜尋---腳本功能"></a>
#### 2。臨時地面搜尋 - 腳本功能

**參數與執行流程：**

- previous 保存呼叫程式碼的設定。 5僅改FindDistance；第二個限制不變。 0x0EED - 金色圖形，-1 - 任何 hue，Container=-1 - 世界，false - 無容器遞歸。 id - 一個serial； != 0 檢查可用性。 FindCount 計算整個物件/堆疊。最後恢復設置，而不是結果列表。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(5);
        var id = UO.FindTypeEx(0x0EED, -1, -1, false);
        if (Truth(id != 0))
        {
            UO.Print(Hex(id) + ":" + Convert.ToString(UO.FindCount()));
        }
        else
        {
            UO.Print("0");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-finddistance-3全功能countgroundinrange腳本類"></a>
#### 3。全功能CountGroundInRange——腳本類

**參數與執行流程：**

- CountGroundInRange(graphic,半徑,高度)儲存兩個限制，設定半徑=5和高度=10，找出graphic=0x0EED並回傳FindCount()。堆疊被視為一個物件。完整的函數在Main之後給出。最後，即使透過返回退出，也會恢復這兩個限制；搜尋結果仍然可用。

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
        var count = CountGroundInRange(0x0EED, 5, 10);
        UO.Print(Convert.ToString(count));
        return null;
    }

    dynamic CountGroundInRange(dynamic graphic, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypeEx(graphic, -1, -1, false);
            return UO.FindCount();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }
}
```

---

<a name="uo-findfullquantity"></a>
## UO.FindFullQuantity

[Українська](UO-Topic-search#uo-findfullquantity) · [Русский](RU-UO-Topic-search#uo-findfullquantity) · [English](EN-UO-Topic-search#uo-findfullquantity) · [Deutsch](DE-UO-Topic-search#uo-findfullquantity) · [Français](FR-UO-Topic-search#uo-findfullquantity) · [Italiano](IT-UO-Topic-search#uo-findfullquantity) · [Español](ES-UO-Topic-search#uo-findfullquantity) · [繁體中文](ZH-TW-UO-Topic-search#uo-findfullquantity) · [日本語](JA-UO-Topic-search#uo-findfullquantity) · [한국어](KO-UO-Topic-search#uo-findfullquantity)

<a name="uo-findfullquantity-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.FindFullQuantity();
```

讀取上次搜尋快照中的單元總數。

<a name="uo-findfullquantity-參數"></a>
### 參數

沒有參數。

<a name="uo-findfullquantity-傳回值"></a>
### 傳回值

int — 找到的項目的總和 max(1, 數量)；找到的每個字元都會加1。 0 沒有匹配項。兩堆50產生100，FindCount產生2。這是搜尋時的快照，而不是不斷更新的數量。

<a name="uo-findfullquantity-行為"></a>
### 行為

- 該數據屬於該腳本最後一次正常搜尋的數據。 FindType 與 1–5 參數、FindTypeEx、Count/CountEx/CountGround 替換結果。更改此快照不需要高級過濾字元命令。
- 沒有匹配項的新搜尋將清除 FindItem、FindCount 和 FindFullQuantity，並清除 GetFoundItems。單獨讀取結果不會觸發新的搜尋。

<a name="uo-findfullquantity-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-findfullquantity-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindFullQuantity();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findfullquantity-1測量黃金搜尋結果---直接腳本"></a>
#### 1。測量黃金搜尋結果 - 直接腳本

**參數與執行流程：**

- type=0x0EED – 金；顏色=-1 — 任何hue； backpack - 僅背包的直接內容以此形式FindType。
- int — 找到的項目的總和 max(1, 數量)；找到的每個字元都會加1。 0 沒有匹配項。兩堆50產生100，FindCount產生2。這是搜尋時的快照，而不是不斷更新的數量。

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindFullQuantity();
UO.Print(Convert.ToString(value));
```

<a name="uo-findfullquantity-2比較項目和單位---腳本函數"></a>
#### 2。比較項目和單位 - 腳本函數

**參數與執行流程：**

- 所有四個讀取都屬於一次搜索，直到在其間調用另一次搜索。
- 例如兩疊50：物品=2，第一疊=50，所有單位=100；第一個ID包含一個堆疊的唯一ID。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findfullquantity-3儲存結果直到下一次搜尋---腳本類"></a>
#### 3。儲存結果直到下一次搜尋 - 腳本類

**參數與執行流程：**

- 第一個type是金，第二個0x0F7A是一種單獨類型的試劑。新團隊改變了整體鏡頭。
- 保存的仍然是第一次搜尋的號碼。即使沒有匹配，第二個讀數也適用於試劑。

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindFullQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindFullQuantity()));
        return null;
    }
}
```

---

<a name="uo-finditem"></a>
## UO.FindItem

[Українська](UO-Topic-search#uo-finditem) · [Русский](RU-UO-Topic-search#uo-finditem) · [English](EN-UO-Topic-search#uo-finditem) · [Deutsch](DE-UO-Topic-search#uo-finditem) · [Français](FR-UO-Topic-search#uo-finditem) · [Italiano](IT-UO-Topic-search#uo-finditem) · [Español](ES-UO-Topic-search#uo-finditem) · [繁體中文](ZH-TW-UO-Topic-search#uo-finditem) · [日本語](JA-UO-Topic-search#uo-finditem) · [한국어](KO-UO-Topic-search#uo-finditem)

<a name="uo-finditem-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.FindItem();
```

讀取上次常規搜尋的第一個結果的serial。

<a name="uo-finditem-參數"></a>
### 參數

沒有參數。

<a name="uo-finditem-傳回值"></a>
### 傳回值

第一個找到的物件的int - serial/ID，如果沒有結果則0。這是數字 serial，而 FindType 傳回十六進位字串或空字串。不返回type。

<a name="uo-finditem-行為"></a>
### 行為

- 該數據屬於該腳本最後一次正常搜尋的數據。 FindType 與 1–5 參數、FindTypeEx、Count/CountEx/CountGround 替換結果。更改此快照不需要高級過濾字元命令。
- 沒有匹配項的新搜尋將清除 FindItem、FindCount 和 FindFullQuantity，並清除 GetFoundItems。單獨讀取結果不會觸發新的搜尋。

<a name="uo-finditem-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-finditem-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindItem();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-finditem-1測量黃金搜尋結果---直接腳本"></a>
#### 1。測量黃金搜尋結果 - 直接腳本

**參數與執行流程：**

- type=0x0EED – 金；顏色=-1 — 任何hue； backpack - 僅背包的直接內容以此形式FindType。
- 第一個找到的物件的int - serial/ID，如果沒有結果則0。這是數字 serial，而 FindType 傳回十六進位字串或空字串。不返回type。

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindItem();
UO.Print(Convert.ToString(value));
```

<a name="uo-finditem-2比較項目和單位---腳本函數"></a>
#### 2。比較項目和單位 - 腳本函數

**參數與執行流程：**

- 所有四個讀取都屬於一次搜索，直到在其間調用另一次搜索。
- 例如兩疊50：物品=2，第一疊=50，所有單位=100；第一個ID包含一個堆疊的唯一ID。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-finditem-3儲存結果直到下一次搜尋---腳本類"></a>
#### 3。儲存結果直到下一次搜尋 - 腳本類

**參數與執行流程：**

- 第一個type是金，第二個0x0F7A是一種單獨類型的試劑。新團隊改變了整體鏡頭。
- 保存的仍然是第一次搜尋的號碼。即使沒有匹配，第二個讀數也適用於試劑。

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindItem();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindItem()));
        return null;
    }
}
```

---

<a name="uo-findlist"></a>
## UO.FindList

[Українська](UO-Topic-search#uo-findlist) · [Русский](RU-UO-Topic-search#uo-findlist) · [English](EN-UO-Topic-search#uo-findlist) · [Deutsch](DE-UO-Topic-search#uo-findlist) · [Français](FR-UO-Topic-search#uo-findlist) · [Italiano](IT-UO-Topic-search#uo-findlist) · [Español](ES-UO-Topic-search#uo-findlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-findlist) · [日本語](JA-UO-Topic-search#uo-findlist) · [한국어](KO-UO-Topic-search#uo-findlist)

<a name="uo-findlist-c-簽章"></a>
### C# 簽章

```csharp
string UO.FindList(object? arg0);
string UO.FindList(object? arg0, object? arg1);
string UO.FindList(object? arg0, object? arg1, object? arg2);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

跨多個type/hue搜尋下載的項目或手機。以字串形式傳回第一個 serial 並儲存 FindItem、FindCount 和 GetFoundItems 的整個排序結果。

<a name="uo-findlist-參數"></a>
### 參數

- `list` — 非空集合AddFindList的名稱；或數字 type 的平面數組；或由 |、逗號、分號或空格分隔的型別字串，例如「0x0EED|0x0F7A」。数组/字符串类型使用任何hue。不支援數組內的 [type,hue] 對；對於hue，建立一個命名集。条目的顺序决定了优先级。該項目的圖形/type是bodymobile而不是serial。通常為int0..65535，包括0x0EED; -1或0xFFFF表示搜尋時任意type。為每個條目提供一個值。透過單獨的呼叫添加多種類型。
- `container` — 預設 -1：根容器為角色的物品（包括嵌套的袋子和裝備）。 “my”=-1。 ground、「ground」、UO.Ground()、數字0或1選擇世界：地面和行動裝置上的物品，self除外。容器的「backpack」或serial >1 僅搜尋直接內容，不進行遞迴。物件別名解析為serial；錯誤的別名可能會給出0，因此請提前使用GetSerial進行檢查。
- `distance` — 非負單元格半徑 max(abs(dx),abs(dy))；對角線 - 一個單元格。適用於搜尋ground；容器的直接內容物不受距離限制。預設情況下，如果參數為負，則採用 UO.FindDistance()。 0 - 相同的X/Y。
- `notoriety` — 預設 - 1，任何代碼。單一數字、字串「5|6」或平面數字陣列指定允許的手機代碼；使用此過濾器，項目將被排除。代碼：0未知，1無辜，2盟友，3灰色，4罪犯，5敵人，6兇手，7伺服器確定關係的含義無敵伺服器。沒有特定程式碼的空遮罩/any/-1不進行限制。當混合通配符和代碼時，特定代碼仍然是一個限制。有效標記旁邊的非數字標記將被忽略；僅包含錯誤標記的遮罩找不到任何內容。
- `nearest` — 預設false。 false/0：先列出條目優先級，然後是較低優先級serial。 true/1：距離優先，然後錄製優先級，然後serial。這是一個命令，而不是額外的過濾器。
- `maxZ` — Z 與字元之間可接受的絕對差異（包括邊界值）。預設或負參數是UO.FindVertical()； 0 只允許相同的Z。對於顯式的serial容器>1，取已加載容器的Z（如果沒有，則取Z東西）；對於其他模式 - Z 候選。阿甘中某個物體的座標並不是世界的高度。
- `includeIgnored` — 預設情況下 false：排除此運行時的 Ignore 中的 serial。 true/1 僅包含在本次搜尋中，不清除 Ignore。

<a name="uo-findlist-傳回值"></a>
### 傳回值

string：第一个结果的十六进制-serial（例如“0x40000011”）或空字符串“”（如果没有匹配项）。这是ID，不是type，数量而不是bool：检查结果！ =“”，而不是結果==true。對於普通的非空查詢，FindItem儲存相同的ID數字，FindCount() - 不同物件的數量，GetFoundItems() - 其數字serial的陣列。

<a name="uo-findlist-行為"></a>
### 行為

- 1 到 7 位置參數；你只能跳過尾巴。若要指定 maxZ，請明確傳遞前面的參數。搜尋是基於本機載入狀態同步的：不開啟容器、不載入內容、不檢查視線/可用性、不攻擊。
- 每個物件都被包含一次，即使它符合多個規則。它的優先順序是第一個匹配的條目。未知名稱嘗試被解析為類型字串；不可讀的type/hue會導致轉換錯誤。
- 非空查詢會在選擇前清除之前的FindItem/FindCount/GetFoundItems；沒有匹配項留下空結果。例外：空數組或空字串列表在搜尋之前返回“”並保留先前的結果。在此類呼叫之後，不要將 FindCount 算作新結果。
- 更改 AddFindList/ClearFindList/DeleteFindList 的定義不會更改已找到的集合。此運行時中的其他搜尋替換了FindItem和整個數組，因此在嵌套搜尋之前保存GetFoundItems。
- 定义处于给定脚本运行时的状态。獨立的其他運行時有自己的一套；關閉IDE視窗不會清除這些規則。這不是設定檔或全域遊戲物件列表。
- AddFindList 將條目追加到最後；重複的內容不會被刪除。若要重新配置您的套件，請先呼叫 ClearFindList(“name”)。更改定義不會清除已收到的FindItem/FindCount/GetFoundItems。
- 此記錄儲存文字欄位。數位文字0x0EED儲存為“3821”，字串“0x0EED”儲存為“0x0EED”。搜尋將兩個選項轉換為數字，DeleteFindList 比較儲存的文字。新增和刪除時使用相同的形式。
- FindList 中的未知名稱不是空的註冊集：引擎嘗試將其解析為數字類型清單。非數字名稱會導致轉換錯誤。刪除最後一個條目後，在搜尋該名稱之前建立新集。

<a name="uo-findlist-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-findlist-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.FindList(new[] { 0x0EED }, "backpack");
UO.Print("FindList: " + Convert.ToString(result));
```

<a name="uo-findlist-1按優先順序選擇資源並傳輸一個堆疊---直接腳本"></a>
#### 1。按優先順序選擇資源並傳輸一個堆疊 - 直接腳本

**參數與執行流程：**

- 在false，即使距離更遠，黃金也優先於第二type。半徑2和maxZ=5限制了候選者；他們不保證拿起該東西的權利。
- 這是一個真實的遊戲動作：僅傳輸找到的第一個物件。結果MoveItem並不表示伺服器已經確認了整個動作。

```csharp
BuildLoot();
var item = UO.FindList("loot", "ground", 2, -1, false, 5);
if (Truth(item == ""))
{
    return null;
}
var accepted = UO.MoveItem(item, 0, "backpack");
if (Truth(accepted == 0))
{
    UO.Print("Move was not accepted");
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findlist-2保存兩個臭名昭著的最近的mobile---腳本函數"></a>
#### 2。保存兩個臭名昭著的最近的mobile - 腳本函數

**參數與執行流程：**

- 七個參數：兩個body，世界，半徑12，代碼5或6，最接近的在前，差值Z不大於10，忽略排除。只有選擇和保存；攻擊腳本必須單獨檢查合適的條件。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.FindList("0x0190|0x0191", "ground", 12, "5|6", true, 10, false);
    if (Truth(target != ""))
    {
        UO.AddObject("candidate", target);
        UO.Print("Candidate: " + UO.GetName(target));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findlist-3從陣列中計算多種類型的股票---腳本類"></a>
#### 3。從陣列中計算多種類型的股票 - 腳本類

**參數與執行流程：**

- 宣告變數類型[1]會在此引擎中建立索引0和1。兩種類型的單位是相加的，而不是堆疊的數量。 backpack僅限於直接內容；這裡不包括插入式袋子。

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
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0EED;
        types[1] = 0x0F7A;
        var first = UO.FindList(types, "backpack");
        var total = 0;
        if (Truth(first != ""))
        {
            var items = UO.GetFoundItems();
            foreach (var item in items)
            {
                total += UO.FindCount(item);
            }
        }

        if (Truth(total < 100))
        {
            UO.Print("Stock below limit: " + Convert.ToString(total));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findman"></a>
## UO.FindMan

[Українська](UO-Topic-search#uo-findman) · [Русский](RU-UO-Topic-search#uo-findman) · [English](EN-UO-Topic-search#uo-findman) · [Deutsch](DE-UO-Topic-search#uo-findman) · [Français](FR-UO-Topic-search#uo-findman) · [Italiano](IT-UO-Topic-search#uo-findman) · [Español](ES-UO-Topic-search#uo-findman) · [繁體中文](ZH-TW-UO-Topic-search#uo-findman) · [日本語](JA-UO-Topic-search#uo-findman) · [한국어](KO-UO-Topic-search#uo-findman)

<a name="uo-findman-c-簽章"></a>
### C# 簽章

```csharp
void UO.FindMan();
dynamic UO.FindMan(object? arg0);
dynamic UO.FindMan(object? arg0, object? arg1);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

根據知名度、距離、身高、身材和 hue 找一個 serial。用於預先選擇目標而不自動攻擊。

<a name="uo-findman-參數"></a>
### 參數

- `notoriety` — 與從伺服器接收的角色的關係狀態： 0 - 未知， 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 - 刀槍不入。數字表示一種狀態； ”5|6" 或數字數組 - 以上任何一個。這不是衣服或班級的顏色。負數（通常 -1), 0xFFFF、「any」、空字串或空數組分別停用此過濾器。沒有有效數字的無效字串找不到任何人。狀態的順序不設定優先順序。篩選 5 選擇敵人，而不是自動選擇任何人 NPC/怪物;實際值取決於伺服器。
- `distance` — 單元格中的水平半徑（含）：5 允許距離 0..5。距離為 max(abs(dx),abs(dy))，因此相鄰對角線也是 1。預設情況下或如果數字為負數，則採用UO.FindDistance()而非無限搜尋。 0 留下相同的 X/Y 單元。不是路線的長度；此參數不檢查障礙物和地板。
- `nearest` - 預設為true/1 - 最接近，距離相等，較小的serial； false/0 - 客戶列表中的第一個，而不是最遠的。
- `maxZ` — 最大絕對值（目標的 Z - 自己角色的 Z），包含在內，以世界 Z 單位表示。這不是樓層數或 X/Y 單元格數。 maxZ=4 與 Z 玩家10 允許 Z 目標 6..14；0 要求高度完全相同。預設情況下/對於負數，採用UO.FindVertical()。在樓梯上，相等的 Z 可以消除所需的目標。即使 Z 值有很小的差異也不能證明地板的可及性。
- `body` - 角色身體的圖形/NPC，而不是特定角色的ID，也不是所穿盔甲的type。數字、十六進位字串、字串「0x0190|0x0191」或數字陣列。 0x0190 (400) - 人類男性； 0x0191 (401) - 女性人類。面具將兩個身體結合在一起。此清單不會自動包含其他種族、幽靈或變形；標準圖形體類型表。負數（預設為 -1）、0xFFFF、「任意」、空字串或單獨的空數組 - 任何主體。沒有有效數字的未知文字會產生空結果。
- `color` — mobile 本身的色調：int 或數字/十六進位字串。負數（預設為-1）和0xFFFF - 任何hue； 0 恰好是 hue 0，而不是任何值。不是惡名昭彰的顏色或衣服的顏色。此參數不檢查所配戴物品的顏色。
- `includeSelf` - true/1 允許 self 受到其他過濾器的約束； false/0 預設排除。 Ignore也適用於self。

<a name="uo-findman-傳回值"></a>
### 傳回值

int serial，或0 無結果。檢查id != 0;它不是bool，也不是數量。不改變FindItem/FindCount/GetFoundItems，也不發動攻擊。

<a name="uo-findman-行為"></a>
### 行為

- 本地搜尋：僅限已下載的手機。考虑Ignore； self 被排除在外，支持它的命令中显式的 includeSelf=true 除外。容器和物品不是移動設備。
- 這些條件一起適用 (AND)。 body/恶名内的有效替代方案通过OR组合。搜尋不會改變 FindItem、FindCount 和 GetFoundItems。
- 在 body/notoriety 中，具有有效数字的掩码恰好使用这些：“any|5”仍然将其限制为值5。有效数字旁边的空白/无效元素将被忽略。如果沒有限制，則單獨傳遞-1。不要将此规则应用于classMask：未知类名拒绝整个列表。
- 團隊不會打開世界區域，不會跑向球門，也不檢查路線的通行性。在選擇和伺服器處理之間，世界的狀態可能會發生變化。
- true和1的傳輸對於標誌來說是等效的，false和0也是如此。其他非零數也轉換為true，但8/9不是單獨的模式；使用透明true/false。
- 確切的順序：知名度、距離、最近、maxZ、body、顏色、includeSelf。與AttackNearest和GetMobiles不同。
- 沒有參數 classMask、aliveOnly 或 visibleOnly。如有必要，單獨檢查找到的ID；要在所有活的/可見的中進行選擇，請使用GetMobiles，以便最接近的死者不會遮擋其他人。

<a name="uo-findman-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-findman-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.FindMan(2, 12);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findman-1尋找並儲存最接近的盟友---直接腳本"></a>
#### 1。尋找並儲存最接近的盟友 - 直接腳本

**參數與執行流程：**

- 2 - 盟友，12 - 半徑。其餘：nearest=true，maxZ=FindVertical()，任何body/hue，self除外。隊伍只拯救目標，不攻擊。

```csharp
var ally = UO.FindMan(2, 12);
if (Truth(ally == 0))
{
    return null;
}
UO.AddObject("ally_nearby", ally);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findman-2在進一步操作之前指定每個條件---腳本函數"></a>
#### 2。在進一步操作之前指定每個條件 - 腳本函數

**參數與執行流程：**

- IsDead 檢查是單獨進行的。 body指定主體；bodyHue=-1不限於hue。該團隊不按服裝分類。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = 5;
    var radius = 8;
    dynamic nearest = true;
    var height = 4;
    var bodies = "0x0190|0x0191";
    var bodyHue = -1;
    dynamic includeMe = false;
    var enemy = UO.FindMan(status, radius, nearest, height, bodies, bodyHue, includeMe);
    if (Truth(enemy != 0))
    {
        if (Truth(UO.IsDead(enemy) == 0))
        {
            UO.Attack(enemy);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findman-3尋找第一個具有特定-hue-的-mobile---腳本類"></a>
#### 3。尋找第一個具有特定 hue 的 mobile - 腳本類

**參數與執行流程：**

- 第一個 -1 禁用惡名，第二個 -1 禁用 body。第三個位置的false關閉排序；最後一個false排除了self。不檢查衣服的色調。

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
        var chosenHue = 0x0455;
        var mobile = UO.FindMan(-1, 10, false, 8, -1, chosenHue, false);
        if (Truth(mobile == 0))
        {
            return null;
        }

        UO.AddObject("body_hue_match", mobile);
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findmobile"></a>
## UO.FindMobile

[Українська](UO-Topic-search#uo-findmobile) · [Русский](RU-UO-Topic-search#uo-findmobile) · [English](EN-UO-Topic-search#uo-findmobile) · [Deutsch](DE-UO-Topic-search#uo-findmobile) · [Français](FR-UO-Topic-search#uo-findmobile) · [Italiano](IT-UO-Topic-search#uo-findmobile) · [Español](ES-UO-Topic-search#uo-findmobile) · [繁體中文](ZH-TW-UO-Topic-search#uo-findmobile) · [日本語](JA-UO-Topic-search#uo-findmobile) · [한국어](KO-UO-Topic-search#uo-findmobile)

<a name="uo-findmobile-c-簽章"></a>
### C# 簽章

```csharp
int UO.FindMobile();
int UO.FindMobile(object? arg0);
int UO.FindMobile(object? arg0, object? arg1);
int UO.FindMobile(object? arg0, object? arg1, object? arg2);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

使用聯合字串過濾器尋找一個最接近的載入角色/生物。球員本人被排除在外。

<a name="uo-findmobile-參數"></a>
### 參數

- `stateFilter` — 通常全部/活著/死亡；選修的。實作中的所有參數都是過濾字串，因此可以在一個參數中組合多個單字。
- `rangeFilter` - 通常為全部/近（0..4）/中（5..9）/遠（從10到總半徑）。此位置不接受數字半徑；總體限制透過UO.FindDistance(value)變化。
- `verticalFilter` - 全部/上方/下方。上方：candidate.Z > self.Z，下方：candidate.Z < self.Z。這不是下限或 Z 數值公差。
- `directionOrKind` — 具有四個參數的形式的第四個位置：全部、北/南/東/西或人類/NPC/生物。可以是複合字串。
- `directionFilter` — 具有五個參數的形式的第四個位置：全部或比較 X/Y 北/南/東/西。這是相對於self的位置，而不是視圖的方向。
- `kindFilter` - 第五位置：所有/人類/NPC/生物。人類包括男性和女性身體：0x0190 - 男性人類，0x0191 - 女性人類，以及標準的精靈/石像鬼和鬼魂身體。完整列表：人類。 npc - IsNpc 和人類；暴民 - IsNpc 而非人類。不接受「怪物」和「女性」等字眼。

<a name="uo-findmobile-傳回值"></a>
### 傳回值

int：mobile 中的一個serial，或0（如果沒有匹配項）。它不是一個數量，不是一個數組，不是type也不是bool。 Checkfound!=0表示結果存在；比較發現 == true 在 C# 中無效：int 無法與 bool 比較。

<a name="uo-findmobile-行為"></a>
### 行為

- 適用於 UO.FindMobile：0 到 5 參數。缺少的尾部參數就是全部。每個參數可以包含一個單字或多個單詞，以空格、製表符、逗號、分號、| 分隔。或+。所有條件透過AND組合；符號|這裡的意思不是OR。
- 搜尋僅查看下載的手機，排除 self 並將距離限制為 max(1, UO.FindDistance())。根據規則max(abs(dx),abs(dy))測量距離；對角線的正方形算 1。對於移動物體，距離可以考慮步數隊列，X/Y/Z比較讀取目前座標。
- 從合適的中選擇最接近的；等距離時 - 較小的serial。傳回 int serial 或 0 而非 true/false、計數或陣列。
- UO.FindMobile 不改變 FindItem/FindCount/GetFoundItems，不適用 Ignore 和 UO.FindVertical，且不檢查能見度、通過性或視線。它不會移動、定位或載入遠端物件。
- 數字半徑/Z/方向、單字 Monster、東北、西北、東南、西南不是過濾器。檢查候選詞時，未知單字會導致錯誤；若無候選人，本節可不執行。對於對角線區域，結合東北等；對於數值驗證，請使用找到的物件的屬性或UO.GetMobiles()。

<a name="uo-findmobile-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-findmobile-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.FindMobile("all", "all", "above");
UO.Print("FindMobile: " + Convert.ToString(result));
```

<a name="uo-findmobile-1搜尋並檢查結果-直接腳本"></a>
#### 1。搜尋並檢查結果-直接腳本

**參數與執行流程：**

- 通過全部、全部、上方：物件的高度嚴格大於角色的 Z。等於 Z 不合適。
- 0 在讀取屬性之前處理。 Print 顯示ID、姓名和身高；沒有觸發任何遊戲動作。

```csharp
var found = UO.FindMobile("all", "all", "above");
if (Truth(found == 0))
{
    UO.Print("No matching mobile");
    return null;
}
UO.Print("ID: " + Convert.ToString(found) + " | Name: " + UO.GetName(found));
UO.Print("Z: " + Convert.ToString(UO.GetZ(found)) + " | Self Z: " + Convert.ToString(UO.GetZ("self")));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findmobile-2條件與時間半徑的組合---腳本函數"></a>
#### 2。條件與時間半徑的組合 - 腳本函數

**參數與執行流程：**

- 18－外在極限；活著的、附近的、所有的、所有的，暴徒設定了合作條件。近的範圍仍是4，中的範圍是5..9，遠的範圍是10。
- 最後在正常完成或處理錯誤時傳回先前的半徑。該腳本不會擴展世界載入。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(18);
        var found = UO.FindMobile("alive", "near", "all", "all", "mob");
        if (Truth(found != 0))
        {
            UO.Print("Match: " + Convert.ToString(found));
            UO.Print("Distance: " + Convert.ToString(UO.GetDistance(found)));
        }
        else
        {
            UO.Print("No match in the loaded area");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findmobile-3复合过滤器的完整功能---脚本类"></a>
#### 3。复合过滤器的完整功能 - 脚本类

**參數與執行流程：**

- 字串“north east”被傳遞給助手。這些是一個請求的多個條件，而不是針對不同目標的連續搜尋。
- FindAndDescribe 被完整聲明。它返回ID/0，而不更改目標或角色。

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
        var id = FindAndDescribe("north east");
        UO.Print("Returned ID: " + Convert.ToString(id));
        return null;
    }

    dynamic FindAndDescribe(dynamic filters)
    {
        var id = UO.FindMobile(filters);
        if (Truth(id == 0))
        {
            UO.Print("Nothing matched: " + filters);
            return 0;
        }

        UO.Print(UO.GetName(id) + " | " + Convert.ToString(id));
        return id;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-findmobile-4找到該生物並分別檢查確切的距離---直接腳本"></a>
#### 4。找到該生物並分別檢查確切的距離 - 直接腳本

**參數與執行流程：**

- live/all/all/all/mob - 五個支援的位置。在獲得最接近的結果後檢查距離2。
- 這樣的腳本不會檢查生物的路徑，也不會開始移動。

```csharp
var found = UO.FindMobile("alive", "all", "all", "all", "mob");
if (Truth(found == 0))
{
    UO.Print("No loaded creature");
    return null;
}
if (Truth(UO.GetDistance(found) <= 2))
{
    UO.Print("Creature within two tiles: " + Convert.ToString(found));
}
else
{
    UO.Print("Nearest creature is farther away");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-findnotoriety"></a>
## UO.FindNotoriety

[Українська](UO-Topic-search#uo-findnotoriety) · [Русский](RU-UO-Topic-search#uo-findnotoriety) · [English](EN-UO-Topic-search#uo-findnotoriety) · [Deutsch](DE-UO-Topic-search#uo-findnotoriety) · [Français](FR-UO-Topic-search#uo-findnotoriety) · [Italiano](IT-UO-Topic-search#uo-findnotoriety) · [Español](ES-UO-Topic-search#uo-findnotoriety) · [繁體中文](ZH-TW-UO-Topic-search#uo-findnotoriety) · [日本語](JA-UO-Topic-search#uo-findnotoriety) · [한국어](KO-UO-Topic-search#uo-findnotoriety)

<a name="uo-findnotoriety-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.FindNotoriety(object? arg0, object? arg1);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

尋找另一個mobile一一body/type和允許的惡名。適合當你需要某種性格和正確態度的時候；高級形狀允許您約束半徑、高度和 hue。這只是一個物件選擇，而不是攻擊。

<a name="uo-findnotoriety-參數"></a>
### 參數

- `type` — 一個主體數字 graphic 或十六進位字串；不是磨損物品的serial，不是type，也不是陣列。 0x0190 (400) - 男性人類，0x0191 (401) - 女性人類；這些是不同精確度的過濾器。兩個body需要單獨呼叫或帶有遮罩的GetMobiles。 -1 或 0xFFFF - 任何物品。
- `notoriety` — 與從伺服器接收的角色的關係狀態： 0 - 未知， 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 - 刀槍不入。數字表示一種狀態； ”5|6" 或數字數組 - 以上任何一個。這不是衣服或班級的顏色。負數（通常 -1), 0xFFFF、「any」、空字串或空數組分別停用此過濾器。沒有有效數字的無效字串找不到任何人。狀態的順序不設定優先順序。篩選 5 選擇敵人，而不是自動選擇任何人 NPC/怪物;實際值取決於伺服器。多個值組合為 OR： 數字 5， 線 ”5|6" 或數字/數字字串的平面數組。您可以混合平面數組和單個參數。值的順序不具有優先權。非數字標記被排除；完全錯誤的掩碼不會找到任何內容。嵌套數組不是數字，會被視為錯誤元素而被忽略；不支援多維掩碼。雙參數數字形式的特徵：只有負碼會禁用過濾器，數字 0xFFFF 被認為是文字代碼，通常找不到任何人。
- `distance` — 單元格中的水平半徑（含）：5 允許距離 0..5。距離為 max(abs(dx),abs(dy))，因此相鄰對角線也是 1。預設情況下或如果數字為負數，則採用UO.FindDistance()而非無限搜尋。 0 留下相同的 X/Y 單元。不是路線的長度；此參數不檢查障礙物和地板。
- `nearest` - false/0 預設：世界枚舉順序中的第一個匹配，不保證最接近或更小的ID。 true/1：最接近，若相等，則較小serial。
- `maxZ` — 最大絕對值（目標的 Z - 自己角色的 Z），包含在內，以世界 Z 單位表示。這不是樓層數或 X/Y 單元格數。 maxZ=4 與 Z 玩家10 允許 Z 目標 6..14；0 要求高度完全相同。預設情況下/對於負數，採用UO.FindVertical()。在樓梯上，相等的 Z 可以消除所需的目標。即使 Z 值有很小的差異也不能證明地板的可及性。
- `color` — mobile 本身的色調：int 或數字/十六進位字串。負數（預設為-1）和0xFFFF - 任何hue； 0 恰好是 hue 0，而不是任何值。不是惡名昭彰的顏色或衣服的顏色。此參數不檢查所配戴物品的顏色。
- `container` - 預設情況下不存在：世界。當指定時，ground/"ground"/UO.Ground()、數字0/1和-1/"my"在此特定命令中可接受作為兼容的世界名稱。顯式 serial 容器或“backpack”返回 0：容器內沒有移動設備。不添加搜尋東西。

<a name="uo-findnotoriety-傳回值"></a>
### 傳回值

int — serial 已選擇 mobile 或者 0，如果沒有合適的。這 ID，而不是 graphic/type，找到的物體數量或 true/false：使用 if （找到！= 0) { ... }, 找到 == true。成立 ID 可以轉移 UO.AddObject, UO.Attack 或者 UO.Follow，但是每個遊戲動作都是單獨調用的。

<a name="uo-findnotoriety-行為"></a>
### 行為

- 搜尋僅讀取客戶端已下載的手機；已銷毀的記錄和 Ignore 被排除在外。呼叫本身不打開目標，不攻擊，不去目標，也不向伺服器請求遠端物件。
- 距離是幾何 max(abs(dx),abs(dy))，而不是路線長度。鄰近並不能保證沒有牆壁或可以到達另一層樓。返回時情況可能會改變。
- 生命、隱身和視線不會自動檢查。如果它們很重要，請將 GetMobiles 與 aliveOnly/visibleOnly 或您自己的支票一起使用。擁有敵方狀態的伺服器並不能使任何NPC符合資格。
- 從2到7爭論。要傳輸maxZ，您需要指定之前的距離和最近的距離。對於此指令中的多個惡名，請在第二個參數中使用單一遮罩「5|6」或平面數組；第三個參數是距離，而不是第二個狀態。
- 形式上的一個重要區別：兩個帶有 NUMERIC 臭名昭著的參數調用bridge.FindNotoriety，丟棄舊的FindItem/FindCount/GetFoundItems並記錄所有匹配。兩個 STRING/ARARY 參數以及任何帶有 3..7 參數的形式，僅傳回 ID，保留相同的 Find* 欄位。不要將 FindCount 視為擴充查詢的結果。
- 所有形式均排除self和Ignore，使用极限Z；实时/可见过滤器且无视线。沒有匹配項回傳0。不可读的type/距离/maxZ/颜色会导致转换错误。

<a name="uo-findnotoriety-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-findnotoriety-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.FindNotoriety(0x0190, 5);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findnotoriety-1計算具有敵人聲望的男性和女性---直接腳本"></a>
#### 1。計算具有敵人聲望的男性和女性 - 直接腳本

**參數與執行流程：**

- 0x0190（400）是男性人體，0x0191（401）是女性人體。 5 - 敵人。每個呼叫接收一個body；此位置不支援字串 0x0190|0x0191。使用當前的FindDistance/FindVertical。
- 第二次呼叫後，FindItem/FindCount/GetFoundItems僅指女性身體；第一個數量儲存在menCount中。回歸的男/女是第一個serial或0，而不是數字。具有此類機構的NPC也可以包含在結果中；鬼族和其他種族不屬於這兩個body。

```csharp
var man = UO.FindNotoriety(0x0190, 5);
var menCount = UO.FindCount();
var woman = UO.FindNotoriety(0x0191, 5);
var womenCount = UO.FindCount();
UO.Print("Male humans: " + Convert.ToString(menCount));
UO.Print("Female humans: " + Convert.ToString(womenCount));
UO.Print("Total humans: " + Convert.ToString(menCount + womenCount));
```

<a name="uo-findnotoriety-2兩個高度限制狀態中最接近的一個---腳本函數"></a>
#### 2。兩個高度限制狀態中最接近的一個 - 腳本函數

**參數與執行流程：**

- -第一個參數中的1 — 任何主體; -第六個1 - 任何hue。 ground - 和平。 FindCount 自此表格以來尚未更新；使用發現。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindNotoriety(-1, "5|6", 12, true, 4, -1, "ground");
    if (Truth(found != 0))
    {
        UO.AddObject("near_enemy", found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findnotoriety-3第二個參數中的狀態數組---場景類"></a>
#### 3。第二個參數中的狀態數組 - 場景類

**參數與執行流程：**

- 該數組包含兩個代碼。缺少尾部參數意味著當前半徑/Z，最近=false，以及任何hue。這不是條目 UO.FindNotoriety(type,5,6)：6 將是半徑。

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
        dynamic[] allowed = new dynamic[checked((int)(1) + 1)];
        allowed[0] = 5;
        allowed[1] = 6;
        var found = UO.FindNotoriety(0x0191, allowed);
        if (Truth(found != 0))
        {
            UO.AddObject("allowed_mobile", found);
            UO.Print("Selected ID: " + Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findquantity"></a>
## UO.FindQuantity

[Українська](UO-Topic-search#uo-findquantity) · [Русский](RU-UO-Topic-search#uo-findquantity) · [English](EN-UO-Topic-search#uo-findquantity) · [Deutsch](DE-UO-Topic-search#uo-findquantity) · [Français](FR-UO-Topic-search#uo-findquantity) · [Italiano](IT-UO-Topic-search#uo-findquantity) · [Español](ES-UO-Topic-search#uo-findquantity) · [繁體中文](ZH-TW-UO-Topic-search#uo-findquantity) · [日本語](JA-UO-Topic-search#uo-findquantity) · [한국어](KO-UO-Topic-search#uo-findquantity)

<a name="uo-findquantity-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.FindQuantity();
```

讀取第一個搜尋結果中的目前數量。

<a name="uo-findquantity-參數"></a>
### 參數

沒有參數。

<a name="uo-findquantity-傳回值"></a>
### 傳回值

int - serial FindItem、1（對於現有角色）、0（對於遺失/刪除的物件）的項目的目前數量。其他找到的堆疊不累積。與FindFullQuantity不同，呼叫時從目前物件讀取數量。

<a name="uo-findquantity-行為"></a>
### 行為

- 該數據屬於該腳本最後一次正常搜尋的數據。 FindType 與 1–5 參數、FindTypeEx、Count/CountEx/CountGround 替換結果。更改此快照不需要高級過濾字元命令。
- 沒有匹配項的新搜尋將清除 FindItem、FindCount 和 FindFullQuantity，並清除 GetFoundItems。單獨讀取結果不會觸發新的搜尋。

<a name="uo-findquantity-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-findquantity-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindQuantity();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findquantity-1測量黃金搜尋結果---直接腳本"></a>
#### 1。測量黃金搜尋結果 - 直接腳本

**參數與執行流程：**

- type=0x0EED – 金；顏色=-1 — 任何hue； backpack - 僅背包的直接內容以此形式FindType。
- int - serial FindItem、1（對於現有角色）、0（對於遺失/刪除的物件）的項目的目前數量。其他找到的堆疊不累積。與FindFullQuantity不同，呼叫時從目前物件讀取數量。

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindQuantity();
UO.Print(Convert.ToString(value));
```

<a name="uo-findquantity-2比較項目和單位---腳本函數"></a>
#### 2。比較項目和單位 - 腳本函數

**參數與執行流程：**

- 所有四個讀取都屬於一次搜索，直到在其間調用另一次搜索。
- 例如兩疊50：物品=2，第一疊=50，所有單位=100；第一個ID包含一個堆疊的唯一ID。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findquantity-3儲存結果直到下一次搜尋---腳本類"></a>
#### 3。儲存結果直到下一次搜尋 - 腳本類

**參數與執行流程：**

- 第一個type是金，第二個0x0F7A是一種單獨類型的試劑。新團隊改變了整體鏡頭。
- 保存的仍然是第一次搜尋的號碼。即使沒有匹配，第二個讀數也適用於試劑。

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindQuantity()));
        return null;
    }
}
```

---

<a name="uo-findtype"></a>
## UO.FindType

[Українська](UO-Topic-search#uo-findtype) · [Русский](RU-UO-Topic-search#uo-findtype) · [English](EN-UO-Topic-search#uo-findtype) · [Deutsch](DE-UO-Topic-search#uo-findtype) · [Français](FR-UO-Topic-search#uo-findtype) · [Italiano](IT-UO-Topic-search#uo-findtype) · [Español](ES-UO-Topic-search#uo-findtype) · [繁體中文](ZH-TW-UO-Topic-search#uo-findtype) · [日本語](JA-UO-Topic-search#uo-findtype) · [한국어](KO-UO-Topic-search#uo-findtype)

<a name="uo-findtype-c-簽章"></a>
### C# 簽章

```csharp
string UO.FindType(object? arg0);
string UO.FindType(object? arg0, object? arg1);
string UO.FindType(object? arg0, object? arg1, object? arg2);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
```

在客戶端已下載的項目和字元中搜尋。您可以按類型、顏色、容器、距離和其他濾鏡進行搜尋。結果是所選物件的十六進位字串serial；空字串表示不符。此命令本身不會打開容器，不會拾取物品，也不會攻擊發現的目標。

<a name="uo-findtype-參數"></a>
### 參數

- `type` - 一個 graphic 項或 body 字元：整數或數字字串。 0x0EED——金色；0x0190 (400) - 人類男性； 0x0191 (401) - 女性人類。 1 個type 0x0190 不包括0x0191。要列出兩種性別的字符，請使用 GetMobiles 和 body="0x0190|0x0191"；掩碼不會傳遞給這個單一參數FindType。負值或 0xFFFF 會清除類型過濾器。
- `color` - 色調/顏色：整數或數字字串。 -1或0xFFFF表示任何顏色； 0 - 特別是hue 0。雙參數形式的特徵：第二個位置的「ground」、「backpack」、「my」行選擇搜尋區域而不是顏色。 “my”可以繞過已載入的子容器。
- `container` - 搜尋區域：「ground」 - 世界，「backpack」 - 背包的頂層，「my」 - 裝有簡短形式的子容器的背包；您也可以傳遞容器的serial或物件的保存名稱。容器不會自動開啟。參數的擴展形式 7–14 迭代給定容器的直接內容，且沒有遞歸標誌。
- `range` — 四參數形式的第四個參數：單元格中的距離。負值使用通用設定FindDistance； 0 僅在同一單元格上留下匹配項。對於容器中的項目，會考慮容器在世界中的位置。
- `distance` — 位置 4 處的單元格距離，以五個參數的形式。 -1使用FindDistance； 0 及更高的數字設定了明確的限制。這是搜尋半徑，而不是路線長度。
- `recursive` - 僅五個參數形式的第五個參數：1/true - 也在加載的子容器中搜索，0/false - 僅頂層。這不是惡名。改為六參數形式會改變位置5的意思。
- `notoriety` — 5 在參數形式 6–14 中的位置。角色聲望：0未知，1無辜，2盟友，3可攻擊，4罪犯，5敵人，6兇手，7敵。您可以傳遞數字、字串“3|6”或值數組。 -1、0xFFFF 或「any」停用過濾器。當過濾器處於活動狀態時，項目將被排除：它們沒有惡名。
- `nearest` - 位置 6: 1/true - 選擇最接近的合適字符，並以擴展形式 7–14 — 任何允許類型中最接近的候選者；當使用等距離時 serial. 0/false 保留搜尋順序。在六參數形式中，在繼續尋找項目時使用正常的項目搜尋順序。
- `maxZ` - 位置7：與自己角色的最大絕對高度差Z。 0—相同高度； -1需要FindVertical。對於容器內的物品，會檢查容器的高度。這不是樓層數。
- `mobileOnly` — 位置8：1/true — 只留下角色和小怪； 0/false - 也允许物品。如果沒有爭論，false。
- `itemOnly` — 位置 9: 1/true — 只剩下物體； 0/false - 也允許字元。如果丟失，false。同時 mobileOnly=true 和 itemOnly=true 給出空結果。
- `includeIgnored` — 位置 10: 1/true — 允許來自 IgnoreList 的物件； 0/false - 排除它們。預設為false。 IgnoreList 指令本身不會改變。
- `includeSelf` — 位置11： 1/true — 在候選人中允許自己的角色mobile； 0/false - 排除。預設為false。不影響物品。
- `aliveOnly` - 位置 12: 1/true - 排除死字； 0/false - 允許兩種狀態。預設為false。此過濾器不檢查項目的運作狀況。
- `visibleOnly` - 位置13：1/true - 需要正向檢查IsVisible；0/false - 不要使用它。預設為false。該命令仍然只適用於客戶端已知的物件。
- `nameMask` — 位置14：名稱的文字部分，不區分大小寫。字串“orc|troll”允許這兩個匹配中的任何一個；分隔符號也可以是逗號和分號。空字串、「any」或「-1」將刪除過濾器。這是子字串搜索，而不是正規表示式或帶有 * 的遮罩。如果缺少參數，則過濾器被停用。

<a name="uo-findtype-傳回值"></a>
### 傳回值

string：例如「0x40001234」。如果什麼也沒找到-“”。透過與空字串比較來檢查結果。不要將其與找到的物件數量或到達物件的步驟數量混淆。

<a name="uo-findtype-行為"></a>
### 行為

- 有些形式帶有 1–14 參數，但這不是帶有任意省略參數的長簽名。選擇準確的語法行；參數按位置傳遞。
- 表單1–5使用正常搜尋並更新FindItem/FindCount/結果清單。對於6–14形式，直接使用傳回的字串：字元過濾是以單獨的方式完成的，並且不承諾更新這些共享值。
- 對於簡短形式，預設搜尋是在世界範圍內，任何顏色，距離FindDistance，無遞歸。字串“my”是帶有子容器的背包的特殊簡寫形式。
- 六參數形式首先尋找匹配的字元；在沒有惡名過濾器和合適的角色的情況下，搜尋物件是可能的。形式7–14組合已解析的候選者並應用附加過濾器。
- 參數數量從五個到六個的變化尤其重要：遞歸被惡名取代，最近的成為第六個參數。位置 5 處的值 1 意味著無害的、非遞歸遍歷。

<a name="uo-findtype-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-findtype-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.FindType(0x0EED, -1, "backpack");
UO.Print("FindType: " + Convert.ToString(result));
```

<a name="uo-findtype-1在背包最頂層尋找金子並處理缺少結果-直接腳本"></a>
#### 1。在背包最頂層尋找金子並處理缺少結果-直接腳本

**參數與執行流程：**

- 1: type=0x0EED - 尋找黃金。
- 2：顏色=-1 — 任何hue。
- 3：container=“backpack” - 僅背包中的直接內容。
- gold 接收字串 serial。 gold="" 檢查將遺失的項目與找到的項目分開。 Info（金色）顯示訊息；金子不動。

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold == ""))
{
    UO.Print("Gold was not found in the loaded backpack");
}
else
{
    UO.Print("Gold serial: " + gold);
    UO.Info(gold);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-2遞歸搜尋已載入背包中的物品---腳本函數"></a>
#### 2。遞歸搜尋已載入背包中的物品 - 腳本函數

**參數與執行流程：**

- 1：wantedType包含graphic0x0EED。
- 2: -1 移除濾色鏡。
- 3：「backpack」選擇根容器。
- 4: -1 使用目前的FindDistance。
- 5：遞歸=1可實現子容器的遍歷；這是一個五參數形式。伺服器尚未發送的封閉包的內容不會以這種方式載入。
- AddObject 檢查結果後，才將找到的serial 儲存在名稱found_gold 下。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedType = 0x0EED;
    var recursive = 1;
    var found = UO.FindType(wantedType, -1, "backpack", -1, recursive);
    if (Truth(found != ""))
    {
        UO.AddObject("found_gold", found);
        UO.Print("Saved object: " + found);
    }
    else
    {
        UO.Print("No matching item in loaded containers");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-3找到最近的具有兩個聲譽之一的角色---場景類"></a>
#### 3。找到最近的具有兩個聲譽之一的角色 - 場景類

**參數與執行流程：**

- 1: body=-1 允許任何body。
- 2：顏色=-1允許任何顏色。
- 3：「ground」表示載入的世界物件。
- 4：半徑=10 將距離限制為十個單元格。
- 5：聲譽=“3|6” - 可攻擊或殺人犯。這是惡名，不是遞歸。
- 6：最近=1要求您選擇最近的一個。聲譽過濾器排除項目。此範例僅顯示訊息，並不攻擊目標。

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
        var body = -1;
        var radius = 10;
        var reputation = "3|6";
        var nearest = 1;
        var found = UO.FindType(body, -1, "ground", radius, reputation, nearest);
        if (Truth(found != ""))
        {
            UO.Print("Matching mobile: " + found);
            UO.Info(found);
        }
        else
        {
            UO.Print("No matching mobile within the radius");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-findtype-4所有十四個參數具有合適名稱的即時可見生物---直接腳本"></a>
#### 4。所有十四個參數：具有合適名稱的即時可見生物 - 直接腳本

**參數與執行流程：**

- 1 body=-1 和 2hue=-1 不限制型別和顏色。
- 3scope="ground" - 在世界中搜尋； 4半徑=5 - 不超過五個單元格。
- 5聲譽=-1允許任何惡名；6最接近=1選擇最近的一個。
- 7 maxZ=16 允許最多 16 個單位的絕對高度差。
- 8 mobileOnly=1 排除項目； 9itemOnly=0不禁止小怪。
- 10 includeIgnored=0 保留IgnoreList的效果。
- 11 includeSelf=0 排除您的角色。
- 12 aliveOnly=1 和 13 visibleOnly=1 讓可見的候選者存活。
- 14 names="orc|troll" 需要客戶端已知的名稱中的子字串 orc 或 troll。所有過濾器必須同時執行。

```csharp
var body = -1;
var hue = -1;
var scope = "ground";
var radius = 5;
var reputation = -1;
var nearest = 1;
var maxZ = 16;
var mobileOnly = 1;
var itemOnly = 0;
var includeIgnored = 0;
var includeSelf = 0;
var aliveOnly = 1;
var visibleOnly = 1;
var names = "orc|troll";
var found = UO.FindType(body, hue, scope, radius, reputation, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, names);
if (Truth(found == ""))
{
    UO.Print("No loaded mobile satisfies every filter");
}
else
{
    UO.Print("Selected serial: " + found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-5背包搜尋的簡寫形式腳本函數"></a>
#### 5。背包搜尋的簡寫形式—腳本函數

**參數與執行流程：**

- 1wantedType=0x0EED是金子。
- 2 "my" 是一個特殊的二參數形式的字串：選擇一個背包，包括遞歸和任意顏色。這裡第二個參數不是hue。
- 對於頂層，傳遞“backpack”而不是“my”；為了世界 - “ground”。相反，第二個位置的數字將是濾色器。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedType = 0x0EED;
    var found = UO.FindType(wantedType, "my");
    if (Truth(found != ""))
    {
        UO.Print("Found in backpack or a loaded subcontainer: " + found);
    }
    else
    {
        UO.Print("Nothing found");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-findtypeex"></a>
## UO.FindTypeEx

[Українська](UO-Topic-search#uo-findtypeex) · [Русский](RU-UO-Topic-search#uo-findtypeex) · [English](EN-UO-Topic-search#uo-findtypeex) · [Deutsch](DE-UO-Topic-search#uo-findtypeex) · [Français](FR-UO-Topic-search#uo-findtypeex) · [Italiano](IT-UO-Topic-search#uo-findtypeex) · [Español](ES-UO-Topic-search#uo-findtypeex) · [繁體中文](ZH-TW-UO-Topic-search#uo-findtypeex) · [日本語](JA-UO-Topic-search#uo-findtypeex) · [한국어](KO-UO-Topic-search#uo-findtypeex)

<a name="uo-findtypeex-c-簽章"></a>
### C# 簽章

```csharp
int UO.FindTypeEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

在容器或地面上搜尋一種圖形和顏色並返回找到的一個 ID。

<a name="uo-findtypeex-參數"></a>
### 參數

- `ObjType` - 圖形/body，而非serial 專案。 0..65534 - 特定圖形； -1 或 0xFFFF - 任意。該客戶端中的其他負面int也刪除了過濾器。
- `Color` — 色調，而非項目數。 0 - 未繪製的物件； -1 或0xFFFF - 任何hue。其他負片int也去掉濾色片。
- `Container` - 接地：UO.Ground()、0、-1、0xFFFFFFFF 或字串 ground。背包：繩子backpack或其serial。接受十進制/十六進制 serial 和名稱 AddObject。 my 選擇角色的整個庫存，包括裝備和附帶的袋子。未知名稱會導致腳本錯誤。檢查結果 serial：顯式 0 選擇地面。名稱 ground/backpack 比數字名稱更清晰，數字名稱在指令系列之間有所不同。
- `InSub` - 強制true/false（1/0）。 false - 特定容器的直接內容； true – 也裝載嵌套袋。對地球來說，遞迴不會改變任何事。 my已經選擇了角色的所有裝備。

<a name="uo-findtypeex-傳回值"></a>
### 傳回值

int：serial本地遍歷順序中的第一個匹配； 0 如果沒有匹配項。不是graphic、計數、陣列或bool。檢查結果 != 0，而非結果 == true 或結果 == 1。堆疊被視為一個物件；移動設備 - 一個物體和一個單元。順序並不意味著緊密，並且不能保證搜尋之間的順序。

<a name="uo-findtypeex-行為"></a>
### 行為

- 所有四個位置參數都是必要的。沒有可選參數。
- Earth 使用此腳本的 FindDistance 和 FindVertical，排除 self 並包含適當的 Item 和 Mobile。在特定容器內搜尋不適用這些距離/高度限制。在這兩種情況下，Ignore和被破壞的物體都被排除在外。
- 在旁路之前，FindItem、FindCount、FindFullQuantity 和GetFoundItems 被清除。然後他們與此搜尋相關；空搜尋留下零和一個空數組。 FindFullQuantity 總結了最大（1，金額）的項目，並透過 1 匯總了行動裝置。 FindQuantity 讀取目前數量FindItem。如果再次搜尋後仍然需要先前的列表，請儲存GetFoundItems。
- 橋會遍歷裝載的物品一次，然後如果選擇了陸地，則移動。類型、顏色和至少一個容器必須相符。即使一個物件滿足多個條件，也只計算一次。每個組合都不會重複完整地遍歷世界。
- 僅讀取客戶端收到的資料。容器未打開，地圖單元未加載，沒有傳輸。空的結果並不能證明伺服器上的箱子是空的。如果需要活動鏈接，請檢查Connected：搜尋本身會讀取本地狀態。
- 第一個本地匹配存儲在這裡；未知名稱不會將搜尋切換到背包。 Ground也接受0；您的FindDistance預設18，最大255。這些都是這個客戶的特點。

<a name="uo-findtypeex-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-findtypeex-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print("FindTypeEx: " + Convert.ToString(result));
```

<a name="uo-findtypeex-1直接背包內容-直接腳本"></a>
#### 1。直接背包內容-直接腳本

**參數與執行流程：**

- 0x0EED - 金幣，-1 - 任何hue； backpack/false 不包括嵌套袋。這三行以十六進位形式輸出第一個ID，不含0x、物件的數量、個數的總和。兩堆20和50：物件2，單元70。

```csharp
var item = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print(Hex(item));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findtypeex-2全時地面搜尋功能---腳本功能"></a>
#### 2。全時地面搜尋功能 - 腳本功能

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

<a name="uo-findtypeex-3容器名稱和嵌套包---腳本類"></a>
#### 3。容器名稱和嵌套包 - 腳本類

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

---

<a name="uo-findtypesarrayex"></a>
## UO.FindTypesArrayEx

[Українська](UO-Topic-search#uo-findtypesarrayex) · [Русский](RU-UO-Topic-search#uo-findtypesarrayex) · [English](EN-UO-Topic-search#uo-findtypesarrayex) · [Deutsch](DE-UO-Topic-search#uo-findtypesarrayex) · [Français](FR-UO-Topic-search#uo-findtypesarrayex) · [Italiano](IT-UO-Topic-search#uo-findtypesarrayex) · [Español](ES-UO-Topic-search#uo-findtypesarrayex) · [繁體中文](ZH-TW-UO-Topic-search#uo-findtypesarrayex) · [日本語](JA-UO-Topic-search#uo-findtypesarrayex) · [한국어](KO-UO-Topic-search#uo-findtypesarrayex)

<a name="uo-findtypesarrayex-c-簽章"></a>
### C# 簽章

```csharp
int UO.FindTypesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

在一次遍歷中，它會搜尋不同的圖形、顏色和容器，並返回找到的 ID。完整清單可透過GetFoundItems閱讀。

<a name="uo-findtypesarrayex-參數"></a>
### 參數

- `ObjTypes` - 圖形/body，而非serial 專案。 0..65534 - 特定圖形； -1 或 0xFFFF - 任意。該客戶端中的其他負面int也刪除了過濾器。
- `Colors` — 色調，而非項目數。 0 - 未繪製的物件； -1 或0xFFFF - 任何hue。其他負片int也去掉濾色片。
- `Containers` - 接地：UO.Ground()、0、-1、0xFFFFFFFF 或字串 ground。背包：繩子backpack或其serial。接受十進制/十六進制 serial 和名稱 AddObject。 my 選擇角色的整個庫存，包括裝備和附帶的袋子。未知名稱會導致腳本錯誤。檢查結果 serial：顯式 0 選擇地面。名稱 ground/backpack 比數字名稱更清晰，數字名稱在指令系列之間有所不同。
- `InSub` - 強制true/false（1/0）。 false - 特定容器的直接內容； true – 也裝載嵌套袋。對地球來說，遞迴不會改變任何事。 my已經選擇了角色的所有裝備。

<a name="uo-findtypesarrayex-傳回值"></a>
### 傳回值

int：serial本地遍歷順序中的第一個匹配； 0 如果沒有匹配項。不是graphic、計數、陣列或bool。檢查結果 != 0，而非結果 == true 或結果 == 1。堆疊被視為一個物件；移動設備 - 一個物體和一個單元。順序並不意味著緊密，並且不能保證搜尋之間的順序。

<a name="uo-findtypesarrayex-行為"></a>
### 行為

- 陣列已傳遞；單一值也被視為只有一個元素的陣列。宣告變數值[1]建立索引0和1：填入每個索引。類型和顏色是獨立的選項，而不是按索引配對。任何位置的“任何”遮罩或類型/顏色的空數組都會刪除此過濾器。一個空的容器陣列選擇角色的庫存。容器的重複和交叉不會重複ID。
- 所有四個位置參數都是必要的。沒有可選參數。
- Earth 使用此腳本的 FindDistance 和 FindVertical，排除 self 並包含適當的 Item 和 Mobile。在特定容器內搜尋不適用這些距離/高度限制。在這兩種情況下，Ignore和被破壞的物體都被排除在外。
- 在旁路之前，FindItem、FindCount、FindFullQuantity 和GetFoundItems 被清除。然後他們與此搜尋相關；空搜尋留下零和一個空數組。 FindFullQuantity 總結了最大（1，金額）的項目，並透過 1 匯總了行動裝置。 FindQuantity 讀取目前數量FindItem。如果再次搜尋後仍然需要先前的列表，請儲存GetFoundItems。
- 橋會遍歷裝載的物品一次，然後如果選擇了陸地，則移動。類型、顏色和至少一個容器必須相符。即使一個物件滿足多個條件，也只計算一次。每個組合都不會重複完整地遍歷世界。
- 僅讀取客戶端收到的資料。容器未打開，地圖單元未加載，沒有傳輸。空的結果並不能證明伺服器上的箱子是空的。如果需要活動鏈接，請檢查Connected：搜尋本身會讀取本地狀態。
- 第一個本地匹配存儲在這裡；未知名稱不會將搜尋切換到背包。 Ground也接受0；您的FindDistance預設18，最大255。這些都是這個客戶的特點。

<a name="uo-findtypesarrayex-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-findtypesarrayex-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.FindTypesArrayEx(new[] { 0x0EED }, new[] { -1 }, new[] { "backpack" }, false);
UO.Print("FindTypesArrayEx: " + Convert.ToString(result));
```

<a name="uo-findtypesarrayex-1地上兩張圖直接腳本"></a>
#### 1。地上兩張圖——直接腳本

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

<a name="uo-findtypesarrayex-2背包裡和地上的金子腳本功能"></a>
#### 2。背包裡和地上的金子——腳本功能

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

<a name="uo-findtypesarrayex-3帶有結果清單的完整功能---腳本類"></a>
#### 3。帶有結果清單的完整功能 - 腳本類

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

---

<a name="uo-findvertical"></a>
## UO.FindVertical

[Українська](UO-Topic-search#uo-findvertical) · [Русский](RU-UO-Topic-search#uo-findvertical) · [English](EN-UO-Topic-search#uo-findvertical) · [Deutsch](DE-UO-Topic-search#uo-findvertical) · [Français](FR-UO-Topic-search#uo-findvertical) · [Italiano](IT-UO-Topic-search#uo-findvertical) · [Español](ES-UO-Topic-search#uo-findvertical) · [繁體中文](ZH-TW-UO-Topic-search#uo-findvertical) · [日本語](JA-UO-Topic-search#uo-findvertical) · [한국어](KO-UO-Topic-search#uo-findvertical)

<a name="uo-findvertical-c-簽章"></a>
### C# 簽章

```csharp
int UO.FindVertical();
void UO.FindVertical(object? arg0);
```

讀取或修改預設搜尋中允許的高度差。

<a name="uo-findvertical-參數"></a>
### 參數

- `value` - 可選int。不帶爭論——閱讀；值——設定。值限制在0..120範圍內；負數變為0而非無限制。在新的運行時中：2；恢復的狀態可能包含不同的值。小數被截斷為零；數字字串 double/0x 也是可接受的。使用int來避免隱式轉換。

<a name="uo-findvertical-傳回值"></a>
### 傳回值

不含參數：int - 目前限制（世界單位Z的差異），未找到ID，物件數量或bool。 0的意思是零極限，不是失敗。有值：void——無值；這不是 true/false 或舊設定。安裝後，讀取FindVertical()以找出儲存的值。

<a name="uo-findvertical-行為"></a>
### 行為

- 高度：abs(object.Z - player.Z)，雙向，包括邊框。對於0，只有相同的 Z 才適用。這不是樓層數或水平單元數。
- 該設定儲存在目前腳本的執行時間；它的過程使用單一值。獨立的運行時有單獨的設定。讀取和寫入不會觸發搜尋、清除FindItem/FindCount/GetFoundItems、傳送封包、移動角色或載入遠端物件。
- FindTypeEx 和 FindTypesArrayEx 在地面搜尋時使用這些限制，但不在容器內搜尋。其餘過濾器是type、hue、Ignore 以及是否存在已載入物件。 FindAtCoord 忽略這兩個限制。在擴展命令中，明確距離/maxZ可以覆蓋設定；此類參數中的 -1 表示採用該設置，而不是將設定本身設為 -1。 FindList 在搜尋容器時也會過濾Z；指定的容器例外不適用於它。
- 在臨時搜尋之前，請儲存該值並將其恢復到Finally。安裝不會自動取消。最後可以正常完成並捕捉腳本錯誤；緊急停止不能用作清潔機制。

<a name="uo-findvertical-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-findvertical-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.FindVertical();
UO.Print("FindVertical: " + Convert.ToString(result));
```

<a name="uo-findvertical-1讀取設定和範圍限制---直接腳本"></a>
#### 1。讀取、設定和範圍限制 - 直接腳本

**參數與執行流程：**

- previous 儲存實際設定。 value:=10 設定正常限值； 1000 顯示120 的極限。 Print 將結果作為不帶參數的單獨呼叫讀取。終於恢復以前的樣子了。

```csharp
var previous = UO.FindVertical();
try
{
    UO.FindVertical(10);
    UO.Print(Convert.ToString(UO.FindVertical()));
    UO.FindVertical(1000);
    UO.Print(Convert.ToString(UO.FindVertical()));
}
finally
{
    UO.FindVertical(previous);
}
```

<a name="uo-findvertical-2臨時地面搜尋---腳本功能"></a>
#### 2。臨時地面搜尋 - 腳本功能

**參數與執行流程：**

- previous 保存呼叫程式碼的設定。 10僅改FindVertical；第二個限制不變。 0x0EED - 金色圖形，-1 - 任何 hue，Container=-1 - 世界，false - 無容器遞歸。 id - 一個serial； != 0 檢查可用性。 FindCount 計算整個物件/堆疊。最後恢復設置，而不是結果列表。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindVertical();
    try
    {
        UO.FindVertical(10);
        var id = UO.FindTypeEx(0x0EED, -1, -1, false);
        if (Truth(id != 0))
        {
            UO.Print(Hex(id) + ":" + Convert.ToString(UO.FindCount()));
        }
        else
        {
            UO.Print("0");
        }
    }
    finally
    {
        UO.FindVertical(previous);
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findvertical-3全功能countgroundinrange腳本類"></a>
#### 3。全功能CountGroundInRange——腳本類

**參數與執行流程：**

- CountGroundInRange(graphic,半徑,高度)儲存兩個限制，設定半徑=5和高度=10，找出graphic=0x0EED並回傳FindCount()。堆疊被視為一個物件。完整的函數在Main之後給出。最後，即使透過返回退出，也會恢復這兩個限制；搜尋結果仍然可用。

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
        var count = CountGroundInRange(0x0EED, 5, 10);
        UO.Print(Convert.ToString(count));
        return null;
    }

    dynamic CountGroundInRange(dynamic graphic, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypeEx(graphic, -1, -1, false);
            return UO.FindCount();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }
}
```

---

<a name="uo-getfindedlist"></a>
## UO.GetFindedList

[Українська](UO-Topic-search#uo-getfindedlist) · [Русский](RU-UO-Topic-search#uo-getfindedlist) · [English](EN-UO-Topic-search#uo-getfindedlist) · [Deutsch](DE-UO-Topic-search#uo-getfindedlist) · [Français](FR-UO-Topic-search#uo-getfindedlist) · [Italiano](IT-UO-Topic-search#uo-getfindedlist) · [Español](ES-UO-Topic-search#uo-getfindedlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-getfindedlist) · [日本語](JA-UO-Topic-search#uo-getfindedlist) · [한국어](KO-UO-Topic-search#uo-getfindedlist)

<a name="uo-getfindedlist-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetFindedList(object? arg0);
```

建立上次正常搜尋的清單ID的副本。

<a name="uo-getfindedlist-參數"></a>
### 參數

- `UserList` — 必需的相容性參數。在目前的實作中，它沒有被填入或修改：列表作為命令的結果傳回。你可以透過0。對於不帶參數的形式，請使用 GetFoundItems。

<a name="uo-getfindedlist-傳回值"></a>
### 傳回值

Array<int> 是按最后搜索顺序排列的单独数组 serial/ID。如果沒有符合項，則為空數組。不包含 graphic、hue 或金額。更改返回的数组不会编辑已保存的搜索列表。

<a name="uo-getfindedlist-行為"></a>
### 行為

- 讀取客戶端已經下載的資料。該命令不會開啟容器、移動項目或從整個伺服器下載物件。
- 陣列 - 索引從 0 開始的陣列。保存在var，訪問前檢查ArrayLength。拍攝快照後，元素可能會從世界中消失：在採取行動之前檢查Exists(serial)。
- 該數據屬於該腳本最後一次正常搜尋的數據。 FindType 與 1–5 參數、FindTypeEx、Count/CountEx/CountGround 替換結果。更改此快照不需要高級過濾字元命令。
- 沒有匹配項的新搜尋將清除 FindItem、FindCount 和 FindFullQuantity，並清除 GetFoundItems。單獨讀取結果不會觸發新的搜尋。

<a name="uo-getfindedlist-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getfindedlist-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.GetFindedList(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getfindedlist-1取得清單大小---直接腳本"></a>
#### 1。取得清單大小 - 直接腳本

**參數與執行流程：**

- 背包裡常見的黃金FindType是預先製作好的。 UserList=0 不是輸出參數。
- 長度 - 記錄數/ID。這不是堆疊中的金額數量。空列表給出0。

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var items = UO.GetFindedList(0);
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getfindedlist-2遍歷所有找到的id腳本函數"></a>
#### 2。遍歷所有找到的ID——腳本函數

**參數與執行流程：**

- 背包裡常見的黃金FindType是預先製作好的。 UserList=0 不是輸出參數。
- items[i] — 數字 serial。十六進制僅用於輸出。循環不存取最後一個索引。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    var items = UO.GetFindedList(0);
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfindedlist-3讀取前檢查第一筆記錄---腳本類"></a>
#### 3。讀取前檢查第一筆記錄 - 腳本類

**參數與執行流程：**

- 背包裡常見的黃金FindType是預先製作好的。 UserList=0 不是輸出參數。
- 檢查兩個不同的事情：快照中的記錄和物件現在是否存在。沒有明確排序的順序並不意味著接近。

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var items = UO.GetFindedList(0);
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getfounditems"></a>
## UO.GetFoundItems

[Українська](UO-Topic-search#uo-getfounditems) · [Русский](RU-UO-Topic-search#uo-getfounditems) · [English](EN-UO-Topic-search#uo-getfounditems) · [Deutsch](DE-UO-Topic-search#uo-getfounditems) · [Français](FR-UO-Topic-search#uo-getfounditems) · [Italiano](IT-UO-Topic-search#uo-getfounditems) · [Español](ES-UO-Topic-search#uo-getfounditems) · [繁體中文](ZH-TW-UO-Topic-search#uo-getfounditems) · [日本語](JA-UO-Topic-search#uo-getfounditems) · [한국어](KO-UO-Topic-search#uo-getfounditems)

<a name="uo-getfounditems-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetFoundItems();
```

建立上次正常搜尋的清單ID的副本。

<a name="uo-getfounditems-參數"></a>
### 參數

沒有參數。

<a name="uo-getfounditems-傳回值"></a>
### 傳回值

Array<int> 是按最后搜索顺序排列的单独数组 serial/ID。如果沒有符合項，則為空數組。不包含 graphic、hue 或金額。更改返回的数组不会编辑已保存的搜索列表。

<a name="uo-getfounditems-行為"></a>
### 行為

- 讀取客戶端已經下載的資料。該命令不會開啟容器、移動項目或從整個伺服器下載物件。
- 陣列 - 索引從 0 開始的陣列。保存在var，訪問前檢查ArrayLength。拍攝快照後，元素可能會從世界中消失：在採取行動之前檢查Exists(serial)。
- 該數據屬於該腳本最後一次正常搜尋的數據。 FindType 與 1–5 參數、FindTypeEx、Count/CountEx/CountGround 替換結果。更改此快照不需要高級過濾字元命令。
- 沒有匹配項的新搜尋將清除 FindItem、FindCount 和 FindFullQuantity，並清除 GetFoundItems。單獨讀取結果不會觸發新的搜尋。

<a name="uo-getfounditems-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getfounditems-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.GetFoundItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getfounditems-1取得清單大小---直接腳本"></a>
#### 1。取得清單大小 - 直接腳本

**參數與執行流程：**

- 背包裡常見的黃金FindType是預先製作好的。沒有參數。
- 長度 - 記錄數/ID。這不是堆疊中的金額數量。空列表給出0。

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var items = UO.GetFoundItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getfounditems-2遍歷所有找到的id腳本函數"></a>
#### 2。遍歷所有找到的ID——腳本函數

**參數與執行流程：**

- 背包裡常見的黃金FindType是預先製作好的。沒有參數。
- items[i] — 數字 serial。十六進制僅用於輸出。循環不存取最後一個索引。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    var items = UO.GetFoundItems();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfounditems-3讀取前檢查第一筆記錄---腳本類"></a>
#### 3。讀取前檢查第一筆記錄 - 腳本類

**參數與執行流程：**

- 背包裡常見的黃金FindType是預先製作好的。沒有參數。
- 檢查兩個不同的事情：快照中的記錄和物件現在是否存在。沒有明確排序的順序並不意味著接近。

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var items = UO.GetFoundItems();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getignorelist"></a>
## UO.GetIgnoreList

[Українська](UO-Topic-search#uo-getignorelist) · [Русский](RU-UO-Topic-search#uo-getignorelist) · [English](EN-UO-Topic-search#uo-getignorelist) · [Deutsch](DE-UO-Topic-search#uo-getignorelist) · [Français](FR-UO-Topic-search#uo-getignorelist) · [Italiano](IT-UO-Topic-search#uo-getignorelist) · [Español](ES-UO-Topic-search#uo-getignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-getignorelist) · [日本語](JA-UO-Topic-search#uo-getignorelist) · [한국어](KO-UO-Topic-search#uo-getignorelist)

<a name="uo-getignorelist-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetIgnoreList();
```

顯示透過 Ignore 新增至 serial 過濾器的特定 ID。幫助檢查哪些項目已被處理並排除在重新搜尋之外。 AddIgnoreList 中的命名規則 type/hue 不包含在此陣列中。

<a name="uo-getignorelist-參數"></a>
### 參數

沒有參數。

<a name="uo-getignorelist-傳回值"></a>
### 傳回值

陣列<int> - 來自Ignore列表的serial，依數字ID升序排列。當列表為空時清空數組。 ID可能不再存在於世界上；這些是搜尋規則，而不是可見項目的清單。

<a name="uo-getignorelist-行為"></a>
### 行為

- 讀取客戶端已經下載的資料。該命令不會開啟容器、移動項目或從整個伺服器下載物件。
- 陣列 - 索引從 0 開始的陣列。保存在var，訪問前檢查ArrayLength。拍攝快照後，元素可能會從世界中消失：在採取行動之前檢查Exists(serial)。
- 在用戶端中，該集屬於設定檔腳本的一般狀態。此陣列為副本：IgnoreOff(serial) 清除一個異常，IgnoreReset 清除所有serial。他們不會禁用所選規則type/hue；他們需要SelectIgnoreList、DeleteIgnoreList或ClearIgnoreList。不含參數的GetContent/GetEquipment和GetWorldItems本身不應用此過濾器。

<a name="uo-getignorelist-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getignorelist-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetIgnoreList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getignorelist-1取得清單大小---直接腳本"></a>
#### 1。取得清單大小 - 直接腳本

**參數與執行流程：**

- 沒有參數；讀取明顯的serial異常的快照。空數組並不意味著命名規則type/hue丟失。
- 長度 - 記錄數/ID。這不是堆疊中的金額數量。空列表給出0。

```csharp
var items = UO.GetIgnoreList();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getignorelist-2遍歷所有找到的id腳本函數"></a>
#### 2。遍歷所有找到的ID——腳本函數

**參數與執行流程：**

- 沒有參數；讀取明顯的serial異常的快照。空數組並不意味著命名規則type/hue丟失。
- items[i] — 數字 serial。十六進制僅用於輸出。循環不存取最後一個索引。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetIgnoreList();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getignorelist-3讀取前檢查第一筆記錄---腳本類"></a>
#### 3。讀取前檢查第一筆記錄 - 腳本類

**參數與執行流程：**

- 沒有參數；讀取明顯的serial異常的快照。空數組並不意味著命名規則type/hue丟失。
- 檢查兩個不同的事情：快照中的記錄和物件現在是否存在。沒有明確排序的順序並不意味著接近。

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
        var items = UO.GetIgnoreList();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getworlditems"></a>
## UO.GetWorldItems

[Українська](UO-Topic-search#uo-getworlditems) · [Русский](RU-UO-Topic-search#uo-getworlditems) · [English](EN-UO-Topic-search#uo-getworlditems) · [Deutsch](DE-UO-Topic-search#uo-getworlditems) · [Français](FR-UO-Topic-search#uo-getworlditems) · [Italiano](IT-UO-Topic-search#uo-getworlditems) · [Español](ES-UO-Topic-search#uo-getworlditems) · [繁體中文](ZH-TW-UO-Topic-search#uo-getworlditems) · [日本語](JA-UO-Topic-search#uo-getworlditems) · [한국어](KO-UO-Topic-search#uo-getworlditems)

<a name="uo-getworlditems-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetWorldItems();
dynamic UO.GetWorldItems(object? arg0);
dynamic UO.GetWorldItems(object? arg0, object? arg1);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

返回世界專案或選定容器的陣列ID。

<a name="uo-getworlditems-參數"></a>
### 參數

- `type` - 濾波形式的第一個參數：graphic/type、-1 或 0xFFFF - 任意。這不是serial。如果沒有所有參數，則使用不含過濾的單獨形式。
- `color`——色調；預設 - 1，任何顏色。 0xFFFF 也接受任何 hue。
- `distance` — 單元格中沿 X/Y 的半徑。負值或缺失使用 FindDistance；0表示同一個單元格。對於容器，檢查到容器的距離，而不是其內部 X/Y。
- `container` - 預設接地。 ground、數字0/1及其字串皆已研磨。 backpack、my和數字-1是背包的直接內容。容器的序號/十六進位字串/別名 - 其直接內容； self 選擇父級為角色的項目。未知的名字和丟失的背包給了一個空數組，而不是土地。
- `nearest` — 預設false。 true 依距離排序，然後按數字 serial 排序。對於一個容器，所有結果的距離是相同的。
- `maxZ` — 相對於 self 的允許高度差。負值或缺失使用 FindVertical；0 要求高度相同。在容器中，取容器本身的高度。

<a name="uo-getworlditems-傳回值"></a>
### 傳回值

陣列<int> - serial/ID 項目，而非 type、座標或金額。沒有匹配項的空數組。 GetWorldItems() 返回容器外所有已加載的項目，不帶 Ignore/範圍/高度； GetWorldItems(type,...) 使用列出的過濾器和Ignore。 NPC/玩家不以任何形式包含在內。

<a name="uo-getworlditems-行為"></a>
### 行為

- 讀取客戶端已經下載的資料。該命令不會開啟容器、移動項目或從整個伺服器下載物件。
- 陣列 - 索引從 0 開始的陣列。保存在var，訪問前檢查ArrayLength。拍攝快照後，元素可能會從世界中消失：在採取行動之前檢查Exists(serial)。
- 照片FindItem/FindCount/GetFoundItems不變。團隊不會打開容器或檢查封閉的袋子。
- 要停用限制，-1 是不夠的：這是目前設定的選擇，而不是無限半徑。為所有加載的土地項目指定所需的非負距離/maxZ或使用不帶參數的形式。

<a name="uo-getworlditems-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getworlditems-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetWorldItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getworlditems-1計算所有加載的土地項目---直接腳本"></a>
#### 1。計算所有加載的土地項目 - 直接腳本

**參數與執行流程：**

- 無參數：無過濾器的特殊形式。
- 結果並不意味著所有地圖或伺服器項目。 Ignore 在這裡不適用。

```csharp
var items = UO.GetWorldItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getworlditems-2尋找最近的所需類型和顏色的堆疊---腳本函數"></a>
#### 2。尋找最近的所需類型和顏色的堆疊 - 腳本函數

**參數與執行流程：**

- type=0x0EED — 金色，顏色=-1 - 任何;距離=5, container=ground, nearest=true, maxZ=3.
- 第一個條目是最接近匹配的不可忽略的項目；距離不會檢查牆壁或攜帶可及性。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetWorldItems(0x0EED, -1, 5, "ground", true, 3);
    if (Truth(ArrayLength(items) > 0))
    {
        var item = items[0];
        if (Truth(UO.Exists(item)))
        {
            UO.Print("Nearest ID: 0x" + Hex(item));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getworlditems-3直接統計背包內容-腳本類"></a>
#### 3。直接統計背包內容-腳本類

**參數與執行流程：**

- 任type/顏色；my選擇背包。距離20和差值Z255是指容器。 false 保留原始順序。
- 計算的是直接物品，而不是堆疊中的單位，也不是嵌套袋中的內容​​。如果沒有背包，則傳回一個空數組。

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
        var items = UO.GetWorldItems(-1, -1, 20, "my", false, 255);
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
