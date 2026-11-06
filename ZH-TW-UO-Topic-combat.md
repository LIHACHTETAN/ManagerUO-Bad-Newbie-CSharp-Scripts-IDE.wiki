[Українська](UO-Topic-combat) · [Русский](RU-UO-Topic-combat) · [English](EN-UO-Topic-combat) · [Deutsch](DE-UO-Topic-combat) · [Français](FR-UO-Topic-combat) · [Italiano](IT-UO-Topic-combat) · [Español](ES-UO-Topic-combat) · [繁體中文](ZH-TW-UO-Topic-combat) · [日本語](JA-UO-Topic-combat) · [한국어](KO-UO-Topic-combat)

# 戰鬥

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

詳細命令頁面: [UO.LastAttack](ZH-TW-API-UO-LastAttack) · [UO.WarTargetID](ZH-TW-API-UO-WarTargetID)

攻擊、戰鬥模式、武器能力和繃帶治療。客戶端的請求和伺服器採取的操作是不同的。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| Attack | [UO.Attack](ZH-TW-UO-Topic-combat#uoattack-1) |
| AttackNearest | [UO.AttackNearest](ZH-TW-UO-Topic-combat#uoattacknearest) |
| LastAttack | [UO.LastAttack](ZH-TW-UO-Topic-combat#uolastattack) |
| WarMode | [UO.WarMode](ZH-TW-UO-Topic-combat#uowarmode) |
| WarTarget | [UO.WarTargetID](ZH-TW-UO-Topic-combat#uowartargetid) |
| 武器能力 | [UO.GetWeaponAbilities](ZH-TW-UO-Topic-combat#uogetweaponabilities-1) · [UO.GetAbilityID](ZH-TW-UO-Topic-combat#uogetabilityid) · [UO.GetAbilityName](ZH-TW-UO-Topic-combat#uogetabilityname) · [UO.GetActiveAbility](ZH-TW-UO-Topic-combat#uogetactiveability) |
| Primary Ability | [UO.UsePrimaryAbility](ZH-TW-UO-Topic-combat#uouseprimaryability) |
| Secondary Ability | [UO.UseSecondaryAbility](ZH-TW-UO-Topic-combat#uousesecondaryability) |
| Special Moves | [UO.Specmove](ZH-TW-UO-Topic-combat#uospecmove) |
| BandageSelf | [UO.BandageSelf](ZH-TW-UO-Topic-combat#uobandageself) |

<a id="все-команды-темы"></a>
## 所有主題命令

### Attack

[UO.Attack](ZH-TW-UO-Topic-combat#uoattack-1) · [UO.AttackNearest](ZH-TW-UO-Topic-combat#uoattacknearest) · [UO.LastAttack](ZH-TW-UO-Topic-combat#uolastattack) · [UO.WarMode](ZH-TW-UO-Topic-combat#uowarmode) · [UO.IsWarMode](ZH-TW-UO-Topic-combat#uoiswarmode) · [UO.SetWarMode](ZH-TW-UO-Topic-combat#uosetwarmode) · [UO.WarTargetID](ZH-TW-UO-Topic-combat#uowartargetid)

### 武器能力

[UO.GetWeaponAbilities](ZH-TW-UO-Topic-combat#uogetweaponabilities-1) · [UO.GetAbilityID](ZH-TW-UO-Topic-combat#uogetabilityid) · [UO.GetAbilityName](ZH-TW-UO-Topic-combat#uogetabilityname) · [UO.GetActiveAbility](ZH-TW-UO-Topic-combat#uogetactiveability) · [UO.UseAbility](ZH-TW-UO-Topic-combat#uouseability) · [UO.UsePrimaryAbility](ZH-TW-UO-Topic-combat#uouseprimaryability) · [UO.UseSecondaryAbility](ZH-TW-UO-Topic-combat#uousesecondaryability) · [UO.Specmove](ZH-TW-UO-Topic-combat#uospecmove)

### BandageSelf

[UO.BandageSelf](ZH-TW-UO-Topic-combat#uobandageself)

## 自訂設備類別

[UO.SetClassMask](ZH-TW-UO-Topic-combat#uosetclassmask) · [UO.ClearClassMask](ZH-TW-UO-Topic-combat#uoclearclassmask) · [UO.AttackNearest](ZH-TW-UO-Topic-combat#uoattacknearest)

團體名稱和穿戴物品類型由腳本指定；名稱順序透過`|`指定優先順序。

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.Attack

[參數、結果及所有場景](ZH-TW-UO-Topic-combat#uoattack-1)

```csharp
var selected = UO.LastTarget();
var allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true);
var i = 0;
while (Truth(i < ArrayLength(allowed)))
{
    if (Truth(allowed[i] == selected))
    {
        UO.Attack(selected);
        return null;
    }
    i += 1;
}
UO.Print("Selected target does not pass the filters");

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetWeaponAbilities

[參數、結果及所有場景](ZH-TW-UO-Topic-combat#uogetweaponabilities-1)

```csharp
var abilities = UO.GetWeaponAbilities();
UO.Print(UO.GetArrayLength(abilities));
```

## 完整指令說明

---

<a name="uo-attack"></a>
## UO.Attack

[Українська](UO-Topic-combat#uoattack-1) · [Русский](RU-UO-Topic-combat#uoattack-1) · [English](EN-UO-Topic-combat#uoattack-1) · [Deutsch](DE-UO-Topic-combat#uoattack-1) · [Français](FR-UO-Topic-combat#uoattack-1) · [Italiano](IT-UO-Topic-combat#uoattack-1) · [Español](ES-UO-Topic-combat#uoattack-1) · [繁體中文](ZH-TW-UO-Topic-combat#uoattack-1) · [日本語](JA-UO-Topic-combat#uoattack-1) · [한국어](KO-UO-Topic-combat#uoattack-1)

<a name="uo-attack-c-簽章"></a>
### C# 簽章

```csharp
void UO.Attack(object? objID);
```

將攻擊請求定向到特定的serial。適合當目標已被使用者選擇或被其他團隊找到時；這裡沒有按服裝/距離進行獨立搜尋。

<a name="uo-attack-參數"></a>
### 參數

- `objID` — 序號 mobile：int、十進位/十六進位字串或可解析的物件名稱（例如 lasttarget 或名稱 AddObject）。不是 graphic/type 或类名。必需的参数； 0不是停止战斗的命令。若要選擇沒有 ID 的目標，請使用搜尋或遊戲目標。

<a name="uo-attack-傳回值"></a>
### 傳回值

void - 沒有值。將 UO.Attack(enemy) 寫在單獨的行上，而不是 var result=UO.Attack(...)。結束通話並不確認命中、損壞或伺服器接受。

<a name="uo-attack-行為"></a>
### 行為

- 挑戰本身不會擊退死亡、遙遠、self、盟友、空serial或物品。檢查選定的目標；優選地從GetMobiles/FindMan過濾mobile。
- 腳本請求不會開啟 GUI 的犯罪行為確認視窗。它會更新 LastAttack/NewTargetSystemSerial 並送出攻擊請求；是否接受及其後果由伺服器決定。手動 GUI 攻擊仍保留設定的確認。
- 此命令不會啟用 WarMode、不會雙擊滑鼠、不會規劃路線，也不會啟動重複攻擊循環。戰鬥模式和後續戰鬥的處理取決於伺服器。
- 對於具有未知物件名稱的字串，可能會發生解析錯誤。測試Exists證明了某個物體的存在，但並不能證明它是mobile；GetMobiles由手機給出。

<a name="uo-attack-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-attack-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.Attack");
UO.Attack(UO.LastTarget());
```

<a name="uo-attack-1檢查後攻擊最後選擇的即時目標---直接腳本"></a>
#### 1。檢查後攻擊最後選擇的即時目標 - 直接腳本

**參數與執行流程：**

- lasttarget可以是一個物品或一個友方角色。允許清單不包括這些情況； Attack 最多被呼叫一次。

```csharp
var selected = UO.LastTarget();
var allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true);
var i = 0;
while (Truth(i < ArrayLength(allowed)))
{
    if (Truth(allowed[i] == selected))
    {
        UO.Attack(selected);
        return null;
    }
    i += 1;
}
UO.Print("Selected target does not pass the filters");

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-attack-2首先找到敵人然後在高度可用時攻擊---腳本功能"></a>
#### 2。首先找到敵人，然後在高度可用時攻擊 - 腳本功能

**參數與執行流程：**

- FindMan返回serial並且不攻擊。單獨加入IsDead檢查是因為FindMan沒有aliveOnly。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var enemy = UO.FindMan(5, 6, true, 4, -1, -1, false);
    if (Truth(enemy == 0))
    {
        return null;
    }

    if (Truth(UO.IsDead(enemy) == 0))
    {
        UO.AddObject("enemy", enemy);
        UO.Attack(enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-attack-3具有單獨幾何檢查的最近目標---場景類"></a>
#### 3。具有單獨幾何檢查的最近目標 - 場景類

**參數與執行流程：**

- GetMobiles 已依最接近的=true 排序。如果第一個目標前面有一道牆，則檢查下一個目標；visibleOnly的存在本身並不能取代CheckLOS。伺服器驗證可能會有所不同。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true);
        var i = 0;
        while (Truth(i < ArrayLength(targets)))
        {
            var enemy = targets[i];
            if (Truth(UO.CheckLOS(UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum())))
            {
                UO.Attack(enemy);
                return null;
            }

            i += 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-attack-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-attack-uoattackobjid--uoattackany"></a>
#### `UO.Attack(objID)` — `UO.Attack(Any)`

**參數:** `objID` (Any/Integer/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Attack`](ZH-TW-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeattack): `bridge.Attack(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "attack": bridge.Attack(Arg(0)); return InjectionValue.Unit;
```

<a name="uo-attack-uoattackobjid--uoattackinteger"></a>
#### `UO.Attack(objID)` — `UO.Attack(Integer)`

**參數:** `objID` (Any/Integer/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Attack`](ZH-TW-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoattack).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Attack`](ZH-TW-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeattack): `bridge.Attack(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Attack(int id) => bridge.Attack(id);
```

<a name="uo-attack-uoattackobjid--uoattackstring"></a>
#### `UO.Attack(objID)` — `UO.Attack(String)`

**參數:** `objID` (Any/Integer/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Attack`](ZH-TW-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoattack).
- [`InjectionScript.Runtime.InjectionApiUO.Attack`](ZH-TW-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoattack): `Attack(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Attack(string id) => Attack(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-attacknearest"></a>
## UO.AttackNearest

[Українська](UO-Topic-combat#uoattacknearest) · [Русский](RU-UO-Topic-combat#uoattacknearest) · [English](EN-UO-Topic-combat#uoattacknearest) · [Deutsch](DE-UO-Topic-combat#uoattacknearest) · [Français](FR-UO-Topic-combat#uoattacknearest) · [Italiano](IT-UO-Topic-combat#uoattacknearest) · [Español](ES-UO-Topic-combat#uoattacknearest) · [繁體中文](ZH-TW-UO-Topic-combat#uoattacknearest) · [日本語](JA-UO-Topic-combat#uoattacknearest) · [한국어](KO-UO-Topic-combat#uoattacknearest)

<a name="uo-attacknearest-c-簽章"></a>
### C# 簽章

```csharp
int UO.AttackNearest(object? notoriety);
int UO.AttackNearest(object? notoriety, object? distance);
int UO.AttackNearest(object? notoriety, object? distance, object? body);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color, object? classMask);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color, object? classMask, object? aliveOnly);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color, object? classMask, object? aliveOnly, object? visibleOnly);
```

選擇一個合適的戰鬥目標並將其傳遞給攻擊處理程序。過濾器限制可接受的字元；自訂classMask設定設備和類別優先級，最近的-類別內的選擇。

<a name="uo-attacknearest-參數"></a>
### 參數

- `notoriety` — 與從伺服器接收的角色的關係狀態： 0 - 未知， 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 - 刀槍不入。數字表示一種狀態； ”5|6" 或數字數組 - 以上任何一個。這不是衣服或班級的顏色。負數（通常 -1), 0xFFFF、「any」、空字串或空數組分別停用此過濾器。沒有有效數字的無效字串找不到任何人。狀態的順序不設定優先順序。篩選 5 選擇敵人，而不是自動選擇任何人 NPC/怪物;實際值取決於伺服器。
- `distance` — 單元格中的水平半徑（含）：5 允許距離 0..5。距離為 max(abs(dx),abs(dy))，因此相鄰對角線也是 1。預設情況下或如果數字為負數，則採用UO.FindDistance()而非無限搜尋。 0 留下相同的 X/Y 單元。不是路線的長度；此參數不檢查障礙物和地板。
- `body` - 角色身體的圖形/NPC，而不是特定角色的ID，也不是所穿盔甲的type。數字、十六進位字串、字串「0x0190|0x0191」或數字陣列。 0x0190 (400) - 人類男性； 0x0191 (401) - 女性人類。面具將兩個身體結合在一起。此清單不會自動包含其他種族、幽靈或變形；標準圖形體類型表。負數（預設為 -1）、0xFFFF、「任意」、空字串或單獨的空數組 - 任何主體。沒有有效數字的未知文字會產生空結果。
- `maxZ` — 最大絕對值（目標的 Z - 自己角色的 Z），包含在內，以世界 Z 單位表示。這不是樓層數或 X/Y 單元格數。 maxZ=4 與 Z 玩家10 允許 Z 目標 6..14；0 要求高度完全相同。預設情況下/對於負數，採用UO.FindVertical()。在樓梯上，相等的 Z 可以消除所需的目標。即使 Z 值有很小的差異也不能證明地板的可及性。
- `nearest` - true/1 預設選擇最接近的匹配字元；較小的serial允許相等的距離。 false/0 保留客戶端列表順序中第一個匹配的對象，不選擇最遠的一個。對於classMask，先應用類別優先權，然後套用類別內距離。
- `color` — mobile 本身的色調：int 或數字/十六進位字串。負數（預設為-1）和0xFFFF - 任何hue； 0 恰好是 hue 0，而不是任何值。不是惡名昭彰的顏色或衣服的顏色。此參數不檢查所配戴物品的顏色。
- `classMask` — 在同一腳本執行時由 UO.SetClassMask 預先定義的規則名稱。例如，「DTMH|獵人|備用」－從左到右優先；也允許使用字串陣列。任何名稱，大小寫都不重要。行分隔符號：|、逗號或;。清單中的任何未知名稱/空元素都會取消選擇整個選擇：結果0，無攻擊。這不是數字位遮罩：7並不意味著三個類別。缺少參數 -1、「-1」、「any」、「all」或空字串會單獨停用類別過濾器。法師/坦克/弓箭手不是內建的：如果不註冊這些規則，就不會有比賽。
- `aliveOnly` - true/1 排除具有 IsDead != 0 的手機； false/0預設不加入該條件。不將HP與零比較，不搜尋屍體物品，不保證目標被召喚後仍活著。
- `visibleOnly` - true/1 根據當前狀態ClassicUO要求IsVisible=1；false/0 預設不新增條件。這是載入物件對客戶端的可見性，而不是牆壁/視線檢查。對於幾何檢查，有一個單獨的帶有座標的UO.CheckLOS；伺服器仍可能拒絕該操作。

<a name="uo-attacknearest-傳回值"></a>
### 傳回值

int - serial 選擇mobile，或當沒有適當的目標或classMask 無效時選擇0。這不是1/0標誌，不是body/type，也不是罷工的距離或確認。檢查敵人！ = 0;敵人 == true 在 C# 中無效：int 無法與 bool 進行比較。如果ID非零，ClassicUO處理程序仍然可以顯示無辜攻擊的確認；伺服器可能會拒絕該操作。

<a name="uo-attacknearest-行為"></a>
### 行為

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

<a name="uo-attacknearest-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-attacknearest-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.AttackNearest(5, 5);
UO.Print("AttackNearest: " + Convert.ToString(result));
```

<a name="uo-attacknearest-1五個牢房中最近的敵人簡短形式---直接腳本"></a>
#### 1。五個牢房中最近的敵人：簡短形式 - 直接腳本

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

<a name="uo-attacknearest-2僅給定主體和相同高度所有沒有類別的標誌---腳本函數"></a>
#### 2。僅給定主體和相同高度：所有沒有類別的標誌 - 腳本函數

**參數與執行流程：**

- maxZ=0對於嚴格的高度比較很有用，但可能會在步驟中切斷目標。 visibleOnly 不檢查牆壁。所有九個參數均已簽名；返回ID，而不是true。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-attacknearest-3你自己的名字你自己的東西和攻擊順序---場景類"></a>
#### 3。你自己的名字，你自己的東西和攻擊順序 - 場景類

**參數與執行流程：**

- 首先選擇DTMH；只有當沒有合適的DTMH-重型時，然後獵人。 10 單元上的DTMH 優先於2 單元上的重度。若要反轉順序，請更改行classMask。在兩個DTMH中，選出最接近的一個。
- Gear 是完全簡化的使用者功能C#，而不是一個單獨的指令UO。 Gear(leather, staves) 中的兩個陣列形成兩個所需的群組。為皮革添加一種類型可以擴大選擇範圍；不需要穿兩件皮革製品。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<a name="uo-attacknearest-4最近-false清單中的第一個而不是最遠的---直接腳本"></a>
#### 4。最近= false：清單中的第一個，而不是最遠的 - 直接腳本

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

<a name="uo-attacknearest-5重新排序使用者群組---腳本函數"></a>
#### 5。重新排序使用者群組 - 腳本函數

**參數與執行流程：**

- 僅標籤的順序變更：無需在客戶端新增新的服裝表或名稱。為了防止回退到一個較重的任務上，請將其從優先順序中刪除。

```csharp
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-attacknearest-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-attacknearest-uoattacknearestnotoriety--uoattacknearestany"></a>
#### `UO.AttackNearest(notoriety)` — `UO.AttackNearest(Any)`

**參數:** `notoriety` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](ZH-TW-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-attacknearest).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuocompactattacknearest): `CompactAttackNearest(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="uo-attacknearest-uoattacknearestnotoriety-distance--uoattacknearestanyany"></a>
#### `UO.AttackNearest(notoriety, distance)` — `UO.AttackNearest(Any,Any)`

**參數:** `notoriety` (Any), `distance` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](ZH-TW-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-attacknearest).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuocompactattacknearest): `CompactAttackNearest(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="uo-attacknearest-uoattacknearestnotoriety-distance-body--uoattacknearestanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body)` — `UO.AttackNearest(Any,Any,Any)`

**參數:** `notoriety` (Any), `distance` (Any), `body` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](ZH-TW-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-attacknearest).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuocompactattacknearest): `CompactAttackNearest(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz--uoattacknearestanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ)` — `UO.AttackNearest(Any,Any,Any,Any)`

**參數:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](ZH-TW-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-attacknearest).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuocompactattacknearest): `CompactAttackNearest(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest--uoattacknearestanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest)` — `UO.AttackNearest(Any,Any,Any,Any,Any)`

**參數:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](ZH-TW-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-attacknearest).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuocompactattacknearest): `CompactAttackNearest(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color--uoattacknearestanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any)`

**參數:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](ZH-TW-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-attacknearest).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuocompactattacknearest): `CompactAttackNearest(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color-classmask--uoattacknearestanyanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any,Any)`

**參數:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any), `classMask` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](ZH-TW-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-attacknearest).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuocompactattacknearest): `CompactAttackNearest(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color-classmask-aliveonly--uoattacknearestanyanyanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any,Any,Any)`

**參數:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any), `classMask` (Any), `aliveOnly` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](ZH-TW-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-attacknearest).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuocompactattacknearest): `CompactAttackNearest(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color-classmask-aliveonly-visibleonly--uoattacknearestanyanyanyanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**參數:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any), `classMask` (Any), `aliveOnly` (Any), `visibleOnly` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](ZH-TW-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoregistercompactsearchapi-attacknearest).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuocompactattacknearest): `CompactAttackNearest(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-bandageself"></a>
## UO.BandageSelf

[Українська](UO-Topic-combat#uobandageself) · [Русский](RU-UO-Topic-combat#uobandageself) · [English](EN-UO-Topic-combat#uobandageself) · [Deutsch](DE-UO-Topic-combat#uobandageself) · [Français](FR-UO-Topic-combat#uobandageself) · [Italiano](IT-UO-Topic-combat#uobandageself) · [Español](ES-UO-Topic-combat#uobandageself) · [繁體中文](ZH-TW-UO-Topic-combat#uobandageself) · [日本語](JA-UO-Topic-combat#uobandageself) · [한국어](KO-UO-Topic-combat#uobandageself)

<a name="uo-bandageself-c-簽章"></a>
### C# 簽章

```csharp
void UO.BandageSelf();
```

將角色放置為UO.Wait目標並使用從背包中選擇的`0x0E21`類型繃帶。該操作由客戶端發送並由伺服器非同步執行。

<a name="uo-bandageself-參數"></a>
### 參數

沒有參數。

<a name="uo-bandageself-傳回值"></a>
### 傳回值

`void`。此方法不回到治療狀態，也不等待包紮完成。

<a name="uo-bandageself-行為"></a>
### 行為

- 運行時設定目標`Self`，然後在背包中搜尋與任何hue最接近的類型`0x0E21`匹配的物品並使用它。如果未找到繃帶，搜尋會將其報告到系統日誌；搜尋結果不會返回呼叫腳本。治療的可能性和結果取決於角色的伺服器狀態。

<a name="uo-bandageself-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-bandageself-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.BandageSelf");
UO.BandageSelf();
```

<a name="uo-bandageself-1使用背包中找到的繃帶為自己身上一次---直接腳本"></a>
#### 1。使用背包中找到的繃帶為自己身上一次。 - 直接腳本

**參數與執行流程：**

- 使用背包中找到的繃帶為自己身上一次。

```csharp
UO.BandageSelf();
```

<a name="uo-bandageself-2首先檢查連接然後調度操作呼叫不等待治療結束---腳本功能"></a>
#### 2。首先檢查連接，然後調度操作；呼叫不等待治療結束。 - 腳本功能

**參數與執行流程：**

- 首先檢查連接，然後調度操作；呼叫不等待治療結束。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.BandageSelf();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-bandageself-3此程序僅報告繃帶的使用情況並未報告治療的成功情況---腳本類"></a>
#### 3。此程序僅報告繃帶的使用情況，並未報告治療的成功情況。 - 腳本類

**參數與執行流程：**

- 此程序僅報告繃帶的使用情況，並未報告治療的成功情況。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ApplyBandage();
        return null;
    }

    void ApplyBandage()
    {
        UO.BandageSelf();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-bandageself-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-bandageself-uobandageself--uobandageself"></a>
#### `UO.BandageSelf()` — `UO.BandageSelf()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.BandageSelf`](ZH-TW-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuobandageself).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](ZH-TW-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuofindtype): `FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"))`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetSelf`](ZH-TW-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuowaittargetself): `WaitTargetSelf()`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuouseobject): `UseObject(foundBandages)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage("No bandages found.")`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void BandageSelf()

        {

            var foundBandages = FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"));

            if (foundBandages != string.Empty)

            {

                WaitTargetSelf();

                UseObject(foundBandages);

            }

            else

                SystemMessage("No bandages found.");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearclassmask"></a>
## UO.ClearClassMask

[Українська](UO-Topic-combat#uoclearclassmask) · [Русский](RU-UO-Topic-combat#uoclearclassmask) · [English](EN-UO-Topic-combat#uoclearclassmask) · [Deutsch](DE-UO-Topic-combat#uoclearclassmask) · [Français](FR-UO-Topic-combat#uoclearclassmask) · [Italiano](IT-UO-Topic-combat#uoclearclassmask) · [Español](ES-UO-Topic-combat#uoclearclassmask) · [繁體中文](ZH-TW-UO-Topic-combat#uoclearclassmask) · [日本語](JA-UO-Topic-combat#uoclearclassmask) · [한국어](KO-UO-Topic-combat#uoclearclassmask)

<a name="uo-clearclassmask-c-簽章"></a>
### C# 簽章

```csharp
int UO.ClearClassMask();
int UO.ClearClassMask(object? name);
```

刪除目前腳本運行時的一項自訂裝置規則或所有規則。在重新配置集或停用臨時優先權之前很有用。

<a name="uo-clearclassmask-參數"></a>
### 參數

- `name` — 傳遞給SetClassMask 的可選名稱。大小寫並不重要。如果沒有參數，則刪除此運行時的所有規則。這不是優先權字串：此處不允許使用“mage|tank”；一次刪除一個或不帶參數呼叫。

<a name="uo-clearclassmask-傳回值"></a>
### 傳回值

int — 已刪除規則的數量。名字1意味著刪除，0－沒有這樣的規則。如果沒有參數，則傳回 0..N，而不是布林標誌。因此，將整體結果與 > 0 進行比較，而不是與 true 進行比較。

<a name="uo-clearclassmask-行為"></a>
### 行為

- 不取消已發送的攻擊，也不停止腳本。不改变角色装备。
- 一旦刪除，下一個AttackNearest仍然不知道該名稱。也將其從classMask中刪除或重新註冊；未知的名稱會阻止所有選擇。
- 其他人的運行時間和他們的規則不受影響。對於沒有類別的常規搜尋使用 classMask=-1，不是一套空的強製衣服。

<a name="uo-clearclassmask-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-clearclassmask-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.ClearClassMask();
UO.Print("ClearClassMask: " + Convert.ToString(result));
```

<a name="uo-clearclassmask-1刪除臨時類別並使用剩餘的一個---直接腳本"></a>
#### 1。刪除臨時類別並使用剩餘的一個 - 直接腳本

**參數與執行流程：**

- 移除不會切換武器或結束戰鬥。它只會改變進一步的分類。

```csharp
UO.SetClassMask("временный", 0x13B2);
UO.SetClassMask("основной", 0x1415);
UO.ClearClassMask("временный");
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "основной", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("main_enemy", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clearclassmask-2為另一個任務重新建立所有規則---腳本函數"></a>
#### 2。為另一個任務重新建立所有規則 - 腳本函數

**參數與執行流程：**

- 已刪除 — 已刪除規則的數量。在同一運行時建立一個新集，無需重新啟動客戶端。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetClassMask("старый_набор", 0x13B2);
    var removed = UO.ClearClassMask();
    UO.SetClassMask("новый_набор", 0x0F50);
    var enemy = UO.AttackNearest(5, 8, -1, 4, true, -1, "новый_набор", true, true);
    if (Truth(enemy != 0))
    {
        UO.AddObject("new_enemy", enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clearclassmask-3重置規則並轉到正常的即時目標---場景類"></a>
#### 3。重置規則並轉到正常的即時目標 - 場景類

**參數與執行流程：**

- 不要傳遞遠程名稱：結果將是0。 -1 僅禁用衣服；其他過濾器繼續工作。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.SetClassMask("по_одежде", 0x13C4);
        UO.ClearClassMask();
        var classes = -1;
        var enemy = UO.AttackNearest(5, 5, -1, 4, true, -1, classes, true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("enemy_without_classes", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearclassmask-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-clearclassmask-uoclearclassmask--uoclearclassmask"></a>
#### `UO.ClearClassMask()` — `UO.ClearClassMask()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [ClearClassMask]`](ZH-TW-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoregisterclassmaskapi-clearclassmask).
- [`InjectionScript.Runtime.InjectionApiUO.ClearClassMask`](ZH-TW-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoclearclassmask): `ClearClassMask(null)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(ClearClassMask(null))
```

<a name="uo-clearclassmask-uoclearclassmaskname--uoclearclassmaskany"></a>
#### `UO.ClearClassMask(name)` — `UO.ClearClassMask(Any)`

**參數:** `name` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [ClearClassMask]`](ZH-TW-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoregisterclassmaskapi-clearclassmask).
- [`InjectionScript.Runtime.InjectionApiUO.ClearClassMask`](ZH-TW-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoclearclassmask): `ClearClassMask(ReadClassName(args[0]))`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadClassName`](ZH-TW-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoreadclassname): `ReadClassName(args[0])`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(ClearClassMask(ReadClassName(args[0])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getabilityid"></a>
## UO.GetAbilityID

[Українська](UO-Topic-combat#uogetabilityid) · [Русский](RU-UO-Topic-combat#uogetabilityid) · [English](EN-UO-Topic-combat#uogetabilityid) · [Deutsch](DE-UO-Topic-combat#uogetabilityid) · [Français](FR-UO-Topic-combat#uogetabilityid) · [Italiano](IT-UO-Topic-combat#uogetabilityid) · [Español](ES-UO-Topic-combat#uogetabilityid) · [繁體中文](ZH-TW-UO-Topic-combat#uogetabilityid) · [日本語](JA-UO-Topic-combat#uogetabilityid) · [한국어](KO-UO-Topic-combat#uogetabilityid)

<a name="uo-getabilityid-c-簽章"></a>
### C# 簽章

```csharp
int UO.GetAbilityID(object? abilityName);
```

解析ID客戶端目錄中的武器能力名稱或數字字串。

<a name="uo-getabilityid-參數"></a>
### 參數

- `abilityName` - string：名稱AbilityData，枚舉能力名稱，或十進位ID。比較名稱時會刪除空格/標點符號，且不區分大小寫。

<a name="uo-getabilityid-傳回值"></a>
### 傳回值

int 1..AbilityData.Abilities.Length - 已知能力； 0 是未知名稱、空規範化字串或目錄外的數字 ID。

<a name="uo-getabilityid-行為"></a>
### 行為

- ResolveClassicUOAbilityId 先解析十進位 int，然後比較規範化的目錄和枚舉名稱。該命令不會啟動該能力或檢查與當前武器的兼容性。

<a name="uo-getabilityid-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getabilityid-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.GetAbilityID("Armor Ignore");
UO.Print("GetAbilityID: " + Convert.ToString(result));
```

<a name="uo-getabilityid-1解析名稱---直接腳本"></a>
#### 1。解析名稱 - 直接腳本

**參數與執行流程：**

- 數字代表的是目錄的ID，而不是能力的使用。

```csharp
var id = UO.GetAbilityID("Armor Ignore");
UO.Print(Convert.ToString(id));
```

<a name="uo-getabilityid-2數字字串---腳本函數"></a>
#### 2。數字字串 - 腳本函數

**參數與執行流程：**

- 線 1 穿過解析器的數位路徑。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetAbilityID("1");
    UO.Print(Convert.ToString(id));
    return null;
}
```

<a name="uo-getabilityid-3未知名称---脚本类"></a>
#### 3。未知名称 - 脚本类

**參數與執行流程：**

- 缺少名稱會回傳 0。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var id = UO.GetAbilityID("unknown-example-ability");
        UO.Print(Convert.ToString(id));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getabilityid-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-getabilityid-uogetabilityidabilityname--uogetabilityidstring"></a>
#### `UO.GetAbilityID(abilityName)` — `UO.GetAbilityID(String)`

**參數:** `abilityName` (String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetAbilityID`](ZH-TW-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuogetabilityid).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`](ZH-TW-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeresolveability): `bridge.ResolveAbility(abilityName)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int GetAbilityID(string abilityName) => bridge.ResolveAbility(abilityName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getabilityname"></a>
## UO.GetAbilityName

[Українська](UO-Topic-combat#uogetabilityname) · [Русский](RU-UO-Topic-combat#uogetabilityname) · [English](EN-UO-Topic-combat#uogetabilityname) · [Deutsch](DE-UO-Topic-combat#uogetabilityname) · [Français](FR-UO-Topic-combat#uogetabilityname) · [Italiano](IT-UO-Topic-combat#uogetabilityname) · [Español](ES-UO-Topic-combat#uogetabilityname) · [繁體中文](ZH-TW-UO-Topic-combat#uogetabilityname) · [日本語](JA-UO-Topic-combat#uogetabilityname) · [한국어](KO-UO-Topic-combat#uogetabilityname)

<a name="uo-getabilityname-c-簽章"></a>
### C# 簽章

```csharp
string UO.GetAbilityName(object? abilityId);
```

從 ID 目錄中返回武器能力的名稱。

<a name="uo-getabilityname-參數"></a>
### 參數

- `abilityId` - int：索引ID以1開頭；橋讀取AbilityData.Abilities[abilityId-1]。

<a name="uo-getabilityname-傳回值"></a>
### 傳回值

string 目錄名稱。如果ID小於1或大於目錄長度，則傳回空字串。

<a name="uo-getabilityname-行為"></a>
### 行為

- 讀取是本地的，不會啟動能力。目錄中的ID並不意味著當前武器中存在該能力。

<a name="uo-getabilityname-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getabilityname-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.GetAbilityName(1);
UO.Print("GetAbilityName: " + Convert.ToString(result));
```

<a name="uo-getabilityname-1名字---直接腳本"></a>
#### 1。名字 - 直接腳本

**參數與執行流程：**

- ID 1 匹配目錄的第一個元素。

```csharp
var name = UO.GetAbilityName(1);
UO.Print(name);
```

<a name="uo-getabilityname-2反向解析-腳本函數"></a>
#### 2。反向解析-腳本函數

**參數與執行流程：**

- 根據解析器找到的ID回傳名稱。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetAbilityID("Armor Ignore");
    if (Truth(id > 0))
    {
        UO.Print(UO.GetAbilityName(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getabilityname-3無效-id---腳本類"></a>
#### 3。無效 ID - 腳本類

**參數與執行流程：**

- ID 0 傳回長度為 0 的字串。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var name = UO.GetAbilityName(0);
        UO.Print(Convert.ToString(Len(name)));
        return null;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getabilityname-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-getabilityname-uogetabilitynameabilityid--uogetabilitynameinteger"></a>
#### `UO.GetAbilityName(abilityId)` — `UO.GetAbilityName(Integer)`

**參數:** `abilityId` (Integer)

**結果:** `string` / `String`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetAbilityName`](ZH-TW-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetabilityname).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAbilityName`](ZH-TW-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetabilityname): `bridge.GetAbilityName(abilityId)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string GetAbilityName(int abilityId) => bridge.GetAbilityName(abilityId);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getactiveability"></a>
## UO.GetActiveAbility

[Українська](UO-Topic-combat#uogetactiveability) · [Русский](RU-UO-Topic-combat#uogetactiveability) · [English](EN-UO-Topic-combat#uogetactiveability) · [Deutsch](DE-UO-Topic-combat#uogetactiveability) · [Français](FR-UO-Topic-combat#uogetactiveability) · [Italiano](IT-UO-Topic-combat#uogetactiveability) · [Español](ES-UO-Topic-combat#uogetactiveability) · [繁體中文](ZH-TW-UO-Topic-combat#uogetactiveability) · [日本語](JA-UO-Topic-combat#uogetactiveability) · [한국어](KO-UO-Topic-combat#uogetactiveability)

<a name="uo-getactiveability-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetActiveAbility();
```

讀取你的角色所啟動的戰鬥能力的名稱。

<a name="uo-getactiveability-參數"></a>
### 參數

沒有參數。

<a name="uo-getactiveability-傳回值"></a>
### 傳回值

string是啟動技能的英文名稱，例如ArmorIgnore。如果沒有啟動任何能力或缺少角色，則為字串「0」。這不是int、0、ID能力，也不是成功擊中的確認。

<a name="uo-getactiveability-行為"></a>
### 行為

- 讀取目前字元的PrimaryAbility/SecondaryAbility標誌。如果兩者都處於活動狀態，則選擇主要能力。在搜尋名稱之前，活動標誌會從號碼中刪除。
- 資料在本地讀取；吸氣劑本身不會活化該能力，也不消耗法力。攻擊後，伺服器可以解除啟動。

<a name="uo-getactiveability-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getactiveability-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetActiveAbility();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getactiveability-1展現主動能力直接腳本"></a>
#### 1。展現主動能力－直接腳本

**參數與執行流程：**

- 沒有爭論；讀取當前客戶端的字元。
- 如果沒有激活，則列印字串0。

```csharp
var name = UO.GetActiveAbility();
UO.Print(name);
```

<a name="uo-getactiveability-2僅在沒有啟動的主要能力時才啟動主要能力---腳本功能"></a>
#### 2。僅在沒有啟動的主要能力時才啟動主要能力 - 腳本功能

**參數與執行流程：**

- 比較是與字串0進行的。 UsePrimaryAbility 單獨呼叫。
- 這是啟動請求，而不是成功攻擊的證明。可用性取決於武器和伺服器規則。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetActiveAbility() == "0"))
    {
        UO.UsePrimaryAbility();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getactiveability-3將名稱轉換為-id-能力---腳本類"></a>
#### 3。將名稱轉換為 ID 能力 - 腳本類

**參數與執行流程：**

- GetAbilityID 接收 getter 回傳的名稱。
- ID 能力不是serial 武器或角色。首先，排除缺乏主動能力的情況。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var name = UO.GetActiveAbility();
        if (Truth(name != "0"))
        {
            var id = UO.GetAbilityID(name);
            UO.Print("Ability ID: " + Convert.ToString(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getactiveability-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-getactiveability-uogetactiveability--uogetactiveability"></a>
#### `UO.GetActiveAbility()` — `UO.GetActiveAbility()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetActiveAbility`](ZH-TW-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgegetactiveability): `bridge.GetActiveAbility()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getactiveability": return new InjectionValue(bridge.GetActiveAbility());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getweaponabilities"></a>
## UO.GetWeaponAbilities

[Українська](UO-Topic-combat#uogetweaponabilities-1) · [Русский](RU-UO-Topic-combat#uogetweaponabilities-1) · [English](EN-UO-Topic-combat#uogetweaponabilities-1) · [Deutsch](DE-UO-Topic-combat#uogetweaponabilities-1) · [Français](FR-UO-Topic-combat#uogetweaponabilities-1) · [Italiano](IT-UO-Topic-combat#uogetweaponabilities-1) · [Español](ES-UO-Topic-combat#uogetweaponabilities-1) · [繁體中文](ZH-TW-UO-Topic-combat#uogetweaponabilities-1) · [日本語](JA-UO-Topic-combat#uogetweaponabilities-1) · [한국어](KO-UO-Topic-combat#uogetweaponabilities-1)

<a name="uo-getweaponabilities-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetWeaponAbilities();
```

Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，以原始順序儲存正值 ID。

<a name="uo-getweaponabilities-參數"></a>
### 參數

沒有參數。

<a name="uo-getweaponabilities-傳回值"></a>
### 傳回值

當前武器的積極intID能力數組。高位標誌0x80被移除；零值被排除。沒有 Player - 空數組。

<a name="uo-getweaponabilities-行為"></a>
### 行為

- Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，以原始順序儲存正值 ID。返回可用的 ID，而不是活動模式的事實，也不是名稱。
- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

<a name="uo-getweaponabilities-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getweaponabilities-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetWeaponAbilities();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getweaponabilities-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，以原始順序儲存正值 ID。

```csharp
var abilities = UO.GetWeaponAbilities();
UO.Print(UO.GetArrayLength(abilities));
```

<a name="uo-getweaponabilities-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，以原始順序儲存正值 ID。返回可用的 ID，而不是活動模式的事實，也不是名稱。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.GetAbilityName(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getweaponabilities-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var before = UO.GetWeaponAbilities();
        UO.Wait(500);
        var after = UO.GetWeaponAbilities();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getweaponabilities-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-getweaponabilities-uogetweaponabilities--uogetweaponabilities"></a>
#### `UO.GetWeaponAbilities()` — `UO.GetWeaponAbilities()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetWeaponAbilities`](ZH-TW-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuogetweaponabilities).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWeaponAbilities`](ZH-TW-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegetweaponabilities): `bridge.GetWeaponAbilities()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWeaponAbilities() => new InjectionValue(

            (bridge.GetWeaponAbilities() ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-iswarmode"></a>
## UO.IsWarMode

[Українська](UO-Topic-combat#uoiswarmode) · [Русский](RU-UO-Topic-combat#uoiswarmode) · [English](EN-UO-Topic-combat#uoiswarmode) · [Deutsch](DE-UO-Topic-combat#uoiswarmode) · [Français](FR-UO-Topic-combat#uoiswarmode) · [Italiano](IT-UO-Topic-combat#uoiswarmode) · [Español](ES-UO-Topic-combat#uoiswarmode) · [繁體中文](ZH-TW-UO-Topic-combat#uoiswarmode) · [日本語](JA-UO-Topic-combat#uoiswarmode) · [한국어](KO-UO-Topic-combat#uoiswarmode)

<a name="uo-iswarmode-c-簽章"></a>
### C# 簽章

```csharp
int UO.IsWarMode(object? objID);
```

檢查戰鬥姿態mobile。

<a name="uo-iswarmode-參數"></a>
### 參數

- `objID` - 必需的 serial/ID 具體對象： int、十六進位字串或別名 self, backpack, lasttarget, lastobject, lastcontainer、laststatus、finitem、lastcorpse 或名稱 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;該指令不會開啟任何新目標。參數是必需的；為自己傳遞 self.

<a name="uo-iswarmode-傳回值"></a>
### 傳回值

int 1 - 加載的mobile具有屬性InWarMode。 int 0 - 屬性遺失，物件不是 mobile、未知或已刪除。不會告訴您角色正在攻擊誰或打開戰鬥模式。讀取外部模式僅限於從伺服器接收的資料。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="uo-iswarmode-行為"></a>
### 行為

- 讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。
- 結果指的是閱讀的那一刻。在UO.Wait或其他操作之後，物件及其標誌可能會發生變化。
- 不會告訴您角色正在攻擊誰或打開戰鬥模式。讀取外部模式僅限於從伺服器接收的資料。

<a name="uo-iswarmode-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-iswarmode-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.IsWarMode("self");
UO.Print("IsWarMode: " + Convert.ToString(result));
```

<a name="uo-iswarmode-1檢查自己的狀態-直接腳本"></a>
#### 1。檢查自己的狀態-直接腳本

**參數與執行流程：**

- self 參數明確選擇其字元。狀態 - 僅1/0。
- 不會告訴您角色正在攻擊誰或打開戰鬥模式。讀取外部模式僅限於從伺服器接收的資料。

```csharp
var state = UO.IsWarMode("self");
if (Truth(state))
{
    UO.Print("Combat stance is active");
}
else
{
    UO.Print("Combat stance is inactive");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-iswarmode-2檢查選定的mobile---腳本功能"></a>
#### 2。檢查選定的mobile - 腳本功能

**參數與執行流程：**

- IsNpc 排除主體和未知客體。 target 儲存單一serial，而不是對不斷變化的lasttarget 的即時引用。
- 結果引用欄位InWarMode。僅在客戶端收到適當的狀態後才會更新資料。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsWarMode(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-iswarmode-3比較暫停前後的狀態---腳本類"></a>
#### 3。比較暫停前後的狀態 - 腳本類

**參數與執行流程：**

- UO.Wait(500) — 以毫秒為單位暫停。之後，單獨檢查mobile是否仍然存在。
- 比較兩個影像。可能會錯過中間的更改，並且這不是對伺服器事件的連續訂閱。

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.IsWarMode(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsWarMode(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-iswarmode-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-iswarmode-uoiswarmodeobjid--uoiswarmodeany"></a>
#### `UO.IsWarMode(objID)` — `UO.IsWarMode(Any)`

**參數:** `objID` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-11).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWarMode`](ZH-TW-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeiswarmode): `bridge.IsWarMode(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](ZH-TW-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuowarmode): `WarMode()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "iswarmode": return new InjectionValue(arguments.Length > 0 ? bridge.IsWarMode(Arg(0)) : WarMode());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lastattack"></a>
## UO.LastAttack

[Українська](UO-Topic-combat#uolastattack) · [Русский](RU-UO-Topic-combat#uolastattack) · [English](EN-UO-Topic-combat#uolastattack) · [Deutsch](DE-UO-Topic-combat#uolastattack) · [Français](FR-UO-Topic-combat#uolastattack) · [Italiano](IT-UO-Topic-combat#uolastattack) · [Español](ES-UO-Topic-combat#uolastattack) · [繁體中文](ZH-TW-UO-Topic-combat#uolastattack) · [日本語](JA-UO-Topic-combat#uolastattack) · [한국어](KO-UO-Topic-combat#uolastattack)

<a name="uo-lastattack-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.LastAttack();
```

讀取最後攻擊目標的serial。

<a name="uo-lastattack-參數"></a>
### 參數

沒有參數。

<a name="uo-lastattack-傳回值"></a>
### 傳回值

int — 已儲存serial； 0 表示未安裝serial。它不是bool，也不是graphic/type；非零的ID可能不再存在於世界上。

<a name="uo-lastattack-行為"></a>
### 行為

- 場源：bridge.LastAttack。該指令不會選擇、使用或攻擊該物件。
- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

<a name="uo-lastattack-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-lastattack-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.LastAttack();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-lastattack-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 讀取最後攻擊目標的serial。

```csharp
var id = UO.LastAttack();
UO.Print(Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-lastattack-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 場源：bridge.LastAttack。該指令不會選擇、使用或攻擊該物件。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastAttack();
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print(UO.GetName(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lastattack-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var before = UO.LastAttack();
        UO.Wait(500);
        var after = UO.LastAttack();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lastattack-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-lastattack-uolastattack--uolastattack"></a>
#### `UO.LastAttack()` — `UO.LastAttack()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-12).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastAttack`](ZH-TW-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgelastattack): `bridge.LastAttack`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "lastattack":

                case "wartargetid": return new InjectionValue(bridge.LastAttack);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setclassmask"></a>
## UO.SetClassMask

[Українська](UO-Topic-combat#uosetclassmask) · [Русский](RU-UO-Topic-combat#uosetclassmask) · [English](EN-UO-Topic-combat#uosetclassmask) · [Deutsch](DE-UO-Topic-combat#uosetclassmask) · [Français](FR-UO-Topic-combat#uosetclassmask) · [Italiano](IT-UO-Topic-combat#uosetclassmask) · [Español](ES-UO-Topic-combat#uosetclassmask) · [繁體中文](ZH-TW-UO-Topic-combat#uosetclassmask) · [日本語](JA-UO-Topic-combat#uosetclassmask) · [한국어](KO-UO-Topic-combat#uosetclassmask)

<a name="uo-setclassmask-c-簽章"></a>
### C# 簽章

```csharp
int UO.SetClassMask(object? name, object? required);
int UO.SetClassMask(object? name, object? required, object? forbidden);
```

建立 classMask 的自訂裝置類別或將其替換為 UO.AttackNearest。你選擇一個名字和graphic/type東西；不需要內建職位名稱。

<a name="uo-setclassmask-參數"></a>
### 參數

- `name` — 包含您姓名的非空字串，例如「DTMH」、「my_group」、「archer_with_shield」。大小寫並不重要，邊緣周圍的空間被刪除。 | , ;禁止：這些是優先權分隔符號。 any/all/-1 保留用於停用過濾器。
- `required` — 一個 type，替代方案的平面數組或強制組的數組。每組都是 type 或平面數組。每組至少需要一件東西；不允許空的必需組。每個type都是一個int/數字/十六進位字串1..65534。不接受比組數組更深的嵌套。這些是graphic的東西，不是serial也不是body字符。
- `forbidden` — 可選的 type 或非法類型的平面數組。預設沒有違禁物品；也允許使用空數組。如果佩戴任何此類物品，則該規則不符。相同的邊界1..65534; -1/此處不接受任何內容。完全禁止強制組的所有替代方案是不可能的。

<a name="uo-setclassmask-傳回值"></a>
### 傳回值

int 1 - 規則已檢查並記錄。無效的類型/名稱/空的必需群組/不一致會導致腳本錯誤，可以透過 try/CATCH 捕獲；先前的規則仍然存在。不返回serial或找到的字符，並且不發動攻擊。

<a name="uo-setclassmask-行為"></a>
### 行為

- 該名稱是自訂標籤，而不是伺服器職業。您可以將規則稱為 DTMH、my_group 或任何其他單字。引擎不會透過角色名稱確定伺服器上的技能/等級。
- 在必需的情況下，一個 type 或平面數組至少意味著列表中的一項。一組組意味著：每個組中至少需要一件東西。例如，[皮革，法杖]需要皮革和法杖。這是一組替代品，並不要求穿著列出的整個衣櫃。
- 任何因禁止佩戴的物品都會將該角色排除在此規則之外，即使滿足了要求的物品。皮革加禁鏈不符合皮革規則。其他規則仍在測試中。
- 僅計算在1..24 層佩戴的裝載物品（背包21 除外）。背包/胸部、支架25、雜誌26..28和銀行29的內容不被視為服裝。比較graphic/type；這裡沒有使用serial、名稱和hue這些東西。
- 如果沒有載入適當的設備，則清單不符。如果伺服器尚未傳送設備，則本機資料中不存在禁止項並不能證明其在伺服器上不存在。客戶端不會猜測隱藏資料。
- 規則屬於一個運行時腳本，包括其函數和包含；不會轉移到其他獨立啟動，也不會保存在設定檔中。再次開始時，請重新定義它們，例如透過一般設定流程。只有在新資料完全驗證後，重複的SetClassMask才會取代同名規則。
- 數組在註冊期間被複製。改變原始數組並不會改變規則：重複SetClassMask。多個匹配規則依照classMask中名字的順序解析。沒有標準的服務生服裝桌。

<a name="uo-setclassmask-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-setclassmask-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.SetClassMask("simple_sword", 0x0F5E);
UO.Print("SetClassMask: " + Convert.ToString(result));
```

<a name="uo-setclassmask-1-dtmh自己的無鏈皮膚-直接腳本"></a>
#### 1。 DTMH：自己的無鏈皮膚-直接腳本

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

<a name="uo-setclassmask-2你的名字你的東西和攻擊順序腳本的功能"></a>
#### 2。你的名字、你的東西和攻擊順序——腳本的功能

**參數與執行流程：**

- 首先選擇DTMH；只有當沒有合適的DTMH-重型時，然後獵人。 10 單元上的DTMH 優先於2 單元上的重度。若要反轉順序，請更改行classMask。在兩個DTMH中，選出最接近的一個。
- Gear 是完全簡化的使用者功能C#，而不是一個單獨的指令UO。 Gear(leather, staves) 中的兩個陣列形成兩個所需的群組。為皮革添加一種類型可以擴大選擇範圍；不需要穿兩件皮革製品。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-setclassmask-3透過變數宣告所需的全套類型---腳本類"></a>
#### 3。透過變數宣告所需的全套類型 - 腳本類

**參數與執行流程：**

- 宣告變數 required[1] 建立兩個具有索引 0 和 1 的元素。兩個嵌套組需要軀幹和武器；扁平 [torsoType,weaponType] 表示軀幹或武器。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<a name="uo-setclassmask-4在下次攻擊之前按照規則更換衣服---直接腳本"></a>
#### 4。在下次攻擊之前按照規則更換衣服 - 直接腳本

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setclassmask-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-setclassmask-uosetclassmaskname-required--uosetclassmaskanyany"></a>
#### `UO.SetClassMask(name, required)` — `UO.SetClassMask(Any,Any)`

**參數:** `name` (Any), `required` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [SetClassMask]`](ZH-TW-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoregisterclassmaskapi-setclassmask).
- [`InjectionScript.Runtime.InjectionApiUO.SetClassMask`](ZH-TW-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuosetclassmask): `SetClassMask(args)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(SetClassMask(args))
```

<a name="uo-setclassmask-uosetclassmaskname-required-forbidden--uosetclassmaskanyanyany"></a>
#### `UO.SetClassMask(name, required, forbidden)` — `UO.SetClassMask(Any,Any,Any)`

**參數:** `name` (Any), `required` (Any), `forbidden` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [SetClassMask]`](ZH-TW-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoregisterclassmaskapi-setclassmask).
- [`InjectionScript.Runtime.InjectionApiUO.SetClassMask`](ZH-TW-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuosetclassmask): `SetClassMask(args)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(SetClassMask(args))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setwarmode"></a>
## UO.SetWarMode

[Українська](UO-Topic-combat#uosetwarmode) · [Русский](RU-UO-Topic-combat#uosetwarmode) · [English](EN-UO-Topic-combat#uosetwarmode) · [Deutsch](DE-UO-Topic-combat#uosetwarmode) · [Français](FR-UO-Topic-combat#uosetwarmode) · [Italiano](IT-UO-Topic-combat#uosetwarmode) · [Español](ES-UO-Topic-combat#uosetwarmode) · [繁體中文](ZH-TW-UO-Topic-combat#uosetwarmode) · [日本語](JA-UO-Topic-combat#uosetwarmode) · [한국어](KO-UO-Topic-combat#uosetwarmode)

<a name="uo-setwarmode-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetWarMode(object? value);
```

請求角色的戰鬥或和平模式。

<a name="uo-setwarmode-參數"></a>
### 參數

- `value` - 0 - 和平模式；任何非零整數都是戰鬥模式。

<a name="uo-setwarmode-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-setwarmode-行為"></a>
### 行為

- WarMode 將模式傳遞給GameActions。 ToggleWarMode：0 停用，任何非零值啟用。沒有玩家就沒有行動。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

<a name="uo-setwarmode-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-setwarmode-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetWarMode");
UO.SetWarMode(1);
```

<a name="uo-setwarmode-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 請求角色的戰鬥或和平模式。

```csharp
UO.SetWarMode(1);
```

<a name="uo-setwarmode-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- WarMode 將模式傳遞給GameActions。 ToggleWarMode：0 停用，任何非零值啟用。沒有玩家就沒有行動。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetWarMode(0);
    return null;
}
```

<a name="uo-setwarmode-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetWarMode(mode);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setwarmode-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-setwarmode-uosetwarmodevalue--uosetwarmodeany"></a>
#### `UO.SetWarMode(value)` — `UO.SetWarMode(Any)`

**參數:** `value` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-16).
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](ZH-TW-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuowarmode): `WarMode(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setwarmode": WarMode(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-specmove"></a>
## UO.Specmove

[Українська](UO-Topic-combat#uospecmove) · [Русский](RU-UO-Topic-combat#uospecmove) · [English](EN-UO-Topic-combat#uospecmove) · [Deutsch](DE-UO-Topic-combat#uospecmove) · [Français](FR-UO-Topic-combat#uospecmove) · [Italiano](IT-UO-Topic-combat#uospecmove) · [Español](ES-UO-Topic-combat#uospecmove) · [繁體中文](ZH-TW-UO-Topic-combat#uospecmove) · [日本語](JA-UO-Topic-combat#uospecmove) · [한국어](KO-UO-Topic-combat#uospecmove)

<a name="uo-specmove-c-簽章"></a>
### C# 簽章

```csharp
void UO.Specmove(object? direction);
void UO.Specmove(object? direction, object? running);
```

直接向網橋發送一步請求。

<a name="uo-specmove-參數"></a>
### 參數

- `direction` — int；方向 & 7 daët 0..7 N，NE，E，SE，S，SW，W，NW。
- `running` - 可選數字標誌int：0/無 - 步行，非零 - 跑步。

<a name="uo-specmove-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-specmove-行為"></a>
### 行為

- ExecuteLegacyManualAlias 呼叫橋接器。Step(direction & 7, running != 0) 並丟棄所有結果代碼 0/2/3/4/5/7;返回外面 void。這是一步/轉彎，而不是路線。裡面等候 Step 到 10000 ms 已儲存，但腳本未收到確認、失敗或逾時程式碼。
- 此分支不滿足 UO.Step 的運行時條件 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor。 Bridge/Player.Walk 本身和伺服器仍然檢查移動。
- 遊戲串流上的QueueStep檢查玩家、連接、方向、隊列、節奏和本地流量。在Player.Walk之前，每次呼叫分別記錄其序列和Walker的Confirm/Deny代；然後傳回 Result 以及此快照。 Step和pending StepControlled只檢查這個存儲的對，而不檢查下一個請求的公共字段；替補球員/沃克以普遍拒絕結束了等待。確認另一個常規命令不會確認此步驟。沒有移動的旋轉仍然是一個單獨的情況。

<a name="uo-specmove-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-specmove-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.Specmove");
UO.Specmove(0);
```

<a name="uo-specmove-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 直接向網橋發送一步請求。

```csharp
UO.Specmove(0);
```

<a name="uo-specmove-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias 呼叫bridge.Step(direction&7,running!=0)，然後丟棄回傳的1/0。這是一個步驟，而不是通往座標的路徑。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Specmove(2, 1);
    return null;
}
```

<a name="uo-specmove-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 此分支不滿足 UO.Step 的運行時條件 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor。 Bridge/Player.Walk 本身和伺服器仍然檢查移動。

<a name="uo-specmove-標準行駛速度"></a>
### 標準行駛速度

最小步數間隔：步行-步行400毫秒，跑步200毫秒；騎乘-步行200毫秒，跑步100毫秒。

這些是標準客戶端限制，而不是為您的分片自動定義的設定。伺服器速度和飛行模式是分開計算的。腳本計時器可以減慢移動速度，但不會減少這些限制。

步骤、路线、Follow、鼠标/按键控制和地图使用角色的共享队列。伺服器替換路線、轉彎或調整位置不會取消步驟請求後剩餘的暫停。延遲之後，沒有快速突發來補償遺失的幀。等待確認、障礙和溝通不良可能會減慢行動速度。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var before = UO.GetX();
        UO.Specmove(2, 0);
        UO.Wait(500);
        UO.Print(UO.GetX() - before);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-specmove-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-specmove-uospecmovedirection--uospecmoveany"></a>
#### `UO.Specmove(direction)` — `UO.Specmove(Any)`

**參數:** `direction` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](ZH-TW-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgestep): `bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "specmove": bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0); break;
```

<a name="uo-specmove-uospecmovedirection-running--uospecmoveanyany"></a>
#### `UO.Specmove(direction, running)` — `UO.Specmove(Any,Any)`

**參數:** `direction` (Any), `running` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](ZH-TW-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgestep): `bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "specmove": bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-useability"></a>
## UO.UseAbility

[Українська](UO-Topic-combat#uouseability) · [Русский](RU-UO-Topic-combat#uouseability) · [English](EN-UO-Topic-combat#uouseability) · [Deutsch](DE-UO-Topic-combat#uouseability) · [Français](FR-UO-Topic-combat#uouseability) · [Italiano](IT-UO-Topic-combat#uouseability) · [Español](ES-UO-Topic-combat#uouseability) · [繁體中文](ZH-TW-UO-Topic-combat#uouseability) · [日本語](JA-UO-Topic-combat#uouseability) · [한국어](KO-UO-Topic-combat#uouseability)

<a name="uo-useability-c-簽章"></a>
### C# 簽章

```csharp
int UO.UseAbility(object? abilityId);
```

請求當前武器可用的能力。

<a name="uo-useability-參數"></a>
### 參數

- `abilityId` - 能力名稱或int ID 1..AbilityData.Abilities.Length。名稱被標準化：僅以大寫形式儲存和比較字母/數字。數位文字表示ID。

<a name="uo-useability-傳回值"></a>
### 傳回值

數字標誌int: 1 - ID 匹配當前玩家的主/副能力，並調用相應的GameActions； 0 - 沒有玩家，未知 ID/或能力不屬於當前武器名稱或能力不屬於當前武器名稱。

<a name="uo-useability-行為"></a>
### 行為

- 字串形式使用ResolveAbility；數字立即橋。 UseAbility。橋接從兩個當前能力中屏蔽0x80並匹配ID，然後呼叫UsePrimaryAbility或UseSecondaryAbility。
- 這是對本地請求的接受，而不是伺服器對命中、法力消耗或啟動的確認。可用的ID讀取為GetWeaponAbilities，活動名稱為GetActiveAbility。
- GameActions 切換能力選擇位0x80。已選擇的能力發送 ID 0 並取消選擇；否則，兩個選擇位元均被清除，發送所選的ID，然後本地設定其位元。因此，再次呼叫它可能會關閉該功能。本地更改並不意味著成功命中或伺服器確認。

<a name="uo-useability-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-useability-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.UseAbility("Armor Ignore");
UO.Print("UseAbility: " + Convert.ToString(result));
```

<a name="uo-useability-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 請求當前武器可用的能力。

```csharp
UO.Print(UO.UseAbility("Armor Ignore"));
```

<a name="uo-useability-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 字串形式使用ResolveAbility；數字立即橋。 UseAbility。橋接從兩個當前能力中屏蔽0x80並匹配ID，然後呼叫UsePrimaryAbility或UseSecondaryAbility。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.UseAbility(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useability-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 這是對本地請求的接受，而不是伺服器對命中、法力消耗或啟動的確認。可用的ID讀取為GetWeaponAbilities，活動名稱為GetActiveAbility。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var id = UO.GetAbilityID("Armor Ignore");
        if (Truth(id > 0))
        {
            var accepted = UO.UseAbility(id);
            UO.Print(accepted);
            UO.Print(UO.GetActiveAbility());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-useability-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-useability-uouseabilityabilityid--uouseabilityinteger"></a>
#### `UO.UseAbility(abilityId)` — `UO.UseAbility(Integer)`

**參數:** `abilityId` (Integer/String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](ZH-TW-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuouseability).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](ZH-TW-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeuseability): `bridge.UseAbility(abilityId)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

<a name="uo-useability-uouseabilityabilityid--uouseabilitystring"></a>
#### `UO.UseAbility(abilityId)` — `UO.UseAbility(String)`

**參數:** `abilityId` (Integer/String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](ZH-TW-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuouseability).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`](ZH-TW-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeresolveability): `bridge.ResolveAbility(abilityName)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](ZH-TW-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeuseability): `bridge.UseAbility(abilityId)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int UseAbility(string abilityName)

        {

            int abilityId = bridge.ResolveAbility(abilityName);

            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-useprimaryability"></a>
## UO.UsePrimaryAbility

[Українська](UO-Topic-combat#uouseprimaryability) · [Русский](RU-UO-Topic-combat#uouseprimaryability) · [English](EN-UO-Topic-combat#uouseprimaryability) · [Deutsch](DE-UO-Topic-combat#uouseprimaryability) · [Français](FR-UO-Topic-combat#uouseprimaryability) · [Italiano](IT-UO-Topic-combat#uouseprimaryability) · [Español](ES-UO-Topic-combat#uouseprimaryability) · [繁體中文](ZH-TW-UO-Topic-combat#uouseprimaryability) · [日本語](JA-UO-Topic-combat#uouseprimaryability) · [한국어](KO-UO-Topic-combat#uouseprimaryability)

<a name="uo-useprimaryability-c-簽章"></a>
### C# 簽章

```csharp
void UO.UsePrimaryAbility();
```

召喚武器的主要能力。

<a name="uo-useprimaryability-參數"></a>
### 參數

沒有參數。

<a name="uo-useprimaryability-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-useprimaryability-行為"></a>
### 行為

- UsePrimaryAbility透過Invoke傳輸GameActions.UsePrimaryAbility(_world)。未返回驗收簽收；主動能力單獨檢查。
- 在範例中，UO.Wait僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。
- GameActions 切換能力選擇位0x80。已選擇的能力發送 ID 0 並取消選擇；否則，兩個選擇位元均被清除，發送所選的ID，然後本地設定其位元。因此，再次呼叫它可能會關閉該功能。本地更改並不意味著成功命中或伺服器確認。

<a name="uo-useprimaryability-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-useprimaryability-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.UsePrimaryAbility");
UO.UsePrimaryAbility();
```

<a name="uo-useprimaryability-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 召喚武器的主要能力。

```csharp
UO.UsePrimaryAbility();
```

<a name="uo-useprimaryability-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- UsePrimaryAbility透過Invoke傳輸GameActions.UsePrimaryAbility(_world)。未返回驗收簽收；主動能力單獨檢查。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.GetWeaponAbilities());
    UO.UsePrimaryAbility();
    return null;
}
```

<a name="uo-useprimaryability-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 在範例中，UO.Wait僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.UsePrimaryAbility();
        UO.Print(UO.GetActiveAbility());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-useprimaryability-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-useprimaryability-uouseprimaryability--uouseprimaryability"></a>
#### `UO.UsePrimaryAbility()` — `UO.UsePrimaryAbility()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-17).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UsePrimaryAbility`](ZH-TW-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeuseprimaryability): `bridge.UsePrimaryAbility()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "useprimaryability": bridge.UsePrimaryAbility(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-usesecondaryability"></a>
## UO.UseSecondaryAbility

[Українська](UO-Topic-combat#uousesecondaryability) · [Русский](RU-UO-Topic-combat#uousesecondaryability) · [English](EN-UO-Topic-combat#uousesecondaryability) · [Deutsch](DE-UO-Topic-combat#uousesecondaryability) · [Français](FR-UO-Topic-combat#uousesecondaryability) · [Italiano](IT-UO-Topic-combat#uousesecondaryability) · [Español](ES-UO-Topic-combat#uousesecondaryability) · [繁體中文](ZH-TW-UO-Topic-combat#uousesecondaryability) · [日本語](JA-UO-Topic-combat#uousesecondaryability) · [한국어](KO-UO-Topic-combat#uousesecondaryability)

<a name="uo-usesecondaryability-c-簽章"></a>
### C# 簽章

```csharp
void UO.UseSecondaryAbility();
```

召喚額外的武器能力。

<a name="uo-usesecondaryability-參數"></a>
### 參數

沒有參數。

<a name="uo-usesecondaryability-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-usesecondaryability-行為"></a>
### 行為

- UseSecondaryAbility透過Invoke傳輸GameActions.UseSecondaryAbility(_world)。未返回驗收簽收；主動能力單獨檢查。
- 在範例中，UO.Wait僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。
- GameActions 切換能力選擇位0x80。已選擇的能力發送 ID 0 並取消選擇；否則，兩個選擇位元均被清除，發送所選的ID，然後本地設定其位元。因此，再次呼叫它可能會關閉該功能。本地更改並不意味著成功命中或伺服器確認。

<a name="uo-usesecondaryability-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-usesecondaryability-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.UseSecondaryAbility");
UO.UseSecondaryAbility();
```

<a name="uo-usesecondaryability-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 召喚額外的武器能力。

```csharp
UO.UseSecondaryAbility();
```

<a name="uo-usesecondaryability-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- UseSecondaryAbility透過Invoke傳輸GameActions.UseSecondaryAbility(_world)。未返回驗收簽收；主動能力單獨檢查。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.GetWeaponAbilities());
    UO.UseSecondaryAbility();
    return null;
}
```

<a name="uo-usesecondaryability-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 在範例中，UO.Wait僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.UseSecondaryAbility();
        UO.Print(UO.GetActiveAbility());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-usesecondaryability-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-usesecondaryability-uousesecondaryability--uousesecondaryability"></a>
#### `UO.UseSecondaryAbility()` — `UO.UseSecondaryAbility()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-19).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSecondaryAbility`](ZH-TW-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeusesecondaryability): `bridge.UseSecondaryAbility()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "usesecondaryability": bridge.UseSecondaryAbility(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-warmode"></a>
## UO.WarMode

[Українська](UO-Topic-combat#uowarmode) · [Русский](RU-UO-Topic-combat#uowarmode) · [English](EN-UO-Topic-combat#uowarmode) · [Deutsch](DE-UO-Topic-combat#uowarmode) · [Français](FR-UO-Topic-combat#uowarmode) · [Italiano](IT-UO-Topic-combat#uowarmode) · [Español](ES-UO-Topic-combat#uowarmode) · [繁體中文](ZH-TW-UO-Topic-combat#uowarmode) · [日本語](JA-UO-Topic-combat#uowarmode) · [한국어](KO-UO-Topic-combat#uowarmode)

<a name="uo-warmode-c-簽章"></a>
### C# 簽章

```csharp
int UO.WarMode();
void UO.WarMode(object? mode);
```

讀取或查詢角色的戰鬥模式。

<a name="uo-warmode-參數"></a>
### 參數

- `mode` - 可選 int：0 停用，任何非零值啟用。沒有參數的形式只能讀取。

<a name="uo-warmode-傳回值"></a>
### 傳回值

無參數數字標誌int：1 - 當前玩家處於戰鬥模式，0 - 和平模式/無玩家。使用模式 - null，沒有結果。

<a name="uo-warmode-行為"></a>
### 行為

- WarMode() 在本機讀取 Player.InWarMode。 WarMode(mode) 使用所選模式呼叫GameActions.ToggleWarMode；如果沒有 Player，則不會執行請求。
- 不要將帶有參數的表單的結果指派給變數。立即重讀並不是在線確認。

<a name="uo-warmode-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-warmode-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.WarMode();
UO.Print("WarMode: " + Convert.ToString(result));
```

<a name="uo-warmode-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 讀取或查詢角色的戰鬥模式。

```csharp
var active = UO.WarMode();
UO.Print(active);
```

<a name="uo-warmode-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- WarMode() 在本機讀取 Player.InWarMode。 WarMode(mode) 使用所選模式呼叫GameActions.ToggleWarMode；如果沒有 Player，則不會執行請求。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WarMode(1);
    UO.Wait(250);
    UO.Print(UO.WarMode());
    return null;
}
```

<a name="uo-warmode-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 不要將帶有參數的表單的結果指派給變數。立即重讀並不是在線確認。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var before = UO.WarMode();
        UO.WarMode(0);
        UO.Print(before);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-warmode-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-warmode-uowarmode--uowarmode"></a>
#### `UO.WarMode()` — `UO.WarMode()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](ZH-TW-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuowarmode).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarMode`](ZH-TW-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgewarmode): `bridge.WarMode()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int WarMode() => bridge.WarMode();
```

<a name="uo-warmode-uowarmodemode--uowarmodeinteger"></a>
#### `UO.WarMode(mode)` — `UO.WarMode(Integer)`

**參數:** `mode` (Integer)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](ZH-TW-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuowarmode).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarMode`](ZH-TW-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgewarmode): `bridge.WarMode(mode)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void WarMode(int mode) => bridge.WarMode(mode);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-wartargetid"></a>
## UO.WarTargetID

[Українська](UO-Topic-combat#uowartargetid) · [Русский](RU-UO-Topic-combat#uowartargetid) · [English](EN-UO-Topic-combat#uowartargetid) · [Deutsch](DE-UO-Topic-combat#uowartargetid) · [Français](FR-UO-Topic-combat#uowartargetid) · [Italiano](IT-UO-Topic-combat#uowartargetid) · [Español](ES-UO-Topic-combat#uowartargetid) · [繁體中文](ZH-TW-UO-Topic-combat#uowartargetid) · [日本語](JA-UO-Topic-combat#uowartargetid) · [한국어](KO-UO-Topic-combat#uowartargetid)

<a name="uo-wartargetid-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.WarTargetID();
```

讀取最後攻擊目標的serial。

<a name="uo-wartargetid-參數"></a>
### 參數

沒有參數。

<a name="uo-wartargetid-傳回值"></a>
### 傳回值

int — 已儲存serial； 0 表示未安裝serial。它不是bool，也不是graphic/type；非零的ID可能不再存在於世界上。

<a name="uo-wartargetid-行為"></a>
### 行為

- 場源：bridge.LastAttack。該指令不會選擇、使用或攻擊該物件。
- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

<a name="uo-wartargetid-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-wartargetid-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.WarTargetID();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-wartargetid-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 讀取最後攻擊目標的serial。

```csharp
var id = UO.WarTargetID();
UO.Print(Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-wartargetid-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 場源：bridge.LastAttack。該指令不會選擇、使用或攻擊該物件。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.WarTargetID();
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print(UO.GetName(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-wartargetid-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var before = UO.WarTargetID();
        UO.Wait(500);
        var after = UO.WarTargetID();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-wartargetid-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-wartargetid-uowartargetid--uowartargetid"></a>
#### `UO.WarTargetID()` — `UO.WarTargetID()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-23).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastAttack`](ZH-TW-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgelastattack): `bridge.LastAttack`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "lastattack":

                case "wartargetid": return new InjectionValue(bridge.LastAttack);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
