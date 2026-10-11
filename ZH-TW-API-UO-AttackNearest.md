[Українська](API-UO-AttackNearest) · [Русский](RU-API-UO-AttackNearest) · [English](EN-API-UO-AttackNearest) · [Deutsch](DE-API-UO-AttackNearest) · [Français](FR-API-UO-AttackNearest) · [Italiano](IT-API-UO-AttackNearest) · [Español](ES-API-UO-AttackNearest) · [繁體中文](ZH-TW-API-UO-AttackNearest) · [日本語](JA-API-UO-AttackNearest) · [한국어](KO-API-UO-AttackNearest)

# UO.AttackNearest

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.AttackNearest(object? arg0);
int UO.AttackNearest(object? arg0, object? arg1);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
```

選擇一個合適的戰鬥目標並將其傳遞給攻擊處理程序。過濾器限制可接受的字元；自訂classMask設定設備和類別優先級，最近的-類別內的選擇。

## 參數

- `notoriety` — 與從伺服器接收的角色的關係狀態： 0 - 未知， 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 - 刀槍不入。數字表示一種狀態； ”5|6" 或數字數組 - 以上任何一個。這不是衣服或班級的顏色。負數（通常 -1), 0xFFFF、「any」、空字串或空數組分別停用此過濾器。沒有有效數字的無效字串找不到任何人。狀態的順序不設定優先順序。篩選 5 選擇敵人，而不是自動選擇任何人 NPC/怪物;實際值取決於伺服器。
- `distance` — 單元格中的水平半徑（含）：5 允許距離 0..5。距離為 max(abs(dx),abs(dy))，因此相鄰對角線也是 1。預設情況下或如果數字為負數，則採用UO.FindDistance()而非無限搜尋。 0 留下相同的 X/Y 單元。不是路線的長度；此參數不檢查障礙物和地板。
- `body` - 角色身體的圖形/NPC，而不是特定角色的ID，也不是所穿盔甲的type。數字、十六進位字串、字串「0x0190|0x0191」或數字陣列。 0x0190 (400) - 人類男性； 0x0191 (401) - 女性人類。面具將兩個身體結合在一起。此清單不會自動包含其他種族、幽靈或變形；標準圖形體類型表。負數（預設為 -1）、0xFFFF、「任意」、空字串或單獨的空數組 - 任何主體。沒有有效數字的未知文字會產生空結果。
- `maxZ` — 最大絕對值（目標的 Z - 自己角色的 Z），包含在內，以世界 Z 單位表示。這不是樓層數或 X/Y 單元格數。 maxZ=4 與 Z 玩家10 允許 Z 目標 6..14；0 要求高度完全相同。預設情況下/對於負數，採用UO.FindVertical()。在樓梯上，相等的 Z 可以消除所需的目標。即使 Z 值有很小的差異也不能證明地板的可及性。
- `nearest` - true/1 預設選擇最接近的匹配字元；較小的serial允許相等的距離。 false/0 保留客戶端列表順序中第一個匹配的對象，不選擇最遠的一個。對於classMask，先應用類別優先權，然後套用類別內距離。
- `color` — mobile 本身的色調：int 或數字/十六進位字串。負數（預設為-1）和0xFFFF - 任何hue； 0 恰好是 hue 0，而不是任何值。不是惡名昭彰的顏色或衣服的顏色。此參數不檢查所配戴物品的顏色。
- `classMask` — 在同一腳本執行時由 UO.SetClassMask 預先定義的規則名稱。例如，「DTMH|獵人|備用」－從左到右優先；也允許使用字串陣列。任何名稱，大小寫都不重要。行分隔符號：|、逗號或;。清單中的任何未知名稱/空元素都會取消選擇整個選擇：結果0，無攻擊。這不是數字位遮罩：7並不意味著三個類別。缺少參數 -1、「-1」、「any」、「all」或空字串會單獨停用類別過濾器。法師/坦克/弓箭手不是內建的：如果不註冊這些規則，就不會有比賽。
- `aliveOnly` - true/1 排除具有 IsDead != 0 的手機； false/0預設不加入該條件。不將HP與零比較，不搜尋屍體物品，不保證目標被召喚後仍活著。
- `visibleOnly` - true/1 根據當前狀態ClassicUO要求IsVisible=1；false/0 預設不新增條件。這是載入物件對客戶端的可見性，而不是牆壁/視線檢查。對於幾何檢查，有一個單獨的帶有座標的UO.CheckLOS；伺服器仍可能拒絕該操作。

## 傳回值

int - serial 選擇mobile，或當沒有適當的目標或classMask 無效時選擇0。這不是1/0標誌，不是body/type，也不是罷工的距離或確認。檢查敵人！ = 0;敵人 == true 在 C# 中無效：int 無法與 bool 進行比較。如果ID非零，ClassicUO處理程序仍然可以顯示無辜攻擊的確認；伺服器可能會拒絕該操作。

## 行為

- 本地搜尋：僅限已下載的手機。考虑Ignore； self 被排除在外，支持它的命令中显式的 includeSelf=true 除外。容器和物品不是移動設備。
- 這些條件一起適用 (AND)。 body/恶名内的有效替代方案通过OR组合。搜尋不會改變 FindItem、FindCount 和 GetFoundItems。
- 在 body/notoriety 中，具有有效数字的掩码恰好使用这些：“any|5”仍然将其限制为值5。有效数字旁边的空白/无效元素将被忽略。如果沒有限制，則單獨傳遞-1。不要将此规则应用于classMask：未知类名拒绝整个列表。
- 團隊不會打開世界區域，不會跑向球門，也不檢查路線的通行性。在選擇和伺服器處理之間，世界的狀態可能會發生變化。
- true和1的傳輸對於標誌來說是等效的，false和0也是如此。其他非零數也轉換為true，但8/9不是單獨的模式；使用透明true/false。
- 該名稱是自訂標籤，而不是伺服器職業。您可以將規則稱為 DTMH、my_group 或任何其他單字。引擎不會透過角色名稱確定伺服器上的技能/等級。
- 在必需的情況下，一個 type 或平面數組至少意味著列表中的一項。一組組意味著：每個組中至少需要一件東西。例如，[皮革，法杖]需要皮革和法杖。這是一組替代品，並不要求穿著列出的整個衣櫃。
- 任何因禁止佩戴的物品都會將該角色排除在此規則之外，即使滿足了要求的物品。皮革加禁鏈不符合皮革規則。其他規則仍在測試中。
- 僅計算在1..24 層佩戴的裝載物品（背包21 除外）。背包/胸部、支架25、雜誌26..28和銀行29的內容不被視為服裝。比較graphic/type；這裡沒有使用serial、名稱和hue這些東西。
- 如果沒有載入適當的設備，則清單不符。如果伺服器尚未傳送設備，則本機資料中不存在禁止項並不能證明其在伺服器上不存在。客戶端不會猜測隱藏資料。
- 規則屬於一個運行時腳本，包括其函數和包含；不會轉移到其他獨立啟動，也不會保存在設定檔中。再次開始時，請重新定義它們，例如透過一般設定流程。只有在新資料完全驗證後，重複的SetClassMask才會取代同名規則。
- 數組在註冊期間被複製。改變原始數組並不會改變規則：重複SetClassMask。多個匹配規則依照classMask中名字的順序解析。沒有標準的服務生服裝桌。
- 支援1..9位置參數。你可以跳過尾巴；要設定classMask，必須傳遞前六個參數。使用命名var查看各個位置的意義。
- 選擇一個目標並發送一次攻擊。這不是自動戰鬥循環。如果沒有classMask，則不會執行裝置過濾和項目讀取。
- 首先是一般過濾器，然後是從左到右的優先級，然後是最近的。 nearest=false 仍然保留類別優先權，但在第一個符合類別中，它選擇客戶端清單中的第一個 mobile。
- 搜尋名稱/標題中的子字串的舊嘗試已被裝置規則取代。將此類腳本移至顯式 SetClassMask；角色的名字不再將他識別為特定類別。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。五個牢房中最近的敵人：簡短形式 - 直接腳本

**參數與執行流程：**

- body=-1, maxZ=FindVertical(), nearest=true, color=-1, classMask 殘疾人士, aliveOnly=false, visibleOnly=false。為了確保排除死者，請使用下面的完整表格。

```csharp
var enemy = UO.AttackNearest(5, 5);
if (Truth(enemy == 0))
{
    return null;
}
UO.AddObject("combat_target", enemy);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。僅給定主體和相同高度：所有沒有類別的標誌 - 腳本函數

**參數與執行流程：**

- maxZ=0對於嚴格的高度比較很有用，但可能會在步驟中切斷目標。 visibleOnly 不檢查牆壁。所有九個參數均已簽名；返回ID，而不是true。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = "5|6";
    var radius = 8;
    var bodies = "0x0190|0x0191";
    var heightTolerance = 0;
    dynamic chooseNearest = true;
    var bodyHue = -1;
    var equipmentClasses = -1;
    dynamic requireAlive = true;
    dynamic requireVisible = true;
    var enemy = UO.AttackNearest(status, radius, bodies, heightTolerance, chooseNearest, bodyHue, equipmentClasses, requireAlive, requireVisible);
    if (Truth(enemy != 0))
    {
        UO.AddObject("enemy_same_height", enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。你自己的名字，你自己的東西和攻擊順序 - 場景類

**參數與執行流程：**

- 首先選擇DTMH；只有當沒有合適的DTMH-重型時，然後獵人。 10 單元上的DTMH 優先於2 單元上的重度。若要反轉順序，請更改行classMask。在兩個DTMH中，選出最接近的一個。
- Gear 是完全簡化的使用者功能C#，而不是一個單獨的指令UO。 Gear(leather, staves) 中的兩個陣列形成兩個所需的群組。為皮革添加一種類型可以擴大選擇範圍；不需要穿兩件皮革製品。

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
        var leather = Gear(0x13C4, 0x13C7);
        var staves = Gear(0x0DF0, 0x0E81);
        var chain = Gear(0x13BF, 0x13C0);
        var plate = Gear(0x1415, 0x1411);
        var bows = Gear(0x13B2, 0x0F50);
        UO.SetClassMask("DTMH", Gear(leather, staves), chain);
        UO.SetClassMask("охотник", bows);
        UO.SetClassMask("тяжёлый", plate);
        var notoriety = "5|6";
        var distance = 12;
        var body = -1;
        var maxZ = 8;
        dynamic nearest = true;
        var color = -1;
        var classMask = "DTMH|тяжёлый|охотник";
        dynamic aliveOnly = true;
        dynamic visibleOnly = true;
        var enemy = UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly);
        if (Truth(enemy == 0))
        {
            UO.Print("No matching enemy; no attack sent");
            return null;
        }

        UO.AddObject("selected_enemy", enemy);
        return null;
    }

    dynamic Gear(params dynamic[] values)
    {
        return values;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4。最近= false：清單中的第一個，而不是最遠的 - 直接腳本

**參數與執行流程：**

- 10 是半徑，4 是允許差異 Z，標誌禁用顏色後的 -1 和classMask。在世界更新之間，不保證客戶端清單的順序。對於可預測的接近度，請使用 true。

```csharp
dynamic sortByDistance = false;
var target = UO.AttackNearest(5, 10, -1, 4, sortByDistance, -1, -1, true, true);
if (Truth(target == 0))
{
    return null;
}
UO.AddObject("current_enemy", target);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5。重新排序使用者群組 - 腳本函數

**參數與執行流程：**

- 僅標籤的順序變更：無需在客戶端新增新的服裝表或名稱。為了防止回退到一個較重的任務上，請將其從優先順序中刪除。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leather = Gear(0x13C4, 0x13C7);
    var staves = Gear(0x0DF0, 0x0E81);
    var chain = Gear(0x13BF, 0x13C0);
    var plate = Gear(0x1415, 0x1411);
    var bows = Gear(0x13B2, 0x0F50);
    UO.SetClassMask("DTMH", Gear(leather, staves), chain);
    UO.SetClassMask("охотник", bows);
    UO.SetClassMask("тяжёлый", plate);
    var priority = "охотник|DTMH|тяжёлый";
    var enemy = UO.AttackNearest(5, 12, -1, 8, true, -1, priority, true, true);
    if (Truth(enemy != 0))
    {
        UO.AddObject("priority_enemy", enemy);
    }

    return null;
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
