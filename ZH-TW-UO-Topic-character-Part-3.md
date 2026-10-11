[Українська](UO-Topic-character-Part-3) · [Русский](RU-UO-Topic-character-Part-3) · [English](EN-UO-Topic-character-Part-3) · [Deutsch](DE-UO-Topic-character-Part-3) · [Français](FR-UO-Topic-character-Part-3) · [Italiano](IT-UO-Topic-character-Part-3) · [Español](ES-UO-Topic-character-Part-3) · [繁體中文](ZH-TW-UO-Topic-character-Part-3) · [日本語](JA-UO-Topic-character-Part-3) · [한국어](KO-UO-Topic-character-Part-3)

# 特點 — 3

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## 參考章節

[1](ZH-TW-UO-Topic-character) · [2](ZH-TW-UO-Topic-character-Part-2) · [3](ZH-TW-UO-Topic-character-Part-3) · [4](ZH-TW-UO-Topic-character-Part-4)

## 完整指令說明

---

<a name="uo-intelligence"></a>
## UO.Intelligence

[Українська](UO-Topic-character-Part-3#uo-intelligence) · [Русский](RU-UO-Topic-character-Part-3#uo-intelligence) · [English](EN-UO-Topic-character-Part-3#uo-intelligence) · [Deutsch](DE-UO-Topic-character-Part-3#uo-intelligence) · [Français](FR-UO-Topic-character-Part-3#uo-intelligence) · [Italiano](IT-UO-Topic-character-Part-3#uo-intelligence) · [Español](ES-UO-Topic-character-Part-3#uo-intelligence) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-intelligence) · [日本語](JA-UO-Topic-character-Part-3#uo-intelligence) · [한국어](KO-UO-Topic-character-Part-3#uo-intelligence)

<a name="uo-intelligence-c-簽章"></a>
### C# 簽章

```csharp
int UO.Intelligence();
```

讀取角色當前智力（Intelligence，INT）。

<a name="uo-intelligence-參數"></a>
### 參數

沒有參數。

<a name="uo-intelligence-傳回值"></a>
### 傳回值

int — 當前統計點，客戶端模型中的0..65535；不是百分比、ID、技能、鎖定模式或bool。 0 也意味著遺失/刪除的字元或無法存取的物件。與數值要求比較，不==true。這不是統計上限或沒有修飾符的保證基值。

<a name="uo-intelligence-行為"></a>
### 行為

- 此指令不帶參數。使用上面的確切簽名。
- 如果 Player 存在且尚未被銷毀，則讀取 Player.Intelligence；否則0。存在的死亡角色並不是被移除的物體。此統計數據不是根據HP、法力或耐力計算的。
- GetStr/GetInt/GetDex 接受 ObjID。 PlayerMobile数据仅适用于self；对于另一个serial - 0，甚至对于加载的mobile。別人的特徵不能被取代或猜測。
- 呼叫遊戲流上的讀取，並能夠透過腳本取消等待。不查詢狀態、不開啟目標、不發送資料包、不改變特性、不新增延遲。
- 每次呼叫都會重新讀取本地資料。變數儲存快照；各個讀取可能會收到不同的伺服器更新。非零結果不會測試連線。零可以是一個值，也可以沒有資料。
- 與UO等效的特徵名稱。如果沒有它，不區分大小寫：`Int Intelligence GetInt GetIntelligence`。

<a name="uo-intelligence-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-intelligence-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Intelligence();
UO.Print("Intelligence: " + Convert.ToString(result));
```

<a name="uo-intelligence-1讀取並顯示點---直接腳本"></a>
#### 1。讀取並顯示點 - 直接腳本

**參數與執行流程：**

- value 儲存數值結果；轉換。 ToString 只是將其格式化為雜誌。沒有爭論或角色動作。

```csharp
var value = UO.Intelligence();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="uo-intelligence-2比較兩個圖像---腳本函數"></a>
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

<a name="uo-intelligence-3完整的需求驗證功能-腳本類"></a>
#### 3。完整的需求驗證功能-腳本類

**參數與執行流程：**

- 最小值 =80 是要求的範例，而不是客戶端限制。 AttributeAtLeast(最小值) 拒絕遺失的字符，讀取一次特徵並傳回 bool: true 或 false 如果 >= 最小值。邏輯意義是透過比較給出的，而不是特徵本身。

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

---

<a name="uo-isalive"></a>
## UO.IsAlive

[Українська](UO-Topic-character-Part-3#uo-isalive) · [Русский](RU-UO-Topic-character-Part-3#uo-isalive) · [English](EN-UO-Topic-character-Part-3#uo-isalive) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isalive) · [Français](FR-UO-Topic-character-Part-3#uo-isalive) · [Italiano](IT-UO-Topic-character-Part-3#uo-isalive) · [Español](ES-UO-Topic-character-Part-3#uo-isalive) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isalive) · [日本語](JA-UO-Topic-character-Part-3#uo-isalive) · [한국어](KO-UO-Topic-character-Part-3#uo-isalive)

<a name="uo-isalive-c-簽章"></a>
### C# 簽章

```csharp
int UO.IsAlive();
int UO.IsAlive(object? arg0);
```

檢查是否有沒有死亡跡象的物體。

<a name="uo-isalive-參數"></a>
### 參數

- `value` — 所示形式的可選物件：serial 由數字/十六進位字串、self、lasttarget 或註冊名稱 AddObject。這不是type。没有争论，请阅读self。某些形式的未知文字會導致轉換錯誤；打電話前檢查名字。

<a name="uo-isalive-傳回值"></a>
### 傳回值

數字標誌int：1（滿足條件），0（不滿足條件）。這是一個數字標誌：在 C# 中檢查結果 != 0 或結果 == 0。 int 與 true/false 和 if（結果）的直接比較是不被允許的。 1 - 正serial存在且未標記為死亡。名品也給了1：這不是mobile濾鏡。死亡/丟失的物體給出0。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="uo-isalive-行為"></a>
### 行為

- 讀取本機模型：不開啟目標、不要求狀態、不更改標誌、不發送資料包。即使在從字典中刪除條目之前，被破壞的物件也被視為遺失。
- 結果是單獨閱讀。从Exists到下一个挑战，世界可能会发生变化；多个查询不形成原子快照。

<a name="uo-isalive-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-isalive-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.IsAlive();
UO.Print("IsAlive: " + Convert.ToString(result));
```

<a name="uo-isalive-1檢查自己的狀態-直接腳本"></a>
#### 1。檢查自己的狀態-直接腳本

**參數與執行流程：**

- 空括號讀作self。 active 保存一次結果；true和 false定義了兩個分支。 Print 僅顯示範例訊息。

```csharp
var active = UO.IsAlive();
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

<a name="uo-isalive-2選定的物件和完整功能readstate---腳本功能"></a>
#### 2。選定的物件和完整功能ReadState - 腳本功能

**參數與執行流程：**

- lasttarget – 先前選擇的物件。 Exists 檢查其存在。 obj是唯一參數ReadState；此函數不加修改地傳回指令的結果。它的定義包含在複製的程式碼中。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
    return UO.IsAlive(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isalive-3注意半秒的變化腳本類"></a>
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
        var before = UO.IsAlive();
        await Delay(500);
        var after = UO.IsAlive();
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

---

<a name="uo-isdead"></a>
## UO.IsDead

[Українська](UO-Topic-character-Part-3#uo-isdead) · [Русский](RU-UO-Topic-character-Part-3#uo-isdead) · [English](EN-UO-Topic-character-Part-3#uo-isdead) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isdead) · [Français](FR-UO-Topic-character-Part-3#uo-isdead) · [Italiano](IT-UO-Topic-character-Part-3#uo-isdead) · [Español](ES-UO-Topic-character-Part-3#uo-isdead) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isdead) · [日本語](JA-UO-Topic-character-Part-3#uo-isdead) · [한국어](KO-UO-Topic-character-Part-3#uo-isdead)

<a name="uo-isdead-c-簽章"></a>
### C# 簽章

```csharp
int UO.IsDead();
dynamic UO.IsDead(object? arg0);
```

檢查角色死亡。

<a name="uo-isdead-參數"></a>
### 參數

- `ObjID` — 所示形式的可選物件：serial 由數字/十六進位字串、self、lasttarget 或註冊名稱 AddObject。這不是type。没有争论，请阅读self。某些形式的未知文字會導致轉換錯誤；打電話前檢查名字。

<a name="uo-isdead-傳回值"></a>
### 傳回值

數字標誌int：1（滿足條件），0（不滿足條件）。這是一個數字標誌：在 C# 中檢查結果 != 0 或結果 == 0。 int 與 true/false 和 if（結果）的直接比較是不允許的。 1 - mobile 有 IsDead，0 無符號或 mobile 不存在。 HP=0本身並不意味著死亡。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="uo-isdead-行為"></a>
### 行為

- 讀取本機模型：不開啟目標、不要求狀態、不更改標誌、不發送資料包。即使在從字典中刪除條目之前，被破壞的物件也被視為遺失。
- 結果是單獨閱讀。从Exists到下一个挑战，世界可能会发生变化；多个查询不形成原子快照。

<a name="uo-isdead-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-isdead-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.IsDead();
UO.Print("IsDead: " + Convert.ToString(result));
```

<a name="uo-isdead-1檢查自己的狀態-直接腳本"></a>
#### 1。檢查自己的狀態-直接腳本

**參數與執行流程：**

- 空括號讀作self。 active 保存一次結果；true和 false定義了兩個分支。 Print 僅顯示範例訊息。

```csharp
var active = UO.IsDead();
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

<a name="uo-isdead-2選定的物件和完整功能readstate---腳本功能"></a>
#### 2。選定的物件和完整功能ReadState - 腳本功能

**參數與執行流程：**

- lasttarget – 先前選擇的物件。 Exists 檢查其存在。 obj是唯一參數ReadState；此函數不加修改地傳回指令的結果。它的定義包含在複製的程式碼中。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
    return UO.IsDead(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isdead-3注意半秒的變化腳本類"></a>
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
        var before = UO.IsDead();
        await Delay(500);
        var after = UO.IsDead();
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

---

<a name="uo-isfemale"></a>
## UO.IsFemale

[Українська](UO-Topic-character-Part-3#uo-isfemale) · [Русский](RU-UO-Topic-character-Part-3#uo-isfemale) · [English](EN-UO-Topic-character-Part-3#uo-isfemale) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isfemale) · [Français](FR-UO-Topic-character-Part-3#uo-isfemale) · [Italiano](IT-UO-Topic-character-Part-3#uo-isfemale) · [Español](ES-UO-Topic-character-Part-3#uo-isfemale) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isfemale) · [日本語](JA-UO-Topic-character-Part-3#uo-isfemale) · [한국어](KO-UO-Topic-character-Part-3#uo-isfemale)

<a name="uo-isfemale-c-簽章"></a>
### C# 簽章

```csharp
int UO.IsFemale(object? arg0);
```

檢查女性性別屬性mobile。

<a name="uo-isfemale-參數"></a>
### 參數

- `id` - 必需的 serial/ID 具體對象： int、十六進位字串或別名 self, backpack, lasttarget, lastobject, lastcontainer、laststatus、finitem、lastcorpse 或名稱 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;該指令不會開啟任何新目標。參數是必需的；為自己傳遞 self.
- `ObjID` - 必需的 serial/ID 具體對象： int、十六進位字串或別名 self, backpack, lasttarget, lastobject, lastcontainer、laststatus、finitem、lastcorpse 或名稱 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;該指令不會開啟任何新目標。參數是必需的；為自己傳遞 self.
- `MobID` - 必需的 serial/ID 具體對象： int、十六進位字串或別名 self, backpack, lasttarget, lastobject, lastcontainer、laststatus、finitem、lastcorpse 或名稱 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;該指令不會開啟任何新目標。參數是必需的；為自己傳遞 self.

<a name="uo-isfemale-傳回值"></a>
### 傳回值

int 1 - 加載的mobile具有屬性IsFemale。 int 0 - 屬性遺失，物件不是 mobile、未知或已刪除。無法確定物體所有者的種族、姓名、年齡或類型。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="uo-isfemale-行為"></a>
### 行為

- 讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。
- 結果指的是閱讀的那一刻。在UO.Wait或其他操作之後，物件及其標誌可能會發生變化。
- 無法確定物體所有者的種族、姓名、年齡或類型。

<a name="uo-isfemale-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-isfemale-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.IsFemale("self");
UO.Print("IsFemale: " + Convert.ToString(result));
```

<a name="uo-isfemale-1檢查自己的狀態-直接腳本"></a>
#### 1。檢查自己的狀態-直接腳本

**參數與執行流程：**

- self 參數明確選擇其字元。狀態 - 僅1/0。
- 無法確定物體所有者的種族、姓名、年齡或類型。

```csharp
var state = UO.IsFemale("self");
if (Truth(state))
{
    UO.Print("Female flag is set");
}
else
{
    UO.Print("Female flag is not set");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isfemale-2檢查選定的mobile---腳本功能"></a>
#### 2。檢查選定的mobile - 腳本功能

**參數與執行流程：**

- IsNpc 排除主體和未知客體。 target 儲存單一serial，而不是對不斷變化的lasttarget 的即時引用。
- 結果引用欄位IsFemale。僅在客戶端收到適當的狀態後才會更新資料。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsFemale(target);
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

<a name="uo-isfemale-3比較暫停前後的狀態---腳本類"></a>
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
            var before = UO.IsFemale(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsFemale(target);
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

---

<a name="uo-isflying"></a>
## UO.IsFlying

[Українська](UO-Topic-character-Part-3#uo-isflying) · [Русский](RU-UO-Topic-character-Part-3#uo-isflying) · [English](EN-UO-Topic-character-Part-3#uo-isflying) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isflying) · [Français](FR-UO-Topic-character-Part-3#uo-isflying) · [Italiano](IT-UO-Topic-character-Part-3#uo-isflying) · [Español](ES-UO-Topic-character-Part-3#uo-isflying) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isflying) · [日本語](JA-UO-Topic-character-Part-3#uo-isflying) · [한국어](KO-UO-Topic-character-Part-3#uo-isflying)

<a name="uo-isflying-c-簽章"></a>
### C# 簽章

```csharp
int UO.IsFlying();
int UO.IsFlying(object? arg0);
```

檢查角色當前是否正在飛行。 Gargoyle 通常需要這樣做：例如，在開始航線之前或要求啟用航班之前。回答「我的角色現在在飛嗎？」的問題沒有爭論。此命令僅讀取狀態：它不會啟用角色飛行、著陸或移動。

<a name="uo-isflying-參數"></a>
### 參數

- `value` - 可選的 serial 字元：數字、十六進位字串、self、lasttarget 或透過 UO.AddObject 儲存的名稱。不用爭論，你的個性就會被使用。這是特定mobile的ID，而不是graphic/type，也不是Z的座標。未知名稱、遺失/刪除 mobile 或物品給出 0。

<a name="uo-isflying-傳回值"></a>
### 傳回值

數字標誌int：1（滿足條件），0（不滿足條件）。這是一個數字標誌：在 C# 中檢查結果 != 0 或結果 == 0。 int 與 true/false 和 if（結果）的直接比較是不允許的。 1 - mobile 有 IsFlying，0 沒有標誌或 mobile 缺失。海拔Z本身並不意味著飛行。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="uo-isflying-行為"></a>
### 行為

- 主要的遊戲應用是石像鬼的飛行。但是，getter 不會檢查競爭：在此客戶端中，它使用協定版本 7.0.0.0 及更高版本從 mobile 讀取 0x04 位元。在舊協議上它返回0。站在屋頂上、高Z、翅膀動畫或石像鬼競賽本身都無法證明飛行。
- 有一個單獨的UO.ToggleFly()用於更改狀態：它發送切換請求而不是“打開”命令。如果您已經在飛行中，重複呼叫會要求著陸。伺服器可能發生故障；出現提示後，在有限的等待時間內再次閱讀Flying。 false 在沒有可用角色/數據的情況下也是可能的，所以在玩遊戲之前檢查Connected。
- 讀取本機模型：不開啟目標、不要求狀態、不更改標誌、不發送資料包。即使在從字典中刪除條目之前，被破壞的物件也被視為遺失。
- 結果是單獨閱讀。从Exists到下一个挑战，世界可能会发生变化；多个查询不形成原子快照。

<a name="uo-isflying-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-isflying-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.IsFlying();
UO.Print("IsFlying: " + Convert.ToString(result));
```

<a name="uo-isflying-1在下一個腳本步驟之前檢查模式---直接腳本"></a>
#### 1。在下一個腳本步驟之前檢查模式 - 直接腳本

**參數與執行流程：**

- 空括號表示self。 true等於1，false等於0；如果 UO.Flying() { ... } 是可以接受的。這個例子沒有改變任何東西。

```csharp
var active = UO.IsFlying();
if (Truth(Truth(active) == true))
{
    UO.Print("Flying mode active");
}
else
{
    UO.Print("Ground mode or character data unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isflying-2檢查先前選擇的字元---腳本功能"></a>
#### 2。檢查先前選擇的字元 - 腳本功能

**參數與執行流程：**

- ReadState(obj) 採用 serial/別名並傳回狀態。完整的定義如下；在讀取之前處理物件不存在的情況。也會根據客戶端已收到的資料檢查其他人的性格。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(target != 0) && Truth(UO.Exists(target)))
    {
        if (Truth(ReadState(target)))
        {
            UO.AddObject("flying_mobile", target);
        }
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    if (!(Truth(UO.Exists(obj))))
    {
        return false;
    }

    return UO.IsFlying(obj);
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

<a name="uo-isflying-3請求一次航班並等待結果-場景類"></a>
#### 3。請求一次航班並等待結果-場景類

**參數與執行流程：**

- 此範例適用於支援飛行的伺服器上的 Gargoyle。如果觀察到飛行，則EnsureFlight(timeoutMs) ​​回傳1/true，否則回傳0/false。 2000 — 等待限制（以毫秒為單位）；每 50 毫秒檢查一次。如果您已經在飛行，則不會呼叫 ToggleFly。最多發送一個請求，然後檢查回應狀態。腳本暫停/調度程序延遲可以增加即時性。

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
        if (Truth(await EnsureFlight(2000)))
        {
            UO.Print("Flight confirmed; ready for the next stage");
        }
        else
        {
            UO.Print("Flight not confirmed; route was not started");
        }

        return null;
    }

    async Task<dynamic> EnsureFlight(dynamic timeoutMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        if (Truth(UO.IsFlying()))
        {
            return true;
        }

        UO.ToggleFly();
        var waited = 0;
        while (Truth(waited < timeoutMs))
        {
            if (!(Truth(UO.Connected())))
            {
                return false;
            }

            if (Truth(UO.IsFlying()))
            {
                return true;
            }

            await Delay(50);
            waited += 50;
        }

        return UO.IsFlying();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isfrozen"></a>
## UO.IsFrozen

[Українська](UO-Topic-character-Part-3#uo-isfrozen) · [Русский](RU-UO-Topic-character-Part-3#uo-isfrozen) · [English](EN-UO-Topic-character-Part-3#uo-isfrozen) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isfrozen) · [Français](FR-UO-Topic-character-Part-3#uo-isfrozen) · [Italiano](IT-UO-Topic-character-Part-3#uo-isfrozen) · [Español](ES-UO-Topic-character-Part-3#uo-isfrozen) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isfrozen) · [日本語](JA-UO-Topic-character-Part-3#uo-isfrozen) · [한국어](KO-UO-Topic-character-Part-3#uo-isfrozen)

<a name="uo-isfrozen-c-簽章"></a>
### C# 簽章

```csharp
int UO.IsFrozen();
int UO.IsFrozen(object? arg0);
```

檢查客戶端已知的角色麻痺標誌。

<a name="uo-isfrozen-參數"></a>
### 參數

- `value` - 可選 serial/ID mobile：數字、十六進位字串、self、lasttarget 或其他標準物件名稱或 AddObject 名稱。這不是graphic/type。如果沒有參數，則使用 self。未知名稱在0中解析；目標未開啟。

<a name="uo-isfrozen-傳回值"></a>
### 傳回值

數字標誌int：1（滿足條件）-加載mobile具有標誌IsParalyzed；0（不滿足條件）- 無標誌、mobile 未知、已刪除或該物件為項目。這不是癱瘓時間，並且不保證能夠以0的結果移動。

<a name="uo-isfrozen-行為"></a>
### 行為

- 使用 Paralyzed 檢查癱瘓標誌。變體 Is/Get、GetParalisa、Frozen 和 GetLocked 讀取相同的標誌。
- 該命令僅讀取本地資料。它不會應用或消除癱瘓，不會等待其結束，也不會向伺服器發送更新請求。
- 此指令的結果是int型別：使用 if (value != 0) 或 if (value == 0)。不允許與true/false以及C#中的if（值）直接比較。該值保留標誌的含義，而不是數量或ID。

<a name="uo-isfrozen-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-isfrozen-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.IsFrozen();
UO.Print("IsFrozen: " + Convert.ToString(result));
```

<a name="uo-isfrozen-1透過-true-測試自己---直接腳本"></a>
#### 1。透過 true 測試自己 - 直接腳本

**參數與執行流程：**

- 空括號選擇 self。 state 儲存標誌的一個快照； true — 數值常數 1。
- false 的結果並不排除因牆壁、缺乏耐力或其他原因而停止。

```csharp
var state = UO.IsFrozen();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isfrozen-2檢查選定的mobile---腳本功能"></a>
#### 2。檢查選定的mobile - 腳本功能

**參數與執行流程：**

- target 儲存最後一個目標的十六進位字串serial。 IsNpc 檢查是否是已載入的mobile，包括玩家。
- 帶參數的命令讀取目標。她沒有選擇新角色或改變lasttarget。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsFrozen(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isfrozen-3有限等待消除麻痹---场景类"></a>
#### 3。有限等待消除麻痹 - 场景类

**參數與執行流程：**

- 暫停時間不超過 10 100 毫秒。每次不帶參數的呼叫都會再次讀取 self 。
- 循環之後，單獨檢查 self 是否存在。這是大約一秒鐘的觀察加上命令的執行，並不能保證消除癱瘓。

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
        while (Truth(Truth(UO.IsFrozen()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.IsFrozen()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ishidden"></a>
## UO.IsHidden

[Українська](UO-Topic-character-Part-3#uo-ishidden) · [Русский](RU-UO-Topic-character-Part-3#uo-ishidden) · [English](EN-UO-Topic-character-Part-3#uo-ishidden) · [Deutsch](DE-UO-Topic-character-Part-3#uo-ishidden) · [Français](FR-UO-Topic-character-Part-3#uo-ishidden) · [Italiano](IT-UO-Topic-character-Part-3#uo-ishidden) · [Español](ES-UO-Topic-character-Part-3#uo-ishidden) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-ishidden) · [日本語](JA-UO-Topic-character-Part-3#uo-ishidden) · [한국어](KO-UO-Topic-character-Part-3#uo-ishidden)

<a name="uo-ishidden-c-簽章"></a>
### C# 簽章

```csharp
int UO.IsHidden();
dynamic UO.IsHidden(object? arg0);
```

測試角色的隱身能力。

<a name="uo-ishidden-參數"></a>
### 參數

- `ObjID` — 所示形式的可選物件：serial 由數字/十六進位字串、self、lasttarget 或註冊名稱 AddObject。這不是type。没有争论，请阅读self。某些形式的未知文字會導致轉換錯誤；打電話前檢查名字。

<a name="uo-ishidden-傳回值"></a>
### 傳回值

數字標誌int：1（滿足條件），0（不滿足條件）。這是一個數字標誌：在 C# 中檢查結果 != 0 或結果 == 0。 int 與 true/false 和 if（結果）的直接比較是不允許的。 1 - mobile 有 IsHidden，0 沒有標誌或 mobile 缺失。這是一個伺服器標誌，而不是牆後的可見性。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="uo-ishidden-行為"></a>
### 行為

- 讀取本機模型：不開啟目標、不要求狀態、不更改標誌、不發送資料包。即使在從字典中刪除條目之前，被破壞的物件也被視為遺失。
- 結果是單獨閱讀。从Exists到下一个挑战，世界可能会发生变化；多个查询不形成原子快照。

<a name="uo-ishidden-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-ishidden-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.IsHidden();
UO.Print("IsHidden: " + Convert.ToString(result));
```

<a name="uo-ishidden-1檢查自己的狀態-直接腳本"></a>
#### 1。檢查自己的狀態-直接腳本

**參數與執行流程：**

- 空括號讀作self。 active 保存一次結果；true和 false定義了兩個分支。 Print 僅顯示範例訊息。

```csharp
var active = UO.IsHidden();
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

<a name="uo-ishidden-2選定的物件和完整功能readstate---腳本功能"></a>
#### 2。選定的物件和完整功能ReadState - 腳本功能

**參數與執行流程：**

- lasttarget – 先前選擇的物件。 Exists 檢查其存在。 obj是唯一參數ReadState；此函數不加修改地傳回指令的結果。它的定義包含在複製的程式碼中。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
    return UO.IsHidden(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ishidden-3注意半秒的變化腳本類"></a>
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
        var before = UO.IsHidden();
        await Delay(500);
        var after = UO.IsHidden();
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

---

<a name="uo-isparalysed"></a>
## UO.IsParalysed

[Українська](UO-Topic-character-Part-3#uo-isparalysed) · [Русский](RU-UO-Topic-character-Part-3#uo-isparalysed) · [English](EN-UO-Topic-character-Part-3#uo-isparalysed) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isparalysed) · [Français](FR-UO-Topic-character-Part-3#uo-isparalysed) · [Italiano](IT-UO-Topic-character-Part-3#uo-isparalysed) · [Español](ES-UO-Topic-character-Part-3#uo-isparalysed) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isparalysed) · [日本語](JA-UO-Topic-character-Part-3#uo-isparalysed) · [한국어](KO-UO-Topic-character-Part-3#uo-isparalysed)

<a name="uo-isparalysed-c-簽章"></a>
### C# 簽章

```csharp
int UO.IsParalysed();
int UO.IsParalysed(object? arg0);
```

檢查客戶端已知的角色麻痺標誌。

<a name="uo-isparalysed-參數"></a>
### 參數

- `value` - 可選 serial/ID mobile：數字、十六進位字串、self、lasttarget 或其他標準物件名稱或 AddObject 名稱。這不是graphic/type。如果沒有參數，則使用 self。未知名稱在0中解析；目標未開啟。

<a name="uo-isparalysed-傳回值"></a>
### 傳回值

數字標誌int：1（滿足條件）-加載mobile具有標誌IsParalyzed；0（不滿足條件）- 無標誌、mobile 未知、已刪除或該物件為項目。這不是癱瘓時間，並且不保證能夠以0的結果移動。

<a name="uo-isparalysed-行為"></a>
### 行為

- 使用 Paralyzed 檢查癱瘓標誌。變體 Is/Get、GetParalisa、Frozen 和 GetLocked 讀取相同的標誌。
- 該命令僅讀取本地資料。它不會應用或消除癱瘓，不會等待其結束，也不會向伺服器發送更新請求。
- 此指令的結果是int型別：使用 if (value != 0) 或 if (value == 0)。不允許與true/false以及C#中的if（值）直接比較。該值保留標誌的含義，而不是數量或ID。

<a name="uo-isparalysed-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-isparalysed-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.IsParalysed();
UO.Print("IsParalysed: " + Convert.ToString(result));
```

<a name="uo-isparalysed-1透過-true-測試自己---直接腳本"></a>
#### 1。透過 true 測試自己 - 直接腳本

**參數與執行流程：**

- 空括號選擇 self。 state 儲存標誌的一個快照； true — 數值常數 1。
- false 的結果並不排除因牆壁、缺乏耐力或其他原因而停止。

```csharp
var state = UO.IsParalysed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isparalysed-2檢查選定的mobile---腳本功能"></a>
#### 2。檢查選定的mobile - 腳本功能

**參數與執行流程：**

- target 儲存最後一個目標的十六進位字串serial。 IsNpc 檢查是否是已載入的mobile，包括玩家。
- 帶參數的命令讀取目標。她沒有選擇新角色或改變lasttarget。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsParalysed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isparalysed-3有限等待消除麻痹---场景类"></a>
#### 3。有限等待消除麻痹 - 场景类

**參數與執行流程：**

- 暫停時間不超過 10 100 毫秒。每次不帶參數的呼叫都會再次讀取 self 。
- 循環之後，單獨檢查 self 是否存在。這是大約一秒鐘的觀察加上命令的執行，並不能保證消除癱瘓。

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
        while (Truth(Truth(UO.IsParalysed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.IsParalysed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isparalyzed"></a>
## UO.IsParalyzed

[Українська](UO-Topic-character-Part-3#uo-isparalyzed) · [Русский](RU-UO-Topic-character-Part-3#uo-isparalyzed) · [English](EN-UO-Topic-character-Part-3#uo-isparalyzed) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isparalyzed) · [Français](FR-UO-Topic-character-Part-3#uo-isparalyzed) · [Italiano](IT-UO-Topic-character-Part-3#uo-isparalyzed) · [Español](ES-UO-Topic-character-Part-3#uo-isparalyzed) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isparalyzed) · [日本語](JA-UO-Topic-character-Part-3#uo-isparalyzed) · [한국어](KO-UO-Topic-character-Part-3#uo-isparalyzed)

<a name="uo-isparalyzed-c-簽章"></a>
### C# 簽章

```csharp
int UO.IsParalyzed();
int UO.IsParalyzed(object? arg0);
```

檢查客戶端已知的角色麻痺標誌。

<a name="uo-isparalyzed-參數"></a>
### 參數

- `ObjID` - 可選 serial/ID mobile：數字、十六進位字串、self、lasttarget 或其他標準物件名稱或 AddObject 名稱。這不是graphic/type。如果沒有參數，則使用 self。未知名稱在0中解析；目標未開啟。

<a name="uo-isparalyzed-傳回值"></a>
### 傳回值

數字標誌int：1（滿足條件）-加載mobile具有標誌IsParalyzed；0（不滿足條件）- 無標誌、mobile 未知、已刪除或該物件為項目。這不是癱瘓時間，並且不保證能夠以0的結果移動。

<a name="uo-isparalyzed-行為"></a>
### 行為

- 使用 Paralyzed 檢查癱瘓標誌。變體 Is/Get、GetParalisa、Frozen 和 GetLocked 讀取相同的標誌。
- 該命令僅讀取本地資料。它不會應用或消除癱瘓，不會等待其結束，也不會向伺服器發送更新請求。
- 此指令的結果是int型別：使用 if (value != 0) 或 if (value == 0)。不允許與true/false以及C#中的if（值）直接比較。該值保留標誌的含義，而不是數量或ID。

<a name="uo-isparalyzed-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-isparalyzed-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.IsParalyzed();
UO.Print("IsParalyzed: " + Convert.ToString(result));
```

<a name="uo-isparalyzed-1透過-true-測試自己---直接腳本"></a>
#### 1。透過 true 測試自己 - 直接腳本

**參數與執行流程：**

- 空括號選擇 self。 state 儲存標誌的一個快照； true — 數值常數 1。
- false 的結果並不排除因牆壁、缺乏耐力或其他原因而停止。

```csharp
var state = UO.IsParalyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isparalyzed-2檢查選定的mobile---腳本功能"></a>
#### 2。檢查選定的mobile - 腳本功能

**參數與執行流程：**

- target 儲存最後一個目標的十六進位字串serial。 IsNpc 檢查是否是已載入的mobile，包括玩家。
- 帶參數的命令讀取目標。她沒有選擇新角色或改變lasttarget。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsParalyzed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isparalyzed-3有限等待消除麻痹---场景类"></a>
#### 3。有限等待消除麻痹 - 场景类

**參數與執行流程：**

- 暫停時間不超過 10 100 毫秒。每次不帶參數的呼叫都會再次讀取 self 。
- 循環之後，單獨檢查 self 是否存在。這是大約一秒鐘的觀察加上命令的執行，並不能保證消除癱瘓。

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
        while (Truth(Truth(UO.IsParalyzed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.IsParalyzed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ispoisoned"></a>
## UO.IsPoisoned

[Українська](UO-Topic-character-Part-3#uo-ispoisoned) · [Русский](RU-UO-Topic-character-Part-3#uo-ispoisoned) · [English](EN-UO-Topic-character-Part-3#uo-ispoisoned) · [Deutsch](DE-UO-Topic-character-Part-3#uo-ispoisoned) · [Français](FR-UO-Topic-character-Part-3#uo-ispoisoned) · [Italiano](IT-UO-Topic-character-Part-3#uo-ispoisoned) · [Español](ES-UO-Topic-character-Part-3#uo-ispoisoned) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-ispoisoned) · [日本語](JA-UO-Topic-character-Part-3#uo-ispoisoned) · [한국어](KO-UO-Topic-character-Part-3#uo-ispoisoned)

<a name="uo-ispoisoned-c-簽章"></a>
### C# 簽章

```csharp
int UO.IsPoisoned();
dynamic UO.IsPoisoned(object? arg0);
```

檢查角色中毒情況。

<a name="uo-ispoisoned-參數"></a>
### 參數

- `ObjID` — 所示形式的可選物件：serial 由數字/十六進位字串、self、lasttarget 或註冊名稱 AddObject。這不是type。没有争论，请阅读self。某些形式的未知文字會導致轉換錯誤；打電話前檢查名字。

<a name="uo-ispoisoned-傳回值"></a>
### 傳回值

數字標誌int：1（滿足條件），0（不滿足條件）。這是一個數字標誌：在 C# 中檢查結果 != 0 或結果 == 0。 int 與 true/false 和 if（結果）的直接比較是不允許的。 1 - mobile 有 IsPoisoned，0 沒有標誌或 mobile 缺失。中毒程度和剩餘時間不返回。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="uo-ispoisoned-行為"></a>
### 行為

- 讀取本機模型：不開啟目標、不要求狀態、不更改標誌、不發送資料包。即使在從字典中刪除條目之前，被破壞的物件也被視為遺失。
- 結果是單獨閱讀。从Exists到下一个挑战，世界可能会发生变化；多个查询不形成原子快照。
- 對於Poisoned/Flying，考慮協議版本：直到7.0.0.0，0x04位表示有毒； 7.0.0.0開頭表示飛行，毒藥單獨存放。航班不是根據Z計算的。

<a name="uo-ispoisoned-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-ispoisoned-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.IsPoisoned();
UO.Print("IsPoisoned: " + Convert.ToString(result));
```

<a name="uo-ispoisoned-1檢查自己的狀態-直接腳本"></a>
#### 1。檢查自己的狀態-直接腳本

**參數與執行流程：**

- 空括號讀作self。 active 保存一次結果；true和 false定義了兩個分支。 Print 僅顯示範例訊息。

```csharp
var active = UO.IsPoisoned();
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

<a name="uo-ispoisoned-2選定的物件和完整功能readstate---腳本功能"></a>
#### 2。選定的物件和完整功能ReadState - 腳本功能

**參數與執行流程：**

- lasttarget – 先前選擇的物件。 Exists 檢查其存在。 obj是唯一參數ReadState；此函數不加修改地傳回指令的結果。它的定義包含在複製的程式碼中。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
    return UO.IsPoisoned(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ispoisoned-3注意半秒的變化腳本類"></a>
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
        var before = UO.IsPoisoned();
        await Delay(500);
        var after = UO.IsPoisoned();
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

---

<a name="uo-isyellowhits"></a>
## UO.IsYellowHits

[Українська](UO-Topic-character-Part-3#uo-isyellowhits) · [Русский](RU-UO-Topic-character-Part-3#uo-isyellowhits) · [English](EN-UO-Topic-character-Part-3#uo-isyellowhits) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isyellowhits) · [Français](FR-UO-Topic-character-Part-3#uo-isyellowhits) · [Italiano](IT-UO-Topic-character-Part-3#uo-isyellowhits) · [Español](ES-UO-Topic-character-Part-3#uo-isyellowhits) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isyellowhits) · [日本語](JA-UO-Topic-character-Part-3#uo-isyellowhits) · [한국어](KO-UO-Topic-character-Part-3#uo-isyellowhits)

<a name="uo-isyellowhits-c-簽章"></a>
### C# 簽章

```csharp
int UO.IsYellowHits(object? arg0);
```

檢查黃色生命條標誌 mobile。

<a name="uo-isyellowhits-參數"></a>
### 參數

- `id` - 必需的 serial/ID 具體對象： int、十六進位字串或別名 self, backpack, lasttarget, lastobject, lastcontainer、laststatus、finitem、lastcorpse 或名稱 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;該指令不會開啟任何新目標。參數是必需的；為自己傳遞 self.
- `ObjID` - 必需的 serial/ID 具體對象： int、十六進位字串或別名 self, backpack, lasttarget, lastobject, lastcontainer、laststatus、finitem、lastcorpse 或名稱 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;該指令不會開啟任何新目標。參數是必需的；為自己傳遞 self.
- `MobID` - 必需的 serial/ID 具體對象： int、十六進位字串或別名 self, backpack, lasttarget, lastobject, lastcontainer、laststatus、finitem、lastcorpse 或名稱 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;該指令不會開啟任何新目標。參數是必需的；為自己傳遞 self.

<a name="uo-isyellowhits-傳回值"></a>
### 傳回值

int 1 - 加載的mobile具有屬性IsYellowHits。 int 0 - 屬性遺失，物件不是 mobile、未知或已刪除。這是伺服器/相容標誌，而不是主題顏色IDE或數量HP。沒有標誌並不證明存在漏洞：伺服器可能會以不同的方式指示保護。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="uo-isyellowhits-行為"></a>
### 行為

- 讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。
- 結果指的是閱讀的那一刻。在UO.Wait或其他操作之後，物件及其標誌可能會發生變化。
- 這是伺服器/相容標誌，而不是主題顏色IDE或數量HP。沒有標誌並不證明存在漏洞：伺服器可能會以不同的方式指示保護。

<a name="uo-isyellowhits-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-isyellowhits-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.IsYellowHits("self");
UO.Print("IsYellowHits: " + Convert.ToString(result));
```

<a name="uo-isyellowhits-1檢查自己的狀態-直接腳本"></a>
#### 1。檢查自己的狀態-直接腳本

**參數與執行流程：**

- self 參數明確選擇其字元。狀態 - 僅1/0。
- 這是伺服器/相容標誌，而不是主題顏色IDE或數量HP。沒有標誌並不證明存在漏洞：伺服器可能會以不同的方式指示保護。

```csharp
var state = UO.IsYellowHits("self");
var hp = UO.GetHP("self");
UO.Print("Yellow flag: " + Convert.ToString(state));
UO.Print("Known HP: " + Convert.ToString(hp));
```

<a name="uo-isyellowhits-2檢查選定的mobile---腳本功能"></a>
#### 2。檢查選定的mobile - 腳本功能

**參數與執行流程：**

- IsNpc 排除主體和未知客體。 target 儲存單一serial，而不是對不斷變化的lasttarget 的即時引用。
- 結果引用欄位IsYellowHits。僅在客戶端收到適當的狀態後才會更新資料。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsYellowHits(target);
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

<a name="uo-isyellowhits-3比較暫停前後的狀態---腳本類"></a>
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
            var before = UO.IsYellowHits(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsYellowHits(target);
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

---

<a name="uo-laststatus"></a>
## UO.LastStatus

[Українська](UO-Topic-character-Part-3#uo-laststatus) · [Русский](RU-UO-Topic-character-Part-3#uo-laststatus) · [English](EN-UO-Topic-character-Part-3#uo-laststatus) · [Deutsch](DE-UO-Topic-character-Part-3#uo-laststatus) · [Français](FR-UO-Topic-character-Part-3#uo-laststatus) · [Italiano](IT-UO-Topic-character-Part-3#uo-laststatus) · [Español](ES-UO-Topic-character-Part-3#uo-laststatus) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-laststatus) · [日本語](JA-UO-Topic-character-Part-3#uo-laststatus) · [한국어](KO-UO-Topic-character-Part-3#uo-laststatus)

<a name="uo-laststatus-c-簽章"></a>
### C# 簽章

```csharp
int UO.LastStatus();
```

傳回客戶端接受狀態的最後一個物件的serial。

<a name="uo-laststatus-參數"></a>
### 參數

沒有參數。

<a name="uo-laststatus-傳回值"></a>
### 傳回值

int 是32 位元serial，而不是type，也不是邏輯結果。 0：尚未接受狀態或世界已被清除。保留最高有效位；負數也可以表示serial。檢查 != 0，而非 > 0 且不 == true。

<a name="uo-laststatus-行為"></a>
### 行為

- 無參數。讀取不會發送資料包、開啟視窗或等待回應。 UO.GetStatus(id)、RequestStats和UpdateObject僅請求資料：發送不會改變LastStatus。
- 收到的套件0x11將serial和客戶端已知的X/Y一起儲存在所有腳本的World中。未知/被破壞的物件和不完整的基礎包不會替換該條目。其他物件的後續包可能會取代它。
- X/Y是實體在接收時的快照，而不是目前位置。對於mobile，這些是世界細胞；對於容器內的項目，這可能是內容的座標。狀態包本身不傳送X/Y。接收後移動/移除物件不會改變影像； World.Clear 重置它。對於現有要素的當前座標，請使用 GetX/GetY。
- 單一呼叫不形成原子快照；伺服器可以更新它們之間的記錄。等式 serial 並不能證明專門針對您的查詢的新答案。如果腳本沒有用變數覆寫它，則不帶括號的laststatus是即時內建值； UO.LastStatus()是一個註冊函數。

<a name="uo-laststatus-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-laststatus-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.LastStatus();
UO.Print("LastStatus: " + Convert.ToString(result));
```

<a name="uo-laststatus-1讀取最後一個值---直接腳本"></a>
#### 1。讀取最後一個值 - 直接腳本

**參數與執行流程：**

- 该值被读取一次。對於serial，HEX保留了方便的十六進位表示法；對於座標 Convert.ToString 列印數字。該呼叫不會選擇對象。

```csharp
var value = UO.LastStatus();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-laststatus-2查詢狀態並讀取已知資料腳本功能"></a>
#### 2。查詢狀態並讀取已知資料－腳本功能

**參數與執行流程：**

- 主題 — serial self。 500 是以毫秒為單位的暫停，僅作為範例而選擇。它不保證答案：顯示當前記錄，該記錄可能仍然是舊的或屬於另一個物件。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatus();
        UO.Print("Known value: " + Hex(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-laststatus-3完整助手readsavedstatus---腳本類"></a>
#### 3。完整助手ReadSavedStatus - 腳本類

**參數與執行流程：**

- expectedId - serial，保存在Main中。助手的完整定義如下； -1表示所選條目不再存在，且不是指令本身的結果。之前/之後檢查降低了混合物件的風險，但不保證更新相同serial時的原子性。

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatus();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-laststatusx"></a>
## UO.LastStatusX

[Українська](UO-Topic-character-Part-3#uo-laststatusx) · [Русский](RU-UO-Topic-character-Part-3#uo-laststatusx) · [English](EN-UO-Topic-character-Part-3#uo-laststatusx) · [Deutsch](DE-UO-Topic-character-Part-3#uo-laststatusx) · [Français](FR-UO-Topic-character-Part-3#uo-laststatusx) · [Italiano](IT-UO-Topic-character-Part-3#uo-laststatusx) · [Español](ES-UO-Topic-character-Part-3#uo-laststatusx) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-laststatusx) · [日本語](JA-UO-Topic-character-Part-3#uo-laststatusx) · [한국어](KO-UO-Topic-character-Part-3#uo-laststatusx)

<a name="uo-laststatusx-c-簽章"></a>
### C# 簽章

```csharp
int UO.LastStatusX();
```

傳回最後接受的狀態物件的儲存 X 座標。

<a name="uo-laststatusx-參數"></a>
### 參數

沒有參數。

<a name="uo-laststatusx-傳回值"></a>
### 傳回值

int 是X 保存的座標，不是狀態視窗的像素，也不是bool。在第一個狀態之前或通關世界之後 - 0；座標0本身也是可以接受的。檢查UO.LastStatus()以區分遺失的條目。

<a name="uo-laststatusx-行為"></a>
### 行為

- 無參數。讀取不會發送資料包、開啟視窗或等待回應。 UO.GetStatus(id)、RequestStats和UpdateObject僅請求資料：發送不會改變LastStatus。
- 收到的套件0x11將serial和客戶端已知的X/Y一起儲存在所有腳本的World中。未知/被破壞的物件和不完整的基礎包不會替換該條目。其他物件的後續包可能會取代它。
- X/Y是實體在接收時的快照，而不是目前位置。對於mobile，這些是世界細胞；對於容器內的項目，這可能是內容的座標。狀態包本身不傳送X/Y。接收後移動/移除物件不會改變影像； World.Clear 重置它。對於現有要素的當前座標，請使用 GetX/GetY。
- 單一呼叫不形成原子快照；伺服器可以更新它們之間的記錄。等式 serial 並不能證明專門針對您的查詢的新答案。如果腳本沒有用變數覆寫它，則不帶括號的laststatus是即時內建值； UO.LastStatus()是一個註冊函數。

<a name="uo-laststatusx-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-laststatusx-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.LastStatusX();
UO.Print("LastStatusX: " + Convert.ToString(result));
```

<a name="uo-laststatusx-1讀取最後一個值---直接腳本"></a>
#### 1。讀取最後一個值 - 直接腳本

**參數與執行流程：**

- 该值被读取一次。對於serial，HEX保留了方便的十六進位表示法；對於座標 Convert.ToString 列印數字。該呼叫不會選擇對象。

```csharp
var value = UO.LastStatusX();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="uo-laststatusx-2查詢狀態並讀取已知資料腳本功能"></a>
#### 2。查詢狀態並讀取已知資料－腳本功能

**參數與執行流程：**

- 主題 — serial self。 500 是以毫秒為單位的暫停，僅作為範例而選擇。它不保證答案：顯示當前記錄，該記錄可能仍然是舊的或屬於另一個物件。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatusX();
        UO.Print("Known value: " + Convert.ToString(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-laststatusx-3完整助手readsavedstatus---腳本類"></a>
#### 3。完整助手ReadSavedStatus - 腳本類

**參數與執行流程：**

- expectedId - serial，保存在Main中。助手的完整定義如下； -1表示所選條目不再存在，且不是指令本身的結果。之前/之後檢查降低了混合物件的風險，但不保證更新相同serial時的原子性。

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatusX();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-laststatusy"></a>
## UO.LastStatusY

[Українська](UO-Topic-character-Part-3#uo-laststatusy) · [Русский](RU-UO-Topic-character-Part-3#uo-laststatusy) · [English](EN-UO-Topic-character-Part-3#uo-laststatusy) · [Deutsch](DE-UO-Topic-character-Part-3#uo-laststatusy) · [Français](FR-UO-Topic-character-Part-3#uo-laststatusy) · [Italiano](IT-UO-Topic-character-Part-3#uo-laststatusy) · [Español](ES-UO-Topic-character-Part-3#uo-laststatusy) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-laststatusy) · [日本語](JA-UO-Topic-character-Part-3#uo-laststatusy) · [한국어](KO-UO-Topic-character-Part-3#uo-laststatusy)

<a name="uo-laststatusy-c-簽章"></a>
### C# 簽章

```csharp
int UO.LastStatusY();
```

傳回最後接受的狀態物件的儲存 Y 座標。

<a name="uo-laststatusy-參數"></a>
### 參數

沒有參數。

<a name="uo-laststatusy-傳回值"></a>
### 傳回值

int 是Y 保存的座標，不是狀態視窗的像素，也不是bool。在第一個狀態之前或通關世界之後 - 0；座標0本身也是可以接受的。檢查UO.LastStatus()以區分遺失的條目。

<a name="uo-laststatusy-行為"></a>
### 行為

- 無參數。讀取不會發送資料包、開啟視窗或等待回應。 UO.GetStatus(id)、RequestStats和UpdateObject僅請求資料：發送不會改變LastStatus。
- 收到的套件0x11將serial和客戶端已知的X/Y一起儲存在所有腳本的World中。未知/被破壞的物件和不完整的基礎包不會替換該條目。其他物件的後續包可能會取代它。
- X/Y是實體在接收時的快照，而不是目前位置。對於mobile，這些是世界細胞；對於容器內的項目，這可能是內容的座標。狀態包本身不傳送X/Y。接收後移動/移除物件不會改變影像； World.Clear 重置它。對於現有要素的當前座標，請使用 GetX/GetY。
- 單一呼叫不形成原子快照；伺服器可以更新它們之間的記錄。等式 serial 並不能證明專門針對您的查詢的新答案。如果腳本沒有用變數覆寫它，則不帶括號的laststatus是即時內建值； UO.LastStatus()是一個註冊函數。

<a name="uo-laststatusy-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-laststatusy-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.LastStatusY();
UO.Print("LastStatusY: " + Convert.ToString(result));
```

<a name="uo-laststatusy-1讀取最後一個值---直接腳本"></a>
#### 1。讀取最後一個值 - 直接腳本

**參數與執行流程：**

- 该值被读取一次。對於serial，HEX保留了方便的十六進位表示法；對於座標 Convert.ToString 列印數字。該呼叫不會選擇對象。

```csharp
var value = UO.LastStatusY();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="uo-laststatusy-2查詢狀態並讀取已知資料腳本功能"></a>
#### 2。查詢狀態並讀取已知資料－腳本功能

**參數與執行流程：**

- 主題 — serial self。 500 是以毫秒為單位的暫停，僅作為範例而選擇。它不保證答案：顯示當前記錄，該記錄可能仍然是舊的或屬於另一個物件。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatusY();
        UO.Print("Known value: " + Convert.ToString(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-laststatusy-3完整助手readsavedstatus---腳本類"></a>
#### 3。完整助手ReadSavedStatus - 腳本類

**參數與執行流程：**

- expectedId - serial，保存在Main中。助手的完整定義如下； -1表示所選條目不再存在，且不是指令本身的結果。之前/之後檢查降低了混合物件的風險，但不保證更新相同serial時的原子性。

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatusY();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-life"></a>
## UO.Life

[Українська](UO-Topic-character-Part-3#uo-life) · [Русский](RU-UO-Topic-character-Part-3#uo-life) · [English](EN-UO-Topic-character-Part-3#uo-life) · [Deutsch](DE-UO-Topic-character-Part-3#uo-life) · [Français](FR-UO-Topic-character-Part-3#uo-life) · [Italiano](IT-UO-Topic-character-Part-3#uo-life) · [Español](ES-UO-Topic-character-Part-3#uo-life) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-life) · [日本語](JA-UO-Topic-character-Part-3#uo-life) · [한국어](KO-UO-Topic-character-Part-3#uo-life)

<a name="uo-life-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.Life();
```

從本機模型讀取目前的運行狀況。

<a name="uo-life-參數"></a>
### 參數

沒有參數。

<a name="uo-life-傳回值"></a>
### 傳回值

int 是「Hits」欄位的值，不是百分比，也不是bool。 0 可以是實值或缺失資料的指示。零最大值不能用作除數。對別人的mobile來說，其意義可能是未知的。 HP/HitsMax 可能包含相對伺服器比例而不是精確點。 HP=0並不能證明死亡；為此有Dead/IsDead。

<a name="uo-life-行為"></a>
### 行為

- 該命令不會開啟狀態，也不會請求伺服器更新。客户端只读取已经加载的数据。不改变特性，也不发送数据包。
- 結果是單獨閱讀。从Exists到下一个挑战，世界可能会发生变化；多个查询不形成原子快照。
- 讀取物件時，World.Get 會拒絕缺少的或 IsDestroyed 並產生 0。 HP/HitsMax從實體中讀取，包括具有這些欄位的項目； Mana/Stamina - 僅適用於行動裝置。沒有爭論，請閱讀self。不帶參數的同名變體不一定有ID的變體：請參閱簽名。
- 對於遺失或損壞的 Player，不帶參數的讀取也會回傳 0。這適用於直接 Mana/Stamina 及其最大值，而不僅僅是透過 World.Get 的表格。存在的死亡角色可以保留價值。

<a name="uo-life-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-life-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.Life();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-life-1列印你的角色的值---直接腳本"></a>
#### 1。列印你的角色的值 - 直接腳本

**參數與執行流程：**

- 不帶參數的呼叫讀取為self。 value 儲存一個數字，Convert.ToString 僅將其轉換為訊息。

```csharp
var value = UO.Life();
UO.Print("Life: " + Convert.ToString(value));
```

<a name="uo-life-2在檢查或計算中應用值---腳本函數"></a>
#### 2。在檢查或計算中應用值 - 腳本函數

**參數與執行流程：**

- 顯示該欄位應用的閾值或計算。條件中的數字是範例設置，而不是伺服器限制。在除以最大值之前，檢查其正值。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Life();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-life-3完整的輔助函數readvalue---腳本類"></a>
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
        return UO.Life();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-luck"></a>
## UO.Luck

[Українська](UO-Topic-character-Part-3#uo-luck) · [Русский](RU-UO-Topic-character-Part-3#uo-luck) · [English](EN-UO-Topic-character-Part-3#uo-luck) · [Deutsch](DE-UO-Topic-character-Part-3#uo-luck) · [Français](FR-UO-Topic-character-Part-3#uo-luck) · [Italiano](IT-UO-Topic-character-Part-3#uo-luck) · [Español](ES-UO-Topic-character-Part-3#uo-luck) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-luck) · [日本語](JA-UO-Topic-character-Part-3#uo-luck) · [한국어](KO-UO-Topic-character-Part-3#uo-luck)

<a name="uo-luck-c-簽章"></a>
### C# 簽章

```csharp
int UO.Luck();
```

讀取角色的狀態計數器：運氣點。

<a name="uo-luck-參數"></a>
### 參數

沒有參數。

<a name="uo-luck-傳回值"></a>
### 傳回值

int — 運氣點，客戶端模型中的0..65535。 0 可以是真實值、無資料或遺失/損壞的播放器。這是一個數量，不是bool、ID或type：1表示一個單位，而不是成功。該指令不會迭代對象，也不傳回數組。

<a name="uo-luck-行為"></a>
### 行為

- 此指令不帶參數。使用上面的確切簽名。
- 如果目前Player存在且尚未被銷毀，則在遊戲執行緒上讀取需要Player.Luck；否則0。設備不排序，獎金不重新計算，狀態不要求，並且沒有等待更新。存在的鬼魂不等於被摧毀的玩家。
- Luck從狀態type>=4讀取儲存為UInt16的伺服器幸運值。這不是百分比、隨機數，也不是戰利品品質的保證。客戶端讀取時不計算掉落率，也不添加裝備加成。
- CharacterStatus 在更新之前檢查所需的主體。 Weight 可用其自己的擴展狀態，插槽 - 與 type 3, Luck - 和 type 4, 伺服器 WeightMax - 和 type 5。沒有可選計數器的緊湊/舊包會留下其先前的快取。新玩家從頭開始；該通話並未證明收到新狀態。
- RegisterCharacterGetterAliases 新增了缺少的無參數函數和欄位的內聯名稱。現有的相容性分支讀取相同的橋接字段。名稱的大小寫並不重要；如果沒有被變數覆蓋，則再次讀取不帶括號的內在函數。
- 每次呼叫都會重新讀取本地資料。變數儲存快照；各個讀取可能會收到不同的伺服器更新。非零結果不會測試連線。零可以是一個值，也可以沒有資料。

<a name="uo-luck-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-luck-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Luck();
UO.Print("Luck: " + Convert.ToString(result));
```

<a name="uo-luck-1顯示已儲存的計數器---直接腳本"></a>
#### 1。顯示已儲存的計數器 - 直接腳本

**參數與執行流程：**

- value 儲存對其自身字元的一次無參數呼叫； Convert.ToString 格式化日誌中的數字而不改變其意義。

```csharp
var value = UO.Luck();
UO.Print("Luck: " + Convert.ToString(value));
```

<a name="uo-luck-2觀察變化---腳本函數"></a>
#### 2。觀察變化 - 腳本函數

**參數與執行流程：**

- UO.Wait(500)前後間隔500毫秒。差值可以是正數、零或負數；暫時更新和角色變更可能會被跳過。暫停就是一個例子。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Luck();
    await Delay(500);
    var after = UO.Luck();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-luck-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- LuckAtLeast（最小值）收到數值要求； 1000 是一個範例，而不是限製或百分比。拒絕玩家缺席，讀取一次運氣並按值 >= 最小值返回 bool: true 或 false。運氣本身不是bool。比較緩存點並且不會預測戰利品掉落。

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
        if (Truth(Truth(LuckAtLeast(1000)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic LuckAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Luck();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-mana"></a>
## UO.Mana

[Українська](UO-Topic-character-Part-3#uo-mana) · [Русский](RU-UO-Topic-character-Part-3#uo-mana) · [English](EN-UO-Topic-character-Part-3#uo-mana) · [Deutsch](DE-UO-Topic-character-Part-3#uo-mana) · [Français](FR-UO-Topic-character-Part-3#uo-mana) · [Italiano](IT-UO-Topic-character-Part-3#uo-mana) · [Español](ES-UO-Topic-character-Part-3#uo-mana) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-mana) · [日本語](JA-UO-Topic-character-Part-3#uo-mana) · [한국어](KO-UO-Topic-character-Part-3#uo-mana)

<a name="uo-mana-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.Mana();
```

從本地模型讀取目前的法力值。

<a name="uo-mana-參數"></a>
### 參數

沒有參數。

<a name="uo-mana-傳回值"></a>
### 傳回值

int 是Mana 欄位的值，而不是百分比或bool。 0 可以是實值或缺失資料的指示。零最大值不能用作除數。對別人的mobile來說，其意義可能是未知的。 HP/HitsMax 可能包含相對伺服器比例而不是精確點。 HP=0並不能證明死亡；為此有Dead/IsDead。

<a name="uo-mana-行為"></a>
### 行為

- 該命令不會開啟狀態，也不會請求伺服器更新。客户端只读取已经加载的数据。不改变特性，也不发送数据包。
- 結果是單獨閱讀。从Exists到下一个挑战，世界可能会发生变化；多个查询不形成原子快照。
- 讀取物件時，World.Get 會拒絕缺少的或 IsDestroyed 並產生 0。 HP/HitsMax從實體中讀取，包括具有這些欄位的項目； Mana/Stamina - 僅適用於行動裝置。沒有爭論，請閱讀self。不帶參數的同名變體不一定有ID的變體：請參閱簽名。
- 對於遺失或損壞的 Player，不帶參數的讀取也會回傳 0。這適用於直接 Mana/Stamina 及其最大值，而不僅僅是透過 World.Get 的表格。存在的死亡角色可以保留價值。

<a name="uo-mana-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-mana-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.Mana();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-mana-1列印你的角色的值---直接腳本"></a>
#### 1。列印你的角色的值 - 直接腳本

**參數與執行流程：**

- 不帶參數的呼叫讀取為self。 value 儲存一個數字，Convert.ToString 僅將其轉換為訊息。

```csharp
var value = UO.Mana();
UO.Print("Mana: " + Convert.ToString(value));
```

<a name="uo-mana-2在檢查或計算中應用值---腳本函數"></a>
#### 2。在檢查或計算中應用值 - 腳本函數

**參數與執行流程：**

- 顯示該欄位應用的閾值或計算。條件中的數字是範例設置，而不是伺服器限制。在除以最大值之前，檢查其正值。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Mana();
    if (Truth(value >= 10))
    {
        UO.Print("At least ten mana points are known");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-mana-3完整的輔助函數readvalue---腳本類"></a>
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
        return UO.Mana();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxhp"></a>
## UO.MaxHP

[Українська](UO-Topic-character-Part-3#uo-maxhp) · [Русский](RU-UO-Topic-character-Part-3#uo-maxhp) · [English](EN-UO-Topic-character-Part-3#uo-maxhp) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxhp) · [Français](FR-UO-Topic-character-Part-3#uo-maxhp) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxhp) · [Español](ES-UO-Topic-character-Part-3#uo-maxhp) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxhp) · [日本語](JA-UO-Topic-character-Part-3#uo-maxhp) · [한국어](KO-UO-Topic-character-Part-3#uo-maxhp)

<a name="uo-maxhp-c-簽章"></a>
### C# 簽章

```csharp
int UO.MaxHP();
```

從本地模型讀取最大健康狀況。

<a name="uo-maxhp-參數"></a>
### 參數

沒有參數。

<a name="uo-maxhp-傳回值"></a>
### 傳回值

int 是HitsMax 欄位的值，而不是百分比或bool。 0 可以是實值或缺失資料的指示。零最大值不能用作除數。對別人的mobile來說，其意義可能是未知的。 HP/HitsMax 可能包含相對伺服器規模而不是精確點。 HP=0並不能證明死亡；為此有Dead/IsDead。

<a name="uo-maxhp-行為"></a>
### 行為

- 該命令不會開啟狀態，也不會請求伺服器更新。客户端只读取已经加载的数据。不改变特性，也不发送数据包。
- 結果是單獨閱讀。从Exists到下一个挑战，世界可能会发生变化；多个查询不形成原子快照。
- 讀取物件時，World.Get 會拒絕缺少的或 IsDestroyed 並產生 0。 HP/HitsMax從實體中讀取，包括具有這些欄位的項目； Mana/Stamina - 僅適用於行動裝置。沒有爭論，請閱讀self。不帶參數的同名變體不一定有ID的變體：請參閱簽名。
- 對於遺失或損壞的 Player，不帶參數的讀取也會回傳 0。這適用於直接 Mana/Stamina 及其最大值，而不僅僅是透過 World.Get 的表格。存在的死亡角色可以保留價值。

<a name="uo-maxhp-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-maxhp-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.MaxHP();
UO.Print("MaxHP: " + Convert.ToString(result));
```

<a name="uo-maxhp-1列印你的角色的值---直接腳本"></a>
#### 1。列印你的角色的值 - 直接腳本

**參數與執行流程：**

- 不帶參數的呼叫讀取為self。 value 儲存一個數字，Convert.ToString 僅將其轉換為訊息。

```csharp
var value = UO.MaxHP();
UO.Print("MaxHP: " + Convert.ToString(value));
```

<a name="uo-maxhp-2在檢查或計算中應用值---腳本函數"></a>
#### 2。在檢查或計算中應用值 - 腳本函數

**參數與執行流程：**

- 顯示該欄位應用的閾值或計算。條件中的數字是範例設置，而不是伺服器限制。在除以最大值之前，檢查其正值。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.MaxHP();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-maxhp-3完整的輔助函數readvalue---腳本類"></a>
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
        return UO.MaxHP();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxlife"></a>
## UO.MaxLife

[Українська](UO-Topic-character-Part-3#uo-maxlife) · [Русский](RU-UO-Topic-character-Part-3#uo-maxlife) · [English](EN-UO-Topic-character-Part-3#uo-maxlife) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxlife) · [Français](FR-UO-Topic-character-Part-3#uo-maxlife) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxlife) · [Español](ES-UO-Topic-character-Part-3#uo-maxlife) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxlife) · [日本語](JA-UO-Topic-character-Part-3#uo-maxlife) · [한국어](KO-UO-Topic-character-Part-3#uo-maxlife)

<a name="uo-maxlife-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.MaxLife();
```

從本地模型讀取最大健康狀況。

<a name="uo-maxlife-參數"></a>
### 參數

沒有參數。

<a name="uo-maxlife-傳回值"></a>
### 傳回值

int 是HitsMax 欄位的值，而不是百分比或bool。 0 可以是實值或缺失資料的指示。零最大值不能用作除數。對別人的mobile來說，其意義可能是未知的。 HP/HitsMax 可能包含相對伺服器規模而不是精確點。 HP=0並不能證明死亡；為此有Dead/IsDead。

<a name="uo-maxlife-行為"></a>
### 行為

- 該命令不會開啟狀態，也不會請求伺服器更新。客户端只读取已经加载的数据。不改变特性，也不发送数据包。
- 結果是單獨閱讀。从Exists到下一个挑战，世界可能会发生变化；多个查询不形成原子快照。
- 讀取物件時，World.Get 會拒絕缺少的或 IsDestroyed 並產生 0。 HP/HitsMax從實體中讀取，包括具有這些欄位的項目； Mana/Stamina - 僅適用於行動裝置。沒有爭論，請閱讀self。不帶參數的同名變體不一定有ID的變體：請參閱簽名。
- 對於遺失或損壞的 Player，不帶參數的讀取也會回傳 0。這適用於直接 Mana/Stamina 及其最大值，而不僅僅是透過 World.Get 的表格。存在的死亡角色可以保留價值。

<a name="uo-maxlife-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-maxlife-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.MaxLife();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-maxlife-1列印你的角色的值---直接腳本"></a>
#### 1。列印你的角色的值 - 直接腳本

**參數與執行流程：**

- 不帶參數的呼叫讀取為self。 value 儲存一個數字，Convert.ToString 僅將其轉換為訊息。

```csharp
var value = UO.MaxLife();
UO.Print("MaxLife: " + Convert.ToString(value));
```

<a name="uo-maxlife-2在檢查或計算中應用值---腳本函數"></a>
#### 2。在檢查或計算中應用值 - 腳本函數

**參數與執行流程：**

- 顯示該欄位應用的閾值或計算。條件中的數字是範例設置，而不是伺服器限制。在除以最大值之前，檢查其正值。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.MaxLife();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-maxlife-3完整的輔助函數readvalue---腳本類"></a>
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
        return UO.MaxLife();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxmana"></a>
## UO.MaxMana

[Українська](UO-Topic-character-Part-3#uo-maxmana) · [Русский](RU-UO-Topic-character-Part-3#uo-maxmana) · [English](EN-UO-Topic-character-Part-3#uo-maxmana) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxmana) · [Français](FR-UO-Topic-character-Part-3#uo-maxmana) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxmana) · [Español](ES-UO-Topic-character-Part-3#uo-maxmana) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxmana) · [日本語](JA-UO-Topic-character-Part-3#uo-maxmana) · [한국어](KO-UO-Topic-character-Part-3#uo-maxmana)

<a name="uo-maxmana-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.MaxMana();
```

從本地模型讀取最大法力值。

<a name="uo-maxmana-參數"></a>
### 參數

沒有參數。

<a name="uo-maxmana-傳回值"></a>
### 傳回值

int 是ManaMax 欄位的值，而不是百分比或bool。 0 可以是實值或缺失資料的指示。零最大值不能用作除數。對別人的mobile來說，其意義可能是未知的。 HP/HitsMax 可能包含相對伺服器規模而不是精確點。 HP=0並不能證明死亡；為此有Dead/IsDead。

<a name="uo-maxmana-行為"></a>
### 行為

- 該命令不會開啟狀態，也不會請求伺服器更新。客户端只读取已经加载的数据。不改变特性，也不发送数据包。
- 結果是單獨閱讀。从Exists到下一个挑战，世界可能会发生变化；多个查询不形成原子快照。
- 讀取物件時，World.Get 會拒絕缺少的或 IsDestroyed 並產生 0。 HP/HitsMax從實體中讀取，包括具有這些欄位的項目； Mana/Stamina - 僅適用於行動裝置。沒有爭論，請閱讀self。不帶參數的同名變體不一定有ID的變體：請參閱簽名。
- 對於遺失或損壞的 Player，不帶參數的讀取也會回傳 0。這適用於直接 Mana/Stamina 及其最大值，而不僅僅是透過 World.Get 的表格。存在的死亡角色可以保留價值。

<a name="uo-maxmana-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-maxmana-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.MaxMana();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-maxmana-1列印你的角色的值---直接腳本"></a>
#### 1。列印你的角色的值 - 直接腳本

**參數與執行流程：**

- 不帶參數的呼叫讀取為self。 value 儲存一個數字，Convert.ToString 僅將其轉換為訊息。

```csharp
var value = UO.MaxMana();
UO.Print("MaxMana: " + Convert.ToString(value));
```

<a name="uo-maxmana-2在檢查或計算中應用值---腳本函數"></a>
#### 2。在檢查或計算中應用值 - 腳本函數

**參數與執行流程：**

- 顯示該欄位應用的閾值或計算。條件中的數字是範例設置，而不是伺服器限制。在除以最大值之前，檢查其正值。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.MaxMana();
    if (Truth(value > 0))
    {
        UO.Print("Mana percent: " + Convert.ToString(UO.Mana() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-maxmana-3完整的輔助函數readvalue---腳本類"></a>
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
        return UO.MaxMana();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxstam"></a>
## UO.MaxStam

[Українська](UO-Topic-character-Part-3#uo-maxstam) · [Русский](RU-UO-Topic-character-Part-3#uo-maxstam) · [English](EN-UO-Topic-character-Part-3#uo-maxstam) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxstam) · [Français](FR-UO-Topic-character-Part-3#uo-maxstam) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxstam) · [Español](ES-UO-Topic-character-Part-3#uo-maxstam) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxstam) · [日本語](JA-UO-Topic-character-Part-3#uo-maxstam) · [한국어](KO-UO-Topic-character-Part-3#uo-maxstam)

<a name="uo-maxstam-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.MaxStam();
```

從本地模型讀取最大耐久性。

<a name="uo-maxstam-參數"></a>
### 參數

沒有參數。

<a name="uo-maxstam-傳回值"></a>
### 傳回值

int 是StaminaMax 欄位的值，而不是百分比或bool。 0 可以是實值或缺失資料的指示。零最大值不能用作除數。對別人的mobile來說，其意義可能是未知的。 HP/HitsMax 可能包含相對伺服器規模而不是精確點。 HP=0並不能證明死亡；為此有Dead/IsDead。

<a name="uo-maxstam-行為"></a>
### 行為

- 該命令不會開啟狀態，也不會請求伺服器更新。客户端只读取已经加载的数据。不改变特性，也不发送数据包。
- 結果是單獨閱讀。从Exists到下一个挑战，世界可能会发生变化；多个查询不形成原子快照。
- 讀取物件時，World.Get 會拒絕缺少的或 IsDestroyed 並產生 0。 HP/HitsMax從實體中讀取，包括具有這些欄位的項目； Mana/Stamina - 僅適用於行動裝置。沒有爭論，請閱讀self。不帶參數的同名變體不一定有ID的變體：請參閱簽名。
- 對於遺失或損壞的 Player，不帶參數的讀取也會回傳 0。這適用於直接 Mana/Stamina 及其最大值，而不僅僅是透過 World.Get 的表格。存在的死亡角色可以保留價值。

<a name="uo-maxstam-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-maxstam-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.MaxStam();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-maxstam-1列印你的角色的值---直接腳本"></a>
#### 1。列印你的角色的值 - 直接腳本

**參數與執行流程：**

- 不帶參數的呼叫讀取為self。 value 儲存一個數字，Convert.ToString 僅將其轉換為訊息。

```csharp
var value = UO.MaxStam();
UO.Print("MaxStam: " + Convert.ToString(value));
```

<a name="uo-maxstam-2在檢查或計算中應用值---腳本函數"></a>
#### 2。在檢查或計算中應用值 - 腳本函數

**參數與執行流程：**

- 顯示該欄位應用的閾值或計算。條件中的數字是範例設置，而不是伺服器限制。在除以最大值之前，檢查其正值。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.MaxStam();
    if (Truth(value > 0))
    {
        UO.Print("Stamina percent: " + Convert.ToString(UO.Stamina() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-maxstam-3完整的輔助函數readvalue---腳本類"></a>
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
        return UO.MaxStam();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxstamina"></a>
## UO.MaxStamina

[Українська](UO-Topic-character-Part-3#uo-maxstamina) · [Русский](RU-UO-Topic-character-Part-3#uo-maxstamina) · [English](EN-UO-Topic-character-Part-3#uo-maxstamina) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxstamina) · [Français](FR-UO-Topic-character-Part-3#uo-maxstamina) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxstamina) · [Español](ES-UO-Topic-character-Part-3#uo-maxstamina) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxstamina) · [日本語](JA-UO-Topic-character-Part-3#uo-maxstamina) · [한국어](KO-UO-Topic-character-Part-3#uo-maxstamina)

<a name="uo-maxstamina-c-簽章"></a>
### C# 簽章

```csharp
int UO.MaxStamina();
```

從本地模型讀取最大耐久性。

<a name="uo-maxstamina-參數"></a>
### 參數

沒有參數。

<a name="uo-maxstamina-傳回值"></a>
### 傳回值

int 是StaminaMax 欄位的值，而不是百分比或bool。 0 可以是實值或缺失資料的指示。零最大值不能用作除數。對別人的mobile來說，其意義可能是未知的。 HP/HitsMax 可能包含相對伺服器規模而不是精確點。 HP=0並不能證明死亡；為此有Dead/IsDead。

<a name="uo-maxstamina-行為"></a>
### 行為

- 該命令不會開啟狀態，也不會請求伺服器更新。客户端只读取已经加载的数据。不改变特性，也不发送数据包。
- 結果是單獨閱讀。从Exists到下一个挑战，世界可能会发生变化；多个查询不形成原子快照。
- 讀取物件時，World.Get 會拒絕缺少的或 IsDestroyed 並產生 0。 HP/HitsMax從實體中讀取，包括具有這些欄位的項目； Mana/Stamina - 僅適用於行動裝置。沒有爭論，請閱讀self。不帶參數的同名變體不一定有ID的變體：請參閱簽名。
- 對於遺失或損壞的 Player，不帶參數的讀取也會回傳 0。這適用於直接 Mana/Stamina 及其最大值，而不僅僅是透過 World.Get 的表格。存在的死亡角色可以保留價值。

<a name="uo-maxstamina-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-maxstamina-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.MaxStamina();
UO.Print("MaxStamina: " + Convert.ToString(result));
```

<a name="uo-maxstamina-1列印你的角色的值---直接腳本"></a>
#### 1。列印你的角色的值 - 直接腳本

**參數與執行流程：**

- 不帶參數的呼叫讀取為self。 value 儲存一個數字，Convert.ToString 僅將其轉換為訊息。

```csharp
var value = UO.MaxStamina();
UO.Print("MaxStamina: " + Convert.ToString(value));
```

<a name="uo-maxstamina-2在檢查或計算中應用值---腳本函數"></a>
#### 2。在檢查或計算中應用值 - 腳本函數

**參數與執行流程：**

- 顯示該欄位應用的閾值或計算。條件中的數字是範例設置，而不是伺服器限制。在除以最大值之前，檢查其正值。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.MaxStamina();
    if (Truth(value > 0))
    {
        UO.Print("Stamina percent: " + Convert.ToString(UO.Stamina() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-maxstamina-3完整的輔助函數readvalue---腳本類"></a>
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
        return UO.MaxStamina();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxweight"></a>
## UO.MaxWeight

[Українська](UO-Topic-character-Part-3#uo-maxweight) · [Русский](RU-UO-Topic-character-Part-3#uo-maxweight) · [English](EN-UO-Topic-character-Part-3#uo-maxweight) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxweight) · [Français](FR-UO-Topic-character-Part-3#uo-maxweight) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxweight) · [Español](ES-UO-Topic-character-Part-3#uo-maxweight) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxweight) · [日本語](JA-UO-Topic-character-Part-3#uo-maxweight) · [한국어](KO-UO-Topic-character-Part-3#uo-maxweight)

<a name="uo-maxweight-c-簽章"></a>
### C# 簽章

```csharp
int UO.MaxWeight();
```

讀取角色的狀態計數器：最大重量（以石頭為單位）。

<a name="uo-maxweight-參數"></a>
### 參數

沒有參數。

<a name="uo-maxweight-傳回值"></a>
### 傳回值

int — 石頭的最大重量，客戶端模型中的0..65535。 0 可以是真實值、無資料或遺失/損壞的播放器。這是一個數量，不是bool、ID或type：1表示一個單位，而不是成功。該指令不會迭代對象，也不傳回數組。

<a name="uo-maxweight-行為"></a>
### 行為

- 此指令不帶參數。使用上面的確切簽名。
- 如果目前Player存在且尚未被銷毀，則在遊戲執行緒上讀取需要Player.WeightMax；否則0。設備不排序，獎金不重新計算，狀態不要求，並且沒有等待更新。存在的鬼魂不等於被摧毀的玩家。
- MaxWeight 讀取快取 WeightMax。自身狀況 type >= 5 將伺服器限制設為 UInt16，即使它等於 0。舊的擴展狀態在接收時計算一次：協議 UO >= 5.0.0a — 7 * floor(Convert.ToString / 2) + 40;較舊的一個是轉換。ToString * 4 + 25。結果儲存為UInt16；極值以模包裹 65536. Convert.ToString=101 相應地給出 390 或者 429。對轉換進行單獨更改。ToString getter 本身不會重新計算限制。
- CharacterStatus 在更新之前檢查所需的主體。 Weight 可用其自己的擴展狀態，插槽 - 與 type 3, Luck - 和 type 4, 伺服器 WeightMax - 和 type 5。沒有可選計數器的緊湊/舊包會留下其先前的快取。新玩家從頭開始；該通話並未證明收到新狀態。
- RegisterCharacterGetterAliases 新增了缺少的無參數函數和欄位的內聯名稱。現有的相容性分支讀取相同的橋接字段。名稱的大小寫並不重要；如果沒有被變數覆蓋，則再次讀取不帶括號的內在函數。
- 每次呼叫都會重新讀取本地資料。變數儲存快照；各個讀取可能會收到不同的伺服器更新。非零結果不會測試連線。零可以是一個值，也可以沒有資料。

<a name="uo-maxweight-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-maxweight-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.MaxWeight();
UO.Print("MaxWeight: " + Convert.ToString(result));
```

<a name="uo-maxweight-1顯示已儲存的計數器---直接腳本"></a>
#### 1。顯示已儲存的計數器 - 直接腳本

**參數與執行流程：**

- value 儲存對其自身字元的一次無參數呼叫； Convert.ToString 格式化日誌中的數字而不改變其意義。

```csharp
var value = UO.MaxWeight();
UO.Print("WeightMax: " + Convert.ToString(value));
```

<a name="uo-maxweight-2觀察變化---腳本函數"></a>
#### 2。觀察變化 - 腳本函數

**參數與執行流程：**

- UO.Wait(500)前後間隔500毫秒。差值可以是正數、零或負數；暫時更新和角色變更可能會被跳過。暫停就是一個例子。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.MaxWeight();
    await Delay(500);
    var after = UO.MaxWeight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-maxweight-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- CanCarry（額外）獲得額外的石頭重量； 10是一個例子，不是堆疊的數量。拒絕負額外、無玩家或最大值 <= 0，讀取當前重量和限制，然後按額外 <= 最大值 - 目前返回 bool: true 或 false。減法避免了當前+額外的溢出。過載時，即使額外=0，結果也是false。這是本地評估，不是伺服器解析；讀取不是原子的，並且零權重可能是未知的。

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
        if (Truth(Truth(CanCarry(10)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic CanCarry(dynamic extra)
    {
        if (Truth(extra < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.Weight();
        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extra <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-mount"></a>
## UO.Mount

[Українська](UO-Topic-character-Part-3#uo-mount) · [Русский](RU-UO-Topic-character-Part-3#uo-mount) · [English](EN-UO-Topic-character-Part-3#uo-mount) · [Deutsch](DE-UO-Topic-character-Part-3#uo-mount) · [Français](FR-UO-Topic-character-Part-3#uo-mount) · [Italiano](IT-UO-Topic-character-Part-3#uo-mount) · [Español](ES-UO-Topic-character-Part-3#uo-mount) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-mount) · [日本語](JA-UO-Topic-character-Part-3#uo-mount) · [한국어](KO-UO-Topic-character-Part-3#uo-mount)

<a name="uo-mount-c-簽章"></a>
### C# 簽章

```csharp
void UO.Mount();
void UO.Mount(object? arg0);
```

請求安裝選定的安裝/項目。

<a name="uo-mount-參數"></a>
### 參數

- `mount` - 可選的 serial 目標。如果沒有參數，則取LastTarget。這是ID，不是graphic/type。必須裝載活的mobile，且距離不超過一個單元格；該物品必須位於角色的物品欄中（例如，空靈坐騎）。庫存中的任意物品都無法安裝：伺服器決定。

<a name="uo-mount-傳回值"></a>
### 傳回值

void - 無回傳值。作為單獨一行調用，不將結果與1/true進行比較。伺服器回應後檢查25層。

<a name="uo-mount-行為"></a>
### 行為

- 此指令發送一個使用協定物件UO (0x06) 的請求，無需模擬滑鼠。它繞過了介面的常見double點擊處理程序：在戰爭模式下，請求不會被攻擊取代。
- 從層25讀取安裝狀態。伺服器資料改變後；從指揮返回並不能確認著陸/卸載完成。
- 重複的掛載/卸載請求會暫時合併：直到圖層變更、字元變更或5秒過去後才會傳送新請求。這可以防止腳本之間出現重複。
- 如果角色缺席、退出遊戲或角色死亡，則不會發送請求。所有權、可用性和座位的最終規則由服務員決定。
- 如果角色已經掛載，目標是0/self，被破壞，死亡，或在指定條件下不可用，則不會發送請求。地面上的物体被拒绝。

<a name="uo-mount-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-mount-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.Mount");
UO.Mount();
```

<a name="uo-mount-1不含參數登陸lasttarget直接腳本"></a>
#### 1。不含參數登陸lasttarget－直接腳本

**參數與執行流程：**

- 無參數：使用LastTarget。 Print 不確認伺服器同意。

```csharp
if (Truth(UO.GetSerial("lasttarget") == "0x00000000"))
{
    UO.Print("Mount target not selected");
    return null;
}
UO.Mount();
UO.Print("Mount request processed locally");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-mount-2傳遞明確id並檢查層---腳本函數"></a>
#### 2。傳遞明確ID並檢查層 - 腳本函數

**參數與執行流程：**

- mount=目標，數字25指自訂角色圖層。如果已經騎行，則無需提出新請求。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(target == "0x00000000"))
    {
        return null;
    }

    if (Truth(UO.ObjAtLayer(25) == 0))
    {
        UO.Mount(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-mount-3具有有限等待的完整函數---腳本類"></a>
#### 3。具有有限等待的完整函數 - 腳本類

**參數與執行流程：**

- 目標 — ID 目標。一個請求，則最多 20 等待 50 毫秒。 true/false 回傳我們的助手，UO.Mount 本身回傳 Unit。
- false表示該層在此期間沒有出現；伺服器回應仍可能較晚。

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
        var mounted = await TryMount("lasttarget");
        UO.Print("Mounted within one second: " + Convert.ToString(mounted));
        return null;
    }

    async Task<dynamic> TryMount(dynamic target)
    {
        if (Truth(UO.ObjAtLayer(25) != 0))
        {
            return true;
        }

        if (Truth(target == "0x00000000"))
        {
            return false;
        }

        UO.Mount(target);
        var attempts = 0;
        while (Truth(attempts < 20))
        {
            if (Truth(UO.ObjAtLayer(25) != 0))
            {
                return true;
            }

            await Delay(50);
            attempts = attempts + 1;
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-objatlayer"></a>
## UO.ObjAtLayer

[Українська](UO-Topic-character-Part-3#uo-objatlayer) · [Русский](RU-UO-Topic-character-Part-3#uo-objatlayer) · [English](EN-UO-Topic-character-Part-3#uo-objatlayer) · [Deutsch](DE-UO-Topic-character-Part-3#uo-objatlayer) · [Français](FR-UO-Topic-character-Part-3#uo-objatlayer) · [Italiano](IT-UO-Topic-character-Part-3#uo-objatlayer) · [Español](ES-UO-Topic-character-Part-3#uo-objatlayer) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-objatlayer) · [日本語](JA-UO-Topic-character-Part-3#uo-objatlayer) · [한국어](KO-UO-Topic-character-Part-3#uo-objatlayer)

<a name="uo-objatlayer-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.ObjAtLayer(object? arg0);
```

尋找您自己角色裝備的指定層上的物品。

<a name="uo-objatlayer-參數"></a>
### 參數

- `layer` — 一個必需參數：圖層編號 1..29 或下面列表中的字串名稱。號碼0和名字無效給0。名稱的大小寫和尾隨空格將被忽略。未知的字串名稱會導致腳本錯誤；數字字串「1」不會替換數字1。
- `LayerType` — 一個必需參數：圖層編號 1..29 或下面列表中的字串名稱。號碼0和名字無效給0。名稱的大小寫和尾隨空格將被忽略。未知的字串名稱會導致腳本錯誤；數字字串「1」不會替換數字1。

<a name="uo-objatlayer-傳回值"></a>
### 傳回值

對於該項目，數字形式傳回 int - serial，對於空/無效層返回 0。如果找到該項目，則字串形式傳回「0x40001001」形式的string，否則傳回int0。這是商品的 ID，而非層數、graphic/type 或數量。元資料object？字串形式反映了兩種可能的結果類型。

<a name="uo-objatlayer-行為"></a>
### 行為

- 讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。
- 結果指的是閱讀的那一刻。在UO.Wait或其他操作之後，物件及其標誌可能會發生變化。
- 檢查設備資料self。團隊不會打開袋子、穿上物品或發送檢查請求。
- 1..29 以外的數字給出0，無需模轉換256；例如，257無法選擇右手。
- 所有支援的數字圖層和字串名稱：
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

<a name="uo-objatlayer-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-objatlayer-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

```csharp
object? item = UO.ObjAtLayer("Rhand");
if (item is string serial) UO.Print("Equipped serial: " + serial);
else UO.Print("The layer is empty");
```

<a name="uo-objatlayer-1右手邊的項目按圖層名稱---直接腳本"></a>
#### 1。右手邊的項目按圖層名稱 - 直接腳本

**參數與執行流程：**

- Rhand 選擇圖層1。如果成功，hand是一個十六進位字串；如果不存在，則編號0。
- Convert.ToString 允許您輸出兩種可能的類型。結果不能作為武器的graphic。

```csharp
object? hand = UO.ObjAtLayer("Rhand");
if (hand is string serial)
{
    UO.Print("Right hand serial: " + serial);
}
else
{
    UO.Print("Right hand is empty or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-objatlayer-2數字圖層和項目屬性---腳本功能"></a>
#### 2。數字圖層和項目屬性 - 腳本功能

**參數與執行流程：**

- 數字2選擇TwoHanded。此形式始終回傳int。
- Exists 檢查該項目是否可用於讀取其屬性。 GetGraphic 回傳一個單獨的type。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.ObjAtLayer(2);
    if (Truth(UO.Exists(item)))
    {
        UO.Print("Two-handed layer serial: " + Convert.ToString(item));
        UO.Print("Graphic: " + UO.GetGraphic(item));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-objatlayer-3取得背包並檢查無效圖層---腳本類"></a>
#### 3。取得背包並檢查無效圖層 - 腳本類

**參數與執行流程：**

- 21—層Backpack；在裝載設備之前，結果0是可能的。
- 257 在列表之外，並且始終給出 0。這不是 1 層的替代名稱。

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
        var bag = UO.ObjAtLayer(21);
        var invalid = UO.ObjAtLayer(257);
        UO.Print("Backpack serial: " + Convert.ToString(bag));
        UO.Print("Invalid layer: " + Convert.ToString(invalid));
        return null;
    }
}
```

---

<a name="uo-objatlayerex"></a>
## UO.ObjAtLayerEx

[Українська](UO-Topic-character-Part-3#uo-objatlayerex) · [Русский](RU-UO-Topic-character-Part-3#uo-objatlayerex) · [English](EN-UO-Topic-character-Part-3#uo-objatlayerex) · [Deutsch](DE-UO-Topic-character-Part-3#uo-objatlayerex) · [Français](FR-UO-Topic-character-Part-3#uo-objatlayerex) · [Italiano](IT-UO-Topic-character-Part-3#uo-objatlayerex) · [Español](ES-UO-Topic-character-Part-3#uo-objatlayerex) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-objatlayerex) · [日本語](JA-UO-Topic-character-Part-3#uo-objatlayerex) · [한국어](KO-UO-Topic-character-Part-3#uo-objatlayerex)

<a name="uo-objatlayerex-c-簽章"></a>
### C# 簽章

```csharp
int UO.ObjAtLayerEx(object? arg0, object? arg1);
```

讀取指定層中指定載入角色的項目/容器。

<a name="uo-objatlayerex-參數"></a>
### 參數

- `LayerType` — 層的編號1..29。接受整數或數字字串，例如 26 或“0x1A”。字串名稱 Rhand/ShopBuyRestock 和裸層常數此處不轉換為數字。使用一個號碼。
- `PlayerID` — 字元序列/mobile，數字、十六進位字串或可解析的物件名稱，例如「self」/「lasttarget」。物品的圖形/type或容器本身的ID不合適。

<a name="uo-objatlayerex-傳回值"></a>
### 傳回值

int：圖層上的項目/容器的serial，或0（如果圖層為空/未知、編號無效或沒有載入行動裝置）。這不是 bool 或層數。

<a name="uo-objatlayerex-行為"></a>
### 行為

- 讀取是本地的，無目標、無購買、無開箱、無網路請求。
- 檢查範圍 1..29。轉換不合適的字串參數可能會導致錯誤；不應傳遞任意圖層名稱來取代數字。
- 單獨的UO.ObjAtLayer可用於具有字串圖層名稱的自訂字元。不要將圖層與worldZ、靜態索引或阿甘座標混淆。

<a name="uo-objatlayerex-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-objatlayerex-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.ObjAtLayerEx(26, UO.GetSerial("lasttarget"));
UO.Print("ObjAtLayerEx: " + Convert.ToString(result));
```

<a name="uo-objatlayerex-1接收商店容器並列出產品---直接腳本"></a>
#### 1。接收商店容器並列出產品 - 直接腳本

**參數與執行流程：**

- LayerType=26；玩家ID=供應商；商店 — serial 貨櫃。對於GetContent，傳遞的是店鋪，而不是層數。
- 此數組的索引從0到長度減去1。每個元素都是serial。空數組意味著沒有立即載入元素；購買未完成。

```csharp
var vendor = UO.GetSerial("lasttarget");
if (Truth(vendor == "0x00000000"))
{
    UO.Print("Vendor not selected");
    return null;
}
var shop = UO.ObjAtLayerEx(26, vendor);
if (Truth(shop == 0))
{
    UO.Print("ShopBuyRestock container is not loaded");
    return null;
}
UO.Print("Shop container ID: " + Convert.ToString(shop));
var items = UO.GetContent(shop);
var i = 0;
while (Truth(i < ArrayLength(items)))
{
    var item = items[i];
    UO.Print(UO.GetName(item) + " | ID: " + Convert.ToString(item));
    UO.Print("Graphic: " + Convert.ToString(UO.GetType(item)));
    i = i + 1;
}
UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-objatlayerex-2選擇所需graphic的商品並統計個數---腳本功能"></a>
#### 2。選擇所需graphic的商品並統計個數 - 腳本功能

**參數與執行流程：**

- wantedType是graphic，item是單一item的ID。堆疊計數記錄/堆疊；單位將其中的數字相加。
- 這是已收到數量的讀數，而不是未來購買所保證的餘額。這裡沒有指定價格。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var vendor = UO.GetSerial("lasttarget");
    if (Truth(vendor == "0x00000000"))
    {
        UO.Print("Vendor not selected");
        return null;
    }

    var shop = UO.ObjAtLayerEx(26, vendor);
    if (Truth(shop == 0))
    {
        UO.Print("Shop layer is not loaded");
        return null;
    }

    var wantedType = 0x1766;
    var stacks = 0;
    var units = 0;
    var items = UO.GetContent(shop);
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        var item = items[i];
        if (Truth(UO.GetType(item) == wantedType))
        {
            stacks = stacks + 1;
            units = units + UO.GetQuantity(item);
        }

        i = i + 1;
    }

    UO.Print("Stacks: " + Convert.ToString(stacks) + " | Units: " + Convert.ToString(units));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-objatlayerex-3透過完整的過程比較三個商店層---腳本類"></a>
#### 3。透過完整的過程比較三個商店層 - 腳本類

**參數與執行流程：**

- ShowVendorLayer 被完整聲明。供應商 - ID NPC、layerNumber - 26/27/28，標題 - 僅簽名。
- 客戶端可能不知道容器。 0 在 GetContent 之前檢查：明確的 GetContent(0) 意味著要求地面上的物品，這裡不需要。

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
        var vendor = UO.GetSerial("lasttarget");
        if (Truth(vendor == "0x00000000"))
        {
            UO.Print("Vendor not selected");
            return null;
        }

        ShowVendorLayer(vendor, 26, "ShopBuyRestock / Rstk");
        ShowVendorLayer(vendor, 27, "ShopBuy / NRstk");
        ShowVendorLayer(vendor, 28, "ShopSell / Sell");
        return null;
    }

    void ShowVendorLayer(dynamic vendor, dynamic layerNumber, dynamic caption)
    {
        var container = UO.ObjAtLayerEx(layerNumber, vendor);
        if (Truth(container == 0))
        {
            UO.Print(caption + ": not loaded");
            return;
        }

        var items = UO.GetContent(container);
        UO.Print(caption + " | Container ID: " + Convert.ToString(container));
        UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-paralyzed"></a>
## UO.Paralyzed

[Українська](UO-Topic-character-Part-3#uo-paralyzed) · [Русский](RU-UO-Topic-character-Part-3#uo-paralyzed) · [English](EN-UO-Topic-character-Part-3#uo-paralyzed) · [Deutsch](DE-UO-Topic-character-Part-3#uo-paralyzed) · [Français](FR-UO-Topic-character-Part-3#uo-paralyzed) · [Italiano](IT-UO-Topic-character-Part-3#uo-paralyzed) · [Español](ES-UO-Topic-character-Part-3#uo-paralyzed) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-paralyzed) · [日本語](JA-UO-Topic-character-Part-3#uo-paralyzed) · [한국어](KO-UO-Topic-character-Part-3#uo-paralyzed)

<a name="uo-paralyzed-c-簽章"></a>
### C# 簽章

```csharp
int UO.Paralyzed();
int UO.Paralyzed(object? arg0);
```

檢查客戶端已知的角色麻痺標誌。

<a name="uo-paralyzed-參數"></a>
### 參數

- `value` - 可選 serial/ID mobile：數字、十六進位字串、self、lasttarget 或其他標準物件名稱或 AddObject 名稱。這不是graphic/type。如果沒有參數，則使用 self。未知名稱在0中解析；目標未開啟。

<a name="uo-paralyzed-傳回值"></a>
### 傳回值

數字標誌int：1（滿足條件）-加載mobile具有標誌IsParalyzed；0（不滿足條件）- 無標誌、mobile 未知、已刪除或該物件為項目。這不是癱瘓時間，並且不保證能夠以0的結果移動。

<a name="uo-paralyzed-行為"></a>
### 行為

- 使用 Paralyzed 檢查癱瘓標誌。變體 Is/Get、GetParalisa、Frozen 和 GetLocked 讀取相同的標誌。
- 該命令僅讀取本地資料。它不會應用或消除癱瘓，不會等待其結束，也不會向伺服器發送更新請求。
- 此指令的結果是int型別：使用 if (value != 0) 或 if (value == 0)。不允許與true/false以及C#中的if（值）直接比較。該值保留標誌的含義，而不是數量或ID。

<a name="uo-paralyzed-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-paralyzed-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Paralyzed();
UO.Print("Paralyzed: " + Convert.ToString(result));
```

<a name="uo-paralyzed-1透過-true-測試自己---直接腳本"></a>
#### 1。透過 true 測試自己 - 直接腳本

**參數與執行流程：**

- 空括號選擇 self。 state 儲存標誌的一個快照； true — 數值常數 1。
- false 的結果並不排除因牆壁、缺乏耐力或其他原因而停止。

```csharp
var state = UO.Paralyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-paralyzed-2檢查選定的mobile---腳本功能"></a>
#### 2。檢查選定的mobile - 腳本功能

**參數與執行流程：**

- target 儲存最後一個目標的十六進位字串serial。 IsNpc 檢查是否是已載入的mobile，包括玩家。
- 帶參數的命令讀取目標。她沒有選擇新角色或改變lasttarget。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.Paralyzed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-paralyzed-3有限等待消除麻痹---场景类"></a>
#### 3。有限等待消除麻痹 - 场景类

**參數與執行流程：**

- 暫停時間不超過 10 100 毫秒。每次不帶參數的呼叫都會再次讀取 self 。
- 循環之後，單獨檢查 self 是否存在。這是大約一秒鐘的觀察加上命令的執行，並不能保證消除癱瘓。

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
        while (Truth(Truth(UO.Paralyzed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.Paralyzed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-physicalresist"></a>
## UO.PhysicalResist

[Українська](UO-Topic-character-Part-3#uo-physicalresist) · [Русский](RU-UO-Topic-character-Part-3#uo-physicalresist) · [English](EN-UO-Topic-character-Part-3#uo-physicalresist) · [Deutsch](DE-UO-Topic-character-Part-3#uo-physicalresist) · [Français](FR-UO-Topic-character-Part-3#uo-physicalresist) · [Italiano](IT-UO-Topic-character-Part-3#uo-physicalresist) · [Español](ES-UO-Topic-character-Part-3#uo-physicalresist) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-physicalresist) · [日本語](JA-UO-Topic-character-Part-3#uo-physicalresist) · [한국어](KO-UO-Topic-character-Part-3#uo-physicalresist)

<a name="uo-physicalresist-c-簽章"></a>
### C# 簽章

```csharp
int UO.PhysicalResist();
```

讀取目前角色的抵抗力場：物理護甲/抵抗力。

<a name="uo-physicalresist-參數"></a>
### 參數

沒有參數。

<a name="uo-physicalresist-傳回值"></a>
### 傳回值

int 是簽章狀態值，客戶端模型中的 -32768..32767。負值被保留。 0可以是真正的抵抗，缺乏數據或失踪/被毀壞的玩家；對於未知選擇器，GetResist 還給出 0。這不是bool、ID、技能或阻力極限。 1表示一分，不是成功。

<a name="uo-physicalresist-行為"></a>
### 行為

- 此指令不帶參數。使用上面的確切簽名。
- 如果目前Player存在且尚未被銷毀，則在遊戲執行緒上讀取需要Player.PhysicalResistance；否則0。設備不排序，獎金不重新計算，狀態不要求，並且沒有等待更新。存在的鬼魂不等於被摧毀的玩家。
- PhysicalResistance - 伺服器護甲/狀態列：經典伺服器可以傳送護甲等級，有抗性的規則可以傳送物理抗性。 API 不會從一種轉換為另一種，也不會計算傷害減免的百分比。 Armor 和實體別名讀取相同的欄位。
- CharacterStatus在更改名字、健康狀況和自身特徵之前檢查所需的身體，然後將每個抵抗詞翻譯成帶符號的Int16。修剪後的強制主體不會改變先前的資料。可選尾部type6保留相同的規則；電阻指令不會從中讀取最大限制。
- 每次呼叫都會重新讀取本地資料。變數儲存快照；各個讀取可能會收到不同的伺服器更新。非零結果不會測試連線。零可以是一個值，也可以沒有資料。
- RegisterCharacterGetterAliases 新增了缺少的無參數函數和欄位的內聯名稱。現有的相容性分支讀取相同的橋接字段。名稱的大小寫並不重要；如果沒有被變數覆蓋，則再次讀取不帶括號的內在函數。

<a name="uo-physicalresist-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-physicalresist-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.PhysicalResist();
UO.Print("PhysicalResist: " + Convert.ToString(result));
```

<a name="uo-physicalresist-1列印已儲存的值---直接腳本"></a>
#### 1。列印已儲存的值 - 直接腳本

**參數與執行流程：**

- value 儲存一次呼叫的結果。 Convert.ToString 格式化日誌的數字。沒有任何爭論：你可以讀懂自己的個性。

```csharp
var value = UO.PhysicalResist();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="uo-physicalresist-2比較兩個圖像---腳本函數"></a>
#### 2。比較兩個圖像 - 腳本函數

**參數與執行流程：**

- 前後有UO.Wait(500)毫秒；差異可以是負數。可能會錯過臨時更新。暫停指的是範例，而不是延遲API。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PhysicalResist();
    await Delay(500);
    var after = UO.PhysicalResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-physicalresist-3完整的最小電阻測試功能-腳本類"></a>
#### 3。完整的最小電阻測試功能-腳本類

**參數與執行流程：**

- 最小值 =50 是要求的範例，而不是客戶端限制。 ResistanceAtLeast 拒絕遺失的玩家，讀取一個值並回傳 bool: true 或 false 如果值 >= 最小值。电阻本身不是bool。該函數的完整聲明如下。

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

        var value = UO.PhysicalResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-poison"></a>
## UO.Poison

[Українська](UO-Topic-character-Part-3#uo-poison) · [Русский](RU-UO-Topic-character-Part-3#uo-poison) · [English](EN-UO-Topic-character-Part-3#uo-poison) · [Deutsch](DE-UO-Topic-character-Part-3#uo-poison) · [Français](FR-UO-Topic-character-Part-3#uo-poison) · [Italiano](IT-UO-Topic-character-Part-3#uo-poison) · [Español](ES-UO-Topic-character-Part-3#uo-poison) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-poison) · [日本語](JA-UO-Topic-character-Part-3#uo-poison) · [한국어](KO-UO-Topic-character-Part-3#uo-poison)

<a name="uo-poison-c-簽章"></a>
### C# 簽章

```csharp
void UO.Poison();
void UO.Poison(object? arg0);
```

如有必要，對給定目標使用中毒技能。

<a name="uo-poison-參數"></a>
### 參數

- `target` - 可選的serial/目標別名。沒有參數 - 只有UseSkill（「中毒」）。帶參數 - UseSkillAtTarget（“中毒”，目標）。

<a name="uo-poison-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-poison-行為"></a>
### 行為

- 註冊的舊命令不是中毒抵抗或中毒狀態的吸氣劑。分支召喚技能並丟棄它1/0。
- 在有目標的形式中，UseSkillAtTarget檢查serial是否為正，在請求技能之前準備好目標；如果不接受該技能，則取消目標。不保證目標會被伺服器中毒。

<a name="uo-poison-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-poison-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.Poison");
UO.Poison();
```

<a name="uo-poison-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 如有必要，對給定目標使用中毒技能。

```csharp
UO.Poison();
```

<a name="uo-poison-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 註冊的舊命令不是中毒抵抗或中毒狀態的吸氣劑。分支召喚技能並丟棄它1/0。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.Poison("lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-poison-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 在有目標的形式中，UseSkillAtTarget檢查serial是否為正，在請求技能之前準備好目標；如果不接受該技能，則取消目標。不保證目標會被伺服器中毒。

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Poison(id);
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-poisonresist"></a>
## UO.PoisonResist

[Українська](UO-Topic-character-Part-3#uo-poisonresist) · [Русский](RU-UO-Topic-character-Part-3#uo-poisonresist) · [English](EN-UO-Topic-character-Part-3#uo-poisonresist) · [Deutsch](DE-UO-Topic-character-Part-3#uo-poisonresist) · [Français](FR-UO-Topic-character-Part-3#uo-poisonresist) · [Italiano](IT-UO-Topic-character-Part-3#uo-poisonresist) · [Español](ES-UO-Topic-character-Part-3#uo-poisonresist) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-poisonresist) · [日本語](JA-UO-Topic-character-Part-3#uo-poisonresist) · [한국어](KO-UO-Topic-character-Part-3#uo-poisonresist)

<a name="uo-poisonresist-c-簽章"></a>
### C# 簽章

```csharp
int UO.PoisonResist();
```

讀取目前角色的抗性場：毒。

<a name="uo-poisonresist-參數"></a>
### 參數

沒有參數。

<a name="uo-poisonresist-傳回值"></a>
### 傳回值

int 是簽章狀態值，客戶端模型中的 -32768..32767。負值被保留。 0可以是真正的抵抗，缺乏數據或失踪/被毀壞的玩家；對於未知選擇器，GetResist 還給出 0。這不是bool、ID、技能或阻力極限。 1表示一分，不是成功。

<a name="uo-poisonresist-行為"></a>
### 行為

- 此指令不帶參數。使用上面的確切簽名。
- 如果目前Player存在且尚未被銷毀，則在遊戲執行緒上讀取需要Player.PoisonResistance；否則0。設備不排序，獎金不重新計算，狀態不要求，並且沒有等待更新。存在的鬼魂不等於被摧毀的玩家。
- 元素場有擴展 CharacterStatus (0x11)、type >= 4。該命令本身不檢查伺服器紀元。沒有這些欄位的 Compact/old 狀態會離開先前的快取；新玩家原本是0。抗毒不是Poisoned標誌；這也不是抵抗法術的技能。
- CharacterStatus在更改名字、健康狀況和自身特徵之前檢查所需的身體，然後將每個抵抗詞翻譯成帶符號的Int16。修剪後的強制主體不會改變先前的資料。可選尾部type6保留相同的規則；電阻指令不會從中讀取最大限制。
- 每次呼叫都會重新讀取本地資料。變數儲存快照；各個讀取可能會收到不同的伺服器更新。非零結果不會測試連線。零可以是一個值，也可以沒有資料。
- RegisterCharacterGetterAliases 新增了缺少的無參數函數和欄位的內聯名稱。現有的相容性分支讀取相同的橋接字段。名稱的大小寫並不重要；如果沒有被變數覆蓋，則再次讀取不帶括號的內在函數。

<a name="uo-poisonresist-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-poisonresist-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.PoisonResist();
UO.Print("PoisonResist: " + Convert.ToString(result));
```

<a name="uo-poisonresist-1列印已儲存的值---直接腳本"></a>
#### 1。列印已儲存的值 - 直接腳本

**參數與執行流程：**

- value 儲存一次呼叫的結果。 Convert.ToString 格式化日誌的數字。沒有任何爭論：你可以讀懂自己的個性。

```csharp
var value = UO.PoisonResist();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="uo-poisonresist-2比較兩個圖像---腳本函數"></a>
#### 2。比較兩個圖像 - 腳本函數

**參數與執行流程：**

- 前後有UO.Wait(500)毫秒；差異可以是負數。可能會錯過臨時更新。暫停指的是範例，而不是延遲API。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PoisonResist();
    await Delay(500);
    var after = UO.PoisonResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-poisonresist-3完整的最小電阻測試功能-腳本類"></a>
#### 3。完整的最小電阻測試功能-腳本類

**參數與執行流程：**

- 最小值 =50 是要求的範例，而不是客戶端限制。 ResistanceAtLeast 拒絕遺失的玩家，讀取一個值並回傳 bool: true 或 false 如果值 >= 最小值。电阻本身不是bool。該函數的完整聲明如下。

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

        var value = UO.PoisonResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-poisoned"></a>
## UO.Poisoned

[Українська](UO-Topic-character-Part-3#uo-poisoned) · [Русский](RU-UO-Topic-character-Part-3#uo-poisoned) · [English](EN-UO-Topic-character-Part-3#uo-poisoned) · [Deutsch](DE-UO-Topic-character-Part-3#uo-poisoned) · [Français](FR-UO-Topic-character-Part-3#uo-poisoned) · [Italiano](IT-UO-Topic-character-Part-3#uo-poisoned) · [Español](ES-UO-Topic-character-Part-3#uo-poisoned) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-poisoned) · [日本語](JA-UO-Topic-character-Part-3#uo-poisoned) · [한국어](KO-UO-Topic-character-Part-3#uo-poisoned)

<a name="uo-poisoned-c-簽章"></a>
### C# 簽章

```csharp
int UO.Poisoned();
int UO.Poisoned(object? arg0);
```

檢查角色中毒情況。

<a name="uo-poisoned-參數"></a>
### 參數

- `id` — 所示形式的可選物件：serial 由數字/十六進位字串、self、lasttarget 或註冊名稱 AddObject。這不是type。没有争论，请阅读self。某些形式的未知文字會導致轉換錯誤；打電話前檢查名字。

<a name="uo-poisoned-傳回值"></a>
### 傳回值

數字標誌int：1（滿足條件），0（不滿足條件）。這是一個數字標誌：在 C# 中檢查結果 != 0 或結果 == 0。 int 與 true/false 和 if（結果）的直接比較是不允許的。 1 - mobile 有 IsPoisoned，0 沒有標誌或 mobile 缺失。中毒程度和剩餘時間不返回。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="uo-poisoned-行為"></a>
### 行為

- 讀取本機模型：不開啟目標、不要求狀態、不更改標誌、不發送資料包。即使在從字典中刪除條目之前，被破壞的物件也被視為遺失。
- 結果是單獨閱讀。从Exists到下一个挑战，世界可能会发生变化；多个查询不形成原子快照。
- 對於Poisoned/Flying，考慮協議版本：直到7.0.0.0，0x04位表示有毒； 7.0.0.0開頭表示飛行，毒藥單獨存放。航班不是根據Z計算的。

<a name="uo-poisoned-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-poisoned-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Poisoned();
UO.Print("Poisoned: " + Convert.ToString(result));
```

<a name="uo-poisoned-1檢查自己的狀態-直接腳本"></a>
#### 1。檢查自己的狀態-直接腳本

**參數與執行流程：**

- 空括號讀作self。 active 保存一次結果；true和 false定義了兩個分支。 Print 僅顯示範例訊息。

```csharp
var active = UO.Poisoned();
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

<a name="uo-poisoned-2選定的物件和完整功能readstate---腳本功能"></a>
#### 2。選定的物件和完整功能ReadState - 腳本功能

**參數與執行流程：**

- lasttarget – 先前選擇的物件。 Exists 檢查其存在。 obj是唯一參數ReadState；此函數不加修改地傳回指令的結果。它的定義包含在複製的程式碼中。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
    return UO.Poisoned(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-poisoned-3注意半秒的變化腳本類"></a>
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
        var before = UO.Poisoned();
        await Delay(500);
        var after = UO.Poisoned();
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

---

<a name="uo-race"></a>
## UO.Race

[Українська](UO-Topic-character-Part-3#uo-race) · [Русский](RU-UO-Topic-character-Part-3#uo-race) · [English](EN-UO-Topic-character-Part-3#uo-race) · [Deutsch](DE-UO-Topic-character-Part-3#uo-race) · [Français](FR-UO-Topic-character-Part-3#uo-race) · [Italiano](IT-UO-Topic-character-Part-3#uo-race) · [Español](ES-UO-Topic-character-Part-3#uo-race) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-race) · [日本語](JA-UO-Topic-character-Part-3#uo-race) · [한국어](KO-UO-Topic-character-Part-3#uo-race)

<a name="uo-race-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.Race();
```

從客戶端模型讀取角色的種族。

<a name="uo-race-參數"></a>
### 參數

沒有參數。

<a name="uo-race-傳回值"></a>
### 傳回值

int — 1=人類，2=精靈，3=石像鬼（依照客戶模型）。 0表示没有加载角色。它不是body/graphic，也不是serial。

<a name="uo-race-行為"></a>
### 行為

- 讀取已經接收到的本地資料。該請求不會開啟狀態，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。
- 這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

<a name="uo-race-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-race-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.Race();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-race-1顯示你的角色的目前值---直接腳本"></a>
#### 1。顯示你的角色的目前值 - 直接腳本

**參數與執行流程：**

- 不帶參數的呼叫指的是 self。角色的種族被儲存在值中。
- Convert.ToString 轉換要輸出的數字，不改變結果的意義。

```csharp
var value = UO.Race();
UO.Print("Race: " + Convert.ToString(value));
```

<a name="uo-race-2在應用程式驗證中使用值---腳本函數"></a>
#### 2。在應用程式驗證中使用值 - 腳本函數

**參數與執行流程：**

- 該值在沒有任何參數的情況下被讀取一次。角色的種族用於顯示的計算或條件。
- 數字閾值是腳本條件的範例，而不是新的客戶端限制。此欄位儲存上述伺服器單元和限制。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Race();
    if (Truth(value == 3))
    {
        UO.Print("Player race is gargoyle");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-race-3一秒看變化腳本類"></a>
#### 3。一秒看變化——腳本類

**參數與執行流程：**

- 兩個不帶參數的呼叫都會讀取它們的目前值。 UO.Wait(1000) 在兩次拍攝之間提供以毫秒為單位的暫停。
- 變化比較：性格種族。榜樣不會改變世界上的任何事情，也不會無止盡地等待。這一秒鐘內的事件可能會被錯過。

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
        var before = UO.Race();
        await Delay(1000);
        var after = UO.Race();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-removeearrings"></a>
## UO.RemoveEarrings

[Українська](UO-Topic-character-Part-3#uo-removeearrings) · [Русский](RU-UO-Topic-character-Part-3#uo-removeearrings) · [English](EN-UO-Topic-character-Part-3#uo-removeearrings) · [Deutsch](DE-UO-Topic-character-Part-3#uo-removeearrings) · [Français](FR-UO-Topic-character-Part-3#uo-removeearrings) · [Italiano](IT-UO-Topic-character-Part-3#uo-removeearrings) · [Español](ES-UO-Topic-character-Part-3#uo-removeearrings) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-removeearrings) · [日本語](JA-UO-Topic-character-Part-3#uo-removeearrings) · [한국어](KO-UO-Topic-character-Part-3#uo-removeearrings)

<a name="uo-removeearrings-c-簽章"></a>
### C# 簽章

```csharp
void UO.RemoveEarrings();
```

請求從 Ear 層移除一個項目。

<a name="uo-removeearrings-參數"></a>
### 參數

沒有參數。

<a name="uo-removeearrings-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-removeearrings-行為"></a>
### 行為

- ExecuteLegacyManualAlias 呼叫 Unequip(“Ear”)。 ConvertLayer 選擇數字層、橋。 Unequip請求轉移到背包。
- 舊指令內部 Unequip (1/0) 的結果被丟棄；撥打單獨的線路。如果沒有物品/背包，則請求可能不會被執行。呼叫後的ObjAtLayer檢查僅讀取本地狀態。

<a name="uo-removeearrings-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-removeearrings-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.RemoveEarrings");
UO.RemoveEarrings();
```

<a name="uo-removeearrings-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 請求從 Ear 層移除一個項目。

```csharp
UO.RemoveEarrings();
```

<a name="uo-removeearrings-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias 呼叫 Unequip(“Ear”)。 ConvertLayer 選擇數字層、橋。 Unequip請求轉移到背包。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Ear"));
    UO.RemoveEarrings();
    return null;
}
```

<a name="uo-removeearrings-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 舊指令內部 Unequip (1/0) 的結果被丟棄；撥打單獨的線路。如果沒有物品/背包，則請求可能不會被執行。呼叫後的ObjAtLayer檢查僅讀取本地狀態。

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
        UO.RemoveEarrings();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Ear"));
        return null;
    }
}
```

---

<a name="uo-removehat"></a>
## UO.RemoveHat

[Українська](UO-Topic-character-Part-3#uo-removehat) · [Русский](RU-UO-Topic-character-Part-3#uo-removehat) · [English](EN-UO-Topic-character-Part-3#uo-removehat) · [Deutsch](DE-UO-Topic-character-Part-3#uo-removehat) · [Français](FR-UO-Topic-character-Part-3#uo-removehat) · [Italiano](IT-UO-Topic-character-Part-3#uo-removehat) · [Español](ES-UO-Topic-character-Part-3#uo-removehat) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-removehat) · [日本語](JA-UO-Topic-character-Part-3#uo-removehat) · [한국어](KO-UO-Topic-character-Part-3#uo-removehat)

<a name="uo-removehat-c-簽章"></a>
### C# 簽章

```csharp
void UO.RemoveHat();
```

請求從 Hat 層移除項目。

<a name="uo-removehat-參數"></a>
### 參數

沒有參數。

<a name="uo-removehat-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-removehat-行為"></a>
### 行為

- ExecuteLegacyManualAlias 呼叫Unequip（「帽子」）。 ConvertLayer 選擇數字層、橋。 Unequip請求轉移到背包。
- 舊指令內部 Unequip (1/0) 的結果被丟棄；撥打單獨的線路。如果沒有物品/背包，則請求可能不會被執行。呼叫後的ObjAtLayer檢查僅讀取本地狀態。

<a name="uo-removehat-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-removehat-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.RemoveHat");
UO.RemoveHat();
```

<a name="uo-removehat-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 請求從 Hat 層移除項目。

```csharp
UO.RemoveHat();
```

<a name="uo-removehat-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias 呼叫Unequip（「帽子」）。 ConvertLayer 選擇數字層、橋。 Unequip請求轉移到背包。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Hat"));
    UO.RemoveHat();
    return null;
}
```

<a name="uo-removehat-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 舊指令內部 Unequip (1/0) 的結果被丟棄；撥打單獨的線路。如果沒有物品/背包，則請求可能不會被執行。呼叫後的ObjAtLayer檢查僅讀取本地狀態。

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
        UO.RemoveHat();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Hat"));
        return null;
    }
}
```

---

<a name="uo-removeneckless"></a>
## UO.RemoveNeckless

[Українська](UO-Topic-character-Part-3#uo-removeneckless) · [Русский](RU-UO-Topic-character-Part-3#uo-removeneckless) · [English](EN-UO-Topic-character-Part-3#uo-removeneckless) · [Deutsch](DE-UO-Topic-character-Part-3#uo-removeneckless) · [Français](FR-UO-Topic-character-Part-3#uo-removeneckless) · [Italiano](IT-UO-Topic-character-Part-3#uo-removeneckless) · [Español](ES-UO-Topic-character-Part-3#uo-removeneckless) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-removeneckless) · [日本語](JA-UO-Topic-character-Part-3#uo-removeneckless) · [한국어](KO-UO-Topic-character-Part-3#uo-removeneckless)

<a name="uo-removeneckless-c-簽章"></a>
### C# 簽章

```csharp
void UO.RemoveNeckless();
```

請求從 Neck 層移除一個項目。

<a name="uo-removeneckless-參數"></a>
### 參數

沒有參數。

<a name="uo-removeneckless-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-removeneckless-行為"></a>
### 行為

- ExecuteLegacyManualAlias 呼叫 Unequip(“Neck”)。 ConvertLayer 選擇數字層、橋。 Unequip請求轉移到背包。
- 舊指令內部 Unequip (1/0) 的結果被丟棄；撥打單獨的線路。如果沒有物品/背包，則請求可能不會被執行。呼叫後的ObjAtLayer檢查僅讀取本地狀態。

<a name="uo-removeneckless-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-removeneckless-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.RemoveNeckless");
UO.RemoveNeckless();
```

<a name="uo-removeneckless-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 請求從 Neck 層移除一個項目。

```csharp
UO.RemoveNeckless();
```

<a name="uo-removeneckless-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias 呼叫 Unequip(“Neck”)。 ConvertLayer 選擇數字層、橋。 Unequip請求轉移到背包。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Neck"));
    UO.RemoveNeckless();
    return null;
}
```

<a name="uo-removeneckless-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 舊指令內部 Unequip (1/0) 的結果被丟棄；撥打單獨的線路。如果沒有物品/背包，則請求可能不會被執行。呼叫後的ObjAtLayer檢查僅讀取本地狀態。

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
        UO.RemoveNeckless();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Neck"));
        return null;
    }
}
```

---

<a name="uo-removering"></a>
## UO.RemoveRing

[Українська](UO-Topic-character-Part-3#uo-removering) · [Русский](RU-UO-Topic-character-Part-3#uo-removering) · [English](EN-UO-Topic-character-Part-3#uo-removering) · [Deutsch](DE-UO-Topic-character-Part-3#uo-removering) · [Français](FR-UO-Topic-character-Part-3#uo-removering) · [Italiano](IT-UO-Topic-character-Part-3#uo-removering) · [Español](ES-UO-Topic-character-Part-3#uo-removering) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-removering) · [日本語](JA-UO-Topic-character-Part-3#uo-removering) · [한국어](KO-UO-Topic-character-Part-3#uo-removering)

<a name="uo-removering-c-簽章"></a>
### C# 簽章

```csharp
void UO.RemoveRing();
```

請求從 Ring 層移除一個項目。

<a name="uo-removering-參數"></a>
### 參數

沒有參數。

<a name="uo-removering-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-removering-行為"></a>
### 行為

- ExecuteLegacyManualAlias 呼叫Unequip（「響鈴」）。 ConvertLayer 選擇數字層、橋。 Unequip請求轉移到背包。
- 舊指令內部 Unequip (1/0) 的結果被丟棄；撥打單獨的線路。如果沒有物品/背包，則請求可能不會被執行。呼叫後的ObjAtLayer檢查僅讀取本地狀態。

<a name="uo-removering-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-removering-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.RemoveRing");
UO.RemoveRing();
```

<a name="uo-removering-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 請求從 Ring 層移除一個項目。

```csharp
UO.RemoveRing();
```

<a name="uo-removering-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias 呼叫Unequip（「響鈴」）。 ConvertLayer 選擇數字層、橋。 Unequip請求轉移到背包。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Ring"));
    UO.RemoveRing();
    return null;
}
```

<a name="uo-removering-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 舊指令內部 Unequip (1/0) 的結果被丟棄；撥打單獨的線路。如果沒有物品/背包，則請求可能不會被執行。呼叫後的ObjAtLayer檢查僅讀取本地狀態。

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
        UO.RemoveRing();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Ring"));
        return null;
    }
}
```

---

<a name="uo-requeststats"></a>
## UO.RequestStats

[Українська](UO-Topic-character-Part-3#uo-requeststats) · [Русский](RU-UO-Topic-character-Part-3#uo-requeststats) · [English](EN-UO-Topic-character-Part-3#uo-requeststats) · [Deutsch](DE-UO-Topic-character-Part-3#uo-requeststats) · [Français](FR-UO-Topic-character-Part-3#uo-requeststats) · [Italiano](IT-UO-Topic-character-Part-3#uo-requeststats) · [Español](ES-UO-Topic-character-Part-3#uo-requeststats) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-requeststats) · [日本語](JA-UO-Topic-character-Part-3#uo-requeststats) · [한국어](KO-UO-Topic-character-Part-3#uo-requeststats)

<a name="uo-requeststats-c-簽章"></a>
### C# 簽章

```csharp
void UO.RequestStats(object? arg0);
```

透過serial請求角色狀態。

<a name="uo-requeststats-參數"></a>
### 參數

- `id` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。
- `ObjID` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。
- `serialOrName` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。

<a name="uo-requeststats-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-requeststats-行為"></a>
### 行為

- RequestStats 呼叫RequestMobileStatus（_world，serial，true）。呼叫不會傳回特徵數組，也不會等待回應； GetHP/GetStr 接下來是讀取本地模型。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

<a name="uo-requeststats-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-requeststats-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.RequestStats");
UO.RequestStats(UO.GetSerial("lasttarget"));
```

<a name="uo-requeststats-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 透過serial請求角色狀態。

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestStats(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-requeststats-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- RequestStats 呼叫RequestMobileStatus（_world，serial，true）。呼叫不會傳回特徵數組，也不會等待回應； GetHP/GetStr 接下來是讀取本地模型。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.RequestStats(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-requeststats-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.RequestStats(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-resistcold"></a>
## UO.ResistCold

[Українська](UO-Topic-character-Part-3#uo-resistcold) · [Русский](RU-UO-Topic-character-Part-3#uo-resistcold) · [English](EN-UO-Topic-character-Part-3#uo-resistcold) · [Deutsch](DE-UO-Topic-character-Part-3#uo-resistcold) · [Français](FR-UO-Topic-character-Part-3#uo-resistcold) · [Italiano](IT-UO-Topic-character-Part-3#uo-resistcold) · [Español](ES-UO-Topic-character-Part-3#uo-resistcold) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-resistcold) · [日本語](JA-UO-Topic-character-Part-3#uo-resistcold) · [한국어](KO-UO-Topic-character-Part-3#uo-resistcold)

<a name="uo-resistcold-c-簽章"></a>
### C# 簽章

```csharp
int UO.ResistCold();
```

讀取目前角色的抵抗力場：冷。

<a name="uo-resistcold-參數"></a>
### 參數

沒有參數。

<a name="uo-resistcold-傳回值"></a>
### 傳回值

int 是簽章狀態值，客戶端模型中的 -32768..32767。負值被保留。 0可以是真正的抵抗，缺乏數據或失踪/被毀壞的玩家；對於未知選擇器，GetResist 還給出 0。這不是bool、ID、技能或阻力極限。 1表示一分，不是成功。

<a name="uo-resistcold-行為"></a>
### 行為

- 此指令不帶參數。使用上面的確切簽名。
- 如果目前Player存在且尚未被銷毀，則在遊戲執行緒上讀取需要Player.ColdResistance；否則0。設備不排序，獎金不重新計算，狀態不要求，並且沒有等待更新。存在的鬼魂不等於被摧毀的玩家。
- 元素場有擴展 CharacterStatus (0x11)、type >= 4。該命令本身不檢查伺服器紀元。沒有這些欄位的 Compact/old 狀態會離開先前的快取；新玩家原本是0。抗毒不是Poisoned標誌；這也不是抵抗法術的技能。
- CharacterStatus在更改名字、健康狀況和自身特徵之前檢查所需的身體，然後將每個抵抗詞翻譯成帶符號的Int16。修剪後的強制主體不會改變先前的資料。可選尾部type6保留相同的規則；電阻指令不會從中讀取最大限制。
- 每次呼叫都會重新讀取本地資料。變數儲存快照；各個讀取可能會收到不同的伺服器更新。非零結果不會測試連線。零可以是一個值，也可以沒有資料。
- RegisterCharacterGetterAliases 新增了缺少的無參數函數和欄位的內聯名稱。現有的相容性分支讀取相同的橋接字段。名稱的大小寫並不重要；如果沒有被變數覆蓋，則再次讀取不帶括號的內在函數。

<a name="uo-resistcold-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-resistcold-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.ResistCold();
UO.Print("ResistCold: " + Convert.ToString(result));
```

<a name="uo-resistcold-1列印已儲存的值---直接腳本"></a>
#### 1。列印已儲存的值 - 直接腳本

**參數與執行流程：**

- value 儲存一次呼叫的結果。 Convert.ToString 格式化日誌的數字。沒有任何爭論：你可以讀懂自己的個性。

```csharp
var value = UO.ResistCold();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="uo-resistcold-2比較兩個圖像---腳本函數"></a>
#### 2。比較兩個圖像 - 腳本函數

**參數與執行流程：**

- 前後有UO.Wait(500)毫秒；差異可以是負數。可能會錯過臨時更新。暫停指的是範例，而不是延遲API。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistCold();
    await Delay(500);
    var after = UO.ResistCold();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-resistcold-3完整的最小電阻測試功能-腳本類"></a>
#### 3。完整的最小電阻測試功能-腳本類

**參數與執行流程：**

- 最小值 =50 是要求的範例，而不是客戶端限制。 ResistanceAtLeast 拒絕遺失的玩家，讀取一個值並回傳 bool: true 或 false 如果值 >= 最小值。电阻本身不是bool。該函數的完整聲明如下。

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

        var value = UO.ResistCold();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-resistenergy"></a>
## UO.ResistEnergy

[Українська](UO-Topic-character-Part-3#uo-resistenergy) · [Русский](RU-UO-Topic-character-Part-3#uo-resistenergy) · [English](EN-UO-Topic-character-Part-3#uo-resistenergy) · [Deutsch](DE-UO-Topic-character-Part-3#uo-resistenergy) · [Français](FR-UO-Topic-character-Part-3#uo-resistenergy) · [Italiano](IT-UO-Topic-character-Part-3#uo-resistenergy) · [Español](ES-UO-Topic-character-Part-3#uo-resistenergy) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-resistenergy) · [日本語](JA-UO-Topic-character-Part-3#uo-resistenergy) · [한국어](KO-UO-Topic-character-Part-3#uo-resistenergy)

<a name="uo-resistenergy-c-簽章"></a>
### C# 簽章

```csharp
int UO.ResistEnergy();
```

讀取目前角色的阻力場：能量。

<a name="uo-resistenergy-參數"></a>
### 參數

沒有參數。

<a name="uo-resistenergy-傳回值"></a>
### 傳回值

int 是簽章狀態值，客戶端模型中的 -32768..32767。負值被保留。 0可以是真正的抵抗，缺乏數據或失踪/被毀壞的玩家；對於未知選擇器，GetResist 還給出 0。這不是bool、ID、技能或阻力極限。 1表示一分，不是成功。

<a name="uo-resistenergy-行為"></a>
### 行為

- 此指令不帶參數。使用上面的確切簽名。
- 如果目前Player存在且尚未被銷毀，則在遊戲執行緒上讀取需要Player.EnergyResistance；否則0。設備不排序，獎金不重新計算，狀態不要求，並且沒有等待更新。存在的鬼魂不等於被摧毀的玩家。
- 元素場有擴展 CharacterStatus (0x11)、type >= 4。該命令本身不檢查伺服器紀元。沒有這些欄位的 Compact/old 狀態會離開先前的快取；新玩家原本是0。抗毒不是Poisoned標誌；這也不是抵抗法術的技能。
- CharacterStatus在更改名字、健康狀況和自身特徵之前檢查所需的身體，然後將每個抵抗詞翻譯成帶符號的Int16。修剪後的強制主體不會改變先前的資料。可選尾部type6保留相同的規則；電阻指令不會從中讀取最大限制。
- 每次呼叫都會重新讀取本地資料。變數儲存快照；各個讀取可能會收到不同的伺服器更新。非零結果不會測試連線。零可以是一個值，也可以沒有資料。
- RegisterCharacterGetterAliases 新增了缺少的無參數函數和欄位的內聯名稱。現有的相容性分支讀取相同的橋接字段。名稱的大小寫並不重要；如果沒有被變數覆蓋，則再次讀取不帶括號的內在函數。

<a name="uo-resistenergy-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-resistenergy-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.ResistEnergy();
UO.Print("ResistEnergy: " + Convert.ToString(result));
```

<a name="uo-resistenergy-1列印已儲存的值---直接腳本"></a>
#### 1。列印已儲存的值 - 直接腳本

**參數與執行流程：**

- value 儲存一次呼叫的結果。 Convert.ToString 格式化日誌的數字。沒有任何爭論：你可以讀懂自己的個性。

```csharp
var value = UO.ResistEnergy();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="uo-resistenergy-2比較兩個圖像---腳本函數"></a>
#### 2。比較兩個圖像 - 腳本函數

**參數與執行流程：**

- 前後有UO.Wait(500)毫秒；差異可以是負數。可能會錯過臨時更新。暫停指的是範例，而不是延遲API。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistEnergy();
    await Delay(500);
    var after = UO.ResistEnergy();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-resistenergy-3完整的最小電阻測試功能-腳本類"></a>
#### 3。完整的最小電阻測試功能-腳本類

**參數與執行流程：**

- 最小值 =50 是要求的範例，而不是客戶端限制。 ResistanceAtLeast 拒絕遺失的玩家，讀取一個值並回傳 bool: true 或 false 如果值 >= 最小值。电阻本身不是bool。該函數的完整聲明如下。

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

        var value = UO.ResistEnergy();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-resistfire"></a>
## UO.ResistFire

[Українська](UO-Topic-character-Part-3#uo-resistfire) · [Русский](RU-UO-Topic-character-Part-3#uo-resistfire) · [English](EN-UO-Topic-character-Part-3#uo-resistfire) · [Deutsch](DE-UO-Topic-character-Part-3#uo-resistfire) · [Français](FR-UO-Topic-character-Part-3#uo-resistfire) · [Italiano](IT-UO-Topic-character-Part-3#uo-resistfire) · [Español](ES-UO-Topic-character-Part-3#uo-resistfire) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-resistfire) · [日本語](JA-UO-Topic-character-Part-3#uo-resistfire) · [한국어](KO-UO-Topic-character-Part-3#uo-resistfire)

<a name="uo-resistfire-c-簽章"></a>
### C# 簽章

```csharp
int UO.ResistFire();
```

讀取目前角色的抵抗力場：火。

<a name="uo-resistfire-參數"></a>
### 參數

沒有參數。

<a name="uo-resistfire-傳回值"></a>
### 傳回值

int 是簽章狀態值，客戶端模型中的 -32768..32767。負值被保留。 0可以是真正的抵抗，缺乏數據或失踪/被毀壞的玩家；對於未知選擇器，GetResist 還給出 0。這不是bool、ID、技能或阻力極限。 1表示一分，不是成功。

<a name="uo-resistfire-行為"></a>
### 行為

- 此指令不帶參數。使用上面的確切簽名。
- 如果目前Player存在且尚未被銷毀，則在遊戲執行緒上讀取需要Player.FireResistance；否則0。設備不排序，獎金不重新計算，狀態不要求，並且沒有等待更新。存在的鬼魂不等於被摧毀的玩家。
- 元素場有擴展 CharacterStatus (0x11)、type >= 4。該命令本身不檢查伺服器紀元。沒有這些欄位的 Compact/old 狀態會離開先前的快取；新玩家原本是0。抗毒不是Poisoned標誌；這也不是抵抗法術的技能。
- CharacterStatus在更改名字、健康狀況和自身特徵之前檢查所需的身體，然後將每個抵抗詞翻譯成帶符號的Int16。修剪後的強制主體不會改變先前的資料。可選尾部type6保留相同的規則；電阻指令不會從中讀取最大限制。
- 每次呼叫都會重新讀取本地資料。變數儲存快照；各個讀取可能會收到不同的伺服器更新。非零結果不會測試連線。零可以是一個值，也可以沒有資料。
- RegisterCharacterGetterAliases 新增了缺少的無參數函數和欄位的內聯名稱。現有的相容性分支讀取相同的橋接字段。名稱的大小寫並不重要；如果沒有被變數覆蓋，則再次讀取不帶括號的內在函數。

<a name="uo-resistfire-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-resistfire-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.ResistFire();
UO.Print("ResistFire: " + Convert.ToString(result));
```

<a name="uo-resistfire-1列印已儲存的值---直接腳本"></a>
#### 1。列印已儲存的值 - 直接腳本

**參數與執行流程：**

- value 儲存一次呼叫的結果。 Convert.ToString 格式化日誌的數字。沒有任何爭論：你可以讀懂自己的個性。

```csharp
var value = UO.ResistFire();
UO.Print("FireResistance: " + Convert.ToString(value));
```

<a name="uo-resistfire-2比較兩個圖像---腳本函數"></a>
#### 2。比較兩個圖像 - 腳本函數

**參數與執行流程：**

- 前後有UO.Wait(500)毫秒；差異可以是負數。可能會錯過臨時更新。暫停指的是範例，而不是延遲API。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistFire();
    await Delay(500);
    var after = UO.ResistFire();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-resistfire-3完整的最小電阻測試功能-腳本類"></a>
#### 3。完整的最小電阻測試功能-腳本類

**參數與執行流程：**

- 最小值 =50 是要求的範例，而不是客戶端限制。 ResistanceAtLeast 拒絕遺失的玩家，讀取一個值並回傳 bool: true 或 false 如果值 >= 最小值。电阻本身不是bool。該函數的完整聲明如下。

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

        var value = UO.ResistFire();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-resistphysical"></a>
## UO.ResistPhysical

[Українська](UO-Topic-character-Part-3#uo-resistphysical) · [Русский](RU-UO-Topic-character-Part-3#uo-resistphysical) · [English](EN-UO-Topic-character-Part-3#uo-resistphysical) · [Deutsch](DE-UO-Topic-character-Part-3#uo-resistphysical) · [Français](FR-UO-Topic-character-Part-3#uo-resistphysical) · [Italiano](IT-UO-Topic-character-Part-3#uo-resistphysical) · [Español](ES-UO-Topic-character-Part-3#uo-resistphysical) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-resistphysical) · [日本語](JA-UO-Topic-character-Part-3#uo-resistphysical) · [한국어](KO-UO-Topic-character-Part-3#uo-resistphysical)

<a name="uo-resistphysical-c-簽章"></a>
### C# 簽章

```csharp
int UO.ResistPhysical();
```

讀取目前角色的抵抗力場：物理護甲/抵抗力。

<a name="uo-resistphysical-參數"></a>
### 參數

沒有參數。

<a name="uo-resistphysical-傳回值"></a>
### 傳回值

int 是簽章狀態值，客戶端模型中的 -32768..32767。負值被保留。 0可以是真正的抵抗，缺乏數據或失踪/被毀壞的玩家；對於未知選擇器，GetResist 還給出 0。這不是bool、ID、技能或阻力極限。 1表示一分，不是成功。

<a name="uo-resistphysical-行為"></a>
### 行為

- 此指令不帶參數。使用上面的確切簽名。
- 如果目前Player存在且尚未被銷毀，則在遊戲執行緒上讀取需要Player.PhysicalResistance；否則0。設備不排序，獎金不重新計算，狀態不要求，並且沒有等待更新。存在的鬼魂不等於被摧毀的玩家。
- PhysicalResistance - 伺服器護甲/狀態列：經典伺服器可以傳送護甲等級，有抗性的規則可以傳送物理抗性。 API 不會從一種轉換為另一種，也不會計算傷害減免的百分比。 Armor 和實體別名讀取相同的欄位。
- CharacterStatus在更改名字、健康狀況和自身特徵之前檢查所需的身體，然後將每個抵抗詞翻譯成帶符號的Int16。修剪後的強制主體不會改變先前的資料。可選尾部type6保留相同的規則；電阻指令不會從中讀取最大限制。
- 每次呼叫都會重新讀取本地資料。變數儲存快照；各個讀取可能會收到不同的伺服器更新。非零結果不會測試連線。零可以是一個值，也可以沒有資料。
- RegisterCharacterGetterAliases 新增了缺少的無參數函數和欄位的內聯名稱。現有的相容性分支讀取相同的橋接字段。名稱的大小寫並不重要；如果沒有被變數覆蓋，則再次讀取不帶括號的內在函數。

<a name="uo-resistphysical-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-resistphysical-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.ResistPhysical();
UO.Print("ResistPhysical: " + Convert.ToString(result));
```

<a name="uo-resistphysical-1列印已儲存的值---直接腳本"></a>
#### 1。列印已儲存的值 - 直接腳本

**參數與執行流程：**

- value 儲存一次呼叫的結果。 Convert.ToString 格式化日誌的數字。沒有任何爭論：你可以讀懂自己的個性。

```csharp
var value = UO.ResistPhysical();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="uo-resistphysical-2比較兩個圖像---腳本函數"></a>
#### 2。比較兩個圖像 - 腳本函數

**參數與執行流程：**

- 前後有UO.Wait(500)毫秒；差異可以是負數。可能會錯過臨時更新。暫停指的是範例，而不是延遲API。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistPhysical();
    await Delay(500);
    var after = UO.ResistPhysical();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-resistphysical-3完整的最小電阻測試功能-腳本類"></a>
#### 3。完整的最小電阻測試功能-腳本類

**參數與執行流程：**

- 最小值 =50 是要求的範例，而不是客戶端限制。 ResistanceAtLeast 拒絕遺失的玩家，讀取一個值並回傳 bool: true 或 false 如果值 >= 最小值。电阻本身不是bool。該函數的完整聲明如下。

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

        var value = UO.ResistPhysical();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
