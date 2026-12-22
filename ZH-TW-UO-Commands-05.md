# UO 指令 5

<a name="entry-api-uo-drag"></a>

[Українська](UO-Commands-06#entry-api-uo-drag) · [Русский](RU-UO-Commands-06#entry-api-uo-drag) · [English](EN-UO-Commands-05#entry-api-uo-drag) · [Deutsch](DE-UO-Commands-05#entry-api-uo-drag) · [Français](FR-UO-Commands-05#entry-api-uo-drag) · [Italiano](IT-UO-Commands-05#entry-api-uo-drag) · [Español](ES-UO-Commands-05#entry-api-uo-drag) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-drag) · [日本語](JA-UO-Commands-05#entry-api-uo-drag) · [한국어](KO-UO-Commands-05#entry-api-uo-drag)

<a name="entry-api-uo-drag-uodrag"></a>
## UO.Drag

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-drag-c-簽章"></a>
### C# 簽章

```csharp
int UO.Drag(object? id);
int UO.Drag(object? id, object? amount);
int UO.Drag(object? id, object? amount, object? timeout);
void UO.Drag(object? fromX, object? fromY, object? toX, object? toY);
```

將特定項目提升到遊標處；一個單獨的四參數形式在 Windows 視窗中拖曳滑鼠。

<a name="entry-api-uo-drag-參數"></a>
### 參數

- `id` — 特定項目/字元的序列：數字、十六進位/十進位字串、 self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 或已儲存的名稱 AddObject。這不是 type。該物件必須已載入；行動前檢查 Exists.
- `amount` — 一堆內的單元數。 0或負值表示整個堆疊；積極的一面受到可用數量的限制。限制MassMove的不是堆疊的數量。如果不存在，則等於0。
- `timeout` - 可选的第三个参数：等待观察到的 Picking 直到指定的毫秒数；默认为0。負值相當於0。
- `fromX` — 僅 4 個 int 形式：客戶端視窗像素中滑鼠的初始 X。
- `fromY` — 客戶端視窗像素中的初始滑鼠 Y。
- `toX` — 滑鼠的結束 X（以像素為單位）。
- `toY` — 滑鼠的結束 Y（以像素為單位）。

<a name="entry-api-uo-drag-傳回值"></a>
### 傳回值

使用 1..3 int 參數： 1 — 提升請求已被客戶端接受（超時>0 也觀察到繁忙的遊標）； 0 — 電梯被拒絕或超時已過。如果四個參數為 null：則沒有傳回值。這不是 ID 物品。

<a name="entry-api-uo-drag-行為"></a>
### 行為

- 對於遊戲傳輸，首選形式是 id[,amount[,timeout]] 後面跟著 DropItem 或單一 MoveItem。
- fromX/fromY/toX/toY表單使用Windows滑鼠事件：移動、按下、移動、釋放。它沒有伺服器確認，取決於視窗的實際內容/焦點。
- 繁忙的遊標並不等於成功傳輸到目的地。捕獲和釋放是單獨的操作。

<a name="entry-api-uo-drag-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-drag-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Drag("lasttarget");
UO.Print("Drag: " + Convert.ToString(result));
```

<a name="entry-api-uo-drag-1拿起整个堆栈并将其放入背包中---直接脚本"></a>
#### 1。拿起整个堆栈并将其放入背包中 - 直接脚本

**參數與執行流程：**

- 戰利品 - serial 到 AddObject。 amount=0表示整個堆疊; -1/-1 設定甘蔗中的自動位置。
- DropItem 完成捕獲相同的運行時間。一種表示請求已發送，而不是伺服器的確認。

```csharp
if (Truth(UO.Drag("loot", 0)))
{
    var dropped = UO.DropItem("backpack", -1, -1, 0);
    UO.Print("Drop request: " + Convert.ToString(dropped));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-drag-2取得具有有限等待的堆疊的一部分---腳本函數"></a>
#### 2。取得具有有限等待的堆疊的一部分 - 腳本函數

**參數與執行流程：**

- amount=10 — 一堆最多十個單位；超時=500毫秒。
- 44/55 - 背包內的座標，而非地圖。如果無法取得該物品，則不會呼叫DropItem。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Drag("loot", 10, 500)))
    {
        var dropped = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-drag-3抓握前檢查忙碌的雙手---腳本課"></a>
#### 3。抓握前檢查忙碌的雙手 - 腳本課

**參數與執行流程：**

- 一個 Drag 參數意味著整個堆疊，超時=0。
- Picking 檢查客戶端的共用遊標。不要同時運行兩個獨立的遷移。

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
        if (Truth(UO.Picking() == 0))
        {
            if (Truth(UO.Drag("loot")))
            {
                var dropped = UO.DropItem("backpack", -1, -1, 0);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-drag-4四個滑鼠座標-直接腳本"></a>
#### 4。四個滑鼠座標-直接腳本

**參數與執行流程：**

- 這些是視窗像素：開始 (100,120)、結束 (260,180)。沒有serial、金額或超時。
- 僅當所需元素位於這些位置時才使用；對於物件來說，透過serial尋址更可靠。

```csharp
UO.Drag(100, 120, 260, 180);
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-drag-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-drag-uodragid--uodragany"></a>
#### `UO.Drag(id)` — `UO.Drag(Any)`

**參數:** `id` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](ZH-TW-Runtime-Helpers-0#helper-0022a330bcac4c5c).
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](ZH-TW-Runtime-Helpers-F#helper-f319dd5066d7e4f9): `Drag(id, InjectionValue.Zero, InjectionValue.Zero)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id) => Drag(id, InjectionValue.Zero, InjectionValue.Zero);
```

<a name="entry-api-uo-drag-uodragid-amount--uodraganyany"></a>
#### `UO.Drag(id, amount)` — `UO.Drag(Any,Any)`

**參數:** `id` (Any), `amount` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](ZH-TW-Runtime-Helpers-5#helper-550a8aec63d29d04).
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](ZH-TW-Runtime-Helpers-F#helper-f319dd5066d7e4f9): `Drag(id, amount, InjectionValue.Zero)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id, InjectionValue amount) => Drag(id, amount, InjectionValue.Zero);
```

<a name="entry-api-uo-drag-uodragid-amount-timeout--uodraganyanyany"></a>
#### `UO.Drag(id, amount, timeout)` — `UO.Drag(Any,Any,Any)`

**參數:** `id` (Any), `amount` (Any), `timeout` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](ZH-TW-Runtime-Helpers-F#helper-f319dd5066d7e4f9).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(amount)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`](ZH-TW-Runtime-Helpers-A#helper-a70cca2f6104a730): `bridge.DragItem(serial, requestedAmount)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Picking`](ZH-TW-Runtime-Helpers-A#helper-a3ba5525b22895dd): `bridge.Picking()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](ZH-TW-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(10)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.")`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id, InjectionValue amount, InjectionValue timeout)

        {

            int serial = GetObject(id);

            if (serial == 0)

                return 0;

            int requestedAmount = NumberConversions.ToInt(amount);

            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));

            int result = bridge.DragItem(serial, requestedAmount);

            if (result == 0 || timeoutMs <= 0)

                return result;



            DateTime deadline = DateTime.UtcNow.AddMilliseconds(timeoutMs);

            do

            {

                if (bridge.Picking() != 0)

                    return 1;

                if (DateTime.UtcNow >= deadline)

                    break;

                bridge.Wait(10);

            }

            while (true);



            SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.");

            return 0;

        }
```

<a name="entry-api-uo-drag-uodragfromx-fromy-tox-toy--uodragintegerintegerintegerinteger"></a>
#### `UO.Drag(fromX, fromY, toX, toY)` — `UO.Drag(Integer,Integer,Integer,Integer)`

**參數:** `fromX` (Integer), `fromY` (Integer), `toX` (Integer), `toY` (Integer)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](ZH-TW-Runtime-Helpers-1#helper-17fa6cdb215a19e2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Drag`](ZH-TW-Runtime-Helpers-A#helper-ae6f7f3f0ae62883): `bridge.Drag(fromX, fromY, toX, toY)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Drag(int fromX, int fromY, int toX, int toY) => bridge.Drag(fromX, fromY, toX, toY);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dragitem"></a>

[Українська](UO-Commands-06#entry-api-uo-dragitem) · [Русский](RU-UO-Commands-06#entry-api-uo-dragitem) · [English](EN-UO-Commands-05#entry-api-uo-dragitem) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dragitem) · [Français](FR-UO-Commands-05#entry-api-uo-dragitem) · [Italiano](IT-UO-Commands-05#entry-api-uo-dragitem) · [Español](ES-UO-Commands-05#entry-api-uo-dragitem) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dragitem) · [日本語](JA-UO-Commands-05#entry-api-uo-dragitem) · [한국어](KO-UO-Commands-05#entry-api-uo-dragitem)

<a name="entry-api-uo-dragitem-uodragitem"></a>
## UO.DragItem

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-dragitem-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.DragItem(object? objID, object? count);
```

拾取特定項目並在運行時記住 DropItem。

<a name="entry-api-uo-dragitem-參數"></a>
### 參數

- `objID` — 特定項目/字元的序列：數字、十六進位/十進位字串、 self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 或已儲存的名稱 AddObject。這不是 type。該物件必須已載入；行動前檢查 Exists.
- `count` — 一堆內的單元數。 0或負值表示整個堆疊；積極的一面受到可用數量的限制。限制MassMove的不是堆疊的數量。

<a name="entry-api-uo-dragitem-傳回值"></a>
### 傳回值

int 1 — 顧客接受加價； 0 - 未找到物品或PickUp 被拒絕。相容性元資料object？並不意味著任意結果類型。這不是serial。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="entry-api-uo-dragitem-行為"></a>
### 行為

- 兩個參數都是必需的。沒有內建的等待確認； Drag(id,amount,timeout) 表單新增了本地 Picking 的等待。
- 成功捕獲後，完成行動DropItem。滑鼠手動拾取的項目不會設定該運行時的DragItem記憶體。

<a name="entry-api-uo-dragitem-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-dragitem-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.DragItem("lasttarget", 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dragitem-1提升整個堆疊---直接腳本"></a>
#### 1。提升整個堆疊 - 直接腳本

**參數與執行流程：**

- ObjID=透過AddObject掠奪，Count=0是整個堆疊。
- 第二隊掉落相同的拾取物品。

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dragitem-2籌集五個單位---腳本功能"></a>
#### 2。籌集五個單位 - 腳本功能

**參數與執行流程：**

- 將 ObjID 替換為您的 serial。 Count=5指同一堆堆疊的單元。
- 位置44/55位於阿甘背包內。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.DragItem(0x40001234, 5)))
    {
        var ok = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dragitem-3顯示失敗的捕獲---腳本類"></a>
#### 3。顯示失敗的捕獲 - 腳本類

**參數與執行流程：**

- picked — int 1/0.
- 捕獲失敗後不要呼叫DropItem：遊標可能屬於另一個活動。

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
        var picked = UO.DragItem("loot", 0);
        if (Truth(picked == 0))
        {
            UO.Print("Item was not picked up");
        }
        else
        {
            var ok = UO.DropItem("backpack", -1, -1, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dragitem-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-dragitem-uodragitemobjid-count--uodragitemanyany"></a>
#### `UO.DragItem(objID, count)` — `UO.DragItem(Any,Any)`

**參數:** `objID` (Any), `count` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-3#helper-302da9162eb9d8ad).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`](ZH-TW-Runtime-Helpers-A#helper-a70cca2f6104a730): `bridge.DragItem(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "dragitem": return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dress"></a>

[Українська](UO-Commands-06#entry-api-uo-dress) · [Русский](RU-UO-Commands-06#entry-api-uo-dress) · [English](EN-UO-Commands-05#entry-api-uo-dress) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dress) · [Français](FR-UO-Commands-05#entry-api-uo-dress) · [Italiano](IT-UO-Commands-05#entry-api-uo-dress) · [Español](ES-UO-Commands-05#entry-api-uo-dress) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dress) · [日本語](JA-UO-Commands-05#entry-api-uo-dress) · [한국어](KO-UO-Commands-05#entry-api-uo-dress)

<a name="entry-api-uo-dress-uodress"></a>
## UO.Dress

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-dress-c-簽章"></a>
### C# 簽章

```csharp
void UO.Dress(object? name);
```

恢復先前儲存的命名服裝套裝。

<a name="entry-api-uo-dress-參數"></a>
### 參數

- `name` — 集合的字串名稱，例如「旅行」或「戰鬥」。名稱不區分大小寫。服裝和武器套裝分開存放：兩者允許使用相同的名稱。這不是 ID 的東西或檔名。只有SetDress允許沒有名稱：然後為DressSavedSet/EquipDressSet記錄一個單獨的集合。

<a name="entry-api-uo-dress-傳回值"></a>
### 傳回值

void - 无值。使用單獨的線路撥打電話；不要分配結果或將其與true進行比較。儲存和刪除會更改條目，而不是設備。

<a name="entry-api-uo-dress-行為"></a>
### 行為

- 服裝：層數3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24。武器：僅限1和2。頭髮、鬍鬚、背包、動物和銀行不包含在這些套裝中。
- 具體的serial已經加載的東西都記錄在自己的層中。再次儲存相同的名稱會取代該條目。空層也有意義：當恢復時，相應的佔用層將被釋放到自己的背包中。因此，已儲存的完全空集會從其圖層中刪除內容。
- 此集合儲存在運行時狀態中。呼叫本身不會建立文件，也不保證該集將被傳輸到另一個設定檔或新的運行時。首先，將所需的集合儲存為其使用狀態。載入/保存客戶端的一般狀態是一個單獨的機制。
- 目前和已儲存的 ID 之間的精確匹配將被跳過，而不會再次使用/引發。遺失的物品不會被類似的 type 取代。一項操作的失敗並不影響成功的操作，也不影響其他操作的嘗試；沒有自動回滾。需要連接和載入的東西。拆下後，就使用了真正的背包。
- UO.Set("equipfordress", 0)選擇使用該物品的請求（初始模式）；非零值 - 拾取/裝備。在兩種模式下都會檢查所需的耐磨層。已經穿戴過的物品無法透過重複使用來更換。 DressSpeed在接受請求後有效，提款另外尊重DropDelay。
- 即使失敗，Dress 和 Arm 也會傳回 void。請求已被接受的訊息並不表示伺服器已確認。對於依賴穿著的連續性，請以有限的期望檢查實際層數。
- [UO.SetDress](ZH-TW-UO-Commands-20#entry-api-uo-setdress) · [UO.Dress](ZH-TW-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](ZH-TW-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](ZH-TW-UO-Commands-20#entry-api-uo-setarm) · [UO.Arm](ZH-TW-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](ZH-TW-UO-Commands-05#entry-api-uo-dressspeed)

<a name="entry-api-uo-dress-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-dress-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.Dress");
UO.Dress("travel");
```

<a name="entry-api-uo-dress-1直接使用-直接腳本"></a>
#### 1。直接使用-直接腳本

**參數與執行流程：**

- 所需的集必須提前保存在相同的運行時狀態。不要在每次恢復之前呼叫 SetDress/SetArm：這會用目前專案覆蓋目標。

```csharp
UO.Dress("travel");
```

<a name="entry-api-uo-dress-2名稱和查詢模式---腳本功能"></a>
#### 2。名稱和查詢模式 - 腳本功能

**參數與執行流程：**

- 非零裝備選擇拾取/裝備； 350 — 毫秒DressSpeed。這些設定在範例結束後仍保留在執行時。脫下和穿上由服務生決定。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    UO.Dress("travel");
    return null;
}
```

<a name="entry-api-uo-dress-3完整的幫助程序腳本---腳本類"></a>
#### 3。完整的幫助程序腳本 - 腳本類

**參數與執行流程：**

- lasttarget — ID 應該包含在先前儲存的集合中的內容。控制層3表示鞋子，1表示右手。 AwaitSlot 透過 100 毫秒暫停進行 20 檢查，且不重複此指令。這僅確認所選項目，而不是整個集合。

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        UO.Dress("travel");
        return AwaitSlot(3, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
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
<a name="entry-api-uo-dress-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-dress-uodressname--uodressstring"></a>
#### `UO.Dress(name)` — `UO.Dress(String)`

**參數:** `name` (String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Dress`](ZH-TW-Runtime-Helpers-B#helper-b3be775c9379309e).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](ZH-TW-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip(name, dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Dress(string name)

            => Equip(name, dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dresssavedset"></a>

[Українська](UO-Commands-06#entry-api-uo-dresssavedset) · [Русский](RU-UO-Commands-06#entry-api-uo-dresssavedset) · [English](EN-UO-Commands-05#entry-api-uo-dresssavedset) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dresssavedset) · [Français](FR-UO-Commands-05#entry-api-uo-dresssavedset) · [Italiano](IT-UO-Commands-05#entry-api-uo-dresssavedset) · [Español](ES-UO-Commands-05#entry-api-uo-dresssavedset) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dresssavedset) · [日本語](JA-UO-Commands-06#entry-api-uo-dresssavedset) · [한국어](KO-UO-Commands-05#entry-api-uo-dresssavedset)

<a name="entry-api-uo-dresssavedset-uodresssavedset"></a>
## UO.DressSavedSet

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-dresssavedset-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.DressSavedSet();
```

恢復不帶名字叫UO.SetDress()保存的一套衣服。

<a name="entry-api-uo-dresssavedset-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-dresssavedset-傳回值"></a>
### 傳回值

事實上，數字標誌int：1（滿足條件）-所有必要的請求都被本地接受或必要的層已經匹配； 0（未滿足條件）- 未撥號、未連接或至少一個請求被拒絕。註冊object？允許這個int。這不是ID、穿戴的物品數量或服務器確認。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="entry-api-uo-dresssavedset-行為"></a>
### 行為

- 服裝：層數3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24。武器：僅限1和2。頭髮、鬍鬚、背包、動物和銀行不包含在這些套裝中。
- 具體的serial已經加載的東西都記錄在自己的層中。再次儲存相同的名稱會取代該條目。空層也有意義：當恢復時，相應的佔用層將被釋放到自己的背包中。因此，已儲存的完全空集會從其圖層中刪除內容。
- 此集合儲存在運行時狀態中。呼叫本身不會建立文件，也不保證該集將被傳輸到另一個設定檔或新的運行時。首先，將所需的集合儲存為其使用狀態。載入/保存客戶端的一般狀態是一個單獨的機制。
- 目前和已儲存的 ID 之間的精確匹配將被跳過，而不會再次使用/引發。遺失的物品不會被類似的 type 取代。一項操作的失敗並不影響成功的操作，也不影響其他操作的嘗試；沒有自動回滾。需要連接和載入的東西。拆下後，就使用了真正的背包。
- UO.Set("equipfordress", 0)選擇使用該物品的請求（初始模式）；非零值 - 拾取/裝備。在兩種模式下都會檢查所需的耐磨層。已經穿戴過的物品無法透過重複使用來更換。 DressSpeed在接受請求後有效，提款另外尊重DropDelay。
- 即使失敗，Dress 和 Arm 也會傳回 null。請求已被接受的訊息並不表示伺服器已確認。對於依賴穿著的連續性，請以有限的期望檢查實際層數。
- [UO.SetDress](ZH-TW-UO-Commands-20#entry-api-uo-setdress) · [UO.Dress](ZH-TW-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](ZH-TW-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](ZH-TW-UO-Commands-20#entry-api-uo-setarm) · [UO.Arm](ZH-TW-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](ZH-TW-UO-Commands-05#entry-api-uo-dressspeed)

<a name="entry-api-uo-dresssavedset-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-dresssavedset-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.DressSavedSet();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dresssavedset-1直接使用-直接腳本"></a>
#### 1。直接使用-直接腳本

**參數與執行流程：**

- 所需的集必須提前保存在相同的運行時狀態。不要在每次恢復之前呼叫 SetDress/SetArm：這會用目前專案覆蓋目標。

```csharp
return UO.DressSavedSet();
```

<a name="entry-api-uo-dresssavedset-2名稱和查詢模式---腳本功能"></a>
#### 2。名稱和查詢模式 - 腳本功能

**參數與執行流程：**

- 非零裝備選擇拾取/裝備； 350 — 毫秒DressSpeed。這些設定在範例結束後仍保留在執行時。脫下和穿上由服務生決定。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    return UO.DressSavedSet();
    return null;
}
```

<a name="entry-api-uo-dresssavedset-3完整的幫助程序腳本---腳本類"></a>
#### 3。完整的幫助程序腳本 - 腳本類

**參數與執行流程：**

- lasttarget — ID 應該包含在先前儲存的集合中的內容。控制層3表示鞋子，1表示右手。 AwaitSlot 透過 100 毫秒暫停進行 20 檢查，且不重複此指令。這僅確認所選項目，而不是整個集合。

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        if (!(Truth(UO.DressSavedSet())))
        {
            return 0;
        }

        return AwaitSlot(3, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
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
<a name="entry-api-uo-dresssavedset-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-dresssavedset-uodresssavedset--uodresssavedset"></a>
#### `UO.DressSavedSet()` — `UO.DressSavedSet()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-5#helper-574baa3a98f5d093).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](ZH-TW-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "dresssavedset":

                case "equipdressset": return new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dressspeed"></a>

[Українська](UO-Commands-06#entry-api-uo-dressspeed) · [Русский](RU-UO-Commands-06#entry-api-uo-dressspeed) · [English](EN-UO-Commands-05#entry-api-uo-dressspeed) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dressspeed) · [Français](FR-UO-Commands-05#entry-api-uo-dressspeed) · [Italiano](IT-UO-Commands-05#entry-api-uo-dressspeed) · [Español](ES-UO-Commands-05#entry-api-uo-dressspeed) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dressspeed) · [日本語](JA-UO-Commands-06#entry-api-uo-dressspeed) · [한국어](KO-UO-Commands-05#entry-api-uo-dressspeed)

<a name="entry-api-uo-dressspeed-uodressspeed"></a>
## UO.DressSpeed

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-dressspeed-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.DressSpeed();
dynamic UO.DressSpeed(object? value);
```

讀取或設定目前運轉時間中穿衣/脫衣操作之間的暫停。有助于避免针对服务器规则过快地发送一系列操作。

<a name="entry-api-uo-dressspeed-參數"></a>
### 參數

- `value` - 可選毫秒。不帶爭論－閱讀；帶參數的值限制為10..10000。如果沒有設定延遲時，runtime的初始值可以是0；您不能使用此指令寫入0。

<a name="entry-api-uo-dressspeed-傳回值"></a>
### 傳回值

不含參數：int，目前毫秒。帶參數：null，無回傳值；然後單獨讀取UO.DressSpeed()。這不是bool。

<a name="entry-api-uo-dressspeed-行為"></a>
### 行為

- EquipItems/UnequipItems 在接受操作之後、下一個元素之前應用DressSpeed； Disarm/Undress - 在每個佔用層之後。當提款被接受時，提款仍遵守DropDelay。其他運行時的相同設定不變；加速不會超越伺服器限制。
- [UO.EquipItems](ZH-TW-UO-Commands-05#entry-api-uo-equipitems) · [UO.UnequipItems](ZH-TW-UO-Commands-22#entry-api-uo-unequipitems) · [UO.DressSpeed](ZH-TW-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](ZH-TW-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](ZH-TW-UO-Commands-18#entry-api-uo-objatlayerex)

<a name="entry-api-uo-dressspeed-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-dressspeed-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.DressSpeed();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dressspeed-1-dressspeed---1---直接脚本"></a>
#### 1。 DressSpeed - 1 - 直接脚本

**參數與執行流程：**

- 讀取目前暫停並選擇下一組的最小值； 0表示尚未設定的延遲。

```csharp
var delay = UO.DressSpeed();
if (Truth(delay < 350))
{
    UO.DressSpeed(350);
}
return UO.DressSpeed();

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dressspeed-2-dressspeed--2--腳本函數"></a>
#### 2。 DressSpeed — 2 — 腳本函數

**參數與執行流程：**

- 設定350 ms並單獨檢查儲存值。您不能將 setter 的結果指派給變數：setter 傳回 Unit。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.DressSpeed(350);
    return UO.DressSpeed();
    return null;
}
```

<a name="entry-api-uo-dressspeed-3-dressspeed---3---場景類"></a>
#### 3。 DressSpeed - 3 - 場景類

**參數與執行流程：**

- ConfigureDressDelay 接受腳本設定。 15000僅限於10000毫秒；助手傳回實際保存的毫秒數。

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
        return ConfigureDressDelay(15000);
        return null;
    }

    dynamic ConfigureDressDelay(dynamic requested)
    {
        UO.DressSpeed(requested);
        return UO.DressSpeed();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dressspeed-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-dressspeed-uodressspeed--uodressspeed"></a>
#### `UO.DressSpeed()` — `UO.DressSpeed()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-1#helper-1a961101dc47b0c6).
- [`InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`](ZH-TW-Runtime-Helpers-C#helper-c1620738aec3f638): `SetDressSpeed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "dressspeed":

                    if (arguments.Length > 0) { SetDressSpeed(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(state.DressSpeed);
```

<a name="entry-api-uo-dressspeed-uodressspeedvalue--uodressspeedany"></a>
#### `UO.DressSpeed(value)` — `UO.DressSpeed(Any)`

**參數:** `value` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-1#helper-1a961101dc47b0c6).
- [`InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`](ZH-TW-Runtime-Helpers-C#helper-c1620738aec3f638): `SetDressSpeed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "dressspeed":

                    if (arguments.Length > 0) { SetDressSpeed(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(state.DressSpeed);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-drop"></a>

[Українська](UO-Commands-06#entry-api-uo-drop) · [Русский](RU-UO-Commands-06#entry-api-uo-drop) · [English](EN-UO-Commands-05#entry-api-uo-drop) · [Deutsch](DE-UO-Commands-05#entry-api-uo-drop) · [Français](FR-UO-Commands-05#entry-api-uo-drop) · [Italiano](IT-UO-Commands-05#entry-api-uo-drop) · [Español](ES-UO-Commands-05#entry-api-uo-drop) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-drop) · [日本語](JA-UO-Commands-06#entry-api-uo-drop) · [한국어](KO-UO-Commands-05#entry-api-uo-drop)

<a name="entry-api-uo-drop-uodrop"></a>
## UO.Drop

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-drop-c-簽章"></a>
### C# 簽章

```csharp
int UO.Drop(object? @object);
int UO.Drop(object? @object, object? count);
int UO.Drop(object? @object, object? count, object? destination);
dynamic UO.Drop(object? objID, object? count, object? x, object? y, object? z);
```

執行指定物品的完整傳送，預設傳送到角色下方的地面。

<a name="entry-api-uo-drop-參數"></a>
### 參數

- `object` — 特定項目/字元的序列：數字、十六進位/十進位字串、 self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 或已儲存的名稱 AddObject。這不是 type。該物件必須已載入；行動前檢查 Exists.
- `objID` — 特定項目/字元的序列：數字、十六進位/十進位字串、 self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 或已儲存的名稱 AddObject。這不是 type。該物件必須已載入；行動前檢查 Exists.
- `count` — 一堆內的單元數。 0或負值表示整個堆疊；積極的一面受到可用數量的限制。限制MassMove的不是堆疊的數量。沒有計數的簡寫形式是0。
- `destination` - 僅採用具有三個參數的形式：容器的序號或集名稱 AddObject; backpack/self/my 選擇背包， receiving/catchbag — SetCatchBag，沒有它的背包。 lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus 在解析到正確的容器時有效。 ground 或者 0 明確選擇土地； -1 — 相同的背包選擇器。未知或未指定的名稱會在捕獲項目之前導致錯誤。如果沒有目的地參數，則使用背包。
- `x` - 僅採用五個參數形式：世界 X 地球上的目的地。
- `y` — 五參數形式的 World Y。
- `z` — 五參數形式的世界高度。

<a name="entry-api-uo-drop-傳回值"></a>
### 傳回值

int 1——客戶端接受全部轉帳請求； 0 - 失敗。五參數相容形式的元資料為object?，但實際上也回傳int1/0。這不是重置之前拍攝的DragItem：使用DropItem。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="entry-api-uo-drop-行為"></a>
### 行為

- 帶有 1、2、3 和 5 參數的表單已註冊。不存在具有四個參數的形式。
- Drop(item) 將整個堆疊轉移到其下方的地面上；Drop(item,count) 指定單位；Drop(item,count,destination) 允許容器。
- Drop(item,count,X,Y,Z) 總是表示土地。對於具有 Gump 座標的容器，請使用 MoveItem。
- 提升、DropCheckCoord 和伺服器檢查限制適用。團隊不會等待單獨的交付確認。

<a name="entry-api-uo-drop-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-drop-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Drop("lasttarget");
UO.Print("Drop: " + Convert.ToString(result));
```

<a name="entry-api-uo-drop-1整個堆疊就在你的腳下---直接腳本"></a>
#### 1。整個堆疊就在你的腳下 - 直接腳本

**參數與執行流程：**

- object=透過AddObject搶劫，預設情況下count=0。
- 目的地 - 角色目前在地面上的位置。

```csharp
var ok = UO.Drop("loot");
```

<a name="entry-api-uo-drop-2背包中的五個單元---腳本函數"></a>
#### 2。背包中的五個單元 - 腳本函數

**參數與執行流程：**

- count=5 一堆單位；目的地=backpack。
- 這裡的第三個參數是一個容器，而不是 X。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.Drop("loot", 5, "backpack");
    return null;
}
```

<a name="entry-api-uo-drop-3地面上的顯點---場景類"></a>
#### 3。地面上的顯點 - 場景類

**參數與執行流程：**

- 將 ObjID 替換為您的 serial; Count=0 整個堆疊； X/Y/Z=1445/1690/0.
- 對於這種形式，第三個值是X。不需要預備Drag。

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
        var ok = UO.Drop(0x40001234, 0, 1445, 1690, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-drop-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-drop-uodropobject--uodropany"></a>
#### `UO.Drop(object)` — `UO.Drop(Any)`

**參數:** `object` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](ZH-TW-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="entry-api-uo-drop-uodropobject-count--uodropanyany"></a>
#### `UO.Drop(object, count)` — `UO.Drop(Any,Any)`

**參數:** `object` (Any), `count` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](ZH-TW-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="entry-api-uo-drop-uodropobject-count-destination--uodropanyanyany"></a>
#### `UO.Drop(object, count, destination)` — `UO.Drop(Any,Any,Any)`

**參數:** `object` (Any), `count` (Any), `destination` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](ZH-TW-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="entry-api-uo-drop-uodropobjid-count-x-y-z--uodropanyanyanyanyany"></a>
#### `UO.Drop(objID, count, x, y, z)` — `UO.Drop(Any,Any,Any,Any,Any)`

**參數:** `objID` (Any), `count` (Any), `x` (Any), `y` (Any), `z` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-A#helper-ab2cb9723154b58e).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItemChecked`](ZH-TW-Runtime-Helpers-6#helper-657b552e86f9f9cf): `MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "drop": return new InjectionValue(MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4)) ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dropcheckcoord"></a>

[Українська](UO-Commands-06#entry-api-uo-dropcheckcoord) · [Русский](RU-UO-Commands-06#entry-api-uo-dropcheckcoord) · [English](EN-UO-Commands-05#entry-api-uo-dropcheckcoord) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dropcheckcoord) · [Français](FR-UO-Commands-05#entry-api-uo-dropcheckcoord) · [Italiano](IT-UO-Commands-05#entry-api-uo-dropcheckcoord) · [Español](ES-UO-Commands-05#entry-api-uo-dropcheckcoord) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dropcheckcoord) · [日本語](JA-UO-Commands-06#entry-api-uo-dropcheckcoord) · [한국어](KO-UO-Commands-05#entry-api-uo-dropcheckcoord)

<a name="entry-api-uo-dropcheckcoord-uodropcheckcoord"></a>
## UO.DropCheckCoord

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-dropcheckcoord-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.DropCheckCoord();
dynamic UO.DropCheckCoord(object? value);
```

將物品掉落在地面上時讀取或更改座標範圍檢查。

<a name="entry-api-uo-dropcheckcoord-參數"></a>
### 參數

- `value` — 可選值：0 停用，非零 int 啟用。如果沒有參數，則只能讀取狀態。

<a name="entry-api-uo-dropcheckcoord-傳回值"></a>
### 傳回值

int 0/1 — 可能記錄後的目前狀態；兩種形式都會傳回一個數字。

<a name="entry-api-uo-dropcheckcoord-行為"></a>
### 行為

- MoveItemChecked 當分配到地面且標誌打開時，拒絕距離角色大於 2 個單元格的切比雪夫 X/Y 距離。檢查不改變座標，也不檢查伺服器是否允許傳輸。容器分配不限於此標誌。

<a name="entry-api-uo-dropcheckcoord-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-dropcheckcoord-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.DropCheckCoord();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dropcheckcoord-1讀取標誌---直接腳本"></a>
#### 1。讀取標誌 - 直接腳本

**參數與執行流程：**

- 讀取返回目前標準化設定。

```csharp
var enabled = UO.DropCheckCoord();
UO.Print(Convert.ToString(enabled));
```

<a name="entry-api-uo-dropcheckcoord-2啟用範圍保護-腳本功能"></a>
#### 2。啟用範圍保護-腳本功能

**參數與執行流程：**

- 通過 MoveItemChecked 的地面交通現在僅限於兩個方格。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var enabled = UO.DropCheckCoord(1);
    UO.Print(Convert.ToString(enabled));
    return null;
}
```

<a name="entry-api-uo-dropcheckcoord-3恢復設定---腳本類"></a>
#### 3。恢復設定 - 腳本類

**參數與執行流程：**

- 明確保存和恢復原始值。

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
        var old = UO.DropCheckCoord();
        var temporary = UO.DropCheckCoord(0);
        var restored = UO.DropCheckCoord(old);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dropcheckcoord-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-dropcheckcoord-uodropcheckcoord--uodropcheckcoord"></a>
#### `UO.DropCheckCoord()` — `UO.DropCheckCoord()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-9#helper-960c8b7162dd468f).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "dropcheckcoord":

                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.DropCheckCoord);
```

<a name="entry-api-uo-dropcheckcoord-uodropcheckcoordvalue--uodropcheckcoordany"></a>
#### `UO.DropCheckCoord(value)` — `UO.DropCheckCoord(Any)`

**參數:** `value` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-9#helper-960c8b7162dd468f).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "dropcheckcoord":

                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.DropCheckCoord);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dropdelay"></a>

[Українська](UO-Commands-06#entry-api-uo-dropdelay) · [Русский](RU-UO-Commands-06#entry-api-uo-dropdelay) · [English](EN-UO-Commands-05#entry-api-uo-dropdelay) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dropdelay) · [Français](FR-UO-Commands-05#entry-api-uo-dropdelay) · [Italiano](IT-UO-Commands-05#entry-api-uo-dropdelay) · [Español](ES-UO-Commands-05#entry-api-uo-dropdelay) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dropdelay) · [日本語](JA-UO-Commands-06#entry-api-uo-dropdelay) · [한국어](KO-UO-Commands-05#entry-api-uo-dropdelay)

<a name="entry-api-uo-dropdelay-uodropdelay"></a>
## UO.DropDelay

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-dropdelay-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.DropDelay();
dynamic UO.DropDelay(object? value);
```

讀取或更改專案傳輸使用的GrabDelay運行時延遲。

<a name="entry-api-uo-dropdelay-參數"></a>
### 參數

- `value` — 可選延遲（以毫秒為單位）；橋接限制為50..10000。

<a name="entry-api-uo-dropdelay-傳回值"></a>
### 傳回值

沒有目前 GrabDelay 的 int 參數。即使兩個表單的元資料都包含 object?，條目表單也會傳回 null。

<a name="entry-api-uo-dropdelay-行為"></a>
### 行為

- SetDropDelay和GetDropDelay使用狀態。 GrabDelay。此設定指定客戶端傳輸延遲，而不是由伺服器確認傳輸完成。

<a name="entry-api-uo-dropdelay-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-dropdelay-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.DropDelay();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dropdelay-1讀取延遲---直接腳本"></a>
#### 1。讀取延遲 - 直接腳本

**參數與執行流程：**

- 讀取返回毫秒。

```csharp
var ms = UO.DropDelay();
UO.Print(Convert.ToString(ms));
```

<a name="entry-api-uo-dropdelay-2設定延遲---腳本函數"></a>
#### 2。設定延遲 - 腳本函數

**參數與執行流程：**

- 該條目設定250毫秒。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.DropDelay(250);
    return null;
}
```

<a name="entry-api-uo-dropdelay-3邊框底部---腳本類"></a>
#### 3。邊框底部 - 腳本類

**參數與執行流程：**

- 歸零限制為50 ms，之後恢復為先前的值。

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
        var previous = UO.DropDelay();
        UO.DropDelay(0);
        UO.Print(Convert.ToString(UO.DropDelay()));
        UO.DropDelay(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dropdelay-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-dropdelay-uodropdelay--uodropdelay"></a>
#### `UO.DropDelay()` — `UO.DropDelay()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-D#helper-df1c1690ada1d527).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`](ZH-TW-Runtime-Helpers-A#helper-accff4580fc00941): `bridge.SetDropDelay(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`](ZH-TW-Runtime-Helpers-6#helper-6cb9ba66923a2017): `bridge.GetDropDelay()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "dropdelay":

                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetDropDelay());
```

<a name="entry-api-uo-dropdelay-uodropdelayvalue--uodropdelayany"></a>
#### `UO.DropDelay(value)` — `UO.DropDelay(Any)`

**參數:** `value` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-D#helper-df1c1690ada1d527).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`](ZH-TW-Runtime-Helpers-A#helper-accff4580fc00941): `bridge.SetDropDelay(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`](ZH-TW-Runtime-Helpers-6#helper-6cb9ba66923a2017): `bridge.GetDropDelay()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "dropdelay":

                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetDropDelay());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-drophere"></a>

[Українська](UO-Commands-06#entry-api-uo-drophere) · [Русский](RU-UO-Commands-06#entry-api-uo-drophere) · [English](EN-UO-Commands-05#entry-api-uo-drophere) · [Deutsch](DE-UO-Commands-05#entry-api-uo-drophere) · [Français](FR-UO-Commands-05#entry-api-uo-drophere) · [Italiano](IT-UO-Commands-05#entry-api-uo-drophere) · [Español](ES-UO-Commands-05#entry-api-uo-drophere) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-drophere) · [日本語](JA-UO-Commands-06#entry-api-uo-drophere) · [한국어](KO-UO-Commands-05#entry-api-uo-drophere)

<a name="entry-api-uo-drophere-uodrophere"></a>
## UO.DropHere

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-drophere-c-簽章"></a>
### C# 簽章

```csharp
int UO.DropHere(object? @object);
```

將整個指定的物品/堆疊轉移到角色目前位置的地面上。

<a name="entry-api-uo-drophere-參數"></a>
### 參數

- `object` — 特定項目/字元的序列：數字、十六進位/十進位字串、 self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 或已儲存的名稱 AddObject。這不是 type。該物件必須已載入；行動前檢查 Exists.

<a name="entry-api-uo-drophere-傳回值"></a>
### 傳回值

int 1 — 转账请求被客户端接受； 0 - 未完成。這不是serial或伺服器確認。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="entry-api-uo-drophere-行為"></a>
### 行為

- 已使用一個參數註冊了一個表單。對於堆疊的一部分，請使用 Drop(item,count) 或 MoveItem。
- X/Y/Z 是在呼叫過程中從角色取得的。不需要事先DragItem。

<a name="entry-api-uo-drophere-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-drophere-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.DropHere(UO.LastTarget());
UO.Print("DropHere: " + Convert.ToString(result));
```

<a name="entry-api-uo-drophere-1拋出已知物品---直接腳本"></a>
#### 1。拋出已知物品 - 直接腳本

**參數與執行流程：**

- object - serial，替換為真實的。
- 整個堆疊都傳送給字元。

```csharp
var ok = UO.DropHere(0x40001234);
```

<a name="entry-api-uo-drophere-2使用已儲存的名稱---腳本函數"></a>
#### 2。使用已儲存的名稱 - 腳本函數

**參數與執行流程：**

- 戰利品是透過AddObject指定的。
- Exists 檢查可用性而不是伺服器遷移權限。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("loot")))
    {
        var ok = UO.DropHere("loot");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-drophere-3處理客戶端故障---腳本類"></a>
#### 3。處理客戶端故障 - 腳本類

**參數與執行流程：**

- ok — int 1/0.
- 若要確認伺服器結果，請分別檢查項目的位置和容器。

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
        var ok = UO.DropHere("loot");
        if (Truth(ok == 0))
        {
            UO.Print("Drop request was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-drophere-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-drophere-uodrophereobject--uodrophereany"></a>
#### `UO.DropHere(object)` — `UO.DropHere(Any)`

**參數:** `object` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-9#helper-9209528cf2afebe5).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](ZH-TW-Runtime-Helpers-C#helper-c6ff602978ef5c0f): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ()))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](ZH-TW-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](ZH-TW-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](ZH-TW-Runtime-Helpers-7#helper-7c2c437d03dd3523): `GetZ()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "drophere":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())));

                    return InjectionValue.False;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dropitem"></a>

[Українська](UO-Commands-06#entry-api-uo-dropitem) · [Русский](RU-UO-Commands-06#entry-api-uo-dropitem) · [English](EN-UO-Commands-05#entry-api-uo-dropitem) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dropitem) · [Français](FR-UO-Commands-05#entry-api-uo-dropitem) · [Italiano](IT-UO-Commands-05#entry-api-uo-dropitem) · [Español](ES-UO-Commands-05#entry-api-uo-dropitem) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dropitem) · [日本語](JA-UO-Commands-06#entry-api-uo-dropitem) · [한국어](KO-UO-Commands-05#entry-api-uo-dropitem)

<a name="entry-api-uo-dropitem-uodropitem"></a>
## UO.DropItem

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-dropitem-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.DropItem(object? moveIntoID, object? x, object? y, object? z);
```

重置之前在同一運行時間內透過 Drag/DragItem 成功拾取的項目。

<a name="entry-api-uo-dropitem-參數"></a>
### 參數

- `moveIntoID` — 序列目標、backpack 或設定名稱 AddObject。數字0代表地球。使用backpack而不是self：這個低階參數將self解析為角色的serial。
- `x` — 對於容器 — 放置在口香糖內（自動 -1/65535）；為了地球-世界X。
- `y` — 對於容器 — 放置在口香糖內（自動 -1/65535）；為了地球-世界Y。
- `z`－重設高度；容器中通常是0，在地面上實際點是Z。

<a name="entry-api-uo-dropitem-傳回值"></a>
### 傳回值

int 1 - 重置已發送，遊標標記為 Dropped；0 - DragItem 不成功，遊標已更改/不可訪問或分配無效。元資料object？相容性不會改變這個結果。這不是一個數量或serial。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="entry-api-uo-dropitem-行為"></a>
### 行為

- 所有四個參數都是必需的。此選項不會重新取得該項目；Drop 和 MoveItem 執行完整的結轉serial。
- 檢查是否是該運轉時所儲存的項目。他人拿取或用手拿取的物品不應意外掉落。
- 發送後，捕獲記憶體被清除。設定 GrabDelay 會為腳本流程新增暫停。返回後伺服器可能會發生故障。

<a name="entry-api-uo-dropitem-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-dropitem-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.DropItem("backpack", -1, -1, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dropitem-1自動背包空間-直接腳本"></a>
#### 1。自動背包空間-直接腳本

**參數與執行流程：**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- 釋放前會驗證成功捕獲。

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dropitem-2箱子內的空間---腳本函數"></a>
#### 2。箱子內的空間 - 腳本函數

**參數與執行流程：**

- 胸部透過AddObject指定。 X=60/Y=70 — 阿甘的座標。
- amount=10 指的是 Drag，DropItem 沒有自己的 amount。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Drag("loot", 10)))
    {
        var ok = UO.DropItem("chest", 60, 70, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dropitem-3放置在角色下方的地面上---場景類"></a>
#### 3。放置在角色下方的地面上 - 場景類

**參數與執行流程：**

- MoveIntoID=0 明確選擇土地。
- X/Y/Z 是世界點，而不是容器的座標。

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
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetZ();
        if (Truth(UO.DragItem("loot", 0)))
        {
            var ok = UO.DropItem(0, x, y, z);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dropitem-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-dropitem-uodropitemmoveintoid-x-y-z--uodropitemanyanyanyany"></a>
#### `UO.DropItem(moveIntoID, x, y, z)` — `UO.DropItem(Any,Any,Any,Any)`

**參數:** `moveIntoID` (Any), `x` (Any), `y` (Any), `z` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-3#helper-37f9ac3837ce0734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DropDraggedItem`](ZH-TW-Runtime-Helpers-C#helper-c21f36c9e1bc73f4): `bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "dropitem": return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dump"></a>

[Українська](UO-Commands-06#entry-api-uo-dump) · [Русский](RU-UO-Commands-06#entry-api-uo-dump) · [English](EN-UO-Commands-05#entry-api-uo-dump) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dump) · [Français](FR-UO-Commands-05#entry-api-uo-dump) · [Italiano](IT-UO-Commands-05#entry-api-uo-dump) · [Español](ES-UO-Commands-05#entry-api-uo-dump) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dump) · [日本語](JA-UO-Commands-06#entry-api-uo-dump) · [한국어](KO-UO-Commands-05#entry-api-uo-dump)

<a name="entry-api-uo-dump-uodump"></a>
## UO.Dump

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-dump-c-簽章"></a>
### C# 簽章

```csharp
void UO.Dump();
void UO.Dump(object? @object);
```

列印客戶端已知的物件的診斷快照。

<a name="entry-api-uo-dump-參數"></a>
### 參數

- `object` - 可選serial/連結。如果沒有參數，則使用bridge.LastTarget。

<a name="entry-api-uo-dump-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="entry-api-uo-dump-行為"></a>
### 行為

- 該訊息包含serial為0xXXXXXXXX、名稱、graphic/type、hue和X/Y/Z。這些欄位是從本機模型中讀取的；遺失的物件給予空名稱和空欄位。該命令不請求最新的伺服器屬性。

<a name="entry-api-uo-dump-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-dump-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.Dump");
UO.Dump();
```

<a name="entry-api-uo-dump-1最後一個目標的快照---直接腳本"></a>
#### 1。最後一個目標的快照 - 直接腳本

**參數與執行流程：**

- 缺少參數意味著LastTarget。

```csharp
UO.Dump();
```

<a name="entry-api-uo-dump-2自拍-腳本功能"></a>
#### 2。自拍-腳本功能

**參數與執行流程：**

- 所有欄位都特定於您自己的角色。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Dump("self");
    return null;
}
```

<a name="entry-api-uo-dump-3檢查物件的快照---腳本類"></a>
#### 3。檢查物件的快照 - 腳本類

**參數與執行流程：**

- Exists 測試將缺少的模型與零字段的物件分開。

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
        var id = UO.LastTarget();
        if (Truth(UO.Exists(id)))
        {
            UO.Dump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dump-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-dump-uodump--uodump"></a>
#### `UO.Dump()` — `UO.Dump()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-5#helper-5878b956269590c4).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ZH-TW-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](ZH-TW-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](ZH-TW-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ZH-TW-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ZH-TW-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](ZH-TW-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ZH-TW-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "dump":

                {

                    int id = Arg(0, bridge.LastTarget);

                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");

                    break;

                }
```

<a name="entry-api-uo-dump-uodumpobject--uodumpany"></a>
#### `UO.Dump(object)` — `UO.Dump(Any)`

**參數:** `object` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-5#helper-5878b956269590c4).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ZH-TW-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](ZH-TW-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](ZH-TW-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ZH-TW-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ZH-TW-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](ZH-TW-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ZH-TW-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "dump":

                {

                    int id = Arg(0, bridge.LastTarget);

                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");

                    break;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dye"></a>

[Українська](UO-Commands-06#entry-api-uo-dye) · [Русский](RU-UO-Commands-06#entry-api-uo-dye) · [English](EN-UO-Commands-05#entry-api-uo-dye) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dye) · [Français](FR-UO-Commands-05#entry-api-uo-dye) · [Italiano](IT-UO-Commands-05#entry-api-uo-dye) · [Español](ES-UO-Commands-05#entry-api-uo-dye) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dye) · [日本語](JA-UO-Commands-06#entry-api-uo-dye) · [한국어](KO-UO-Commands-06#entry-api-uo-dye)

<a name="entry-api-uo-dye-uodye"></a>
## UO.Dye

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-dye-c-簽章"></a>
### C# 簽章

```csharp
void UO.Dye(object? dyeObject);
void UO.Dye(object? dyeObject, object? target);
```

使用轉移的著色項；第二個參數預設物件UO.Wait-target。

<a name="entry-api-uo-dye-參數"></a>
### 參數

- `dyeObject` — 物件的序號或支援的 self/backpack/lasttarget/saved 物件名稱；數字字串和 0x 字串由執行時間解析。
- `target` - 可選物件/serial 下一個目標。如果沒有第二個參數，就不會設定新目標。

<a name="entry-api-uo-dye-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="entry-api-uo-dye-行為"></a>
### 行為

- 雙參數形式先呼叫WaitTargetObject(target)，然後呼叫UseObject(dyeObject)。單參數形式僅使用主詞。這是發送動作；顏色、著色權和總數由伺服器決定。

<a name="entry-api-uo-dye-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-dye-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.Dye");
UO.Dye(UO.LastObject());
```

<a name="entry-api-uo-dye-1使用染料項目---直接腳本"></a>
#### 1。使用染料項目 - 直接腳本

**參數與執行流程：**

- 單參數呼叫不指定目標。

```csharp
var dye = UO.LastObject();
if (Truth(UO.Exists(dye)))
{
    UO.Dye(dye);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dye-2顏色選擇目標---腳本功能"></a>
#### 2。顏色選擇目標 - 腳本功能

**參數與執行流程：**

- Target 放置在雙擊染料之前。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var dye = UO.LastObject();
    var target = UO.LastTarget();
    if (Truth(UO.Exists(dye)) && Truth(UO.Exists(target)))
    {
        UO.Dye(dye, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dye-3儲存的名稱---腳本類"></a>
#### 3。儲存的名稱 - 腳本類

**參數與執行流程：**

- 此範例使用先前儲存的名稱“染料”和“布料”。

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
        if (Truth(UO.Exists("dye")) && Truth(UO.Exists("cloth")))
        {
            UO.Dye("dye", "cloth");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dye-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-dye-uodyedyeobject--uodyeany"></a>
#### `UO.Dye(dyeObject)` — `UO.Dye(Any)`

**參數:** `dyeObject` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-2#helper-2425c091fcb37c46).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](ZH-TW-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ZH-TW-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.GetLastObject()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](ZH-TW-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "dye":

                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));

                    bridge.UseObject(Arg(0, bridge.GetLastObject()));

                    break;
```

<a name="entry-api-uo-dye-uodyedyeobject-target--uodyeanyany"></a>
#### `UO.Dye(dyeObject, target)` — `UO.Dye(Any,Any)`

**參數:** `dyeObject` (Any), `target` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-2#helper-2425c091fcb37c46).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](ZH-TW-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ZH-TW-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.GetLastObject()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](ZH-TW-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "dye":

                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));

                    bridge.UseObject(Arg(0, bridge.GetLastObject()));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-euo2id"></a>

[Українська](UO-Commands-06#entry-api-uo-euo2id) · [Русский](RU-UO-Commands-06#entry-api-uo-euo2id) · [English](EN-UO-Commands-05#entry-api-uo-euo2id) · [Deutsch](DE-UO-Commands-05#entry-api-uo-euo2id) · [Français](FR-UO-Commands-06#entry-api-uo-euo2id) · [Italiano](IT-UO-Commands-05#entry-api-uo-euo2id) · [Español](ES-UO-Commands-05#entry-api-uo-euo2id) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-euo2id) · [日本語](JA-UO-Commands-06#entry-api-uo-euo2id) · [한국어](KO-UO-Commands-06#entry-api-uo-euo2id)

<a name="entry-api-uo-euo2id-uoeuo2id"></a>
## UO.EUO2ID

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-euo2id-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.EUO2ID(object? euo);
```

以 A=0 解碼基數 26 中的 EasyUO 文字表示法。

<a name="entry-api-uo-euo2id-參數"></a>
### 參數

- `euo` — EasyUO 字串/值。字母轉換為大寫；非字母字元將被跳過。

<a name="entry-api-uo-euo2id-傳回值"></a>
### 傳回值

int — 結果 32 位數值；這不是十六進位字串。

<a name="entry-api-uo-euo2id-行為"></a>
### 行為

- 依序計算value=value*26+(字母-A)。 uint 累加器運作時不受檢查，因此溢位會圍繞 32 位元。空字串和沒有字母的字串給出0。不要尋找世界上的任何物體。

<a name="entry-api-uo-euo2id-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-euo2id-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.EUO2ID("B");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-euo2id-1單字母值---直接腳本"></a>
#### 1。單字母值 - 直接腳本

**參數與執行流程：**

- B 編碼數字1。

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-euo2id-2非字母字元---腳本函數"></a>
#### 2。非字母字元 - 腳本函數

**參數與執行流程：**

- 大小寫並不重要；連字符和感嘆號被跳過。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2ID("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="entry-api-uo-euo2id-3空條目---腳本類"></a>
#### 3。空條目 - 腳本類

**參數與執行流程：**

- A 代碼為零；結果並未表示找到了物件。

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
        var value = UO.EUO2ID("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-euo2id-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-euo2id-uoeuo2ideuo--uoeuo2idany"></a>
#### `UO.EUO2ID(euo)` — `UO.EUO2ID(Any)`

**參數:** `euo` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-B#helper-b32bf6513d81c2d9).
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](ZH-TW-Runtime-Helpers-7#helper-7e2f3bcc3adc75c3): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-euo2inj"></a>

[Українська](UO-Commands-06#entry-api-uo-euo2inj) · [Русский](RU-UO-Commands-06#entry-api-uo-euo2inj) · [English](EN-UO-Commands-05#entry-api-uo-euo2inj) · [Deutsch](DE-UO-Commands-05#entry-api-uo-euo2inj) · [Français](FR-UO-Commands-06#entry-api-uo-euo2inj) · [Italiano](IT-UO-Commands-05#entry-api-uo-euo2inj) · [Español](ES-UO-Commands-05#entry-api-uo-euo2inj) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-euo2inj) · [日本語](JA-UO-Commands-06#entry-api-uo-euo2inj) · [한국어](KO-UO-Commands-06#entry-api-uo-euo2inj)

<a name="entry-api-uo-euo2inj-uoeuo2inj"></a>
## UO.EUO2Inj

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-euo2inj-c-簽章"></a>
### C# 簽章

```csharp
string UO.EUO2Inj(object? easyValue);
```

以 A=0 解碼基數 26 中的 EasyUO 文字表示法。

<a name="entry-api-uo-euo2inj-參數"></a>
### 參數

- `easyValue` — EasyUO 字串/值。字母轉換為大寫；非字母字元將被跳過。

<a name="entry-api-uo-euo2inj-傳回值"></a>
### 傳回值

string 是結果serial 注入的十六進位字串。

<a name="entry-api-uo-euo2inj-行為"></a>
### 行為

- 依序計算value=value*26+(字母-A)。 uint 累加器運作時不受檢查，因此溢位會圍繞 32 位元。空字串和沒有字母的字串給出0。不要尋找世界上的任何物體。

<a name="entry-api-uo-euo2inj-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-euo2inj-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.EUO2Inj("B");
UO.Print("EUO2Inj: " + Convert.ToString(result));
```

<a name="entry-api-uo-euo2inj-1單字母值---直接腳本"></a>
#### 1。單字母值 - 直接腳本

**參數與執行流程：**

- B 編碼數字1。

```csharp
var value = UO.EUO2Inj("B");
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-euo2inj-2非字母字元---腳本函數"></a>
#### 2。非字母字元 - 腳本函數

**參數與執行流程：**

- 大小寫並不重要；連字符和感嘆號被跳過。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2Inj("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="entry-api-uo-euo2inj-3空條目---腳本類"></a>
#### 3。空條目 - 腳本類

**參數與執行流程：**

- A 代碼為零；結果並未表示找到了物件。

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
        var value = UO.EUO2Inj("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-euo2inj-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-euo2inj-uoeuo2injeasyvalue--uoeuo2injany"></a>
#### `UO.EUO2Inj(easyValue)` — `UO.EUO2Inj(Any)`

**參數:** `easyValue` (Any)

**結果:** `string` / `String`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.EUO2Inj`](ZH-TW-Runtime-Helpers-7#helper-799f5b754d15a611).
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `easyValue.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](ZH-TW-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(unchecked((int)value))`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string EUO2Inj(InjectionValue easyValue)

        {

            uint value = 0;

            foreach (char c in easyValue.ToString().ToUpperInvariant())

            {

                if (c < 'A' || c > 'Z')

                    continue;

                value = unchecked(value * 26 + (uint)(c - 'A'));

            }

            return NumberConversions.ToHex(unchecked((int)value));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-euo2type"></a>

[Українська](UO-Commands-07#entry-api-uo-euo2type) · [Русский](RU-UO-Commands-07#entry-api-uo-euo2type) · [English](EN-UO-Commands-05#entry-api-uo-euo2type) · [Deutsch](DE-UO-Commands-05#entry-api-uo-euo2type) · [Français](FR-UO-Commands-06#entry-api-uo-euo2type) · [Italiano](IT-UO-Commands-05#entry-api-uo-euo2type) · [Español](ES-UO-Commands-05#entry-api-uo-euo2type) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-euo2type) · [日本語](JA-UO-Commands-06#entry-api-uo-euo2type) · [한국어](KO-UO-Commands-06#entry-api-uo-euo2type)

<a name="entry-api-uo-euo2type-uoeuo2type"></a>
## UO.EUO2Type

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-euo2type-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.EUO2Type(object? euo);
```

以 A=0 解碼基數 26 中的 EasyUO 文字表示法。

<a name="entry-api-uo-euo2type-參數"></a>
### 參數

- `euo` — EasyUO 字串/值。字母轉換為大寫；非字母字元將被跳過。

<a name="entry-api-uo-euo2type-傳回值"></a>
### 傳回值

int — 結果 32 位數值；這不是十六進位字串。

<a name="entry-api-uo-euo2type-行為"></a>
### 行為

- 依序計算value=value*26+(字母-A)。 uint 累加器運作時不受檢查，因此溢位會圍繞 32 位元。空字串和沒有字母的字串給出0。不要尋找世界上的任何物體。

<a name="entry-api-uo-euo2type-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-euo2type-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.EUO2Type("B");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-euo2type-1單字母值---直接腳本"></a>
#### 1。單字母值 - 直接腳本

**參數與執行流程：**

- B 編碼數字1。

```csharp
var value = UO.EUO2Type("B");
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-euo2type-2非字母字元---腳本函數"></a>
#### 2。非字母字元 - 腳本函數

**參數與執行流程：**

- 大小寫並不重要；連字符和感嘆號被跳過。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2Type("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="entry-api-uo-euo2type-3空條目---腳本類"></a>
#### 3。空條目 - 腳本類

**參數與執行流程：**

- A 代碼為零；結果並未表示找到了物件。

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
        var value = UO.EUO2Type("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-euo2type-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-euo2type-uoeuo2typeeuo--uoeuo2typeany"></a>
#### `UO.EUO2Type(euo)` — `UO.EUO2Type(Any)`

**參數:** `euo` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-C#helper-ce33b78a55472106).
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](ZH-TW-Runtime-Helpers-7#helper-7e2f3bcc3adc75c3): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-easyobject"></a>

[Українська](UO-Commands-07#entry-api-uo-easyobject) · [Русский](RU-UO-Commands-07#entry-api-uo-easyobject) · [English](EN-UO-Commands-05#entry-api-uo-easyobject) · [Deutsch](DE-UO-Commands-05#entry-api-uo-easyobject) · [Français](FR-UO-Commands-06#entry-api-uo-easyobject) · [Italiano](IT-UO-Commands-05#entry-api-uo-easyobject) · [Español](ES-UO-Commands-05#entry-api-uo-easyobject) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-easyobject) · [日本語](JA-UO-Commands-06#entry-api-uo-easyobject) · [한국어](KO-UO-Commands-06#entry-api-uo-easyobject)

<a name="entry-api-uo-easyobject-uoeasyobject"></a>
## UO.EasyObject

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-easyobject-c-簽章"></a>
### C# 簽章

```csharp
void UO.EasyObject(object? name);
void UO.EasyObject(object? name, object? @object);
```

儲存物件名稱，無需互動式目標查詢。

<a name="entry-api-uo-easyobject-參數"></a>
### 參數

- `name` — 運行時物件條目的名稱，解析為 string。
- `object` - 可選serial/連結。沒有它，GetLastObject 會被保留。

<a name="entry-api-uo-easyobject-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="entry-api-uo-easyobject-行為"></a>
### 行為

- State.Objects.Set 取代名稱條目。單參數形式使用最後使用的物件而不是LastTarget。該分支不會單獨檢查世界上物件的存在。

<a name="entry-api-uo-easyobject-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-easyobject-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.EasyObject");
UO.EasyObject("last-used");
```

<a name="entry-api-uo-easyobject-1儲存最後一個物件---直接腳本"></a>
#### 1。儲存最後一個物件 - 直接腳本

**參數與執行流程：**

- 該名稱被賦予當前的LastObject。

```csharp
UO.EasyObject("last-used");
```

<a name="entry-api-uo-easyobject-2拯救自己腳本功能"></a>
#### 2。拯救自己——腳本功能

**參數與執行流程：**

- 雙參數形式保留了傳遞的serial。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.EasyObject("me", UO.Self());
    return null;
}
```

<a name="entry-api-uo-easyobject-3刪除臨時條目---腳本類"></a>
#### 3。刪除臨時條目 - 腳本類

**參數與執行流程：**

- Forget 僅刪除已儲存的名稱關聯。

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
        UO.EasyObject("temporary", UO.Self());
        UO.Forget("temporary");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-easyobject-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-easyobject-uoeasyobjectname--uoeasyobjectany"></a>
#### `UO.EasyObject(name)` — `UO.EasyObject(Any)`

**參數:** `name` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-D#helper-dd4b65ede3d144f8).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](ZH-TW-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ZH-TW-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](ZH-TW-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "easyobject":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());

                    break;
```

<a name="entry-api-uo-easyobject-uoeasyobjectname-object--uoeasyobjectanyany"></a>
#### `UO.EasyObject(name, object)` — `UO.EasyObject(Any,Any)`

**參數:** `name` (Any), `object` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-D#helper-dd4b65ede3d144f8).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](ZH-TW-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ZH-TW-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](ZH-TW-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "easyobject":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-emoteaction"></a>

[Українська](UO-Commands-07#entry-api-uo-emoteaction) · [Русский](RU-UO-Commands-07#entry-api-uo-emoteaction) · [English](EN-UO-Commands-05#entry-api-uo-emoteaction) · [Deutsch](DE-UO-Commands-06#entry-api-uo-emoteaction) · [Français](FR-UO-Commands-06#entry-api-uo-emoteaction) · [Italiano](IT-UO-Commands-05#entry-api-uo-emoteaction) · [Español](ES-UO-Commands-06#entry-api-uo-emoteaction) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-emoteaction) · [日本語](JA-UO-Commands-06#entry-api-uo-emoteaction) · [한국어](KO-UO-Commands-06#entry-api-uo-emoteaction)

<a name="entry-api-uo-emoteaction-uoemoteaction"></a>
## UO.EmoteAction

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-emoteaction-c-簽章"></a>
### C# 簽章

```csharp
void UO.EmoteAction(object? action);
```

將角色動作/動畫字串名稱傳送到GameActions.EmoteAction。

<a name="entry-api-uo-emoteaction-參數"></a>
### 參數

- `action`－動作名稱，如鞠躬或敬禮；轉換為string。動作辨識由GameActions執行。

<a name="entry-api-uo-emoteaction-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="entry-api-uo-emoteaction-行為"></a>
### 行為

- 這是一個角色動作，而不是把一句話印在雜誌上。該命令不返回伺服器確認，也不等待動畫。

<a name="entry-api-uo-emoteaction-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-emoteaction-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.EmoteAction");
UO.EmoteAction("bow");
```

<a name="entry-api-uo-emoteaction-1弓---直接腳本"></a>
#### 1。弓 - 直接腳本

**參數與執行流程：**

- 動作名稱為弓。

```csharp
UO.EmoteAction("bow");
```

<a name="entry-api-uo-emoteaction-2歡迎--腳本函數"></a>
#### 2。歡迎 — 腳本函數

**參數與執行流程：**

- 動作名稱 salute 已傳遞。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.EmoteAction("salute");
    return null;
}
```

<a name="entry-api-uo-emoteaction-3變數名稱---腳本類"></a>
#### 3。變數名稱 - 腳本類

**參數與執行流程：**

- 傳遞操作字串時不指派物件目標。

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
        var action = "bow";
        UO.EmoteAction(action);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-emoteaction-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-emoteaction-uoemoteactionaction--uoemoteactionany"></a>
#### `UO.EmoteAction(action)` — `UO.EmoteAction(Any)`

**參數:** `action` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-B#helper-b444e90bbe174b77).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmoteAction`](ZH-TW-Runtime-Helpers-5#helper-51064afdc3c824fd): `bridge.EmoteAction(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ZH-TW-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "emoteaction": bridge.EmoteAction(Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-emptycontainer"></a>

[Українська](UO-Commands-07#entry-api-uo-emptycontainer) · [Русский](RU-UO-Commands-07#entry-api-uo-emptycontainer) · [English](EN-UO-Commands-05#entry-api-uo-emptycontainer) · [Deutsch](DE-UO-Commands-06#entry-api-uo-emptycontainer) · [Français](FR-UO-Commands-06#entry-api-uo-emptycontainer) · [Italiano](IT-UO-Commands-06#entry-api-uo-emptycontainer) · [Español](ES-UO-Commands-06#entry-api-uo-emptycontainer) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-emptycontainer) · [日本語](JA-UO-Commands-06#entry-api-uo-emptycontainer) · [한국어](KO-UO-Commands-06#entry-api-uo-emptycontainer)

<a name="entry-api-uo-emptycontainer-uoemptycontainer"></a>
## UO.EmptyContainer

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-emptycontainer-c-簽章"></a>
### C# 簽章

```csharp
int UO.EmptyContainer(object? delay);
int UO.EmptyContainer(object? delay, object? source);
int UO.EmptyContainer(object? delay, object? source, object? destination);
```

將箱子、袋子或屍體的所有直接內容物轉移到指定的容器中。第一個參數始終是延遲（以毫秒為單位）。如果未指定來源，則會出現本機範圍：選擇來源容器。預設目的地是當前角色的背包。

<a name="entry-api-uo-emptycontainer-參數"></a>
### 參數

- `delay` — 第一個必需參數：傳輸之間的延遲，以毫秒為單位。例如 350 - 0,35 秒。使用整數值；負的則減少為0。 GrabDelay 沒有單獨加入此延遲。儲存最後的暫停，以便下一行不會超過最後的請求。
- `source` — 第二個可選參數：來源容器的serial，數字/十六進位字串或已儲存的物件名稱。支援lastobject、lastcontainer、lasttarget、lastcorpse、backpack/my。如果參數缺失或等於0，則會出現十字準線。選擇容器物品或屍體； Esc 取消操作。
- `destination` - 第三個可選參數是serial或目標容器的保存名稱。 backpack/self/my選擇角色的背包。 receiving/catchbag 選擇已安裝的SetCatchBag容器（如果未安裝則選擇背包）。如果 lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus 解析為可存取容器，則它們有效。未知或未設定的別名會產生錯誤。如果不指定該參數，則使用背包； receiving 容器設定不會變更此選擇。目標必須存在並且與來源不同。 Ground/0 在這裡不是有效的目標容器。

<a name="entry-api-uo-emptycontainer-傳回值"></a>
### 傳回值

int：1，如果來源非空且可為每個選取的直接項目傳送傳輸要求； 0 當來源為空、範圍取消、目標不正確、下載逾時或部分/完整傳送失敗時。這是客戶端請求的結果，不保證伺服器確認清空。

<a name="entry-api-uo-emptycontainer-行為"></a>
### 行為

- 精確形式：EmptyContainer（延遲），EmptyContainer（延遲，來源），EmptyContainer（延遲，來源，目的地）。在遊戲聊天中使用標準前綴： ,emptycontainer 350；來自腳本：UO.EmptyContainer(350)。
- 瞄準時，命令等待選擇、取消或緊急停止。客戶端持續更新鏡像和網路。 Esc不發送任何進位，不使用舊對象，並返回0。如果另一個瞄準器取代了此選擇，則該操作也會被取消。
- 如果內容尚未下載，客戶端開啟來源並等待3000毫秒伺服器回應。如果不取得伺服器數據，則無法傳輸對客戶端隱藏的內容。無法訪問/太遠的箱子或伺服器禁令將導致失敗，而不是選擇另一個容器。
- 收到資料後，將建立直接項目清單。每個堆疊都會完整遷移，一次有一個捕獲和重置請求。所附包完全攜帶；不單獨搜尋其內容。稍後新增的新項目不包含在目前清單中。
- 在每次請求之前，都會重新檢查該項目是否仍在原始容器中。您不能將容器嵌套在其本身或其子容器中。如果遊標被其他項目佔據，則該指令不會代表您重置它。
- 遺失的目的地容器不會被背包取代。 1的結果並不表示伺服器已接受所有操作：如有必要，請在更新伺服器後檢查內容。緊急停止會中斷等待；已發送的操作不會回滾。
- 未知的儲存名稱或無效的參數格式會導致 API 錯誤，而不是 0 回傳。將此與有效的 serial 缺失物件區分開來：為此操作傳回 0。

<a name="entry-api-uo-emptycontainer-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-emptycontainer-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.EmptyContainer(350);
UO.Print("EmptyContainer: " + Convert.ToString(result));
```

<a name="entry-api-uo-emptycontainer-1用瞄準器選擇一個箱子或屍體並將其轉移到背包中---直接腳本"></a>
#### 1。用瞄準器選擇一個箱子或屍體並將其轉移到背包中 - 直接腳本

**參數與執行流程：**

- 唯一的參數delay=350指定間隔350毫秒。源遺失，因此出現十字準線。
- 目的地也遺失了：內容物進入角色的背包。選擇容器/屍體本身，而不僅僅是其中的一件物品。
- 發送接收1或0。 0的意思結合了取消、空虛和失敗；另請參閱雜誌以了解詳細資訊。

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-emptycontainer-2從著名的寶箱到沒有瞄準鏡的背包腳本功能"></a>
#### 2。從著名的寶箱到沒有瞄準鏡的背包——腳本功能

**參數與執行流程：**

- 延遲=350；來源是寶箱的真實serial，用你的替換近似的ID。景象沒有出現。
- 第三個參數沒有指定，所以destination=backpack。所有類型的直接物品和整堆物品都包含在結轉中。
- Print 顯示客戶端的提交結果，而不是項目數或伺服器的確認。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var source = "0x40001234";
    var sent = UO.EmptyContainer(350, source);
    UO.Print("Client request result: " + Convert.ToString(sent));
    return null;
}
```

<a name="entry-api-uo-emptycontainer-3兩個選定容器之間---腳本類"></a>
#### 3。兩個選定容器之間 - 腳本類

**參數與執行流程：**

- AddObject 帶一個參數提示您選擇一個物件並儲存其名稱。這兩個選擇是按順序進行的。
- U EmptyContainer delay=350;來源=來源包；目的地=目的地包。第三個參數指定特定的包而不是背包。
- 這些名稱必須引用不同的容器。取消的AddObject去掉了它名字之前的含義，所以舊包包並不是意外使用的。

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
        UO.Print("Select source");
        UO.AddObject("source_bag");
        UO.Print("Select destination");
        UO.AddObject("destination_bag");
        var sent = UO.EmptyContainer(350, "source_bag", "destination_bag");
        UO.Print("Client request result: " + Convert.ToString(sent));
        return null;
    }
}
```

<a name="entry-api-uo-emptycontainer-4從最後打開的容器到給定的箱子---直接腳本"></a>
#### 4。從最後打開的容器到給定的箱子 - 直接腳本

**參數與執行流程：**

- 延遲=500 — 半秒間隔。 source=lastcontainer - 伺服器在此客戶端中開啟的最後一個容器。
- 目的地 - 明確的ID你的胸部；替換範例。 lastcontainer 和 lastobject 有不同的意義：最後打開的容器和最後使用的物件。
- 在開始之前，請確保您打開的最後一個來源是您需要的來源。攜帶不會遞歸地打開其嵌套的袋子。

```csharp
var destination = "0x40005678";
UO.EmptyContainer(500, "lastcontainer", destination);
```

<a name="entry-api-uo-emptycontainer-5目視選擇來源提前指定目的地腳本功能"></a>
#### 5。目視選擇來源，提前指定目的地－腳本功能

**參數與執行流程：**

- 延遲 =350；source=0專門呼叫作用域，同時保留傳遞第三個參數的能力。
- 目的地=存放指向以前保存的箱子。選擇來源後，內容就會傳輸到那裡。
- Esc 返回已發送=0，不換行。如果儲存空間未知或不存在，則不會自動選擇另一個容器。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("storage", "0x40005678");
    var sent = UO.EmptyContainer(350, 0, "storage");
    return null;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-emptycontainer-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-emptycontainer-uoemptycontainerdelay--uoemptycontainerany"></a>
#### `UO.EmptyContainer(delay)` — `UO.EmptyContainer(Any)`

**參數:** `delay` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](ZH-TW-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<a name="entry-api-uo-emptycontainer-uoemptycontainerdelay-source--uoemptycontaineranyany"></a>
#### `UO.EmptyContainer(delay, source)` — `UO.EmptyContainer(Any,Any)`

**參數:** `delay` (Any), `source` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](ZH-TW-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<a name="entry-api-uo-emptycontainer-uoemptycontainerdelay-source-destination--uoemptycontaineranyanyany"></a>
#### `UO.EmptyContainer(delay, source, destination)` — `UO.EmptyContainer(Any,Any,Any)`

**參數:** `delay` (Any), `source` (Any), `destination` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](ZH-TW-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-energyresist"></a>

[Українська](UO-Commands-07#entry-api-uo-energyresist) · [Русский](RU-UO-Commands-07#entry-api-uo-energyresist) · [English](EN-UO-Commands-05#entry-api-uo-energyresist) · [Deutsch](DE-UO-Commands-06#entry-api-uo-energyresist) · [Français](FR-UO-Commands-06#entry-api-uo-energyresist) · [Italiano](IT-UO-Commands-06#entry-api-uo-energyresist) · [Español](ES-UO-Commands-06#entry-api-uo-energyresist) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-energyresist) · [日本語](JA-UO-Commands-06#entry-api-uo-energyresist) · [한국어](KO-UO-Commands-06#entry-api-uo-energyresist)

<a name="entry-api-uo-energyresist-uoenergyresist"></a>
## UO.EnergyResist

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-energyresist-c-簽章"></a>
### C# 簽章

```csharp
int UO.EnergyResist();
```

讀取目前角色的阻力場：能量。

<a name="entry-api-uo-energyresist-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-energyresist-傳回值"></a>
### 傳回值

int 是簽章狀態值，客戶端模型中的 -32768..32767。負值被保留。 0可以是真正的抵抗，缺乏數據或失踪/被毀壞的玩家；對於未知選擇器，GetResist 還給出 0。這不是bool、ID、技能或阻力極限。 1表示一分，不是成功。

<a name="entry-api-uo-energyresist-行為"></a>
### 行為

- 此指令不帶參數。使用上面的確切簽名。
- 如果目前Player存在且尚未被銷毀，則在遊戲執行緒上讀取需要Player.EnergyResistance；否則0。設備不排序，獎金不重新計算，狀態不要求，並且沒有等待更新。存在的鬼魂不等於被摧毀的玩家。
- 元素場有擴展 CharacterStatus (0x11)、type >= 4。該命令本身不檢查伺服器紀元。沒有這些欄位的 Compact/old 狀態會離開先前的快取；新玩家原本是0。抗毒不是Poisoned標誌；這也不是抵抗法術的技能。
- CharacterStatus在更改名字、健康狀況和自身特徵之前檢查所需的身體，然後將每個抵抗詞翻譯成帶符號的Int16。修剪後的強制主體不會改變先前的資料。可選尾部type6保留相同的規則；電阻指令不會從中讀取最大限制。
- 每次呼叫都會重新讀取本地資料。變數儲存快照；各個讀取可能會收到不同的伺服器更新。非零結果不會測試連線。零可以是一個值，也可以沒有資料。
- 這些函式負責註冊 API，不會在每次命令呼叫時重新執行。 C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-energyresist-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-energyresist-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.EnergyResist();
UO.Print("EnergyResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-energyresist-1列印已儲存的值---直接腳本"></a>
#### 1。列印已儲存的值 - 直接腳本

**參數與執行流程：**

- value 儲存一次呼叫的結果。 Convert.ToString 格式化日誌的數字。沒有任何爭論：你可以讀懂自己的個性。

```csharp
var value = UO.EnergyResist();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-energyresist-2比較兩個圖像---腳本函數"></a>
#### 2。比較兩個圖像 - 腳本函數

**參數與執行流程：**

- 前後有UO.Wait(500)毫秒；差異可以是負數。可能會錯過臨時更新。暫停指的是範例，而不是延遲API。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.EnergyResist();
    await Delay(500);
    var after = UO.EnergyResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-energyresist-3完整的最小電阻測試功能-腳本類"></a>
#### 3。完整的最小電阻測試功能-腳本類

**參數與執行流程：**

- 最小值 =50 是要求的範例，而不是客戶端限制。 ResistanceAtLeast 拒絕遺失的玩家，讀取一個值並回傳 bool: true 或 false 如果值 >= 最小值。电阻本身不是bool。該函數的完整聲明如下。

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.EnergyResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-energyresist-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-energyresist-uoenergyresist--uoenergyresist"></a>
#### `UO.EnergyResist()` — `UO.EnergyResist()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-E#helper-eb80d9c1ba6cced9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](ZH-TW-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "energyresist": return new InjectionValue(bridge.EnergyResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equip"></a>

[Українська](UO-Commands-07#entry-api-uo-equip) · [Русский](RU-UO-Commands-07#entry-api-uo-equip) · [English](EN-UO-Commands-05#entry-api-uo-equip) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equip) · [Français](FR-UO-Commands-06#entry-api-uo-equip) · [Italiano](IT-UO-Commands-06#entry-api-uo-equip) · [Español](ES-UO-Commands-06#entry-api-uo-equip) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equip) · [日本語](JA-UO-Commands-06#entry-api-uo-equip) · [한국어](KO-UO-Commands-06#entry-api-uo-equip)

<a name="entry-api-uo-equip-uoequip"></a>
## UO.Equip

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-equip-c-簽章"></a>
### C# 簽章

```csharp
int UO.Equip(object? layer, object? id);
```

將所選項目裝備到角色的指定層。

<a name="entry-api-uo-equip-參數"></a>
### 參數

- `layer` - 層數，例如 1 - 右手，2 - 左手。 Equip和Unequip也接受圖層名稱，例如「Rhand」。 WearItem 使用數字層。該層必須與物品的可穿戴層相符；它不是graphic，也不是ID。
- 載入的特定事物的`id` - ID：整數、十六進位字串、「lasttarget」或名稱AddObject。這不是type。例如0x0F5E先尋找graphic的劍並透過ID得到它。
- 載入的特定事物的`ObjID` - ID：整數、十六進位字串、「lasttarget」或名稱AddObject。這不是type。例如0x0F5E先尋找graphic的劍並透過ID得到它。

<a name="entry-api-uo-equip-傳回值"></a>
### 傳回值

數字標誌int：1（滿足條件）- 接受本地操作，0（不滿足條件）- 拒絕。這不是伺服器確認，不是ID，也不是數量。稍後伺服器可能會發生故障；接聽後檢查實際設備。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="entry-api-uo-equip-行為"></a>
### 行為

- 需要裝載物品並徒手拖曳。取下后，需要实际背包self：不使用备用背包GrabBag。未知、損壞和不合適的物品將被拒絕。其他人的物品無法透過UnequipItems移除。集合不是原子事務。
- EquipItems/UnequipItems 在接受操作之後、下一個元素之前應用DressSpeed； Disarm/Undress - 在每個佔用層之後。當提款被接受時，提款仍遵守DropDelay。其他運行時的相同設定不變；加速不會超越伺服器限制。
- 不正確的呼叫形式、未知的圖層名稱或不可轉換為數字的值可能會導致腳本錯誤，而不是0。設備快照僅包含已經載入的資料。在助手中，ChangeAndConfirm層=1是右手：對於另一件事，通過它的真實層。
- [UO.EquipItems](ZH-TW-UO-Commands-05#entry-api-uo-equipitems) · [UO.UnequipItems](ZH-TW-UO-Commands-22#entry-api-uo-unequipitems) · [UO.DressSpeed](ZH-TW-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](ZH-TW-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](ZH-TW-UO-Commands-18#entry-api-uo-objatlayerex)

<a name="entry-api-uo-equip-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-equip-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

```csharp
int item = UO.LastTarget();
if (item != 0)
    UO.Print("Accepted flag: " + UO.Equip(1, item));
```

<a name="entry-api-uo-equip-1-equip---一個選定的項目或圖層---直接腳本"></a>
#### 1。 Equip - 一個選定的項目或圖層 - 直接腳本

**參數與執行流程：**

- 首先，在遊戲中選擇適當的項目：lasttarget - 它的ID。在Equip/WearItem範例中，1層需要副手武器。 Unequip(1) 移除右手； Disarm/Undress 使用自己的固定圖層。拒绝后不会自动重播。

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.Equip(1, item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equip-2-equip---兩個項目並保存id---腳本功能"></a>
#### 2。 Equip - 兩個項目並保存ID - 腳本功能

**參數與執行流程：**

- 裝備方面，0x0F5E是劍的例子，0x1B76是盾的例子。 FindType在背包裝載的物品中尋找它們，ASC轉換返回的十六進制-ID。為了刪除，讀取自己的目前層。如果所需的項目不可用，則腳本結束。陣列儲存兩個ID；每個項目都被完全轉移。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = Asc(UO.FindType(0x0F5E, -1, "backpack"), 0);
    var second = Asc(UO.FindType(0x1B76, -1, "backpack"), 0);
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    var firstOk = UO.Equip(1, first);
    var secondOk = UO.Equip(2, second);
    return firstOk != 0 && secondOk != 0;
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

<a name="entry-api-uo-equip-3-equip---功能齊全等待有限---腳本類"></a>
#### 3。 Equip - 功能齊全，等待有限 - 腳本類

**參數與執行流程：**

- ChangeAndConfirm 執行一次指令。然後檢查實際狀態最多20次，暫停100毫秒。 1 - 檢查看到預期狀態，0 - 失敗或過期等待。這是我們的助手的結果，而不是新的內建指令。呼叫操作本身也可能需要時間。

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
        var item = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(item == 0))
        {
            return 0;
        }

        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (!(Truth(UO.Equip(layer, item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == item))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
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
<a name="entry-api-uo-equip-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-equip-uoequiplayer-id--uoequipanyany"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(Any,Any)`

**參數:** `layer` (Any/String), `id` (Any/Integer/String)

**結果:** `int` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-D#helper-de65dd14de7e6575).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](ZH-TW-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](ZH-TW-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(Arg(0), Arg(1))`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "equip":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Equip(Text(0), Arg(1)) : bridge.Equip(Arg(0), Arg(1)));
```

<a name="entry-api-uo-equip-uoequiplayer-id--uoequipstringinteger"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(String,Integer)`

**參數:** `layer` (Any/String), `id` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](ZH-TW-Runtime-Helpers-9#helper-9d5e9b97e85974f0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](ZH-TW-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(ConvertLayer(layer), id)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](ZH-TW-Runtime-Helpers-6#helper-690790caec713dac): `ConvertLayer(layer)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, int id) => bridge.Equip(ConvertLayer(layer), id);
```

<a name="entry-api-uo-equip-uoequiplayer-id--uoequipstringstring"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(String,String)`

**參數:** `layer` (Any/String), `id` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](ZH-TW-Runtime-Helpers-F#helper-fc00d50d9cab870e).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](ZH-TW-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(layer, GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, string id) => Equip(layer, GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipdressset"></a>

[Українська](UO-Commands-07#entry-api-uo-equipdressset) · [Русский](RU-UO-Commands-07#entry-api-uo-equipdressset) · [English](EN-UO-Commands-05#entry-api-uo-equipdressset) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipdressset) · [Français](FR-UO-Commands-06#entry-api-uo-equipdressset) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipdressset) · [Español](ES-UO-Commands-06#entry-api-uo-equipdressset) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipdressset) · [日本語](JA-UO-Commands-06#entry-api-uo-equipdressset) · [한국어](KO-UO-Commands-06#entry-api-uo-equipdressset)

<a name="entry-api-uo-equipdressset-uoequipdressset"></a>
## UO.EquipDressSet

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-equipdressset-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.EquipDressSet();
```

備用名稱DressSavedSet：恢復同一套未命名的衣服。

<a name="entry-api-uo-equipdressset-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-equipdressset-傳回值"></a>
### 傳回值

事實上，數字標誌int：1（滿足條件）-所有必要的請求都被本地接受或必要的層已經匹配； 0（未滿足條件）- 未撥號、未連接或至少一個請求被拒絕。註冊object？允許這個int。這不是ID、穿戴的物品數量或服務器確認。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="entry-api-uo-equipdressset-行為"></a>
### 行為

- 服裝：層數3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24。武器：僅限1和2。頭髮、鬍鬚、背包、動物和銀行不包含在這些套裝中。
- 具體的serial已經加載的東西都記錄在自己的層中。再次儲存相同的名稱會取代該條目。空層也有意義：當恢復時，相應的佔用層將被釋放到自己的背包中。因此，已儲存的完全空集會從其圖層中刪除內容。
- 此集合儲存在運行時狀態中。呼叫本身不會建立文件，也不保證該集將被傳輸到另一個設定檔或新的運行時。首先，將所需的集合儲存為其使用狀態。載入/保存客戶端的一般狀態是一個單獨的機制。
- 目前和已儲存的 ID 之間的精確匹配將被跳過，而不會再次使用/引發。遺失的物品不會被類似的 type 取代。一項操作的失敗並不影響成功的操作，也不影響其他操作的嘗試；沒有自動回滾。需要連接和載入的東西。拆下後，就使用了真正的背包。
- UO.Set("equipfordress", 0)選擇使用該物品的請求（初始模式）；非零值 - 拾取/裝備。在兩種模式下都會檢查所需的耐磨層。已經穿戴過的物品無法透過重複使用來更換。 DressSpeed在接受請求後有效，提款另外尊重DropDelay。
- 即使失敗，Dress 和 Arm 也會傳回 null。請求已被接受的訊息並不表示伺服器已確認。對於依賴穿著的連續性，請以有限的期望檢查實際層數。
- [UO.SetDress](ZH-TW-UO-Commands-20#entry-api-uo-setdress) · [UO.Dress](ZH-TW-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](ZH-TW-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](ZH-TW-UO-Commands-20#entry-api-uo-setarm) · [UO.Arm](ZH-TW-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](ZH-TW-UO-Commands-05#entry-api-uo-dressspeed)

<a name="entry-api-uo-equipdressset-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-equipdressset-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.EquipDressSet();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-equipdressset-1直接使用-直接腳本"></a>
#### 1。直接使用-直接腳本

**參數與執行流程：**

- 所需的集必須提前保存在相同的運行時狀態。不要在每次恢復之前呼叫 SetDress/SetArm：這會用目前專案覆蓋目標。

```csharp
return UO.EquipDressSet();
```

<a name="entry-api-uo-equipdressset-2名稱和查詢模式---腳本功能"></a>
#### 2。名稱和查詢模式 - 腳本功能

**參數與執行流程：**

- 非零裝備選擇拾取/裝備； 350 — 毫秒DressSpeed。這些設定在範例結束後仍保留在執行時。脫下和穿上由服務生決定。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    return UO.EquipDressSet();
    return null;
}
```

<a name="entry-api-uo-equipdressset-3完整的幫助程序腳本---腳本類"></a>
#### 3。完整的幫助程序腳本 - 腳本類

**參數與執行流程：**

- lasttarget — ID 應該包含在先前儲存的集合中的內容。控制層3表示鞋子，1表示右手。 AwaitSlot 透過 100 毫秒暫停進行 20 檢查，且不重複此指令。這僅確認所選項目，而不是整個集合。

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        if (!(Truth(UO.EquipDressSet())))
        {
            return 0;
        }

        return AwaitSlot(3, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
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
<a name="entry-api-uo-equipdressset-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-equipdressset-uoequipdressset--uoequipdressset"></a>
#### `UO.EquipDressSet()` — `UO.EquipDressSet()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-2#helper-2cda8d429a6a3bed).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](ZH-TW-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "dresssavedset":

                case "equipdressset": return new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipitems"></a>

[Українська](UO-Commands-07#entry-api-uo-equipitems) · [Русский](RU-UO-Commands-07#entry-api-uo-equipitems) · [English](EN-UO-Commands-05#entry-api-uo-equipitems) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipitems) · [Français](FR-UO-Commands-06#entry-api-uo-equipitems) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipitems) · [Español](ES-UO-Commands-06#entry-api-uo-equipitems) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipitems) · [日本語](JA-UO-Commands-06#entry-api-uo-equipitems) · [한국어](KO-UO-Commands-06#entry-api-uo-equipitems)

<a name="entry-api-uo-equipitems-uoequipitems"></a>
## UO.EquipItems

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-equipitems-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.EquipItems(object? items);
```

裝備一個物品或一組物品。每個物品的層數由其可穿戴數據決定，因此該物品可以從背包中攜帶。

<a name="entry-api-uo-equipitems-參數"></a>
### 參數

- `items` - 必需的ID 或項目陣列ID。數組元素是數字或數字十六進位字串。單一參數也接受“lasttarget”/名稱AddObject。對於數組，對索引 0 和 1 處的兩個元素使用變數宣告 items[1]。事物被傳輸，不是層數，也不是type。

<a name="entry-api-uo-equipitems-傳回值"></a>
### 傳回值

數字標誌int：1（滿足條件）- 接受本地操作，0（不滿足條件）- 拒絕。這不是伺服器確認，不是ID，也不是數量。稍後伺服器可能會發生故障；接聽後檢查實際設備。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="entry-api-uo-equipitems-行為"></a>
### 行為

- 需要裝載物品並徒手拖曳。取下后，需要实际背包self：不使用备用背包GrabBag。未知、損壞和不合適的物品將被拒絕。其他人的物品無法透過UnequipItems移除。集合不是原子事務。
- EquipItems/UnequipItems 在接受操作之後、下一個元素之前應用DressSpeed； Disarm/Undress - 在每個佔用層之後。當提款被接受時，提款仍遵守DropDelay。其他運行時的相同設定不變；加速不會超越伺服器限制。
- 不正確的呼叫形式、未知的圖層名稱或不可轉換為數字的值可能會導致腳本錯誤，而不是0。設備快照僅包含已經載入的資料。在助手中，ChangeAndConfirm層=1是右手：對於另一件事，通過它的真實層。
- 對於數組，1表示接受所有列出的操作；如果拒絕，0將被退回。剩餘的元素仍然被處理，沒有回滾。空數組會產生 1 且不執行任何操作。當所需層已為空時，Disarm/Undress也給出1；部分失敗給出0。
- [UO.EquipItems](ZH-TW-UO-Commands-05#entry-api-uo-equipitems) · [UO.UnequipItems](ZH-TW-UO-Commands-22#entry-api-uo-unequipitems) · [UO.DressSpeed](ZH-TW-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](ZH-TW-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](ZH-TW-UO-Commands-18#entry-api-uo-objatlayerex)

<a name="entry-api-uo-equipitems-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-equipitems-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.EquipItems(UO.LastTarget());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-equipitems-1-equipitems---一個選定的項目或圖層---直接腳本"></a>
#### 1。 EquipItems - 一個選定的項目或圖層 - 直接腳本

**參數與執行流程：**

- 首先，在遊戲中選擇適當的項目：lasttarget - 它的ID。在Equip/WearItem範例中，1層需要副手武器。 Unequip(1) 移除右手； Disarm/Undress 使用自己的固定圖層。拒绝后不会自动重播。

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.EquipItems(item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equipitems-2-equipitems---兩個項目並儲存-id---腳本函數"></a>
#### 2。 EquipItems - 兩個項目並儲存 ID - 腳本函數

**參數與執行流程：**

- 裝備方面，0x0F5E是劍的例子，0x1B76是盾的例子。 FindType在背包裝載的物品中尋找它們，ASC轉換返回的十六進制-ID。為了刪除，讀取自己的目前層。如果所需的項目不可用，則腳本結束。陣列儲存兩個ID；每個項目都被完全轉移。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = Asc(UO.FindType(0x0F5E, -1, "backpack"), 0);
    var second = Asc(UO.FindType(0x1B76, -1, "backpack"), 0);
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    dynamic[] items = new dynamic[checked((int)(1) + 1)];
    items[0] = first;
    items[1] = second;
    return UO.EquipItems(items);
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

<a name="entry-api-uo-equipitems-3-equipitems---功能齊全等待有限---腳本類"></a>
#### 3。 EquipItems - 功能齊全，等待有限 - 腳本類

**參數與執行流程：**

- ChangeAndConfirm 執行一次指令。然後檢查實際狀態最多20次，暫停100毫秒。 1 - 檢查看到預期狀態，0 - 失敗或過期等待。這是我們的助手的結果，而不是新的內建指令。呼叫操作本身也可能需要時間。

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
        var item = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(item == 0))
        {
            return 0;
        }

        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (!(Truth(UO.EquipItems(item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == item))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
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
<a name="entry-api-uo-equipitems-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-equipitems-uoequipitemsitems--uoequipitemsany"></a>
#### `UO.EquipItems(items)` — `UO.EquipItems(Any)`

**參數:** `items` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-6#helper-6abed0424b1dcdf9).
- [`InjectionScript.Runtime.InjectionApiUO.ChangeEquipmentItems`](ZH-TW-Runtime-Helpers-5#helper-5f5c00389279fed9): `ChangeEquipmentItems(ArrayArg(0), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](ZH-TW-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "equipitems":

                    return new InjectionValue(ChangeEquipmentItems(ArrayArg(0), true));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equiplastweapon"></a>

[Українська](UO-Commands-07#entry-api-uo-equiplastweapon) · [Русский](RU-UO-Commands-07#entry-api-uo-equiplastweapon) · [English](EN-UO-Commands-05#entry-api-uo-equiplastweapon) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equiplastweapon) · [Français](FR-UO-Commands-06#entry-api-uo-equiplastweapon) · [Italiano](IT-UO-Commands-06#entry-api-uo-equiplastweapon) · [Español](ES-UO-Commands-06#entry-api-uo-equiplastweapon) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equiplastweapon) · [日本語](JA-UO-Commands-06#entry-api-uo-equiplastweapon) · [한국어](KO-UO-Commands-06#entry-api-uo-equiplastweapon)

<a name="entry-api-uo-equiplastweapon-uoequiplastweapon"></a>
## UO.EquipLastWeapon

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-equiplastweapon-c-簽章"></a>
### C# 簽章

```csharp
void UO.EquipLastWeapon();
```

請求重新裝備上次保存的右手和左手物品。

<a name="entry-api-uo-equiplastweapon-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-equiplastweapon-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="entry-api-uo-equiplastweapon-行為"></a>
### 行為

- 橋存儲 _lastRightHand 和 _lastLeftHand。傳輸非零右serialEquip(OneHanded)，非零左Equip(TwoHanded)。空條目將被跳過。這是兩個可能的請求，而不是伺服器確認的原子恢復。

<a name="entry-api-uo-equiplastweapon-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-equiplastweapon-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.EquipLastWeapon");
UO.EquipLastWeapon();
```

<a name="entry-api-uo-equiplastweapon-1恢復武器-直接腳本"></a>
#### 1。恢復武器-直接腳本

**參數與執行流程：**

- 僅使用保存的橋serial手。

```csharp
UO.EquipLastWeapon();
```

<a name="entry-api-uo-equiplastweapon-2如果有連接-腳本函數"></a>
#### 2。如果有連接-腳本函數

**參數與執行流程：**

- 連線測試在發送請求之前執行。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.EquipLastWeapon();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equiplastweapon-3恢復過程---腳本類"></a>
#### 3。恢復過程 - 腳本類

**參數與執行流程：**

- 完全宣布的幫助者可以使一隻手恢復。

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
        RestoreWeapons();
        return null;
    }

    void RestoreWeapons()
    {
        UO.EquipLastWeapon();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equiplastweapon-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-equiplastweapon-uoequiplastweapon--uoequiplastweapon"></a>
#### `UO.EquipLastWeapon()` — `UO.EquipLastWeapon()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-D#helper-defb9d7b84fbdaf5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EquipLastWeapon`](ZH-TW-Runtime-Helpers-2#helper-21164259d1e26d57): `bridge.EquipLastWeapon()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipt"></a>

[Українська](UO-Commands-07#entry-api-uo-equipt) · [Русский](RU-UO-Commands-07#entry-api-uo-equipt) · [English](EN-UO-Commands-05#entry-api-uo-equipt) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipt) · [Français](FR-UO-Commands-06#entry-api-uo-equipt) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipt) · [Español](ES-UO-Commands-06#entry-api-uo-equipt) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipt) · [日本語](JA-UO-Commands-06#entry-api-uo-equipt) · [한국어](KO-UO-Commands-06#entry-api-uo-equipt)

<a name="entry-api-uo-equipt-uoequipt"></a>
## UO.EquipT

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-equipt-c-簽章"></a>
### C# 簽章

```csharp
void UO.EquipT(object? layer, object? @type);
int UO.Equipt(object? layer, object? @type);
```

<a name="entry-api-uo-equipt-參數"></a>
### 參數

- `layer`——設備層。線「Rhand」是右手（1），「Lhand」是左手（2）；數字也是可以接受的。所有可識別的名稱都列在圖層表中。字串“1”不會替換數字1：未知的字串名稱會導致錯誤。選擇事物本身的實際層：此指令不會變更其有效槽。
- `type` - 一個 graphic 物品，例如 0x0F51 - 一把匕首。它不是特定事物的serial，也不是身體mobile的graphic。數字或數字十六進位字串。不指定顏色：搜尋任意hue；遞歸搜尋包括背包中已載入的子容器。 -1/0xFFFF，因為這裡的通配符搜尋對於選擇武器幾乎沒有用：將採取第一個可能與圖層不匹配的東西。

<a name="entry-api-uo-equipt-傳回值"></a>
### 傳回值

void：此C#形式不傳回值。不要將其呼叫分配給變量，也不要在 if 中使用它。若要測試是否接受兩個整數參數的請求，請使用 UO.Equipt。在這兩種情況下，請在伺服器通過ObjAtLayer和GetType回應後檢查實際設備。

<a name="entry-api-uo-equipt-行為"></a>
### 行為

- 兩個參數都是必需的。首先FindType尋找背包中的物品，然後Equip檢查其是否合適。搜尋更新整體結果FindItem/FindCount/GetFoundItems。如果有多個符合項，則選擇第一個適合搜尋的項目；品質、hue 或名稱沒有單獨的選擇。
- 客戶端檢查可穿戴標誌、物品的實際層（1..29）以及提起它的能力。必須加載該項目。伺服器另外決定是否允許佩戴；接受的本地請求並不證明成功。
- 如果缺少某個項目，void 表單將顯示訊息「未找到項目」；數字形式回傳0。若您需要依顏色/serial選擇特定項目，請單獨使用FindType和Equip。 [UO.Equip](ZH-TW-UO-Commands-05#entry-api-uo-equip) 取得找到的項目的 ID。
- 在等待回應時，請勿同時開始另一個項目傳輸。檢查圖層變化而不是無休止地重複操作。

<a name="entry-api-uo-equipt-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-equipt-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.EquipT");
UO.EquipT("Rhand", 0x0F51);
```

<a name="entry-api-uo-equipt-1透過字串圖層名稱裝備匕首---直接腳本"></a>
#### 1。透過字串圖層名稱裝備匕首 - 直接腳本

**參數與執行流程：**

- 右手線選擇右手圖層。匕首必须放在装满物品的背包中才能拿到。任何顏色；參數的數量始終是兩個。

```csharp
if (Truth(UO.Connected()))
{
    UO.EquipT("Rhand", 0x0F51);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equipt-2處理數字表單失敗---腳本函數"></a>
#### 2。處理數字表單失敗 - 腳本函數

**參數與執行流程：**

- 1 - 層，0x0F51 - type。字串C#形式EquipT回傳void；請求的接受不能透過其結果來驗證。 300 ms - 例如短暫等待；之後沒有任何東西並不能證明伺服器確實故障。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EquipT("Rhand", 0x0F51);
    await Delay(300);
    var worn = UO.ObjAtLayer(1);
    if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
    {
        UO.AddObject("equipped_dagger", worn);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equipt-3功能齊全穿上等待想要的type-場景類"></a>
#### 3。功能齊全：穿上等待想要的type-場景類

**參數與執行流程：**

- timeoutMs=2000 指定最長等待時間（以毫秒為單位）。每50毫秒檢查一次不會發送重新裝備。這個自訂函數的true表示客戶端已經在圖層上看到了想要的type；這是比傳回的 Equipt 請求接受更強的檢查。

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
        if (Truth(UO.Connected()) && !(Truth(await EnsureDagger(2000))))
        {
            UO.Print("Dagger was not confirmed within the timeout");
        }

        return null;
    }

    async Task<dynamic> EnsureDagger(dynamic timeoutMs)
    {
        var worn = UO.ObjAtLayer(1);
        if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
        {
            return true;
        }

        UO.EquipT("Rhand", 0x0F51);
        var started = Now();
        while (Truth(Now() - started < timeoutMs))
        {
            await Delay(50);
            worn = UO.ObjAtLayer(1);
            if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
            {
                return true;
            }
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equipt-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-equipt-uoequiptlayer-type--uoequiptanyany"></a>
#### `UO.EquipT(layer, type)` — `UO.EquipT(Any,Any)`

**參數:** `layer` (Any), `type` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.EquipT`](ZH-TW-Runtime-Helpers-1#helper-13b8a975b4fcde7d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](ZH-TW-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), -1, bridge.Backpack, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ZH-TW-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No item found.")`.
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](ZH-TW-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(layer.String, obj)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](ZH-TW-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(NumberConversions.ToInt(layer), obj)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(layer)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](ZH-TW-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void EquipT(InjectionValue layer, InjectionValue type)

        {

            var obj = bridge.FindType(ResolveType(type), -1, bridge.Backpack, -1, true);

            if (obj == 0)

            {

                SystemMessage("No item found.");

                return;

            }



            if (layer.Kind == InjectionValueKind.String)

                Equip(layer.String, obj);

            else

                bridge.Equip(NumberConversions.ToInt(layer), obj);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipt-integer"></a>

[Українська](UO-Commands-07#entry-api-uo-equipt-integer) · [Русский](RU-UO-Commands-07#entry-api-uo-equipt-integer) · [English](EN-UO-Commands-05#entry-api-uo-equipt-integer) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipt-integer) · [Français](FR-UO-Commands-06#entry-api-uo-equipt-integer) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipt-integer) · [Español](ES-UO-Commands-06#entry-api-uo-equipt-integer) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipt-integer) · [日本語](JA-UO-Commands-06#entry-api-uo-equipt-integer) · [한국어](KO-UO-Commands-06#entry-api-uo-equipt-integer)

<a name="entry-api-uo-equipt-integer-uoequipt"></a>
## UO.Equipt

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-equipt-integer-c-簽章"></a>
### C# 簽章

```csharp
int UO.Equipt(object? layer, object? @type);
```

<a name="entry-api-uo-equipt-integer-參數"></a>
### 參數

- `layer`/layer - 設備層的整數。右手 - 1，左手 - 2。選擇一個真實的物品槽。
- `type` / type - 一個物品的整個graphic，例如匕首的0x0F51。這不是serial。在背包和嵌套容器的裝載內容中搜尋任何hue。

<a name="entry-api-uo-equipt-integer-傳回值"></a>
### 傳回值

如果客戶接受服裝請求，則此C#表格返回int：1，否則返回0。傳遞兩個整數（層數和graphic）；字串值選擇不同的運行時合約，不適合這種形式。呼叫不會等待伺服器確認。對於字串圖層名稱，請使用 [UO.EquipT](ZH-TW-UO-Commands-05#entry-api-uo-equipt)，它傳回 void。

<a name="entry-api-uo-equipt-integer-行為"></a>
### 行為

- 兩個參數都是必需的。首先FindType尋找背包中的物品，然後Equip檢查其是否合適。搜尋更新整體結果FindItem/FindCount/GetFoundItems。如果有多個符合項，則選擇第一個適合搜尋的項目；品質、hue 或名稱沒有單獨的選擇。
- 客戶端檢查可穿戴標誌、物品的實際層（1..29）以及提起它的能力。必須加載該項目。伺服器另外決定是否允許佩戴；接受的本地請求並不證明成功。
- 如果缺少某個項目，null 表單將顯示訊息「未找到項目」；數字形式回傳0。若您需要依顏色/serial選擇特定項目，請單獨使用FindType和Equip。 [UO.Equip](ZH-TW-UO-Commands-05#entry-api-uo-equip) 取得找到的項目的 ID。
- 在等待回應時，請勿同時開始另一個項目傳輸。檢查圖層變化而不是無休止地重複操作。

<a name="entry-api-uo-equipt-integer-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-equipt-integer-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Equipt(1, 0x0F51);
UO.Print("Equipt: " + Convert.ToString(result));
```

<a name="entry-api-uo-equipt-integer-1透過graphic請求匕首裝備---直接腳本"></a>
#### 1。透過graphic請求匕首裝備 - 直接腳本

**參數與執行流程：**

- 兩個參數都是整數：匕首的層1和graphic。值1確認請求被客戶端而非伺服器接受。

```csharp
int accepted = UO.Equipt(1, 0x0F51);
UO.Print(accepted != 0 ? "Equip request accepted locally" : "Equip request not accepted");
```

<a name="entry-api-uo-equipt-integer-2請求後檢查插槽---腳本函數"></a>
#### 2。請求後檢查插槽 - 腳本函數

**參數與執行流程：**

- 等待並不能取代檢查：讀取層上的實際內容。該腳本不會無休止地重複傳輸。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int accepted = UO.Equipt(1, 0x0F51);
    if (accepted == 0)
        return false;
    await WaitAsync(300);
    int worn = UO.ObjAtLayer(1);
    return worn != 0 && UO.GetType(worn) == 0x0F51;
    return null;
}
```

<a name="entry-api-uo-equipt-integer-3僅在所需物品沒有時才佩戴---場景類"></a>
#### 3。僅在所需物品沒有時才佩戴 - 場景類

**參數與執行流程：**

- 首先檢查目前設備；一次請求後，驗證嘗試次數僅限二十次。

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
        return await EnsureDagger();
        return null;
    }

    async Task<bool> EnsureDagger()
    {
        int current = UO.ObjAtLayer(1);
        if (current != 0 && UO.GetType(current) == 0x0F51)
            return true;
        if (UO.Equipt(1, 0x0F51) == 0)
            return false;
        for (int attempt = 0; attempt < 20; attempt++)
        {
            await WaitAsync(100);
            current = UO.ObjAtLayer(1);
            if (current != 0 && UO.GetType(current) == 0x0F51)
                return true;
        }

        return false;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equipt-integer-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-equipt-integer-uoequiptlayer-type--uoequiptintegerinteger"></a>
#### `UO.Equipt(layer, type)` — `UO.Equipt(Integer,Integer)`

**參數:** `layer` (Integer), `type` (Integer)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Equipt`](ZH-TW-Runtime-Helpers-1#helper-1f0eda73e8f5ca13).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](ZH-TW-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(type, -1, bridge.Backpack, -1, true)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](ZH-TW-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(layer, item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](ZH-TW-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Equipt(int layer, int type)

        {

            int item = bridge.FindType(type, -1, bridge.Backpack, -1, true);

            return item == 0 ? 0 : bridge.Equip(layer, item);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-exec"></a>

[Українська](UO-Commands-07#entry-api-uo-exec) · [Русский](RU-UO-Commands-07#entry-api-uo-exec) · [English](EN-UO-Commands-06#entry-api-uo-exec) · [Deutsch](DE-UO-Commands-06#entry-api-uo-exec) · [Français](FR-UO-Commands-06#entry-api-uo-exec) · [Italiano](IT-UO-Commands-06#entry-api-uo-exec) · [Español](ES-UO-Commands-06#entry-api-uo-exec) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-exec) · [日本語](JA-UO-Commands-06#entry-api-uo-exec) · [한국어](KO-UO-Commands-06#entry-api-uo-exec)

<a name="entry-api-uo-exec-uoexec"></a>
## UO.Exec

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-exec-c-簽章"></a>
### C# 簽章

```csharp
void UO.Exec(object? parameters);
```

執行文字遊戲指令或執行註冊的 C# 委託或載入的 C# 檔案。

<a name="entry-api-uo-exec-參數"></a>
### 參數

- `parameters` - 指令字串：例如「useskill Hiding」、「exec Worker 42」或「exec Child.csx::Main '北門'42」。字串內的表達式 C#（如 2+3）不會自動求值。

<a name="entry-api-uo-exec-傳回值"></a>
### 傳回值

void：沒有結果。返回控制權並不意味著伺服器啟動或確認遊戲操作的結束。

<a name="entry-api-uo-exec-行為"></a>
### 行為

`UO.FunRunning(name) == 0` 也可能在提出取消要求後立即出現，並不表示上一個 callback 的 `finally` 區塊已結束。在上一個工作實際結束前，同一個本地名稱的另一個 `CallSub` 或 `Exec` 會被略過。

- 首先檢查本地註冊表RegisterRoutine。支援“Name args”、“exec Name args”和“_exec Name args”。委託接收string[]：參數42保留字串“42”，“00123”保留前導零。單引號或雙引號將參數與空格連接起來； '' 指定一個空字串。未閉合的引用會導致錯誤。在這條路線中，反斜線按字面意思保留；不要在預先編寫的命令文本中使用 C# 轉義語法。
- 本地委託異步運行。要等待它完成，請使用FunRunning和WaitAsync。重新啟動活動名稱不會建立副本，也不會消除暫停。幫助程式錯誤在檢查點傳遞到主腳本。
- 明確載入的檔案條目由目前管理器啟動，具有自己的 Args 和生命週期。僅接受啟動請求並不表示文件已完成工作。
- 常規遊戲指令會傳遞到本機調度程式。對應的 UO指令的參數契約存放在那裡；Print/Msg/Say/ConsolePrint/TextPrint 將行的其餘部分合併為文字。對於精確的 C# 類型和表達式，請使用像 UO.UseSkill("Hiding") 這樣的直接呼叫。未知指令、無效參數或引號可能會導致 try/catch 擷取異常。
- 控制台別名：sayu → Say, closeuo → CloseHandle, CountOnGround → CountGround, clearignorelist → IgnoreReset, canceltarget → CancelTarget, cancelmove → MoveOff.

<a name="entry-api-uo-exec-已上傳c-文件"></a>
### 已上傳C#-文件

除了本地委託之外，當前管理器還支援明確加載 C#- 使用 Child.csx::Main 等鍵進行輸入。 SubExists 和 FunRunning 接受這樣的密鑰； CallSub 運行文件，無需 Args, 一個 Exec("exec Child.csx::Main 'north gate' 42") 傳輸 Args。帶空格的鍵在裡面的引號裡 Exec。唯一的短名稱是可以接受的，模糊的名稱不會選擇隨機檔案。本地註冊優先。文件啟動在當前世界/管理器中擁有自己的上下文和生命週期；本地代表屬於註冊它們的執行。

<a name="entry-api-uo-exec-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-exec-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

```csharp
RegisterRoutine("Hello", () => UO.Print("Hello from a routine"));
UO.Exec("exec Hello");
while (UO.FunRunning("Hello") != 0) await WaitAsync(25);
```

<a name="entry-api-uo-exec-1使用選定的技能-直接腳本"></a>
#### 1。使用選定的技能-直接腳本

**參數與執行流程：**

- 隱藏是UseSkill的唯一參數。進入世界後，客戶端發送使用該技能的請求；隱藏成功與否由伺服器決定。直接呼叫同樣的操作：UO.UseSkill("Hiding")。

```csharp
UO.Exec("useskill Hiding");
```

<a name="entry-api-uo-exec-2將字串標籤傳遞給本地過程---腳本函數"></a>
#### 2。將字串標籤傳遞給本地過程 - 腳本函數

**參數與執行流程：**

- SelectSavedRoute定義如下，記錄所選路由的名稱。 00123 周圍的引號保留前導零。 Exec 非同步運行註冊的委託。具有 FunRunning 和 WaitAsync 的循環明確等待其完成，然後腳本返回字串 00123。這是訓練名稱保存，不是移動指令。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registration = RegisterRoutine("SelectSavedRoute", (Action<string[]>)(arguments =>
    {
        if (arguments.Length == 1)
            SelectSavedRoute(arguments[0]);
    }));
    UO.Exec("SelectSavedRoute '00123'");
    while (UO.FunRunning("SelectSavedRoute") != 0)
        await WaitAsync(25);
    return UO.GetGlobal("manual", "savedRoute");
    return null;
}

void SelectSavedRoute(dynamic name)
{
    UO.SetGlobal("manual", "savedRoute", name);
}
```

<a name="entry-api-uo-exec-3運行單獨的觀察者---腳本類"></a>
#### 3。運行單獨的觀察者 - 腳本類

**參數與執行流程：**

- 執行此C#腳本：RegisterRoutine將名稱WeightWatch與目前執行的宣告函數相關聯。 exec WeightWatch 以1000 ms 的間隔開始三個重量測量，並且不等待它們完成。當本地助手運行時，主腳本保持活動狀態；助理沒有單獨的經理索引。如果任務已經暫停，Exec 不會再次恢復它。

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
        var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
        UO.Exec("exec WeightWatch");
        while (UO.FunRunning("WeightWatch") != 0)
            await WaitAsync(25);
        return null;
    }

    void WeightWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Weight: " + Convert.ToString(UO.Weight()));
            }

            UO.Wait(1000);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

<a name="entry-api-uo-exec-4從帶有空格的資料夾載入腳本---直接腳本"></a>
#### 4。從帶有空格的資料夾載入腳本 - 直接腳本

**參數與執行流程：**

- 將路徑替換為 Main 程式中現有的 C# 檔案。 startscript 載入檔案並要求 Main 運行。引號屬於文字指令；路徑反斜線被保留。請參閱IDE以了解啟動錯誤，因為 Exec 不會回傳確認。

```csharp
UO.Exec("startscript 'C:\\UO Scripts\\Gather.csx'");
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-exec-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-exec-uoexecparameters--uoexecstring"></a>
#### `UO.Exec(parameters)` — `UO.Exec(String)`

**參數:** `parameters` (String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](ZH-TW-Runtime-Helpers-2#helper-29a2deba6b49fe23).
- [`InjectionScript.Runtime.InjectionRuntime.Exec`](ZH-TW-Runtime-Helpers-6#helper-6751cde95d7a6bca).
- [`InjectionScript.Runtime.InjectionRuntime.Tokenize`](ZH-TW-Runtime-Helpers-5#helper-54572e913ee302db): `Tokenize(parameters)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exec`](ZH-TW-Runtime-Helpers-6#helper-69fd37d20bf83ac7): `bridge.Exec(parts[1].Text)`.
- [`InjectionScript.Runtime.InjectionRuntime.TryHandleLegacyConsoleCommand`](ZH-TW-Runtime-Helpers-4#helper-4f59834924636595): `TryHandleLegacyConsoleCommand(command, rawArguments)`.
- [`InjectionScript.Runtime.InjectionRuntime.NormalizeConsoleAlias`](ZH-TW-Runtime-Helpers-C#helper-c203c9d1727f4137): `NormalizeConsoleAlias(command)`.
- [`InjectionScript.Runtime.InjectionRuntime.IsRemainderTextCommand`](ZH-TW-Runtime-Helpers-0#helper-00d4e9f87cda2172): `IsRemainderTextCommand(command)`.
- [`InjectionScript.Runtime.InjectionRuntime.ToConsoleValue`](ZH-TW-Runtime-Helpers-C#helper-c19541b157b986d7): `ToConsoleValue(token.Text)`.
- [`InjectionScript.Runtime.InjectionRuntime.CallNativeSubrutine`](ZH-TW-Runtime-Helpers-6#helper-6deb2edd03db077c): `CallNativeSubrutine(command, args)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "Exec":
                var words = CommandWords(Convert.ToString(arguments[0]) ?? "");
                if (words.Length == 0) return false;
                int offset = words[0].Equals("exec", StringComparison.OrdinalIgnoreCase) || words[0].Equals("_exec", StringComparison.OrdinalIgnoreCase) ? 1 : 0;
                if (words.Length > offset && Exists(words[offset]))
                { Start(words[offset], words.Skip(offset + 1).ToArray()); return true; }
                if (words.Length > offset && events is ICSharpScriptHost scriptHost
                    && (offset == 1 || scriptHost.HasCSharpScript(words[offset])))
                {
                    string command = Convert.ToString(arguments[0]) ?? "";
                    if (words[0].Equals("_exec", StringComparison.OrdinalIgnoreCase)) command = "exec" + command.TrimStart()[5..];
                    scriptHost.ExecuteCSharpScript(command); return true;
                }
                return false;
```

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Exec(string parameters)
        {
            ConsoleToken[] parts = Tokenize(parameters).ToArray();
            if (parts.Length == 0)
                return;

            string command = parts[0].Text;
            if (command.Equals("exec", StringComparison.OrdinalIgnoreCase))
            {
                if (parts.Length != 2 || string.IsNullOrWhiteSpace(parts[1].Text))
                    throw new NativeSubrutineException("Usage: exec script_function");
                bridge.Exec(parts[1].Text);
                return;
            }

            ConsoleToken[] arguments = parts.Skip(1).ToArray();
            string[] rawArguments = arguments.Select(token => token.Text).ToArray();
            if (TryHandleLegacyConsoleCommand(command, rawArguments))
                return;

            command = NormalizeConsoleAlias(command);
            if (IsRemainderTextCommand(command) && rawArguments.Length > 0)
                arguments = new[] { new ConsoleToken(string.Join(" ", rawArguments), true) };
            else if (command.Equals("ColorPrint", StringComparison.OrdinalIgnoreCase) && rawArguments.Length > 1)
                arguments = new[] { arguments[0], new ConsoleToken(string.Join(" ", rawArguments.Skip(1)), true) };
            else if (command.Equals("CharPrint", StringComparison.OrdinalIgnoreCase) && rawArguments.Length > 2)
                arguments = new[] { arguments[0], arguments[1], new ConsoleToken(string.Join(" ", rawArguments.Skip(2)), true) };

            InjectionValue[] args = arguments.Select(token => token.Quoted
                ? new InjectionValue(token.Text) : ToConsoleValue(token.Text)).ToArray();
            CallNativeSubrutine(command, args);
        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-exists"></a>

[Українська](UO-Commands-07#entry-api-uo-exists) · [Русский](RU-UO-Commands-07#entry-api-uo-exists) · [English](EN-UO-Commands-06#entry-api-uo-exists) · [Deutsch](DE-UO-Commands-06#entry-api-uo-exists) · [Français](FR-UO-Commands-06#entry-api-uo-exists) · [Italiano](IT-UO-Commands-06#entry-api-uo-exists) · [Español](ES-UO-Commands-06#entry-api-uo-exists) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-exists) · [日本語](JA-UO-Commands-06#entry-api-uo-exists) · [한국어](KO-UO-Commands-06#entry-api-uo-exists)

<a name="entry-api-uo-exists-uoexists"></a>
## UO.Exists

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-exists-c-簽章"></a>
### C# 簽章

```csharp
int UO.Exists(object? id);
```

檢查客戶端本地世界中是否存在未刪除的物件。

<a name="entry-api-uo-exists-參數"></a>
### 參數

- `id` — 特定对象的强制 serial/ID：int，十六进制字符串或别名 self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse或名稱AddObject。這不是graphic/type。未指定的名稱解析為0；該指令不會開啟任何新目標。

<a name="entry-api-uo-exists-傳回值"></a>
### 傳回值

int 1 - serial 現在解析為已載入的項目或 mobile。 int 0 - 客戶端未知物件、已刪除或未設定別名。這不是關於物件存在的伺服器回應：可見區域之外的項目可能存在於伺服器上，並在此處給出0。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="entry-api-uo-exists-行為"></a>
### 行為

- 讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。
- 結果指的是閱讀的那一刻。在UO.Wait或其他操作之後，物件及其標誌可能會發生變化。

<a name="entry-api-uo-exists-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-exists-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Exists("backpack");
UO.Print("Exists: " + Convert.ToString(result));
```

<a name="entry-api-uo-exists-1檢查背包是否可用---直接腳本"></a>
#### 1。檢查背包是否可用 - 直接腳本

**參數與執行流程：**

- 參數 backpack 是您自己角色背包的別名 serial。
- 1不代表背包裡的東西已經全部收到或已經打開。

```csharp
var present = UO.Exists("backpack");
if (Truth(present))
{
    UO.Print("Backpack is loaded");
}
else
{
    UO.Print("Backpack is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-exists-2重新檢查已儲存的serial---腳本功能"></a>
#### 2。重新檢查已儲存的serial - 腳本功能

**參數與執行流程：**

- target 儲存特定的serial。新值lasttarget不會取代它。
- 暫停500毫秒後，物件可能已不再可見，因此再次執行檢查。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    await Delay(500);
    if (Truth(UO.Exists(target)))
    {
        UO.Print(UO.GetName(target));
    }
    else
    {
        UO.Print("Saved target is no longer loaded");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-exists-3區分-id-格式與物件存在---腳本類"></a>
#### 3。區分 ID 格式與物件存在 - 腳本類

**參數與執行流程：**

- 即使沒有對象，GetSerial 也會將數字 1073746484 格式化為 0x40001234。
- 只有下一次檢查才會報告該serial在當前本地世界中的存在。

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
        var serial = UO.GetSerial("1073746484");
        UO.Print("Serial: " + serial);
        var present = UO.Exists(serial);
        UO.Print("Present 1/0: " + Convert.ToString(present));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-exists-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-exists-uoexistsid--uoexistsinteger"></a>
#### `UO.Exists(id)` — `UO.Exists(Integer)`

**參數:** `id` (Integer/String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](ZH-TW-Runtime-Helpers-6#helper-6fc26f41fe0801c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](ZH-TW-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Exists(int id) => bridge.Exists(id);
```

<a name="entry-api-uo-exists-uoexistsid--uoexistsstring"></a>
#### `UO.Exists(id)` — `UO.Exists(String)`

**參數:** `id` (Integer/String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](ZH-TW-Runtime-Helpers-9#helper-9b01f9bd1963d6a2).
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](ZH-TW-Runtime-Helpers-6#helper-6fc26f41fe0801c4): `Exists(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Exists(string id) => Exists(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-extchangeprofile"></a>

[Українська](UO-Commands-07#entry-api-uo-extchangeprofile) · [Русский](RU-UO-Commands-07#entry-api-uo-extchangeprofile) · [English](EN-UO-Commands-06#entry-api-uo-extchangeprofile) · [Deutsch](DE-UO-Commands-06#entry-api-uo-extchangeprofile) · [Français](FR-UO-Commands-06#entry-api-uo-extchangeprofile) · [Italiano](IT-UO-Commands-06#entry-api-uo-extchangeprofile) · [Español](ES-UO-Commands-06#entry-api-uo-extchangeprofile) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-extchangeprofile) · [日本語](JA-UO-Commands-07#entry-api-uo-extchangeprofile) · [한국어](KO-UO-Commands-06#entry-api-uo-extchangeprofile)

<a name="entry-api-uo-extchangeprofile-uoextchangeprofile"></a>
## UO.ExtChangeProfile

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-extchangeprofile-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.ExtChangeProfile(object? profileName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName, object? charName);
```

會話斷開連線時變更下一個自客戶端連線的選定設定檔。

<a name="entry-api-uo-extchangeprofile-參數"></a>
### 參數

- `profileName` — 由TryResolveProfileCharacter為所選分片解析的已儲存設定檔/角色名稱。空/未知名稱給出 -4。
- `shardName` — 可選的分片名稱。空值使用 CurrentProfile.ServerName、World.ServerName 或 LastServerName。
- `charName` - 可選的角色名稱。空值使用已儲存的設定檔名稱。

<a name="entry-api-uo-extchangeprofile-傳回值"></a>
### 傳回值

int: 0 — 選擇已準備好； -2 — 經理會話或連接/遊戲世界處於活動狀態； -3 — 執行多個腳本； -4 - 不允許設定檔名稱/分片。

<a name="entry-api-uo-extchangeprofile-行為"></a>
### 行為

- ChangeProfile 傳遞空碎片/字元； ExtChangeProfile 允許明確分片和字元。在管理器會話中，您需要在 ClassicUO Manager 中選擇另一個會話 - 正在執行的會話會儲存其設定檔。
- 如果成功，請儲存並卸載目前設定文件，更改LastServerName，儲存設定並指派下一個字元。連線本身不會啟動； Connect 是單獨呼叫的。

<a name="entry-api-uo-extchangeprofile-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-extchangeprofile-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.ExtChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-extchangeprofile-1檢查故障碼-直接腳本"></a>
#### 1。檢查故障碼-直接腳本

**參數與執行流程：**

- 使用實際儲存的設定檔名稱；負代碼描述失敗。

```csharp
var status = UO.ExtChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="entry-api-uo-extchangeprofile-2空名稱---腳本函數"></a>
#### 2。空名稱 - 腳本函數

**參數與執行流程：**

- 沒有其他違規的禁用獨立客戶端將返回 -4 作為空名稱。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.ExtChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="entry-api-uo-extchangeprofile-3選擇成功後連線-腳本類"></a>
#### 3。選擇成功後連線-腳本類

**參數與執行流程：**

- Connect僅在代碼0之後調用；伺服器回應尚未確認。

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
        var status = UO.ExtChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-extchangeprofile-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-extchangeprofile-uoextchangeprofileprofilename--uoextchangeprofileany"></a>
#### `UO.ExtChangeProfile(profileName)` — `UO.ExtChangeProfile(Any)`

**參數:** `profileName` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](ZH-TW-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a name="entry-api-uo-extchangeprofile-uoextchangeprofileprofilename-shardname--uoextchangeprofileanyany"></a>
#### `UO.ExtChangeProfile(profileName, shardName)` — `UO.ExtChangeProfile(Any,Any)`

**參數:** `profileName` (Any), `shardName` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](ZH-TW-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a name="entry-api-uo-extchangeprofile-uoextchangeprofileprofilename-shardname-charname--uoextchangeprofileanyanyany"></a>
#### `UO.ExtChangeProfile(profileName, shardName, charName)` — `UO.ExtChangeProfile(Any,Any,Any)`

**參數:** `profileName` (Any), `shardName` (Any), `charName` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](ZH-TW-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-extendedinfo"></a>

[Українська](UO-Commands-07#entry-api-uo-extendedinfo) · [Русский](RU-UO-Commands-07#entry-api-uo-extendedinfo) · [English](EN-UO-Commands-06#entry-api-uo-extendedinfo) · [Deutsch](DE-UO-Commands-06#entry-api-uo-extendedinfo) · [Français](FR-UO-Commands-06#entry-api-uo-extendedinfo) · [Italiano](IT-UO-Commands-06#entry-api-uo-extendedinfo) · [Español](ES-UO-Commands-06#entry-api-uo-extendedinfo) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-extendedinfo) · [日本語](JA-UO-Commands-07#entry-api-uo-extendedinfo) · [한국어](KO-UO-Commands-06#entry-api-uo-extendedinfo)

<a name="entry-api-uo-extendedinfo-uoextendedinfo"></a>
## UO.ExtendedInfo

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-extendedinfo-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.ExtendedInfo();
```

傳回目前客戶端連線配置的四個欄位。

<a name="entry-api-uo-extendedinfo-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-extendedinfo-傳回值"></a>
### 傳回值

Array [ClientPath:string, CurrentProfilePath:string, GameServerAddress:string, GameServerPort:int].

<a name="entry-api-uo-extendedinfo-行為"></a>
### 行為

- 字段的順序是固定的。 ClientPath 和 CurrentProfilePath 是客戶端路徑。 GameServerAddress和GameServerPort讀取全域設定。 GlobalSettings。 IP/連接埠：這是配置的位址，不檢查實際的對等管理器會話。此清單不包含密碼，也不提示伺服器輸入資訊。在選擇設定檔/連線之前可以使用空白值。

<a name="entry-api-uo-extendedinfo-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-extendedinfo-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.ExtendedInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-extendedinfo-1輸出字段---直接腳本"></a>
#### 1。輸出字段 - 直接腳本

**參數與執行流程：**

- 此陣列包含混合類型，因此使用 Convert.ToString。

```csharp
var info = UO.ExtendedInfo();
for (int i = (int)(0); i <= ArrayLength(info)-1; i += (int)(1))
{
    UO.Print(Convert.ToString(info[i]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-extendedinfo-2列印地址和端口-腳本函數"></a>
#### 2。列印地址和端口-腳本函數

**參數與執行流程：**

- 索引2和3是位址和連接埠。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var info = UO.ExtendedInfo();
    UO.Print(Convert.ToString(info[2]) + ":" + Convert.ToString(info[3]));
    return null;
}
```

<a name="entry-api-uo-extendedinfo-3讀取設定檔路徑---腳本類"></a>
#### 3。讀取設定檔路徑 - 腳本類

**參數與執行流程：**

- 索引 1 — CurrentProfilePath，而非 ClientPath。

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
        var info = UO.ExtendedInfo();
        var path = info[1];
        UO.Print(path);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-extendedinfo-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-extendedinfo-uoextendedinfo--uoextendedinfo"></a>
#### `UO.ExtendedInfo()` — `UO.ExtendedInfo()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-6#helper-6a2694280753a353).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](ZH-TW-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](ZH-TW-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](ZH-TW-Runtime-Helpers-0#helper-0b4808ae21b970c2): `bridge.GameServerAddress`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerPort`](ZH-TW-Runtime-Helpers-7#helper-7e99ac1c31c5224d): `bridge.GameServerPort`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "extendedinfo":

                    return new InjectionValue(new[] { new InjectionValue(bridge.ClientPath), new InjectionValue(bridge.CurrentProfilePath), new InjectionValue(bridge.GameServerAddress), new InjectionValue(bridge.GameServerPort) });
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-fillinfowindow"></a>

[Українська](UO-Commands-07#entry-api-uo-fillinfowindow) · [Русский](RU-UO-Commands-07#entry-api-uo-fillinfowindow) · [English](EN-UO-Commands-06#entry-api-uo-fillinfowindow) · [Deutsch](DE-UO-Commands-06#entry-api-uo-fillinfowindow) · [Français](FR-UO-Commands-06#entry-api-uo-fillinfowindow) · [Italiano](IT-UO-Commands-06#entry-api-uo-fillinfowindow) · [Español](ES-UO-Commands-06#entry-api-uo-fillinfowindow) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-fillinfowindow) · [日本語](JA-UO-Commands-07#entry-api-uo-fillinfowindow) · [한국어](KO-UO-Commands-06#entry-api-uo-fillinfowindow)

<a name="entry-api-uo-fillinfowindow-uofillinfowindow"></a>
## UO.FillInfoWindow

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-fillinfowindow-c-簽章"></a>
### C# 簽章

```csharp
void UO.FillInfoWindow(object? s);
```

向文字視窗新增一行並顯示它。

<a name="entry-api-uo-fillinfowindow-參數"></a>
### 參數

- `s`——行文本；該值被轉換為string。

<a name="entry-api-uo-fillinfowindow-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="entry-api-uo-fillinfowindow-行為"></a>
### 行為

- 先前累積的行將保留至 MaxTextWindowLines 限制。
- TextPrint 新增一行並顯示 BadNewbieTextWindowGump 本身； TextOpen 確保開啟狀態。當緩衝區溢位時，最舊的行將被刪除。這是一個單獨的文字窗口，不是伺服器指南，也不是UO.GetInfo。

<a name="entry-api-uo-fillinfowindow-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-fillinfowindow-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.FillInfoWindow");
UO.FillInfoWindow("Status ready");
```

<a name="entry-api-uo-fillinfowindow-1顯示行---直接腳本"></a>
#### 1。顯示行 - 直接腳本

**參數與執行流程：**

- 文字被傳送到客戶端文字視窗。

```csharp
UO.FillInfoWindow("Status ready");
```

<a name="entry-api-uo-fillinfowindow-2來自變數的文字---腳本函數"></a>
#### 2。來自變數的文字 - 腳本函數

**參數與執行流程：**

- 此串由本地電流 HP 組成。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillInfoWindow(status);
    return null;
}
```

<a name="entry-api-uo-fillinfowindow-3連續兩行---腳本類"></a>
#### 3。連續兩行 - 腳本類

**參數與執行流程：**

- 第二個命令在第一個命令之後新增第二個命令。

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
        UO.FillInfoWindow("first");
        UO.FillInfoWindow("second");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-fillinfowindow-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-fillinfowindow-uofillinfowindows--uofillinfowindowany"></a>
#### `UO.FillInfoWindow(s)` — `UO.FillInfoWindow(Any)`

**參數:** `s` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-8#helper-80c5f9c3300a8c95).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](ZH-TW-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](ZH-TW-Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "fillinfowindow":

                    bridge.TextPrint(Text(0));

                    bridge.TextOpen();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


