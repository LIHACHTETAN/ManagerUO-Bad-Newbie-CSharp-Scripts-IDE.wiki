# UO 指令 20

<a name="entry-api-uo-sendgumpselect"></a>

[Українська](UO-Commands-26#entry-api-uo-sendgumpselect) · [Русский](RU-UO-Commands-26#entry-api-uo-sendgumpselect) · [English](EN-UO-Commands-20#entry-api-uo-sendgumpselect) · [Deutsch](DE-UO-Commands-22#entry-api-uo-sendgumpselect) · [Français](FR-UO-Commands-22#entry-api-uo-sendgumpselect) · [Italiano](IT-UO-Commands-22#entry-api-uo-sendgumpselect) · [Español](ES-UO-Commands-22#entry-api-uo-sendgumpselect) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-sendgumpselect) · [日本語](JA-UO-Commands-24#entry-api-uo-sendgumpselect) · [한국어](KO-UO-Commands-22#entry-api-uo-sendgumpselect)

<a name="entry-api-uo-sendgumpselect-uosendgumpselect"></a>
## UO.SendGumpSelect

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-sendgumpselect-c-簽章"></a>
### C# 簽章

```csharp
int UO.SendGumpSelect(object? triggerId);
int UO.SendGumpSelect(object? gumpIndex, object? triggerId);
int UO.SendGumpSelect(object? serial, object? gumpId, object? triggerId);
int UO.SendGumpSelect(object? serial, object? gumpId, object? triggerId, object? timeout);
```

發送所選伺服器口令的 ButtonID。

<a name="entry-api-uo-sendgumpselect-參數"></a>
### 參數

- `triggerId` - int 或數字字串 - 伺服器 ButtonID。 0通常表示關閉/拒絕，但具體動作由伺服器決定。樹中不需要可見的 ButtonID。
- `gumpIndex` — 強制 int — 活動伺服器口令的索引，從 0 到 GetGumpsCount()-1。這不是 GumpID/serial。負數和列表外的索引無效。開啟、關閉和重新排序視窗可以更改索引；行動前檢查GetGumpID/GetGumpSerial。僅以兩個參數形式使用（gumpIndex、triggerId）。
- `serial` — 在3/4 參數形式中，數字32 位元serial。 0 或 -1 禁用過濾器 serial；其餘數字（包括最高有效位的負數）將被精確比較。
- `gumpId` — 在 3/4 參數形式中，數字 32 位元 GumpID。 0 或 -1 停用 GumpID 過濾器。允許使用十六進位字串；此處不允許使用名稱 AddObject。
- `timeout` — 可選的第四個參數，等待匹配對的 int 毫秒 ID。預設 0 - 立即嘗試一次；負數有限 0。複查間隔 20 多發性硬化症。

<a name="entry-api-uo-sendgumpselect-傳回值"></a>
### 傳回值

int — 1，如果找到即時伺服器口令並呼叫回應； 0 如果在逾時之前沒有找到視窗。不回傳選取的ID，也不等待伺服器確認結果。

<a name="entry-api-uo-sendgumpselect-行為"></a>
### 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。
- 一個參數選擇此腳本之前選擇的 Gump；如果關閉/未選擇 - 目前清單的最後一個元素。兩個參數指定嚴格索引。三/四 - 一對附過濾器的ID。
- 選擇和呼叫回應發生在一個遊戲線程請求中。透過停止該過程來取消等待。不要將直接伺服器回應與頁面變更混淆：SwitchPage 按鈕需要NumGumpButton。

<a name="entry-api-uo-sendgumpselect-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-sendgumpselect-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.SendGumpSelect(100);
UO.Print("SendGumpSelect: " + Convert.ToString(result));
```

<a name="entry-api-uo-sendgumpselect-1回覆選定視窗-直接腳本"></a>
#### 1。回覆選定視窗-直接腳本

**參數與執行流程：**

- SelectGump 選擇類型/serial 0x12345678 或報告缺席； 100 - 按鈕ID。
- 如果不再有選定的窗口，則單一參數形式將使用最後一個可用的窗口。為了嚴格識別，請使用兩個 ID 的表格。

```csharp
UO.SelectGump(0x12345678);
var sent = UO.SendGumpSelect(100);
UO.Print(Convert.ToString(sent));
```

<a name="entry-api-uo-sendgumpselect-2回覆第一個清單項目---腳本功能"></a>
#### 2。回覆第一個清單項目 - 腳本功能

**參數與執行流程：**

- 0是索引，100是ButtonID。它不是serial=0，也不是GumpID=100。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var sent = UO.SendGumpSelect(0, 100);
    if (Truth(sent == 0))
    {
        UO.Print("No gump at index zero");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-sendgumpselect-3從快照中專門回覆視窗---腳本類"></a>
#### 3。從快照中專門回覆視窗 - 腳本類

**參數與執行流程：**

- 資訊[0] - serial，訊息[1] - GumpID，100 - 按鈕ID。更改索引不會將回應重新導向到不同的類型/所有者。
- Serial/GumpID值0/-1是無約束過濾器；相同的對不能區分重新打開的實例。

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var sent = UO.SendGumpSelect(info[0], info[1], 100);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-sendgumpselect-4期望特定類型---直接腳本"></a>
#### 4。期望特定類型 - 直接腳本

**參數與執行流程：**

- 0 禁用過濾器serial； 0x87654321 — 精確ID，具有最高有效位； 100 — 按鈕； 2000 — 最長等待時間（以毫秒為單位）。不用作無條件通配符。

```csharp
var sent = UO.SendGumpSelect(0, 0x87654321, 100, 2000);
UO.Print(Convert.ToString(sent));
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-sendgumpselect-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-sendgumpselect-uosendgumpselecttriggerid--uosendgumpselectinteger"></a>
#### `UO.SendGumpSelect(triggerId)` — `UO.SendGumpSelect(Integer)`

**參數:** `triggerId` (Integer/String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](ZH-TW-Runtime-Helpers-9#helper-9c12b0ec9806a1ed).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](ZH-TW-Runtime-Helpers-8#helper-8489c61cbb8d66e4): `bridge.SendGumpSelect(triggerId)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(int triggerId) => bridge.SendGumpSelect(triggerId);
```

<a name="entry-api-uo-sendgumpselect-uosendgumpselecttriggerid--uosendgumpselectstring"></a>
#### `UO.SendGumpSelect(triggerId)` — `UO.SendGumpSelect(String)`

**參數:** `triggerId` (Integer/String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](ZH-TW-Runtime-Helpers-E#helper-ec27a642e69c34a0).
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](ZH-TW-Runtime-Helpers-9#helper-9c12b0ec9806a1ed): `SendGumpSelect(NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(triggerId)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(string triggerId) => SendGumpSelect(NumberConversions.ToInt(triggerId));
```

<a name="entry-api-uo-sendgumpselect-uosendgumpselectgumpindex-triggerid--uosendgumpselectanyany"></a>
#### `UO.SendGumpSelect(gumpIndex, triggerId)` — `UO.SendGumpSelect(Any,Any)`

**參數:** `gumpIndex` (Any), `triggerId` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](ZH-TW-Runtime-Helpers-8#helper-8f96978554de3410).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](ZH-TW-Runtime-Helpers-7#helper-7f6262f238ee69ed): `bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(gumpIndex)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue gumpIndex, InjectionValue triggerId)

            => bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId));
```

<a name="entry-api-uo-sendgumpselect-uosendgumpselectserial-gumpid-triggerid--uosendgumpselectanyanyany"></a>
#### `UO.SendGumpSelect(serial, gumpId, triggerId)` — `UO.SendGumpSelect(Any,Any,Any)`

**參數:** `serial` (Any), `gumpId` (Any), `triggerId` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](ZH-TW-Runtime-Helpers-0#helper-0a794b39fdce483e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](ZH-TW-Runtime-Helpers-1#helper-1e8f154c5b817182): `bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serial)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId)

            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId));
```

<a name="entry-api-uo-sendgumpselect-uosendgumpselectserial-gumpid-triggerid-timeout--uosendgumpselectanyanyanyany"></a>
#### `UO.SendGumpSelect(serial, gumpId, triggerId, timeout)` — `UO.SendGumpSelect(Any,Any,Any,Any)`

**參數:** `serial` (Any), `gumpId` (Any), `triggerId` (Any), `timeout` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](ZH-TW-Runtime-Helpers-3#helper-31e45ff9f13dd58b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](ZH-TW-Runtime-Helpers-9#helper-9cd4f4dd5e0d5de4): `bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serial)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)

            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId),

                NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-sendshopreply"></a>

[Українська](UO-Commands-26#entry-api-uo-sendshopreply) · [Русский](RU-UO-Commands-26#entry-api-uo-sendshopreply) · [English](EN-UO-Commands-20#entry-api-uo-sendshopreply) · [Deutsch](DE-UO-Commands-22#entry-api-uo-sendshopreply) · [Français](FR-UO-Commands-22#entry-api-uo-sendshopreply) · [Italiano](IT-UO-Commands-22#entry-api-uo-sendshopreply) · [Español](ES-UO-Commands-22#entry-api-uo-sendshopreply) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-sendshopreply) · [日本語](JA-UO-Commands-24#entry-api-uo-sendshopreply) · [한국어](KO-UO-Commands-22#entry-api-uo-sendshopreply)

<a name="entry-api-uo-sendshopreply-uosendshopreply"></a>
## UO.SendShopReply

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-sendshopreply-c-簽章"></a>
### C# 簽章

```csharp
void UO.SendShopReply(object? reply);
```

將產品選擇發送到NPC賣家的最後一個有效報價。交易方向由報價決定：從NPC買進或賣給他。

<a name="entry-api-uo-sendshopreply-參數"></a>
### 參數

- `reply` — 字串：「serial：數量」；多個位置之間以 |, 分隔；或逗號。而不是 : 讓我們說=。序號 - 來自 GetShopList 的ID 頭寸，小數或 0x，不是 graphic 也不是 ID 賣家。數量是正整數個數，而不是堆疊數；如果沒有它，則取1。 「accept」不區分大小寫或「1」確認草稿視窗；空白行會取消交易並傳回空白回應。

<a name="entry-api-uo-sendshopreply-傳回值"></a>
### 傳回值

void - 沒有回傳值：既沒有true/false，也沒有金額，也沒有購買確認。伺服器決定交易是否有效。提交後，檢查是否有更新的物品、金幣或伺服器訊息。

<a name="entry-api-uo-sendshopreply-行為"></a>
### 行為

- 首先，作為正常的遊戲操作，從所需的NPC打開買入或賣出並等待伺服器報價。這些團隊本身不尋找賣家，不開放交易，不為個人賣家定價，也不在箱子之間轉移物品。賣家的ID不作為參數傳遞：如果有多個報價，則使用最後一個。
- 在管理器中，報價儲存在遊戲會話中。關閉圖形用戶端會儲存提案和草稿，開啟它會恢復視窗。關閉商店本身、回應、關閉伺服器或斷開連接都會刪除優惠。自動買入/自動賣出BadNewbie可以在腳本之前處理。
- 讀取不會向伺服器發送請求。這是已收到供應的快照，並非NPC當前庫存的保證。數量欄位反映單位，而不是行/堆疊的數量。 ArrayLength(行) 計算位置。這裡的價格為GetShopList；SendShopReply不接受這個價格。
- 明確的清單會替換草稿，並且不會添加到草稿中。重複一次serial將數量相加；總數受到報價中商品總數的限制。未知的serial、不正確或非正數會在提交之前拒絕整個回應，並保存報價。如果沒有句子，SendShopReply報錯。 「0」行不是撤銷指令；使用 」」。

<a name="entry-api-uo-sendshopreply-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-sendshopreply-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SendShopReply");
UO.SendShopReply("");
```

<a name="entry-api-uo-sendshopreply-1最多选择第一个位置的三个单元---直接脚本"></a>
#### 1。最多选择第一个位置的三个单元 - 直接脚本

**參數與執行流程：**

- 最多選擇3個第一位置單元；serial臉皮不硬。對於購買報價，它是購買，對於銷售報價，它是銷售。檢查您已開啟哪個報價。

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
if (Truth(amount > 3))
{
    amount = 3;
}
if (Truth(amount > 0))
{
    UO.SendShopReply(ReadField(rows[0], 0, "|") + ":" + Convert.ToString(amount));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

<a name="entry-api-uo-sendshopreply-2在預算內一次選擇一項---腳本功能"></a>
#### 2。在預算內一次選擇一項 - 腳本功能

**參數與執行流程：**

- 僅適用於購買報價：預算30，類型0x0E21。如果價格為正且在剩餘預算範圍內，則從每個符合資格的商品中選擇一個單位。該字串使用 | 連接；一個SendShopReply發送整個選擇。

```csharp
return  RunScenario();
 object? RunScenario()
{
    double budget = 30;
    var reply = "";
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= budget) && Truth(amount > 0))
            {
                if (Truth(reply != ""))
                {
                    reply = reply + "|";
                }

                reply = reply + ReadField(row, 0, "|") + ":1";
                budget = budget - price;
            }
        }
    }

    if (Truth(reply != ""))
    {
        UO.SendShopReply(reply);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

<a name="entry-api-uo-sendshopreply-3確認視窗草稿---腳本類"></a>
#### 3。確認視窗草稿 - 腳本類

**參數與執行流程：**

- 在商店櫥窗中預先選擇數量。 「接受」準確地發送此草稿；關閉遊戲視窗後，它被儲存。如果未選擇任何內容，將發送空回應。 「1」是確認的同義詞，不是serial主詞。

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
        UO.SendShopReply("accept");
        return null;
    }
}
```

<a name="entry-api-uo-sendshopreply-4取消報價---直接腳本"></a>
#### 4。取消報價 - 直接腳本

**參數與執行流程：**

- 空行發送空響應並關閉活動報價。 GetShopList檢查避免了無貨時被調用，但它不區分空句和缺席。

<a name="entry-api-uo-sendshopreply-shop-列表--買賣列表"></a>
### Shop 列表 / 買賣列表

[Shop列表/買賣列表](ZH-TW-Shop-Lists)

```csharp
if (Truth(ArrayLength(UO.GetShopList()) > 0))
{
    UO.SendShopReply("");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-sendshopreply-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-sendshopreply-uosendshopreplyreply--uosendshopreplyany"></a>
#### `UO.SendShopReply(reply)` — `UO.SendShopReply(Any)`

**參數:** `reply` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.SendShopReply`](ZH-TW-Runtime-Helpers-A#helper-ac096816286b3ce8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendShopReply`](ZH-TW-Runtime-Helpers-F#helper-f2ddd7d7cdb30875): `bridge.SendShopReply(reply.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `reply.ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SendShopReply(InjectionValue reply) => bridge.SendShopReply(reply.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-serverprint"></a>

[Українська](UO-Commands-26#entry-api-uo-serverprint) · [Русский](RU-UO-Commands-26#entry-api-uo-serverprint) · [English](EN-UO-Commands-20#entry-api-uo-serverprint) · [Deutsch](DE-UO-Commands-22#entry-api-uo-serverprint) · [Français](FR-UO-Commands-22#entry-api-uo-serverprint) · [Italiano](IT-UO-Commands-22#entry-api-uo-serverprint) · [Español](ES-UO-Commands-22#entry-api-uo-serverprint) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-serverprint) · [日本語](JA-UO-Commands-24#entry-api-uo-serverprint) · [한국어](KO-UO-Commands-22#entry-api-uo-serverprint)

<a name="entry-api-uo-serverprint-uoserverprint"></a>
## UO.ServerPrint

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-serverprint-c-簽章"></a>
### C# 簽章

```csharp
void UO.ServerPrint(object? message);
```

顯示有​​關腳本進度或停止條件的本機訊息。你可以看到它，而不是其他玩家。

<a name="entry-api-uo-serverprint-參數"></a>
### 參數

<a name="entry-api-uo-serverprint-傳回值"></a>
### 傳回值

對返回類型為`void`的方法的呼叫被編寫為獨立語句C#；無法分配或檢查結果。完成聲明並不構成遊戲伺服器的確認。

<a name="entry-api-uo-serverprint-行為"></a>
### 行為

- 該訊息將發送到遊戲視窗的左下區域和本地日誌。輸出 IDE 中提供了副本。在管理員的常規日誌中，啟用腳本訊息過濾器：該條目在沒有遊戲視窗的情況下可用。伺服器系統訊息過濾器不會選擇此類記錄。網路語音包不傳送。頭部上方的銘文是UO.CharPrint。
- `UO.Print` 在遊戲訊息日誌中新增一個條目：先讀取或儲存所需的搜尋字串/結果，然後記錄診斷訊息。在快速循環中，在發生變更時而不是每次迭代時記錄訊息。
- 如果沒有顏色，則使用hue0x03B2。 UO.Print(text, color) 先接受文字； UO.ColorPrint(color, text) – 顏色第一。
- 儘管伺服器的名稱或與網路訊息相似，但該命令僅列印本機文字。若要與世界對話，請使用UO.Say。
- [UO.Print](ZH-TW-UO-Commands-18#entry-api-uo-print) · [UO.CharPrint](ZH-TW-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](ZH-TW-UO-Commands-19#entry-api-uo-say) · [UO.ConColor](ZH-TW-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-serverprint-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-serverprint-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式，沒有傳回值（`void`）。訊息文字直接出現在呼叫中。

```csharp
UO.ServerPrint("Hello from C#");
```

<a name="entry-api-uo-serverprint-1簡短報告-直接腳本"></a>
#### 1。簡短報告-直接腳本

**參數與執行流程：**

- processed=12 — 已處理項目的演示數量。 Convert.ToString 將其轉換為字串。這個例子只報告了一個數字；它不傳送物件本身。

```csharp
var processed = 12;
UO.ServerPrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-serverprint-2過載警告---腳本函數"></a>
#### 2。過載警告 - 腳本函數

**參數與執行流程：**

- 讀取角色的體重和最大值。零/未知的最大值不被視為過載。如果重量 >= 最大值，則列印一行並 Main 結束；物品不會被丟棄。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ServerPrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-serverprint-3僅報告體重變化---腳本類"></a>
#### 3。僅報告體重變化 - 腳本類

**參數與執行流程：**

- Main 記住重量，等待 1000 毫秒，並呼叫完全宣告的 ReportWeight。助手僅在重量變化時進行列印，並返回新的重量以供下一次檢查。它本身不會創建無限循環。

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ServerPrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-serverprint-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-serverprint-uoserverprintmessage--uoserverprintstring"></a>
#### `UO.ServerPrint(message)` — `UO.ServerPrint(String)`

**參數:** `message` (String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ServerPrint`](ZH-TW-Runtime-Helpers-4#helper-4c8b1074e87c7147).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`](ZH-TW-Runtime-Helpers-A#helper-a346bde8beea23df): `bridge.ServerPrint(message)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void ServerPrint(string message) => bridge.ServerPrint(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-set"></a>

[Українська](UO-Commands-26#entry-api-uo-set) · [Русский](RU-UO-Commands-26#entry-api-uo-set) · [English](EN-UO-Commands-20#entry-api-uo-set) · [Deutsch](DE-UO-Commands-22#entry-api-uo-set) · [Français](FR-UO-Commands-22#entry-api-uo-set) · [Italiano](IT-UO-Commands-22#entry-api-uo-set) · [Español](ES-UO-Commands-22#entry-api-uo-set) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-set) · [日本語](JA-UO-Commands-24#entry-api-uo-set) · [한국어](KO-UO-Commands-22#entry-api-uo-set)

<a name="entry-api-uo-set-uoset"></a>
## UO.Set

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-set-c-簽章"></a>
### C# 簽章

```csharp
void UO.Set(object? name, object? value);
```

更改三個舊設定之一。

<a name="entry-api-uo-set-參數"></a>
### 參數

- `name` — 不區分大小寫的字串：「finddistance」、「grabdelay」或「equipfordress」。未知的名字被默默無視。
- `value` - int 或 double/0x-文本。对于字符串形式TryStr2Int；不正确的文本变成0，而不是错误。

<a name="entry-api-uo-set-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-set-行為"></a>
### 行為

- finddistance調用bridge。 SetFindDistance，grabdelay呼叫bridge。 SetGrabDelay，equipfordress分配狀態。 UseEquipForDress。這是三個獨立的設定；對於任意屬性，沒有通用的設定器。
- 字串值先轉換為TryStr2Int，並使用fallback=0。因此，拼字錯誤可能會將0寫入識別的設定中。 Set本人不找東西，也不換衣服。

<a name="entry-api-uo-set-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-set-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.Set");
UO.Set("finddistance", 10);
```

<a name="entry-api-uo-set-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 更改三個舊設定之一。

```csharp
UO.Set("finddistance", 10);
```

<a name="entry-api-uo-set-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- finddistance調用bridge。 SetFindDistance，grabdelay呼叫bridge。 SetGrabDelay，equipfordress分配狀態。 UseEquipForDress。這是三個獨立的設定；對於任意屬性，沒有通用的設定器。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("grabdelay", "250");
    return null;
}
```

<a name="entry-api-uo-set-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 字串值先轉換為TryStr2Int，並使用fallback=0。因此，拼字錯誤可能會將0寫入識別的設定中。 Set本人不找東西，也不換衣服。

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
        UO.Set("equipfordress", 1);
        UO.Print(UO.FindDistance());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-set-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-set-uosetname-value--uosetstringinteger"></a>
#### `UO.Set(name, value)` — `UO.Set(String,Integer)`

**參數:** `name` (String), `value` (Integer/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Set`](ZH-TW-Runtime-Helpers-4#helper-4024f7cce074d2cc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance`](ZH-TW-Runtime-Helpers-9#helper-9e86f2c1751a8fb7): `bridge.SetFindDistance(value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGrabDelay`](ZH-TW-Runtime-Helpers-9#helper-99c1232bc8992938): `bridge.SetGrabDelay(value)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Set(string name, int value)

        {

            if (name.Equals("finddistance", StringComparison.OrdinalIgnoreCase))

            {

                bridge.SetFindDistance(value);

            }

            else if (name.Equals("grabdelay", StringComparison.OrdinalIgnoreCase))

            {

                bridge.SetGrabDelay(value);

            }

            else if (name.Equals("equipfordress", StringComparison.OrdinalIgnoreCase))

            {

                state.UseEquipForDress = value;

            }

        }
```

<a name="entry-api-uo-set-uosetname-value--uosetstringstring"></a>
#### `UO.Set(name, value)` — `UO.Set(String,String)`

**參數:** `name` (String), `value` (Integer/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Set`](ZH-TW-Runtime-Helpers-A#helper-ae035b8db8f18f06).
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](ZH-TW-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(valueStr, out var value)`.
- [`InjectionScript.Runtime.InjectionApiUO.Set`](ZH-TW-Runtime-Helpers-4#helper-4024f7cce074d2cc): `Set(name, valueInt)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Set(string name, string valueStr)

        {

            int valueInt = NumberConversions.TryStr2Int(valueStr, out var value) ? value : 0;

            Set(name, valueInt);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setarextparams"></a>

[Українська](UO-Commands-26#entry-api-uo-setarextparams) · [Русский](RU-UO-Commands-27#entry-api-uo-setarextparams) · [English](EN-UO-Commands-21#entry-api-uo-setarextparams) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setarextparams) · [Français](FR-UO-Commands-22#entry-api-uo-setarextparams) · [Italiano](IT-UO-Commands-22#entry-api-uo-setarextparams) · [Español](ES-UO-Commands-22#entry-api-uo-setarextparams) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setarextparams) · [日本語](JA-UO-Commands-24#entry-api-uo-setarextparams) · [한국어](KO-UO-Commands-23#entry-api-uo-setarextparams)

<a name="entry-api-uo-setarextparams-uosetarextparams"></a>
## UO.SetARExtParams

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-setarextparams-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetARExtParams();
void UO.SetARExtParams(object? shardName);
void UO.SetARExtParams(object? shardName, object? charName);
void UO.SetARExtParams(object? shardName, object? charName, object? useAtEveryConnect);
```

指定分片清單中的伺服器和用於後續登入的字元。當腳本需要由同一帳戶的某個角色重新連結時很有用。

<a name="entry-api-uo-setarextparams-參數"></a>
### 參數

- `shardName` — 登入清單中伺服器的選用顯示名稱，而非 IP 或連接埠。目前 ShardName 取空值或缺失值。邊緣周圍的空白被刪除。
- `charName` - 現有帳戶角色的可選名稱。若已知，空值或缺失值的名稱為 self。這是名稱，不是槽號或serial；非空名稱優先於設定檔槽。
- `useAtEveryConnect` - 可選標誌：預設為false/0 - 一次性選擇；true/1 或其他非零整數 - 儲存選擇以供將來在此會話中登入。

<a name="entry-api-uo-setarextparams-傳回值"></a>
### 傳回值

void - 沒有值。這是設定下一個輸入，而不是確認角色的連接或存在。

<a name="entry-api-uo-setarextparams-行為"></a>
### 行為

- 在管理器中，隨機數在失敗的網路嘗試中保存，並且僅在進入世界後才被消耗。下一次連線將返回設定檔設定。持久選擇將持續到新設定或會話擁有者結束為止；管理員設定檔不會被覆蓋。登入時的新設定適用於下次登錄，並且在目前登入完成後不會遺失。
- 在單獨的圖形客戶端中，伺服器儲存為LastServerName，角色儲存為LastCharacterManager。成功登入後，該角色也將成為最後使用的角色：可處置並不意味著自動返回前一個角色。永久覆蓋存在於目前進程中。
- 該命令本身不會啟用自動重新連接，也不會中斷連接。為此，分別使用 SetARStatus、Connect 和 Disconnect。名稱必須出現在伺服器清單中；比較不區分大小寫。如果在管理員中停用自動字元輸入，則仍保留手動選擇。離線時可能無法辨識名稱 self：明確指定名稱。此指令不會改變帳號、密碼、IP、連接埠和加密方式；沒有可用目前名稱的空值不會清除先前設定的選擇。

<a name="entry-api-uo-setarextparams-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-setarextparams-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetARExtParams");
UO.SetARExtParams("", "", true);
```

<a name="entry-api-uo-setarextparams-1-setarextparams---1---直接脚本"></a>
#### 1。 SetARExtParams - 1 - 直接脚本

**參數與執行流程：**

- 第一個範例僅適用於線上。兩個空白行採用目前名稱； true 儲存它們以供重複登錄，SetARStatus(true) 啟用自動重新連接策略。不會立即重新連線。

```csharp
if (!(Truth(UO.Connected())))
{
    return null;
}
UO.SetARExtParams("", "", true);
UO.SetARStatus(true);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setarextparams-2-setarextparams--2--腳本函數"></a>
#### 2。 SetARExtParams — 2 — 腳本函數

**參數與執行流程：**

- 僅當該名稱位於真實的 GetCharsListForShard 中時，第二個範例才選擇範例字元。此數組的索引為0； ToLowerInvariant 以不區分大小寫的方式比較名稱。 false表示一次輸入成功，配置後自動重連，呼叫Disconnect。將名稱替換為您的名稱。如果沒有名稱，則保留連線。自動暫停可能會延遲返回，直到連線恢復。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (!(Truth(UO.Connected())))
    {
        return null;
    }

    var wanted = "Example Character";
    var names = UO.GetCharsListForShard();
    var i = 0;
    while (Truth(i < ArrayLength(names)))
    {
        if (Truth(Convert.ToString(names[i]) == Convert.ToString(wanted)))
        {
            UO.SetARExtParams("", names[i], false);
            UO.SetARStatus(true);
            UO.Disconnect();
            return null;
        }

        i += 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setarextparams-3-setarextparams---3---場景類"></a>
#### 3。 SetARExtParams - 3 - 場景類

**參數與執行流程：**

- 第三個範例是從執行的離線腳本啟動的。明確指定範例碎片和範例字元；將其替換為真實姓名。 true 保留選擇，SetARStatus 中的 false 停用自動重試，Connect 要求一個輸入。您需要儲存的帳戶詳細資料。 Connect 不會等待世界準備好；而是會等待世界準備好。自動暫停的腳本在不恢復的情況下不會到達這些行。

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
        if (Truth(UO.Connected()))
        {
            return null;
        }

        UO.SetARExtParams("Example Shard", "Example Character", true);
        UO.SetARStatus(false);
        UO.Connect();
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setarextparams-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-setarextparams-uosetarextparams--uosetarextparams"></a>
#### `UO.SetARExtParams()` — `UO.SetARExtParams()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-F#helper-f18b689d444fc74d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ZH-TW-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReconnectSelection`](ZH-TW-Runtime-Helpers-5#helper-5ddb2300bf4f8b93): `bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](ZH-TW-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setarextparams":

                {

                    string requestedShard = arguments.Length > 0 ? Text(0) : string.Empty;

                    string requestedCharacter = arguments.Length > 1 ? Text(1) : string.Empty;

                    state.AutoReconnectShard = string.IsNullOrWhiteSpace(requestedShard)

                        ? bridge.ShardName

                        : requestedShard;

                    state.AutoReconnectCharacter = string.IsNullOrWhiteSpace(requestedCharacter)

                        ? bridge.GetName(bridge.Self) ?? string.Empty

                        : requestedCharacter;

                    int useAtEveryConnect = arguments.Length > 2 ? Arg(2) : 0;

                    bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect);

                    return InjectionValue.Unit;

                }
```

<a name="entry-api-uo-setarextparams-uosetarextparamsshardname--uosetarextparamsany"></a>
#### `UO.SetARExtParams(shardName)` — `UO.SetARExtParams(Any)`

**參數:** `shardName` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-F#helper-f18b689d444fc74d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ZH-TW-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReconnectSelection`](ZH-TW-Runtime-Helpers-5#helper-5ddb2300bf4f8b93): `bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](ZH-TW-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setarextparams":

                {

                    string requestedShard = arguments.Length > 0 ? Text(0) : string.Empty;

                    string requestedCharacter = arguments.Length > 1 ? Text(1) : string.Empty;

                    state.AutoReconnectShard = string.IsNullOrWhiteSpace(requestedShard)

                        ? bridge.ShardName

                        : requestedShard;

                    state.AutoReconnectCharacter = string.IsNullOrWhiteSpace(requestedCharacter)

                        ? bridge.GetName(bridge.Self) ?? string.Empty

                        : requestedCharacter;

                    int useAtEveryConnect = arguments.Length > 2 ? Arg(2) : 0;

                    bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect);

                    return InjectionValue.Unit;

                }
```

<a name="entry-api-uo-setarextparams-uosetarextparamsshardname-charname--uosetarextparamsanyany"></a>
#### `UO.SetARExtParams(shardName, charName)` — `UO.SetARExtParams(Any,Any)`

**參數:** `shardName` (Any), `charName` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-F#helper-f18b689d444fc74d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ZH-TW-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReconnectSelection`](ZH-TW-Runtime-Helpers-5#helper-5ddb2300bf4f8b93): `bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](ZH-TW-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setarextparams":

                {

                    string requestedShard = arguments.Length > 0 ? Text(0) : string.Empty;

                    string requestedCharacter = arguments.Length > 1 ? Text(1) : string.Empty;

                    state.AutoReconnectShard = string.IsNullOrWhiteSpace(requestedShard)

                        ? bridge.ShardName

                        : requestedShard;

                    state.AutoReconnectCharacter = string.IsNullOrWhiteSpace(requestedCharacter)

                        ? bridge.GetName(bridge.Self) ?? string.Empty

                        : requestedCharacter;

                    int useAtEveryConnect = arguments.Length > 2 ? Arg(2) : 0;

                    bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect);

                    return InjectionValue.Unit;

                }
```

<a name="entry-api-uo-setarextparams-uosetarextparamsshardname-charname-useateveryconnect--uosetarextparamsanyanyany"></a>
#### `UO.SetARExtParams(shardName, charName, useAtEveryConnect)` — `UO.SetARExtParams(Any,Any,Any)`

**參數:** `shardName` (Any), `charName` (Any), `useAtEveryConnect` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-F#helper-f18b689d444fc74d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ZH-TW-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReconnectSelection`](ZH-TW-Runtime-Helpers-5#helper-5ddb2300bf4f8b93): `bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](ZH-TW-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setarextparams":

                {

                    string requestedShard = arguments.Length > 0 ? Text(0) : string.Empty;

                    string requestedCharacter = arguments.Length > 1 ? Text(1) : string.Empty;

                    state.AutoReconnectShard = string.IsNullOrWhiteSpace(requestedShard)

                        ? bridge.ShardName

                        : requestedShard;

                    state.AutoReconnectCharacter = string.IsNullOrWhiteSpace(requestedCharacter)

                        ? bridge.GetName(bridge.Self) ?? string.Empty

                        : requestedCharacter;

                    int useAtEveryConnect = arguments.Length > 2 ? Arg(2) : 0;

                    bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setarstatus"></a>

[Українська](UO-Commands-26#entry-api-uo-setarstatus) · [Русский](RU-UO-Commands-27#entry-api-uo-setarstatus) · [English](EN-UO-Commands-21#entry-api-uo-setarstatus) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setarstatus) · [Français](FR-UO-Commands-22#entry-api-uo-setarstatus) · [Italiano](IT-UO-Commands-22#entry-api-uo-setarstatus) · [Español](ES-UO-Commands-22#entry-api-uo-setarstatus) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setarstatus) · [日本語](JA-UO-Commands-24#entry-api-uo-setarstatus) · [한국어](KO-UO-Commands-23#entry-api-uo-setarstatus)

<a name="entry-api-uo-setarstatus-uosetarstatus"></a>
## UO.SetARStatus

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-setarstatus-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetARStatus(object? value);
```

啟用或停用自動重新連線。

<a name="entry-api-uo-setarstatus-參數"></a>
### 參數

- `value` - 0 關閉；任何非零整數包括。

<a name="entry-api-uo-setarstatus-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-setarstatus-行為"></a>
### 行為

- Bridge.SetAutoReconnect 更改自動重連設定。該值被解釋為啟用！ = 0；沒有立即登入/登出伺服器。
- 更改客戶端設定。該值不是連接測試的結果，並且不確認伺服器的處理。

<a name="entry-api-uo-setarstatus-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-setarstatus-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetARStatus");
UO.SetARStatus(1);
```

<a name="entry-api-uo-setarstatus-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 啟用或停用自動重新連線。

```csharp
UO.SetARStatus(1);
```

<a name="entry-api-uo-setarstatus-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge.SetAutoReconnect 更改自動重連設定。該值被解釋為啟用！ = 0；沒有立即登入/登出伺服器。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetARStatus(0);
    return null;
}
```

<a name="entry-api-uo-setarstatus-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 更改客戶端設定。該值不是連接測試的結果，並且不確認伺服器的處理。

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
        UO.SetARStatus(mode);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setarstatus-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-setarstatus-uosetarstatusvalue--uosetarstatusany"></a>
#### `UO.SetARStatus(value)` — `UO.SetARStatus(Any)`

**參數:** `value` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-C#helper-c6ffe5e0aa185b36).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoReconnect`](ZH-TW-Runtime-Helpers-C#helper-ccaa8e29ddc5215f): `bridge.SetAutoReconnect(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setarstatus": bridge.SetAutoReconnect(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setarm"></a>

[Українська](UO-Commands-26#entry-api-uo-setarm) · [Русский](RU-UO-Commands-27#entry-api-uo-setarm) · [English](EN-UO-Commands-21#entry-api-uo-setarm) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setarm) · [Français](FR-UO-Commands-23#entry-api-uo-setarm) · [Italiano](IT-UO-Commands-22#entry-api-uo-setarm) · [Español](ES-UO-Commands-22#entry-api-uo-setarm) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setarm) · [日本語](JA-UO-Commands-24#entry-api-uo-setarm) · [한국어](KO-UO-Commands-23#entry-api-uo-setarm)

<a name="entry-api-uo-setarm-uosetarm"></a>
## UO.SetArm

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-setarm-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetArm(object? name);
```

記得命名集中當前的武器和盾牌。

<a name="entry-api-uo-setarm-參數"></a>
### 參數

- `name` — 集合的字串名稱，例如「旅行」或「戰鬥」。名稱不區分大小寫。服裝和武器套裝分開存放：兩者允許使用相同的名稱。這不是 ID 的東西或檔名。只有SetDress允許沒有名稱：然後為DressSavedSet/EquipDressSet記錄一個單獨的集合。

<a name="entry-api-uo-setarm-傳回值"></a>
### 傳回值

void - 无值。使用單獨的線路撥打電話；不要分配結果或將其與true進行比較。儲存和刪除會更改條目，而不是設備。

<a name="entry-api-uo-setarm-行為"></a>
### 行為

- 服裝：層數3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24。武器：僅限1和2。頭髮、鬍鬚、背包、動物和銀行不包含在這些套裝中。
- 具體的serial已經加載的東西都記錄在自己的層中。再次儲存相同的名稱會取代該條目。空層也有意義：當恢復時，相應的佔用層將被釋放到自己的背包中。因此，已儲存的完全空集會從其圖層中刪除內容。
- 此集合儲存在運行時狀態中。呼叫本身不會建立文件，也不保證該集將被傳輸到另一個設定檔或新的運行時。首先，將所需的集合儲存為其使用狀態。載入/保存客戶端的一般狀態是一個單獨的機制。
- [UO.SetDress](ZH-TW-UO-Commands-20#entry-api-uo-setdress) · [UO.Dress](ZH-TW-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](ZH-TW-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](ZH-TW-UO-Commands-20#entry-api-uo-setarm) · [UO.Arm](ZH-TW-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](ZH-TW-UO-Commands-05#entry-api-uo-dressspeed)
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="entry-api-uo-setarm-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-setarm-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetArm");
UO.SetArm("battle");
```

<a name="entry-api-uo-setarm-1直接使用-直接腳本"></a>
#### 1。直接使用-直接腳本

**參數與執行流程：**

- 照片是現在拍攝的，當時必要的東西已經穿上了。挑戰不裝備背包中的物品。

```csharp
UO.SetArm("battle");
```

<a name="entry-api-uo-setarm-2名稱和查詢模式---腳本功能"></a>
#### 2。名稱和查詢模式 - 腳本功能

**參數與執行流程：**

- 不同的儲存庫中使用相同的名稱。 SetDress()也单独存储未命名集合；它不是对以前记录的名称的选择。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetArm("battle");
    UO.SetDress("battle");
    return null;
}
```

<a name="entry-api-uo-setarm-3完整的幫助程序腳本---腳本類"></a>
#### 3。完整的幫助程序腳本 - 腳本類

**參數與執行流程：**

- SaveIfReady 檢查控制層：3 - 鞋子用於衣服，1 - 右手用於武器。如果為空，則不會覆蓋快照。回傳的1/0屬於助手，而非SetDress/SetArm。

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
        return SaveIfReady("battle");
        return null;
    }

    dynamic SaveIfReady(dynamic name)
    {
        if (Truth(UO.ObjAtLayerEx(1, UO.Self()) == 0))
        {
            return 0;
        }

        UO.SetArm(name);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setarm-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-setarm-uosetarmname--uosetarmstring"></a>
#### `UO.SetArm(name)` — `UO.SetArm(String)`

**參數:** `name` (String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.SetArm`](ZH-TW-Runtime-Helpers-6#helper-6bf1c344a711cfab).
- [`InjectionScript.Runtime.InjectionApiUO.SetEquip`](ZH-TW-Runtime-Helpers-3#helper-3f3fc06f0774abbf): `SetEquip(name, armSets, weaponLayers, "Arm set.")`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetArm(string name)

            => SetEquip(name, armSets, weaponLayers, "Arm set.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setautobuydelay"></a>

<a name="entry-api-uo-setautobuydelay-uo-setautobuydelay"></a>
<a name="entry-api-uo-setautobuydelay-uosetautobuydelay"></a>
## UO.SetAutoBuyDelay

[進入點實作](ZH-TW-Runtime-Entry-Points#entry-uo-setautobuydelay)

[Українська](UO-Topic-shops-vendors#uo-setautobuydelay) · [English](EN-UO-Topic-shops-vendors#uo-setautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uo-setautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-setautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uo-setautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-setautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uo-setautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-setautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uo-setautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uo-setautobuydelay)

<a name="entry-api-uo-setautobuydelay-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetAutoBuyDelay(object? value);
```

<a name="entry-api-uo-setautobuydelay-用途"></a>
### 用途

自動購買延遲.

<a name="entry-api-uo-setautobuydelay-參數"></a>
### 參數

`value` — 自動購買延遲. 毫秒. `0…65535`.

<a name="entry-api-uo-setautobuydelay-傳回值"></a>
### 傳回值

`void`.

預設值: `3`.

<a name="entry-api-uo-setautobuydelay-作用範圍"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="entry-api-uo-setautobuydelay-實際行為"></a>
### 實際行為

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

控制器處理伺服器實際傳來的商人報價，套用數量／價格限制並傳送購買／出售請求。讀取不會開啟交易。延遲在請求之後排定，不是 Wait，也不重排既有期限。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="entry-api-uo-setautobuydelay-獨立範例"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
int delay = Convert.ToInt32(UO.GetAutoBuyDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoBuyDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoBuyDelay());
UO.SetAutoBuyDelay(0);
UO.Print("No extra delay: " + UO.GetAutoBuyDelay());
```

<a name="entry-api-uo-setautobuydelay-透過聊天"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,SetAutoBuyDelay 0
```


<a name="entry-api-uo-setautoselldelay"></a>

<a name="entry-api-uo-setautoselldelay-uo-setautoselldelay"></a>
<a name="entry-api-uo-setautoselldelay-uosetautoselldelay"></a>
## UO.SetAutoSellDelay

[進入點實作](ZH-TW-Runtime-Entry-Points#entry-uo-setautoselldelay)

[Українська](UO-Topic-shops-vendors#uo-setautoselldelay) · [English](EN-UO-Topic-shops-vendors#uo-setautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uo-setautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-setautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uo-setautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-setautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uo-setautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-setautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uo-setautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uo-setautoselldelay)

<a name="entry-api-uo-setautoselldelay-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetAutoSellDelay(object? value);
```

<a name="entry-api-uo-setautoselldelay-用途"></a>
### 用途

自動出售延遲.

<a name="entry-api-uo-setautoselldelay-參數"></a>
### 參數

`value` — 自動出售延遲. 毫秒. `0…65535`.

<a name="entry-api-uo-setautoselldelay-傳回值"></a>
### 傳回值

`void`.

預設值: `3`.

<a name="entry-api-uo-setautoselldelay-作用範圍"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="entry-api-uo-setautoselldelay-實際行為"></a>
### 實際行為

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

控制器處理伺服器實際傳來的商人報價，套用數量／價格限制並傳送購買／出售請求。讀取不會開啟交易。延遲在請求之後排定，不是 Wait，也不重排既有期限。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="entry-api-uo-setautoselldelay-獨立範例"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
int delay = Convert.ToInt32(UO.GetAutoSellDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoSellDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoSellDelay());
UO.SetAutoSellDelay(0);
UO.Print("No extra delay: " + UO.GetAutoSellDelay());
```

<a name="entry-api-uo-setautoselldelay-透過聊天"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,SetAutoSellDelay 0
```


<a name="entry-api-uo-setbadlocation"></a>

[Українська](UO-Commands-27#entry-api-uo-setbadlocation) · [Русский](RU-UO-Commands-27#entry-api-uo-setbadlocation) · [English](EN-UO-Commands-21#entry-api-uo-setbadlocation) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setbadlocation) · [Français](FR-UO-Commands-23#entry-api-uo-setbadlocation) · [Italiano](IT-UO-Commands-22#entry-api-uo-setbadlocation) · [Español](ES-UO-Commands-22#entry-api-uo-setbadlocation) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setbadlocation) · [日本語](JA-UO-Commands-24#entry-api-uo-setbadlocation) · [한국어](KO-UO-Commands-23#entry-api-uo-setbadlocation)

<a name="entry-api-uo-setbadlocation-uosetbadlocation"></a>
## UO.SetBadLocation

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-setbadlocation-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetBadLocation(object? x, object? y);
```

將 X/Y 加入以下路線 MoveXY、MoveXYZ 和請求 GetPathArray/GetPathArray3D 的禁止單元格清單中。

<a name="entry-api-uo-setbadlocation-參數"></a>
### 參數

- `x` — 排除單元格的世界 X。
- `y` — 排除單元格的世界 Y。

<a name="entry-api-uo-setbadlocation-傳回值"></a>
### 傳回值

void - 無回傳值。使用單獨的線路撥打電話；它不是 true/false 或步數。

<a name="entry-api-uo-setbadlocation-行為"></a>
### 行為

- 鑰匙由X/Y、無卡和Z組成。座標必須是0..65535以內的整數；超出範圍會導致腳本錯誤。
- 禁止適用於呼叫腳本的運行時。新的路由或請求會收到它的快照。已運行的路線會保存其快照，包括內部重新計算。更改清單後，開始新的路線。
- 這不是地圖更改：正常的手動移動和其他運行路線不會受到此禁令。你可以離開原來的方塊，即使它被標記為禁止。
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="entry-api-uo-setbadlocation-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-setbadlocation-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetBadLocation");
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
```

<a name="entry-api-uo-setbadlocation-1從計算中排除相鄰單元格---直接腳本"></a>
#### 1。從計算中排除相鄰單元格 - 直接腳本

**參數與執行流程：**

- X/Y - 角色東邊的儲存格。
- 如果可以遍歷，則返回另一個完整路徑；角色不動。

```csharp
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
UO.Print(Convert.ToString(ArrayLength(path)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-setbadlocation-2新增兩個單元格---腳本函數"></a>
#### 2。新增兩個單元格 - 腳本函數

**參數與執行流程：**

- 每次呼叫都會新增一對 X/Y。
- 重複一對不會產生第二個單獨的禁令； Z 不是參數。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetBadLocation(1445, 1690);
    UO.SetBadLocation(1445, 1691);
    return null;
}
```

<a name="entry-api-uo-setbadlocation-3在相鄰單元格中設置已知障礙---場景類"></a>
#### 3。在相鄰單元格中設置已知障礙 - 場景類

**參數與執行流程：**

- 將座標替換為真正無法通過的單元格。該命令設定本地路線數據，並且不會在世界中創建物件。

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
        int x = UO.GetX() + 1;
        int y = UO.GetY();
        UO.SetBadLocation(x, y);
        UO.Print($"Marked known blocked location: {x},{y}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setbadlocation-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-setbadlocation-uosetbadlocationx-y--uosetbadlocationanyany"></a>
#### `UO.SetBadLocation(x, y)` — `UO.SetBadLocation(Any,Any)`

**參數:** `x` (Any), `y` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-1#helper-1f983c64867d67ed).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setbadlocation":

                {

                    int x = Arg(0), y = Arg(1);

                    if (x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue)

                        throw new NativeSubrutineException("UO.SetBadLocation requires world X/Y in 0..65535.");

                    state.BadLocations.Add(x + "," + y);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setbadobject"></a>

[Українська](UO-Commands-27#entry-api-uo-setbadobject) · [Русский](RU-UO-Commands-27#entry-api-uo-setbadobject) · [English](EN-UO-Commands-21#entry-api-uo-setbadobject) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setbadobject) · [Français](FR-UO-Commands-23#entry-api-uo-setbadobject) · [Italiano](IT-UO-Commands-22#entry-api-uo-setbadobject) · [Español](ES-UO-Commands-22#entry-api-uo-setbadobject) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setbadobject) · [日本語](JA-UO-Commands-24#entry-api-uo-setbadobject) · [한국어](KO-UO-Commands-23#entry-api-uo-setbadobject)

<a name="entry-api-uo-setbadobject-uosetbadobject"></a>
## UO.SetBadObject

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-setbadobject-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetBadObject(object? objType, object? color, object? radius);
```

從以下路徑中排除並查詢由graphic和hue所選的載入世界物件周圍的單元格路徑。

<a name="entry-api-uo-setbadobject-參數"></a>
### 參數

- `objType` - 項目的圖形/type，0..65535。 0xFFFF 或 -1 允許任何型別。這不是serial特定實例。
- `color` — 項目的色調，0..65535。 0xFFFF或-1允許任何顏色； 0 恰好意味著 hue 0。
- `radius` — 單元內的半徑，0..255 包括在內。 0 排除項目單元格。 R 排除其周圍的方形 max(abs(dx),abs(dy)) <= R，包括對角線單元格。

<a name="entry-api-uo-setbadobject-傳回值"></a>
### 傳回值

void - 無回傳值。使用單獨的線路撥打電話；它不是 true/false 或步數。

<a name="entry-api-uo-setbadobject-行為"></a>
### 行為

- 需要參數。不適當的範圍會導致腳本錯誤，而不是靜默數字截斷。
- 規則在目前運行時累積。組合匹配規則：最大半徑應用於一項。 ClearBadObjectList 刪除了所有這些規則。
- 考慮使用 Container=0 載入的動態項目，包括用戶端可存取的門。此過濾器不會選擇容器內的項目、NPC 和地圖靜態資料。對於字元使用avoidMobiles，對於單一單元格使用SetBadLocation。
- 當您啟動 MoveXY/MoveXYZ 或 GetPathArray/GetPathArray3D 時，將建立專案的規則和位置的快照。世界和清單的進一步改變不會改變這個快照；新的發射會收到新的資料。
- 過濾器不會向伺服器發送任何內容，不會強制關閉的容器載入內容，也不會更改手動移動。 X/Y 規則沒有單獨的 Z 限制。
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="entry-api-uo-setbadobject-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-setbadobject-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetBadObject");
UO.SetBadObject(0x398C, 0xFFFF, 1);
```

<a name="entry-api-uo-setbadobject-1繞過某種類型的物件---直接腳本"></a>
#### 1。繞過某種類型的物件 - 直接腳本

**參數與執行流程：**

- ObjType=0x398C - 範例graphic：替換為伺服器上的障礙物類型。 Color=0xFFFF選擇任意顏色； Radius=1 消除每個匹配項周圍的 3×3 正方形。


<a name="entry-api-uo-setbadobject-2檢查路徑的顏色準確無需移動---腳本功能"></a>
#### 2。檢查路徑的顏色準確，無需移動 - 腳本功能

**參數與執行流程：**

- Color=0x0044 僅選擇 hue，Radius=0 僅排除該項目所佔用的單元格。 ClearBadObjectList 刪除了先前的類型和顏色規則。
- GetPathArray 回傳條目 [x,y,z]，包括原點。空數組意味著在給定當前約束的情況下沒有完整路徑。角色仍留在原地。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, 0x0044, 0);
    var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
    UO.Print("Path records: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-setbadobject-3暫時排除世界上任何物體的單元格---腳本類"></a>
#### 3。暫時排除世界上任何物體的單元格 - 腳本類

**參數與執行流程：**

- ObjType=-1 和 Color=-1 都是通配符。 Radius=0 排除所有加載的世界物品的單元格，但不排除 NPC 或袋子中的內容。
- 清理適用於未來的請求。已接收到的路徑被保存；這是座標數組，而不是活動路線。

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
        UO.SetBadObject(-1, -1, 0);
        var path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), true, 0);
        UO.ClearBadObjectList();
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setbadobject-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-setbadobject-uosetbadobjectobjtype-color-radius--uosetbadobjectanyanyany"></a>
#### `UO.SetBadObject(objType, color, radius)` — `UO.SetBadObject(Any,Any,Any)`

**參數:** `objType` (Any), `color` (Any), `radius` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-C#helper-c95131d0d6e60f0d).
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ZH-TW-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setbadobject":

                {

                    int type = ResolveType(arguments[0]), hue = Arg(1), radius = Arg(2);

                    if (type < -1 || type > ushort.MaxValue || hue < -1 || hue > ushort.MaxValue || radius < 0 || radius > byte.MaxValue)

                        throw new NativeSubrutineException("UO.SetBadObject requires type/color 0..65535 (or -1) and radius 0..255.");

                    state.BadObjects.Add(type + "," + hue + "," + radius);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setcatchbag"></a>

[Українська](UO-Commands-27#entry-api-uo-setcatchbag) · [Русский](RU-UO-Commands-27#entry-api-uo-setcatchbag) · [English](EN-UO-Commands-21#entry-api-uo-setcatchbag) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setcatchbag) · [Français](FR-UO-Commands-23#entry-api-uo-setcatchbag) · [Italiano](IT-UO-Commands-22#entry-api-uo-setcatchbag) · [Español](ES-UO-Commands-22#entry-api-uo-setcatchbag) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setcatchbag) · [日本語](JA-UO-Commands-24#entry-api-uo-setcatchbag) · [한국어](KO-UO-Commands-23#entry-api-uo-setcatchbag)

<a name="entry-api-uo-setcatchbag-uosetcatchbag"></a>
## UO.SetCatchBag

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-setcatchbag-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetCatchBag();
void UO.SetCatchBag(object? container);
```

<a name="entry-api-uo-setcatchbag-參數"></a>
### 參數

- `container` — 容器的序號，其保存的名稱「backpack」或「my」。 0 取消分配。如果沒有參數，則使用 lastobject - 最後應用的對象，而不是重置。如果名稱未解析為正數serial，則分配將被刪除。安裝本身不會檢查伺服器可用性和物件遷移的適用性。

<a name="entry-api-uo-setcatchbag-傳回值"></a>
### 傳回值

void：無回傳值。如果 UO.SetCatchBag(...)，則不能使用 var 結果 = UO.SetCatchBag(...)，或期望數字 1 作為確認。實際的移動由單獨的命令執行，例如Grab。

<a name="entry-api-uo-setcatchbag-行為"></a>
### 行為

- UO.SetCatchBag()和UO.SetReceivingContainer()具有不同的不帶參數的形式值：第一個採用lastobject，第二個重置容器。
- 明確重設：UO.UnsetCatchBag()、UO.UnsetReceivingContainer() 或 UO.SetCatchBag(0)。重置後，Grab 將使用其背包，無需單獨分配。
- 設定serial並不意味著伺服器將允許該項目放置在那裡。在實際傳輸過程中會檢查距離、存在性和可用性。
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="entry-api-uo-setcatchbag-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-setcatchbag-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetCatchBag");
UO.SetCatchBag();
```

<a name="entry-api-uo-setcatchbag-1明確分配你的背包---直接腳本"></a>
#### 1。明確分配你的背包 - 直接腳本

**參數與執行流程：**

- 單一容器參數接收字串“backpack”。運行時允許它在你的背包的serial中。
- 該呼叫寫在單獨的行上，沒有 var 結果，因為它會傳回 Unit。訊息Print描述了設置，並不確認項目的傳輸。

```csharp
var destination = "backpack";
UO.SetCatchBag(destination);
UO.Print("Receiving container: own backpack");
```

<a name="entry-api-uo-setcatchbag-2選擇上次使用的容器---腳本功能"></a>
#### 2。選擇上次使用的容器 - 腳本功能

**參數與執行流程：**

- 此重載沒有參數：內部名稱為lastobject。
- 空括號並不意味著重置。只需雙擊即可預先選擇適當的容器。實際攜帶包的可用性取決於遊戲的當前狀態。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetCatchBag();
    UO.Print("Destination taken from lastobject");
    return null;
}
```

<a name="entry-api-uo-setcatchbag-3設定特定的serial然後返回預設目的地-腳本類"></a>
#### 3。設定特定的serial，然後返回預設目的地-腳本類

**參數與執行流程：**

- 在第一次呼叫中，container=bag 包含十六進位字串 serial。 0x40001234是一個例子，你需要將其替換為你自己的值。
- 在第二次呼叫中，container=0取消分配它。以下沒有明確容器的 Grab 使用背包。
- 重設位於預期進位區塊之後。設定和重置不會傳回結果，也不會自行移動項目。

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
        var bag = "0x40001234";
        UO.SetCatchBag(bag);
        UO.Print("Configured destination: " + bag);
        UO.SetCatchBag(0);
        UO.Print("Destination reset to the normal backpack fallback");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setcatchbag-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-setcatchbag-uosetcatchbag--uosetcatchbag"></a>
#### `UO.SetCatchBag()` — `UO.SetCatchBag()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-5#helper-500e871f74be673c).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](ZH-TW-Runtime-Helpers-9#helper-9e425a6d23b4daea): `SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject")`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setcatchbag":

                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");

                    break;
```

<a name="entry-api-uo-setcatchbag-uosetcatchbagcontainer--uosetcatchbagany"></a>
#### `UO.SetCatchBag(container)` — `UO.SetCatchBag(Any)`

**參數:** `container` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-5#helper-500e871f74be673c).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](ZH-TW-Runtime-Helpers-9#helper-9e425a6d23b4daea): `SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject")`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setcatchbag":

                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setclassmask"></a>

[Українська](UO-Commands-27#entry-api-uo-setclassmask) · [Русский](RU-UO-Commands-27#entry-api-uo-setclassmask) · [English](EN-UO-Commands-21#entry-api-uo-setclassmask) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setclassmask) · [Français](FR-UO-Commands-23#entry-api-uo-setclassmask) · [Italiano](IT-UO-Commands-22#entry-api-uo-setclassmask) · [Español](ES-UO-Commands-22#entry-api-uo-setclassmask) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setclassmask) · [日本語](JA-UO-Commands-24#entry-api-uo-setclassmask) · [한국어](KO-UO-Commands-23#entry-api-uo-setclassmask)

<a name="entry-api-uo-setclassmask-uosetclassmask"></a>
## UO.SetClassMask

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-setclassmask-c-簽章"></a>
### C# 簽章

```csharp
int UO.SetClassMask(object? name, object? required);
int UO.SetClassMask(object? name, object? required, object? forbidden);
```

建立 classMask 的自訂裝置類別或將其替換為 UO.AttackNearest。你選擇一個名字和graphic/type東西；不需要內建職位名稱。

<a name="entry-api-uo-setclassmask-參數"></a>
### 參數

- `name` — 包含您姓名的非空字串，例如「DTMH」、「my_group」、「archer_with_shield」。大小寫並不重要，邊緣周圍的空間被刪除。 | , ;禁止：這些是優先權分隔符號。 any/all/-1 保留用於停用過濾器。
- `required` — 一個 type，替代方案的平面數組或強制組的數組。每組都是 type 或平面數組。每組至少需要一件東西；不允許空的必需組。每個type都是一個int/數字/十六進位字串1..65534。不接受比組數組更深的嵌套。這些是graphic的東西，不是serial也不是body字符。
- `forbidden` — 可選的 type 或非法類型的平面數組。預設沒有違禁物品；也允許使用空數組。如果佩戴任何此類物品，則該規則不符。相同的邊界1..65534; -1/此處不接受任何內容。完全禁止強制組的所有替代方案是不可能的。

<a name="entry-api-uo-setclassmask-傳回值"></a>
### 傳回值

int 1 - 規則已檢查並記錄。無效的類型/名稱/空的必需群組/不一致會導致腳本錯誤，可以透過 try/CATCH 捕獲；先前的規則仍然存在。不返回serial或找到的字符，並且不發動攻擊。

<a name="entry-api-uo-setclassmask-行為"></a>
### 行為

- 該名稱是自訂標籤，而不是伺服器職業。您可以將規則稱為 DTMH、my_group 或任何其他單字。引擎不會透過角色名稱確定伺服器上的技能/等級。
- 在必需的情況下，一個 type 或平面數組至少意味著列表中的一項。一組組意味著：每個組中至少需要一件東西。例如，[皮革，法杖]需要皮革和法杖。這是一組替代品，並不要求穿著列出的整個衣櫃。
- 任何因禁止佩戴的物品都會將該角色排除在此規則之外，即使滿足了要求的物品。皮革加禁鏈不符合皮革規則。其他規則仍在測試中。
- 僅計算在1..24 層佩戴的裝載物品（背包21 除外）。背包/胸部、支架25、雜誌26..28和銀行29的內容不被視為服裝。比較graphic/type；這裡沒有使用serial、名稱和hue這些東西。
- 如果沒有載入適當的設備，則清單不符。如果伺服器尚未傳送設備，則本機資料中不存在禁止項並不能證明其在伺服器上不存在。客戶端不會猜測隱藏資料。
- 規則屬於一個運行時腳本，包括其函數和包含；不會轉移到其他獨立啟動，也不會保存在設定檔中。再次開始時，請重新定義它們，例如透過一般設定流程。只有在新資料完全驗證後，重複的SetClassMask才會取代同名規則。
- 數組在註冊期間被複製。改變原始數組並不會改變規則：重複SetClassMask。多個匹配規則依照classMask中名字的順序解析。沒有標準的服務生服裝桌。

<a name="entry-api-uo-setclassmask-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-setclassmask-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.SetClassMask("simple_sword", 0x0F5E);
UO.Print("SetClassMask: " + Convert.ToString(result));
```

<a name="entry-api-uo-setclassmask-1-dtmh自己的無鏈皮膚-直接腳本"></a>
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

<a name="entry-api-uo-setclassmask-2你的名字你的東西和攻擊順序腳本的功能"></a>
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

<a name="entry-api-uo-setclassmask-3透過變數宣告所需的全套類型---腳本類"></a>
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

<a name="entry-api-uo-setclassmask-4在下次攻擊之前按照規則更換衣服---直接腳本"></a>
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
<a name="entry-api-uo-setclassmask-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-setclassmask-uosetclassmaskname-required--uosetclassmaskanyany"></a>
#### `UO.SetClassMask(name, required)` — `UO.SetClassMask(Any,Any)`

**參數:** `name` (Any), `required` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [SetClassMask]`](ZH-TW-Runtime-Helpers-3#helper-301bc1ded0b9d173).
- [`InjectionScript.Runtime.InjectionApiUO.SetClassMask`](ZH-TW-Runtime-Helpers-3#helper-3d406969f53fec95): `SetClassMask(args)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(SetClassMask(args))
```

<a name="entry-api-uo-setclassmask-uosetclassmaskname-required-forbidden--uosetclassmaskanyanyany"></a>
#### `UO.SetClassMask(name, required, forbidden)` — `UO.SetClassMask(Any,Any,Any)`

**參數:** `name` (Any), `required` (Any), `forbidden` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [SetClassMask]`](ZH-TW-Runtime-Helpers-3#helper-301bc1ded0b9d173).
- [`InjectionScript.Runtime.InjectionApiUO.SetClassMask`](ZH-TW-Runtime-Helpers-3#helper-3d406969f53fec95): `SetClassMask(args)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(SetClassMask(args))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setcontextmenuhook"></a>

[Українська](UO-Commands-27#entry-api-uo-setcontextmenuhook) · [Русский](RU-UO-Commands-27#entry-api-uo-setcontextmenuhook) · [English](EN-UO-Commands-21#entry-api-uo-setcontextmenuhook) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setcontextmenuhook) · [Français](FR-UO-Commands-23#entry-api-uo-setcontextmenuhook) · [Italiano](IT-UO-Commands-22#entry-api-uo-setcontextmenuhook) · [Español](ES-UO-Commands-22#entry-api-uo-setcontextmenuhook) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setcontextmenuhook) · [日本語](JA-UO-Commands-24#entry-api-uo-setcontextmenuhook) · [한국어](KO-UO-Commands-23#entry-api-uo-setcontextmenuhook)

<a name="entry-api-uo-setcontextmenuhook-uosetcontextmenuhook"></a>
## UO.SetContextMenuHook

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-setcontextmenuhook-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetContextMenuHook(object? menuID, object? entryNumber);
```

註冊上下文選單項目的一次性選擇。

<a name="entry-api-uo-setcontextmenuhook-參數"></a>
### 參數

- `menuID` — 選單物件的序列，簡化為uint； 0 適合任何 serial。這不是伺服器阿甘ID。
- `entryNumber`－零點索引；負值將停用掛起的上下文掛鉤。 0..GetArrayLength(UO.GetContextMenu())-1。

<a name="entry-api-uo-setcontextmenuhook-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-setcontextmenuhook-行為"></a>
### 行為

- Bridge將資料傳遞到_manager.SetContextMenuHook，其中儲存_contextMenuSerial/_contextMenuEntry。 ProcessMenuHooks 處理程序等待現有的符合上下文選單。
- 如果SelectBadNewbieItem成功，則字段被清除為0/-1。此設定器不需要選單：單獨使用RequestContextMenu。呼叫本身不會阻止或確認伺服器操作。

<a name="entry-api-uo-setcontextmenuhook-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-setcontextmenuhook-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetContextMenuHook");
UO.SetContextMenuHook(0, 0);
```

<a name="entry-api-uo-setcontextmenuhook-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 註冊上下文選單項目的一次性選擇。

```csharp
UO.SetContextMenuHook(0, 0);
```

<a name="entry-api-uo-setcontextmenuhook-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge將資料傳遞到_manager.SetContextMenuHook，其中儲存_contextMenuSerial/_contextMenuEntry。 ProcessMenuHooks 處理程序等待現有的符合上下文選單。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    UO.SetContextMenuHook(UO.Hex2Int(id), 0);
    UO.RequestContextMenu(id);
    return null;
}
```

<a name="entry-api-uo-setcontextmenuhook-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 如果SelectBadNewbieItem成功，則字段被清除為0/-1。此設定器不需要選單：單獨使用RequestContextMenu。呼叫本身不會阻止或確認伺服器操作。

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
        UO.SetContextMenuHook(0, -1);
        UO.Print(UO.GetContextMenu());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setcontextmenuhook-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-setcontextmenuhook-uosetcontextmenuhookmenuid-entrynumber--uosetcontextmenuhookanyany"></a>
#### `UO.SetContextMenuHook(menuID, entryNumber)` — `UO.SetContextMenuHook(Any,Any)`

**參數:** `menuID` (Any), `entryNumber` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-7#helper-74c7c5f8331e76b1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetContextMenuHook`](ZH-TW-Runtime-Helpers-2#helper-2cf5f101752a3007): `bridge.SetContextMenuHook(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setcontextmenuhook": bridge.SetContextMenuHook(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setdefault"></a>

[Українська](UO-Commands-27#entry-api-uo-setdefault) · [Русский](RU-UO-Commands-27#entry-api-uo-setdefault) · [English](EN-UO-Commands-21#entry-api-uo-setdefault) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setdefault) · [Français](FR-UO-Commands-23#entry-api-uo-setdefault) · [Italiano](IT-UO-Commands-22#entry-api-uo-setdefault) · [Español](ES-UO-Commands-22#entry-api-uo-setdefault) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setdefault) · [日本語](JA-UO-Commands-24#entry-api-uo-setdefault) · [한국어](KO-UO-Commands-23#entry-api-uo-setdefault)

<a name="entry-api-uo-setdefault-uosetdefault"></a>
## UO.SetDefault

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-setdefault-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetDefault(object? name, object? @object);
```

在運行時狀態儲存命名別名serial。

<a name="entry-api-uo-setdefault-參數"></a>
### 參數

- `name` — 將別名命名為文本，大小寫處理物件字典。
- `object` — 透過 Arg/GetObject 的串列/別名。名稱和 serial 按此順序排列。

<a name="entry-api-uo-setdefault-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-setdefault-行為"></a>
### 行為

- ExecuteLegacyManualAlias 呼叫 state.Objects.Set(Text(0),Arg(1))。沒有互動選擇； serial的存在尚未被驗證。
- 這是記錄物件名稱，而不是重置設定檔或將所有設定更改為預設值。在後續呼叫中，別名將再次解析。
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="entry-api-uo-setdefault-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-setdefault-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetDefault");
UO.SetDefault("manualObject", UO.Self());
```

<a name="entry-api-uo-setdefault-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 在運行時狀態儲存命名別名serial。

```csharp
UO.SetDefault("manualObject", UO.Self());
```

<a name="entry-api-uo-setdefault-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias 呼叫 state.Objects.Set(Text(0),Arg(1))。沒有互動選擇； serial的存在尚未被驗證。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetDefault("manualBag", UO.Backpack());
    UO.Print(UO.GetSerial("manualBag"));
    return null;
}
```

<a name="entry-api-uo-setdefault-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 這是記錄物件名稱，而不是重置設定檔或將所有設定更改為預設值。在後續呼叫中，別名將再次解析。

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.SetDefault("manualTarget", id);
            UO.Print(UO.GetName("manualTarget"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setdefault-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-setdefault-uosetdefaultname-object--uosetdefaultanyany"></a>
#### `UO.SetDefault(name, object)` — `UO.SetDefault(Any,Any)`

**參數:** `name` (Any), `object` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-1#helper-1d212f3bf5c64e7c).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](ZH-TW-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ZH-TW-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setdefault":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setdress"></a>

[Українська](UO-Commands-27#entry-api-uo-setdress) · [Русский](RU-UO-Commands-27#entry-api-uo-setdress) · [English](EN-UO-Commands-21#entry-api-uo-setdress) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setdress) · [Français](FR-UO-Commands-23#entry-api-uo-setdress) · [Italiano](IT-UO-Commands-22#entry-api-uo-setdress) · [Español](ES-UO-Commands-22#entry-api-uo-setdress) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setdress) · [日本語](JA-UO-Commands-24#entry-api-uo-setdress) · [한국어](KO-UO-Commands-23#entry-api-uo-setdress)

<a name="entry-api-uo-setdress-uosetdress"></a>
## UO.SetDress

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-setdress-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetDress();
void UO.SetDress(object? name);
```

記住目前穿著的衣服和盔甲以供後續修復。

<a name="entry-api-uo-setdress-參數"></a>
### 參數

- `name` — 集合的字串名稱，例如「旅行」或「戰鬥」。名稱不區分大小寫。服裝和武器套裝分開存放：兩者允許使用相同的名稱。這不是 ID 的東西或檔名。只有SetDress允許沒有名稱：然後為DressSavedSet/EquipDressSet記錄一個單獨的集合。

<a name="entry-api-uo-setdress-傳回值"></a>
### 傳回值

void - 无值。使用單獨的線路撥打電話；不要分配結果或將其與true進行比較。儲存和刪除會更改條目，而不是設備。

<a name="entry-api-uo-setdress-行為"></a>
### 行為

- 服裝：層數3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24。武器：僅限1和2。頭髮、鬍鬚、背包、動物和銀行不包含在這些套裝中。
- 具體的serial已經加載的東西都記錄在自己的層中。再次儲存相同的名稱會取代該條目。空層也有意義：當恢復時，相應的佔用層將被釋放到自己的背包中。因此，已儲存的完全空集會從其圖層中刪除內容。
- 此集合儲存在運行時狀態中。呼叫本身不會建立文件，也不保證該集將被傳輸到另一個設定檔或新的運行時。首先，將所需的集合儲存為其使用狀態。載入/保存客戶端的一般狀態是一個單獨的機制。
- [UO.SetDress](ZH-TW-UO-Commands-20#entry-api-uo-setdress) · [UO.Dress](ZH-TW-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](ZH-TW-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](ZH-TW-UO-Commands-20#entry-api-uo-setarm) · [UO.Arm](ZH-TW-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](ZH-TW-UO-Commands-05#entry-api-uo-dressspeed)
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="entry-api-uo-setdress-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-setdress-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetDress");
UO.SetDress();
```

<a name="entry-api-uo-setdress-1直接使用-直接腳本"></a>
#### 1。直接使用-直接腳本

**參數與執行流程：**

- 照片是現在拍攝的，當時必要的東西已經穿上了。挑戰不裝備背包中的物品。

```csharp
UO.SetDress("travel");
```

<a name="entry-api-uo-setdress-2名稱和查詢模式---腳本功能"></a>
#### 2。名稱和查詢模式 - 腳本功能

**參數與執行流程：**

- 不同的儲存庫中使用相同的名稱。 SetDress()也单独存储未命名集合；它不是对以前记录的名称的选择。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetArm("battle");
    UO.SetDress("battle");
    UO.SetDress();
    return null;
}
```

<a name="entry-api-uo-setdress-3完整的幫助程序腳本---腳本類"></a>
#### 3。完整的幫助程序腳本 - 腳本類

**參數與執行流程：**

- SaveIfReady 檢查控制層：3 - 鞋子用於衣服，1 - 右手用於武器。如果為空，則不會覆蓋快照。回傳的1/0屬於助手，而非SetDress/SetArm。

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
        return SaveIfReady("travel");
        return null;
    }

    dynamic SaveIfReady(dynamic name)
    {
        if (Truth(UO.ObjAtLayerEx(3, UO.Self()) == 0))
        {
            return 0;
        }

        UO.SetDress(name);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setdress-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-setdress-uosetdress--uosetdress"></a>
#### `UO.SetDress()` — `UO.SetDress()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-1#helper-14d3025f2415c2b5).
- [`InjectionScript.Runtime.InjectionApiUO.SetDress`](ZH-TW-Runtime-Helpers-C#helper-c9f216be81e799dd): `SetDress("__stealth_saved_set__")`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setdress": SetDress("__stealth_saved_set__"); return InjectionValue.Unit;
```

<a name="entry-api-uo-setdress-uosetdressname--uosetdressstring"></a>
#### `UO.SetDress(name)` — `UO.SetDress(String)`

**參數:** `name` (String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.SetDress`](ZH-TW-Runtime-Helpers-C#helper-c9f216be81e799dd).
- [`InjectionScript.Runtime.InjectionApiUO.SetEquip`](ZH-TW-Runtime-Helpers-3#helper-3f3fc06f0774abbf): `SetEquip(name, dressSets, dressLayers, "Clothing set.")`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetDress(string name)

            => SetEquip(name, dressSets, dressLayers, "Clothing set.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setdressspeed"></a>

[Українська](UO-Commands-27#entry-api-uo-setdressspeed) · [Русский](RU-UO-Commands-27#entry-api-uo-setdressspeed) · [English](EN-UO-Commands-21#entry-api-uo-setdressspeed) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setdressspeed) · [Français](FR-UO-Commands-23#entry-api-uo-setdressspeed) · [Italiano](IT-UO-Commands-22#entry-api-uo-setdressspeed) · [Español](ES-UO-Commands-22#entry-api-uo-setdressspeed) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setdressspeed) · [日本語](JA-UO-Commands-24#entry-api-uo-setdressspeed) · [한국어](KO-UO-Commands-23#entry-api-uo-setdressspeed)

<a name="entry-api-uo-setdressspeed-uosetdressspeed"></a>
## UO.SetDressSpeed

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-setdressspeed-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetDressSpeed(object? delayms);
```

在換衣服請求之間設定暫停。

<a name="entry-api-uo-setdressspeed-參數"></a>
### 參數

- `delayms` - int，毫秒。該值僅限於10..10000（含）。

<a name="entry-api-uo-setdressspeed-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-setdressspeed-行為"></a>
### 行為

- SetDressSpeed 保存狀態。 DressSpeed = max(10, min(10000, 延遲))。保存集的操作利用了這一點；伺服器允許的操作速度不會改變。
- 小於10的值變為10，大於10000的值變為10000。團隊不穿脫物品。
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="entry-api-uo-setdressspeed-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-setdressspeed-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetDressSpeed");
UO.SetDressSpeed(250);
```

<a name="entry-api-uo-setdressspeed-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 在換衣服請求之間設定暫停。

```csharp
UO.SetDressSpeed(250);
```

<a name="entry-api-uo-setdressspeed-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- SetDressSpeed 保存狀態。 DressSpeed = max(10, min(10000, 延遲))。保存集的操作利用了這一點；伺服器允許的操作速度不會改變。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetDressSpeed(0);
    UO.Print(UO.DressSpeed());
    return null;
}
```

<a name="entry-api-uo-setdressspeed-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 小於10的值變為10，大於10000的值變為10000。團隊不穿脫物品。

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
        UO.SetDressSpeed(20000);
        UO.Print(UO.DressSpeed());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setdressspeed-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-setdressspeed-uosetdressspeeddelayms--uosetdressspeedinteger"></a>
#### `UO.SetDressSpeed(delayms)` — `UO.SetDressSpeed(Integer)`

**參數:** `delayms` (Integer)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`](ZH-TW-Runtime-Helpers-C#helper-c1620738aec3f638).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetDressSpeed(int delayms) => state.DressSpeed = Math.Max(10, Math.Min(10_000, delayms));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-seteasyuo"></a>

[Українська](UO-Commands-27#entry-api-uo-seteasyuo) · [Русский](RU-UO-Commands-27#entry-api-uo-seteasyuo) · [English](EN-UO-Commands-21#entry-api-uo-seteasyuo) · [Deutsch](DE-UO-Commands-22#entry-api-uo-seteasyuo) · [Français](FR-UO-Commands-23#entry-api-uo-seteasyuo) · [Italiano](IT-UO-Commands-22#entry-api-uo-seteasyuo) · [Español](ES-UO-Commands-22#entry-api-uo-seteasyuo) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-seteasyuo) · [日本語](JA-UO-Commands-24#entry-api-uo-seteasyuo) · [한국어](KO-UO-Commands-23#entry-api-uo-seteasyuo)

<a name="entry-api-uo-seteasyuo-uoseteasyuo"></a>
## UO.SetEasyUO

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-seteasyuo-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetEasyUO(object? number, object? value);
```

將字串值寫入 Windows 登錄檔 EasyUO。

<a name="entry-api-uo-seteasyuo-參數"></a>
### 參數

- `number` — int 值編號，格式為double，不含 * 字首。
- `value` — 透過 ToString 發送文字；儲存為已傳送。

<a name="entry-api-uo-seteasyuo-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-seteasyuo-行為"></a>
### 行為

- 在 Windows 上，開啟/建立具有寫入權限的 HKCU\Software\EasyUO，SetValue(decimalNumber,value,RegistryValueKind.string)。在其他作業系統上，它會顯示一則訊息但不會記錄它。
- 這是目前使用者註冊表中的外部永久條目，不是作用域全域運行時，也不是遊戲serial。此功能不會隱藏註冊表存取錯誤。

<a name="entry-api-uo-seteasyuo-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-seteasyuo-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetEasyUO");
UO.SetEasyUO(9001, "manual-example");
```

<a name="entry-api-uo-seteasyuo-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 將字串值寫入 Windows 登錄檔 EasyUO。

```csharp
UO.SetEasyUO(9001, "manual-example");
```

<a name="entry-api-uo-seteasyuo-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 在 Windows 上，開啟/建立具有寫入權限的 HKCU\Software\EasyUO，SetValue(decimalNumber,value,RegistryValueKind.String)。在其他作業系統上，它會顯示一則訊息但不會記錄它。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetEasyUO(9001, "");
    return null;
}
```

<a name="entry-api-uo-seteasyuo-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 這是目前使用者註冊表中的外部永久條目，不是作用域全域運行時，也不是遊戲serial。此功能不會隱藏註冊表存取錯誤。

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
        UO.SetEasyUO(9001, "manual-example");
        UO.Print(UO.GetEasyUO(9001));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-seteasyuo-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-seteasyuo-uoseteasyuonumber-value--uoseteasyuoanyany"></a>
#### `UO.SetEasyUO(number, value)` — `UO.SetEasyUO(Any,Any)`

**參數:** `number` (Any), `value` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.SetEasyUO`](ZH-TW-Runtime-Helpers-A#helper-a3c6ad4e4efe6b33).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetEasyUO`](ZH-TW-Runtime-Helpers-5#helper-52a91cc86def7a37): `bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(number)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetEasyUO(InjectionValue number, InjectionValue value)

            => bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setevent"></a>

[Українська](UO-Commands-27#entry-api-uo-setevent) · [Русский](RU-UO-Commands-27#entry-api-uo-setevent) · [English](EN-UO-Commands-21#entry-api-uo-setevent) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setevent) · [Français](FR-UO-Commands-23#entry-api-uo-setevent) · [Italiano](IT-UO-Commands-22#entry-api-uo-setevent) · [Español](ES-UO-Commands-22#entry-api-uo-setevent) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setevent) · [日本語](JA-UO-Commands-25#entry-api-uo-setevent) · [한국어](KO-UO-Commands-23#entry-api-uo-setevent)

<a name="entry-api-uo-setevent-uosetevent"></a>
## UO.SetEvent

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-setevent-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetEvent(object? name, object? stateValue);
void UO.SetEvent(object? name, object? stateValue, object? repeatOrHandler);
void UO.SetEvent(object? nameValue, object? stateValue, object? repeatValue, object? subNameValue);
```

啟用或停用對角色狀態變化的監控，並允許您選擇一次性或重複反應。例如，您可以在死亡後取消一次剩餘目標，或收到有關耐力不足的警告。處理程序與條件分開指定；主腳本應該繼續執行UO.Wait。

<a name="entry-api-uo-setevent-參數"></a>
### 參數

- `name` — 具有以下五個名稱之一的字串：ChangeHitPoints、ChangeMana、ChangeStamina、Death、SeeNewPlayer。大小寫並不重要；前綴 ev 是可以接受的，例如 evChangeMana。邊緣周圍的空白被刪除。沒有事件的數字目錄；任意名稱不會建立新事件。
- `nameValue` — 事件名稱與名稱相同；這是四參數形式中第一個參數的名稱，而非可選值。
- `stateValue` - true/1 開啟監聽，false/0 取消訂閱。傳遞不帶引號的布林值。在數值轉換中，任何非零整數都包含觀察值。停用不會等待或停止已執行的處理程序。
- `repeatOrHandler` — 第三個參數有兩個目的。非數字非空字串（例如“OnManaChanged”）指定自動重複處理程序。 Number/bool 設定僅重複：false/0 — 一次操作，true/1 — 重複；此表單中未指派任何處理程序。字串“1”也是數字，不是過程名稱。對於一次性處理程序，請使用四個參數。
- `repeatValue` - 採用具有四個參數的形式： false/0 - 在第一次偵測到轉換後刪除訂閱，true/1 - 將其保留以供下一次變更。當找不到處理程序或管理器拒絕其啟動時，一次性訂閱也會被取消；不要將事件的偵測與程式的成功完成混為一談。

<a name="entry-api-uo-setevent-傳回值"></a>
### 傳回值

void - 無值。在单独的行上调用，没有 var 结果 = 并且不与 true/1 进行比较。完成注册并不确认处理程序已找到、启动，或者服务器已采取操作。如果在事件中找不到过程名称，则不会发生调用。

<a name="entry-api-uo-setevent-行為"></a>
### 行為

- 兩個參數： false 停用該事件； true 涉及在沒有處理程序的情況下重複觀察。任何具有匹配名稱的過程都不會被自動替換。此表格不會回傳結果，也不會取代 HP/Mana/Dead 測試。
- 這四個參數明確指定事件名稱、啟用、重複和處理程序。兩個布林參數均不含引號寫入。 false/0 = 一次：在偵測到第一個轉換後而不是在處理程序結束後取消訂閱。
- 重新註冊一個事件會取代其先前的設置，並將當前狀態記住為新的參考點。對一個腳本中的一個規範化名稱的訂閱 SetEvent 和 SetEventProc 使用一筆記錄並且不會累積。
- ChangeHitPoints 將目前HP self 與先前的快照進行比較；在失去和恢復生命值時都會觸發。 ChangeMana 和 ChangeStamina 在兩個方向上的反應類似。這不僅僅是傷害、法力消耗或疲勞。
- 當生→死的轉變時會觸發死亡。註冊一個已經死亡的角色不會立即呼叫處理程序；復活後再次死亡可以再次觸發。
- SeeNewPlayer 比較已下載的手機集（不包括 0 和 self）。這個名字並不意味著測試實際的玩家：這包括NPC和生物。每次檢查一個或多個新的 serial 會導致一次啟動嘗試。離開的mobile從加載組中回歸也可以被認為是新的外觀。 ID 不會傳遞給處理程序 - 必須單獨找到必要的物件。
- UO.Wait 和 WaitAsync 將等待分為最多25 ms 的時間間隔，並在每個時間間隔後檢查事件； UO.Wait(0) 也執行檢查。這是輪詢可用狀態而不是攔截每個網路封包：可能會錯過檢查之間的快速變更和返回。在沒有UO.Wait或主腳本完成後的計算週期中沒有持續的監控。
- 處理程序名稱透過 RegisterRoutine 與 C# 委託預先關聯。回調在本次會話中非同步執行；一項任務不會與其自身疊加。主腳本結束後，禁止她進一步的行動。
- 訂閱是指正在運行的腳本的實例。在創建它的 Main 中將其刪除：單獨啟動的處理程序內的同名命令將更改其自己的訂閱。取消註冊不會停止已經執行的處理程序。使用 try/`finally` 來正常退出或可處理的錯誤；強制停止也會停止對此腳本的進一步輪詢。
- 註冊時，未知的非空事件名稱將被拒絕，並顯示系統訊息。空名稱沒有任何作用。僅在觸發時才檢查處理程序是否存在；最好透過SubExists提前檢測其名稱錯誤，並檢查IDE中的腳本。

在 C# 中，必須明確註冊處理程序：RegisterRoutine("Handler", Handler)。 HP、法力和耐力的更改透過本機事件隊列進行；死亡和SeeNewPlayer與當地世界的快照進行檢查。帶參數的直接訂閱可以透過 SubscribeEvent("UO.JournalEntry", handler) 和類似的本機名稱取得。當此執行完成或取消時，所有訂閱都會被釋放。

<a name="entry-api-uo-setevent-已上傳c-文件"></a>
### 已上傳C#-文件

除了本地委託之外，當前管理器還支援明確加載 C#- 使用 Child.csx::Main 等鍵進行輸入。 SubExists 和 FunRunning 接受這樣的密鑰； CallSub 運行文件，無需 Args, 一個 Exec("exec Child.csx::Main 'north gate' 42") 傳輸 Args。帶空格的鍵在裡面的引號裡 Exec。唯一的短名稱是可以接受的，模糊的名稱不會選擇隨機檔案。本地註冊優先。文件啟動在當前世界/管理器中擁有自己的上下文和生命週期；本地代表屬於註冊它們的執行。

<a name="entry-api-uo-setevent-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-setevent-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

```csharp
RegisterRoutine("HealthChanged", () => UO.Print("HP changed"));
UO.SetEvent("ChangeHitPoints", true, false, "HealthChanged");
await WaitAsync(5000);
```

<a name="entry-api-uo-setevent-1死亡後取消一次不完整的目標---直接腳本"></a>
#### 1。死亡後取消一次不完整的目標 - 直接腳本

**參數與執行流程：**

- 觀察持續八秒。已經死亡的角色的死亡不會立即呼叫處理程序。本例不再處理復活後的第二次死亡事件。
- 處理程序在執行時檢查目標的活動遊標，然後呼叫CancelTarget。在此範例中，沒有取消沒有活動遊標的準備佇列。腳本不復活角色，停止所有腳本，也不結束主線。如果您想讓目標保持活動狀態，請不要執行該範例。

```csharp
var registrationOnFirstDeath = RegisterRoutine("OnFirstDeath", OnFirstDeath);
UO.SetEvent("Death", true, false, "OnFirstDeath");
try
{
    UO.Wait(8000);
}
finally
{
    UO.SetEvent("Death", false);
}

void OnFirstDeath()
{
    if (Truth(UO.Targeting()))
    {
        UO.CancelTarget();
        UO.Print("Death detected: active targeting cancelled");
    }
    else
    {
        UO.Print("Death detected: no active target");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setevent-2重複耐力警告簡短形式---腳本功能"></a>
#### 2。重複耐力警告：簡短形式 - 腳本功能

**參數與執行流程：**

- 24 × 250 毫秒 – 六秒。 10 是處理程序中的閾值，而不是附加參數SetEvent。耐力的增加也是由處理程序引起的，但對於 10 的值，不會顯示該訊息。
- true、「OnFatigue」與true、true不同：後一個選項指定重複而無需過程。該腳本不會增加耐力或改變伺服器速度。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var registrationOnFatigue = RegisterRoutine("OnFatigue", OnFatigue);
    UO.SetEvent("evChangeStamina", true, "OnFatigue");
    try
    {
        for (int tick = (int)(1); tick <= 24; tick += (int)(1))
        {
            UO.Wait(250);
        }
    }
    finally
    {
        UO.SetEvent("ChangeStamina", false);
    }

    return null;
}

void OnFatigue()
{
    var staminaNow = UO.Stamina();
    if (Truth(staminaNow < 10))
    {
        UO.Print("Stamina is " + Convert.ToString(staminaNow) + ": consider resting");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setevent-3在不累積訂閱的情況下切換法力處理程序---腳本類"></a>
#### 3。在不累積訂閱的情況下切換法力處理程序 - 腳本類

**參數與執行流程：**

- 在前兩秒，每個偵測到的變化都會觸發 OnManaLog。在接下來的三秒內，使用OnLowMana。註冊第二個處理程序本身不會觸發它。
- 替換不會中斷已經運行的舊過程。這些短處理程序不使用 Main 局部變數。如果禁止實施程序，則管理員可以拒絕啟動 - 對於此模式，請直接在 Main 檢查 Mana。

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
        var registrationOnManaLog = RegisterRoutine("OnManaLog", OnManaLog);
        var registrationOnLowMana = RegisterRoutine("OnLowMana", OnLowMana);
        UO.SetEvent("ChangeMana", true, true, "OnManaLog");
        try
        {
            UO.Wait(2000);
            UO.SetEvent("ChangeMana", true, true, "OnLowMana");
            UO.Wait(3000);
        }
        finally
        {
            UO.SetEvent("ChangeMana", false);
        }

        return null;
    }

    void OnManaLog()
    {
        UO.Print("Mana now: " + Convert.ToString(UO.Mana()));
    }

    void OnLowMana()
    {
        if (Truth(UO.Mana() < 20))
        {
            UO.Print("Mana below 20: check the cost before casting");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setevent-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-setevent-uoseteventname-statevalue--uoseteventanyany"></a>
#### `UO.SetEvent(name, stateValue)` — `UO.SetEvent(Any,Any)`

**參數:** `name` (Any), `stateValue` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](ZH-TW-Runtime-Helpers-9#helper-9b4351c0ffc4b828).
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](ZH-TW-Runtime-Helpers-F#helper-f1e1a34fe9b9b2fe).
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](ZH-TW-Runtime-Helpers-B#helper-bdda263848663aa6): `SetEvent(name, stateValue, InjectionValue.True, new InjectionValue(string.Empty))`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "SetEvent": SetStateEvent(arguments); return true;
```

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetEvent(InjectionValue name, InjectionValue stateValue)

            => SetEvent(name, stateValue, InjectionValue.True, new InjectionValue(string.Empty));
```

<a name="entry-api-uo-setevent-uoseteventname-statevalue-repeatorhandler--uoseteventanyanyany"></a>
#### `UO.SetEvent(name, stateValue, repeatOrHandler)` — `UO.SetEvent(Any,Any,Any)`

**參數:** `name` (Any), `stateValue` (Any), `repeatOrHandler` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](ZH-TW-Runtime-Helpers-9#helper-9b4351c0ffc4b828).
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](ZH-TW-Runtime-Helpers-6#helper-6e981e93342a160d).
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `repeatOrHandler.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](ZH-TW-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(raw, out _)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](ZH-TW-Runtime-Helpers-B#helper-bdda263848663aa6): `SetEvent(name, stateValue, InjectionValue.True, repeatOrHandler)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "SetEvent": SetStateEvent(arguments); return true;
```

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetEvent(InjectionValue name, InjectionValue stateValue, InjectionValue repeatOrHandler)

        {

            string raw = repeatOrHandler.ToString() ?? string.Empty;

            if (!string.IsNullOrWhiteSpace(raw) && !NumberConversions.TryStr2Int(raw, out _))

                SetEvent(name, stateValue, InjectionValue.True, repeatOrHandler);

            else

                SetEvent(name, stateValue, repeatOrHandler, new InjectionValue(string.Empty));

        }
```

<a name="entry-api-uo-setevent-uoseteventnamevalue-statevalue-repeatvalue-subnamevalue--uoseteventanyanyanyany"></a>
#### `UO.SetEvent(nameValue, stateValue, repeatValue, subNameValue)` — `UO.SetEvent(Any,Any,Any,Any)`

**參數:** `nameValue` (Any), `stateValue` (Any), `repeatValue` (Any), `subNameValue` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](ZH-TW-Runtime-Helpers-9#helper-9b4351c0ffc4b828).
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](ZH-TW-Runtime-Helpers-B#helper-bdda263848663aa6).
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLegacyEventName`](ZH-TW-Runtime-Helpers-9#helper-9a7f589b32243acf): `NormalizeLegacyEventName(nameValue.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `nameValue.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(stateValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.IsSupportedLegacyEventName`](ZH-TW-Runtime-Helpers-F#helper-faeff96fcf78e8f0): `IsSupportedLegacyEventName(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"SetEvent: unsupported event '{name}'. Supported: SeeNewPlayer, Death, ChangeHitPoints, ChangeMana, ChangeStamina.")`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLegacyEventHandler`](ZH-TW-Runtime-Helpers-3#helper-32a7e0e316faee7b): `NormalizeLegacyEventHandler(subNameValue.ToString())`.
- [`InjectionScript.Runtime.InjectionApiUO.CaptureLegacyEventSnapshot`](ZH-TW-Runtime-Helpers-D#helper-ddfeb819996655c4): `CaptureLegacyEventSnapshot(subscription)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "SetEvent": SetStateEvent(arguments); return true;
```

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetEvent(InjectionValue nameValue, InjectionValue stateValue, InjectionValue repeatValue, InjectionValue subNameValue)

        {

            string name = NormalizeLegacyEventName(nameValue.ToString());

            if (string.IsNullOrEmpty(name))

                return;



            bool enabled = NumberConversions.ToInt(stateValue) != 0;

            eventStates[name] = enabled ? 1 : 0;

            if (!enabled)

            {

                legacyEvents.Remove(name);

                return;

            }



            if (!IsSupportedLegacyEventName(name))

            {

                eventStates[name] = 0;

                legacyEvents.Remove(name);

                SystemMessage($"SetEvent: unsupported event '{name}'. Supported: SeeNewPlayer, Death, ChangeHitPoints, ChangeMana, ChangeStamina.");

                return;

            }



            var subscription = new LegacyEventSubscription

            {

                Name = name,

                Repeat = NumberConversions.ToInt(repeatValue) != 0,

                Handler = NormalizeLegacyEventHandler(subNameValue.ToString())

            };

            CaptureLegacyEventSnapshot(subscription);

            legacyEvents[name] = subscription;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-seteventproc"></a>

[Українська](UO-Commands-27#entry-api-uo-seteventproc) · [Русский](RU-UO-Commands-27#entry-api-uo-seteventproc) · [English](EN-UO-Commands-21#entry-api-uo-seteventproc) · [Deutsch](DE-UO-Commands-22#entry-api-uo-seteventproc) · [Français](FR-UO-Commands-23#entry-api-uo-seteventproc) · [Italiano](IT-UO-Commands-22#entry-api-uo-seteventproc) · [Español](ES-UO-Commands-22#entry-api-uo-seteventproc) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-seteventproc) · [日本語](JA-UO-Commands-25#entry-api-uo-seteventproc) · [한국어](KO-UO-Commands-23#entry-api-uo-seteventproc)

<a name="entry-api-uo-seteventproc-uoseteventproc"></a>
## UO.SetEventProc

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-seteventproc-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetEventProc(object? eventname, object? procname);
```

指定當觀察到的狀態改變時客戶端將運作的過程：例如，當生命值遺失、法力變化或出現新的mobile時。讓您將反應與主循環分開。註冊本身不運行任何東西：主腳本必須保持活動狀態； C#-控制點，WaitAsync和UO.Wait處理事件。

<a name="entry-api-uo-seteventproc-參數"></a>
### 參數

- `eventname` — 具有以下五個名稱之一的字串：ChangeHitPoints、ChangeMana、ChangeStamina、Death、SeeNewPlayer。大小寫並不重要；前綴 ev 是可以接受的，例如 evChangeMana。邊緣周圍的空白被刪除。沒有事件的數字目錄；任意名稱不會建立新事件。

<a name="entry-api-uo-seteventproc-傳回值"></a>
### 傳回值

void - 無值。在单独的行上调用，没有 var 结果 = 并且不与 true/1 进行比较。完成注册并不确认处理程序已找到、启动，或者服务器已采取操作。如果在事件中找不到过程名称，则不会发生调用。

<a name="entry-api-uo-seteventproc-行為"></a>
### 行為

- 兩個參數都是必需的。訂閱是重複的：新偵測到的變更會導致新的啟動嘗試。在一個正在執行的腳本中，一個處理程序被指派給一個規範化的事件名稱；重新註冊會取代它並更新初始快照。 SetEventProc(event, "") 在同一腳本中取消訂閱。一次性反應，請使用 SetEvent(event, true, false, "Handler")。
- ChangeHitPoints 將目前HP self 與先前的快照進行比較；在失去和恢復生命值時都會觸發。 ChangeMana 和 ChangeStamina 在兩個方向上的反應類似。這不僅僅是傷害、法力消耗或疲勞。
- 當生→死的轉變時會觸發死亡。註冊一個已經死亡的角色不會立即呼叫處理程序；復活後再次死亡可以再次觸發。
- SeeNewPlayer 比較已下載的手機集（不包括 0 和 self）。這個名字並不意味著測試實際的玩家：這包括NPC和生物。每次檢查一個或多個新的 serial 會導致一次啟動嘗試。離開的mobile從加載組中回歸也可以被認為是新的外觀。 ID 不會傳遞給處理程序 - 必須單獨找到必要的物件。
- UO.Wait 和 WaitAsync 將等待分為最多25 ms 的時間間隔，並在每個時間間隔後檢查事件； UO.Wait(0) 也執行檢查。這是輪詢可用狀態而不是攔截每個網路封包：可能會錯過檢查之間的快速變更和返回。在沒有UO.Wait或主腳本完成後的計算週期中沒有持續的監控。
- 處理程序名稱透過 RegisterRoutine 與 C# 委託預先關聯。回調在本次會話中非同步執行；一項任務不會與其自身疊加。主腳本結束後，禁止她進一步的行動。
- 訂閱是指正在運行的腳本的實例。在創建它的 Main 中將其刪除：單獨啟動的處理程序內的同名命令將更改其自己的訂閱。取消註冊不會停止已經執行的處理程序。使用 try/`finally` 來正常退出或可處理的錯誤；強制停止也會停止對此腳本的進一步輪詢。
- 註冊時，未知的非空事件名稱將被拒絕，並顯示系統訊息。空名稱沒有任何作用。僅在觸發時才檢查處理程序是否存在；最好透過SubExists提前檢測其名稱錯誤，並檢查IDE中的腳本。

在 C# 中，必須明確註冊處理程序：RegisterRoutine("Handler", Handler)。 HP、法力和耐力的更改透過本機事件隊列進行；死亡和SeeNewPlayer與當地世界的快照進行檢查。帶參數的直接訂閱可以透過 SubscribeEvent("UO.JournalEntry", handler) 和類似的本機名稱取得。當此執行完成或取消時，所有訂閱都會被釋放。

<a name="entry-api-uo-seteventproc-已上傳c-文件"></a>
### 已上傳C#-文件

除了本地委託之外，當前管理器還支援明確加載 C#- 使用 Child.csx::Main 等鍵進行輸入。 SubExists 和 FunRunning 接受這樣的密鑰； CallSub 運行文件，無需 Args, 一個 Exec("exec Child.csx::Main 'north gate' 42") 傳輸 Args。帶空格的鍵在裡面的引號裡 Exec。唯一的短名稱是可以接受的，模糊的名稱不會選擇隨機檔案。本地註冊優先。文件啟動在當前世界/管理器中擁有自己的上下文和生命週期；本地代表屬於註冊它們的執行。

<a name="entry-api-uo-seteventproc-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-seteventproc-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

```csharp
RegisterRoutine("HealthChanged", () => UO.Print("HP changed"));
UO.SetEventProc("ChangeHitPoints", "HealthChanged");
await WaitAsync(5000);
```

<a name="entry-api-uo-seteventproc-1监控10秒的健康变化---直接脚本"></a>
#### 1。监控10秒的健康变化 - 直接脚本

**參數與執行流程：**

- ChangeHitPoints觀察HP的性格。 OnHealthChanged - 同一載入檔案中 Main 下方/上方的方法名稱。 UO.Wait 處理事件；第二個參數為空將禁用重複。
- 處理程序僅發出警告，不會自動選擇治療。當改變HP60→50→70時，會進行兩個反應；這不是點擊計數器。

```csharp
var registrationOnHealthChanged = RegisterRoutine("OnHealthChanged", OnHealthChanged);
UO.SetEventProc("ChangeHitPoints", "OnHealthChanged");
try
{
    for (int tick = (int)(1); tick <= 40; tick += (int)(1))
    {
        UO.Wait(250);
    }
}
finally
{
    UO.SetEventProc("ChangeHitPoints", "");
}

void OnHealthChanged()
{
    var hp = UO.HP();
    if (Truth(hp < 40))
    {
        UO.Print("Low health: " + Convert.ToString(hp) + ". Check healing or retreat.");
    }
    else
    {
        UO.Print("Health changed: " + Convert.ToString(hp));
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-seteventproc-2在準備過程中監控法力和耐力是腳本功能"></a>
#### 2。在準備過程中監控法力和耐力是腳本功能

**參數與執行流程：**

- evChangeMana 和 ChangeMana 是一個事件。有兩個獨立的訂閱和兩個不同的處理程序，而不是同名的兩個處理程序。閾值 20 和 10 可以更改。
- 等待持續5秒。也會偵測資源回收，但當該值已高於閾值時不會發出警告。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var registrationOnManaChanged = RegisterRoutine("OnManaChanged", OnManaChanged);
    var registrationOnStaminaChanged = RegisterRoutine("OnStaminaChanged", OnStaminaChanged);
    UO.SetEventProc("evChangeMana", "OnManaChanged");
    UO.SetEventProc("ChangeStamina", "OnStaminaChanged");
    try
    {
        for (int tick = (int)(1); tick <= 20; tick += (int)(1))
        {
            UO.Wait(250);
        }
    }
    finally
    {
        UO.SetEventProc("ChangeMana", "");
        UO.SetEventProc("ChangeStamina", "");
    }

    return null;
}

void OnManaChanged()
{
    if (Truth(UO.Mana() < 20))
    {
        UO.Print("Mana below 20: postpone expensive spells");
    }
}

void OnStaminaChanged()
{
    if (Truth(UO.Stamina() < 10))
    {
        UO.Print("Stamina below 10: consider a movement break");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-seteventproc-3注意新手機然後停用監控---腳本類"></a>
#### 3。注意新手機，然後停用監控 - 腳本類

**參數與執行流程：**

- SeeNewPlayer 偵測載入的行動裝置集中serial 的出現，包括NPC。一次加載五個生物並不能保證五個召喚。
- GetMobiles() - 單獨讀取實際集合，而不是從事件中讀取ID。選擇敵人需要明確的條件；此範例無意攻擊任何人。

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
        var registrationOnMobileAppeared = RegisterRoutine("OnMobileAppeared", OnMobileAppeared);
        UO.SetEventProc("SeeNewPlayer", "OnMobileAppeared");
        try
        {
            UO.Wait(5000);
        }
        finally
        {
            UO.SetEventProc("SeeNewPlayer", "");
        }

        UO.Wait(1000);
        return null;
    }

    void OnMobileAppeared()
    {
        var mobiles = UO.GetMobiles();
        UO.Print("Loaded mobiles now: " + Convert.ToString(ArrayLength(mobiles)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-seteventproc-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-seteventproc-uoseteventproceventname-procname--uoseteventprocanyany"></a>
#### `UO.SetEventProc(eventname, procname)` — `UO.SetEventProc(Any,Any)`

**參數:** `eventname` (Any), `procname` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](ZH-TW-Runtime-Helpers-2#helper-224030bee2c1a030).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-4#helper-4467855f6896290e).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](ZH-TW-Runtime-Helpers-F#helper-f1e1a34fe9b9b2fe): `SetEvent(arguments[0], InjectionValue.False)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](ZH-TW-Runtime-Helpers-B#helper-bdda263848663aa6): `SetEvent(arguments[0], InjectionValue.True, InjectionValue.True, arguments[1])`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "SetEventProc":
                SetStateEvent([arguments[0], !string.IsNullOrWhiteSpace(Convert.ToString(arguments[1])), true, arguments[1]]);
                return true;
```

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "seteventproc":

                {

                    if (string.IsNullOrWhiteSpace(Text(1)))

                        SetEvent(arguments[0], InjectionValue.False);

                    else

                        SetEvent(arguments[0], InjectionValue.True, InjectionValue.True, arguments[1]);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setgump"></a>

[Українська](UO-Commands-27#entry-api-uo-setgump) · [Русский](RU-UO-Commands-27#entry-api-uo-setgump) · [English](EN-UO-Commands-21#entry-api-uo-setgump) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setgump) · [Français](FR-UO-Commands-23#entry-api-uo-setgump) · [Italiano](IT-UO-Commands-22#entry-api-uo-setgump) · [Español](ES-UO-Commands-22#entry-api-uo-setgump) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setgump) · [日本語](JA-UO-Commands-25#entry-api-uo-setgump) · [한국어](KO-UO-Commands-23#entry-api-uo-setgump)

<a name="entry-api-uo-setgump-uosetgump"></a>
## UO.SetGump

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-setgump-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetGump(object? identifier, object? key, object? stateValue);
void UO.SetGump(object? gumpId, object? identifier, object? key, object? stateValue);
```

更改現有伺服器口令的欄位。

<a name="entry-api-uo-setgump-參數"></a>
### 參數

- `gumpId` — 僅具有四個參數的形式：serial/id 或零 Gump 索引。有三種用途的形式 -1 — 選定的/最後的阿甘。
- `identifier` — 字串“checkbox”、“radio”或“textentry”，大小寫不重要。不受支援的名稱不會變更該欄位。
- `key` - int：第一個 LocalSerial/ID 元素，然後是指定型別元素中的零索引。無元素 - 錯誤訊息。
- `stateValue` — 對於複選框/單選框：「checked」、「true」不區分大小寫或非零識別的 int 包括；另一個關閉。對於文字輸入 - 通過 ToString 的所有文字。

<a name="entry-api-uo-setgump-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-setgump-行為"></a>
### 行為

- SetGumpValue 呼叫TrySetGumpValue；使用 0 顯示一則訊息。更改已存在的 Gump 的本機字段，並且不註冊等待新視窗的掛鉤。
- 更改複選框/文字條目本身不會向伺服器發送回應。要接聽，請透過SendGumpSelect/WaitGump選擇按鈕；單選按鈕在單獨的視圖中處理。

<a name="entry-api-uo-setgump-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-setgump-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetGump");
UO.SetGump("checkbox", 0, 1);
```

<a name="entry-api-uo-setgump-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 更改現有伺服器口令的欄位。

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.SetGump("checkbox", 0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setgump-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- SetGumpValue 呼叫TrySetGumpValue；使用 0 顯示一則訊息。更改已存在的 Gump 的本機字段，並且不註冊等待新視窗的掛鉤。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.SetGump(0, "textentry", 0, "Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setgump-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 更改複選框/文字條目本身不會向伺服器發送回應。要接聽，請透過SendGumpSelect/WaitGump選擇按鈕；單選按鈕在單獨的視圖中處理。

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
            UO.SetGump("radio", 0, "true");
            UO.SetGump("checkbox", 0, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setgump-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-setgump-uosetgumpidentifier-key-statevalue--uosetgumpanyanyany"></a>
#### `UO.SetGump(identifier, key, stateValue)` — `UO.SetGump(Any,Any,Any)`

**參數:** `identifier` (Any), `key` (Any), `stateValue` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.SetGump`](ZH-TW-Runtime-Helpers-F#helper-f593fce9237202cf).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](ZH-TW-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `identifier.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(key)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetGump(InjectionValue identifier, InjectionValue key, InjectionValue stateValue)

            => bridge.SetGumpValue(-1, identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString());
```

<a name="entry-api-uo-setgump-uosetgumpgumpid-identifier-key-statevalue--uosetgumpanyanyanyany"></a>
#### `UO.SetGump(gumpId, identifier, key, stateValue)` — `UO.SetGump(Any,Any,Any,Any)`

**參數:** `gumpId` (Any), `identifier` (Any), `key` (Any), `stateValue` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.SetGump`](ZH-TW-Runtime-Helpers-A#helper-ac989b0985111711).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](ZH-TW-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(NumberConversions.ToInt(gumpId), identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(gumpId)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `identifier.ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetGump(InjectionValue gumpId, InjectionValue identifier, InjectionValue key, InjectionValue stateValue)

            => bridge.SetGumpValue(NumberConversions.ToInt(gumpId), identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setjournalline"></a>

[Українська](UO-Commands-27#entry-api-uo-setjournalline) · [Русский](RU-UO-Commands-27#entry-api-uo-setjournalline) · [English](EN-UO-Commands-21#entry-api-uo-setjournalline) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setjournalline) · [Français](FR-UO-Commands-23#entry-api-uo-setjournalline) · [Italiano](IT-UO-Commands-22#entry-api-uo-setjournalline) · [Español](ES-UO-Commands-22#entry-api-uo-setjournalline) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setjournalline) · [日本語](JA-UO-Commands-25#entry-api-uo-setjournalline) · [한국어](KO-UO-Commands-23#entry-api-uo-setjournalline)

<a name="entry-api-uo-setjournalline-uosetjournalline"></a>
## UO.SetJournalLine

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-setjournalline-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetJournalLine(object? index);
void UO.SetJournalLine(object? stringIndex, object? text);
```

更改一行文字；一種單獨的單一參數形式指定搜尋的下限。

<a name="entry-api-uo-setjournalline-參數"></a>
### 參數

- `index` — 對於表單（索引，文字）：0 中的目前索引，其中 0 是新行。對於表單（索引）：從內部緩衝區開頭跳過的舊行數，而不是索引Journal； 0 取消限制。負的單一參數界限僅限於 0。
- `stringIndex` — 相容的雙參數日誌記錄中的索引名稱：0 中的目前索引 Journal。
- `text` — 現有行的新文本，包括空白行。需採用文字替換形式。

<a name="entry-api-uo-setjournalline-傳回值"></a>
### 傳回值

void - 無回傳值。如果索引無效，則雙參數形式不會改變任何內容。單參數形式不會更改文字。

<a name="entry-api-uo-setjournalline-行為"></a>
### 行為

- 替換是本地的，沒有任何內容發送到伺服器。保留作者/時間欄位。已選擇的文字快照保持不變，直到Journal或重複搜尋。
- 單參數綁定是一種已棄用的擴展：當前緩衝區中舊行的數量；當記錄被驅逐/刪除時，其含義就會發生變化。對於操作之間的可靠邊界，請使用 InJournalBetweenTimes 現在()。

<a name="entry-api-uo-setjournalline-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-setjournalline-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetJournalLine");
UO.SetJournalLine(0);
```

<a name="entry-api-uo-setjournalline-1標記最後一行---直接腳本"></a>
#### 1。標記最後一行 - 直接腳本

**參數與執行流程：**

- 0 — 新線；第二個參數是新的全文。
- 這會更改本地緩衝區。在讀取和寫入之間，可能會有新訊息到達；索引不是常數ID。

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.SetJournalLine(0, "[read] " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setjournalline-2用空字串替換文字---腳本函數"></a>
#### 2。用空字串替換文字 - 腳本函數

**參數與執行流程：**

- 空白行會取代文本，但不會刪除條目或其作者。
- 跳過無效索引。即使使用 text=""，exists 也可以是 true。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetJournalLine(0, "");
    var text = UO.Journal(0);
    var exists = UO.LineIndex() >= 0;
    UO.Print(Convert.ToString(exists));
    return null;
}
```

<a name="entry-api-uo-setjournalline-3刪除搜尋限制---腳本類"></a>
#### 3。刪除搜尋限制 - 腳本類

**參數與執行流程：**

- 一個參數 0 表示不要跳過舊行；這是指令的另一種形式。
- 搜尋不受限制且不區分大小寫。此表格不取代任何文字。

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
        UO.SetJournalLine(0);
        var found = UO.InJournal("notice", -1);
        UO.Print(Convert.ToString(found));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setjournalline-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-setjournalline-uosetjournallineindex--uosetjournallineinteger"></a>
#### `UO.SetJournalLine(index)` — `UO.SetJournalLine(Integer)`

**參數:** `index` (Integer)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.SetJournalLine`](ZH-TW-Runtime-Helpers-6#helper-6699aaed56b144e0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](ZH-TW-Runtime-Helpers-5#helper-58d3c68d5de2b9af): `bridge.SetJournalLine(index)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetJournalLine(int index) => bridge.SetJournalLine(index);
```

<a name="entry-api-uo-setjournalline-uosetjournallinestringindex-text--uosetjournallineanyany"></a>
#### `UO.SetJournalLine(stringIndex, text)` — `UO.SetJournalLine(Any,Any)`

**參數:** `stringIndex` (Any/Integer), `text` (Any/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-E#helper-e42d8462f81b4443).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](ZH-TW-Runtime-Helpers-8#helper-8b45c5b28accf6aa): `bridge.SetJournalLine(Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](ZH-TW-Runtime-Helpers-5#helper-58d3c68d5de2b9af): `bridge.SetJournalLine(Arg(0))`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setjournalline":

                    if (arguments.Length > 1) bridge.SetJournalLine(Arg(0), Text(1));

                    else bridge.SetJournalLine(Arg(0));

                    return InjectionValue.Unit;
```

<a name="entry-api-uo-setjournalline-uosetjournallinestringindex-text--uosetjournallineintegerstring"></a>
#### `UO.SetJournalLine(stringIndex, text)` — `UO.SetJournalLine(Integer,String)`

**參數:** `stringIndex` (Any/Integer), `text` (Any/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.SetJournalLine`](ZH-TW-Runtime-Helpers-E#helper-e68190c3f3ad0b29).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](ZH-TW-Runtime-Helpers-8#helper-8b45c5b28accf6aa): `bridge.SetJournalLine(index, text)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetJournalLine(int index, string text) => bridge.SetJournalLine(index, text);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setmulpath"></a>

[Українська](UO-Commands-27#entry-api-uo-setmulpath) · [Русский](RU-UO-Commands-27#entry-api-uo-setmulpath) · [English](EN-UO-Commands-21#entry-api-uo-setmulpath) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setmulpath) · [Français](FR-UO-Commands-23#entry-api-uo-setmulpath) · [Italiano](IT-UO-Commands-22#entry-api-uo-setmulpath) · [Español](ES-UO-Commands-22#entry-api-uo-setmulpath) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setmulpath) · [日本語](JA-UO-Commands-25#entry-api-uo-setmulpath) · [한국어](KO-UO-Commands-23#entry-api-uo-setmulpath)

<a name="entry-api-uo-setmulpath-uosetmulpath"></a>
## UO.SetMulPath

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-setmulpath-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetMulPath(object? pathValue);
```

在運行時保存路徑字串mulPath。

<a name="entry-api-uo-setmulpath-參數"></a>
### 參數

- `pathValue` — 透過 ToString 發送文字；儲存為已傳送。

<a name="entry-api-uo-setmulpath-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-setmulpath-行為"></a>
### 行為

- 分配 mulPath = ToString 或空字串。該函數不會開啟文件，不會重新載入地圖數據，也不會檢查路徑可用性。
- 這是目前運行時的兼容性儲存。項目私有mulPath/showZ沒有消費者；該更改不會重新載入資源或更改高度顯示。

<a name="entry-api-uo-setmulpath-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-setmulpath-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetMulPath");
UO.SetMulPath("C:\\Ultima Online");
```

<a name="entry-api-uo-setmulpath-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 在運行時保存路徑字串mulPath。

```csharp
UO.SetMulPath("C:\\Ultima Online");
```

<a name="entry-api-uo-setmulpath-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 分配 mulPath = ToString 或空字串。該函數不會開啟文件，不會重新載入地圖數據，也不會檢查路徑可用性。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetMulPath("");
    return null;
}
```

<a name="entry-api-uo-setmulpath-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 這是目前運行時的兼容性儲存。項目私有mulPath/showZ沒有消費者；該更改不會重新載入資源或更改高度顯示。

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
        ApplyValue("C:\\Ultima Online");
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetMulPath(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setmulpath-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-setmulpath-uosetmulpathpathvalue--uosetmulpathany"></a>
#### `UO.SetMulPath(pathValue)` — `UO.SetMulPath(Any)`

**參數:** `pathValue` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.SetMulPath`](ZH-TW-Runtime-Helpers-4#helper-4dc7a96757270342).
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `pathValue.ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetMulPath(InjectionValue pathValue) => mulPath = pathValue.ToString() ?? string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setpausescriptondisconnectstatus"></a>

[Українська](UO-Commands-27#entry-api-uo-setpausescriptondisconnectstatus) · [Русский](RU-UO-Commands-27#entry-api-uo-setpausescriptondisconnectstatus) · [English](EN-UO-Commands-21#entry-api-uo-setpausescriptondisconnectstatus) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setpausescriptondisconnectstatus) · [Français](FR-UO-Commands-23#entry-api-uo-setpausescriptondisconnectstatus) · [Italiano](IT-UO-Commands-22#entry-api-uo-setpausescriptondisconnectstatus) · [Español](ES-UO-Commands-22#entry-api-uo-setpausescriptondisconnectstatus) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setpausescriptondisconnectstatus) · [日本語](JA-UO-Commands-25#entry-api-uo-setpausescriptondisconnectstatus) · [한국어](KO-UO-Commands-23#entry-api-uo-setpausescriptondisconnectstatus)

<a name="entry-api-uo-setpausescriptondisconnectstatus-uosetpausescriptondisconnectstatus"></a>
## UO.SetPauseScriptOnDisconnectStatus

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-setpausescriptondisconnectstatus-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetPauseScriptOnDisconnectStatus(object? value);
```

變更目前 C# 執行擁有者的斷線暫停原則。

<a name="entry-api-uo-setpausescriptondisconnectstatus-參數"></a>
### 參數

- `value` - 0 關閉；任何非零整數包括。

<a name="entry-api-uo-setpausescriptondisconnectstatus-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-setpausescriptondisconnectstatus-行為"></a>
### 行為


- UO.PauseScriptsOnDisconnect 的數值相容別名：0 停用原則，非零整數為目前執行啟用原則。GUI 偏好、其他執行的預設值與其他擁有者皆不變。
- 此原則控制斷線時的行為，不是手動暫停或恢復指令。請分別查詢連線與目前暫停狀態。

<a name="entry-api-uo-setpausescriptondisconnectstatus-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-setpausescriptondisconnectstatus-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetPauseScriptOnDisconnectStatus");
UO.SetPauseScriptOnDisconnectStatus(1);
```

<a name="entry-api-uo-setpausescriptondisconnectstatus-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 變更目前 C# 執行擁有者的斷線暫停原則。

```csharp
UO.SetPauseScriptOnDisconnectStatus(1);
```

<a name="entry-api-uo-setpausescriptondisconnectstatus-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- UO.PauseScriptsOnDisconnect 的數值相容別名：0 停用原則，非零整數為目前執行啟用原則。GUI 偏好、其他執行的預設值與其他擁有者皆不變。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetPauseScriptOnDisconnectStatus(0);
    return null;
}
```

<a name="entry-api-uo-setpausescriptondisconnectstatus-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 此原則控制斷線時的行為，不是手動暫停或恢復指令。請分別查詢連線與目前暫停狀態。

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
        UO.SetPauseScriptOnDisconnectStatus(mode);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setpausescriptondisconnectstatus-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-setpausescriptondisconnectstatus-uosetpausescriptondisconnectstatusvalue--uosetpausescriptondisconnectstatusany"></a>
#### `UO.SetPauseScriptOnDisconnectStatus(value)` — `UO.SetPauseScriptOnDisconnectStatus(Any)`

**參數:** `value` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-5#helper-5934c6f6cf0a52f5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetPauseScriptOnDisconnectStatus`](ZH-TW-Runtime-Helpers-7#helper-7a9010838e65ce91): `bridge.SetPauseScriptOnDisconnectStatus(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setpausescriptondisconnectstatus": bridge.SetPauseScriptOnDisconnectStatus(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setrec"></a>

[Українська](UO-Commands-27#entry-api-uo-setrec) · [Русский](RU-UO-Commands-27#entry-api-uo-setrec) · [English](EN-UO-Commands-21#entry-api-uo-setrec) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setrec) · [Français](FR-UO-Commands-23#entry-api-uo-setrec) · [Italiano](IT-UO-Commands-22#entry-api-uo-setrec) · [Español](ES-UO-Commands-23#entry-api-uo-setrec) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setrec) · [日本語](JA-UO-Commands-25#entry-api-uo-setrec) · [한국어](KO-UO-Commands-23#entry-api-uo-setrec)

<a name="entry-api-uo-setrec-uosetrec"></a>
## UO.SetRec

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-setrec-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetRec();
```

準備記錄下一個舊命令UO。

<a name="entry-api-uo-setrec-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-setrec-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-setrec-行為"></a>
### 行為

- ExecuteLegacyManualAlias 清除狀態。 RecordedAction 並設定 recordNextLegacyAction=true。下次呼叫同一個遺留排程器（SetRec/UseRec 除外）時，會在執行指令之前先序列化名稱和參數，然後清除標誌。
- 這不會記錄所有滑鼠操作、任何 UO getter 或伺服器事件。僅重複來自支援的舊版調度程序的一個命令。舊的保存會立即被刪除。
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。
- 此條目保留參數類型 int、double、string、recursive Array 和 void。其他物件寫為文字ToString；重複時，活動物件/句柄不會恢復。
- RecordedAction是設定檔的一般狀態，recordNextLegacyAction/replayingLegacyAction是這個InjectionApiUO的私有欄位。只有此實例記錄其下一個舊呼叫。另一個腳本可以清除或重做共享寫入，但不會消耗該實例的寫入等待標誌。
- 只有 SetRec() 被註冊，嚴格不帶參數。它立即清除RecordedAction，因此在該實例寫入後續遺留操作之前，remain() 會傳回0；啟用寫入等待本身不會建立已儲存的操作。 keep() 只讀取並且不消耗等待標誌。

<a name="entry-api-uo-setrec-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-setrec-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetRec");
UO.SetRec();
```

<a name="entry-api-uo-setrec-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 準備記錄下一個舊命令UO。

```csharp
UO.SetRec();
UO.Light(15);
```

<a name="entry-api-uo-setrec-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias 清除狀態。 RecordedAction 並設定 recordNextLegacyAction=true。下次呼叫同一個遺留排程器（SetRec/UseRec 除外）時，會在執行指令之前先序列化名稱和參數，然後清除標誌。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.UseRec();
    return null;
}
```

<a name="entry-api-uo-setrec-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 這不會記錄所有滑鼠操作、任何 UO getter 或伺服器事件。僅重複來自支援的舊版調度程序的一個命令。舊的保存會立即被刪除。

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
        UO.TextPrint("This is not a legacy recording route");
        UO.Light(15);
        UO.UseRec();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setrec-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-setrec-uosetrec--uosetrec"></a>
#### `UO.SetRec()` — `UO.SetRec()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-3#helper-3990a714d447d5bb).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setrec":

                    state.RecordedAction = string.Empty;

                    recordNextLegacyAction = true;

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setreceivingcontainer"></a>

[Українська](UO-Commands-27#entry-api-uo-setreceivingcontainer) · [Русский](RU-UO-Commands-28#entry-api-uo-setreceivingcontainer) · [English](EN-UO-Commands-21#entry-api-uo-setreceivingcontainer) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setreceivingcontainer) · [Français](FR-UO-Commands-23#entry-api-uo-setreceivingcontainer) · [Italiano](IT-UO-Commands-22#entry-api-uo-setreceivingcontainer) · [Español](ES-UO-Commands-23#entry-api-uo-setreceivingcontainer) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setreceivingcontainer) · [日本語](JA-UO-Commands-25#entry-api-uo-setreceivingcontainer) · [한국어](KO-UO-Commands-23#entry-api-uo-setreceivingcontainer)

<a name="entry-api-uo-setreceivingcontainer-uosetreceivingcontainer"></a>
## UO.SetReceivingContainer

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-setreceivingcontainer-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetReceivingContainer();
void UO.SetReceivingContainer(object? id);
```

設定未來 Grab 的接收容器。

<a name="entry-api-uo-setreceivingcontainer-參數"></a>
### 參數

- `id` - 可選serial/別名。 “my”/“backpack”-當前背包。正數ID被保留，不進行存在性檢查；0/負數/無參數清除設定。

<a name="entry-api-uo-setreceivingcontainer-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-setreceivingcontainer-行為"></a>
### 行為

- 字串已解析為GetObject，但特殊的 my/backpack 除外。橋接器.SetReceivingContainer 分配狀態.ReceivingContainer。此呼叫不會傳輸該項目。
- 清除後，Grab 在沒有明確目的的情況下使用背包。正值ID本身並不能確認容器已載入或可供伺服器存取。
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="entry-api-uo-setreceivingcontainer-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-setreceivingcontainer-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetReceivingContainer");
UO.SetReceivingContainer();
```

<a name="entry-api-uo-setreceivingcontainer-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 設定未來 Grab 的接收容器。

```csharp
UO.SetReceivingContainer("backpack");
```

<a name="entry-api-uo-setreceivingcontainer-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 字串已解析為GetObject，但特殊的 my/backpack 除外。橋接器.SetReceivingContainer 分配狀態.ReceivingContainer。此呼叫不會傳輸該項目。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetReceivingContainer();
    return null;
}
```

<a name="entry-api-uo-setreceivingcontainer-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 清除後，Grab 在沒有明確目的的情況下使用背包。正值ID本身並不能確認容器已載入或可供伺服器存取。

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
        var bag = UO.GetSerial("lastcontainer");
        if (Truth(UO.IsContainer(bag)))
        {
            UO.SetReceivingContainer(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setreceivingcontainer-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-setreceivingcontainer-uosetreceivingcontainer--uosetreceivingcontainer"></a>
#### `UO.SetReceivingContainer()` — `UO.SetReceivingContainer()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](ZH-TW-Runtime-Helpers-8#helper-89796c5f99edc758).
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](ZH-TW-Runtime-Helpers-6#helper-6e1579df57826268): `UnsetReceivingContainer()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer() => UnsetReceivingContainer();
```

<a name="entry-api-uo-setreceivingcontainer-uosetreceivingcontainerid--uosetreceivingcontainerinteger"></a>
#### `UO.SetReceivingContainer(id)` — `UO.SetReceivingContainer(Integer)`

**參數:** `id` (Integer/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](ZH-TW-Runtime-Helpers-3#helper-3d8a5f52e74cacb2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](ZH-TW-Runtime-Helpers-7#helper-77f7bed12f84aed1): `bridge.UnsetReceivingContainer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReceivingContainer`](ZH-TW-Runtime-Helpers-D#helper-dea455047ce3c896): `bridge.SetReceivingContainer(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer(int id)

        {

            if (id <= 0)

                bridge.UnsetReceivingContainer();

            else

                bridge.SetReceivingContainer(id);

        }
```

<a name="entry-api-uo-setreceivingcontainer-uosetreceivingcontainerid--uosetreceivingcontainerstring"></a>
#### `UO.SetReceivingContainer(id)` — `UO.SetReceivingContainer(String)`

**參數:** `id` (Integer/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](ZH-TW-Runtime-Helpers-9#helper-9e425a6d23b4daea).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](ZH-TW-Runtime-Helpers-3#helper-3d8a5f52e74cacb2): `SetReceivingContainer(bridge.Backpack)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](ZH-TW-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer(string id)

        {

            string name = (id ?? string.Empty).Trim();

            if (name.Equals("my", StringComparison.OrdinalIgnoreCase)

                || name.Equals("backpack", StringComparison.OrdinalIgnoreCase))

            {

                SetReceivingContainer(bridge.Backpack);

                return;

            }

            SetReceivingContainer(GetObject(id));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setrunmounttimer"></a>

<a name="entry-api-uo-setrunmounttimer-uosetrunmounttimer"></a>
## UO.SetRunMountTimer

[Українська](UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setrunmounttimer)

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-c-簽章"></a>
<a name="entry-api-uo-setrunmounttimer-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetRunMountTimer(object? value);
```

設定騎馬跑步的步數間隔。用於故意減慢或恢復到標準速度。您無法使用此命令將移動速度加快到超出標準速度。

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-參數"></a>
<a name="entry-api-uo-setrunmounttimer-參數"></a>
### 參數

- `value` — 所需的整數毫秒數。範圍100..2000；較小的值，包括0和負值，上升到100，較大的值下降到2000。

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-傳回值"></a>
<a name="entry-api-uo-setrunmounttimer-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話。若要讀取應用的間距，請使用 UO.GetRunMountTimer()。這不是伺服器對步驟的確認。

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-行為"></a>
<a name="entry-api-uo-setrunmounttimer-行為"></a>
### 行為

- 此設定適用於騎乘模式。標準和最小允許值為100 ms；上限為2000毫秒。其他三種模式有單獨的設定。
- 這是角色的本地移動間隔，而不是 ping、FPS、尋路超時或測量的伺服器步驟持續時間。增加數量會減慢移動速度；低於標準間隔不會加快資料包的發送速度。
- 隊伍本身不會開始移動，不會登上坐騎，也不會改變步行/跑步模式。駕駛時選擇模式；客戶端也會考慮伺服器指定的速度模式和航班。
- 此設定對於該客戶端的移動是通用的：可以透過手動控制、地圖路線和其他腳本來使用。暫時更改，保留先前的值，操作結束後恢復；不要同時從多個程式更改一種模式。
- 轉身和斜步與正常動作不同。伺服器確認、通訊延遲和障礙可能會增加實際時間。客戶端不會發送一系列加速步驟來彌補遺失的幀。
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-獨立的-c-腳本"></a>
<a name="entry-api-uo-setrunmounttimer-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-簡單範例"></a>
<a name="entry-api-uo-setrunmounttimer-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetRunMountTimer");
UO.SetRunMountTimer(100);
```

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-1恢復標準節奏---直接腳本"></a>
<a name="entry-api-uo-setrunmounttimer-1恢復標準節奏---直接腳本"></a>
#### 1。恢復標準節奏 - 直接腳本

**參數與執行流程：**

- 值=100 — 毫秒。該呼叫設定後續移動，但不啟動路線。

```csharp
UO.SetRunMountTimer(100);
```

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-2暫時減慢一個動作請求---腳本功能"></a>
<a name="entry-api-uo-setrunmounttimer-2暫時減慢一個動作請求---腳本功能"></a>
#### 2。暫時減慢一個動作請求 - 腳本功能

**參數與執行流程：**

- 值=200 將 100 毫秒加到標準間隔。這項變更僅適用於騎馬跑步。例如，選擇一個自由方向。
- UO.Step 得到 Direction=2 且正在運行=true。代碼7只能表示轉彎；其他代碼不是true/false。 `finally` 在正常關機或錯誤處理時恢復先前的設定。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetRunMountTimer();
    try
    {
        UO.SetRunMountTimer(200);
        var stepResult = UO.Step(2, true);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetRunMountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-3檢查防止值過低的保護---腳本類"></a>
<a name="entry-api-uo-setrunmounttimer-3檢查防止值過低的保護---腳本類"></a>
#### 3。檢查防止值過低的保護 - 腳本類

**參數與執行流程：**

- 應用 Value=1 後等於100。此範例不移動字元並恢復原始間距。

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
        var previous = UO.GetRunMountTimer();
        try
        {
            UO.SetRunMountTimer(1);
            var applied = UO.GetRunMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetRunMountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-命令實作"></a>
<a name="entry-api-uo-setrunmounttimer-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-uosetrunmounttimervalue--uosetrunmounttimerany"></a>
<a name="entry-api-uo-setrunmounttimer-uosetrunmounttimervalue--uosetrunmounttimerany"></a>
#### `UO.SetRunMountTimer(value)` — `UO.SetRunMountTimer(Any)`

**參數:** `value` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-9#helper-9c3305da89b5f235).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](ZH-TW-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 100)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](ZH-TW-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setrunmounttimer":

                    state.RunMountTimer = ClampMoveTimer(Arg(0), 100);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-setrunmounttimer-uo-setrununmounttimer"></a>


<a name="entry-api-uo-setrununmounttimer"></a>

<a name="entry-api-uo-setrununmounttimer-uosetrununmounttimer"></a>
## UO.SetRunUnmountTimer

[Українська](UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setrununmounttimer)

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-c-簽章"></a>
<a name="entry-api-uo-setrununmounttimer-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetRunUnmountTimer(object? value);
```

設定步行步幅間隔。用於故意減慢或恢復到標準速度。您無法使用此命令將移動速度加快到超出標準速度。

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-參數"></a>
<a name="entry-api-uo-setrununmounttimer-參數"></a>
### 參數

- `value` — 所需的整數毫秒數。範圍200..2000；較小的值，包括0和負值，上升到200，較大的值下降到2000。

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-傳回值"></a>
<a name="entry-api-uo-setrununmounttimer-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話。若要讀取應用的間距，請使用 UO.GetRunUnmountTimer()。這不是伺服器對步驟的確認。

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-行為"></a>
<a name="entry-api-uo-setrununmounttimer-行為"></a>
### 行為

- 此設定適用於步行模式。標準和最小允許值為200 ms；上限為2000毫秒。其他三種模式有單獨的設定。
- 這是角色的本地移動間隔，而不是 ping、FPS、尋路超時或測量的伺服器步驟持續時間。增加數量會減慢移動速度；低於標準間隔不會加快資料包的發送速度。
- 隊伍本身不會開始移動，不會登上坐騎，也不會改變步行/跑步模式。駕駛時選擇模式；客戶端也會考慮伺服器指定的速度模式和航班。
- 此設定對於該客戶端的移動是通用的：可以透過手動控制、地圖路線和其他腳本來使用。暫時更改，保留先前的值，操作結束後恢復；不要同時從多個程式更改一種模式。
- 轉身和斜步與正常動作不同。伺服器確認、通訊延遲和障礙可能會增加實際時間。客戶端不會發送一系列加速步驟來彌補遺失的幀。
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-獨立的-c-腳本"></a>
<a name="entry-api-uo-setrununmounttimer-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-簡單範例"></a>
<a name="entry-api-uo-setrununmounttimer-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetRunUnmountTimer");
UO.SetRunUnmountTimer(200);
```

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-1恢復標準節奏---直接腳本"></a>
<a name="entry-api-uo-setrununmounttimer-1恢復標準節奏---直接腳本"></a>
#### 1。恢復標準節奏 - 直接腳本

**參數與執行流程：**

- 值=200 — 毫秒。該呼叫設定後續移動，但不啟動路線。

```csharp
UO.SetRunUnmountTimer(200);
```

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-2暫時減慢一個動作請求---腳本功能"></a>
<a name="entry-api-uo-setrununmounttimer-2暫時減慢一個動作請求---腳本功能"></a>
#### 2。暫時減慢一個動作請求 - 腳本功能

**參數與執行流程：**

- 值=300 將 100 毫秒加到標準間隔。這項變更僅適用於步行跑步。例如，選擇一個自由方向。
- UO.Step 得到 Direction=2 且正在運行=true。代碼7只能表示轉彎；其他代碼不是true/false。 `finally` 在正常關機或錯誤處理時恢復先前的設定。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetRunUnMountTimer();
    try
    {
        UO.SetRunUnmountTimer(300);
        var stepResult = UO.Step(2, true);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetRunUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-3檢查防止值過低的保護---腳本類"></a>
<a name="entry-api-uo-setrununmounttimer-3檢查防止值過低的保護---腳本類"></a>
#### 3。檢查防止值過低的保護 - 腳本類

**參數與執行流程：**

- 應用 Value=1 後等於200。此範例不移動字元並恢復原始間距。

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
        var previous = UO.GetRunUnMountTimer();
        try
        {
            UO.SetRunUnmountTimer(1);
            var applied = UO.GetRunUnMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetRunUnmountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-命令實作"></a>
<a name="entry-api-uo-setrununmounttimer-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-uosetrununmounttimervalue--uosetrununmounttimerany"></a>
<a name="entry-api-uo-setrununmounttimer-uosetrununmounttimervalue--uosetrununmounttimerany"></a>
#### `UO.SetRunUnmountTimer(value)` — `UO.SetRunUnmountTimer(Any)`

**參數:** `value` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-F#helper-f7bbd8d82fe16e41).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](ZH-TW-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 200)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](ZH-TW-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setrununmounttimer":

                    state.RunUnmountTimer = ClampMoveTimer(Arg(0), 200);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-setrununmounttimer-uo-setwalkmounttimer"></a>


