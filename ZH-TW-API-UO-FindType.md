[Українська](API-UO-FindType) · [Русский](RU-API-UO-FindType) · [English](EN-API-UO-FindType) · [Deutsch](DE-API-UO-FindType) · [Français](FR-API-UO-FindType) · [Italiano](IT-API-UO-FindType) · [Español](ES-API-UO-FindType) · [繁體中文](ZH-TW-API-UO-FindType) · [日本語](JA-API-UO-FindType) · [한국어](KO-API-UO-FindType)

# UO.FindType

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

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

## 參數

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

## 傳回值

string：例如「0x40001234」。如果什麼也沒找到-“”。透過與空字串比較來檢查結果。不要將其與找到的物件數量或到達物件的步驟數量混淆。

## 行為

- 有些形式帶有 1–14 參數，但這不是帶有任意省略參數的長簽名。選擇準確的語法行；參數按位置傳遞。
- 表單1–5使用正常搜尋並更新FindItem/FindCount/結果清單。對於6–14形式，直接使用傳回的字串：字元過濾是以單獨的方式完成的，並且不承諾更新這些共享值。
- 對於簡短形式，預設搜尋是在世界範圍內，任何顏色，距離FindDistance，無遞歸。字串“my”是帶有子容器的背包的特殊簡寫形式。
- 六參數形式首先尋找匹配的字元；在沒有惡名過濾器和合適的角色的情況下，搜尋物件是可能的。形式7–14組合已解析的候選者並應用附加過濾器。
- 參數數量從五個到六個的變化尤其重要：遞歸被惡名取代，最近的成為第六個參數。位置 5 處的值 1 意味著無害的、非遞歸遍歷。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。在背包最頂層尋找金子並處理缺少結果-直接腳本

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

### 2。遞歸搜尋已載入背包中的物品 - 腳本函數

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

### 3。找到最近的具有兩個聲譽之一的角色 - 場景類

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

### 4。所有十四個參數：具有合適名稱的即時可見生物 - 直接腳本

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

### 5。背包搜尋的簡寫形式—腳本函數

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
