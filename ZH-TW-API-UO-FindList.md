[Українська](API-UO-FindList) · [Русский](RU-API-UO-FindList) · [English](EN-API-UO-FindList) · [Deutsch](DE-API-UO-FindList) · [Français](FR-API-UO-FindList) · [Italiano](IT-API-UO-FindList) · [Español](ES-API-UO-FindList) · [繁體中文](ZH-TW-API-UO-FindList) · [日本語](JA-API-UO-FindList) · [한국어](KO-API-UO-FindList)

# UO.FindList

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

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

## 參數

- `list` — 非空集合AddFindList的名稱；或數字 type 的平面數組；或由 |、逗號、分號或空格分隔的型別字串，例如「0x0EED|0x0F7A」。数组/字符串类型使用任何hue。不支援數組內的 [type,hue] 對；對於hue，建立一個命名集。条目的顺序决定了优先级。該項目的圖形/type是bodymobile而不是serial。通常為int0..65535，包括0x0EED; -1或0xFFFF表示搜尋時任意type。為每個條目提供一個值。透過單獨的呼叫添加多種類型。
- `container` — 預設 -1：根容器為角色的物品（包括嵌套的袋子和裝備）。 “my”=-1。 ground、「ground」、UO.Ground()、數字0或1選擇世界：地面和行動裝置上的物品，self除外。容器的「backpack」或serial >1 僅搜尋直接內容，不進行遞迴。物件別名解析為serial；錯誤的別名可能會給出0，因此請提前使用GetSerial進行檢查。
- `distance` — 非負單元格半徑 max(abs(dx),abs(dy))；對角線 - 一個單元格。適用於搜尋ground；容器的直接內容物不受距離限制。預設情況下，如果參數為負，則採用 UO.FindDistance()。 0 - 相同的X/Y。
- `notoriety` — 預設 - 1，任何代碼。單一數字、字串「5|6」或平面數字陣列指定允許的手機代碼；使用此過濾器，項目將被排除。代碼：0未知，1無辜，2盟友，3灰色，4罪犯，5敵人，6兇手，7伺服器確定關係的含義無敵伺服器。沒有特定程式碼的空遮罩/any/-1不進行限制。當混合通配符和代碼時，特定代碼仍然是一個限制。有效標記旁邊的非數字標記將被忽略；僅包含錯誤標記的遮罩找不到任何內容。
- `nearest` — 預設false。 false/0：先列出條目優先級，然後是較低優先級serial。 true/1：距離優先，然後錄製優先級，然後serial。這是一個命令，而不是額外的過濾器。
- `maxZ` — Z 與字元之間可接受的絕對差異（包括邊界值）。預設或負參數是UO.FindVertical()； 0 只允許相同的Z。對於顯式的serial容器>1，取已加載容器的Z（如果沒有，則取Z東西）；對於其他模式 - Z 候選。阿甘中某個物體的座標並不是世界的高度。
- `includeIgnored` — 預設情況下 false：排除此運行時的 Ignore 中的 serial。 true/1 僅包含在本次搜尋中，不清除 Ignore。

## 傳回值

string：第一个结果的十六进制-serial（例如“0x40000011”）或空字符串“”（如果没有匹配项）。这是ID，不是type，数量而不是bool：检查结果！ =“”，而不是結果==true。對於普通的非空查詢，FindItem儲存相同的ID數字，FindCount() - 不同物件的數量，GetFoundItems() - 其數字serial的陣列。

## 行為

- 1 到 7 位置參數；你只能跳過尾巴。若要指定 maxZ，請明確傳遞前面的參數。搜尋是基於本機載入狀態同步的：不開啟容器、不載入內容、不檢查視線/可用性、不攻擊。
- 每個物件都被包含一次，即使它符合多個規則。它的優先順序是第一個匹配的條目。未知名稱嘗試被解析為類型字串；不可讀的type/hue會導致轉換錯誤。
- 非空查詢會在選擇前清除之前的FindItem/FindCount/GetFoundItems；沒有匹配項留下空結果。例外：空數組或空字串列表在搜尋之前返回“”並保留先前的結果。在此類呼叫之後，不要將 FindCount 算作新結果。
- 更改 AddFindList/ClearFindList/DeleteFindList 的定義不會更改已找到的集合。此運行時中的其他搜尋替換了FindItem和整個數組，因此在嵌套搜尋之前保存GetFoundItems。
- 定义处于给定脚本运行时的状态。獨立的其他運行時有自己的一套；關閉IDE視窗不會清除這些規則。這不是設定檔或全域遊戲物件列表。
- AddFindList 將條目追加到最後；重複的內容不會被刪除。若要重新配置您的套件，請先呼叫 ClearFindList(“name”)。更改定義不會清除已收到的FindItem/FindCount/GetFoundItems。
- 此記錄儲存文字欄位。數位文字0x0EED儲存為“3821”，字串“0x0EED”儲存為“0x0EED”。搜尋將兩個選項轉換為數字，DeleteFindList 比較儲存的文字。新增和刪除時使用相同的形式。
- FindList 中的未知名稱不是空的註冊集：引擎嘗試將其解析為數字類型清單。非數字名稱會導致轉換錯誤。刪除最後一個條目後，在搜尋該名稱之前建立新集。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。按優先順序選擇資源並傳輸一個堆疊 - 直接腳本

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

### 2。保存兩個臭名昭著的最近的mobile - 腳本函數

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

### 3。從陣列中計算多種類型的股票 - 腳本類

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
