# UO 指令 14

<a name="entry-api-uo-globalchatsendmsg"></a>

[Українська](UO-Commands-18#entry-api-uo-globalchatsendmsg) · [Русский](RU-UO-Commands-18#entry-api-uo-globalchatsendmsg) · [English](EN-UO-Commands-14#entry-api-uo-globalchatsendmsg) · [Deutsch](DE-UO-Commands-15#entry-api-uo-globalchatsendmsg) · [Français](FR-UO-Commands-15#entry-api-uo-globalchatsendmsg) · [Italiano](IT-UO-Commands-15#entry-api-uo-globalchatsendmsg) · [Español](ES-UO-Commands-15#entry-api-uo-globalchatsendmsg) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-globalchatsendmsg) · [日本語](JA-UO-Commands-16#entry-api-uo-globalchatsendmsg) · [한국어](KO-UO-Commands-15#entry-api-uo-globalchatsendmsg)

<a name="entry-api-uo-globalchatsendmsg-uoglobalchatsendmsg"></a>
## UO.GlobalChatSendMsg

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-globalchatsendmsg-c-簽章"></a>
### C# 簽章

```csharp
void UO.GlobalChatSendMsg(object? msgText);
```

向全域聊天發送訊息。

<a name="entry-api-uo-globalchatsendmsg-參數"></a>
### 參數

- `msgText` — 透過 ToString 發送文字；儲存為已傳送。

<a name="entry-api-uo-globalchatsendmsg-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-globalchatsendmsg-行為"></a>
### 行為

- 發送帶有傳輸文字的 Send_ChatMessageCommand。通道使用客戶端/伺服器聊天狀態；團隊本身不選擇頻道。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

<a name="entry-api-uo-globalchatsendmsg-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-globalchatsendmsg-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.GlobalChatSendMsg");
UO.GlobalChatSendMsg("Hello");
```

<a name="entry-api-uo-globalchatsendmsg-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 向全域聊天發送訊息。

```csharp
UO.GlobalChatSendMsg("Hello");
```

<a name="entry-api-uo-globalchatsendmsg-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 發送帶有傳輸文字的 Send_ChatMessageCommand。通道使用客戶端/伺服器聊天狀態；團隊本身不選擇頻道。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Hello";
    if (Truth(UO.IsOnline()))
    {
        UO.GlobalChatSendMsg(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-globalchatsendmsg-3完整的輔助函數---腳本類"></a>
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
        SendText("Hello");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.GlobalChatSendMsg(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-globalchatsendmsg-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-globalchatsendmsg-uoglobalchatsendmsgmsgtext--uoglobalchatsendmsgany"></a>
#### `UO.GlobalChatSendMsg(msgText)` — `UO.GlobalChatSendMsg(Any)`

**參數:** `msgText` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-6#helper-6a1f49a0b42e2c49).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatSend`](ZH-TW-Runtime-Helpers-F#helper-f754b355dd89436c): `bridge.GlobalChatSend(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "globalchatsendmsg": bridge.GlobalChatSend(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gold"></a>

[Українська](UO-Commands-18#entry-api-uo-gold) · [Русский](RU-UO-Commands-18#entry-api-uo-gold) · [English](EN-UO-Commands-14#entry-api-uo-gold) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gold) · [Français](FR-UO-Commands-15#entry-api-uo-gold) · [Italiano](IT-UO-Commands-15#entry-api-uo-gold) · [Español](ES-UO-Commands-15#entry-api-uo-gold) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gold) · [日本語](JA-UO-Commands-16#entry-api-uo-gold) · [한국어](KO-UO-Commands-15#entry-api-uo-gold)

<a name="entry-api-uo-gold-uogold"></a>
## UO.Gold

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-gold-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.Gold();
```

從目前角色的狀態讀取金幣數量。

<a name="entry-api-uo-gold-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-gold-傳回值"></a>
### 傳回值

int/double 是非負和0..4294967295。返回並包含2147483647int，高於double（Double），精確表示任何32位無符號整數。 0 也表示目前沒有未刪除的玩家或收到的金額。這不是bool、ID、堆疊數量或背包/銀行旁路。

<a name="entry-api-uo-gold-行為"></a>
### 行為

- 沒有參數。從 CharacterStatus (0x11) ​​讀取 Player.Gold 快取。伺服器決定其計數器中包含哪些金幣；該團隊不會檢查袋子或索取銀行餘額。沒有/被摧毀的玩家 - 0；幽靈存在可以維持一定的狀態量。
- ReadGoldValue 讀取橋接一次。 Gold。舊的C#橋保留Int32簽章並傳送UInt32位元。未经检查的转换恢复未签名的总和；少量变成int，大量变成double。最高有效位元不再使餘額變成負值。轉換是本地的，沒有包。
- 每次呼叫都會重新讀取本地資料。變數儲存快照；各個讀取可能會收到不同的伺服器更新。非零結果不會測試連線。零可以是一個值，也可以沒有資料。

<a name="entry-api-uo-gold-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-gold-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.Gold();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gold-1提取收到的金額---直接腳本"></a>
#### 1。提取收到的金額 - 直接腳本

**參數與執行流程：**

- amount 儲存一個結果；轉換。 ToString 將其格式化為雜誌。黃金不會被尋找、攜帶或花費。

```csharp
var amount = UO.Gold();
UO.Print("Status gold: " + Convert.ToString(amount));
```

<a name="entry-api-uo-gold-2功能全canafford價格大-腳本功能"></a>
#### 2。功能全CanAfford價格大-腳本功能

**參數與執行流程：**

- Price=3000000000.0 是價格範例，而不是限制。 CanAfford(price) 拒絕負價格或沒有玩家，讀取一次金額並回傳 bool: true 或 false 如果金額 >= 價格。金额本身并不是bool。此函數的完整定義如下。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var price = 3000000000.0;
    if (Truth(Truth(CanAfford(price)) == true))
    {
        UO.Print("Local balance is sufficient");
    }
    else
    {
        UO.Print("Local check failed");
    }

    return null;
}

dynamic CanAfford(dynamic price)
{
    if (Truth(price < 0) || Truth(UO.Self() == 0))
    {
        return false;
    }

    var amount = UO.Gold();
    return amount >= price;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gold-3觀察餘額變動---腳本類"></a>
#### 3。觀察餘額變動 - 腳本類

**參數與執行流程：**

- 之前/之后分隔 UO.Wait(500) 毫秒。當餘額減少時，difference=after-before 可以為負數；這不是固定的無符號計數器溢位。可能会错过临时更新和角色更改。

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
        var before = UO.Gold();
        await Delay(500);
        var after = UO.Gold();
        var difference = after - before;
        UO.Print("Balance change: " + Convert.ToString(difference));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gold-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-gold-uogold--uogold"></a>
#### `UO.Gold()` — `UO.Gold()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-0#helper-054b00a5265161b6).
- [`InjectionScript.Runtime.InjectionApiUO.ReadGoldValue`](ZH-TW-Runtime-Helpers-A#helper-a0aed13176f44d44): `ReadGoldValue()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "gold": return ReadGoldValue();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-grab"></a>

[Українська](UO-Commands-18#entry-api-uo-grab) · [Русский](RU-UO-Commands-18#entry-api-uo-grab) · [English](EN-UO-Commands-14#entry-api-uo-grab) · [Deutsch](DE-UO-Commands-15#entry-api-uo-grab) · [Français](FR-UO-Commands-16#entry-api-uo-grab) · [Italiano](IT-UO-Commands-15#entry-api-uo-grab) · [Español](ES-UO-Commands-15#entry-api-uo-grab) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-grab) · [日本語](JA-UO-Commands-16#entry-api-uo-grab) · [한국어](KO-UO-Commands-16#entry-api-uo-grab)

<a name="entry-api-uo-grab-uograb"></a>
## UO.Grab

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-grab-c-簽章"></a>
### C# 簽章

```csharp
int UO.Grab();
int UO.Grab(object? id);
int UO.Grab(object? amount, object? id);
int UO.Grab(object? amount, object? item, object? container);
int UO.Grab(object? amount, object? item, object? container, object? timeout);
```

將項目傳輸到指定/接收容器，或開啟項目選擇。

<a name="entry-api-uo-grab-參數"></a>
### 參數

- `id` — 項目的序號/別名。沒有參數，互動式選擇就開始了；只要有一個參數1，就採用該項目的單位。
- `item` — 項目的序號/別名。沒有參數，互動式選擇就開始了；只要有一個參數1，就採用該項目的單位。
- `id / item` — 項目的序號/別名。沒有參數，互動式選擇就開始了；只要有一個參數1，就採用該項目的單位。
- `amount` — 在表格中 2..4 — 數量作為第一個參數，然後是項目。 0 根據規則表示整個堆疊 MoveItem;不要使用 Grab(item) 表單更改訂單。
- `container` - 僅表格 3/4：明確賦值。沒有它 - 狀態。 ReceivingContainer，如果>0，否則backpack。目的地中的self/my/backpack線表示背包； ground - 接地。
- `timeout` - 4 僅形式，毫秒。發送至CompactMoveItem等待確認；座標ground取自self，容器 - 0xFFFF/0xFFFF/0。

<a name="entry-api-uo-grab-傳回值"></a>
### 傳回值

數位標誌int：1－接受互動選擇，或依照選擇的形式接受/確認轉帳；0 - 失敗/沒有適當的物品。無爭議結果並不意味著該項目已被轉移。

<a name="entry-api-uo-grab-行為"></a>
### 行為

- CompactGrab保留歷史形式Grab(item)=1單位。沒有超時的表單使用CompactMoveItem，無需強制確認等待；超時的形式指定UO.Wait=true。
- 串行0立即給出0。未解決/不適當的物件由MoveItem進一步檢查。伺服器規則、堆疊數量和目前容器會影響結果。三/四個參數不是放置座標。
- amount<=0 請求整個堆疊。在有超時的表單中，負暫停變為0，但至少執行一次本地檢查；檢查UO.Wait(10)之間。部分轉移透過初始數量的減少來確認，完全轉移透過分配來確認，對於groundX/Y/Z。這是對世界狀況的觀察，而不是來自 ID 請求的新協定回應；已經合適的狀態可以立即給出1。即使請求可能已經發送，超時也會給出0。

<a name="entry-api-uo-grab-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-grab-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Grab();
UO.Print("Grab: " + Convert.ToString(result));
```

<a name="entry-api-uo-grab-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 將項目傳輸到指定/接收容器，或開啟項目選擇。

```csharp
var accepted = UO.Grab();
UO.Print(accepted);
```

<a name="entry-api-uo-grab-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- CompactGrab保留歷史形式Grab(item)=1單位。沒有超時的表單使用CompactMoveItem，無需強制確認等待；超時的形式指定UO.Wait=true。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lastobject")))
    {
        UO.Print(UO.Grab("lastobject"));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-grab-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 串行0立即給出0。未解決/不適當的物件由MoveItem進一步檢查。伺服器規則、堆疊數量和目前容器會影響結果。三/四個參數不是放置座標。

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
        if (Truth(UO.Exists("lastobject")))
        {
            UO.Print(UO.Grab(0, "lastobject", "backpack", 2000));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-grab-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-grab-uograb--uograb"></a>
#### `UO.Grab()` — `UO.Grab()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](ZH-TW-Runtime-Helpers-1#helper-1f5633265a73bcf9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveGrabTarget`](ZH-TW-Runtime-Helpers-9#helper-94efdc1846dbdcf6): `bridge.RequestInteractiveGrabTarget()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Grab() => bridge.RequestInteractiveGrabTarget();
```

<a name="entry-api-uo-grab-uograbid--uograbany"></a>
#### `UO.Grab(id)` — `UO.Grab(Any)`

**參數:** `id` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](ZH-TW-Runtime-Helpers-7#helper-788f5e1f7de35554).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](ZH-TW-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { id })`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Grab(InjectionValue id) => CompactGrab(new[] { id });
```

<a name="entry-api-uo-grab-uograbamount-id--uograbanyany"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Any,Any)`

**參數:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**結果:** `int` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-1#helper-122342286e4d804c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](ZH-TW-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(arguments)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "grab": return new InjectionValue(CompactGrab(arguments));
```

<a name="entry-api-uo-grab-uograbamount-id--uograbintegerinteger"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Integer,Integer)`

**參數:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](ZH-TW-Runtime-Helpers-9#helper-9de25da214ad407a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](ZH-TW-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, int id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="entry-api-uo-grab-uograbamount-id--uograbintegerstring"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Integer,String)`

**參數:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](ZH-TW-Runtime-Helpers-2#helper-2a5f4d88b41ec552).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](ZH-TW-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="entry-api-uo-grab-uograbamount-id--uograbstringstring"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(String,String)`

**參數:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](ZH-TW-Runtime-Helpers-C#helper-cb7addcb2c79b773).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](ZH-TW-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Grab(string amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="entry-api-uo-grab-uograbamount-item-container--uograbanyanyany"></a>
#### `UO.Grab(amount, item, container)` — `UO.Grab(Any,Any,Any)`

**參數:** `amount` (Any), `item` (Any), `container` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Grab]`](ZH-TW-Runtime-Helpers-A#helper-aecfe80af7fdacd9).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](ZH-TW-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactGrab(values))
```

<a name="entry-api-uo-grab-uograbamount-item-container-timeout--uograbanyanyanyany"></a>
#### `UO.Grab(amount, item, container, timeout)` — `UO.Grab(Any,Any,Any,Any)`

**參數:** `amount` (Any), `item` (Any), `container` (Any), `timeout` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Grab]`](ZH-TW-Runtime-Helpers-A#helper-aecfe80af7fdacd9).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](ZH-TW-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactGrab(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ground"></a>

[Українська](UO-Commands-18#entry-api-uo-ground) · [Русский](RU-UO-Commands-18#entry-api-uo-ground) · [English](EN-UO-Commands-14#entry-api-uo-ground) · [Deutsch](DE-UO-Commands-15#entry-api-uo-ground) · [Français](FR-UO-Commands-16#entry-api-uo-ground) · [Italiano](IT-UO-Commands-15#entry-api-uo-ground) · [Español](ES-UO-Commands-15#entry-api-uo-ground) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-ground) · [日本語](JA-UO-Commands-16#entry-api-uo-ground) · [한국어](KO-UO-Commands-16#entry-api-uo-ground)

<a name="entry-api-uo-ground-uoground"></a>
## UO.Ground

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-ground-c-簽章"></a>
### C# 簽章

```csharp
int UO.Ground();
```

傳回搜尋容器參數或傳送目的地的特殊土地指示符。

<a name="entry-api-uo-ground-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-ground-傳回值"></a>
### 傳回值

int，永远是0。这个零是有效的地面指示符，不是false，不是搜索错误，不是ID项目，graphic，地图编号或坐标。不要檢查Ground()作為成功的標誌；檢查傳遞該值的搜尋或傳輸結果。

<a name="entry-api-uo-ground-行為"></a>
### 行為

- 沒有參數。 Ground() 呼叫本身不搜尋任何東西，不移動任何東西，不開啟目標，不傳送資料包，也不改變先前搜尋的結果。進入遊戲前，同樣返回0。
- 發送 FindType、FindList、Count、FindTypeEx、FindTypesArrayEx、CountEx 或 MoveItem 指令到容器/目標位置。搜尋會看到載入的世界對象，但不會載入遠處的儲存格。用於傳輸到地面 X/Y/Z - 世界座標，而不是容器視窗像素。
- FindType(type, color) 仍然在庫存中尋找：第二個參數是顏色。對於土地，寫 FindType(type,顏色,UO.Ground())。在舊緊湊型FindType/MoveItem中，數字-1表示庫存；在相容的FindTypeEx/FindTypesArrayEx/CountEx - 1 也允許作為接地。使用UO.Ground()或明確名稱ground，請勿在未經檢查的情況下在不同指令之間傳遞數字名稱。
- 命令與上述範例之間的符號差異描述了該客戶端。

<a name="entry-api-uo-ground-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-ground-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Ground();
UO.Print("Ground: " + Convert.ToString(result));
```

<a name="entry-api-uo-ground-1讀取土地符號---直接腳本"></a>
#### 1。讀取土地符號 - 直接腳本

**參數與執行流程：**

- 目的地接收int0，Print輸出該數字。呼叫本身不會丟棄任何內容。

```csharp
var destination = UO.Ground();
UO.Print(Convert.ToString(destination));
```

<a name="entry-api-uo-ground-2找到地上的一堆金子---腳本函數"></a>
#### 2。找到地上的一堆金子 - 腳本函數

**參數與執行流程：**

- 0x0EED - 金色圖形；第二個-1表示任何hue。 Ground() 設定全域搜索，false 停用容器遞歸。如果沒有結果，FindTypeEx 回傳 1 serial 或 0。 != 0 檢查此serial。使用當前的FindDistance/FindVertical和列表Ignore。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    if (Truth(id != 0))
    {
        UO.Print(Hex(id));
    }
    else
    {
        UO.Print("0");
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ground-3地球上找兩個圖的完整函數-腳本類"></a>
#### 3。地球上找兩個圖的完整函數-腳本類

**參數與執行流程：**

- FindGroundTypes（firstType、secondType、半徑、高度）搜尋半徑=5、高度=10的黃金0x0EED和黑珍珠0x0F7A。宣告變數類型[1]建立兩個儲存格；顏色[0]和容器[0] - 各一個。整個堆疊算一個結果；類型/顏色是可選的，相交的容器不會重複ID。函數傳回已儲存的陣列serial；最終恢復了這兩個極限。每個ID的主要輸出。完整給出了功能代碼。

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
        var ids = FindGroundTypes(0x0EED, 0x0F7A, 5, 10);
        foreach (var id in ids)
        {
            UO.Print(Hex(id));
        }

        return null;
    }

    dynamic FindGroundTypes(dynamic firstType, dynamic secondType, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = UO.Ground();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypesArrayEx(types, colors, containers, false);
            return UO.GetFoundItems();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

<a name="entry-api-uo-ground-4將已知項目移至角色的儲存格---直接腳本"></a>
#### 4。將已知項目移至角色的儲存格 - 直接腳本

**參數與執行流程：**

- 將 0x40001001 替換為可用項目的 serial。 IsObjectExists 首先檢查已載入的物件。 MoveItem(物品、金額、目的地、X、Y、Z)：金額=0 - 整個堆棧、Ground() - 土地、GetX/GetY/GetZ - 角色的世界單元。若客戶端接受了轉帳請求，結果為1，否則為0。這是MoveItem的結果，而不是Ground()，也不是來自伺服器的傳送確認。

```csharp
var item = 0x40001001;
if (Truth(UO.IsObjectExists(item)))
{
    var result = UO.MoveItem(item, 0, UO.Ground(), UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ground-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-ground-uoground--uoground"></a>
#### `UO.Ground()` — `UO.Ground()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-1#helper-1da3669ea6f4da62).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "ground": return new InjectionValue(0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gumpautocheckbox"></a>

[Українська](UO-Commands-18#entry-api-uo-gumpautocheckbox) · [Русский](RU-UO-Commands-18#entry-api-uo-gumpautocheckbox) · [English](EN-UO-Commands-14#entry-api-uo-gumpautocheckbox) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gumpautocheckbox) · [Français](FR-UO-Commands-16#entry-api-uo-gumpautocheckbox) · [Italiano](IT-UO-Commands-15#entry-api-uo-gumpautocheckbox) · [Español](ES-UO-Commands-15#entry-api-uo-gumpautocheckbox) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gumpautocheckbox) · [日本語](JA-UO-Commands-16#entry-api-uo-gumpautocheckbox) · [한국어](KO-UO-Commands-16#entry-api-uo-gumpautocheckbox)

<a name="entry-api-uo-gumpautocheckbox-uogumpautocheckbox"></a>
## UO.GumpAutoCheckBox

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-gumpautocheckbox-c-簽章"></a>
### C# 簽章

```csharp
void UO.GumpAutoCheckBox(object? checkBoxID, object? value);
```

在第一個合適的伺服器群組中設定元素的值一次；如果該元素尚不存在，則節省等待。

<a name="entry-api-uo-gumpautocheckbox-參數"></a>
### 參數

- `checkBoxID` - int - 對應型別元素的確切ID。這不是索引，不是 GumpID，也不是 serial 視窗； 0 是通常的ID，沒有替換第一個元素。
- `value` - int - 1 打开，0 关闭。非零数值还包括；推荐0/1。選擇一個單選按鈕將取消選擇其群組中相鄰的單選按鈕。

<a name="entry-api-uo-gumpautocheckbox-傳回值"></a>
### 傳回值

void - 不回傳任何內容：既不成功，也不回傳新值，也不回傳伺服器確認。

<a name="entry-api-uo-gumpautocheckbox-行為"></a>
### 行為

- 首先檢查當前介面順序中的現有窗口，然後檢查新的或更新的伺服器佈局。在類型和 ID 的第一個匹配上觸發一次。對於特定窗口，使用 NumGump* 和索引。
- 所有待處理欄位都會在自動按鈕回應之前套用。在一個腳本中重複相同類型和ID會取代尚未執行的值。限制 — 1024 待處理的客戶端欄位；超過會導致腳本錯誤。
- 正常完成過程可節省等待時間。用他的名字取消所有者或 Terminate可以消除他的等待；TerminateAll 刪除所有內容，包括完成程序後剩餘的內容。改變世界可以清除佇列。期望不會儲存到設定檔中。

<a name="entry-api-uo-gumpautocheckbox-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-gumpautocheckbox-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.GumpAutoCheckBox");
UO.GumpAutoCheckBox(33, 1);
```

<a name="entry-api-uo-gumpautocheckbox-1立即填充-直接腳本"></a>
#### 1。立即填充-直接腳本

**參數與執行流程：**

- 第一個參數33是所需元素的範例ID；將其替換為 InfoGump 中的真實ID。第二個是要設定的值。如果沒有元素，則操作保持待定狀態。

```csharp
UO.GumpAutoCheckBox(33, 1);
```

<a name="entry-api-uo-gumpautocheckbox-2打開前填充---腳本函數"></a>
#### 2。打開前填充 - 腳本函數

**參數與執行流程：**

- 33是元素的ID，100是確認ButtonID的範例，0x40001234是開啟表單的物件的serial。將所有三個值替換為您自己的值。即使視窗稍後到達，該欄位也會在答案之前填寫。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GumpAutoCheckBox(33, 1);
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="entry-api-uo-gumpautocheckbox-3替換待處理值---腳本類"></a>
#### 3。替換待處理值 - 腳本類

**參數與執行流程：**

- 兩個呼叫都使用ID33。如果該元素尚未出現，則套用最後一個值。如果視窗已打開，則這兩項變更都會立即按順序執行。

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
        UO.GumpAutoCheckBox(33, 1);
        UO.GumpAutoCheckBox(33, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gumpautocheckbox-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-gumpautocheckbox-uogumpautocheckboxcheckboxid-value--uogumpautocheckboxanyany"></a>
#### `UO.GumpAutoCheckBox(checkBoxID, value)` — `UO.GumpAutoCheckBox(Any,Any)`

**參數:** `checkBoxID` (Any), `value` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-2#helper-28cfda0722e95f0b).
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](ZH-TW-Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("checkbox", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "gumpautocheckbox": QueueGumpControl("checkbox", Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gumpautoradiobutton"></a>

[Українська](UO-Commands-18#entry-api-uo-gumpautoradiobutton) · [Русский](RU-UO-Commands-18#entry-api-uo-gumpautoradiobutton) · [English](EN-UO-Commands-14#entry-api-uo-gumpautoradiobutton) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gumpautoradiobutton) · [Français](FR-UO-Commands-16#entry-api-uo-gumpautoradiobutton) · [Italiano](IT-UO-Commands-15#entry-api-uo-gumpautoradiobutton) · [Español](ES-UO-Commands-15#entry-api-uo-gumpautoradiobutton) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gumpautoradiobutton) · [日本語](JA-UO-Commands-17#entry-api-uo-gumpautoradiobutton) · [한국어](KO-UO-Commands-16#entry-api-uo-gumpautoradiobutton)

<a name="entry-api-uo-gumpautoradiobutton-uogumpautoradiobutton"></a>
## UO.GumpAutoRadiobutton

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-gumpautoradiobutton-c-簽章"></a>
### C# 簽章

```csharp
void UO.GumpAutoRadiobutton(object? radiobuttonID, object? value);
```

在第一個合適的伺服器群組中設定元素的值一次；如果該元素尚不存在，則節省等待。

<a name="entry-api-uo-gumpautoradiobutton-參數"></a>
### 參數

- `radiobuttonID` - int - 對應型別元素的確切ID。這不是索引，不是 GumpID，也不是 serial 視窗； 0 是通常的ID，沒有替換第一個元素。
- `value` - int - 1 打开，0 关闭。非零数值还包括；推荐0/1。選擇一個單選按鈕將取消選擇其群組中相鄰的單選按鈕。

<a name="entry-api-uo-gumpautoradiobutton-傳回值"></a>
### 傳回值

void - 不回傳任何內容：既不成功，也不回傳新值，也不回傳伺服器確認。

<a name="entry-api-uo-gumpautoradiobutton-行為"></a>
### 行為

- 首先檢查當前介面順序中的現有窗口，然後檢查新的或更新的伺服器佈局。在類型和 ID 的第一個匹配上觸發一次。對於特定窗口，使用 NumGump* 和索引。
- 所有待處理欄位都會在自動按鈕回應之前套用。在一個腳本中重複相同類型和ID會取代尚未執行的值。限制 — 1024 待處理的客戶端欄位；超過會導致腳本錯誤。
- 正常完成過程可節省等待時間。用他的名字取消所有者或 Terminate可以消除他的等待；TerminateAll 刪除所有內容，包括完成程序後剩餘的內容。改變世界可以清除佇列。期望不會儲存到設定檔中。

<a name="entry-api-uo-gumpautoradiobutton-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-gumpautoradiobutton-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.GumpAutoRadiobutton");
UO.GumpAutoRadiobutton(33, 1);
```

<a name="entry-api-uo-gumpautoradiobutton-1立即填充-直接腳本"></a>
#### 1。立即填充-直接腳本

**參數與執行流程：**

- 第一個參數33是所需元素的範例ID；將其替換為 InfoGump 中的真實ID。第二個是要設定的值。如果沒有元素，則操作保持待定狀態。

```csharp
UO.GumpAutoRadiobutton(33, 1);
```

<a name="entry-api-uo-gumpautoradiobutton-2打開前填充---腳本函數"></a>
#### 2。打開前填充 - 腳本函數

**參數與執行流程：**

- 33是元素的ID，100是確認ButtonID的範例，0x40001234是開啟表單的物件的serial。將所有三個值替換為您自己的值。即使視窗稍後到達，該欄位也會在答案之前填寫。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GumpAutoRadiobutton(33, 1);
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="entry-api-uo-gumpautoradiobutton-3替換待處理值---腳本類"></a>
#### 3。替換待處理值 - 腳本類

**參數與執行流程：**

- 兩個呼叫都使用ID33。如果該元素尚未出現，則套用最後一個值。如果視窗已打開，則這兩項變更都會立即按順序執行。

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
        UO.GumpAutoRadiobutton(33, 1);
        UO.GumpAutoRadiobutton(33, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gumpautoradiobutton-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-gumpautoradiobutton-uogumpautoradiobuttonradiobuttonid-value--uogumpautoradiobuttonanyany"></a>
#### `UO.GumpAutoRadiobutton(radiobuttonID, value)` — `UO.GumpAutoRadiobutton(Any,Any)`

**參數:** `radiobuttonID` (Any), `value` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-F#helper-fd308f0d26dad287).
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](ZH-TW-Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("radio", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "gumpautoradiobutton": QueueGumpControl("radio", Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gumpautotextentry"></a>

[Українська](UO-Commands-18#entry-api-uo-gumpautotextentry) · [Русский](RU-UO-Commands-18#entry-api-uo-gumpautotextentry) · [English](EN-UO-Commands-14#entry-api-uo-gumpautotextentry) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gumpautotextentry) · [Français](FR-UO-Commands-16#entry-api-uo-gumpautotextentry) · [Italiano](IT-UO-Commands-15#entry-api-uo-gumpautotextentry) · [Español](ES-UO-Commands-15#entry-api-uo-gumpautotextentry) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gumpautotextentry) · [日本語](JA-UO-Commands-17#entry-api-uo-gumpautotextentry) · [한국어](KO-UO-Commands-16#entry-api-uo-gumpautotextentry)

<a name="entry-api-uo-gumpautotextentry-uogumpautotextentry"></a>
## UO.GumpAutoTextEntry

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-gumpautotextentry-c-簽章"></a>
### C# 簽章

```csharp
void UO.GumpAutoTextEntry(object? textEntryID, object? value);
```

在第一個合適的伺服器群組中設定元素的值一次；如果該元素尚不存在，則節省等待。

<a name="entry-api-uo-gumpautotextentry-參數"></a>
### 參數

- `textEntryID` - int - 對應型別元素的確切ID。這不是索引，不是 GumpID，也不是 serial 視窗； 0 是通常的ID，沒有替換第一個元素。
- `value` - string - 欄位文本，包括用於清除的空白行。保留對欄位本身的長度和允許的字元的限制。

<a name="entry-api-uo-gumpautotextentry-傳回值"></a>
### 傳回值

void - 不回傳任何內容：既不成功，也不回傳新值，也不回傳伺服器確認。

<a name="entry-api-uo-gumpautotextentry-行為"></a>
### 行為

- 首先檢查當前介面順序中的現有窗口，然後檢查新的或更新的伺服器佈局。在類型和 ID 的第一個匹配上觸發一次。對於特定窗口，使用 NumGump* 和索引。
- 所有待處理欄位都會在自動按鈕回應之前套用。在一個腳本中重複相同類型和ID會取代尚未執行的值。限制 — 1024 待處理的客戶端欄位；超過會導致腳本錯誤。
- 正常完成過程可節省等待時間。用他的名字取消所有者或 Terminate可以消除他的等待；TerminateAll 刪除所有內容，包括完成程序後剩餘的內容。改變世界可以清除佇列。期望不會儲存到設定檔中。
- 受字段限制的文字可以縮短或拒絕；找到的元素仍然消耗一次性操作。該命令不發送按鈕回應，也不等待伺服器。要檢查，請使用GetGumpInfo/NumGumpTextEntry。

<a name="entry-api-uo-gumpautotextentry-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-gumpautotextentry-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.GumpAutoTextEntry");
UO.GumpAutoTextEntry(33, "500");
```

<a name="entry-api-uo-gumpautotextentry-1立即填充-直接腳本"></a>
#### 1。立即填充-直接腳本

**參數與執行流程：**

- 第一個參數33是所需元素的範例ID；將其替換為 InfoGump 中的真實ID。第二個是要設定的值。如果沒有元素，則操作保持待定狀態。

```csharp
UO.GumpAutoTextEntry(33, "500");
```

<a name="entry-api-uo-gumpautotextentry-2打開前填充---腳本函數"></a>
#### 2。打開前填充 - 腳本函數

**參數與執行流程：**

- 33是元素的ID，100是確認ButtonID的範例，0x40001234是開啟表單的物件的serial。將所有三個值替換為您自己的值。即使視窗稍後到達，該欄位也會在答案之前填寫。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GumpAutoTextEntry(33, "500");
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="entry-api-uo-gumpautotextentry-3替換待處理值---腳本類"></a>
#### 3。替換待處理值 - 腳本類

**參數與執行流程：**

- 兩個呼叫都使用ID33。如果該元素尚未出現，則套用最後一個值。如果視窗已打開，則這兩項變更都會立即按順序執行。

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
        UO.GumpAutoTextEntry(33, "500");
        UO.GumpAutoTextEntry(33, "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gumpautotextentry-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-gumpautotextentry-uogumpautotextentrytextentryid-value--uogumpautotextentryanyany"></a>
#### `UO.GumpAutoTextEntry(textEntryID, value)` — `UO.GumpAutoTextEntry(Any,Any)`

**參數:** `textEntryID` (Any), `value` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-B#helper-b811916c34614a7a).
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](ZH-TW-Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("textentry", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "gumpautotextentry": QueueGumpControl("textentry", Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gumpexists"></a>

[Українська](UO-Commands-18#entry-api-uo-gumpexists) · [Русский](RU-UO-Commands-18#entry-api-uo-gumpexists) · [English](EN-UO-Commands-14#entry-api-uo-gumpexists) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gumpexists) · [Français](FR-UO-Commands-16#entry-api-uo-gumpexists) · [Italiano](IT-UO-Commands-15#entry-api-uo-gumpexists) · [Español](ES-UO-Commands-15#entry-api-uo-gumpexists) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gumpexists) · [日本語](JA-UO-Commands-17#entry-api-uo-gumpexists) · [한국어](KO-UO-Commands-16#entry-api-uo-gumpexists)

<a name="entry-api-uo-gumpexists-uogumpexists"></a>
## UO.GumpExists

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-gumpexists-c-簽章"></a>
### C# 簽章

```csharp
int UO.GumpExists(object? id);
int UO.GumpExists(object? firstId, object? secondId);
```

使用一個選擇器或精確的一對 serial/GumpID 檢查伺服器 Gump 是否存在。

<a name="entry-api-uo-gumpexists-參數"></a>
### 參數

- `id` — 單一參數形式：數字 serial、GumpID 或 0 的索引。 -1這裡不選擇最後一個gump。
- `firstId` — 雙參數形式：數字 32 位元 serial，包含具有最高有效位元的負 int。
- `secondId` — 雙參數形式：精確的 32 位元 GumpID。 0 是精確數字，而不是通配符。只有-1切換回firstId的單一參數檢查，如serial/GumpID/index。

<a name="entry-api-uo-gumpexists-傳回值"></a>
### 傳回值

int - 1，如果對應的視窗現在存在； 0 否則。不返回索引、serial或匹配數。

<a name="entry-api-uo-gumpexists-行為"></a>
### 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。
- 該檢查不選擇視窗也不保留它。 ID對作為一個整體進行檢查； ID 具有最高有效位元不會禁用濾波器。

<a name="entry-api-uo-gumpexists-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-gumpexists-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.GumpExists(0x87654321);
UO.Print("GumpExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-gumpexists-1檢查已知的id---直接腳本"></a>
#### 1。檢查已知的ID - 直接腳本

**參數與執行流程：**

- 0x87654321 — 所需的 GumpID 或 serial。一個參數不區分這些空間ID。

```csharp
var exists = UO.GumpExists(0x87654321);
UO.Print(Convert.ToString(exists));
```

<a name="entry-api-uo-gumpexists-2檢查精確對---腳本函數"></a>
#### 2。檢查精確對 - 腳本函數

**參數與執行流程：**

- 第一個數字是serial，第二個數字是GumpID。有符號的 int 中兩者都是負數，但比較保留了所有 32 位。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var exists = UO.GumpExists(0x87654321, 0x98765432);
    if (Truth(exists))
    {
        UO.Print("Matching pair exists");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gumpexists-3檢查已儲存的識別碼---腳本類"></a>
#### 3。檢查已儲存的識別碼 - 腳本類

**參數與執行流程：**

- info[0]/info[1]屬於同一圖像。存在=1表示該對現在存在；重新開啟具有相同對的視窗與先前的視窗沒有什麼不同。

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
            var exists = UO.GumpExists(info[0], info[1]);
            UO.Print(Convert.ToString(exists));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gumpexists-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-gumpexists-uogumpexistsid--uogumpexistsany"></a>
#### `UO.GumpExists(id)` — `UO.GumpExists(Any)`

**參數:** `id` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.GumpExists`](ZH-TW-Runtime-Helpers-D#helper-d270ddca2ddf12db).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GumpExists`](ZH-TW-Runtime-Helpers-E#helper-e77a925469838189): `bridge.GumpExists(NumberConversions.ToInt(id), -1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int GumpExists(InjectionValue id) => bridge.GumpExists(NumberConversions.ToInt(id), -1);
```

<a name="entry-api-uo-gumpexists-uogumpexistsfirstid-secondid--uogumpexistsanyany"></a>
#### `UO.GumpExists(firstId, secondId)` — `UO.GumpExists(Any,Any)`

**參數:** `firstId` (Any), `secondId` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.GumpExists`](ZH-TW-Runtime-Helpers-7#helper-77759895f17add8d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GumpExists`](ZH-TW-Runtime-Helpers-E#helper-e77a925469838189): `bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(firstId)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int GumpExists(InjectionValue firstId, InjectionValue secondId)

            => bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gumpobject"></a>

[Українська](UO-Commands-18#entry-api-uo-gumpobject) · [Русский](RU-UO-Commands-19#entry-api-uo-gumpobject) · [English](EN-UO-Commands-14#entry-api-uo-gumpobject) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gumpobject) · [Français](FR-UO-Commands-16#entry-api-uo-gumpobject) · [Italiano](IT-UO-Commands-15#entry-api-uo-gumpobject) · [Español](ES-UO-Commands-15#entry-api-uo-gumpobject) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gumpobject) · [日本語](JA-UO-Commands-17#entry-api-uo-gumpobject) · [한국어](KO-UO-Commands-16#entry-api-uo-gumpobject)

<a name="entry-api-uo-gumpobject-uogumpobject"></a>
## UO.GumpObject

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-gumpobject-c-簽章"></a>
### C# 簽章

```csharp
void UO.GumpObject(object? gumpId);
```

選擇現有的伺服器口令以供後續呼叫。

<a name="entry-api-uo-gumpobject-參數"></a>
### 參數

- `gumpId` - int：先符合LocalSerial或ServerSerial，然後在目前的gumps列表中索引零。這些不是 ID 按鈕。

<a name="entry-api-uo-gumpobject-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-gumpobject-行為"></a>
### 行為

- Bridge.SelectGump 儲存 _selectedServerGump。若 serial 不匹配，則採用索引 0..count-1。未找到 - 選定的 Gump 變為 null 並顯示一則訊息。
- Gump 無法打開，也沒有回應傳送到伺服器。開啟/關閉視窗時索引會發生變化；為了穩定選擇，請使用目前的serial/id。

<a name="entry-api-uo-gumpobject-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-gumpobject-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.GumpObject");
UO.GumpObject(0);
```

<a name="entry-api-uo-gumpobject-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 選擇現有的伺服器口令以供後續呼叫。

```csharp
if (Truth(UO.GumpExists(0)))
{
    UO.GumpObject(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gumpobject-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge.SelectGump 儲存 _selectedServerGump。若 serial 不匹配，則採用索引 0..count-1。未找到 - 選定的 Gump 變為 null 並顯示一則訊息。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var serial = UO.GetGumpSerial(0);
        UO.GumpObject(serial);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gumpobject-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- Gump 無法打開，也沒有回應傳送到伺服器。開啟/關閉視窗時索引會發生變化；為了穩定選擇，請使用目前的serial/id。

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
            UO.GumpObject(0);
            UO.Print(UO.LastGump("gumpid"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gumpobject-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-gumpobject-uogumpobjectgumpid--uogumpobjectany"></a>
#### `UO.GumpObject(gumpId)` — `UO.GumpObject(Any)`

**參數:** `gumpId` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-7#helper-7332653f8ee70df2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`](ZH-TW-Runtime-Helpers-7#helper-75060c8b443810f6): `bridge.SelectGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "gumpobject": bridge.SelectGump(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-hp"></a>

[Українська](UO-Commands-18#entry-api-uo-hp) · [Русский](RU-UO-Commands-19#entry-api-uo-hp) · [English](EN-UO-Commands-14#entry-api-uo-hp) · [Deutsch](DE-UO-Commands-15#entry-api-uo-hp) · [Français](FR-UO-Commands-16#entry-api-uo-hp) · [Italiano](IT-UO-Commands-15#entry-api-uo-hp) · [Español](ES-UO-Commands-15#entry-api-uo-hp) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-hp) · [日本語](JA-UO-Commands-17#entry-api-uo-hp) · [한국어](KO-UO-Commands-16#entry-api-uo-hp)

<a name="entry-api-uo-hp-uohp"></a>
## UO.HP

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-hp-c-簽章"></a>
### C# 簽章

```csharp
int UO.HP();
```

從本機模型讀取目前的運行狀況。

<a name="entry-api-uo-hp-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-hp-傳回值"></a>
### 傳回值

int 是「Hits」欄位的值，不是百分比，也不是bool。 0 可以是實值或缺失資料的指示。零最大值不能用作除數。對別人的mobile來說，其意義可能是未知的。 HP/HitsMax 可能包含相對伺服器比例而不是精確點。 HP=0並不能證明死亡；為此有Dead/IsDead。

<a name="entry-api-uo-hp-行為"></a>
### 行為

- 該命令不會開啟狀態，也不會請求伺服器更新。客户端只读取已经加载的数据。不改变特性，也不发送数据包。
- 結果是單獨閱讀。从Exists到下一个挑战，世界可能会发生变化；多个查询不形成原子快照。
- 讀取物件時，World.Get 會拒絕缺少的或 IsDestroyed 並產生 0。 HP/HitsMax從實體中讀取，包括具有這些欄位的項目； Mana/Stamina - 僅適用於行動裝置。沒有爭論，請閱讀self。不帶參數的同名變體不一定有ID的變體：請參閱簽名。
- 對於遺失或損壞的 Player，不帶參數的讀取也會回傳 0。這適用於直接 Mana/Stamina 及其最大值，而不僅僅是透過 World.Get 的表格。存在的死亡角色可以保留價值。

<a name="entry-api-uo-hp-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-hp-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.HP();
UO.Print("HP: " + Convert.ToString(result));
```

<a name="entry-api-uo-hp-1列印你的角色的值---直接腳本"></a>
#### 1。列印你的角色的值 - 直接腳本

**參數與執行流程：**

- 不帶參數的呼叫讀取為self。 value 儲存一個數字，Convert.ToString 僅將其轉換為訊息。

```csharp
var value = UO.HP();
UO.Print("HP: " + Convert.ToString(value));
```

<a name="entry-api-uo-hp-2在檢查或計算中應用值---腳本函數"></a>
#### 2。在檢查或計算中應用值 - 腳本函數

**參數與執行流程：**

- 顯示該欄位應用的閾值或計算。條件中的數字是範例設置，而不是伺服器限制。在除以最大值之前，檢查其正值。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.HP();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-hp-3完整的輔助函數readvalue---腳本類"></a>
#### 3。完整的輔助函數ReadValue - 腳本類

**參數與執行流程：**

- 該名稱沒有 ID 的形式。不含參數的ReadValue讀取self；兩個呼叫由 UO.Wait(1000) 分隔。比較兩個快照可能會錯過中間更改。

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.HP();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-hp-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-hp-uohp--uohp"></a>
#### `UO.HP()` — `UO.HP()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [HP]`](ZH-TW-Runtime-Helpers-C#helper-c761fc769fa9a1d3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](ZH-TW-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
() => bridge.GetHP(bridge.Self)
```

**建立 API:** 這些函式負責註冊 API，不會在每次命令呼叫時重新執行。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ZH-TW-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-http_body"></a>

[Українська](UO-Commands-18#entry-api-uo-http_body) · [Русский](RU-UO-Commands-19#entry-api-uo-http_body) · [English](EN-UO-Commands-14#entry-api-uo-http_body) · [Deutsch](DE-UO-Commands-15#entry-api-uo-http_body) · [Français](FR-UO-Commands-16#entry-api-uo-http_body) · [Italiano](IT-UO-Commands-15#entry-api-uo-http_body) · [Español](ES-UO-Commands-15#entry-api-uo-http_body) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-http_body) · [日本語](JA-UO-Commands-17#entry-api-uo-http_body) · [한국어](KO-UO-Commands-16#entry-api-uo-http_body)

<a name="entry-api-uo-http_body-uohttp_body"></a>
## UO.HTTP_Body

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-http_body-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.HTTP_Body();
```

讀取該腳本最後一個HTTP回應的文字。例如，在 HTTP_Get 之後，您可以使用設定解析 JSON 或將服務的回應與預期字串進行比較。閱讀本身不去網路。

<a name="entry-api-uo-http_body-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-http_body-傳回值"></a>
### 傳回值

string — 儲存的文字。在此運行時中的第一個請求之前、流中的GET之後以及網路錯誤之後 - 空行。正常的答案也有空的主體，例如 HTTP 204。請勿將結果與true/false 進行比較作為交付的指示。

<a name="entry-api-uo-http_body-行為"></a>
### 行為

- 最後的回應僅儲存在腳本的當前運行時。該運行時的下一個GET/POST將取代它；其他同時運行的腳本不會改變它。答案不會儲存到設定檔中。如果您在下一個請求後需要它，請提前將正文和標頭複製到變數中。
- GET/POST 在執行腳本執行緒中等待回應。請求和讀取正文的總時間為20秒。停止腳本會取消等待； HTTP_Body/HTTP_Header 沒什麼期待。即使FileStream被傳輸，整個body也會被載入到記憶體中；這不是大檔案的串流下載。
- 在缺少/未知編碼的情況下，文字根據回應的字元集進行解碼 - UTF-8。答案HTTP 4xx/5xx 也已閱讀。當網路錯誤或逾時時，用戶端寫入錯誤，body和headers變空； Try/Catch 不會取代對預期回應的檢查。腳本取消的範圍進一步擴大。 Try/Catch 可以擷取本機檔案寫入或無效參數錯誤。
- HTTP_Body 只讀取最後一個緩衝區：它不會重複請求，不會清除回應，也不會從其他腳本傳回資料。在二進位 GET 之後，使用 MemoryStream.ToArray() 或儲存的文件，而不是此文字緩衝區。

<a name="entry-api-uo-http_body-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-http_body-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
UO.HTTP_Get("https://example.com/");
object? result = UO.HTTP_Body();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-http_body-1僅允許使用預期文字進行操作---直接腳本"></a>
#### 1。僅允許使用預期文字進行操作 - 直接腳本

**參數與執行流程：**

- 該服務必須返回允許。另一個答案（包括空答案）給出false。範例僅計算解析度；不會觸發移動或戰鬥。
- example.com 地址僅供參考，不提供此類服務。用你自己的替換它們；運行該範例會產生一個真正的HTTP查詢。此範例不執行遊戲操作。

```csharp
UO.HTTP_Get("https://example.com/C#-permission");
var permission = TrimText(UO.HTTP_Body());
return Truth(permission == "allow");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

<a name="entry-api-uo-http_body-2從兩個答案中收集描述---腳本函數"></a>
#### 2。從兩個答案中收集描述 - 腳本函數

**參數與執行流程：**

- 首先，儲存路線名稱，然後請求描述。如果沒有routeName，第二個GET將取代第一個答案。
- example.com 地址僅供參考，不提供此類服務。用你自己的替換它們；運行該範例會產生一個真正的HTTP查詢。此範例不執行遊戲操作。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.HTTP_Get("https://example.com/route-name");
    var routeName = UO.HTTP_Body();
    UO.HTTP_Get("https://example.com/route-description");
    return routeName + ": " + UO.HTTP_Body();
    return null;
}
```

<a name="entry-api-uo-http_body-3將二進位流與文字緩衝區分開---腳本類"></a>
#### 3。將二進位流與文字緩衝區分開 - 腳本類

**參數與執行流程：**

- 在 GET 和 System.IO.MemoryStream 之後，位元組位於流中，HTTP_Body 為空。這個規則也適用於正確的二元答案；空文本並不意味著沒有位元組。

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
        using (var data = new System.IO.MemoryStream())
        {
            UO.HTTP_Get("https://example.com/route-data.bin", data);
            string body = Convert.ToString(UO.HTTP_Body()) ?? "";
            UO.Print($"Binary bytes: {data.Length}; text-body characters: {body.Length}");
            return body;
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-http_body-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-http_body-uohttp_body--uohttp_body"></a>
#### `UO.HTTP_Body()` — `UO.HTTP_Body()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-2#helper-2ea1efdd7dc33b9b).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "http_body": return new InjectionValue(httpBody);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-http_get"></a>

[Українська](UO-Commands-19#entry-api-uo-http_get) · [Русский](RU-UO-Commands-19#entry-api-uo-http_get) · [English](EN-UO-Commands-14#entry-api-uo-http_get) · [Deutsch](DE-UO-Commands-15#entry-api-uo-http_get) · [Français](FR-UO-Commands-16#entry-api-uo-http_get) · [Italiano](IT-UO-Commands-15#entry-api-uo-http_get) · [Español](ES-UO-Commands-15#entry-api-uo-http_get) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-http_get) · [日本語](JA-UO-Commands-17#entry-api-uo-http_get) · [한국어](KO-UO-Commands-16#entry-api-uo-http_get)

<a name="entry-api-uo-http_get-uohttp_get"></a>
## UO.HTTP_Get

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-http_get-c-簽章"></a>
### C# 簽章

```csharp
void UO.HTTP_Get(object? url);
void UO.HTTP_Get(object? url, object? lStream);
```

在 HTTP/HTTPS 上載入資料。適合從您的服務讀取設定或接收檔案；不管理遊戲連線或執行下載的程式碼。

<a name="entry-api-uo-http_get-參數"></a>
### 參數

- `url` - 必需 string：完整地址 http:// 或 https://. 將 example.com 替換為您的服務地址。此請求不需要遊戲和遊戲伺服器；使用進程的正常網路連接，而不是遊戲代理設定檔。
- `lStream` 是可選標準 .NET System.IO.Stream，可寫入：例如 new System.IO.MemoryStream() 或 System.IO.File.Create(path)。沒有它或有0/null，文字顯示為HTTP_Body()。線程接收原始位元組。對於可查找流，先前的內容被重設為零，寫入前後的位置變成0；不可查找執行緒接收對目前位置的寫入。透過 File.Create 建立 FileStream 會立即使檔案無效；父目錄必須存在。不適當的參數或唯讀流在請求之前被拒絕。

<a name="entry-api-uo-http_get-傳回值"></a>
### 傳回值

void - 無回傳值。使用單獨的線路撥打電話；結果不能用作 bool、ID 或位元組數。正常請求後的文字由 HTTP_Body() 讀取，二進位資料從傳輸的流中讀取。

<a name="entry-api-uo-http_get-行為"></a>
### 行為

- 最後的回應僅儲存在腳本的當前運行時。該運行時的下一個GET/POST將取代它；其他同時運行的腳本不會改變它。答案不會儲存到設定檔中。如果您在下一個請求後需要它，請提前將正文和標頭複製到變數中。
- GET/POST 在執行腳本執行緒中等待回應。請求和讀取正文的總時間為20秒。停止腳本會取消等待； HTTP_Body/HTTP_Header 沒什麼期待。即使FileStream被傳輸，整個body也會被載入到記憶體中；這不是大檔案的串流下載。
- 在缺少/未知編碼的情況下，文字根據回應的字元集進行解碼 - UTF-8。答案HTTP 4xx/5xx 也已閱讀。當網路錯誤或逾時時，用戶端寫入錯誤，body和headers變空； Try/Catch 不會取代對預期回應的檢查。腳本取消的範圍進一步擴大。 Try/Catch 可以擷取本機檔案寫入或無效參數錯誤。
- GET 無線程更新文字和標題。 GET 使用流寫入字節，清除 HTTP_Body 並儲存標頭。即使是空響應/網路錯誤也會用空資料取代流的內容：要保存舊文件，首先下載到MemoryStream並檢查資料。

<a name="entry-api-uo-http_get-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-http_get-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.HTTP_Get");
UO.HTTP_Get("https://example.com/");
```

<a name="entry-api-uo-http_get-1讀取json-帶範圍檢查的配置-直接腳本"></a>
#### 1。讀取JSON-帶範圍檢查的配置-直接腳本

**參數與執行流程：**

- example.com - 演示地址；用你的替換它。 System.Text.Json 讀取回應正文，僅接受 0 到 100 的整數 minMana。空/無效的JSON給出預設值30。

```csharp
UO.HTTP_Get("https://example.com/csharp-config.json");
try
{
    string body = Convert.ToString(UO.HTTP_Body()) ?? "";
    using (var document = System.Text.Json.JsonDocument.Parse(body))
    {
        if (document.RootElement.TryGetProperty("minMana", out var value) &&
            value.TryGetInt32(out int threshold) && threshold is >= 0 and <= 100)
            return threshold;
    }
}
catch (System.Text.Json.JsonException)
{
    UO.Print("Response is not a valid configuration; using the default.");
}
return 30;
```

<a name="entry-api-uo-http_get-2儲存檔案之前檢查二進位位元組---腳本函數"></a>
#### 2。儲存檔案之前檢查二進位位元組 - 腳本函數

**參數與執行流程：**

- 傳輸標準 System.IO.MemoryStream。它接收回應的原始位元組； HTTP_Body 變空。只有收到非空資料後才會取代現有的download.bin。檢查長度並不能證明內容正確。

```csharp
return  RunScenario();
 object? RunScenario()
{
    using (var data = new System.IO.MemoryStream())
    {
        UO.HTTP_Get("https://example.com/route-data.bin", data);
        if (data.Length == 0)
        {
            UO.Print("The response is empty; no file was written.");
            return false;
        }

        System.IO.File.WriteAllBytes("download.bin", data.ToArray());
        return true;
    }

    return null;
}
```

<a name="entry-api-uo-http_get-3將二進位回應直接下載到filestream---腳本類"></a>
#### 3。將二進位回應直接下載到FileStream - 腳本類

**參數與執行流程：**

- System.IO.File.Create 建立或立即清空檔案； GET 寫入原始位元組。如果回應為空，則檔案將保持為空。若要儲存先前的版本，請先像先前的腳本一樣使用MemoryStream。使用關閉流。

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
        using (var output = System.IO.File.Create("http-download.bin"))
        {
            UO.HTTP_Get("https://example.com/route-data.bin", output);
        }

        return UO.HTTP_Header();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-http_get-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-http_get-uohttp_geturl--uohttp_getany"></a>
#### `UO.HTTP_Get(url)` — `UO.HTTP_Get(Any)`

**參數:** `url` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-C#helper-c4186dd529d7b722).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest`](ZH-TW-Runtime-Helpers-0#helper-0ff8fdf48bbec27a): `bridge.HttpRequest("GET", Text(0), string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.ObjectTypes.MemoryStreamObject.ReplaceBytes`](ZH-TW-Runtime-Helpers-6#helper-6c6377ba1abc9714): `memoryStream.ReplaceBytes(raw)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "http_get":

                {

                    bool hasStream = arguments.Length > 1

                        && !(arguments[1].Kind == InjectionValueKind.Integer && arguments[1].Integer == 0)

                        && arguments[1].Kind != InjectionValueKind.Unit;

                    // Validate before network side effects and before changing the last response.

                    if (hasStream && !(arguments[1].Object is MemoryStreamObject))

                        throw new NativeSubrutineException("UO.HTTP_Get: LStream must be a writable System.IO.Stream, 0, or omitted.");



                    string[] response = bridge.HttpRequest("GET", Text(0), string.Empty);

                    httpHeader = response.Length > 1 ? response[1] : string.Empty;

                    httpBody = hasStream ? string.Empty : response.Length > 0 ? response[0] : string.Empty;

                    if (!hasStream)

                    {

                        return InjectionValue.Unit;

                    }



                    byte[] raw = response.Length > 3 && !string.IsNullOrEmpty(response[3])

                        ? Convert.FromBase64String(response[3])

                        : Array.Empty<byte>();

                    if (arguments[1].Object is MemoryStreamObject memoryStream)

                        memoryStream.ReplaceBytes(raw);

                    else

                        throw new NativeSubrutineException("UO.HTTP_Get: LStream must be a writable System.IO.Stream.");



                    // Stream overloads keep the response as bytes, not cached text.

                    return InjectionValue.Unit;

                }
```

<a name="entry-api-uo-http_get-uohttp_geturl-lstream--uohttp_getanyany"></a>
#### `UO.HTTP_Get(url, lStream)` — `UO.HTTP_Get(Any,Any)`

**參數:** `url` (Any), `lStream` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`ClassicUO.CSharp.CSharpScriptGlobals.CSharpScriptGlobals`](ZH-TW-Runtime-Helpers-A#helper-a70b7441b189e55a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-C#helper-c4186dd529d7b722).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest`](ZH-TW-Runtime-Helpers-0#helper-0ff8fdf48bbec27a): `bridge.HttpRequest("GET", Text(0), string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.ObjectTypes.MemoryStreamObject.ReplaceBytes`](ZH-TW-Runtime-Helpers-6#helper-6c6377ba1abc9714): `memoryStream.ReplaceBytes(raw)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
if (name == "HTTP_Get" && arguments.Length == 2 && arguments[1] is Stream stream)
            {
                if (!stream.CanWrite) throw new ArgumentException("HTTP_Get requires a writable .NET stream.");
                // Adapt the existing binary response path without fetching the
                // response twice or converting its bytes through text encoding.
                var type = typeof(InjectionValue).Assembly.GetType("InjectionScript.Runtime.ObjectTypes.MemoryStreamObject", throwOnError: true)!;
                using var native = (IDisposable)Activator.CreateInstance(type, nonPublic: true)!;
                value = Invoke(name, [arguments[0], native]);
                var bytes = (InjectionValue)type.GetMethod("ToArray")!.Invoke(native, null)!;
                byte[] payload = bytes.Array.Select(item => checked((byte)item.Integer)).ToArray();
                if (stream.CanSeek) { stream.SetLength(0); stream.Position = 0; }
                stream.Write(payload);
                if (stream.CanSeek) stream.Position = 0;
            }
            else value = Invoke(name, arguments);
```

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "http_get":

                {

                    bool hasStream = arguments.Length > 1

                        && !(arguments[1].Kind == InjectionValueKind.Integer && arguments[1].Integer == 0)

                        && arguments[1].Kind != InjectionValueKind.Unit;

                    // Validate before network side effects and before changing the last response.

                    if (hasStream && !(arguments[1].Object is MemoryStreamObject))

                        throw new NativeSubrutineException("UO.HTTP_Get: LStream must be a writable System.IO.Stream, 0, or omitted.");



                    string[] response = bridge.HttpRequest("GET", Text(0), string.Empty);

                    httpHeader = response.Length > 1 ? response[1] : string.Empty;

                    httpBody = hasStream ? string.Empty : response.Length > 0 ? response[0] : string.Empty;

                    if (!hasStream)

                    {

                        return InjectionValue.Unit;

                    }



                    byte[] raw = response.Length > 3 && !string.IsNullOrEmpty(response[3])

                        ? Convert.FromBase64String(response[3])

                        : Array.Empty<byte>();

                    if (arguments[1].Object is MemoryStreamObject memoryStream)

                        memoryStream.ReplaceBytes(raw);

                    else

                        throw new NativeSubrutineException("UO.HTTP_Get: LStream must be a writable System.IO.Stream.");



                    // Stream overloads keep the response as bytes, not cached text.

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-http_header"></a>

[Українська](UO-Commands-19#entry-api-uo-http_header) · [Русский](RU-UO-Commands-19#entry-api-uo-http_header) · [English](EN-UO-Commands-14#entry-api-uo-http_header) · [Deutsch](DE-UO-Commands-15#entry-api-uo-http_header) · [Français](FR-UO-Commands-16#entry-api-uo-http_header) · [Italiano](IT-UO-Commands-15#entry-api-uo-http_header) · [Español](ES-UO-Commands-15#entry-api-uo-http_header) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-http_header) · [日本語](JA-UO-Commands-17#entry-api-uo-http_header) · [한국어](KO-UO-Commands-16#entry-api-uo-http_header)

<a name="entry-api-uo-http_header-uohttp_header"></a>
## UO.HTTP_Header

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-http_header-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.HTTP_Header();
```

讀取該腳本最後一個HTTP回應的標頭：例如Content-Type，以找出宣告的資料格式。這不是回應正文、請求標頭或數字代碼HTTP。

<a name="entry-api-uo-http_header-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-http_header-傳回值"></a>
### 傳回值

string — 格式為「名稱：值」的字串，以 CRLF 分隔。在第一個請求之前和網路錯誤之後 - 空白行。 HTTP/1.1 200 OK 行不在這裡；狀態代碼不由單獨的指令表示。不保證名稱的順序和大小寫。

<a name="entry-api-uo-http_header-行為"></a>
### 行為

- 最後的回應僅儲存在腳本的當前運行時。該運行時的下一個GET/POST將取代它；其他同時運行的腳本不會改變它。答案不會儲存到設定檔中。如果您在下一個請求後需要它，請提前將正文和標頭複製到變數中。
- GET/POST 在執行腳本執行緒中等待回應。請求和讀取正文的總時間為20秒。停止腳本會取消等待； HTTP_Body/HTTP_Header 沒什麼期待。即使FileStream被傳輸，整個body也會被載入到記憶體中；這不是大檔案的串流下載。
- 在缺少/未知編碼的情況下，文字根據回應的字元集進行解碼 - UTF-8。答案HTTP 4xx/5xx 也已閱讀。當網路錯誤或逾時時，用戶端寫入錯誤，body和headers變空； Try/Catch 不會取代對預期回應的檢查。腳本取消的範圍進一步擴大。 Try/Catch 可以擷取本機檔案寫入或無效參數錯誤。
- HTTP_Header 結合了回應的標頭及其內容。在二進位GET之後它們也可用。應以不區分大小寫的方式檢查名稱。 Content-Type是伺服器聲明，不是內容檢查；不要將下載的文字當作程式碼執行。

<a name="entry-api-uo-http_header-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-http_header-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
UO.HTTP_Get("https://example.com/");
object? result = UO.HTTP_Header();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-http_header-1讀取回應頭而不區分大小寫---直接腳本"></a>
#### 1。讀取回應頭而不區分大小寫 - 直接腳本

**參數與執行流程：**

- 標題是逐行解析的。 Content-Type名稱的比較不區分大小寫；如果沒有字串，則傳回空字串。

```csharp
UO.HTTP_Get("https://example.com/csharp-status");
return ReadHeader(Convert.ToString(UO.HTTP_Header()) ?? "", "Content-Type");

string ReadHeader(string headers, string name)
{
    foreach (string line in headers.Split(new[] { "\r\n", "\n" }, StringSplitOptions.RemoveEmptyEntries))
    {
        int separator = line.IndexOf(':');
        if (separator > 0 && line[..separator].Trim().Equals(name, StringComparison.OrdinalIgnoreCase))
            return line[(separator + 1)..].Trim();
    }
    return "";
}
```

<a name="entry-api-uo-http_header-2檢查宣告的-json-content-type---腳本函數"></a>
#### 2。檢查宣告的 JSON Content-Type - 腳本函數

**參數與執行流程：**

- 检查本地保存的标题文本。 Content-Type本身並不保證JSON的正確性；單獨檢查System.Text.Json的內容。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.HTTP_Get("https://example.com/csharp-status");
    string headers = Convert.ToString(UO.HTTP_Header()) ?? "";
    return headers.Contains("application/json", StringComparison.OrdinalIgnoreCase);
    return null;
}
```

<a name="entry-api-uo-http_header-3儲存二進位回應標頭---腳本類"></a>
#### 3。儲存二進位回應標頭 - 腳本類

**參數與執行流程：**

- GET 将源字节转发到 System.IO.MemoryStream。最后的响应头仍然是HTTP_Header；此表单的文本HTTP_Body为空。僅標題儲存到文件中。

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
        using (var data = new System.IO.MemoryStream())
        {
            UO.HTTP_Get("https://example.com/route-data.bin", data);
            string headers = Convert.ToString(UO.HTTP_Header()) ?? "";
            System.IO.File.WriteAllText("http-response-headers.txt", headers);
            UO.Print($"Saved response headers; downloaded {data.Length} binary bytes.");
            return headers;
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-http_header-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-http_header-uohttp_header--uohttp_header"></a>
#### `UO.HTTP_Header()` — `UO.HTTP_Header()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-1#helper-17577a5a2b5bfda3).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "http_header": return new InjectionValue(httpHeader);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-http_post"></a>

[Українська](UO-Commands-19#entry-api-uo-http_post) · [Русский](RU-UO-Commands-19#entry-api-uo-http_post) · [English](EN-UO-Commands-15#entry-api-uo-http_post) · [Deutsch](DE-UO-Commands-15#entry-api-uo-http_post) · [Français](FR-UO-Commands-16#entry-api-uo-http_post) · [Italiano](IT-UO-Commands-15#entry-api-uo-http_post) · [Español](ES-UO-Commands-15#entry-api-uo-http_post) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-http_post) · [日本語](JA-UO-Commands-17#entry-api-uo-http_post) · [한국어](KO-UO-Commands-16#entry-api-uo-http_post)

<a name="entry-api-uo-http_post-uohttp_post"></a>
## UO.HTTP_Post

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-http_post-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.HTTP_Post(object? url, object? postData);
```

使用 POST 方法將文字傳送至其 HTTP 服務並回傳回應文字。例如，腳本可以報告路線停靠點。這不是現成的 Telegram/Discord 命令：它們的協定、授權和請求格式需要單獨的支援。

<a name="entry-api-uo-http_post-參數"></a>
### 參數

- `url` - 必需 string：完整地址 http:// 或 https://. 將 example.com 替換為您的服務地址。此請求不需要遊戲和遊戲伺服器；使用進程的正常網路連接，而不是遊戲代理設定檔。
- `postData` — 強制 string 帶請求正文。由UTF-8發送，內容類型：text/plain；字符集=utf-8。沒有自動表單編碼並切換到 application/json。 System.Text.Json.JsonSerializer.Serialize 僅產生文字：範例伺服器應完全接受 JSON 作為文字/純文字。您無法使用這些命令配置自訂標頭。

<a name="entry-api-uo-http_post-傳回值"></a>
### 傳回值

string — 响应文本；也可以通过 HTTP_Body() 访问它。这不是bool，也不是代码HTTP。空字串並不表示錯誤，但非空字串並不表示伺服器上的操作成功。

<a name="entry-api-uo-http_post-行為"></a>
### 行為

- 最後的回應僅儲存在腳本的當前運行時。該運行時的下一個GET/POST將取代它；其他同時運行的腳本不會改變它。答案不會儲存到設定檔中。如果您在下一個請求後需要它，請提前將正文和標頭複製到變數中。
- GET/POST 在執行腳本執行緒中等待回應。請求和讀取正文的總時間為20秒。停止腳本會取消等待； HTTP_Body/HTTP_Header 沒什麼期待。即使FileStream被傳輸，整個body也會被載入到記憶體中；這不是大檔案的串流下載。
- 在缺少/未知編碼的情況下，文字根據回應的字元集進行解碼 - UTF-8。答案HTTP 4xx/5xx 也已閱讀。當網路錯誤或逾時時，用戶端寫入錯誤，body和headers變空； Try/Catch 不會取代對預期回應的檢查。腳本取消的範圍進一步擴大。 Try/Catch 可以擷取本機檔案寫入或無效參數錯誤。
- POST 更新主體和標頭，並傳回與字串相同的主體。不要因為回應為空就自動重複POST：伺服器可能已經執行了該操作。範例中的已接受/狀態檢查是與您的服務達成的協議，而不是HTTP-成功的內建標誌。

<a name="entry-api-uo-http_post-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-http_post-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.HTTP_Post("https://example.com/", "Hello from C#");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-http_post-1檢查服務的約定回應-直接腳本"></a>
#### 1。檢查服務的約定回應-直接腳本

**參數與執行流程：**

- 該服務接受文字“路線已停止”，並根據協議以“接受”進行回應。 Main 仅返回此文本的 true；这是对服务协议的检查，而不是对 HTTP 代码的检查。
- example.com 地址僅供參考，不提供此類服務。用你自己的替換它們；運行該範例會產生一個真正的HTTP查詢。此範例不執行遊戲操作。

```csharp
var reply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
return Truth(TrimText(reply) == "accepted");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

<a name="entry-api-uo-http_post-2發送序列化的json並解析json響應---腳本函數"></a>
#### 2。發送序列化的JSON並解析JSON響應 - 腳本函數

**參數與執行流程：**

- System.Text.Json.JsonSerializer 轉義字典字串。檢查JSON後讀取狀態值；將演示地址替換為您的地址。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var report = new Dictionary<string, string>
    {
        ["event"] = "route-stopped",
        ["text"] = "line one\nline two"
    };
    string payload = System.Text.Json.JsonSerializer.Serialize(report);
    string reply = Convert.ToString(UO.HTTP_Post("https://example.com/csharp-report", payload)) ?? "";
    try
    {
        using (var document = System.Text.Json.JsonDocument.Parse(reply))
        {
            return document.RootElement.TryGetProperty("status", out var value) ? value.GetString() : "unknown";
        }
    }
    catch (System.Text.Json.JsonException)
    {
        return "invalid response";
    }

    return null;
}
```

<a name="entry-api-uo-http_post-3儲存回應直到下一個請求---腳本類"></a>
#### 3。儲存回應直到下一個請求 - 腳本類

**參數與執行流程：**

- firstReply和firstHeaders存儲答案POST。隨後的GET取代了內部緩衝區，但局部變數仍然包含第一個回應。
- example.com 地址僅供參考，不提供此類服務。用你自己的替換它們；運行該範例會產生一個真正的HTTP查詢。此範例不執行遊戲操作。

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
        var firstReply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
        var firstHeaders = UO.HTTP_Header();
        UO.HTTP_Get("https://example.com/C#-status");
        return firstReply + "|" + firstHeaders;
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-http_post-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-http_post-uohttp_posturl-postdata--uohttp_postanyany"></a>
#### `UO.HTTP_Post(url, postData)` — `UO.HTTP_Post(Any,Any)`

**參數:** `url` (Any), `postData` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-A#helper-a7652629a4d66010).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest`](ZH-TW-Runtime-Helpers-0#helper-0ff8fdf48bbec27a): `bridge.HttpRequest("POST", Text(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "http_post":

                {

                    string[] response = bridge.HttpRequest("POST", Text(0), Text(1));

                    httpBody = response.Length > 0 ? response[0] : string.Empty;

                    httpHeader = response.Length > 1 ? response[1] : string.Empty;

                    return new InjectionValue(httpBody);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-help"></a>

[Українська](UO-Commands-19#entry-api-uo-help) · [Русский](RU-UO-Commands-19#entry-api-uo-help) · [English](EN-UO-Commands-15#entry-api-uo-help) · [Deutsch](DE-UO-Commands-16#entry-api-uo-help) · [Français](FR-UO-Commands-16#entry-api-uo-help) · [Italiano](IT-UO-Commands-15#entry-api-uo-help) · [Español](ES-UO-Commands-15#entry-api-uo-help) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-help) · [日本語](JA-UO-Commands-17#entry-api-uo-help) · [한국어](KO-UO-Commands-16#entry-api-uo-help)

<a name="entry-api-uo-help-uohelp"></a>
## UO.Help

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-help-c-簽章"></a>
### C# 簽章

```csharp
void UO.Help();
```

<a name="entry-api-uo-help-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-help-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-help-行為"></a>
### 行為

- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

<a name="entry-api-uo-help-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-help-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.Help");
UO.Help();
```

<a name="entry-api-uo-help-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 顯示有​​關 C# IDE 的本地提示。

```csharp
UO.Help();
```

<a name="entry-api-uo-help-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias 顯示關於 UO.* 的行、配置的聊天前綴和選項 > C# IDE > 透過 SystemMessage 手動。幫助請求不會發送到伺服器。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Help();
    UO.OpenIDE();
    return null;
}
```

<a name="entry-api-uo-help-3完整的輔助函數---腳本類"></a>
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
        UO.Help();
        UO.Print("Options > C# IDE > Manual");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-help-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-help-uohelp--uohelp"></a>
#### `UO.Help()` — `UO.Help()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-F#helper-f515f9c3254e6c2f).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("C# Scripts IDE: use UO.* in scripts or the configured chat prefix. Open Options > C# Scripts IDE > Manual.")`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "help": SystemMessage("C# Scripts IDE: use UO.* in scripts or the configured chat prefix. Open Options > C# Scripts IDE > Manual."); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-helprequest"></a>

[Українська](UO-Commands-19#entry-api-uo-helprequest) · [Русский](RU-UO-Commands-19#entry-api-uo-helprequest) · [English](EN-UO-Commands-15#entry-api-uo-helprequest) · [Deutsch](DE-UO-Commands-16#entry-api-uo-helprequest) · [Français](FR-UO-Commands-16#entry-api-uo-helprequest) · [Italiano](IT-UO-Commands-15#entry-api-uo-helprequest) · [Español](ES-UO-Commands-15#entry-api-uo-helprequest) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-helprequest) · [日本語](JA-UO-Commands-17#entry-api-uo-helprequest) · [한국어](KO-UO-Commands-16#entry-api-uo-helprequest)

<a name="entry-api-uo-helprequest-uohelprequest"></a>
## UO.HelpRequest

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-helprequest-c-簽章"></a>
### C# 簽章

```csharp
void UO.HelpRequest();
```

請求伺服器幫助選單。

<a name="entry-api-uo-helprequest-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-helprequest-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-helprequest-行為"></a>
### 行為

- ExecuteClientApiCompatibility 呼叫 HelpRequest，後者透過 Invoke 發送 GameActions.RequestHelp。菜單的內容由伺服器決定。
- 在範例中，UO.Wait僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

<a name="entry-api-uo-helprequest-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-helprequest-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.HelpRequest");
UO.HelpRequest();
```

<a name="entry-api-uo-helprequest-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 請求伺服器幫助選單。

```csharp
UO.HelpRequest();
```

<a name="entry-api-uo-helprequest-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteClientApiCompatibility 呼叫 HelpRequest，後者透過 Invoke 發送 GameActions.RequestHelp。菜單的內容由伺服器決定。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.HelpRequest();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-helprequest-3完整的輔助函數---腳本類"></a>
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
        if (Truth(UO.IsOnline()))
        {
            UO.HelpRequest();
            UO.Print("Help requested");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-helprequest-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-helprequest-uohelprequest--uohelprequest"></a>
#### `UO.HelpRequest()` — `UO.HelpRequest()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-4#helper-4f826a5e374c9f15).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HelpRequest`](ZH-TW-Runtime-Helpers-F#helper-fd3c134a852fbffb): `bridge.HelpRequest()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "helprequest": bridge.HelpRequest(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-hex2int"></a>

[Українська](UO-Commands-19#entry-api-uo-hex2int) · [Русский](RU-UO-Commands-19#entry-api-uo-hex2int) · [English](EN-UO-Commands-15#entry-api-uo-hex2int) · [Deutsch](DE-UO-Commands-16#entry-api-uo-hex2int) · [Français](FR-UO-Commands-16#entry-api-uo-hex2int) · [Italiano](IT-UO-Commands-15#entry-api-uo-hex2int) · [Español](ES-UO-Commands-16#entry-api-uo-hex2int) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-hex2int) · [日本語](JA-UO-Commands-17#entry-api-uo-hex2int) · [한국어](KO-UO-Commands-16#entry-api-uo-hex2int)

<a name="entry-api-uo-hex2int-uohex2int"></a>
## UO.Hex2Int

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-hex2int-c-簽章"></a>
### C# 簽章

```csharp
int UO.Hex2Int(object? value);
```

將數值或數字文字轉換為 int。

<a name="entry-api-uo-hex2int-參數"></a>
### 參數

- `value` — int、double、double-文本或帶有 0x 的十六進位文字。邊緣和標誌周圍允許有空格。這裡不允許使用別名字串“self”/“lasttarget”。

<a name="entry-api-uo-hex2int-傳回值"></a>
### 傳回值

具有 32 位元的 int；十六進位0xFFFFFFFF給出-1。透過範圍檢查將 double 截斷為零。 NumberConversions.ToInt 中的陣列和 null 會導致 0。

<a name="entry-api-uo-hex2int-行為"></a>
### 行為

- 儘管有這個名稱，十進位文字仍然被接受。無效文字給出FormatException，不支援的類型給出InvalidCastException；溢出double—轉換錯誤。
- 反向格式化為UO.Int2Hex。變換並不能證明對象的存在。

<a name="entry-api-uo-hex2int-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-hex2int-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Hex2Int("0x40001234");
UO.Print("Hex2Int: " + Convert.ToString(result));
```

<a name="entry-api-uo-hex2int-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 將數值或數字文字轉換為 int。

```csharp
UO.Print(UO.Hex2Int("0x40001234"));
```

<a name="entry-api-uo-hex2int-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 儘管有這個名稱，十進位文字仍然被接受。無效文字給出FormatException，不支援的類型給出InvalidCastException；溢出double—轉換錯誤。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Hex2Int("255"));
    UO.Print(UO.Hex2Int("0xFFFFFFFF"));
    return null;
}
```

<a name="entry-api-uo-hex2int-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 反向格式化為UO.Int2Hex。變換並不能證明對象的存在。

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
        var number = UO.Hex2Int("0x000000FF");
        UO.Print(UO.Int2Hex(number));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-hex2int-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-hex2int-uohex2intvalue--uohex2intany"></a>
#### `UO.Hex2Int(value)` — `UO.Hex2Int(Any)`

**參數:** `value` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Hex2Int`](ZH-TW-Runtime-Helpers-A#helper-a02791b3a003926a).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Hex2Int(InjectionValue value) => NumberConversions.ToInt(value);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-hidden"></a>

[Українська](UO-Commands-19#entry-api-uo-hidden) · [Русский](RU-UO-Commands-19#entry-api-uo-hidden) · [English](EN-UO-Commands-15#entry-api-uo-hidden) · [Deutsch](DE-UO-Commands-16#entry-api-uo-hidden) · [Français](FR-UO-Commands-16#entry-api-uo-hidden) · [Italiano](IT-UO-Commands-15#entry-api-uo-hidden) · [Español](ES-UO-Commands-16#entry-api-uo-hidden) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-hidden) · [日本語](JA-UO-Commands-17#entry-api-uo-hidden) · [한국어](KO-UO-Commands-16#entry-api-uo-hidden)

<a name="entry-api-uo-hidden-uohidden"></a>
## UO.Hidden

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-hidden-c-簽章"></a>
### C# 簽章

```csharp
int UO.Hidden();
int UO.Hidden(object? id);
```

測試角色的隱身能力。

<a name="entry-api-uo-hidden-參數"></a>
### 參數

- `id` — 所示形式的可選物件：serial 由數字/十六進位字串、self、lasttarget 或註冊名稱 AddObject。這不是type。没有争论，请阅读self。某些形式的未知文字會導致轉換錯誤；打電話前檢查名字。

<a name="entry-api-uo-hidden-傳回值"></a>
### 傳回值

數字標誌int：1（滿足條件），0（不滿足條件）。這是一個數字標誌：在 C# 中檢查結果 != 0 或結果 == 0。 int 與 true/false 和 if（結果）的直接比較是不允許的。 1 - mobile 有 IsHidden，0 沒有標誌或 mobile 缺失。這是一個伺服器標誌，而不是牆後的可見性。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="entry-api-uo-hidden-行為"></a>
### 行為

- 讀取本機模型：不開啟目標、不要求狀態、不更改標誌、不發送資料包。即使在從字典中刪除條目之前，被破壞的物件也被視為遺失。
- 結果是單獨閱讀。从Exists到下一个挑战，世界可能会发生变化；多个查询不形成原子快照。

<a name="entry-api-uo-hidden-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-hidden-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Hidden();
UO.Print("Hidden: " + Convert.ToString(result));
```

<a name="entry-api-uo-hidden-1檢查自己的狀態-直接腳本"></a>
#### 1。檢查自己的狀態-直接腳本

**參數與執行流程：**

- 空括號讀作self。 active 保存一次結果；true和 false定義了兩個分支。 Print 僅顯示範例訊息。

```csharp
var active = UO.Hidden();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-hidden-2選定的物件和完整功能readstate---腳本功能"></a>
#### 2。選定的物件和完整功能ReadState - 腳本功能

**參數與執行流程：**

- lasttarget – 先前選擇的物件。 Exists 檢查其存在。 obj是唯一參數ReadState；此函數不加修改地傳回指令的結果。它的定義包含在複製的程式碼中。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.Hidden(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-hidden-3注意半秒的變化腳本類"></a>
#### 3。注意半秒的變化——腳本類

**參數與執行流程：**

- 兩個不帶參數的呼叫讀取self，UO.Wait(500)設定500毫秒。比較兩個影像；可以跳過中間轉換。沒有無盡的等待。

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
        var before = UO.Hidden();
        await Delay(500);
        var after = UO.Hidden();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-hidden-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-hidden-uohidden--uohidden"></a>
#### `UO.Hidden()` — `UO.Hidden()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Hidden`](ZH-TW-Runtime-Helpers-6#helper-6c9510d369830259).
- [`InjectionScript.Runtime.InjectionApiUO.Hidden`](ZH-TW-Runtime-Helpers-1#helper-11ddd0f7e4a8abc0): `Hidden("self")`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Hidden() => Hidden("self");
```

<a name="entry-api-uo-hidden-uohiddenid--uohiddeninteger"></a>
#### `UO.Hidden(id)` — `UO.Hidden(Integer)`

**參數:** `id` (Integer/String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Hidden`](ZH-TW-Runtime-Helpers-F#helper-fb1ebcc94971dab1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](ZH-TW-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Hidden(int id) => bridge.Hidden(id);
```

<a name="entry-api-uo-hidden-uohiddenid--uohiddenstring"></a>
#### `UO.Hidden(id)` — `UO.Hidden(String)`

**參數:** `id` (Integer/String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Hidden`](ZH-TW-Runtime-Helpers-1#helper-11ddd0f7e4a8abc0).
- [`InjectionScript.Runtime.InjectionApiUO.Hidden`](ZH-TW-Runtime-Helpers-F#helper-fb1ebcc94971dab1): `Hidden(GetObject(idText))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(idText)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Hidden(string idText) => Hidden(GetObject(idText));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-highjournal"></a>

[Українська](UO-Commands-19#entry-api-uo-highjournal) · [Русский](RU-UO-Commands-19#entry-api-uo-highjournal) · [English](EN-UO-Commands-15#entry-api-uo-highjournal) · [Deutsch](DE-UO-Commands-16#entry-api-uo-highjournal) · [Français](FR-UO-Commands-16#entry-api-uo-highjournal) · [Italiano](IT-UO-Commands-15#entry-api-uo-highjournal) · [Español](ES-UO-Commands-16#entry-api-uo-highjournal) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-highjournal) · [日本語](JA-UO-Commands-17#entry-api-uo-highjournal) · [한국어](KO-UO-Commands-16#entry-api-uo-highjournal)

<a name="entry-api-uo-highjournal-uohighjournal"></a>
## UO.HighJournal

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-highjournal-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.HighJournal();
```

傳回最大可用日誌索引。

<a name="entry-api-uo-highjournal-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-highjournal-傳回值"></a>
### 傳回值
int：-1當彈匣空時；否則儲存的記錄數減去1就是最舊的可用記錄的索引。 Journal/GetJournal從新記錄到舊記錄使用零索引；陽性結果 InJournal 使用不同的單次計數。

<a name="entry-api-uo-highjournal-行為"></a>
### 行為

- 新消息和清潔改變了界限。這裡的順序是從新條目到舊條目的 Journal(0)。

<a name="entry-api-uo-highjournal-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-highjournal-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.HighJournal();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-highjournal-1檢查條目---直接腳本"></a>
#### 1。檢查條目 - 直接腳本

**參數與執行流程：**

- 負邊界意味著緩衝區為空。
- 如果緩衝區不為空，Journal(0) 會讀取一個新條目。

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-highjournal-2可用行數---腳本函數"></a>
#### 2。可用行數 - 腳本函數

**參數與執行流程：**

- 當日誌為空時HighJournal=-1，所以total=0。 LowJournal 描述下界，而不是行數。
- 這是本地儲存的行總數； LineCount指的是最後一次搜尋。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.HighJournal() + 1;
    UO.Print("Rows: " + Convert.ToString(total));
    return null;
}
```

<a name="entry-api-uo-highjournal-3讀取邊框線---腳本類"></a>
#### 3。讀取邊框線 - 腳本類

**參數與執行流程：**

- index 直接傳遞給 Journal，不減一。
- 此索引可能會隨著傳入訊息而變化；緩衝區在呼叫之間不會凍結。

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
        var index = UO.HighJournal();
        if (Truth(index >= 0))
        {
            var text = UO.Journal(index);
            UO.Print(text);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-highjournal-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-highjournal-uohighjournal--uohighjournal"></a>
#### `UO.HighJournal()` — `UO.HighJournal()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-D#helper-d9c13e4475dd62d7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`](ZH-TW-Runtime-Helpers-6#helper-6a5f444900d40366): `bridge.JournalEntryCount()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "highjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : bridge.JournalEntryCount() - 1);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ignore"></a>

[Українська](UO-Commands-19#entry-api-uo-ignore) · [Русский](RU-UO-Commands-19#entry-api-uo-ignore) · [English](EN-UO-Commands-15#entry-api-uo-ignore) · [Deutsch](DE-UO-Commands-16#entry-api-uo-ignore) · [Français](FR-UO-Commands-16#entry-api-uo-ignore) · [Italiano](IT-UO-Commands-16#entry-api-uo-ignore) · [Español](ES-UO-Commands-16#entry-api-uo-ignore) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-ignore) · [日本語](JA-UO-Commands-17#entry-api-uo-ignore) · [한국어](KO-UO-Commands-16#entry-api-uo-ignore)

<a name="entry-api-uo-ignore-uoignore"></a>
## UO.Ignore

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-ignore-c-簽章"></a>
### C# 簽章

```csharp
void UO.Ignore(object? objID);
void UO.Ignore(object? id, object? stateValue);
```

從正常搜尋忽略清單中新增或刪除serial。

<a name="entry-api-uo-ignore-參數"></a>
### 參數

- `id` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。
- `objID` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。
- `stateValue` — 可選模式。數字0關閉，非零開啟。 「off」、「false」（不區分大小寫）和「0」行被關閉；任何其他行包括。沒有模式參數 - 新增。

<a name="entry-api-uo-ignore-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-ignore-行為"></a>
### 行為

- Ignore(id) 呼叫bridge.Ignore(serial)，它將serial加到State.IgnoredSerials。 Ignore(id,stateValue) ​​選擇Ignore 或 Unignore。任何非空字串都不能被視為 true：列出的轉義詞將單獨處理。
- 這是一個搜尋過濾器，而不是隱藏或刪除物件。 AddIgnoreList 類型的命名過濾器單獨儲存。
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="entry-api-uo-ignore-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-ignore-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.Ignore");
UO.Ignore("lasttarget");
```

<a name="entry-api-uo-ignore-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 從正常搜尋忽略清單中新增或刪除serial。

```csharp
UO.Ignore("lasttarget");
```

<a name="entry-api-uo-ignore-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Ignore(id) 呼叫bridge.Ignore(serial)，它將serial加到State.IgnoredSerials。 Ignore(id,stateValue) ​​選擇Ignore 或 Unignore。任何非空字串都不能被視為 true：列出的轉義詞將單獨處理。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Ignore("lasttarget", "off");
    return null;
}
```

<a name="entry-api-uo-ignore-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 這是一個搜尋過濾器，而不是隱藏或刪除物件。 AddIgnoreList 類型的命名過濾器單獨儲存。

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
            UO.Ignore(id, 1);
            UO.Print(UO.GetIgnoreList());
            UO.Ignore(id, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ignore-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-ignore-uoignoreobjid--uoignoreany"></a>
#### `UO.Ignore(objID)` — `UO.Ignore(Any)`

**參數:** `objID` (Any/Integer/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-7#helper-7548cbe7e24542d9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](ZH-TW-Runtime-Helpers-5#helper-5126554ba770d524): `bridge.Ignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "ignore": bridge.Ignore(Arg(0)); return InjectionValue.Unit;
```

<a name="entry-api-uo-ignore-uoignoreobjid--uoignoreinteger"></a>
#### `UO.Ignore(objID)` — `UO.Ignore(Integer)`

**參數:** `objID` (Any/Integer/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](ZH-TW-Runtime-Helpers-6#helper-648ab5d0b9c490ae).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](ZH-TW-Runtime-Helpers-5#helper-5126554ba770d524): `bridge.Ignore(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Ignore(int id) => bridge.Ignore(id);
```

<a name="entry-api-uo-ignore-uoignoreobjid--uoignorestring"></a>
#### `UO.Ignore(objID)` — `UO.Ignore(String)`

**參數:** `objID` (Any/Integer/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](ZH-TW-Runtime-Helpers-F#helper-f539198b3c3c5dc6).
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](ZH-TW-Runtime-Helpers-6#helper-648ab5d0b9c490ae): `Ignore(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Ignore(string id) => Ignore(GetObject(id));
```

<a name="entry-api-uo-ignore-uoignoreid-statevalue--uoignoreanyany"></a>
#### `UO.Ignore(id, stateValue)` — `UO.Ignore(Any,Any)`

**參數:** `id` (Any), `stateValue` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](ZH-TW-Runtime-Helpers-C#helper-c16646f8f796896c).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(stateValue)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](ZH-TW-Runtime-Helpers-5#helper-5126554ba770d524): `bridge.Ignore(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore`](ZH-TW-Runtime-Helpers-A#helper-a8c1df64624a4cf0): `bridge.Unignore(serial)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Ignore(InjectionValue id, InjectionValue stateValue)

        {

            int serial = GetObject(id);

            bool enabled = stateValue.Kind != InjectionValueKind.String

                ? NumberConversions.ToInt(stateValue) != 0

                : !stateValue.String.Equals("off", StringComparison.OrdinalIgnoreCase)

                    && !stateValue.String.Equals("false", StringComparison.OrdinalIgnoreCase)

                    && stateValue.String != "0";



            if (enabled)

                bridge.Ignore(serial);

            else

                bridge.Unignore(serial);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ignoredistancecheck"></a>

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck"></a>
<a name="entry-api-uo-ignoredistancecheck-uoignoredistancecheck"></a>
## UO.IgnoreDistanceCheck

[進入點實作](ZH-TW-Runtime-Entry-Points#entry-uo-ignoredistancecheck)

[Українська](UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [English](EN-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Русский](RU-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Français](FR-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Italiano](IT-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Español](ES-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [日本語](JA-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [한국어](KO-UO-Topic-gameplay-settings#uo-ignoredistancecheck)

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-signatures"></a>
<a name="entry-api-uo-ignoredistancecheck-c-簽章"></a>
### C# 簽章

```csharp
bool UO.IgnoreDistanceCheck();
void UO.IgnoreDistanceCheck(bool value);
```

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-purpose"></a>
<a name="entry-api-uo-ignoredistancecheck-用途"></a>
### 用途

無參數時讀取；一個參數時修改 — 略過本機距離檢查.

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-parameters"></a>
<a name="entry-api-uo-ignoredistancecheck-參數"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `bool` | `true` 啟用此原則，`false` 停用。 |

沒有參數。 → getter.

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-returns"></a>
<a name="entry-api-uo-ignoredistancecheck-傳回值"></a>
### 傳回值

`bool` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `false`.

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-ownership"></a>
<a name="entry-api-uo-ignoredistancecheck-作用範圍"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-behavior"></a>
<a name="entry-api-uo-ignoredistancecheck-實際行為"></a>
### 實際行為

此旗標略過拾取／拖曳及 Follow 對應的本機距離檢查。不會載入未知物件；獨立的 `DropCheckCoord` 與伺服器檢查仍然有效。

`InjectionRuntimeState.IgnoreDistanceCheck → GameActions.PickUp / NativeFollowController`.

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-examples"></a>
<a name="entry-api-uo-ignoredistancecheck-獨立範例"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
bool current = UO.IgnoreDistanceCheck();
UO.Print("IgnoreDistanceCheck: " + current);
```

```csharp
bool previous = UO.IgnoreDistanceCheck();
UO.IgnoreDistanceCheck(true);
UO.Print("Local distance override: " + UO.IgnoreDistanceCheck());
UO.IgnoreDistanceCheck(previous);
```

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-chat"></a>
<a name="entry-api-uo-ignoredistancecheck-透過聊天"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,IgnoreDistanceCheck
,IgnoreDistanceCheck true
```

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-related"></a>
<a name="entry-api-uo-ignoredistancecheck-相關指令"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)


<a name="entry-api-uo-ignoreoff"></a>

[Українська](UO-Commands-19#entry-api-uo-ignoreoff) · [Русский](RU-UO-Commands-19#entry-api-uo-ignoreoff) · [English](EN-UO-Commands-15#entry-api-uo-ignoreoff) · [Deutsch](DE-UO-Commands-16#entry-api-uo-ignoreoff) · [Français](FR-UO-Commands-16#entry-api-uo-ignoreoff) · [Italiano](IT-UO-Commands-16#entry-api-uo-ignoreoff) · [Español](ES-UO-Commands-16#entry-api-uo-ignoreoff) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-ignoreoff) · [日本語](JA-UO-Commands-17#entry-api-uo-ignoreoff) · [한국어](KO-UO-Commands-16#entry-api-uo-ignoreoff)

<a name="entry-api-uo-ignoreoff-uoignoreoff"></a>
## UO.IgnoreOff

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-ignoreoff-c-簽章"></a>
### C# 簽章

```csharp
void UO.IgnoreOff(object? objID);
```

從正常忽略清單中刪除一個serial。

<a name="entry-api-uo-ignoreoff-參數"></a>
### 參數

- `objID` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。

<a name="entry-api-uo-ignoreoff-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-ignoreoff-行為"></a>
### 行為

- Bridge.Unignore 從 State.IgnoredSerials 中刪除 ID。其他serial和命名的AddIgnoreList過濾器不會被清除；物品並沒有從世界上消失。
- 搜尋過濾器的本機變更；資料包不發送。
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="entry-api-uo-ignoreoff-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-ignoreoff-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.IgnoreOff");
UO.IgnoreOff(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-ignoreoff-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 從正常忽略清單中刪除一個serial。

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.IgnoreOff(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ignoreoff-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge.Unignore 從 State.IgnoredSerials 中刪除 ID。其他serial和命名的AddIgnoreList過濾器不會被清除；物品並沒有從世界上消失。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.IgnoreOff(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ignoreoff-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 搜尋過濾器的本機變更；資料包不發送。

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
            UO.IgnoreOff(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ignoreoff-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-ignoreoff-uoignoreoffobjid--uoignoreoffany"></a>
#### `UO.IgnoreOff(objID)` — `UO.IgnoreOff(Any)`

**參數:** `objID` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-7#helper-773dbe2e8f23effc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore`](ZH-TW-Runtime-Helpers-A#helper-a8c1df64624a4cf0): `bridge.Unignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "ignoreoff": bridge.Unignore(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ignorereset"></a>

[Українська](UO-Commands-19#entry-api-uo-ignorereset) · [Русский](RU-UO-Commands-19#entry-api-uo-ignorereset) · [English](EN-UO-Commands-15#entry-api-uo-ignorereset) · [Deutsch](DE-UO-Commands-16#entry-api-uo-ignorereset) · [Français](FR-UO-Commands-16#entry-api-uo-ignorereset) · [Italiano](IT-UO-Commands-16#entry-api-uo-ignorereset) · [Español](ES-UO-Commands-16#entry-api-uo-ignorereset) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-ignorereset) · [日本語](JA-UO-Commands-17#entry-api-uo-ignorereset) · [한국어](KO-UO-Commands-16#entry-api-uo-ignorereset)

<a name="entry-api-uo-ignorereset-uoignorereset"></a>
## UO.IgnoreReset

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-ignorereset-c-簽章"></a>
### C# 簽章

```csharp
void UO.IgnoreReset();
```

清除忽略的serial的正常清單。

<a name="entry-api-uo-ignorereset-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-ignorereset-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-ignorereset-行為"></a>
### 行為

- Bridge.IgnoreReset 呼叫 State.IgnoredSerials.Clear。从此过滤器中删除所有serial，包括在整个桥接会话中由另一个搜索添加的内容。
- 不清除命名的AddIgnoreList、刪除物件或重置FindType的結果。
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="entry-api-uo-ignorereset-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-ignorereset-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.IgnoreReset");
UO.IgnoreReset();
```

<a name="entry-api-uo-ignorereset-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 清除忽略的serial的正常清單。

```csharp
UO.IgnoreReset();
```

<a name="entry-api-uo-ignorereset-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge.IgnoreReset 呼叫 State.IgnoredSerials.Clear。从此过滤器中删除所有serial，包括在整个桥接会话中由另一个搜索添加的内容。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.GetIgnoreList());
    UO.IgnoreReset();
    return null;
}
```

<a name="entry-api-uo-ignorereset-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 不清除命名的AddIgnoreList、刪除物件或重置FindType的結果。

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
        UO.Ignore("lasttarget");
        UO.IgnoreReset();
        UO.Print(UO.GetIgnoreList());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ignorereset-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-ignorereset-uoignorereset--uoignorereset"></a>
#### `UO.IgnoreReset()` — `UO.IgnoreReset()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](ZH-TW-Runtime-Helpers-5#helper-54efd6ebcecd42b1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IgnoreReset`](ZH-TW-Runtime-Helpers-B#helper-be6aa4f1671a990d): `bridge.IgnoreReset()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void IgnoreReset() => bridge.IgnoreReset();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ignorestaminacheck"></a>

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck"></a>
<a name="entry-api-uo-ignorestaminacheck-uoignorestaminacheck"></a>
## UO.IgnoreStaminaCheck

[進入點實作](ZH-TW-Runtime-Entry-Points#entry-uo-ignorestaminacheck)

[Українська](UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [English](EN-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Русский](RU-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Français](FR-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Italiano](IT-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Español](ES-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [日本語](JA-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [한국어](KO-UO-Topic-gameplay-settings#uo-ignorestaminacheck)

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-signatures"></a>
<a name="entry-api-uo-ignorestaminacheck-c-簽章"></a>
### C# 簽章

```csharp
bool UO.IgnoreStaminaCheck();
void UO.IgnoreStaminaCheck(bool value);
```

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-purpose"></a>
<a name="entry-api-uo-ignorestaminacheck-用途"></a>
### 用途

無參數時讀取；一個參數時修改 — 略過本機體力門檻.

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-parameters"></a>
<a name="entry-api-uo-ignorestaminacheck-參數"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `bool` | `true` 啟用此原則，`false` 停用。 |

沒有參數。 → getter.

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-returns"></a>
<a name="entry-api-uo-ignorestaminacheck-傳回值"></a>
### 傳回值

`bool` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `true`.

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-ownership"></a>
<a name="entry-api-uo-ignorestaminacheck-作用範圍"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-behavior"></a>
<a name="entry-api-uo-ignorestaminacheck-實際行為"></a>
### 實際行為

本次執行的 true 設定 `moveCheckStamina=0`，false 設定為 1。穿越角色使用獨立的 `moveThroughNPC` 門檻，GUI IgnoreStamina 不會取代明確值。伺服器仍可拒絕移動。

`InjectionRuntimeState.MoveCheckStamina → ScriptGameActionContext → PlayerMobile.Walk / Pathfinder`.

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-examples"></a>
<a name="entry-api-uo-ignorestaminacheck-獨立範例"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
bool current = UO.IgnoreStaminaCheck();
UO.Print("IgnoreStaminaCheck: " + current);
```

```csharp
UO.IgnoreStaminaCheck(true);
UO.moveThroughNPC(1000);
UO.Print("Ignore stamina: " + UO.IgnoreStaminaCheck());
UO.Print("NPC threshold: " + UO.moveThroughNPC());
```

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-chat"></a>
<a name="entry-api-uo-ignorestaminacheck-透過聊天"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,IgnoreStaminaCheck
,IgnoreStaminaCheck false
```

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-related"></a>
<a name="entry-api-uo-ignorestaminacheck-相關指令"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)


<a name="entry-api-uo-injournal"></a>

[Українська](UO-Commands-19#entry-api-uo-injournal) · [Русский](RU-UO-Commands-19#entry-api-uo-injournal) · [English](EN-UO-Commands-15#entry-api-uo-injournal) · [Deutsch](DE-UO-Commands-16#entry-api-uo-injournal) · [Français](FR-UO-Commands-16#entry-api-uo-injournal) · [Italiano](IT-UO-Commands-16#entry-api-uo-injournal) · [Español](ES-UO-Commands-16#entry-api-uo-injournal) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-injournal) · [日本語](JA-UO-Commands-17#entry-api-uo-injournal) · [한국어](KO-UO-Commands-16#entry-api-uo-injournal)

<a name="entry-api-uo-injournal-uoinjournal"></a>
## UO.InJournal

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-injournal-c-簽章"></a>
### C# 簽章

```csharp
int UO.InJournal(object? pattern);
int UO.InJournal(object? pattern, object? maxLinesOrIgnoreCase);
int UO.InJournal(object? pattern, object? serial, object? color);
int UO.InJournal(object? pattern, object? serial, object? color, object? startTime);
int UO.InJournal(object? pattern, object? serial, object? color, object? startTime, object? endTime);
int UO.InJournal(object? pattern, object? serial, object? color, object? startTime, object? endTime, object? newestOnly);
int UO.InJournal(object? pattern, object? serial, object? color, object? startTime, object? endTime, object? newestOnly, object? caseSensitive);
```

在本機日誌中搜尋訊息並儲存找到的記錄及其欄位。

<a name="entry-api-uo-injournal-參數"></a>
### 參數

- `pattern` — 透過 | 搜尋到的子字串或多個替代項，例如 success|failed。每個替代項邊緣的空格將被刪除，空替代項將被跳過。這是純文本，而不是正規表示式。使用非空模板。
- `maxLinesOrIgnoreCase` — 僅兩個參數的形式： -1 — 整個可用日誌，不區分大小寫； 0 - 不檢查任何線路；正數 - 檢查最後一行的數量不超過此數量，區分大小寫。其他負值僅限於0。
- `serial` — 第三個及後續參數包括擴展形式。這種形式的第二個參數是訊息作者的數字serial，而不是graphic/type。 -1禁用過濾器；0選擇serial=0。包含數字的十六進位字串也會轉換為數字；這裡不允許使用物件別名。
- `color` — 擴充形式的第三個參數是數字 UO hue; -1或0xFFFF停用過濾器。 0選擇hue=0。這不是RGB。
- `startTime` — Now() 的可選開始標籤，int 以毫秒為單位。給定一個正的endTime，值startTime=0意味著開始執行。如果兩個標記都缺失/非正，則沒有時間過濾器。
- `endTime` — 可選的結束標籤 Now()，int 以毫秒為單位。缺席或 0 - 當前時間。正邊界的順序並不重要。未來標籤僅限於當前時間。
- `newestOnly` - 可選bool，預設false。 true 第一個匹配後停止搜尋； LineCount 然後0 或1。 false 統計所有符合行，仍然選擇最新的。
- `caseSensitive` - 可選bool擴展形式，預設false。 true 區分大小寫。另一方面，僅模式形式始終區分大小寫。

<a name="entry-api-uo-injournal-傳回值"></a>
### 傳回值
int: 0 – 沒有合適的線路；正數是最新匹配條目的位置，從整個日誌的末尾開始計算，從1開始。這不是匹配數或模式替代數。對於零索引，使用LineIndex/GetFoundedTextIndex，對於匹配數，使用LineCount，對於替代數，使用GetFoundedTextID。後續的新訊息可能會變更索引，但所選記錄的已儲存欄位仍然可用。

<a name="entry-api-uo-injournal-行為"></a>
### 行為

- 搜尋並Journal/GetJournal/LastJournalMessage儲存目前腳本中單一條目的文字和欄位。新訊息不會取代這些欄位。如果一筆記錄被從有限日誌中逐出，則保留的欄位仍然存在，但LineIndex/GetFoundedTextIndex返回-1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。
- 搜尋不需要新文字。目前模板為空 InJournal 匹配任何字串，但不指定 ID 替代方案；檢查是否存在字串使用 HighJournal/LowJournal.
- 兩個參數形式指定限制/情況，而不是serial。對於serial，也必須傳遞顏色。單參數SetJournalLine可以限制搜尋區域。
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Now() 提供目前執行的主機：這是日誌使用的相同本機時鐘的整數毫秒數。不要將其替換為環境。 TickCount、Unix 時間或您自己的碼錶：來源會有所不同。在正常的 .cs/.csproj 程式中，對傳遞的 CSharpScriptGlobals 呼叫 context.Now() 。

<a name="entry-api-uo-injournal-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-injournal-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.InJournal("You see");
UO.Print("InJournal: " + Convert.ToString(result));
```

<a name="entry-api-uo-injournal-1檢查訊息區分大小寫---直接腳本"></a>
#### 1。檢查訊息區分大小寫 - 直接腳本

**參數與執行流程：**

- pattern=你看到的是子字串，大小寫很重要。 found=0表示不存在。
- 文字是從找到的條目中複製的；新訊息的到來不會取代它。

```csharp
var found = UO.InJournal("You see");
if (Truth(found > 0))
{
    var text = UO.GetFoundedText();
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-injournal-2多項選擇不區分大小寫---腳本功能"></a>
#### 2。多項選擇不區分大小寫 - 腳本功能

**參數與執行流程：**

- 第二個參數 -1 刪除行限制並停用區分大小寫。
- 結果=0成功，1失敗；這是替代的數字，而不是說話者的ID。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var found = UO.InJournal("success|failed", -1);
    if (Truth(found > 0))
    {
        var outcome = UO.GetFoundedTextID();
        UO.Print("Alternative: " + Convert.ToString(outcome));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-injournal-3僅檢查最後二十行---腳本類"></a>
#### 3。僅檢查最後二十行 - 腳本類

**參數與執行流程：**

- 20 - 要檢查的最大行數，大小寫很重要。 matches - 選取區域中符合行的數量。
- 找到包含位置加上1，不符。寫入診斷文字也可以加入到日誌中。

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
        var found = UO.InJournal("bank", 20);
        var matches = UO.LineCount();
        UO.Print("Matches: " + Convert.ToString(matches));
        return null;
    }
}
```

<a name="entry-api-uo-injournal-4所有進階選項---直接腳本"></a>
#### 4。所有進階選項 - 直接腳本

**參數與執行流程：**

- serial=0x00001234 — 作者示例，颜色=0x0044 — hue。替換為實際值。開始/endTime — 毫秒標記。
- true 在第一行停止搜尋； false 不區分大小寫。單獨等待350毫秒，InJournal本身不等待。

```csharp
var started = Now();
UO.Wait(350);
var found = UO.InJournal("hello", 0x00001234, 0x0044, started, Now(), true, false);
if (Truth(found > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-injournal-5僅按時間過濾---腳本函數"></a>
#### 5。僅按時間過濾 - 腳本函數

**參數與執行流程：**

- serial=-1 和 color=-1 禁用這兩個過濾器。兩個標記限制時間。
- 省略newestOnly和caseSensitive：false和false。如果沒有匹配，則返回0。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var started = Now();
    UO.Wait(100);
    var found = UO.InJournal("notice", -1, -1, started, Now());
    if (Truth(found == 0))
    {
        UO.Print("No matching message");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-injournal-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-injournal-uoinjournalpattern--uoinjournalany"></a>
#### `UO.InJournal(pattern)` — `UO.InJournal(Any)`

**參數:** `pattern` (Any/String)

**結果:** `int` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-6#helper-63120908418238ad).
- [`InjectionScript.Runtime.InjectionApiUO.InJournal`](ZH-TW-Runtime-Helpers-0#helper-09adaceb2be61ed2): `InJournal(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "injournal": return new InjectionValue(InJournal(Text(0)));
```

<a name="entry-api-uo-injournal-uoinjournalpattern--uoinjournalstring"></a>
#### `UO.InJournal(pattern)` — `UO.InJournal(String)`

**參數:** `pattern` (Any/String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournal`](ZH-TW-Runtime-Helpers-0#helper-09adaceb2be61ed2).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalCore`](ZH-TW-Runtime-Helpers-B#helper-be348883783d5ef9): `InJournalCore(pattern, -1, ignoreCase: false)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int InJournal(string pattern)

            => InJournalCore(pattern, -1, ignoreCase: false);
```

<a name="entry-api-uo-injournal-uoinjournalpattern-maxlinesorignorecase--uoinjournalstringinteger"></a>
#### `UO.InJournal(pattern, maxLinesOrIgnoreCase)` — `UO.InJournal(String,Integer)`

**參數:** `pattern` (String), `maxLinesOrIgnoreCase` (Integer)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournal`](ZH-TW-Runtime-Helpers-6#helper-68c36f19cb529c1a).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalCore`](ZH-TW-Runtime-Helpers-B#helper-be348883783d5ef9): `InJournalCore(pattern, maxLinesOrIgnoreCase == -1 ? -1 : Math.Max(0, maxLinesOrIgnoreCase), ignoreCase: maxLinesOrIgnoreCase == -1)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int InJournal(string pattern, int maxLinesOrIgnoreCase)

            => InJournalCore(pattern,

                maxLinesOrIgnoreCase == -1 ? -1 : Math.Max(0, maxLinesOrIgnoreCase),

                ignoreCase: maxLinesOrIgnoreCase == -1);
```

<a name="entry-api-uo-injournal-uoinjournalpattern-serial-color--uoinjournalanyanyany"></a>
#### `UO.InJournal(pattern, serial, color)` — `UO.InJournal(Any,Any,Any)`

**參數:** `pattern` (Any), `serial` (Any), `color` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [InJournal]`](ZH-TW-Runtime-Helpers-C#helper-ccadf3846778b17a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactInJournal`](ZH-TW-Runtime-Helpers-0#helper-0d76122aea36d629): `CompactInJournal(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactInJournal(values))
```

<a name="entry-api-uo-injournal-uoinjournalpattern-serial-color-starttime--uoinjournalanyanyanyany"></a>
#### `UO.InJournal(pattern, serial, color, startTime)` — `UO.InJournal(Any,Any,Any,Any)`

**參數:** `pattern` (Any), `serial` (Any), `color` (Any), `startTime` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [InJournal]`](ZH-TW-Runtime-Helpers-C#helper-ccadf3846778b17a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactInJournal`](ZH-TW-Runtime-Helpers-0#helper-0d76122aea36d629): `CompactInJournal(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactInJournal(values))
```

<a name="entry-api-uo-injournal-uoinjournalpattern-serial-color-starttime-endtime--uoinjournalanyanyanyanyany"></a>
#### `UO.InJournal(pattern, serial, color, startTime, endTime)` — `UO.InJournal(Any,Any,Any,Any,Any)`

**參數:** `pattern` (Any), `serial` (Any), `color` (Any), `startTime` (Any), `endTime` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [InJournal]`](ZH-TW-Runtime-Helpers-C#helper-ccadf3846778b17a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactInJournal`](ZH-TW-Runtime-Helpers-0#helper-0d76122aea36d629): `CompactInJournal(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactInJournal(values))
```

<a name="entry-api-uo-injournal-uoinjournalpattern-serial-color-starttime-endtime-newestonly--uoinjournalanyanyanyanyanyany"></a>
#### `UO.InJournal(pattern, serial, color, startTime, endTime, newestOnly)` — `UO.InJournal(Any,Any,Any,Any,Any,Any)`

**參數:** `pattern` (Any), `serial` (Any), `color` (Any), `startTime` (Any), `endTime` (Any), `newestOnly` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [InJournal]`](ZH-TW-Runtime-Helpers-C#helper-ccadf3846778b17a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactInJournal`](ZH-TW-Runtime-Helpers-0#helper-0d76122aea36d629): `CompactInJournal(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactInJournal(values))
```

<a name="entry-api-uo-injournal-uoinjournalpattern-serial-color-starttime-endtime-newestonly-casesensitive--uoinjournalanyanyanyanyanyanyany"></a>
#### `UO.InJournal(pattern, serial, color, startTime, endTime, newestOnly, caseSensitive)` — `UO.InJournal(Any,Any,Any,Any,Any,Any,Any)`

**參數:** `pattern` (Any), `serial` (Any), `color` (Any), `startTime` (Any), `endTime` (Any), `newestOnly` (Any), `caseSensitive` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [InJournal]`](ZH-TW-Runtime-Helpers-C#helper-ccadf3846778b17a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactInJournal`](ZH-TW-Runtime-Helpers-0#helper-0d76122aea36d629): `CompactInJournal(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactInJournal(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-injournalbetweentimes"></a>

[Українська](UO-Commands-19#entry-api-uo-injournalbetweentimes) · [Русский](RU-UO-Commands-19#entry-api-uo-injournalbetweentimes) · [English](EN-UO-Commands-15#entry-api-uo-injournalbetweentimes) · [Deutsch](DE-UO-Commands-16#entry-api-uo-injournalbetweentimes) · [Français](FR-UO-Commands-16#entry-api-uo-injournalbetweentimes) · [Italiano](IT-UO-Commands-16#entry-api-uo-injournalbetweentimes) · [Español](ES-UO-Commands-16#entry-api-uo-injournalbetweentimes) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-injournalbetweentimes) · [日本語](JA-UO-Commands-17#entry-api-uo-injournalbetweentimes) · [한국어](KO-UO-Commands-16#entry-api-uo-injournalbetweentimes)

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimes"></a>
## UO.InJournalBetweenTimes

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-injournalbetweentimes-c-簽章"></a>
### C# 簽章

```csharp
int UO.InJournalBetweenTimes(object? pattern, object? startTime);
int UO.InJournalBetweenTimes(object? pattern, object? startTime, object? endTime);
int UO.InJournalBetweenTimes(object? pattern, object? startTime, object? endTime, object? limit);
```

搜尋兩個執行時間戳之間的字串並儲存最新的匹配條目。

<a name="entry-api-uo-injournalbetweentimes-參數"></a>
### 參數

- `pattern` — 透過 | 搜尋到的子字串或多個替代項，例如 success|failed。每個替代項邊緣的空格將被刪除，空替代項將被跳過。這是純文本，而不是正規表示式。使用非空模板。
- `startTime` — 强制标签 Now()：从运行时开始算起的 int 毫秒数。 0 - 開始執行。这不是记录的年龄或小数日期LineTime。
- `endTime` — 可選的 Now() 結束標籤。如果省略或非正數，則使用目前時間。正邊界可以以相反的順序傳達；未來的邊界僅限於當前時間。
- `limit` - 可選的第四個參數： -1 - 無限制且不區分大小寫；正數 — 區間內的最大行數，區分大小寫； 0 和除 -1 之外的負值 - 不檢查字串。

<a name="entry-api-uo-injournalbetweentimes-傳回值"></a>
### 傳回值
int: 0 – 沒有合適的線路；正數是最新匹配條目的位置，從整個日誌的末尾開始計算，從1開始。這不是匹配數或模式替代數。對於零索引，使用LineIndex/GetFoundedTextIndex，對於匹配數，使用LineCount，對於替代數，使用GetFoundedTextID。後續的新訊息可能會變更索引，但所選記錄的已儲存欄位仍然可用。

<a name="entry-api-uo-injournalbetweentimes-行為"></a>
### 行為

- 搜尋並Journal/GetJournal/LastJournalMessage儲存目前腳本中單一條目的文字和欄位。新訊息不會取代這些欄位。如果一筆記錄被從有限日誌中逐出，則保留的欄位仍然存在，但LineIndex/GetFoundedTextIndex返回-1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。
- 具有兩個或三個參數的表單區分大小寫。包括邊框。計算間隔不會暫停腳本。
- 在這裡，將整個標籤傳遞給 Now()。 LineTime 返回另一個單位。主目錄： .

Now() 提供目前執行的主機：這是日誌使用的相同本機時鐘的整數毫秒數。不要將其替換為環境。 TickCount、Unix 時間或您自己的碼錶：來源會有所不同。在正常的 .cs/.csproj 程式中，對傳遞的 CSharpScriptGlobals 呼叫 context.Now() 。

<a name="entry-api-uo-injournalbetweentimes-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-injournalbetweentimes-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.InJournalBetweenTimes("You see", 0, Now());
UO.Print("InJournalBetweenTimes: " + Convert.ToString(result));
```

<a name="entry-api-uo-injournalbetweentimes-1操作後檢查訊息---直接腳本"></a>
#### 1。操作後檢查訊息 - 直接腳本

**參數與執行流程：**

- 開始保存到UseSkill。 endTime省略－截至目前時間；隱藏是伺服器端文字的範例。
- 考慮案例。該訊息並未證明目前狀態； UO.Hidden() 讀取角色的狀態。

```csharp
var started = Now();
UO.UseSkill("Hiding");
UO.Wait(500);
if (Truth(UO.InJournalBetweenTimes("hidden", started) > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-injournalbetweentimes-2從開始開始的固定間隔---腳本功能"></a>
#### 2。從開始開始的固定間隔 - 腳本功能

**參數與執行流程：**

- startTime=0 — 開始執行；結束 — 以毫秒為單位儲存結束標籤。
- 結束後的新訊息不包括在內。運行之前的舊記錄也在區間之外。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ended = Now();
    var found = UO.InJournalBetweenTimes("notice", 0, ended);
    UO.Print("Search result: " + Convert.ToString(found));
    return null;
}
```

<a name="entry-api-uo-injournalbetweentimes-3間隔和不區分大小寫的替代方案---腳本類"></a>
#### 3。間隔和不區分大小寫的替代方案 - 腳本類

**參數與執行流程：**

- 最後一個 -1 刪除行限制並停用大小寫。第三個參數是結束標籤，而不是延遲。
- 結果ID：0為成功，1為失敗。需檢查發現 > 0。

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
        var started = Now();
        UO.Wait(350);
        var found = UO.InJournalBetweenTimes("success|failed", started, Now(), -1);
        if (Truth(found > 0))
        {
            UO.Print(Convert.ToString(UO.GetFoundedTextID()));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-injournalbetweentimes-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime--uoinjournalbetweentimesanyany"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime)` — `UO.InJournalBetweenTimes(Any,Any)`

**參數:** `pattern` (Any/String), `startTime` (Any/Integer)

**結果:** `int` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-3#helper-3cd57e690d4f6d37).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ZH-TW-Runtime-Helpers-D#helper-dbe2274817a55478): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ZH-TW-Runtime-Helpers-B#helper-b775a713963ea1f5): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ZH-TW-Runtime-Helpers-0#helper-0c02891ca0c0f4fa): `InJournalBetweenTimes(Text(0), Arg(1))`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "injournalbetweentimes":

                    if (arguments.Length > 3)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));

                    if (arguments.Length > 2)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));

                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime--uoinjournalbetweentimesstringinteger"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime)` — `UO.InJournalBetweenTimes(String,Integer)`

**參數:** `pattern` (Any/String), `startTime` (Any/Integer)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ZH-TW-Runtime-Helpers-0#helper-0c02891ca0c0f4fa).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimesCore`](ZH-TW-Runtime-Helpers-B#helper-baa8378f0b60387c): `InJournalBetweenTimesCore(pattern, startTime, CurrentJournalTime(), -1, ignoreCase: false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CurrentJournalTime`](ZH-TW-Runtime-Helpers-8#helper-8d396f97bf6e0f77): `CurrentJournalTime()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime)

            => InJournalBetweenTimesCore(pattern, startTime, CurrentJournalTime(), -1, ignoreCase: false);
```

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime-endtime--uoinjournalbetweentimesanyanyany"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime, endTime)` — `UO.InJournalBetweenTimes(Any,Any,Any)`

**參數:** `pattern` (Any/String), `startTime` (Any/Integer), `endTime` (Any/Integer)

**結果:** `int` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-3#helper-3cd57e690d4f6d37).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ZH-TW-Runtime-Helpers-D#helper-dbe2274817a55478): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ZH-TW-Runtime-Helpers-B#helper-b775a713963ea1f5): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ZH-TW-Runtime-Helpers-0#helper-0c02891ca0c0f4fa): `InJournalBetweenTimes(Text(0), Arg(1))`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "injournalbetweentimes":

                    if (arguments.Length > 3)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));

                    if (arguments.Length > 2)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));

                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime-endtime--uoinjournalbetweentimesstringintegerinteger"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime, endTime)` — `UO.InJournalBetweenTimes(String,Integer,Integer)`

**參數:** `pattern` (Any/String), `startTime` (Any/Integer), `endTime` (Any/Integer)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ZH-TW-Runtime-Helpers-B#helper-b775a713963ea1f5).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimesCore`](ZH-TW-Runtime-Helpers-B#helper-baa8378f0b60387c): `InJournalBetweenTimesCore(pattern, startTime, endTime, -1, ignoreCase: false)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime, int endTime)

            => InJournalBetweenTimesCore(pattern, startTime, endTime, -1, ignoreCase: false);
```

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime-endtime-limit--uoinjournalbetweentimesanyanyanyany"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime, endTime, limit)` — `UO.InJournalBetweenTimes(Any,Any,Any,Any)`

**參數:** `pattern` (Any/String), `startTime` (Any/Integer), `endTime` (Any/Integer), `limit` (Any/Integer)

**結果:** `int` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-3#helper-3cd57e690d4f6d37).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ZH-TW-Runtime-Helpers-D#helper-dbe2274817a55478): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ZH-TW-Runtime-Helpers-B#helper-b775a713963ea1f5): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ZH-TW-Runtime-Helpers-0#helper-0c02891ca0c0f4fa): `InJournalBetweenTimes(Text(0), Arg(1))`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "injournalbetweentimes":

                    if (arguments.Length > 3)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));

                    if (arguments.Length > 2)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));

                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime-endtime-limit--uoinjournalbetweentimesstringintegerintegerinteger"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime, endTime, limit)` — `UO.InJournalBetweenTimes(String,Integer,Integer,Integer)`

**參數:** `pattern` (Any/String), `startTime` (Any/Integer), `endTime` (Any/Integer), `limit` (Any/Integer)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ZH-TW-Runtime-Helpers-D#helper-dbe2274817a55478).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimesCore`](ZH-TW-Runtime-Helpers-B#helper-baa8378f0b60387c): `InJournalBetweenTimesCore(pattern, startTime, endTime, limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)

            => InJournalBetweenTimesCore(pattern, startTime, endTime,

                limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-inparty"></a>

[Українська](UO-Commands-19#entry-api-uo-inparty) · [Русский](RU-UO-Commands-19#entry-api-uo-inparty) · [English](EN-UO-Commands-15#entry-api-uo-inparty) · [Deutsch](DE-UO-Commands-16#entry-api-uo-inparty) · [Français](FR-UO-Commands-16#entry-api-uo-inparty) · [Italiano](IT-UO-Commands-16#entry-api-uo-inparty) · [Español](ES-UO-Commands-16#entry-api-uo-inparty) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-inparty) · [日本語](JA-UO-Commands-17#entry-api-uo-inparty) · [한국어](KO-UO-Commands-16#entry-api-uo-inparty)

<a name="entry-api-uo-inparty-uoinparty"></a>
## UO.InParty

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-inparty-c-簽章"></a>
### C# 簽章

```csharp
int UO.InParty();
```

根據客戶端的聚會狀態檢查目前群組是否存在。

<a name="entry-api-uo-inparty-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-inparty-傳回值"></a>
### 傳回值

int 1 — 黨內已知非零 serial 領袖。 int 0 - 沒有領導者。這不是參與者的數量或您自己的角色在列表中的索引。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="entry-api-uo-inparty-行為"></a>
### 行為

- 讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。
- 結果指的是閱讀的那一刻。在UO.Wait或其他操作之後，物件及其標誌可能會發生變化。
- 該客戶端檢查 Party.Leader，而不僅僅是非空列表行的數量。如果邀請被接受，狀態將在伺服器更新後發生變更。

<a name="entry-api-uo-inparty-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-inparty-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.InParty();
UO.Print("InParty: " + Convert.ToString(result));
```

<a name="entry-api-uo-inparty-1基於群組存在的-fork-腳本---直接腳本"></a>
#### 1。基於群組存在的 Fork 腳本 - 直接腳本

**參數與執行流程：**

- 沒有爭論。檢查目前角色的群組。
- 團隊不創建群組，也不接受邀請。

```csharp
if (Truth(UO.InParty()))
{
    UO.Print("Party is active");
}
else
{
    UO.Print("No active party");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-inparty-2儲存狀態一次---腳本函數"></a>
#### 2。儲存狀態一次 - 腳本函數

**參數與執行流程：**

- inParty 是數字bool，不是參與者的數量。
- 重複使用變數不會重新讀取更改的群組。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var inParty = UO.InParty();
    UO.Print("Party 1/0: " + Convert.ToString(inParty));
    return null;
}
```

<a name="entry-api-uo-inparty-3等待更新不超過幾次檢查---腳本類"></a>
#### 3。等待更新不超過幾次檢查 - 腳本類

**參數與執行流程：**

- 暫停時間不超過 10 200 毫秒；此週期限制為約兩秒加上指令執行。
- 等待並不發送邀請或保證加入該群組。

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
        var attempts = 0;
        while (Truth(UO.InParty() == 0) && Truth(attempts < 10))
        {
            await Delay(200);
            attempts = attempts + 1;
        }

        if (Truth(UO.InParty()))
        {
            UO.Print("Party state received");
        }
        else
        {
            UO.Print("Party still absent");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-inparty-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-inparty-uoinparty--uoinparty"></a>
#### `UO.InParty()` — `UO.InParty()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-3#helper-39f3a6828881564b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InParty`](ZH-TW-Runtime-Helpers-F#helper-f143eb7f3ad9292f): `bridge.InParty()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "inparty": return new InjectionValue(bridge.InParty());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-inj2euo"></a>

[Українська](UO-Commands-19#entry-api-uo-inj2euo) · [Русский](RU-UO-Commands-19#entry-api-uo-inj2euo) · [English](EN-UO-Commands-15#entry-api-uo-inj2euo) · [Deutsch](DE-UO-Commands-16#entry-api-uo-inj2euo) · [Français](FR-UO-Commands-16#entry-api-uo-inj2euo) · [Italiano](IT-UO-Commands-16#entry-api-uo-inj2euo) · [Español](ES-UO-Commands-16#entry-api-uo-inj2euo) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-inj2euo) · [日本語](JA-UO-Commands-17#entry-api-uo-inj2euo) · [한국어](KO-UO-Commands-16#entry-api-uo-inj2euo)

<a name="entry-api-uo-inj2euo-uoinj2euo"></a>
## UO.Inj2EUO

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-inj2euo-c-簽章"></a>
### C# 簽章

```csharp
string UO.Inj2EUO(object? serialValue);
```

對於 EasyUO，使用字母 A..Z 編碼32位數serial。

<a name="entry-api-uo-inj2euo-參數"></a>
### 參數

- `serialValue` — 到NumberConversions.ToInt 的數字，然後是保留位的無符號 uint。對於別名，首先取得GetSerial/Hex2Int。

<a name="entry-api-uo-inj2euo-傳回值"></a>
### 傳回值

string 是常用的基數26，其中 A=0..Z=25。零給出“A”。這不是十六進位或物件名稱。

<a name="entry-api-uo-inj2euo-行為"></a>
### 行為

- 演算法在左側插入字母 A + 值 % 26 並將 uint 除以 26 為零。這是專案自己的轉換，不是Excel A1列號。
- EUO2Inj 執行反向轉換為十六進位字串。編碼不會建立對象，也不會向客戶端請求對象。

<a name="entry-api-uo-inj2euo-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-inj2euo-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Inj2EUO(0);
UO.Print("Inj2EUO: " + Convert.ToString(result));
```

<a name="entry-api-uo-inj2euo-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 對於 EasyUO，使用字母 A..Z 編碼32位數serial。

```csharp
UO.Print(UO.Inj2EUO(0));
```

<a name="entry-api-uo-inj2euo-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 演算法在左側插入字母 A + 值 % 26 並將 uint 除以 26 為零。這是專案自己的轉換，不是Excel A1列號。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Inj2EUO(26));
    UO.Print(UO.Inj2EUO(25));
    return null;
}
```

<a name="entry-api-uo-inj2euo-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- EUO2Inj 執行反向轉換為十六進位字串。編碼不會建立對象，也不會向客戶端請求對象。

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
        var value = UO.Hex2Int("0x40001234");
        var encoded = UO.Inj2EUO(value);
        UO.Print(encoded);
        UO.Print(UO.EUO2Inj(encoded));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-inj2euo-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-inj2euo-uoinj2euoserialvalue--uoinj2euoany"></a>
#### `UO.Inj2EUO(serialValue)` — `UO.Inj2EUO(Any)`

**參數:** `serialValue` (Any)

**結果:** `string` / `String`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Inj2EUO`](ZH-TW-Runtime-Helpers-7#helper-747d9022e3296b9e).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serialValue)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string Inj2EUO(InjectionValue serialValue)

        {

            uint value = unchecked((uint)NumberConversions.ToInt(serialValue));

            if (value == 0)

                return "A";

            var result = new StringBuilder();

            while (value > 0)

            {

                result.Insert(0, (char)('A' + value % 26));

                value /= 26;

            }

            return result.ToString();

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-int"></a>

[Українська](UO-Commands-19#entry-api-uo-int) · [Русский](RU-UO-Commands-19#entry-api-uo-int) · [English](EN-UO-Commands-15#entry-api-uo-int) · [Deutsch](DE-UO-Commands-16#entry-api-uo-int) · [Français](FR-UO-Commands-16#entry-api-uo-int) · [Italiano](IT-UO-Commands-16#entry-api-uo-int) · [Español](ES-UO-Commands-16#entry-api-uo-int) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-int) · [日本語](JA-UO-Commands-17#entry-api-uo-int) · [한국어](KO-UO-Commands-17#entry-api-uo-int)

<a name="entry-api-uo-int-uoint"></a>
## UO.Int

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-int-c-簽章"></a>
### C# 簽章

```csharp
int UO.Int();
```

讀取角色當前智力（Intelligence，INT）。

<a name="entry-api-uo-int-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-int-傳回值"></a>
### 傳回值

int — 當前統計點，客戶端模型中的0..65535；不是百分比、ID、技能、鎖定模式或bool。 0 也意味著遺失/刪除的字元或無法存取的物件。與數值要求比較，不==true。這不是統計上限或沒有修飾符的保證基值。

<a name="entry-api-uo-int-行為"></a>
### 行為

- 此指令不帶參數。使用上面的確切簽名。
- 如果 Player 存在且尚未被銷毀，則讀取 Player.Intelligence；否則0。存在的死亡角色並不是被移除的物體。此統計數據不是根據HP、法力或耐力計算的。
- GetStr/GetInt/GetDex 接受 ObjID。 PlayerMobile数据仅适用于self；对于另一个serial - 0，甚至对于加载的mobile。別人的特徵不能被取代或猜測。
- 呼叫遊戲流上的讀取，並能夠透過腳本取消等待。不查詢狀態、不開啟目標、不發送資料包、不改變特性、不新增延遲。
- 每次呼叫都會重新讀取本地資料。變數儲存快照；各個讀取可能會收到不同的伺服器更新。非零結果不會測試連線。零可以是一個值，也可以沒有資料。
- C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。 `UO.Int()`, `UO.Intelligence()`, `UO.GetInt()`, `UO.GetIntelligence()`.

<a name="entry-api-uo-int-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-int-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Int();
UO.Print("Int: " + Convert.ToString(result));
```

<a name="entry-api-uo-int-1讀取並顯示點---直接腳本"></a>
#### 1。讀取並顯示點 - 直接腳本

**參數與執行流程：**

- value 儲存數值結果；轉換。 ToString 只是將其格式化為雜誌。沒有爭論或角色動作。

```csharp
var value = UO.Int();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="entry-api-uo-int-2比較兩個圖像---腳本函數"></a>
#### 2。比較兩個圖像 - 腳本函數

**參數與執行流程：**

- 前後分別1000 ms； UO.Wait 加入範例。 Change=after-before 可以是正數、零或負數。就其本身而言，它並不區分所有中間更新和退出世界。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Int();
    await Delay(1000);
    var after = UO.Int();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-int-3完整的需求驗證功能-腳本類"></a>
#### 3。完整的需求驗證功能-腳本類

**參數與執行流程：**

- 最小值 =80 是要求的範例，而不是客戶端限制。 AttributeAtLeast(最小值) 拒絕遺失的字符，讀取一次特徵並傳回 bool: true 或 false 如果 >= 最小值。邏輯意義是透過比較給出的，而不是特徵本身。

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Int();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-int-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-int-uoint--uoint"></a>
#### `UO.Int()` — `UO.Int()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-E#helper-ea8e5b28b58951f3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](ZH-TW-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "int": return new InjectionValue(bridge.Intelligence);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-int2hex"></a>

[Українська](UO-Commands-19#entry-api-uo-int2hex) · [Русский](RU-UO-Commands-19#entry-api-uo-int2hex) · [English](EN-UO-Commands-15#entry-api-uo-int2hex) · [Deutsch](DE-UO-Commands-16#entry-api-uo-int2hex) · [Français](FR-UO-Commands-17#entry-api-uo-int2hex) · [Italiano](IT-UO-Commands-16#entry-api-uo-int2hex) · [Español](ES-UO-Commands-16#entry-api-uo-int2hex) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-int2hex) · [日本語](JA-UO-Commands-17#entry-api-uo-int2hex) · [한국어](KO-UO-Commands-17#entry-api-uo-int2hex)

<a name="entry-api-uo-int2hex-uoint2hex"></a>
## UO.Int2Hex

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-int2hex-c-簽章"></a>
### C# 簽章

```csharp
string UO.Int2Hex(object? value);
```

將 int 格式化為十六進位 serial 字串。

<a name="entry-api-uo-int2hex-參數"></a>
### 參數

- `value` - int 或數字/十六進位文字；透過溢位檢查將double截斷為零。找不到物件別名。

<a name="entry-api-uo-int2hex-傳回值"></a>
### 傳回值

string「0xXXXXXXXX」：八個十六進位數字，所有32位int。負值以二進制補碼表示。

<a name="entry-api-uo-int2hex-行為"></a>
### 行為

- NumberConversions.ToInt 執行轉換，然後 ToHex 使用 X8 格式。例如 -1 給出「0xFFFFFFFF」。無效的數字文字會導致錯誤；這不是對serial是否存在的測試。
- 要表示一個數字，轉換就足夠了；物件的存在由UO.Exists單獨檢查。

<a name="entry-api-uo-int2hex-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-int2hex-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Int2Hex(1073746484);
UO.Print("Int2Hex: " + Convert.ToString(result));
```

<a name="entry-api-uo-int2hex-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 將 int 格式化為十六進位 serial 字串。

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

<a name="entry-api-uo-int2hex-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- NumberConversions.ToInt 執行轉換，然後 ToHex 使用 X8 格式。例如 -1 給出「0xFFFFFFFF」。無效的數字文字會導致錯誤；這不是對serial是否存在的測試。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Int2Hex(-1));
    return null;
}
```

<a name="entry-api-uo-int2hex-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 要表示一個數字，轉換就足夠了；物件的存在由UO.Exists單獨檢查。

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
        var encoded = UO.Int2Hex(255);
        UO.Print(encoded);
        UO.Print(UO.Hex2Int(encoded));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-int2hex-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-int2hex-uoint2hexvalue--uoint2hexany"></a>
#### `UO.Int2Hex(value)` — `UO.Int2Hex(Any)`

**參數:** `value` (Any)

**結果:** `string` / `String`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Int2Hex`](ZH-TW-Runtime-Helpers-1#helper-19f8a4eace7437b6).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](ZH-TW-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(NumberConversions.ToInt(value))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string Int2Hex(InjectionValue value) => NumberConversions.ToHex(NumberConversions.ToInt(value));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-intelligence"></a>

[Українська](UO-Commands-19#entry-api-uo-intelligence) · [Русский](RU-UO-Commands-19#entry-api-uo-intelligence) · [English](EN-UO-Commands-15#entry-api-uo-intelligence) · [Deutsch](DE-UO-Commands-16#entry-api-uo-intelligence) · [Français](FR-UO-Commands-17#entry-api-uo-intelligence) · [Italiano](IT-UO-Commands-16#entry-api-uo-intelligence) · [Español](ES-UO-Commands-16#entry-api-uo-intelligence) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-intelligence) · [日本語](JA-UO-Commands-18#entry-api-uo-intelligence) · [한국어](KO-UO-Commands-17#entry-api-uo-intelligence)

<a name="entry-api-uo-intelligence-uointelligence"></a>
## UO.Intelligence

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-intelligence-c-簽章"></a>
### C# 簽章

```csharp
int UO.Intelligence();
```

讀取角色當前智力（Intelligence，INT）。

<a name="entry-api-uo-intelligence-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-intelligence-傳回值"></a>
### 傳回值

int — 當前統計點，客戶端模型中的0..65535；不是百分比、ID、技能、鎖定模式或bool。 0 也意味著遺失/刪除的字元或無法存取的物件。與數值要求比較，不==true。這不是統計上限或沒有修飾符的保證基值。

<a name="entry-api-uo-intelligence-行為"></a>
### 行為

- 此指令不帶參數。使用上面的確切簽名。
- 如果 Player 存在且尚未被銷毀，則讀取 Player.Intelligence；否則0。存在的死亡角色並不是被移除的物體。此統計數據不是根據HP、法力或耐力計算的。
- GetStr/GetInt/GetDex 接受 ObjID。 PlayerMobile数据仅适用于self；对于另一个serial - 0，甚至对于加载的mobile。別人的特徵不能被取代或猜測。
- 呼叫遊戲流上的讀取，並能夠透過腳本取消等待。不查詢狀態、不開啟目標、不發送資料包、不改變特性、不新增延遲。
- 每次呼叫都會重新讀取本地資料。變數儲存快照；各個讀取可能會收到不同的伺服器更新。非零結果不會測試連線。零可以是一個值，也可以沒有資料。
- C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。 `UO.Int()`, `UO.Intelligence()`, `UO.GetInt()`, `UO.GetIntelligence()`.

<a name="entry-api-uo-intelligence-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-intelligence-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Intelligence();
UO.Print("Intelligence: " + Convert.ToString(result));
```

<a name="entry-api-uo-intelligence-1讀取並顯示點---直接腳本"></a>
#### 1。讀取並顯示點 - 直接腳本

**參數與執行流程：**

- value 儲存數值結果；轉換。 ToString 只是將其格式化為雜誌。沒有爭論或角色動作。

```csharp
var value = UO.Intelligence();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="entry-api-uo-intelligence-2比較兩個圖像---腳本函數"></a>
#### 2。比較兩個圖像 - 腳本函數

**參數與執行流程：**

- 前後分別1000 ms； UO.Wait 加入範例。 Change=after-before 可以是正數、零或負數。就其本身而言，它並不區分所有中間更新和退出世界。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Intelligence();
    await Delay(1000);
    var after = UO.Intelligence();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-intelligence-3完整的需求驗證功能-腳本類"></a>
#### 3。完整的需求驗證功能-腳本類

**參數與執行流程：**

- 最小值 =80 是要求的範例，而不是客戶端限制。 AttributeAtLeast(最小值) 拒絕遺失的字符，讀取一次特徵並傳回 bool: true 或 false 如果 >= 最小值。邏輯意義是透過比較給出的，而不是特徵本身。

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Intelligence();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-intelligence-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-intelligence-uointelligence--uointelligence"></a>
#### `UO.Intelligence()` — `UO.Intelligence()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Intelligence]`](ZH-TW-Runtime-Helpers-5#helper-5302cdcf012ea22f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](ZH-TW-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

**建立 API:** 這些函式負責註冊 API，不會在每次命令呼叫時重新執行。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ZH-TW-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


