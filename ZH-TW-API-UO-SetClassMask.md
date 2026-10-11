[Українська](API-UO-SetClassMask) · [Русский](RU-API-UO-SetClassMask) · [English](EN-API-UO-SetClassMask) · [Deutsch](DE-API-UO-SetClassMask) · [Français](FR-API-UO-SetClassMask) · [Italiano](IT-API-UO-SetClassMask) · [Español](ES-API-UO-SetClassMask) · [繁體中文](ZH-TW-API-UO-SetClassMask) · [日本語](JA-API-UO-SetClassMask) · [한국어](KO-API-UO-SetClassMask)

# UO.SetClassMask

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.SetClassMask(object? arg0, object? arg1);
int UO.SetClassMask(object? arg0, object? arg1, object? arg2);
```

建立 classMask 的自訂裝置類別或將其替換為 UO.AttackNearest。你選擇一個名字和graphic/type東西；不需要內建職位名稱。

## 參數

- `name` — 包含您姓名的非空字串，例如「DTMH」、「my_group」、「archer_with_shield」。大小寫並不重要，邊緣周圍的空間被刪除。 | , ;禁止：這些是優先權分隔符號。 any/all/-1 保留用於停用過濾器。
- `required` — 一個 type，替代方案的平面數組或強制組的數組。每組都是 type 或平面數組。每組至少需要一件東西；不允許空的必需組。每個type都是一個int/數字/十六進位字串1..65534。不接受比組數組更深的嵌套。這些是graphic的東西，不是serial也不是body字符。
- `forbidden` — 可選的 type 或非法類型的平面數組。預設沒有違禁物品；也允許使用空數組。如果佩戴任何此類物品，則該規則不符。相同的邊界1..65534; -1/此處不接受任何內容。完全禁止強制組的所有替代方案是不可能的。

## 傳回值

int 1 - 規則已檢查並記錄。無效的類型/名稱/空的必需群組/不一致會導致腳本錯誤，可以透過 try/CATCH 捕獲；先前的規則仍然存在。不返回serial或找到的字符，並且不發動攻擊。

## 行為

- 該名稱是自訂標籤，而不是伺服器職業。您可以將規則稱為 DTMH、my_group 或任何其他單字。引擎不會透過角色名稱確定伺服器上的技能/等級。
- 在必需的情況下，一個 type 或平面數組至少意味著列表中的一項。一組組意味著：每個組中至少需要一件東西。例如，[皮革，法杖]需要皮革和法杖。這是一組替代品，並不要求穿著列出的整個衣櫃。
- 任何因禁止佩戴的物品都會將該角色排除在此規則之外，即使滿足了要求的物品。皮革加禁鏈不符合皮革規則。其他規則仍在測試中。
- 僅計算在1..24 層佩戴的裝載物品（背包21 除外）。背包/胸部、支架25、雜誌26..28和銀行29的內容不被視為服裝。比較graphic/type；這裡沒有使用serial、名稱和hue這些東西。
- 如果沒有載入適當的設備，則清單不符。如果伺服器尚未傳送設備，則本機資料中不存在禁止項並不能證明其在伺服器上不存在。客戶端不會猜測隱藏資料。
- 規則屬於一個運行時腳本，包括其函數和包含；不會轉移到其他獨立啟動，也不會保存在設定檔中。再次開始時，請重新定義它們，例如透過一般設定流程。只有在新資料完全驗證後，重複的SetClassMask才會取代同名規則。
- 數組在註冊期間被複製。改變原始數組並不會改變規則：重複SetClassMask。多個匹配規則依照classMask中名字的順序解析。沒有標準的服務生服裝桌。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。 DTMH：自己的無鏈皮膚-直接腳本

**參數與執行流程：**

- DTMH - 只是你的名字。 myLeather/forbiddenChain中的值是範例：用您伺服器真實的graphic替換/補充。平面列表意味著OR，而不是全套。

```csharp
var myLeather = Gear(0x13C4, 0x13C7);
var forbiddenChain = Gear(0x13BF, 0x13C0);
UO.SetClassMask("DTMH", myLeather, forbiddenChain);
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "DTMH", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("leather_enemy", enemy);
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。你的名字、你的東西和攻擊順序——腳本的功能

**參數與執行流程：**

- 首先選擇DTMH；只有當沒有合適的DTMH-重型時，然後獵人。 10 單元上的DTMH 優先於2 單元上的重度。若要反轉順序，請更改行classMask。在兩個DTMH中，選出最接近的一個。
- Gear 是完全簡化的使用者功能C#，而不是一個單獨的指令UO。 Gear(leather, staves) 中的兩個陣列形成兩個所需的群組。為皮革添加一種類型可以擴大選擇範圍；不需要穿兩件皮革製品。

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
```

### 3。透過變數宣告所需的全套類型 - 腳本類

**參數與執行流程：**

- 宣告變數 required[1] 建立兩個具有索引 0 和 1 的元素。兩個嵌套組需要軀幹和武器；扁平 [torsoType,weaponType] 表示軀幹或武器。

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
        dynamic[] required = new dynamic[checked((int)(1) + 1)];
        dynamic[] torso = new dynamic[checked((int)(0) + 1)];
        dynamic[] weapon = new dynamic[checked((int)(0) + 1)];
        torso[0] = 0x13C4;
        weapon[0] = 0x0DF0;
        required[0] = torso;
        required[1] = weapon;
        UO.SetClassMask("мой_комплект", required);
        var enemy = UO.AttackNearest(5, 6, -1, 4, true, -1, "мой_комплект", true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("outfit_enemy", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4。在下次攻擊之前按照規則更換衣服 - 直接腳本

**參數與執行流程：**

- 重新註冊會替換規則的副本。舊名稱保持不變，因此無需重寫優先級行。

```csharp
dynamic[] allowed = new dynamic[checked((int)(0) + 1)];
allowed[0] = 0x13B2;
UO.SetClassMask("приоритетный", allowed);
allowed[0] = 0x0F50;
UO.SetClassMask("приоритетный", allowed);
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "приоритетный", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("updated_outfit", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
