# UO 指令 23

<a name="entry-api-uo-useability"></a>

[Українська](UO-Commands-30#entry-api-uo-useability) · [Русский](RU-UO-Commands-30#entry-api-uo-useability) · [English](EN-UO-Commands-23#entry-api-uo-useability) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useability) · [Français](FR-UO-Commands-26#entry-api-uo-useability) · [Italiano](IT-UO-Commands-25#entry-api-uo-useability) · [Español](ES-UO-Commands-25#entry-api-uo-useability) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useability) · [日本語](JA-UO-Commands-28#entry-api-uo-useability) · [한국어](KO-UO-Commands-26#entry-api-uo-useability)

<a name="entry-api-uo-useability-uouseability"></a>
## UO.UseAbility

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-useability-c-簽章"></a>
### C# 簽章

```csharp
int UO.UseAbility(object? abilityId);
```

請求當前武器可用的能力。

<a name="entry-api-uo-useability-參數"></a>
### 參數

- `abilityId` - 能力名稱或int ID 1..AbilityData.Abilities.Length。名稱被標準化：僅以大寫形式儲存和比較字母/數字。數位文字表示ID。

<a name="entry-api-uo-useability-傳回值"></a>
### 傳回值

數字標誌int: 1 - ID 匹配當前玩家的主/副能力，並調用相應的GameActions； 0 - 沒有玩家，未知 ID/或能力不屬於當前武器名稱或能力不屬於當前武器名稱。

<a name="entry-api-uo-useability-行為"></a>
### 行為

- 字串形式使用ResolveAbility；數字立即橋。 UseAbility。橋接從兩個當前能力中屏蔽0x80並匹配ID，然後呼叫UsePrimaryAbility或UseSecondaryAbility。
- 這是對本地請求的接受，而不是伺服器對命中、法力消耗或啟動的確認。可用的ID讀取為GetWeaponAbilities，活動名稱為GetActiveAbility。
- GameActions 切換能力選擇位0x80。已選擇的能力發送 ID 0 並取消選擇；否則，兩個選擇位元均被清除，發送所選的ID，然後本地設定其位元。因此，再次呼叫它可能會關閉該功能。本地更改並不意味著成功命中或伺服器確認。

<a name="entry-api-uo-useability-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-useability-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.UseAbility("Armor Ignore");
UO.Print("UseAbility: " + Convert.ToString(result));
```

<a name="entry-api-uo-useability-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 請求當前武器可用的能力。

```csharp
UO.Print(UO.UseAbility("Armor Ignore"));
```

<a name="entry-api-uo-useability-2明確選項---腳本函數"></a>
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

<a name="entry-api-uo-useability-3完整的輔助函數---腳本類"></a>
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
<a name="entry-api-uo-useability-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-useability-uouseabilityabilityid--uouseabilityinteger"></a>
#### `UO.UseAbility(abilityId)` — `UO.UseAbility(Integer)`

**參數:** `abilityId` (Integer/String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](ZH-TW-Runtime-Helpers-4#helper-44a32e59a82edc3f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](ZH-TW-Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

<a name="entry-api-uo-useability-uouseabilityabilityid--uouseabilitystring"></a>
#### `UO.UseAbility(abilityId)` — `UO.UseAbility(String)`

**參數:** `abilityId` (Integer/String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](ZH-TW-Runtime-Helpers-1#helper-1fe1ff4b641f859e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`](ZH-TW-Runtime-Helpers-3#helper-3d375a1f8be97ca8): `bridge.ResolveAbility(abilityName)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](ZH-TW-Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int UseAbility(string abilityName)

        {

            int abilityId = bridge.ResolveAbility(abilityName);

            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-usefromground"></a>

[Українська](UO-Commands-30#entry-api-uo-usefromground) · [Русский](RU-UO-Commands-31#entry-api-uo-usefromground) · [English](EN-UO-Commands-24#entry-api-uo-usefromground) · [Deutsch](DE-UO-Commands-25#entry-api-uo-usefromground) · [Français](FR-UO-Commands-26#entry-api-uo-usefromground) · [Italiano](IT-UO-Commands-25#entry-api-uo-usefromground) · [Español](ES-UO-Commands-25#entry-api-uo-usefromground) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-usefromground) · [日本語](JA-UO-Commands-28#entry-api-uo-usefromground) · [한국어](KO-UO-Commands-26#entry-api-uo-usefromground)

<a name="entry-api-uo-usefromground-uousefromground"></a>
## UO.UseFromGround

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-usefromground-c-簽章"></a>
### C# 簽章

```csharp
int UO.UseFromGround(object? @type);
int UO.UseFromGround(object? @type, object? color);
```

在地面/世界中搜尋給定graphic的物件並立即呼叫其應用程式。通常用於附近的物體，例如打開背包。此運行時的一個重要特點：搜尋是基於FindType，也可以找到具有相同body的mobile；這並不是嚴格意義上的僅項目選擇。對於具有明確半徑和最接近選擇的項目，請使用 UseType(..., ground, ...)。

<a name="entry-api-uo-usefromground-參數"></a>
### 參數

- `type` - 強制graphic。例如，0x0E75是背包。數字或數字十六進位字串；負數/0xFFFF — 任何graphic。 0x0190（男）、0x0191（女）等身材數值可以選擇mobile；不要用它們代替 type 項目。這種形式不會同時傳輸兩種類型。
- `color` - 可選hue，預設 - 1（任意）。負數/0xFFFF - 任意，0 - 僅hue 0。沒有其他參數：container、distance、nearest 和 maxZ 未加入此命令。

<a name="entry-api-uo-usefromground-傳回值"></a>
### 傳回值

找到的第一個物件的int - serial，傳遞給UseObject或0。這不是物件的數量，不是graphic，也不是true/false。可能會找到該對象，但伺服器可能不允許使用它。分別檢查id != 0和預期的遊戲效果。

<a name="entry-api-uo-usefromground-行為"></a>
### 行為

- 使用當前的FindDistance和FindVertical，並考慮Ignore。搜尋容器固定為ground，不遍歷嵌套內容。手機不包括self；壽命/知名度/知名度沒有單獨的限制。
- 使用所有搜尋匹配項更新 FindItem/FindCount/GetFoundItems，但僅套用第一個結果。不保證最接近的；世界物件在行動裝置之前被檢查。
- 不拾取背包中的物品，不移動角色，不等待伺服器回應或目標結束。如果沒有匹配，則列印一條訊息。若要在不執行操作的情況下進行搜索，請使用 [UO.FindType](ZH-TW-UO-Commands-07#entry-api-uo-findtype)。

<a name="entry-api-uo-usefromground-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-usefromground-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.UseFromGround(0x0E75);
UO.Print("UseFromGround: " + Convert.ToString(result));
```

<a name="entry-api-uo-usefromground-1打開標準類型的躺背包---直接腳本"></a>
#### 1。打開標準類型的躺背包 - 直接腳本

**參數與執行流程：**

- 僅type；任何hue。使用當前的FindDistance/FindVertical。 bag - 第一個結果的ID，不一定是最接近的。只有當伺服器允許時，內容才會開啟。

```csharp
var bag = UO.UseFromGround(0x0E75);
if (Truth(bag != 0))
{
    UO.AddObject("ground_bag", bag);
}
else
{
    UO.Print("No loaded ground backpack matches the search settings");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-usefromground-2在附近相同高度應用所需顏色的背包---腳本功能"></a>
#### 2。在附近相同高度應用所需顏色的背包 - 腳本功能

**參數與執行流程：**

- 搜尋僅限於兩個單元格和相同的Z。以顏色0x0044為例：將其替換為您商品的hue。即使出現錯誤，設定也會恢復。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var oldDistance = UO.FindDistance();
    var oldZ = UO.FindVertical();
    try
    {
        UO.FindDistance(2);
        UO.FindVertical(0);
        var bag = UO.UseFromGround(0x0E75, 0x0044);
        if (Truth(bag != 0))
        {
            UO.AddObject("colored_ground_bag", bag);
        }
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldZ);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-usefromground-3具有显式搜索半径的完整功能---脚本类"></a>
#### 3。具有显式搜索半径的完整功能 - 脚本类

**參數與執行流程：**

- radius 指定 FindDistance 而非第三個參數 UseFromGround。 3000 ms — 查看範例的時間，而不是確認開啟的時間；視窗類型 3 - 容器。此搜尋的結果保留在 Find* 中。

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
        var selected = OpenGroundBagWithin(2);
        if (Truth(selected != 0))
        {
            await Delay(3000);
            UO.CloseClientUIWindow(3, selected);
        }

        return null;
    }

    dynamic OpenGroundBagWithin(dynamic radius)
    {
        var previous = UO.FindDistance();
        try
        {
            UO.FindDistance(radius);
            return UO.UseFromGround(0x0E75, -1);
        }
        finally
        {
            UO.FindDistance(previous);
        }
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-usefromground-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-usefromground-uousefromgroundtype--uousefromgroundany"></a>
#### `UO.UseFromGround(type)` — `UO.UseFromGround(Any)`

**參數:** `type` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](ZH-TW-Runtime-Helpers-7#helper-7c3322fdf58085fd).
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](ZH-TW-Runtime-Helpers-E#helper-e10d286d9d9c23d5): `UseFromGround(type, new InjectionValue(-1))`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int UseFromGround(InjectionValue type) => UseFromGround(type, new InjectionValue(-1));
```

<a name="entry-api-uo-usefromground-uousefromgroundtype-color--uousefromgroundanyany"></a>
#### `UO.UseFromGround(type, color)` — `UO.UseFromGround(Any,Any)`

**參數:** `type` (Any), `color` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](ZH-TW-Runtime-Helpers-E#helper-e10d286d9d9c23d5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](ZH-TW-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ZH-TW-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](ZH-TW-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No matching item found on ground.")`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int UseFromGround(InjectionValue type, InjectionValue color)

        {

            int id = bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false);

            if (id != 0)

                UseObject(id);

            else

                SystemMessage("No matching item found on ground.");

            return id;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useitemonmobile"></a>

[Українська](UO-Commands-30#entry-api-uo-useitemonmobile) · [Русский](RU-UO-Commands-31#entry-api-uo-useitemonmobile) · [English](EN-UO-Commands-24#entry-api-uo-useitemonmobile) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useitemonmobile) · [Français](FR-UO-Commands-26#entry-api-uo-useitemonmobile) · [Italiano](IT-UO-Commands-25#entry-api-uo-useitemonmobile) · [Español](ES-UO-Commands-25#entry-api-uo-useitemonmobile) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useitemonmobile) · [日本語](JA-UO-Commands-28#entry-api-uo-useitemonmobile) · [한국어](KO-UO-Commands-26#entry-api-uo-useitemonmobile)

<a name="entry-api-uo-useitemonmobile-uouseitemonmobile"></a>
## UO.UseItemOnMobile

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-useitemonmobile-c-簽章"></a>
### C# 簽章

```csharp
void UO.UseItemOnMobile(object? itemSerial, object? targetSerial);
```

準備角色的目標並使用該物品。

<a name="entry-api-uo-useitemonmobile-參數"></a>
### 參數

- `itemSerial` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。
- `targetSerial` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。

<a name="entry-api-uo-useitemonmobile-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-useitemonmobile-行為"></a>
### 行為

- ExecuteClientApiCompatibility 先呼叫bridge.WaitTargetObject(TargetSerial)，然後呼叫bridge.UseObject(ItemSerial)。參數不交換。這些直接橋接呼叫不會更新 TicksTarget/TicksUse 運行時。
- 不檢查目標/項目類型，也不等待遊標。在使用前準備目標可以防止錯過快速到達的目標，但伺服器仍會確定該操作是否有效。

<a name="entry-api-uo-useitemonmobile-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-useitemonmobile-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.UseItemOnMobile");
UO.UseItemOnMobile("0x40001234", "self");
```

<a name="entry-api-uo-useitemonmobile-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 準備角色的目標並使用該物品。

```csharp
UO.UseItemOnMobile("0x40001234", "self");
```

<a name="entry-api-uo-useitemonmobile-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteClientApiCompatibility 先呼叫bridge.WaitTargetObject(TargetSerial)，然後呼叫bridge.UseObject(ItemSerial)。參數不交換。這些直接橋接呼叫不會更新 TicksTarget/TicksUse 運行時。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.GetSerial("lastobject");
    var mobile = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)) && Truth(UO.Exists(mobile)))
    {
        UO.UseItemOnMobile(item, mobile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useitemonmobile-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 不檢查目標/項目類型，也不等待遊標。在使用前準備目標可以防止錯過快速到達的目標，但伺服器仍會確定該操作是否有效。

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
        var item = UO.GetSerial("lastobject");
        if (Truth(UO.Exists(item)))
        {
            UO.UseItemOnMobile(item, "self");
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useitemonmobile-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-useitemonmobile-uouseitemonmobileitemserial-targetserial--uouseitemonmobileanyany"></a>
#### `UO.UseItemOnMobile(itemSerial, targetSerial)` — `UO.UseItemOnMobile(Any,Any)`

**參數:** `itemSerial` (Any), `targetSerial` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-C#helper-cf55c9559afdaa21).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](ZH-TW-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ZH-TW-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "useitemonmobile": bridge.WaitTargetObject(Arg(1)); bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useobject"></a>

[Українська](UO-Commands-30#entry-api-uo-useobject) · [Русский](RU-UO-Commands-31#entry-api-uo-useobject) · [English](EN-UO-Commands-24#entry-api-uo-useobject) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useobject) · [Français](FR-UO-Commands-26#entry-api-uo-useobject) · [Italiano](IT-UO-Commands-25#entry-api-uo-useobject) · [Español](ES-UO-Commands-25#entry-api-uo-useobject) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useobject) · [日本語](JA-UO-Commands-28#entry-api-uo-useobject) · [한국어](KO-UO-Commands-26#entry-api-uo-useobject)

<a name="entry-api-uo-useobject-uouseobject"></a>
## UO.UseObject

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-useobject-c-簽章"></a>
### C# 簽章

```csharp
void UO.UseObject(object? objID);
```

請求serial使用物件。橋接呼叫GameActions.DoubleClick；未搜尋該項目type。

<a name="entry-api-uo-useobject-參數"></a>
### 參數

- `objID` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。

<a name="entry-api-uo-useobject-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-useobject-行為"></a>
### 行為

- GetObject允許別名；未知名稱給出-1。呼叫後，運行時將TicksUse更新為UO.Timer的值；這是請求的時刻，而不是伺服器確認的時刻。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

<a name="entry-api-uo-useobject-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-useobject-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.UseObject");
UO.UseObject(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-useobject-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 請求serial使用物件。橋接呼叫GameActions.DoubleClick；未搜尋該項目type。

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UseObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useobject-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- GetObject允許別名；未知名稱給出-1。呼叫後，運行時將TicksUse更新為UO.Timer的值；這是請求的時刻，而不是伺服器確認的時刻。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UseObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useobject-3完整的輔助函數---腳本類"></a>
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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UseObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useobject-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-useobject-uouseobjectobjid--uouseobjectany"></a>
#### `UO.UseObject(objID)` — `UO.UseObject(Any)`

**參數:** `objID` (Any/Integer/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-6#helper-6bae7e7fb796a47e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ZH-TW-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "useobject": bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<a name="entry-api-uo-useobject-uouseobjectobjid--uouseobjectinteger"></a>
#### `UO.UseObject(objID)` — `UO.UseObject(Integer)`

**參數:** `objID` (Any/Integer/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](ZH-TW-Runtime-Helpers-9#helper-90cb4c05306cf655).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ZH-TW-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](ZH-TW-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void UseObject(int id)

        {

            bridge.UseObject(id);

            ticksUse = Timer();

        }
```

<a name="entry-api-uo-useobject-uouseobjectobjid--uouseobjectstring"></a>
#### `UO.UseObject(objID)` — `UO.UseObject(String)`

**參數:** `objID` (Any/Integer/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](ZH-TW-Runtime-Helpers-6#helper-61f77dc98822ac2d).
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](ZH-TW-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void UseObject(string id) => UseObject(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useotherpaperdollscroll"></a>

[Українська](UO-Commands-30#entry-api-uo-useotherpaperdollscroll) · [Русский](RU-UO-Commands-31#entry-api-uo-useotherpaperdollscroll) · [English](EN-UO-Commands-24#entry-api-uo-useotherpaperdollscroll) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useotherpaperdollscroll) · [Français](FR-UO-Commands-26#entry-api-uo-useotherpaperdollscroll) · [Italiano](IT-UO-Commands-25#entry-api-uo-useotherpaperdollscroll) · [Español](ES-UO-Commands-25#entry-api-uo-useotherpaperdollscroll) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useotherpaperdollscroll) · [日本語](JA-UO-Commands-28#entry-api-uo-useotherpaperdollscroll) · [한국어](KO-UO-Commands-26#entry-api-uo-useotherpaperdollscroll)

<a name="entry-api-uo-useotherpaperdollscroll-uouseotherpaperdollscroll"></a>
## UO.UseOtherPaperdollScroll

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-useotherpaperdollscroll-c-簽章"></a>
### C# 簽章

```csharp
void UO.UseOtherPaperdollScroll(object? objID);
```

透過橋使用指定的serial。 UseObject，通常會打開角色的紙娃娃。

<a name="entry-api-uo-useotherpaperdollscroll-參數"></a>
### 參數

- `objID` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。

<a name="entry-api-uo-useotherpaperdollscroll-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-useotherpaperdollscroll-行為"></a>
### 行為

- ObjID 指的是字符，而不是ID 滾動按鈕。該呼叫不會讀取 paperdoll 結構，也不會等待它開啟。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

<a name="entry-api-uo-useotherpaperdollscroll-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-useotherpaperdollscroll-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.UseOtherPaperdollScroll");
UO.UseOtherPaperdollScroll(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-useotherpaperdollscroll-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 透過橋使用指定的serial。 UseObject，通常會打開角色的紙娃娃。

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UseOtherPaperdollScroll(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useotherpaperdollscroll-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ObjID 指的是字符，而不是ID 滾動按鈕。該呼叫不會讀取 paperdoll 結構，也不會等待它開啟。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UseOtherPaperdollScroll(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useotherpaperdollscroll-3完整的輔助函數---腳本類"></a>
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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UseOtherPaperdollScroll(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useotherpaperdollscroll-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-useotherpaperdollscroll-uouseotherpaperdollscrollobjid--uouseotherpaperdollscrollany"></a>
#### `UO.UseOtherPaperdollScroll(objID)` — `UO.UseOtherPaperdollScroll(Any)`

**參數:** `objID` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-E#helper-e26a29101106942c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ZH-TW-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "useotherpaperdollscroll": bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useprimaryability"></a>

[Українська](UO-Commands-30#entry-api-uo-useprimaryability) · [Русский](RU-UO-Commands-31#entry-api-uo-useprimaryability) · [English](EN-UO-Commands-24#entry-api-uo-useprimaryability) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useprimaryability) · [Français](FR-UO-Commands-26#entry-api-uo-useprimaryability) · [Italiano](IT-UO-Commands-25#entry-api-uo-useprimaryability) · [Español](ES-UO-Commands-25#entry-api-uo-useprimaryability) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useprimaryability) · [日本語](JA-UO-Commands-28#entry-api-uo-useprimaryability) · [한국어](KO-UO-Commands-26#entry-api-uo-useprimaryability)

<a name="entry-api-uo-useprimaryability-uouseprimaryability"></a>
## UO.UsePrimaryAbility

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-useprimaryability-c-簽章"></a>
### C# 簽章

```csharp
void UO.UsePrimaryAbility();
```

召喚武器的主要能力。

<a name="entry-api-uo-useprimaryability-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-useprimaryability-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-useprimaryability-行為"></a>
### 行為

- UsePrimaryAbility透過Invoke傳輸GameActions.UsePrimaryAbility(_world)。未返回驗收簽收；主動能力單獨檢查。
- 在範例中，UO.Wait僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。
- GameActions 切換能力選擇位0x80。已選擇的能力發送 ID 0 並取消選擇；否則，兩個選擇位元均被清除，發送所選的ID，然後本地設定其位元。因此，再次呼叫它可能會關閉該功能。本地更改並不意味著成功命中或伺服器確認。

<a name="entry-api-uo-useprimaryability-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-useprimaryability-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.UsePrimaryAbility");
UO.UsePrimaryAbility();
```

<a name="entry-api-uo-useprimaryability-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 召喚武器的主要能力。

```csharp
UO.UsePrimaryAbility();
```

<a name="entry-api-uo-useprimaryability-2明確選項---腳本函數"></a>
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

<a name="entry-api-uo-useprimaryability-3完整的輔助函數---腳本類"></a>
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
<a name="entry-api-uo-useprimaryability-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-useprimaryability-uouseprimaryability--uouseprimaryability"></a>
#### `UO.UsePrimaryAbility()` — `UO.UsePrimaryAbility()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-4#helper-47b70857e0a94d46).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UsePrimaryAbility`](ZH-TW-Runtime-Helpers-3#helper-300738f8b2e1d3f3): `bridge.UsePrimaryAbility()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "useprimaryability": bridge.UsePrimaryAbility(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useproxy"></a>

[Українська](UO-Commands-30#entry-api-uo-useproxy) · [Русский](RU-UO-Commands-31#entry-api-uo-useproxy) · [English](EN-UO-Commands-24#entry-api-uo-useproxy) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useproxy) · [Français](FR-UO-Commands-26#entry-api-uo-useproxy) · [Italiano](IT-UO-Commands-25#entry-api-uo-useproxy) · [Español](ES-UO-Commands-25#entry-api-uo-useproxy) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useproxy) · [日本語](JA-UO-Commands-28#entry-api-uo-useproxy) · [한국어](KO-UO-Commands-26#entry-api-uo-useproxy)

<a name="entry-api-uo-useproxy-uouseproxy"></a>
## UO.UseProxy

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-useproxy-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.UseProxy();
```

檢查此會話是否配置為透過代理連線。

<a name="entry-api-uo-useproxy-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-useproxy-傳回值"></a>
### 傳回值

若配置了代理，則為int 1 (true)，否則為0 (false)。在 C# 中檢查 if (result != 0) 或 if (result == 1); result 的類型為 int，因此不允許 if (result) 和與 true 進行比較。該單位不確認代理可用性或成功授權。

<a name="entry-api-uo-useproxy-行為"></a>
### 行為

- 沒有參數。讀取此會話擁有者的設置，包括在沒有連接的情況下。不啟用或停用代理、不存取代理、不重新連線或洩漏密碼。沒有託管代理程式的常規 Full 傳回直接連線值。若要套用連線更改，請變更設定檔並重新啟動其會話。此設定檔用於登入和遊戲連線。

<a name="entry-api-uo-useproxy-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-useproxy-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.UseProxy();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-useproxy-1-uouseproxy---1---直接脚本"></a>
#### 1。 UO.UseProxy - 1 - 直接脚本

**參數與執行流程：**

- Main 返回目前設定。對於 proxy.example.invalid:1080，位址為“proxy.example.invalid”，連接埠1080，UseProxy == 1。對於直接連接，分別為「」、0、0。範例域是存根，而不是工作代理。

```csharp
return UO.UseProxy();
```

<a name="entry-api-uo-useproxy-2-uouseproxy--2--腳本函數"></a>
#### 2。 UO.UseProxy — 2 — 腳本函數

**參數與執行流程：**

- RouteLabel 建構已設定路由的簽章：位址：連接埠或直接連接的「direct」。登入名稱和密碼不可讀。

```csharp
return  RunScenario();
 object? RunScenario()
{
    return RouteLabel();
    return null;
}

dynamic RouteLabel()
{
    if (Truth(UO.UseProxy()))
    {
        return UO.ProxyIP() + ":" + Convert.ToString(UO.ProxyPort());
    }

    return "direct";
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useproxy-3-uouseproxy---3---場景類"></a>
#### 3。 UO.UseProxy - 3 - 場景類

**參數與執行流程：**

- RequireRoute 接收位址=“proxy.example.invalid”，連接埠=1080。檢查直到 UO.Connect 的所有三個設定。不匹配導致 0 沒有連接。比賽要求連接並給予1；這是一個請求，而不是進入遊戲的確認。更換兩個插頭； UO.Connected 單獨檢查。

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
        return RequireRoute("proxy.example.invalid", 1080);
        return null;
    }

    dynamic RequireRoute(dynamic address, dynamic port)
    {
        if (!(Truth(UO.UseProxy())))
        {
            return 0;
        }

        if (Truth(UO.ProxyIP() != address) || Truth(UO.ProxyPort() != port))
        {
            return 0;
        }

        UO.Connect();
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useproxy-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-useproxy-uouseproxy--uouseproxy"></a>
#### `UO.UseProxy()` — `UO.UseProxy()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-D#helper-d6e629239f63f115).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "useproxy": return new InjectionValue((bridge as IProxyMetadataBridge)?.UsesProxy == true ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-userec"></a>

[Українська](UO-Commands-31#entry-api-uo-userec) · [Русский](RU-UO-Commands-31#entry-api-uo-userec) · [English](EN-UO-Commands-24#entry-api-uo-userec) · [Deutsch](DE-UO-Commands-25#entry-api-uo-userec) · [Français](FR-UO-Commands-26#entry-api-uo-userec) · [Italiano](IT-UO-Commands-25#entry-api-uo-userec) · [Español](ES-UO-Commands-25#entry-api-uo-userec) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-userec) · [日本語](JA-UO-Commands-28#entry-api-uo-userec) · [한국어](KO-UO-Commands-26#entry-api-uo-userec)

<a name="entry-api-uo-userec-uouserec"></a>
## UO.UseRec

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-userec-c-簽章"></a>
### C# 簽章

```csharp
void UO.UseRec();
```

重複保存的舊命令UO。

<a name="entry-api-uo-userec-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-userec-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-userec-行為"></a>
### 行為

- TryDeserializeRecordedLegacyAction 檢查 YOKOREC1 前綴和鍵入的參數。無/無效條目 - 本機訊息，無操作。有效的條目使用已儲存的名稱和參數呼叫ExecuteLegacyManualAlias。
- replayingLegacyAction 標誌可保護重播不被寫入自身，並被清除 `finally`，即使出現錯誤也是如此。重複後條目不被刪除：UseRec可以再次呼叫。名稱/serial根據保存的類型和當前世界解析。
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。
- 此條目保留參數類型 int、double、string、recursive Array 和 void。其他物件寫為文字ToString；重複時，活動物件/句柄不會恢復。
- RecordedAction是設定檔的一般狀態，recordNextLegacyAction/replayingLegacyAction是這個InjectionApiUO的私有欄位。只有此實例記錄其下一個舊呼叫。另一個腳本可以清除或重做共享寫入，但不會消耗該實例的寫入等待標誌。

<a name="entry-api-uo-userec-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-userec-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.UseRec");
UO.UseRec();
```

<a name="entry-api-uo-userec-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 重複保存的舊命令UO。

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```

<a name="entry-api-uo-userec-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- TryDeserializeRecordedLegacyAction 檢查 YOKOREC1 前綴和鍵入的參數。無/無效條目 - 本機訊息，無操作。有效的條目使用已儲存的名稱和參數呼叫ExecuteLegacyManualAlias。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.Wait(250);
    UO.UseRec();
    return null;
}
```

<a name="entry-api-uo-userec-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- replayingLegacyAction 標誌可保護重播不被寫入自身，並被清除 `finally`，即使出現錯誤也是如此。重複後條目不被刪除：UseRec可以再次呼叫。名稱/serial根據保存的類型和當前世界解析。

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
        UO.SetRec();
        UO.Light(15);
        UO.UseRec();
        UO.Wait(250);
        UO.UseRec();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-userec-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-userec-uouserec--uouserec"></a>
#### `UO.UseRec()` — `UO.UseRec()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-A#helper-a8f7074a0b563cc9).
- [`InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedLegacyAction`](ZH-TW-Runtime-Helpers-7#helper-7815ddb7b91c6fe1): `TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-E#helper-e61e45c2b595e6b9): `ExecuteLegacyManualAlias(recordedName, recordedArguments)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "userec":

                    if (!TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments))

                    {

                        if (bridge != null) SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.");

                        break;

                    }

                    replayingLegacyAction = true;

                    try

                    {

                        ExecuteLegacyManualAlias(recordedName, recordedArguments);

                    }

                    finally

                    {

                        replayingLegacyAction = false;

                    }

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-usesecondaryability"></a>

[Українська](UO-Commands-31#entry-api-uo-usesecondaryability) · [Русский](RU-UO-Commands-31#entry-api-uo-usesecondaryability) · [English](EN-UO-Commands-24#entry-api-uo-usesecondaryability) · [Deutsch](DE-UO-Commands-25#entry-api-uo-usesecondaryability) · [Français](FR-UO-Commands-26#entry-api-uo-usesecondaryability) · [Italiano](IT-UO-Commands-25#entry-api-uo-usesecondaryability) · [Español](ES-UO-Commands-25#entry-api-uo-usesecondaryability) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-usesecondaryability) · [日本語](JA-UO-Commands-28#entry-api-uo-usesecondaryability) · [한국어](KO-UO-Commands-26#entry-api-uo-usesecondaryability)

<a name="entry-api-uo-usesecondaryability-uousesecondaryability"></a>
## UO.UseSecondaryAbility

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-usesecondaryability-c-簽章"></a>
### C# 簽章

```csharp
void UO.UseSecondaryAbility();
```

召喚額外的武器能力。

<a name="entry-api-uo-usesecondaryability-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-usesecondaryability-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-usesecondaryability-行為"></a>
### 行為

- UseSecondaryAbility透過Invoke傳輸GameActions.UseSecondaryAbility(_world)。未返回驗收簽收；主動能力單獨檢查。
- 在範例中，UO.Wait僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。
- GameActions 切換能力選擇位0x80。已選擇的能力發送 ID 0 並取消選擇；否則，兩個選擇位元均被清除，發送所選的ID，然後本地設定其位元。因此，再次呼叫它可能會關閉該功能。本地更改並不意味著成功命中或伺服器確認。

<a name="entry-api-uo-usesecondaryability-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-usesecondaryability-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.UseSecondaryAbility");
UO.UseSecondaryAbility();
```

<a name="entry-api-uo-usesecondaryability-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 召喚額外的武器能力。

```csharp
UO.UseSecondaryAbility();
```

<a name="entry-api-uo-usesecondaryability-2明確選項---腳本函數"></a>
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

<a name="entry-api-uo-usesecondaryability-3完整的輔助函數---腳本類"></a>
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
<a name="entry-api-uo-usesecondaryability-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-usesecondaryability-uousesecondaryability--uousesecondaryability"></a>
#### `UO.UseSecondaryAbility()` — `UO.UseSecondaryAbility()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-6#helper-6861951d616d7bd1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSecondaryAbility`](ZH-TW-Runtime-Helpers-4#helper-4686b5dd3eb62057): `bridge.UseSecondaryAbility()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "usesecondaryability": bridge.UseSecondaryAbility(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useselfpaperdollscroll"></a>

[Українська](UO-Commands-31#entry-api-uo-useselfpaperdollscroll) · [Русский](RU-UO-Commands-31#entry-api-uo-useselfpaperdollscroll) · [English](EN-UO-Commands-24#entry-api-uo-useselfpaperdollscroll) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useselfpaperdollscroll) · [Français](FR-UO-Commands-26#entry-api-uo-useselfpaperdollscroll) · [Italiano](IT-UO-Commands-25#entry-api-uo-useselfpaperdollscroll) · [Español](ES-UO-Commands-25#entry-api-uo-useselfpaperdollscroll) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useselfpaperdollscroll) · [日本語](JA-UO-Commands-28#entry-api-uo-useselfpaperdollscroll) · [한국어](KO-UO-Commands-26#entry-api-uo-useselfpaperdollscroll)

<a name="entry-api-uo-useselfpaperdollscroll-uouseselfpaperdollscroll"></a>
## UO.UseSelfPaperdollScroll

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-useselfpaperdollscroll-c-簽章"></a>
### C# 簽章

```csharp
void UO.UseSelfPaperdollScroll();
```

使用當前角色，通常會打開紙娃娃。

<a name="entry-api-uo-useselfpaperdollscroll-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-useselfpaperdollscroll-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-useselfpaperdollscroll-行為"></a>
### 行為

- ExecuteClientApiCompatibility 呼叫網橋。 UseObject(網橋。Self)。沒有單獨讀取或點擊 paperdoll 元素；這是self的正常請求UseObject。
- 在範例中，UO.Wait僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

<a name="entry-api-uo-useselfpaperdollscroll-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-useselfpaperdollscroll-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.UseSelfPaperdollScroll");
UO.UseSelfPaperdollScroll();
```

<a name="entry-api-uo-useselfpaperdollscroll-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 使用當前角色，通常會打開紙娃娃。

```csharp
UO.UseSelfPaperdollScroll();
```

<a name="entry-api-uo-useselfpaperdollscroll-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteClientApiCompatibility 呼叫網橋。 UseObject(網橋。Self)。沒有單獨讀取或點擊 paperdoll 元素；這是self的正常請求UseObject。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Self() != 0))
    {
        UO.UseSelfPaperdollScroll();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useselfpaperdollscroll-3完整的輔助函數---腳本類"></a>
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
        UO.UseSelfPaperdollScroll();
        UO.Wait(500);
        UO.Print(UO.Name());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useselfpaperdollscroll-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-useselfpaperdollscroll-uouseselfpaperdollscroll--uouseselfpaperdollscroll"></a>
#### `UO.UseSelfPaperdollScroll()` — `UO.UseSelfPaperdollScroll()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-2#helper-2ac8d003e9261d3a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ZH-TW-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "useselfpaperdollscroll": bridge.UseObject(bridge.Self); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useskill"></a>

[Українська](UO-Commands-31#entry-api-uo-useskill) · [Русский](RU-UO-Commands-31#entry-api-uo-useskill) · [English](EN-UO-Commands-24#entry-api-uo-useskill) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useskill) · [Français](FR-UO-Commands-26#entry-api-uo-useskill) · [Italiano](IT-UO-Commands-25#entry-api-uo-useskill) · [Español](ES-UO-Commands-25#entry-api-uo-useskill) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useskill) · [日本語](JA-UO-Commands-28#entry-api-uo-useskill) · [한국어](KO-UO-Commands-26#entry-api-uo-useskill)

<a name="entry-api-uo-useskill-uouseskill"></a>
## UO.UseSkill

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-useskill-c-簽章"></a>
### C# 簽章

```csharp
int UO.UseSkill(object? skillName);
```

要求伺服器按名稱使用該技能。僅有一個參數：skillName。 UO.UseSkill("Hiding")試圖隱藏自己的性格。如果技能需要目標，請透過遊戲瞄準器選擇它，或提前使用單獨的命令WaitTargetObject選擇它。

<a name="entry-api-uo-useskill-參數"></a>
### 參數

- `skillName` - 必填字串 - 技能的確切英文名稱，例如「隱藏」、「解剖」或「冥想」。大小寫並不重要；空格和底線不會自動修正。技能编号、serial、self、距离、恶名、maxZ、等待不在此转移。 [所有名字](ZH-TW-Skill-Catalog)。

<a name="entry-api-uo-useskill-傳回值"></a>
### 傳回值

int: 1/true——客戶端接受了請求；0/false - 未知名稱或本地故障。這不是技能成功、技能成長或隱身的標誌。如需秘密閱讀Hidden()。你可以寫 if UO.UseSkill("Hiding") { ... } 或與 1/true 比較。缺少或額外的參數是呼叫錯誤。

<a name="entry-api-uo-useskill-行為"></a>
### 行為

- 單一形式：UO.UseSkill(skillName)。沒有第二個或後續參數。搜尋、定位和等待由其他命令執行。
- 隱藏和冥想不需要選擇另一個物件。不要為他們準備WaitTargetObject：剩餘的爆發可能會對下一個外人的視線做出反應。
- 解剖學使用範圍。呼叫 UseSkill("Anatomy") 並用滑鼠選擇角色。要自動回應，先執行WaitTargetObject，然後執行UseSkill：這樣你就不會錯過伺服器的快速回應。
- UseSkill 不會建立或清除目標佇列。如果您已準備好回應，請在失敗/超時時清除它CancelWaitTarget。不要同時運行其他目擊場景。
- 中毒、挑釁和其他多步驟技能需要單獨處理額外的目標/工具。一個預先選擇的物體並不能完成任何技能。
- 字典中的名稱不保證無需工具即可使用。挖礦需要工具；咒語由Cast施展。規則和成功由伺服器決定。
- 接受的請求更新TicksSkill。團隊不期望隱身、效果、技能提升或隊列消耗。

<a name="entry-api-uo-useskill-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-useskill-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.UseSkill("Hiding");
UO.Print("UseSkill: " + Convert.ToString(result));
```

<a name="entry-api-uo-useskill-1透過隱藏隱藏---直接腳本"></a>
#### 1。透過隱藏隱藏 - 直接腳本

**參數與執行流程：**

- 隱藏是唯一的論點。 UO.Wait(1000) 給予反應時間； Hidden 讀取接收到的標誌。從UseSkill返回1並不代表你已經逃脫。

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(UO.Hidden()))
{
    return null;
}
if (!(Truth(UO.UseSkill("Hiding"))))
{
    UO.Print("Hiding request rejected");
    return null;
}
await Delay(1000);
if (Truth(UO.Hidden()))
{
    UO.Print("Character is hidden");
}
else
{
    UO.Print("Not hidden yet; check the game journal");
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useskill-2解剖與單獨準備的目標---腳本功能"></a>
#### 2。解剖與單獨準備的目標 - 腳本功能

**參數與執行流程：**

- 解剖學是唯一參數 UseSkill；mobile 指的是WaitTargetObject。 ASC 將十六進位字串GetSerial 轉換為數字以進行範圍檢查。 1500 — 範例中等待的毫秒數。最後清空剩餘隊列；查看遊戲中的解剖學結果。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var mobile = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(mobile <= 0) || Truth(mobile >= 0x40000000) || !(Truth(UO.Exists(mobile))))
    {
        return null;
    }

    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject(mobile);
        if (Truth(UO.UseSkill("Anatomy")))
        {
            await Delay(1500);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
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

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useskill-3冥想與法力觀察---腳本課"></a>
#### 3。冥想與法力觀察 - 腳本課

**參數與執行流程：**

- 冥想是沒有目的的。 before 儲存之前的法力，2000 是觀察期。法力增長可能還有其他原因；這並不是冥想的證明，也不是固定恢復率的承諾。

<a name="entry-api-uo-useskill-技能"></a>
### 技能

[技能](ZH-TW-Skill-Catalog)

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
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return null;
        }

        var before = UO.Mana();
        if (!(Truth(UO.UseSkill("Meditation"))))
        {
            UO.Print("Meditation request rejected");
            return null;
        }

        await Delay(2000);
        if (Truth(UO.Mana() > before))
        {
            UO.Print("Mana increased");
        }
        else
        {
            UO.Print("No mana increase observed yet");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useskill-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-useskill-uouseskillskillname--uouseskillstring"></a>
#### `UO.UseSkill(skillName)` — `UO.UseSkill(String)`

**參數:** `skillName` (String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UseSkill`](ZH-TW-Runtime-Helpers-3#helper-3ebd18055033b48c).
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillCore`](ZH-TW-Runtime-Helpers-F#helper-fdd3c128357cc5f2): `UseSkillCore(skillName)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int UseSkill(string skillName)

        {

            return UseSkillCore(skillName) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-usetype"></a>

[Українська](UO-Commands-31#entry-api-uo-usetype) · [Русский](RU-UO-Commands-31#entry-api-uo-usetype) · [English](EN-UO-Commands-24#entry-api-uo-usetype) · [Deutsch](DE-UO-Commands-25#entry-api-uo-usetype) · [Français](FR-UO-Commands-26#entry-api-uo-usetype) · [Italiano](IT-UO-Commands-25#entry-api-uo-usetype) · [Español](ES-UO-Commands-25#entry-api-uo-usetype) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-usetype) · [日本語](JA-UO-Commands-28#entry-api-uo-usetype) · [한국어](KO-UO-Commands-26#entry-api-uo-usetype)

<a name="entry-api-uo-usetype-uousetype"></a>
## UO.UseType

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-usetype-c-簽章"></a>
### C# 簽章

```csharp
int UO.UseType(object? @type);
int UO.UseType(object? @type, object? color);
int UO.UseType(object? @type, object? color, object? container);
int UO.UseType(object? @type, object? color, object? container, object? distance);
int UO.UseType(object? @type, object? color, object? container, object? distance, object? nearest);
int UO.UseType(object? @type, object? color, object? container, object? distance, object? nearest, object? maxZ);
```

找到所需的graphic/type中的一項並應用它。例如，喝背包中的藥水、打開附近的背包或使用選定容器中的物品。該指令不會搜尋或移動角色。如果某個項目需要範圍，則必須單獨準備目標。

<a name="entry-api-uo-usetype-參數"></a>
### 參數

- `type` — 項目的圖形：數字或十六進位字串；例如，0x0F0C是一種治療藥水，0x0E75是一個背包。這不是 serial 或 body 字元。負數或0xFFFF允許任何type；對於有意義的行動，準確的graphic更好。
- `color` — 項目的色調，預設 - 1（任意）。任何負數或0xFFFF都會刪除過濾器； 0 選擇未繪製的項目。不是惡名，也不是文字的顏色。
- `container` — 預設 -1：你的背包和裝載的子容器。 「my」的意思是一樣的。 「backpack」或容器明確的serial指定遞歸遍歷的根。 ground/「ground」/UO.Ground()，數字0/1僅表示世界的物體。 Self 不是 backpack 的同義詞；使用明確的背包。未知/空物件別名可以解析為背包：首先使用Exists檢查傳輸的容器。
- `distance` — 最大幾何 X/Y 範圍，而非路徑長度。預設或負參數是FindDistance。 0表示同一個單元格。對於容器中的物品，客戶會考慮與所有者的距離。
- `nearest` — 預設true：選擇最接近的，如果相等，則選擇較小的serial。 false：首次在不排序的遍歷中找到。不是項目數量或運作模式。
- `maxZ` — 世界高度 Z 與角色的最大絕對差。預設或負參數是FindVertical。 0 需要相同的Z。對於袋子中的物品，使用外容器離地面的高度或主人角色的高度；內部 Gump 座標不被視為世界座標。這是高度過濾器，而不是步行性或視線檢查。

<a name="entry-api-uo-usetype-傳回值"></a>
### 傳回值

int - 呼叫UseObject的項目的serial； 0 如果沒有匹配項。還用ReturnKindobject註冊？實際上返回一個數字。這不是 true/false 或伺服器的使用確認：檢查used != 0 而不是used == true。需要單獨檢查狀態、內容或日誌才能使效果成功。

<a name="entry-api-uo-usetype-行為"></a>
### 行為

- 從1到6爭論。要設定範圍，也要指定顏色和容器。若要指定 maxZ，請完成所有六個位置。数组type，掩模通过|此命令不接受其他目标。
- 常規形式使用int/string，擴展形式使用CompactUseType：僅項目、Ignore、距離和高度；容器會遞歸地遍歷已加載的內容。裝載容器不會自動開啟。 FindItem/FindCount/GetFoundItems 未由此分支更新。
- 每次呼叫都會計算一次共享所有者和容器的高度，以避免對每個堆疊重複遍歷。圓形或過深的容器鏈（128 未找到根的連結）不用作高度匹配。
- 維護了兩個object？的通用相容註冊：它將呼叫路由到網橋。 UseType使用背包上的FindType，更新Find*並選擇第一個結果。對於可預測的緊湊形式，請使用 int/string 而不是不適當值類型的隱式轉換。
- UseObject 發送施法動作，但該指令不會等待目標、治療、飲酒、開啟視窗或伺服器故障。搜尋範圍不擴展伺服器允許的使用範圍。
- 如果沒有匹配，緊湊形式將列印訊息並返回0。如果沒有角色/聯繫，則結果不應被視為允許採取行動。對於精確的ID，請使用[UO.UseObject](ZH-TW-UO-Commands-23#entry-api-uo-useobject)。

<a name="entry-api-uo-usetype-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-usetype-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.UseType(0x0F0C);
UO.Print("UseType: " + Convert.ToString(result));
```

<a name="entry-api-uo-usetype-1使用背包中的治療藥水---直接腳本"></a>
#### 1。使用背包中的治療藥水 - 直接腳本

**參數與執行流程：**

- 0x0F0C 是標準類型治療藥水的一個例子。伺服器可能會因字元條件、延遲或其自身規則而拒絕該操作。顏色和範圍未單獨指定：套用預設值。

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
{
    return null;
}
var used = UO.UseType(0x0F0C);
if (Truth(used == 0))
{
    UO.Print("No matching healing potion in the loaded backpack");
}
else
{
    UO.Print("Potion use requested; check health and the game message");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-usetype-2打開地面上兩個單元格內最近的背包---腳本函數"></a>
#### 2。打開地面上兩個單元格內最近的背包 - 腳本函數

**參數與執行流程：**

- 0x0E75 — type 背包，-1 — 任何 hue，ground — 世界上的物体。 2 - 单元格X/Y，true - 最接近，4 - 差异Z。返回包 — ID。內容的存取由伺服器決定；團隊沒有拿起背包。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.UseType(0x0E75, -1, "ground", 2, true, 4);
    if (Truth(bag != 0))
    {
        UO.AddObject("nearby_bag", bag);
    }
    else
    {
        UO.Print("No suitable ground backpack within the selected bounds");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-usetype-3使用預選容器中的項目---場景類"></a>
#### 3。使用預選容器中的項目 - 場景類

**參數與執行流程：**

- itemType — graphic 事物，源 — 單獨的 serial 容器。助手回傳 serial/0 與 UseType 相同。即使找到的項目也可能被伺服器禁止從其他人或遠端容器中使用。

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
        var source = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(source == 0) || !(Truth(UO.Exists(source))))
        {
            return null;
        }

        UO.AddObject("supply", source);
        var used = UseFromNamedSupply(0x0F0C);
        if (Truth(used == 0))
        {
            UO.Print("Supply item was not found with these filters");
        }

        return null;
    }

    dynamic UseFromNamedSupply(dynamic itemType)
    {
        var source = Asc(UO.GetSerial("supply"), 0);
        if (Truth(source == 0) || !(Truth(UO.Exists(source))))
        {
            return 0;
        }

        return UO.UseType(itemType, 0, source, 2, false, 16);
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-usetype-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-usetype-uousetypetype--uousetypeinteger"></a>
#### `UO.UseType(type)` — `UO.UseType(Integer)`

**參數:** `type` (Integer/String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](ZH-TW-Runtime-Helpers-D#helper-d554c24c718b2f64).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](ZH-TW-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(type, -1)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int UseType(int type) => UseType(type, -1);
```

<a name="entry-api-uo-usetype-uousetypetype--uousetypestring"></a>
#### `UO.UseType(type)` — `UO.UseType(String)`

**參數:** `type` (Integer/String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](ZH-TW-Runtime-Helpers-C#helper-cad298ba9bb0c0ae).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](ZH-TW-Runtime-Helpers-D#helper-d554c24c718b2f64): `UseType(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ZH-TW-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int UseType(string type) => UseType(ResolveType(type));
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypeanyany"></a>
#### `UO.UseType(type, color)` — `UO.UseType(Any,Any)`

**參數:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**結果:** `int` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-8#helper-810b98a09b752bc9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseType`](ZH-TW-Runtime-Helpers-4#helper-4cef1158a04f6ad1): `bridge.UseType(ResolveType(arguments[0]), arguments.Length > 1 ? Arg(1) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ZH-TW-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "usetype": return new InjectionValue(bridge.UseType(ResolveType(arguments[0]), arguments.Length > 1 ? Arg(1) : -1));
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypeintegerinteger"></a>
#### `UO.UseType(type, color)` — `UO.UseType(Integer,Integer)`

**參數:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](ZH-TW-Runtime-Helpers-6#helper-6a4068436c7d1372).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](ZH-TW-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(new[] { new InjectionValue(type), new InjectionValue(color) })`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int UseType(int type, int color) => CompactUseType(new[]

        {

            new InjectionValue(type),

            new InjectionValue(color)

        });
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypeintegerstring"></a>
#### `UO.UseType(type, color)` — `UO.UseType(Integer,String)`

**參數:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](ZH-TW-Runtime-Helpers-F#helper-f2568455b9f36ecf).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](ZH-TW-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(type, NumberConversions.ToInt(color))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int UseType(int type, string color) => UseType(type, NumberConversions.ToInt(color));
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypestringinteger"></a>
#### `UO.UseType(type, color)` — `UO.UseType(String,Integer)`

**參數:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](ZH-TW-Runtime-Helpers-4#helper-4664712bde2ea54b).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](ZH-TW-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(ResolveType(type), color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ZH-TW-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int UseType(string type, int color) => UseType(ResolveType(type), color);
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypestringstring"></a>
#### `UO.UseType(type, color)` — `UO.UseType(String,String)`

**參數:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](ZH-TW-Runtime-Helpers-8#helper-8a0726e6499cc3df).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](ZH-TW-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(ResolveType(type), NumberConversions.ToInt(color))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ZH-TW-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int UseType(string type, string color) => UseType(ResolveType(type), NumberConversions.ToInt(color));
```

<a name="entry-api-uo-usetype-uousetypetype-color-container--uousetypeanyanyany"></a>
#### `UO.UseType(type, color, container)` — `UO.UseType(Any,Any,Any)`

**參數:** `type` (Any), `color` (Any), `container` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](ZH-TW-Runtime-Helpers-E#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](ZH-TW-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a name="entry-api-uo-usetype-uousetypetype-color-container-distance--uousetypeanyanyanyany"></a>
#### `UO.UseType(type, color, container, distance)` — `UO.UseType(Any,Any,Any,Any)`

**參數:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](ZH-TW-Runtime-Helpers-E#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](ZH-TW-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a name="entry-api-uo-usetype-uousetypetype-color-container-distance-nearest--uousetypeanyanyanyanyany"></a>
#### `UO.UseType(type, color, container, distance, nearest)` — `UO.UseType(Any,Any,Any,Any,Any)`

**參數:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `nearest` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](ZH-TW-Runtime-Helpers-E#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](ZH-TW-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a name="entry-api-uo-usetype-uousetypetype-color-container-distance-nearest-maxz--uousetypeanyanyanyanyanyany"></a>
#### `UO.UseType(type, color, container, distance, nearest, maxZ)` — `UO.UseType(Any,Any,Any,Any,Any,Any)`

**參數:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](ZH-TW-Runtime-Helpers-E#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](ZH-TW-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-usevirtue"></a>

[Українська](UO-Commands-31#entry-api-uo-usevirtue) · [Русский](RU-UO-Commands-31#entry-api-uo-usevirtue) · [English](EN-UO-Commands-24#entry-api-uo-usevirtue) · [Deutsch](DE-UO-Commands-25#entry-api-uo-usevirtue) · [Français](FR-UO-Commands-26#entry-api-uo-usevirtue) · [Italiano](IT-UO-Commands-25#entry-api-uo-usevirtue) · [Español](ES-UO-Commands-25#entry-api-uo-usevirtue) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-usevirtue) · [日本語](JA-UO-Commands-28#entry-api-uo-usevirtue) · [한국어](KO-UO-Commands-26#entry-api-uo-usevirtue)

<a name="entry-api-uo-usevirtue-uousevirtue"></a>
## UO.UseVirtue

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-usevirtue-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.UseVirtue(object? virtueName);
```

要求運用美德。

<a name="entry-api-uo-usevirtue-參數"></a>
### 參數

- `virtueName` — 名稱榮譽/犧牲/勇敢/同情/誠實/謙遜/正義/靈性，不區分大小寫，刪除外部空格，或double-文本ID1..8。

<a name="entry-api-uo-usevirtue-傳回值"></a>
### 傳回值

數位標誌 int: 1 - 透過 Send_InvokeVirtueRequest 發送的有效 ID 1..8; 0 - 未知名稱/無效 ⟦1⟧；ID⧟。這不是對伺服器效果的確認。

<a name="entry-api-uo-usevirtue-行為"></a>
### 行為

- 名字匹配 ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8。此函數的數字解析使用 int.TryParse，不是 0x 轉換。
- 團隊本身不設定後續目標或檢查美德點/可用性；這是由伺服器決定的。

<a name="entry-api-uo-usevirtue-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-usevirtue-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.UseVirtue("Honor");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-usevirtue-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 要求運用美德。

```csharp
UO.Print(UO.UseVirtue("Honor"));
```

<a name="entry-api-uo-usevirtue-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 名字匹配 ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8。此函數的數字解析使用 int.TryParse，不是 0x 轉換。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.UseVirtue("1"));
    return null;
}
```

<a name="entry-api-uo-usevirtue-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 團隊本身不設定後續目標或檢查美德點/可用性；這是由伺服器決定的。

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
        var accepted = UO.UseVirtue("Honor");
        if (Truth(accepted))
        {
            UO.Print("Virtue request sent");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-usevirtue-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-usevirtue-uousevirtuevirtuename--uousevirtueany"></a>
#### `UO.UseVirtue(virtueName)` — `UO.UseVirtue(Any)`

**參數:** `virtueName` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-4#helper-4b1bdd32ce5382e1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseVirtue`](ZH-TW-Runtime-Helpers-F#helper-fc4696da57854248): `bridge.UseVirtue(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "usevirtue": return new InjectionValue(bridge.UseVirtue(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useworldobject"></a>

[Українська](UO-Commands-31#entry-api-uo-useworldobject) · [Русский](RU-UO-Commands-31#entry-api-uo-useworldobject) · [English](EN-UO-Commands-24#entry-api-uo-useworldobject) · [Deutsch](DE-UO-Commands-26#entry-api-uo-useworldobject) · [Français](FR-UO-Commands-26#entry-api-uo-useworldobject) · [Italiano](IT-UO-Commands-25#entry-api-uo-useworldobject) · [Español](ES-UO-Commands-25#entry-api-uo-useworldobject) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useworldobject) · [日本語](JA-UO-Commands-28#entry-api-uo-useworldobject) · [한국어](KO-UO-Commands-26#entry-api-uo-useworldobject)

<a name="entry-api-uo-useworldobject-uouseworldobject"></a>
## UO.UseWorldObject

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-useworldobject-c-簽章"></a>
### C# 簽章

```csharp
void UO.UseWorldObject(object? serialOrName);
```

啟用serialOrName到GetObject並呼叫UseObject。字串名稱是物件別名，而不是名稱graphic/type。

<a name="entry-api-uo-useworldobject-參數"></a>
### 參數

- `serialOrName` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。

<a name="entry-api-uo-useworldobject-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-useworldobject-行為"></a>
### 行為

- 直接在元資料中註冊到UserObject。這是serial的正常使用，而不是伺服器範圍的搜尋。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

<a name="entry-api-uo-useworldobject-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-useworldobject-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.UseWorldObject");
UO.UseWorldObject(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-useworldobject-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 啟用serialOrName到GetObject並呼叫UseObject。字串名稱是物件別名，而不是名稱graphic/type。

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UseWorldObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useworldobject-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 直接在元資料中註冊到UserObject。這是serial的正常使用，而不是伺服器範圍的搜尋。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UseWorldObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useworldobject-3完整的輔助函數---腳本類"></a>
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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UseWorldObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useworldobject-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-useworldobject-uouseworldobjectserialorname--uouseworldobjectany"></a>
#### `UO.UseWorldObject(serialOrName)` — `UO.UseWorldObject(Any)`

**參數:** `serialOrName` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UserObject`](ZH-TW-Runtime-Helpers-5#helper-52925042db245568).
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](ZH-TW-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(GetObject(serialOrName))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(serialOrName)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void UserObject(InjectionValue serialOrName)

            => UseObject(GetObject(serialOrName));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-userobject"></a>

[Українська](UO-Commands-31#entry-api-uo-userobject) · [Русский](RU-UO-Commands-31#entry-api-uo-userobject) · [English](EN-UO-Commands-24#entry-api-uo-userobject) · [Deutsch](DE-UO-Commands-26#entry-api-uo-userobject) · [Français](FR-UO-Commands-26#entry-api-uo-userobject) · [Italiano](IT-UO-Commands-25#entry-api-uo-userobject) · [Español](ES-UO-Commands-25#entry-api-uo-userobject) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-userobject) · [日本語](JA-UO-Commands-28#entry-api-uo-userobject) · [한국어](KO-UO-Commands-26#entry-api-uo-userobject)

<a name="entry-api-uo-userobject-uouserobject"></a>
## UO.UserObject

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-userobject-c-簽章"></a>
### C# 簽章

```csharp
void UO.UserObject(object? serialOrName);
```

啟用serialOrName到GetObject並呼叫UseObject。字串名稱是物件別名，而不是名稱graphic/type。

<a name="entry-api-uo-userobject-參數"></a>
### 參數

- `serialOrName` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。

<a name="entry-api-uo-userobject-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-userobject-行為"></a>
### 行為

- 使用路徑與UO.UseWorldObject相同。此指令不會建立自訂物件或新增名稱 AddObject。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

<a name="entry-api-uo-userobject-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-userobject-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.UserObject");
UO.UserObject(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-userobject-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 啟用serialOrName到GetObject並呼叫UseObject。字串名稱是物件別名，而不是名稱graphic/type。

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UserObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-userobject-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 使用路徑與UO.UseWorldObject相同。此指令不會建立自訂物件或新增名稱 AddObject。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UserObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-userobject-3完整的輔助函數---腳本類"></a>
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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UserObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-userobject-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-userobject-uouserobjectserialorname--uouserobjectany"></a>
#### `UO.UserObject(serialOrName)` — `UO.UserObject(Any)`

**參數:** `serialOrName` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UserObject`](ZH-TW-Runtime-Helpers-5#helper-52925042db245568).
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](ZH-TW-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(GetObject(serialOrName))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(serialOrName)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void UserObject(InjectionValue serialOrName)

            => UseObject(GetObject(serialOrName));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-userstaticexists"></a>

[Українська](UO-Commands-31#entry-api-uo-userstaticexists) · [Русский](RU-UO-Commands-31#entry-api-uo-userstaticexists) · [English](EN-UO-Commands-24#entry-api-uo-userstaticexists) · [Deutsch](DE-UO-Commands-26#entry-api-uo-userstaticexists) · [Français](FR-UO-Commands-26#entry-api-uo-userstaticexists) · [Italiano](IT-UO-Commands-25#entry-api-uo-userstaticexists) · [Español](ES-UO-Commands-25#entry-api-uo-userstaticexists) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-userstaticexists) · [日本語](JA-UO-Commands-28#entry-api-uo-userstaticexists) · [한국어](KO-UO-Commands-26#entry-api-uo-userstaticexists)

<a name="entry-api-uo-userstaticexists-uouserstaticexists"></a>
## UO.UserStaticExists

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-userstaticexists-c-簽章"></a>
### C# 簽章

```csharp
int UO.UserStaticExists(object? id);
```

檢查使用者靜態記錄中是否存在ID。

<a name="entry-api-uo-userstaticexists-參數"></a>
### 參數

- `id` — int ID AddUserStatic；不是graphic/type，也不是serial。

<a name="entry-api-uo-userstaticexists-傳回值"></a>
### 傳回值

數字標誌int：1 - 鑰匙處於狀態。 UserStatics、0 - 缺席。

<a name="entry-api-uo-userstaticexists-行為"></a>
### 行為

- 運行時字典中僅檢查ContainsKey。不檢查地圖上物件的可見性、橋物件的成功創建以及伺服器世界。
- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="entry-api-uo-userstaticexists-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-userstaticexists-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.UserStaticExists(1);
UO.Print("UserStaticExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-userstaticexists-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 檢查使用者靜態記錄中是否存在ID。

```csharp
UO.Print(UO.UserStaticExists(1));
```

<a name="entry-api-uo-userstaticexists-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 運行時字典中僅檢查ContainsKey。不檢查地圖上物件的可見性、橋物件的成功創建以及伺服器世界。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-userstaticexists-3完整的輔助函數---腳本類"></a>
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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.UserStaticExists(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-userstaticexists-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-userstaticexists-uouserstaticexistsid--uouserstaticexistsany"></a>
#### `UO.UserStaticExists(id)` — `UO.UserStaticExists(Any)`

**參數:** `id` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UserStaticExists`](ZH-TW-Runtime-Helpers-E#helper-ea378349ef2393b3).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int UserStaticExists(InjectionValue id)

            => state.UserStatics.ContainsKey(NumberConversions.ToInt(id)) ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-vendormenu"></a>

[Українська](UO-Commands-31#entry-api-uo-vendormenu) · [Русский](RU-UO-Commands-31#entry-api-uo-vendormenu) · [English](EN-UO-Commands-24#entry-api-uo-vendormenu) · [Deutsch](DE-UO-Commands-26#entry-api-uo-vendormenu) · [Français](FR-UO-Commands-26#entry-api-uo-vendormenu) · [Italiano](IT-UO-Commands-25#entry-api-uo-vendormenu) · [Español](ES-UO-Commands-25#entry-api-uo-vendormenu) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-vendormenu) · [日本語](JA-UO-Commands-28#entry-api-uo-vendormenu) · [한국어](KO-UO-Commands-26#entry-api-uo-vendormenu)

<a name="entry-api-uo-vendormenu-uovendormenu"></a>
## UO.VendorMenu

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-vendormenu-c-簽章"></a>
### C# 簽章

```csharp
void UO.VendorMenu(object? vendor);
void UO.VendorMenu(object? menu, object? choice);
```

使用賣家或註冊永久選單掛鉤。

<a name="entry-api-uo-vendormenu-參數"></a>
### 參數

- `vendor` — 具有一個參數的表單：serial/賣家物件的別名。
- `menu` — 具有兩個參數的表單：標題和選單元素，都是文字。這是一個不同的操作；第一個參數不是serial。
- `choice` — 具有兩個參數的表單：標題和選單元素，都是文字。這是一個不同的操作；第一個參數不是serial。

<a name="entry-api-uo-vendormenu-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-vendormenu-行為"></a>
### 行為

- 一個參數稱為橋。 UseObject。這兩個參數呼叫bridge.AddMenuHook(menu,choice,true)，其中true表示可重複的鉤子。
- 單一參數使用商人物件。兩個參數只註冊可重複的自動回應，直到擁有者結束或明確取消；不會自動購買或出售。選單由伺服器傳送。
- 以不區分大小寫的子字串比對，選取第一個符合的已開啟選單與第一個符合的項目。空字串符合任何文字；文字形式的數字仍是子字串，而非索引。成功選取會傳送回應並關閉選單。單次規則會消耗，重複規則可再次回應；兩者都會在擁有者結束或明確取消時失效。


<!-- MENU-HOOK-OWNER-LIFETIME -->
<a name="entry-api-uo-vendormenu-自動選單回應的有效期間"></a>
### 自動選單回應的有效期間

腳本建立的規則屬於該次執行及目前具名背景程序的呼叫。擁有者停止、正常結束或發生未處理例外時，其規則會自動失效。

`UO.WaitMenu` 的每條規則在成功選取後消耗。`UO.AutoMenu` 與雙參數 `UO.VendorMenu` 只有在擁有者仍有效時才能重複回應。「持久」表示在此生命週期內可重複使用。

停止背景程序會保留主程序、其他腳本及手動主控台設定的規則。`UO.CancelMenu()` 仍會明確清除本用戶端的所有自動回應；請勿將它加入 `finally` 作為擁有者清理方式。

`UO.MenuHookPresent()` 會移除已失效的註冊；本用戶端只要仍有任何擁有者的有效規則就回傳 `1`，否則回傳 `0`。

註冊規則的範例使用 `UO.Wait(10000)`，讓擁有者在等待 10 秒期間維持有效。這不會開啟選單；請在此期間開啟適當的遊戲物件。擁有者結束時，尚未使用的規則也會失效。

<!-- END-MENU-HOOK-OWNER-LIFETIME -->

<a name="entry-api-uo-vendormenu-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-vendormenu-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.VendorMenu");
UO.VendorMenu("lasttarget");
```

<a name="entry-api-uo-vendormenu-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 使用賣家或註冊永久選單掛鉤。

```csharp
if (Truth(UO.Exists("lasttarget")))
{
    UO.VendorMenu("lasttarget");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-vendormenu-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 一個參數稱為橋。 UseObject。這兩個參數呼叫bridge.AddMenuHook(menu,choice,true)，其中true表示可重複的鉤子。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.VendorMenu("Vendor", "Buy");
    // 等待選單期間維持擁有者有效。
    UO.Wait(10000);
    return null;
}
```

<a name="entry-api-uo-vendormenu-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 雙參數形式只會在擁有者有效期間重複回應。選單由伺服器傳送；此指令不會購買或出售。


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
        UO.VendorMenu("Vendor", "Buy");
        UO.Print(UO.MenuHookPresent());
        // 等待選單期間維持擁有者有效。
        UO.Wait(10000);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-vendormenu-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-vendormenu-uovendormenuvendor--uovendormenuany"></a>
#### `UO.VendorMenu(vendor)` — `UO.VendorMenu(Any)`

**參數:** `vendor` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-3#helper-33895f859f1c4a3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](ZH-TW-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ZH-TW-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ZH-TW-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ZH-TW-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<a name="entry-api-uo-vendormenu-uovendormenumenu-choice--uovendormenuanyany"></a>
#### `UO.VendorMenu(menu, choice)` — `UO.VendorMenu(Any,Any)`

**參數:** `menu` (Any), `choice` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-3#helper-33895f859f1c4a3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](ZH-TW-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ZH-TW-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ZH-TW-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ZH-TW-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-version"></a>

[Українська](UO-Commands-31#entry-api-uo-version) · [Русский](RU-UO-Commands-31#entry-api-uo-version) · [English](EN-UO-Commands-24#entry-api-uo-version) · [Deutsch](DE-UO-Commands-26#entry-api-uo-version) · [Français](FR-UO-Commands-26#entry-api-uo-version) · [Italiano](IT-UO-Commands-25#entry-api-uo-version) · [Español](ES-UO-Commands-26#entry-api-uo-version) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-version) · [日本語](JA-UO-Commands-28#entry-api-uo-version) · [한국어](KO-UO-Commands-26#entry-api-uo-version)

<a name="entry-api-uo-version-uoversion"></a>
## UO.Version

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-version-c-簽章"></a>
### C# 簽章

```csharp
void UO.Version();
```

列印產品的名稱和運行時版本。

<a name="entry-api-uo-version-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-version-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-version-行為"></a>
### 行為

- ExecuteLegacyManualAlias 透過 SystemMessage 輸出橋。 RuntimeProductName 和橋。 RuntimeProductVersion。這是一個日誌字串，而不是傳回的版本號。
- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

<a name="entry-api-uo-version-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-version-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.Version");
UO.Version();
```

<a name="entry-api-uo-version-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 列印產品的名稱和運行時版本。

```csharp
UO.Version();
```

<a name="entry-api-uo-version-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias 透過 SystemMessage 輸出橋。 RuntimeProductName 和橋。 RuntimeProductVersion。這是一個日誌字串，而不是傳回的版本號。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Version();
    UO.Help();
    return null;
}
```

<a name="entry-api-uo-version-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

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
        UO.Version();
        UO.Print(UO.GetUserCodepage());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-version-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-version-uoversion--uoversion"></a>
#### `UO.Version()` — `UO.Version()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-0#helper-00ae4218cfb47a48).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](ZH-TW-Runtime-Helpers-A#helper-a0531e710e3c33a8): `bridge.RuntimeProductName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](ZH-TW-Runtime-Helpers-0#helper-0582d841b89f6032): `bridge.RuntimeProductVersion`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "version": SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}"); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-viewrange"></a>

<a name="entry-api-uo-viewrange-uo-viewrange"></a>
<a name="entry-api-uo-viewrange-uoviewrange"></a>
## UO.ViewRange

[進入點實作](ZH-TW-Runtime-Entry-Points#entry-uo-viewrange)

[Українська](UO-Topic-gameplay-settings#uo-viewrange) · [English](EN-UO-Topic-gameplay-settings#uo-viewrange) · [Русский](RU-UO-Topic-gameplay-settings#uo-viewrange) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-viewrange) · [Français](FR-UO-Topic-gameplay-settings#uo-viewrange) · [Italiano](IT-UO-Topic-gameplay-settings#uo-viewrange) · [Español](ES-UO-Topic-gameplay-settings#uo-viewrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-viewrange) · [日本語](JA-UO-Topic-gameplay-settings#uo-viewrange) · [한국어](KO-UO-Topic-gameplay-settings#uo-viewrange)

<a name="entry-api-uo-viewrange-uo-viewrange-signatures"></a>
<a name="entry-api-uo-viewrange-c-簽章"></a>
### C# 簽章

```csharp
int UO.ViewRange();
void UO.ViewRange(int value);
```

<a name="entry-api-uo-viewrange-uo-viewrange-purpose"></a>
<a name="entry-api-uo-viewrange-用途"></a>
### 用途

無參數時讀取；一個參數時修改 — 請求的可視距離.

<a name="entry-api-uo-viewrange-uo-viewrange-parameters"></a>
<a name="entry-api-uo-viewrange-參數"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `int` | 請求的可視距離. 世界格數. 數值會限制在 5…24。 |

沒有參數。 → getter.

<a name="entry-api-uo-viewrange-uo-viewrange-returns"></a>
<a name="entry-api-uo-viewrange-傳回值"></a>
### 傳回值

`int` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `18`.

<a name="entry-api-uo-viewrange-uo-viewrange-ownership"></a>
<a name="entry-api-uo-viewrange-作用範圍"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="entry-api-uo-viewrange-uo-viewrange-behavior"></a>
<a name="entry-api-uo-viewrange-實際行為"></a>
### 實際行為

客戶端傳送 `0xC8` 距離請求，取 GUI、執行中指令碼及明確聊天設定的最大值。擁有者結束時會釋放自己的請求。伺服器回覆限制物件保留範圍，但不改寫 GUI／指令碼請求。`FindDistance` 為獨立設定。

`BadNewbieGameplayContexts.RefreshSessionViewRange → Send_ClientViewRange (0xC8) → World.EffectiveObjectViewRange`.

<a name="entry-api-uo-viewrange-uo-viewrange-examples"></a>
<a name="entry-api-uo-viewrange-獨立範例"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
int current = UO.ViewRange();
UO.Print("ViewRange: " + current);
```

```csharp
UO.FindDistance(7);
UO.ViewRange(22);
UO.Print("Visibility: " + UO.ViewRange());
UO.Print("Find distance is separate: " + UO.FindDistance());
UO.Wait(2500);
```

<a name="entry-api-uo-viewrange-uo-viewrange-chat"></a>
<a name="entry-api-uo-viewrange-透過聊天"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,ViewRange
,ViewRange 22
```

<a name="entry-api-uo-viewrange-uo-viewrange-related"></a>
<a name="entry-api-uo-viewrange-相關指令"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)


<a name="entry-api-uo-waitforclienttargetresponse"></a>

[Українська](UO-Commands-31#entry-api-uo-waitforclienttargetresponse) · [Русский](RU-UO-Commands-31#entry-api-uo-waitforclienttargetresponse) · [English](EN-UO-Commands-24#entry-api-uo-waitforclienttargetresponse) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitforclienttargetresponse) · [Français](FR-UO-Commands-26#entry-api-uo-waitforclienttargetresponse) · [Italiano](IT-UO-Commands-25#entry-api-uo-waitforclienttargetresponse) · [Español](ES-UO-Commands-26#entry-api-uo-waitforclienttargetresponse) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitforclienttargetresponse) · [日本語](JA-UO-Commands-28#entry-api-uo-waitforclienttargetresponse) · [한국어](KO-UO-Commands-26#entry-api-uo-waitforclienttargetresponse)

<a name="entry-api-uo-waitforclienttargetresponse-uowaitforclienttargetresponse"></a>
## UO.WaitForClientTargetResponse

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-waitforclienttargetresponse-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.WaitForClientTargetResponse(object? maxWaitTimeMS);
```

等待本地選擇ClientRequestObjectTarget/ClientRequestTileTarget完成。

<a name="entry-api-uo-waitforclienttargetresponse-參數"></a>
### 參數

- `maxWaitTimeMS` — 最長時間（以毫秒為單位）。 0和負值給予一次檢查，無需無限期等待。

<a name="entry-api-uo-waitforclienttargetresponse-傳回值"></a>
### 傳回值

int 1 - 已收到回應，包括取消； 0 - 逾時已過。對於1，仍然檢查ClientTargetResponse的長度。使用 0 遊標本身不會自動關閉。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="entry-api-uo-waitforclienttargetresponse-行為"></a>
### 行為

- 原生引擎收到目標狀態變更通知時會繼續等待流程。停止腳本會中斷等待。
- 如果沒有先前的 ClientRequest*，新選擇將不會開始。

<a name="entry-api-uo-waitforclienttargetresponse-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-waitforclienttargetresponse-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.WaitForClientTargetResponse(5000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-waitforclienttargetresponse-1選擇一個項目或角色---直接腳本"></a>
#### 1。選擇一個項目或角色 - 直接腳本

**參數與執行流程：**

- 5000 — 按一下等待逾時（以毫秒為單位）。新的查詢會重置先前的結果。
- 五個欄位的陣列指示選定的物件。結果[0]是serial，而不是type。

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitforclienttargetresponse-2讀取所選圖塊的座標---腳本函數"></a>
#### 2。讀取所選圖塊的座標 - 腳本函數

**參數與執行流程：**

- 結果[1] - graphic，結果[2]/[3]/[4] - X/Y/Z。世界圖塊serial的結果[0]等於0。
- 類型、座標和 serial 是單獨的字段。該數組中沒有靜態層索引。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestTileTarget();
    if (Truth(UO.WaitForClientTargetResponse(5000)))
    {
        var result = UO.ClientTargetResponse();
        if (Truth(ArrayLength(result) == 5))
        {
            UO.Print("Type: " + UO.Int2Hex(result[1]));
            UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitforclienttargetresponse-3將超時與完整回應結構分開---腳本類"></a>
#### 3。將超時與完整回應結構分開 - 腳本類

**參數與執行流程：**

- 超時以毫秒為單位指定。成功的等待意味著回應，必須單獨檢查回應的內容。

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
        UO.ClientRequestTileTarget();
        int ready = UO.WaitForClientTargetResponse(3000);
        if (ready == 0)
        {
            UO.CancelTarget();
            UO.Print("Selection timed out");
            return false;
        }

        var response = (object? [])UO.ClientTargetResponse();
        if (response.Length != 5)
            return false;
        UO.Print($"Tile coordinates: {response[2]}, {response[3]}, {response[4]}");
        return true;
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitforclienttargetresponse-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-waitforclienttargetresponse-uowaitforclienttargetresponsemaxwaittimems--uowaitforclienttargetresponseany"></a>
#### `UO.WaitForClientTargetResponse(maxWaitTimeMS)` — `UO.WaitForClientTargetResponse(Any)`

**參數:** `maxWaitTimeMS` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-2#helper-20001757852bc73e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitForClientTargetResponse`](ZH-TW-Runtime-Helpers-A#helper-a69013b2bfee3b54): `bridge.WaitForClientTargetResponse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "waitforclienttargetresponse": return new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waitgumpcheck"></a>

[Українська](UO-Commands-31#entry-api-uo-waitgumpcheck) · [Русский](RU-UO-Commands-31#entry-api-uo-waitgumpcheck) · [English](EN-UO-Commands-24#entry-api-uo-waitgumpcheck) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitgumpcheck) · [Français](FR-UO-Commands-26#entry-api-uo-waitgumpcheck) · [Italiano](IT-UO-Commands-25#entry-api-uo-waitgumpcheck) · [Español](ES-UO-Commands-26#entry-api-uo-waitgumpcheck) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitgumpcheck) · [日本語](JA-UO-Commands-28#entry-api-uo-waitgumpcheck) · [한국어](KO-UO-Commands-26#entry-api-uo-waitgumpcheck)

<a name="entry-api-uo-waitgumpcheck-uowaitgumpcheck"></a>
## UO.WaitGumpCheck

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-waitgumpcheck-c-簽章"></a>
### C# 簽章

```csharp
void UO.WaitGumpCheck(object? index, object? state);
void UO.WaitGumpCheck(object? index, object? state, object? index2, object? state2);
void UO.WaitGumpCheck(object? index, object? state, object? index2, object? state2, object? index3, object? state3);
```

更改目前命令的最多三個複選框字段。

<a name="entry-api-uo-waitgumpcheck-參數"></a>
### 參數

- `index` — int ID 元素或零索引，如 SetGump。參數成對出現：選擇器、值。
- `index2` — int ID 元素或零索引，如 SetGump。參數成對出現：選擇器、值。
- `index3` — int ID 元素或零索引，如 SetGump。參數成對出現：選擇器、值。
- `state` — 通過 ToString 的字段值。 Checkbox包含“checked”/“true”/非零數字； textentry 接受文字。
- `state2` — 通過 ToString 的字段值。 Checkbox包含“checked”/“true”/非零數字； textentry 接受文字。
- `state3` — 通過 ToString 的字段值。 Checkbox包含“checked”/“true”/非零數字； textentry 接受文字。

<a name="entry-api-uo-waitgumpcheck-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-waitgumpcheck-行為"></a>
### 行為

- ExecuteLegacyManualAlias 成對地遍歷參數並為每個參數呼叫 SetGumpValue(-1, "checkbox", 選擇器, value)。所有註冊表格都是2、4或6參數。
- UO.Wait 這個名字並不意味著等待：沒有阻塞，也沒有等待未來的隊列。如果缺少该字段，则会显示错误。不發送按鈕響應。

<a name="entry-api-uo-waitgumpcheck-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-waitgumpcheck-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.WaitGumpCheck");
UO.WaitGumpCheck(0, 1);
```

<a name="entry-api-uo-waitgumpcheck-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 更改目前命令的最多三個複選框字段。

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpCheck(0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitgumpcheck-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias 成對地遍歷參數並為每個參數呼叫 SetGumpValue(-1, "checkbox", 選擇器, value)。所有註冊表格都是2、4或6參數。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpCheck(0, 1, 1, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitgumpcheck-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- UO.Wait 這個名字並不意味著等待：沒有阻塞，也沒有等待未來的隊列。如果缺少该字段，则会显示错误。不發送按鈕響應。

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.WaitGumpCheck(0, 1, 1, 0, 2, 1);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitgumpcheck-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-waitgumpcheck-uowaitgumpcheckindex-state--uowaitgumpcheckanyany"></a>
#### `UO.WaitGumpCheck(index, state)` — `UO.WaitGumpCheck(Any,Any)`

**參數:** `index` (Any), `state` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-B#helper-b7ec0a930ff0afa7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](ZH-TW-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ZH-TW-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "waitgumpcheck":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1));

                    break;
```

<a name="entry-api-uo-waitgumpcheck-uowaitgumpcheckindex-state-index2-state2--uowaitgumpcheckanyanyanyany"></a>
#### `UO.WaitGumpCheck(index, state, index2, state2)` — `UO.WaitGumpCheck(Any,Any,Any,Any)`

**參數:** `index` (Any), `state` (Any), `index2` (Any), `state2` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-B#helper-b7ec0a930ff0afa7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](ZH-TW-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ZH-TW-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "waitgumpcheck":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1));

                    break;
```

<a name="entry-api-uo-waitgumpcheck-uowaitgumpcheckindex-state-index2-state2-index3-state3--uowaitgumpcheckanyanyanyanyanyany"></a>
#### `UO.WaitGumpCheck(index, state, index2, state2, index3, state3)` — `UO.WaitGumpCheck(Any,Any,Any,Any,Any,Any)`

**參數:** `index` (Any), `state` (Any), `index2` (Any), `state2` (Any), `index3` (Any), `state3` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-B#helper-b7ec0a930ff0afa7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](ZH-TW-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ZH-TW-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "waitgumpcheck":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waitgumpentry"></a>

[Українська](UO-Commands-31#entry-api-uo-waitgumpentry) · [Русский](RU-UO-Commands-31#entry-api-uo-waitgumpentry) · [English](EN-UO-Commands-24#entry-api-uo-waitgumpentry) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitgumpentry) · [Français](FR-UO-Commands-26#entry-api-uo-waitgumpentry) · [Italiano](IT-UO-Commands-26#entry-api-uo-waitgumpentry) · [Español](ES-UO-Commands-26#entry-api-uo-waitgumpentry) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitgumpentry) · [日本語](JA-UO-Commands-28#entry-api-uo-waitgumpentry) · [한국어](KO-UO-Commands-27#entry-api-uo-waitgumpentry)

<a name="entry-api-uo-waitgumpentry-uowaitgumpentry"></a>
## UO.WaitGumpEntry

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-waitgumpentry-c-簽章"></a>
### C# 簽章

```csharp
void UO.WaitGumpEntry(object? index, object? text);
void UO.WaitGumpEntry(object? index, object? text, object? index2, object? text2);
void UO.WaitGumpEntry(object? index, object? text, object? index2, object? text2, object? index3, object? text3);
```

更改目前命令的最多三個文字輸入欄位。

<a name="entry-api-uo-waitgumpentry-參數"></a>
### 參數

- `index` — int ID 元素或零索引，如 SetGump。參數成對出現：選擇器、值。
- `index2` — int ID 元素或零索引，如 SetGump。參數成對出現：選擇器、值。
- `index3` — int ID 元素或零索引，如 SetGump。參數成對出現：選擇器、值。
- `text` — 通過 ToString 的字段值。 Checkbox包含“checked”/“true”/非零數字； textentry 接受文字。
- `text2` — 通過 ToString 的字段值。 Checkbox包含“checked”/“true”/非零數字； textentry 接受文字。
- `text3` — 通過 ToString 的字段值。 Checkbox包含“checked”/“true”/非零數字； textentry 接受文字。

<a name="entry-api-uo-waitgumpentry-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-waitgumpentry-行為"></a>
### 行為

- ExecuteLegacyManualAlias 成對地遍歷參數並為每個參數呼叫 SetGumpValue(-1, "textentry", 選擇器, value)。所有註冊表格都是2、4或6參數。
- UO.Wait 這個名字並不意味著等待：沒有阻塞，也沒有等待未來的隊列。如果缺少该字段，则会显示错误。不發送按鈕響應。

<a name="entry-api-uo-waitgumpentry-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-waitgumpentry-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.WaitGumpEntry");
UO.WaitGumpEntry(0, "Example");
```

<a name="entry-api-uo-waitgumpentry-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 更改目前命令的最多三個文字輸入欄位。

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpEntry(0, "Example");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitgumpentry-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias 成對地遍歷參數並為每個參數呼叫 SetGumpValue(-1, "textentry", 選擇器, value)。所有註冊表格都是2、4或6參數。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpEntry(0, "First", 1, "Second");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitgumpentry-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- UO.Wait 這個名字並不意味著等待：沒有阻塞，也沒有等待未來的隊列。如果缺少该字段，则会显示错误。不發送按鈕響應。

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.WaitGumpEntry(0, "First", 1, "Second", 2, "Third");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitgumpentry-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-waitgumpentry-uowaitgumpentryindex-text--uowaitgumpentryanyany"></a>
#### `UO.WaitGumpEntry(index, text)` — `UO.WaitGumpEntry(Any,Any)`

**參數:** `index` (Any), `text` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-1#helper-13f003c9fc271734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](ZH-TW-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ZH-TW-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "waitgumpentry":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1));

                    break;
```

<a name="entry-api-uo-waitgumpentry-uowaitgumpentryindex-text-index2-text2--uowaitgumpentryanyanyanyany"></a>
#### `UO.WaitGumpEntry(index, text, index2, text2)` — `UO.WaitGumpEntry(Any,Any,Any,Any)`

**參數:** `index` (Any), `text` (Any), `index2` (Any), `text2` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-1#helper-13f003c9fc271734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](ZH-TW-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ZH-TW-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "waitgumpentry":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1));

                    break;
```

<a name="entry-api-uo-waitgumpentry-uowaitgumpentryindex-text-index2-text2-index3-text3--uowaitgumpentryanyanyanyanyanyany"></a>
#### `UO.WaitGumpEntry(index, text, index2, text2, index3, text3)` — `UO.WaitGumpEntry(Any,Any,Any,Any,Any,Any)`

**參數:** `index` (Any), `text` (Any), `index2` (Any), `text2` (Any), `index3` (Any), `text3` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-1#helper-13f003c9fc271734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](ZH-TW-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ZH-TW-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "waitgumpentry":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waitjournalline"></a>

[Українська](UO-Commands-31#entry-api-uo-waitjournalline) · [Русский](RU-UO-Commands-31#entry-api-uo-waitjournalline) · [English](EN-UO-Commands-24#entry-api-uo-waitjournalline) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitjournalline) · [Français](FR-UO-Commands-26#entry-api-uo-waitjournalline) · [Italiano](IT-UO-Commands-26#entry-api-uo-waitjournalline) · [Español](ES-UO-Commands-26#entry-api-uo-waitjournalline) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitjournalline) · [日本語](JA-UO-Commands-28#entry-api-uo-waitjournalline) · [한국어](KO-UO-Commands-27#entry-api-uo-waitjournalline)

<a name="entry-api-uo-waitjournalline-uowaitjournalline"></a>
## UO.WaitJournalLine

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-waitjournalline-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.WaitJournalLine(object? startTime, object? str, object? maxWaitTimeMS);
```

等待本地日誌中的合適訊息。

<a name="entry-api-uo-waitjournalline-參數"></a>
### 參數

- `startTime` - 所需的開始標籤：int Now()（以毫秒為單位），0 - 執行開始。也接受從 LineTime 開始的 double OLE 日期（現代日期 20000…100000 天）。整個20000…100000始終是毫秒，而不是日期。不要透露條目的年齡。
- `str` — 透過 | 搜尋到的子字串或多個替代項，例如 success|failed。每個替代項邊緣的空格將被刪除，空替代項將被跳過。這是純文本，而不是正規表示式。使用非空模板。不區分大小寫的搜尋。
- `maxWaitTimeMS` — 強制 int 超時（以毫秒為單位）；正值限制等待，0表示無限制等待。負值僅限於0。停止腳本會中斷等待。

<a name="entry-api-uo-waitjournalline-傳回值"></a>
### 傳回值

bool - true（如果找到文字），false（如果存在未匹配的正超時）。這不是指數或數量。布林值也可以在腳本中顯示為1/0。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="entry-api-uo-waitjournalline-行為"></a>
### 行為

- 搜尋並Journal/GetJournal/LastJournalMessage儲存目前腳本中單一條目的文字和欄位。新訊息不會取代這些欄位。如果一筆記錄被從有限日誌中逐出，則保留的欄位仍然存在，但LineIndex/GetFoundedTextIndex返回-1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。
- 在一般紀錄或系統紀錄中等待指定文字。`startTime` 設定搜尋起點。逾時依經過時間計算。紀錄變動會喚醒用戶端。備用輪詢最多等待 25 毫秒，且不超過剩餘時間。
- 若要僅過濾系統字串，請使用WaitJournalLineSystem。

<a name="entry-api-uo-waitjournalline-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-waitjournalline-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.WaitJournalLine(Now(), "success|failed", 3000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-waitjournalline-1儲存標籤後等待---直接腳本"></a>
#### 1。儲存標籤後等待 - 直接腳本

**參數與執行流程：**

- 開始 - 等待之前的限制。 3000 — 最长等待时间（以毫秒为单位）。此模式包含兩個結果。
- false — 在此期間找不到文字；伺服器可以使用不同的措詞。

```csharp
var started = Now();
var found = UO.WaitJournalLine(started, "success|failed", 3000);
if (Truth(found))
{
    UO.Print(UO.GetFoundedText());
}
else
{
    UO.Print("Timeout");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitjournalline-2從執行開始進行簡短檢查---腳本函數"></a>
#### 2。從執行開始進行簡短檢查 - 腳本函數

**參數與執行流程：**

- 0 - 運行時開始，不停用逾時。 100 - 超時。
- 找到的行可能在呼叫之前已經存在於日誌中。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitJournalLine(0, "notice", 100)))
    {
        var author = UO.LineName();
        UO.Print(author);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitjournalline-3選定行的日曆邊界---腳本類"></a>
#### 3。選定行的日曆邊界 - 腳本類

**參數與執行流程：**

- stamp 保存 double LineTime 而不使用 Convert.ToInt32/Convert.ToString：這是日曆日期，而不是 Now()。 1500 — 等待毫秒數。
- 邊框已開啟。如果所選字串包含回應，則它本身可能是合適的。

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
        var text = UO.Journal(0);
        if (Truth(UO.LineIndex() >= 0))
        {
            var stamp = UO.LineTime();
            var found = UO.WaitJournalLine(stamp, "response", 1500);
            UO.Print(Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-waitjournalline-uo-waitjournalline-execution"></a>
<a name="entry-api-uo-waitjournalline-引擎執行流程"></a>
### 引擎執行流程

- [`WaitJournalLine`](ZH-TW-Runtime-Helpers-A#helper-ac3cd057f080e6dd). 在一般紀錄或系統紀錄中等待指定文字。`startTime` 設定搜尋起點。逾時依經過時間計算。紀錄變動會喚醒用戶端。備用輪詢最多等待 25 毫秒，且不超過剩餘時間。

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitjournalline-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-waitjournalline-uowaitjournallinestarttime-str-maxwaittimems--uowaitjournallineanyanyany"></a>
#### `UO.WaitJournalLine(startTime, str, maxWaitTimeMS)` — `UO.WaitJournalLine(Any,Any,Any)`

**參數:** `startTime` (Any), `str` (Any), `maxWaitTimeMS` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-9#helper-911c15a87399e5ef).
- [`InjectionScript.Runtime.InjectionApiUO.WaitJournalLine`](ZH-TW-Runtime-Helpers-A#helper-ac3cd057f080e6dd): `WaitJournalLine(arguments, false)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "waitjournalline": return WaitJournalLine(arguments, false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waitjournallinesystem"></a>

[Українська](UO-Commands-31#entry-api-uo-waitjournallinesystem) · [Русский](RU-UO-Commands-31#entry-api-uo-waitjournallinesystem) · [English](EN-UO-Commands-24#entry-api-uo-waitjournallinesystem) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitjournallinesystem) · [Français](FR-UO-Commands-26#entry-api-uo-waitjournallinesystem) · [Italiano](IT-UO-Commands-26#entry-api-uo-waitjournallinesystem) · [Español](ES-UO-Commands-26#entry-api-uo-waitjournallinesystem) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitjournallinesystem) · [日本語](JA-UO-Commands-28#entry-api-uo-waitjournallinesystem) · [한국어](KO-UO-Commands-27#entry-api-uo-waitjournallinesystem)

<a name="entry-api-uo-waitjournallinesystem-uowaitjournallinesystem"></a>
## UO.WaitJournalLineSystem

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-waitjournallinesystem-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.WaitJournalLineSystem(object? startTime, object? str, object? maxWaitTimeMS);
```

等待帶有作者係統名稱的合適訊息。

<a name="entry-api-uo-waitjournallinesystem-參數"></a>
### 參數

- `startTime` - 所需的開始標籤：int Now()（以毫秒為單位），0 - 執行開始。也接受從 LineTime 開始的 double OLE 日期（現代日期 20000…100000 天）。整個20000…100000始終是毫秒，而不是日期。不要透露條目的年齡。
- `str` — 透過 | 搜尋到的子字串或多個替代項，例如 success|failed。每個替代項邊緣的空格將被刪除，空替代項將被跳過。這是純文本，而不是正規表示式。使用非空模板。不區分大小寫的搜尋。
- `maxWaitTimeMS` — 強制 int 超時（以毫秒為單位）；正值限制等待，0表示無限制等待。負值僅限於0。停止腳本會中斷等待。

<a name="entry-api-uo-waitjournallinesystem-傳回值"></a>
### 傳回值

bool - true（如果找到文字），false（如果存在未匹配的正超時）。這不是指數或數量。布林值也可以在腳本中顯示為1/0。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="entry-api-uo-waitjournallinesystem-行為"></a>
### 行為

- 搜尋並Journal/GetJournal/LastJournalMessage儲存目前腳本中單一條目的文字和欄位。新訊息不會取代這些欄位。如果一筆記錄被從有限日誌中逐出，則保留的欄位仍然存在，但LineIndex/GetFoundedTextIndex返回-1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。
- 在一般紀錄或系統紀錄中等待指定文字。`startTime` 設定搜尋起點。逾時依經過時間計算。紀錄變動會喚醒用戶端。備用輪詢最多等待 25 毫秒，且不超過剩餘時間。
- 在此改編中，系統由作者姓名標識，不區分大小寫；此指令適用於普通日誌ClassicUO。

<a name="entry-api-uo-waitjournallinesystem-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-waitjournallinesystem-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.WaitJournalLineSystem(Now(), "success|failed", 3000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-waitjournallinesystem-1儲存標籤後等待---直接腳本"></a>
#### 1。儲存標籤後等待 - 直接腳本

**參數與執行流程：**

- 開始 - 等待之前的限制。 3000 — 最长等待时间（以毫秒为单位）。此模式包含兩個結果。
- false — 在此期間找不到文字；伺服器可以使用不同的措詞。

```csharp
var started = Now();
var found = UO.WaitJournalLineSystem(started, "success|failed", 3000);
if (Truth(found))
{
    UO.Print(UO.GetFoundedText());
}
else
{
    UO.Print("Timeout");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitjournallinesystem-2從執行開始進行簡短檢查---腳本函數"></a>
#### 2。從執行開始進行簡短檢查 - 腳本函數

**參數與執行流程：**

- 0 - 運行時開始，不停用逾時。 100 - 超時。
- 找到的行可能在呼叫之前已經存在於日誌中。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitJournalLineSystem(0, "notice", 100)))
    {
        var author = UO.LineName();
        UO.Print(author);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitjournallinesystem-3選定行的日曆邊界---腳本類"></a>
#### 3。選定行的日曆邊界 - 腳本類

**參數與執行流程：**

- stamp 保存 double LineTime 而不使用 Convert.ToInt32/Convert.ToString：這是日曆日期，而不是 Now()。 1500 — 等待毫秒數。
- 邊框已開啟。如果所選字串包含回應，則它本身可能是合適的。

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
        var text = UO.Journal(0);
        if (Truth(UO.LineIndex() >= 0))
        {
            var stamp = UO.LineTime();
            var found = UO.WaitJournalLineSystem(stamp, "response", 1500);
            UO.Print(Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-waitjournallinesystem-uo-waitjournallinesystem-execution"></a>
<a name="entry-api-uo-waitjournallinesystem-引擎執行流程"></a>
### 引擎執行流程

- [`WaitJournalLine`](ZH-TW-Runtime-Helpers-A#helper-ac3cd057f080e6dd). 在一般紀錄或系統紀錄中等待指定文字。`startTime` 設定搜尋起點。逾時依經過時間計算。紀錄變動會喚醒用戶端。備用輪詢最多等待 25 毫秒，且不超過剩餘時間。

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitjournallinesystem-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-waitjournallinesystem-uowaitjournallinesystemstarttime-str-maxwaittimems--uowaitjournallinesystemanyanyany"></a>
#### `UO.WaitJournalLineSystem(startTime, str, maxWaitTimeMS)` — `UO.WaitJournalLineSystem(Any,Any,Any)`

**參數:** `startTime` (Any), `str` (Any), `maxWaitTimeMS` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-E#helper-e4dd831d14b438d2).
- [`InjectionScript.Runtime.InjectionApiUO.WaitJournalLine`](ZH-TW-Runtime-Helpers-A#helper-ac3cd057f080e6dd): `WaitJournalLine(arguments, true)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "waitjournallinesystem": return WaitJournalLine(arguments, true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waitmenu"></a>

[Українська](UO-Commands-31#entry-api-uo-waitmenu) · [Русский](RU-UO-Commands-32#entry-api-uo-waitmenu) · [English](EN-UO-Commands-24#entry-api-uo-waitmenu) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitmenu) · [Français](FR-UO-Commands-27#entry-api-uo-waitmenu) · [Italiano](IT-UO-Commands-26#entry-api-uo-waitmenu) · [Español](ES-UO-Commands-26#entry-api-uo-waitmenu) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitmenu) · [日本語](JA-UO-Commands-28#entry-api-uo-waitmenu) · [한국어](KO-UO-Commands-27#entry-api-uo-waitmenu)

<a name="entry-api-uo-waitmenu-uowaitmenu"></a>
## UO.WaitMenu

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-waitmenu-c-簽章"></a>
### C# 簽章

```csharp
void UO.WaitMenu(object? menuCaption, object? elementCaption);
void UO.WaitMenu(object? prompt1, object? choice1, object? prompt2, object? choice2);
void UO.WaitMenu(object? prompt1, object? choice1, object? prompt2, object? choice2, object? prompt3, object? choice3);
```

每組標題／項目新增一條單次規則；2／4／6 個參數分別建立 1／2／3 條規則。

<a name="entry-api-uo-waitmenu-參數"></a>
### 參數

- `menuCaption / prompt1 / prompt2 / prompt3` — 伺服器選單標題範本字串。對在訂單頭、元素中傳遞。
- `menuCaption` — 伺服器選單標題範本字串。對在訂單頭、元素中傳遞。
- `prompt1` — 伺服器選單標題範本字串。對在訂單頭、元素中傳遞。
- `prompt2` — 伺服器選單標題範本字串。對在訂單頭、元素中傳遞。
- `prompt3` — 伺服器選單標題範本字串。對在訂單頭、元素中傳遞。
- `elementCaption / choice1 / choice2 / choice3` — 用於為對應標題選擇元素的行。不是 ID 常規阿甘按鈕。
- `elementCaption` — 用於為對應標題選擇元素的行。不是 ID 常規阿甘按鈕。
- `choice1` — 用於為對應標題選擇元素的行。不是 ID 常規阿甘按鈕。
- `choice2` — 用於為對應標題選擇元素的行。不是 ID 常規阿甘按鈕。
- `choice3` — 用於為對應標題選擇元素的行。不是 ID 常規阿甘按鈕。

<a name="entry-api-uo-waitmenu-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-waitmenu-行為"></a>
### 行為

- 每對都傳遞給 _manager.AddMenuHook（提示，選擇，false）。註冊形式為2/4/6參數。 false表示一次性掛鉤；AutoMenu/雙參數VendorMenu 使用常數鉤子。
- 在選單出現之前不會阻止腳本。當選單合適時，Hook被管理者消費；伺服器執行的結果不回傳。對於選單使用 WaitingMenu，對於掛鉤 - MenuHookPresent。
- 以不區分大小寫的子字串比對，選取第一個符合的已開啟選單與第一個符合的項目。空字串符合任何文字；文字形式的數字仍是子字串，而非索引。成功選取會傳送回應並關閉選單。單次規則會消耗，重複規則可再次回應；兩者都會在擁有者結束或明確取消時失效。


<!-- MENU-HOOK-OWNER-LIFETIME -->
<a name="entry-api-uo-waitmenu-自動選單回應的有效期間"></a>
### 自動選單回應的有效期間

腳本建立的規則屬於該次執行及目前具名背景程序的呼叫。擁有者停止、正常結束或發生未處理例外時，其規則會自動失效。

`UO.WaitMenu` 的每條規則在成功選取後消耗。`UO.AutoMenu` 與雙參數 `UO.VendorMenu` 只有在擁有者仍有效時才能重複回應。「持久」表示在此生命週期內可重複使用。

停止背景程序會保留主程序、其他腳本及手動主控台設定的規則。`UO.CancelMenu()` 仍會明確清除本用戶端的所有自動回應；請勿將它加入 `finally` 作為擁有者清理方式。

`UO.MenuHookPresent()` 會移除已失效的註冊；本用戶端只要仍有任何擁有者的有效規則就回傳 `1`，否則回傳 `0`。

註冊規則的範例使用 `UO.Wait(10000)`，讓擁有者在等待 10 秒期間維持有效。這不會開啟選單；請在此期間開啟適當的遊戲物件。擁有者結束時，尚未使用的規則也會失效。

<!-- END-MENU-HOOK-OWNER-LIFETIME -->

<a name="entry-api-uo-waitmenu-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-waitmenu-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.WaitMenu");
UO.WaitMenu("Craft", "Tools");
// 等待選單期間維持擁有者有效。
UO.Wait(10000);
```

<a name="entry-api-uo-waitmenu-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 每組標題／項目新增一條單次規則；2／4／6 個參數分別建立 1／2／3 條規則。

```csharp
UO.WaitMenu("Craft", "Tools");
// 等待選單期間維持擁有者有效。
UO.Wait(10000);
```

<a name="entry-api-uo-waitmenu-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 每對都傳遞給 _manager.AddMenuHook（提示，選擇，false）。註冊形式為2/4/6參數。 false表示一次性掛鉤；AutoMenu/雙參數VendorMenu 使用常數鉤子。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel");
    // 等待選單期間維持擁有者有效。
    UO.Wait(10000);
    return null;
}
```

<a name="entry-api-uo-waitmenu-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 在選單出現之前不會阻止腳本。當選單合適時，Hook被管理者消費；伺服器執行的結果不回傳。對於選單使用 WaitingMenu，對於掛鉤 - MenuHookPresent。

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
        UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One");
        UO.Print(UO.MenuHookPresent());
        // 等待選單期間維持擁有者有效。
        UO.Wait(10000);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitmenu-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-waitmenu-uowaitmenumenucaption-elementcaption--uowaitmenuanyany"></a>
#### `UO.WaitMenu(menuCaption, elementCaption)` — `UO.WaitMenu(Any,Any)`

**參數:** `menuCaption` (Any/String), `elementCaption` (Any/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-C#helper-ca2bf5c629352996).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitMenu`](ZH-TW-Runtime-Helpers-4#helper-4f492f6405e8fa07): `bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "waitmenu": bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray()); return InjectionValue.Unit;
```

<a name="entry-api-uo-waitmenu-uowaitmenumenucaption-elementcaption--uowaitmenustringstring"></a>
#### `UO.WaitMenu(menuCaption, elementCaption)` — `UO.WaitMenu(String,String)`

**參數:** `menuCaption` (Any/String), `elementCaption` (Any/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](ZH-TW-Runtime-Helpers-1#helper-1dd638591e5553ef).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt, string choice)

            => bridge.WaitMenu(prompt, choice);
```

<a name="entry-api-uo-waitmenu-uowaitmenuprompt1-choice1-prompt2-choice2--uowaitmenustringstringstringstring"></a>
#### `UO.WaitMenu(prompt1, choice1, prompt2, choice2)` — `UO.WaitMenu(String,String,String,String)`

**參數:** `prompt1` (String), `choice1` (String), `prompt2` (String), `choice2` (String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](ZH-TW-Runtime-Helpers-2#helper-20cd9b71fe8a3996).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2);
```

<a name="entry-api-uo-waitmenu-uowaitmenuprompt1-choice1-prompt2-choice2-prompt3-choice3--uowaitmenustringstringstringstringstringstring"></a>
#### `UO.WaitMenu(prompt1, choice1, prompt2, choice2, prompt3, choice3)` — `UO.WaitMenu(String,String,String,String,String,String)`

**參數:** `prompt1` (String), `choice1` (String), `prompt2` (String), `choice2` (String), `prompt3` (String), `choice3` (String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](ZH-TW-Runtime-Helpers-5#helper-54212fbd911f8ed9).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2, string prompt3, string choice3)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2, prompt3, choice3);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittarget"></a>

[Українська](UO-Commands-31#entry-api-uo-waittarget) · [Русский](RU-UO-Commands-32#entry-api-uo-waittarget) · [English](EN-UO-Commands-24#entry-api-uo-waittarget) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittarget) · [Français](FR-UO-Commands-27#entry-api-uo-waittarget) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittarget) · [Español](ES-UO-Commands-26#entry-api-uo-waittarget) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waittarget) · [日本語](JA-UO-Commands-29#entry-api-uo-waittarget) · [한국어](KO-UO-Commands-27#entry-api-uo-waittarget)

<a name="entry-api-uo-waittarget-uowaittarget"></a>
## UO.WaitTarget

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-waittarget-c-簽章"></a>
### C# 簽章

```csharp
void UO.WaitTarget(object? target);
void UO.WaitTarget(object? target, object? @type);
void UO.WaitTarget(object? target, object? @type, object? color);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety, object? nearest);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety, object? nearest, object? maxZ);
```

將serial放入下一個目標請求的佇列中，或使用過濾器選擇目標。

<a name="entry-api-uo-waittarget-參數"></a>
### 參數

- `target` — 允許正數 serial/alias 直接設置，其他參數被忽略。 0或-1啟用搜尋；另一個數位哨兵取消下一個目標。
- `type` - 可選graphic/type或型別遮罩； -1無限制。命名型別由ResolveType/ParseTypeMask解析。
- `color` - 可選 hue：-1 或 0xFFFF，無限制。
- `distance` — 可選的單元格內最大距離；預設為GetFindDistance。解析ResolveCompactDistance允許根據搜尋設定使用特殊值。
- `notoriety` - 可選號碼/遮罩惡名。非空遮罩限制移動候選人；如果沒有它，手機和world物品都會被考慮。
- `nearest` - 可選bool，預設true：依距離排序，然後是serial。
- `maxZ` — 可選最大絕對值(Z-selfZ)，預設GetFindVertical。

<a name="entry-api-uo-waittarget-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-waittarget-行為"></a>
### 行為

- 搜尋時，排除self、serial=0、常規忽略清單和選定的命名type過濾器；重複項被刪除。直接正值serial不會通過這些過濾器。
- 搜尋僅讀取載入的物件。沒有匹配/無效哨兵 - 訊息和 CancelNextTarget。成功的選擇呼叫WaitTargetObject並更新TicksTarget。 WaitTarget本身不使用該物品，不打開目標，也不等待伺服器處理它。

<a name="entry-api-uo-waittarget-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-waittarget-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.WaitTarget");
UO.WaitTarget("self");
```

<a name="entry-api-uo-waittarget-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 將serial放入下一個目標請求的佇列中，或使用過濾器選擇目標。

```csharp
UO.WaitTarget("self");
```

<a name="entry-api-uo-waittarget-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 搜尋時，排除self、serial=0、常規忽略清單和選定的命名type過濾器；重複項被刪除。直接正值serial不會通過這些過濾器。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTarget(0, -1, -1, 10, 3, true, 20);
    return null;
}
```

<a name="entry-api-uo-waittarget-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 搜尋僅讀取載入的物件。沒有匹配/無效哨兵 - 訊息和 CancelNextTarget。成功的選擇呼叫WaitTargetObject並更新TicksTarget。 WaitTarget本身不使用該物品，不打開目標，也不等待伺服器處理它。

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
        UO.WaitTarget("lasttarget");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittarget-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-waittarget-uowaittargettarget--uowaittargetany"></a>
#### `UO.WaitTarget(target)` — `UO.WaitTarget(Any)`

**參數:** `target` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](ZH-TW-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](ZH-TW-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type--uowaittargetanyany"></a>
#### `UO.WaitTarget(target, type)` — `UO.WaitTarget(Any,Any)`

**參數:** `target` (Any), `type` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](ZH-TW-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](ZH-TW-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color--uowaittargetanyanyany"></a>
#### `UO.WaitTarget(target, type, color)` — `UO.WaitTarget(Any,Any,Any)`

**參數:** `target` (Any), `type` (Any), `color` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](ZH-TW-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](ZH-TW-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color-distance--uowaittargetanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance)` — `UO.WaitTarget(Any,Any,Any,Any)`

**參數:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](ZH-TW-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](ZH-TW-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color-distance-notoriety--uowaittargetanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety)` — `UO.WaitTarget(Any,Any,Any,Any,Any)`

**參數:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](ZH-TW-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](ZH-TW-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color-distance-notoriety-nearest--uowaittargetanyanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety, nearest)` — `UO.WaitTarget(Any,Any,Any,Any,Any,Any)`

**參數:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](ZH-TW-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](ZH-TW-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color-distance-notoriety-nearest-maxz--uowaittargetanyanyanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety, nearest, maxZ)` — `UO.WaitTarget(Any,Any,Any,Any,Any,Any,Any)`

**參數:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](ZH-TW-Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](ZH-TW-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargetground"></a>

[Українська](UO-Commands-31#entry-api-uo-waittargetground) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargetground) · [English](EN-UO-Commands-24#entry-api-uo-waittargetground) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargetground) · [Français](FR-UO-Commands-27#entry-api-uo-waittargetground) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargetground) · [Español](ES-UO-Commands-26#entry-api-uo-waittargetground) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waittargetground) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargetground) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargetground)

<a name="entry-api-uo-waittargetground-uowaittargetground"></a>
## UO.WaitTargetGround

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-waittargetground-c-簽章"></a>
### C# 簽章

```csharp
void UO.WaitTargetGround(object? @type);
void UO.WaitTargetGround(object? @type, object? color);
```

在 graphic/hue 搜尋項目並將其放入下一個目標的隊列中。

<a name="entry-api-uo-waittargetground-參數"></a>
### 參數

- `type` - 圖形/type int，十六進位字串或名為type 的集合。這不是 serial 商品。
- `color` - 可選int hue；預設 -1 - 任何顏色。

<a name="entry-api-uo-waittargetground-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-waittargetground-行為"></a>
### 行為

- 範圍：ground/容器選擇器1，無遞歸搜尋。 Bridge.FindType回傳找到的serial；當serial>0bridge.WaitTargetObject被呼叫時。這些方法不會直接更新運行時TicksTarget。
- 沒有項目 - 訊息和 CancelNextTarget。搜尋可能會改變一般FindItem/FoundItems；該指令不使用找到的項目，也不等待遊標。

<a name="entry-api-uo-waittargetground-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-waittargetground-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.WaitTargetGround");
UO.WaitTargetGround("0x0E21");
```

<a name="entry-api-uo-waittargetground-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 在 graphic/hue 搜尋項目並將其放入下一個目標的隊列中。

```csharp
UO.WaitTargetGround("0x0E21");
```

<a name="entry-api-uo-waittargetground-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 範圍：ground/容器選擇器1，無遞歸搜尋。 Bridge.FindType回傳找到的serial；當serial>0bridge.WaitTargetObject被呼叫時。這些方法不會直接更新運行時TicksTarget。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTargetGround("0x0E21", -1);
    return null;
}
```

<a name="entry-api-uo-waittargetground-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 沒有項目 - 訊息和 CancelNextTarget。搜尋可能會改變一般FindItem/FoundItems；該指令不使用找到的項目，也不等待遊標。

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
        UO.WaitTargetGround("0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargetground-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-waittargetground-uowaittargetgroundtype--uowaittargetgroundany"></a>
#### `UO.WaitTargetGround(type)` — `UO.WaitTargetGround(Any)`

**參數:** `type` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](ZH-TW-Runtime-Helpers-2#helper-2b069287c7aaf367).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](ZH-TW-Runtime-Helpers-C#helper-c58b187a00fd3fc5): `WaitTargetGround(type, new InjectionValue(-1))`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void WaitTargetGround(InjectionValue type) => WaitTargetGround(type, new InjectionValue(-1));
```

<a name="entry-api-uo-waittargetground-uowaittargetgroundtype-color--uowaittargetgroundanyany"></a>
#### `UO.WaitTargetGround(type, color)` — `UO.WaitTargetGround(Any,Any)`

**參數:** `type` (Any), `color` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](ZH-TW-Runtime-Helpers-C#helper-c58b187a00fd3fc5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](ZH-TW-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ZH-TW-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No ground item found. Next target request will be canceled")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](ZH-TW-Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](ZH-TW-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(item)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void WaitTargetGround(InjectionValue type, InjectionValue color)

        {

            int item = bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false);

            if (item <= 0)

            {

                SystemMessage("No ground item found. Next target request will be canceled");

                bridge.CancelNextTarget();

            }

            else

                bridge.WaitTargetObject(item);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargetlast"></a>

[Українська](UO-Commands-31#entry-api-uo-waittargetlast) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargetlast) · [English](EN-UO-Commands-24#entry-api-uo-waittargetlast) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargetlast) · [Français](FR-UO-Commands-27#entry-api-uo-waittargetlast) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargetlast) · [Español](ES-UO-Commands-26#entry-api-uo-waittargetlast) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waittargetlast) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargetlast) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargetlast)

<a name="entry-api-uo-waittargetlast-uowaittargetlast"></a>
## UO.WaitTargetLast

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-waittargetlast-c-簽章"></a>
### C# 簽章

```csharp
void UO.WaitTargetLast();
```

透過別名 lasttarget 準備對下一個伺服器目標的回應。

<a name="entry-api-uo-waittargetlast-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-waittargetlast-傳回值"></a>
### 傳回值

void - 無回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。元資料object？對於相容的形式不會改變實際結果void。

<a name="entry-api-uo-waittargetlast-行為"></a>
### 行為

- 團隊只準備回應：它本身不使用物品、技能或咒語。下一個伺服器目標在處理客戶端訊框時接收準備好的目標。
- 連續的呼叫形成一個公共的客戶端隊列。物件和座標目標一次處理一個；本地選擇視窗ClientRequest*/Info/container不消耗它。
- CancelWaitTarget 清除佇列。 TerminateAll 徹底清潔；停止仍在運作的過程也會使其自身的待處理回應無效。完成一個簡短的程序通常不會取消準備好的目標。
- 發送回應並不保證伺服器上的操作：它會檢查物件的範圍、可存取性、可見性和操作規則。要進行控制，請使用遊戲結果和日誌。

<a name="entry-api-uo-waittargetlast-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-waittargetlast-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.WaitTargetLast");
UO.WaitTargetLast();
```

<a name="entry-api-uo-waittargetlast-1準備目標---直接腳本"></a>
#### 1。準備目標 - 直接腳本

**參數與執行流程：**

- 沒有爭論；使用lasttarget。
- 該命令本身不會打開瞄準器並執行動作。

```csharp
UO.WaitTargetLast();
```

<a name="entry-api-uo-waittargetlast-2檢查所選物件是否存在---腳本函數"></a>
#### 2。檢查所選物件是否存在 - 腳本函數

**參數與執行流程：**

- 對於該技能，lasttarget 必須解析為已載入的角色。
- Exists檢查消除未知物體；物件類型和技能有效性的選擇仍然是腳本條件。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.CancelWaitTarget();
        UO.WaitTargetLast();
        UO.UseSkill("Anatomy");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waittargetlast-3取消準備的目標---腳本類"></a>
#### 3。取消準備的目標 - 腳本類

**參數與執行流程：**

- IsWaitTargetActive 檢查響應隊列。
- CancelWaitTarget 取消準備而不關閉已開啟的自訂十字準線。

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
        UO.WaitTargetLast();
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargetlast-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-waittargetlast-uowaittargetlast--uowaittargetlast"></a>
#### `UO.WaitTargetLast()` — `UO.WaitTargetLast()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetLast`](ZH-TW-Runtime-Helpers-9#helper-9343a34c9dfd2c69).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ZH-TW-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject("lasttarget")`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void WaitTargetLast() => WaitTargetObject("lasttarget");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargetobject"></a>

[Українська](UO-Commands-32#entry-api-uo-waittargetobject) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargetobject) · [English](EN-UO-Commands-24#entry-api-uo-waittargetobject) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargetobject) · [Français](FR-UO-Commands-27#entry-api-uo-waittargetobject) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargetobject) · [Español](ES-UO-Commands-26#entry-api-uo-waittargetobject) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waittargetobject) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargetobject) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargetobject)

<a name="entry-api-uo-waittargetobject-uowaittargetobject"></a>
## UO.WaitTargetObject

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-waittargetobject-c-簽章"></a>
### C# 簽章

```csharp
void UO.WaitTargetObject(object? objID);
void UO.WaitTargetObject(object? id1, object? id2);
```

準備一個或兩個連續的 serial 對伺服器目標的回應。

<a name="entry-api-uo-waittargetobject-參數"></a>
### 參數

- `objID / id1 / id2` — 項目或字元、數字或十六進位/十進位字串的序號/ID、self/backpack/lasttarget/lastobject 或儲存的名稱AddObject。這不是type。在對命名物件進行操作之前，請檢查Exists；未解析的別名給出 serial 0。單一參數指定一個目標。數字和字串形式以相同的方式更新TicksTarget。
- `objID` — 項目或字元、數字或十六進位/十進位字串的序號/ID、self/backpack/lasttarget/lastobject 或儲存的名稱AddObject。這不是type。在對命名物件進行操作之前，請檢查Exists；未解析的別名給出 serial 0。單一參數指定一個目標。數字和字串形式以相同的方式更新TicksTarget。
- `id1` — Serial/ID 項目或字元、數字或十六進位/十進位字串， self/backpack/lasttarget/lastobject 或已儲存的名稱 AddObject。這不是 type。在對命名物件進行操作之前，請檢查 Exists;未解析的別名給出 serial 0。形式的第一個目標是兩條線。
- `id2` — Serial/ID 項目或字元、數字或十六進位/十進位字串， self/backpack/lasttarget/lastobject 或已儲存的名稱 AddObject。這不是 type。在對命名物件進行操作之前，請檢查 Exists;未解析的別名給出 serial 0。表格的第二個目的是使用兩條線；適用於下一個單獨的範圍。

<a name="entry-api-uo-waittargetobject-傳回值"></a>
### 傳回值

void - 無回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。元資料object？對於相容的形式不會改變實際結果void。

<a name="entry-api-uo-waittargetobject-行為"></a>
### 行為

- 團隊只準備回應：它本身不使用物品、技能或咒語。下一個伺服器目標在處理客戶端訊框時接收準備好的目標。
- 連續的呼叫形成一個公共的客戶端隊列。物件和座標目標一次處理一個；本地選擇視窗ClientRequest*/Info/container不消耗它。
- CancelWaitTarget 清除佇列。 TerminateAll 徹底清潔；停止仍在運作的過程也會使其自身的待處理回應無效。完成一個簡短的程序通常不會取消準備好的目標。
- 發送回應並不保證伺服器上的操作：它會檢查物件的範圍、可存取性、可見性和操作規則。要進行控制，請使用遊戲結果和日誌。

<a name="entry-api-uo-waittargetobject-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-waittargetobject-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.WaitTargetObject");
UO.WaitTargetObject("self");
```

<a name="entry-api-uo-waittargetobject-1預先選擇自己的技能---直接腳本"></a>
#### 1。預先選擇自己的技能 - 直接腳本

**參數與執行流程：**

- id="self" - 你的角色的serial。 CancelWaitTarget 刪除之前準備的答案。
- UseSkill 請求技能；他的伺服器瞄準器接收到一個準備好的目標。

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

<a name="entry-api-uo-waittargetobject-2透過數字serial選擇已知物件---腳本函數"></a>
#### 2。透過數字serial選擇已知物件 - 腳本函數

**參數與執行流程：**

- objectId - 範例serial：替換為您的。這不是graphic/type。
- 這裡目標剛剛準備好。腳本的下一步應該調用實際期望目標的操作。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var objectId = 0x40001234;
    if (Truth(UO.Exists(objectId)))
    {
        UO.WaitTargetObject(objectId);
        UO.Print("Object target prepared");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waittargetobject-3兩個景點第一個物件和第二個物件腳本類"></a>
#### 3。兩個景點：第一個物件和第二個物件－腳本類

**參數與執行流程：**

- 源和目標是預先定義的名稱AddObject。 GetSerial 傳回與 id1/id2 形式相符的行。
- 第一個伺服器瞄準器使用第一，第二個瞄準器使用第二。僅適用於具有兩個連續瞄準鏡的動作；在採取另一個行動之前清除不必要的第二個目標。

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
        var first = UO.GetSerial("source");
        var second = UO.GetSerial("destination");
        if (Truth(UO.Exists(first)) && Truth(UO.Exists(second)))
        {
            UO.CancelWaitTarget();
            UO.WaitTargetObject(first, second);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargetobject-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-waittargetobject-uowaittargetobjectobjid--uowaittargetobjectany"></a>
#### `UO.WaitTargetObject(objID)` — `UO.WaitTargetObject(Any)`

**參數:** `objID` (Any/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-8#helper-87940edd095a8ce0).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ZH-TW-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "waittargetobject": WaitTargetObject(Arg(0)); return InjectionValue.Unit;
```

<a name="entry-api-uo-waittargetobject-uowaittargetobjectobjid--uowaittargetobjectstring"></a>
#### `UO.WaitTargetObject(objID)` — `UO.WaitTargetObject(String)`

**參數:** `objID` (Any/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ZH-TW-Runtime-Helpers-2#helper-2ffb92e92dd69aeb).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ZH-TW-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

<a name="entry-api-uo-waittargetobject-uowaittargetobjectid1-id2--uowaittargetobjectstringstring"></a>
#### `UO.WaitTargetObject(id1, id2)` — `UO.WaitTargetObject(String,String)`

**參數:** `id1` (String), `id2` (String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ZH-TW-Runtime-Helpers-B#helper-bc82b8d5576134d1).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ZH-TW-Runtime-Helpers-7#helper-781ec0078ea6e9dd): `WaitTargetObject(GetObject(id1), GetObject(id2))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id1)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


