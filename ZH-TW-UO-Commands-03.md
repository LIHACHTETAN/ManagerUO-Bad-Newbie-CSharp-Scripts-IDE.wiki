# UO 指令 3

<a name="entry-api-uo-casttoobject"></a>

[Українська](UO-Commands-03#entry-api-uo-casttoobject) · [Русский](RU-UO-Commands-03#entry-api-uo-casttoobject) · [English](EN-UO-Commands-03#entry-api-uo-casttoobject) · [Deutsch](DE-UO-Commands-03#entry-api-uo-casttoobject) · [Français](FR-UO-Commands-03#entry-api-uo-casttoobject) · [Italiano](IT-UO-Commands-03#entry-api-uo-casttoobject) · [Español](ES-UO-Commands-03#entry-api-uo-casttoobject) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-casttoobject) · [日本語](JA-UO-Commands-03#entry-api-uo-casttoobject) · [한국어](KO-UO-Commands-03#entry-api-uo-casttoobject)

<a name="entry-api-uo-casttoobject-uocasttoobject"></a>
## UO.CastToObject

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-casttoobject-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.CastToObject(object? spellName, object? objID);
```

放置一個等待的物體目標並按名稱或數字ID發送咒語。

<a name="entry-api-uo-casttoobject-參數"></a>
### 參數

- `spellName` - string 帶有咒語名稱，包括下劃線而不是空格，或數字 ID 表示橋接。 Cast。
- `objID` — 物件的序號或支援的 self/backpack/lasttarget/saved 物件名稱；數字字串和 0x 字串由執行時間解析。

<a name="entry-api-uo-casttoobject-傳回值"></a>
### 傳回值

int/boolean result 1 — 用戶端接受了 Cast 請求； 0 — 請求被拒絕。伺服器未確認該咒語是否成功。

<a name="entry-api-uo-casttoobject-行為"></a>
### 行為

- 字串形式經過CastAtTarget；數字形式先放WaitTargetObject，然後橋接.Cast。如果Cast失敗，則取消待處理的目標。接受後，ticksSpell 就會更新。
- 橋拒絕非正spellId、無連接和死字符。計時器標記發送，而不是發送結束；對物件的影響結果取決於伺服器。

<a name="entry-api-uo-casttoobject-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-casttoobject-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.CastToObject("Heal", "self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-casttoobject-1善待自己---直接腳本"></a>
#### 1。善待自己 - 直接腳本

**參數與執行流程：**

- Heal 使 self 成為下一個伺服器遊標的目標。

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```

<a name="entry-api-uo-casttoobject-2數字-id---腳本函數"></a>
#### 2。數字 ID - 腳本函數

**參數與執行流程：**

- 數位形式將 ID 4傳遞給客戶端；1表示發送請求。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var accepted = UO.CastToObject(4, UO.Self());
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

<a name="entry-api-uo-casttoobject-3檢查選定的物件---腳本類"></a>
#### 3。檢查選定的物件 - 腳本類

**參數與執行流程：**

- 本地存在檢查有助於避免使用丟失的lasttarget。

<a name="entry-api-uo-casttoobject-咒語咒語"></a>
### 咒語/咒語

[法術/法術](ZH-TW-Spell-Catalog)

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
        var target = UO.LastTarget();
        if (Truth(UO.Exists(target)))
        {
            var accepted = UO.CastToObject("Greater Heal", target);
            UO.Print(Convert.ToString(accepted));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-casttoobject-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-casttoobject-uocasttoobjectspellname-objid--uocasttoobjectanyany"></a>
#### `UO.CastToObject(spellName, objID)` — `UO.CastToObject(Any,Any)`

**參數:** `spellName` (Any), `objID` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-D#helper-dead15661a0b61b8).
- [`InjectionScript.Runtime.InjectionApiUO.CastAtTarget`](ZH-TW-Runtime-Helpers-3#helper-3355be612a124ba3): `CastAtTarget(arguments[0], arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ZH-TW-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Cast`](ZH-TW-Runtime-Helpers-3#helper-3ca1db594292222e): `bridge.Cast(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](ZH-TW-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`](ZH-TW-Runtime-Helpers-9#helper-9022a5fcc749b807): `bridge.CancelTarget()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "casttoobject":

                    if (arguments[0].Kind == InjectionValueKind.String)

                        return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;



                    WaitTargetObject(Arg(1));

                    int castAccepted = bridge.Cast(Arg(0));

                    if (castAccepted != 0)

                    {

                        ticksSpell = Timer();

                        return InjectionValue.True;

                    }



                    bridge.CancelTarget();

                    return InjectionValue.False;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-changejournallength"></a>

[Українська](UO-Commands-03#entry-api-uo-changejournallength) · [Русский](RU-UO-Commands-03#entry-api-uo-changejournallength) · [English](EN-UO-Commands-03#entry-api-uo-changejournallength) · [Deutsch](DE-UO-Commands-03#entry-api-uo-changejournallength) · [Français](FR-UO-Commands-03#entry-api-uo-changejournallength) · [Italiano](IT-UO-Commands-03#entry-api-uo-changejournallength) · [Español](ES-UO-Commands-03#entry-api-uo-changejournallength) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-changejournallength) · [日本語](JA-UO-Commands-03#entry-api-uo-changejournallength) · [한국어](KO-UO-Commands-03#entry-api-uo-changejournallength)

<a name="entry-api-uo-changejournallength-uochangejournallength"></a>
## UO.ChangeJournalLength

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-changejournallength-c-簽章"></a>
### C# 簽章

```csharp
void UO.ChangeJournalLength(object? newLength);
```

變更保留的客戶端日誌歷史記錄限制。

<a name="entry-api-uo-changejournallength-參數"></a>
### 參數

- `newLength` — 要轉換為 int 的記錄數。運轉時間限制低於1； JournalManager 受上述常數限制。 MAX_JOURNAL_HISTORY_COUNT。

<a name="entry-api-uo-changejournallength-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="entry-api-uo-changejournallength-行為"></a>
### 行為

- 保存狀態。 JournalLength，然後呼叫SetJournalLength。 JournalManager 通过将最旧的条目删除到新的限制来减少现有历史记录。過濾條目和日誌顯示是獨立的機制。

<a name="entry-api-uo-changejournallength-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-changejournallength-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ChangeJournalLength");
UO.ChangeJournalLength(100);
```

<a name="entry-api-uo-changejournallength-1-100記錄歷史---直接腳本"></a>
#### 1。 100記錄歷史 - 直接腳本

**參數與執行流程：**

- 新的限制限制了保存的記錄數量。

```csharp
UO.ChangeJournalLength(100);
```

<a name="entry-api-uo-changejournallength-2極簡歷史---腳本函數"></a>
#### 2。極簡歷史 - 腳本函數

**參數與執行流程：**

- 當限制減少時，舊條目將被刪除。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ChangeJournalLength(1);
    return null;
}
```

<a name="entry-api-uo-changejournallength-3空輸入---腳本類"></a>
#### 3。空輸入 - 腳本類

**參數與執行流程：**

- 零被歸一化為1，而不是清除日誌。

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
        UO.ChangeJournalLength(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-changejournallength-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-changejournallength-uochangejournallengthnewlength--uochangejournallengthany"></a>
#### `UO.ChangeJournalLength(newLength)` — `UO.ChangeJournalLength(Any)`

**參數:** `newLength` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-F#helper-fe4fd1249a6c11f9).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, 100)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLength`](ZH-TW-Runtime-Helpers-3#helper-3faa5230498c7973): `bridge.SetJournalLength(state.JournalLength)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "changejournallength": state.JournalLength = Math.Max(1, Arg(0, 100)); bridge.SetJournalLength(state.JournalLength); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-changeprofile"></a>

[Українська](UO-Commands-03#entry-api-uo-changeprofile) · [Русский](RU-UO-Commands-03#entry-api-uo-changeprofile) · [English](EN-UO-Commands-03#entry-api-uo-changeprofile) · [Deutsch](DE-UO-Commands-03#entry-api-uo-changeprofile) · [Français](FR-UO-Commands-03#entry-api-uo-changeprofile) · [Italiano](IT-UO-Commands-03#entry-api-uo-changeprofile) · [Español](ES-UO-Commands-03#entry-api-uo-changeprofile) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-changeprofile) · [日本語](JA-UO-Commands-03#entry-api-uo-changeprofile) · [한국어](KO-UO-Commands-03#entry-api-uo-changeprofile)

<a name="entry-api-uo-changeprofile-uochangeprofile"></a>
## UO.ChangeProfile

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-changeprofile-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.ChangeProfile(object? name);
```

會話斷開連線時變更下一個自客戶端連線的選定設定檔。

<a name="entry-api-uo-changeprofile-參數"></a>
### 參數

- `name` — 由TryResolveProfileCharacter為所選分片解析的已儲存設定檔/角色名稱。空/未知名稱給出 -4。

<a name="entry-api-uo-changeprofile-傳回值"></a>
### 傳回值

int: 0 — 選擇已準備好； -2 — 經理會話或連接/遊戲世界處於活動狀態； -3 — 執行多個腳本； -4 - 不允許設定檔名稱/分片。

<a name="entry-api-uo-changeprofile-行為"></a>
### 行為

- ChangeProfile 傳遞空碎片/字元； ExtChangeProfile 允許明確分片和字元。在管理器會話中，您需要在 ClassicUO Manager 中選擇另一個會話 - 正在執行的會話會儲存其設定檔。
- 如果成功，請儲存並卸載目前設定文件，更改LastServerName，儲存設定並指派下一個字元。連線本身不會啟動； Connect 是單獨呼叫的。

<a name="entry-api-uo-changeprofile-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-changeprofile-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.ChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-changeprofile-1檢查故障碼-直接腳本"></a>
#### 1。檢查故障碼-直接腳本

**參數與執行流程：**

- 使用實際儲存的設定檔名稱；負代碼描述失敗。

```csharp
var status = UO.ChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="entry-api-uo-changeprofile-2空名稱---腳本函數"></a>
#### 2。空名稱 - 腳本函數

**參數與執行流程：**

- 沒有其他違規的禁用獨立客戶端將返回 -4 作為空名稱。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.ChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="entry-api-uo-changeprofile-3選擇成功後連線-腳本類"></a>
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
        var status = UO.ChangeProfile("ExampleProfile");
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
<a name="entry-api-uo-changeprofile-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-changeprofile-uochangeprofilename--uochangeprofileany"></a>
#### `UO.ChangeProfile(name)` — `UO.ChangeProfile(Any)`

**參數:** `name` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-4#helper-48e2e9ffdaced83c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](ZH-TW-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "changeprofile":

                    return new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-charname"></a>

[Українська](UO-Commands-03#entry-api-uo-charname) · [Русский](RU-UO-Commands-03#entry-api-uo-charname) · [English](EN-UO-Commands-03#entry-api-uo-charname) · [Deutsch](DE-UO-Commands-03#entry-api-uo-charname) · [Français](FR-UO-Commands-03#entry-api-uo-charname) · [Italiano](IT-UO-Commands-03#entry-api-uo-charname) · [Español](ES-UO-Commands-03#entry-api-uo-charname) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-charname) · [日本語](JA-UO-Commands-03#entry-api-uo-charname) · [한국어](KO-UO-Commands-03#entry-api-uo-charname)

<a name="entry-api-uo-charname-uocharname"></a>
## UO.CharName

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-charname-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.CharName();
```

讀出角色的名字。

<a name="entry-api-uo-charname-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-charname-傳回值"></a>
### 傳回值

string 是客戶已知的名稱。空字串意味著空/未知值或沒有物件。這不是 serial 或設定檔路徑。遊戲名稱/標題未依語言IDE翻譯。

<a name="entry-api-uo-charname-行為"></a>
### 行為

- 讀取已經接收到的本地資料。該請求不會開啟狀態，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。
- C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-charname-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-charname-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.CharName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-charname-1登入後顯示文字---直接腳本"></a>
#### 1。登入後顯示文字 - 直接腳本

**參數與執行流程：**

- 沒有參數：讀取 self。
- 空字串被明確處理；這不是文字“0”。

```csharp
var text = UO.CharName();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-charname-2新增文字到日誌訊息---腳本功能"></a>
#### 2。新增文字到日誌訊息 - 腳本功能

**參數與執行流程：**

- 您的字元被讀取，值被儲存為一行。
- + 運算子連接字串；此結果不需要 Convert.ToString。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.CharName();
    UO.Print("Player имя: " + text);
    return null;
}
```

<a name="entry-api-uo-charname-3比較兩個快照---場景類"></a>
#### 3。比較兩個快照 - 場景類

**參數與執行流程：**

- 這兩個稱呼都指的是 self；UO.Wait 設定暫停1000 毫秒。
- 這種差異可能意味著更新資料或離開世界。此範例不會變更名稱或標題。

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
        var previous = UO.CharName();
        await Delay(1000);
        var current = UO.CharName();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-charname-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-charname-uocharname--uocharname"></a>
#### `UO.CharName()` — `UO.CharName()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-B#helper-b325dfd5b1521cd1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ZH-TW-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getname":

                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-charprint"></a>

[Українська](UO-Commands-03#entry-api-uo-charprint) · [Русский](RU-UO-Commands-03#entry-api-uo-charprint) · [English](EN-UO-Commands-03#entry-api-uo-charprint) · [Deutsch](DE-UO-Commands-03#entry-api-uo-charprint) · [Français](FR-UO-Commands-03#entry-api-uo-charprint) · [Italiano](IT-UO-Commands-03#entry-api-uo-charprint) · [Español](ES-UO-Commands-03#entry-api-uo-charprint) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-charprint) · [日本語](JA-UO-Commands-03#entry-api-uo-charprint) · [한국어](KO-UO-Commands-03#entry-api-uo-charprint)

<a name="entry-api-uo-charprint-uocharprint"></a>
## UO.CharPrint

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-charprint-c-簽章"></a>
### C# 簽章

```csharp
void UO.CharPrint(object? color, object? msg);
void UO.CharPrint(object? id, object? color, object? msg);
```

在載入的物件上方建立只有您可見的銘文：例如，所選目標的標記或角色上方的警告。這不是角色的講話或遊戲視窗底部的消息。

<a name="entry-api-uo-charprint-參數"></a>
### 參數

- `id` 是物件的序列，而不是 graphic/type 或座標。三參數形式的UO.CharPrint還可以理解self、lasttarget和儲存的物件名稱。對於UO.ClientPrintEx中的SenderID，請使用數字，例如UO.Hex2Int(UO.GetSerial("self")）；字串別名不會被解析為物件。
- `color` 是UO hue，而不是RGB。取該數字的最低有效16位； 0x0044就是一個例子。 -1 變成 0xFFFF 而不是「任何顏色」的意思。這裡沒有使用顏色ConColor。

<a name="entry-api-uo-charprint-傳回值"></a>
### 傳回值

對返回類型為`void`的方法的呼叫被編寫為獨立語句C#；無法分配或檢查結果。完成聲明並不構成遊戲伺服器的確認。

<a name="entry-api-uo-charprint-行為"></a>
### 行為

- 該物件必須存在於載入的世界中且不能被刪除；不會繪製空白文字或遺失的目標。該命令不會從伺服器下載物件。伺服器和其他玩家不會收到此訊息。沒有遊戲窗口，世界上就看不到銘文；它不能取代管理器的系統日誌。
- UO.CharPrint(color, msg) 選擇他的角色。 UO.CharPrint(id, color, msg) 選擇指定物件。兩種形式都使用字體3。 UO.ClientPrintEx 需要按 SenderID、Color、Font、Text 順序排列的所有四個參數。
- 字體編號是 UO，而不是磅值或 Windows 字體名稱。數量限制在0..255範圍內；特定字體的可用性取決於遊戲檔案。在範例中，3 是普通字體編號。
- GetSerial 傳回十六進位字串。 Hex2Int 將其轉換為 int，然後與數字0 進行比較；字串「0x00000000」不能被檢查為數字0。
- [UO.Print](ZH-TW-UO-Commands-18#entry-api-uo-print) · [UO.CharPrint](ZH-TW-UO-Commands-03#entry-api-uo-charprint) · [UO.ClientPrintEx](ZH-TW-UO-Commands-03#entry-api-uo-clientprintex) · [UO.AddToSystemJournalEx](ZH-TW-UO-Commands-01#entry-api-uo-addtosystemjournalex)

<a name="entry-api-uo-charprint-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-charprint-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.CharPrint");
UO.CharPrint(0x0044, "Ready");
```

<a name="entry-api-uo-charprint-1-uocharprint---1---直接脚本"></a>
#### 1。 UO.CharPrint - 1 - 直接脚本

**參數與執行流程：**

- 第一種形式 CharPrint 將 Ready 置於其字元上方。 ClientPrintEx透過UO.Hex2Int(UO.GetSerial("self")接收它serial）並明確地將字體傳遞給3。銘文不包含任何遊戲模式。
- GetSerial 傳回十六進位字串。 Hex2Int 將其轉換為 int，然後與數字0 進行比較；字串「0x00000000」不能被檢查為數字0。

```csharp
UO.CharPrint(0x0044, "Ready");
```

<a name="entry-api-uo-charprint-2-uocharprint--2--腳本函數"></a>
#### 2。 UO.CharPrint — 2 — 腳本函數

**參數與執行流程：**

- 目標 — 最後一個目標的serial。零意味著在此範例中沒有要標記的人。選定目標 - 僅本機簽章：目標未受到攻擊且活動伺服器目標未填入。
- GetSerial 傳回十六進位字串。 Hex2Int 將其轉換為 int，然後與數字0 進行比較；字串「0x00000000」不能被檢查為數字0。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.CharPrint(target, 0x0044, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-charprint-3-uocharprint---3---場景類"></a>
#### 3。 UO.CharPrint - 3 - 場景類

**參數與執行流程：**

- ShowWeightWarning 在下面完整聲明。她將重量與已知的正極限進行比較，只有在超載時才重寫她的角色；不會扔掉任何東西。轉換。 ToString 將權重轉換為文字。
- GetSerial 傳回十六進位字串。 Hex2Int 將其轉換為 int，然後與數字0 進行比較；字串「0x00000000」不能被檢查為數字0。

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
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.CharPrint(UO.Hex2Int(UO.GetSerial("self")), 0x0044, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-charprint-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-charprint-uocharprintcolor-msg--uocharprintintegerstring"></a>
#### `UO.CharPrint(color, msg)` — `UO.CharPrint(Integer,String)`

**參數:** `color` (Integer/String), `msg` (String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](ZH-TW-Runtime-Helpers-4#helper-4166d51365284e2d).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](ZH-TW-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, color, msg)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int color, string msg) => CharPrint(bridge.Self, color, msg);
```

<a name="entry-api-uo-charprint-uocharprintcolor-msg--uocharprintstringstring"></a>
#### `UO.CharPrint(color, msg)` — `UO.CharPrint(String,String)`

**參數:** `color` (Integer/String), `msg` (String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](ZH-TW-Runtime-Helpers-E#helper-e6466a2cd818449b).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](ZH-TW-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, NumberConversions.ToInt(color), msg)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void CharPrint(string color, string msg) => CharPrint(bridge.Self, NumberConversions.ToInt(color), msg);
```

<a name="entry-api-uo-charprint-uocharprintid-color-msg--uocharprintanyanyany"></a>
#### `UO.CharPrint(id, color, msg)` — `UO.CharPrint(Any,Any,Any)`

**參數:** `id` (Any/Integer), `color` (Any/Integer), `msg` (Any/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](ZH-TW-Runtime-Helpers-2#helper-23b284b581d4eff4).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](ZH-TW-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void CharPrint(InjectionValue id, InjectionValue color, InjectionValue msg) 

            => CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg);
```

<a name="entry-api-uo-charprint-uocharprintid-color-msg--uocharprintintegerintegerstring"></a>
#### `UO.CharPrint(id, color, msg)` — `UO.CharPrint(Integer,Integer,String)`

**參數:** `id` (Any/Integer), `color` (Any/Integer), `msg` (Any/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](ZH-TW-Runtime-Helpers-C#helper-c6b2d2eeab816add).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrint`](ZH-TW-Runtime-Helpers-C#helper-cc35463a1ff678fd): `bridge.CharPrint(id, color, msg)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int id, int color, string msg) => bridge.CharPrint(id, color, msg);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-chartitle"></a>

[Українська](UO-Commands-03#entry-api-uo-chartitle) · [Русский](RU-UO-Commands-03#entry-api-uo-chartitle) · [English](EN-UO-Commands-03#entry-api-uo-chartitle) · [Deutsch](DE-UO-Commands-03#entry-api-uo-chartitle) · [Français](FR-UO-Commands-03#entry-api-uo-chartitle) · [Italiano](IT-UO-Commands-03#entry-api-uo-chartitle) · [Español](ES-UO-Commands-03#entry-api-uo-chartitle) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-chartitle) · [日本語](JA-UO-Commands-03#entry-api-uo-chartitle) · [한국어](KO-UO-Commands-03#entry-api-uo-chartitle)

<a name="entry-api-uo-chartitle-uochartitle"></a>
## UO.CharTitle

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-chartitle-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.CharTitle();
```

讀出角色的標題。

<a name="entry-api-uo-chartitle-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-chartitle-傳回值"></a>
### 傳回值

string 是客戶已知的標題。空字串意味著空/未知值或沒有物件。這不是 serial 或設定檔路徑。遊戲名稱/標題未依語言IDE翻譯。

<a name="entry-api-uo-chartitle-行為"></a>
### 行為

- 讀取已經接收到的本地資料。該請求不會開啟狀態，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。
- C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-chartitle-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-chartitle-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.CharTitle();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-chartitle-1登入後顯示文字---直接腳本"></a>
#### 1。登入後顯示文字 - 直接腳本

**參數與執行流程：**

- 沒有參數：讀取 self。
- 空字串被明確處理；這不是文字“0”。

```csharp
var text = UO.CharTitle();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-chartitle-2新增文字到日誌訊息---腳本功能"></a>
#### 2。新增文字到日誌訊息 - 腳本功能

**參數與執行流程：**

- 您的字元被讀取，值被儲存為一行。
- + 運算子連接字串；此結果不需要 Convert.ToString。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.CharTitle();
    UO.Print("Player титул: " + text);
    return null;
}
```

<a name="entry-api-uo-chartitle-3比較兩個快照---場景類"></a>
#### 3。比較兩個快照 - 場景類

**參數與執行流程：**

- 這兩個稱呼都指的是 self；UO.Wait 設定暫停1000 毫秒。
- 這種差異可能意味著更新資料或離開世界。此範例不會變更名稱或標題。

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
        var previous = UO.CharTitle();
        await Delay(1000);
        var current = UO.CharTitle();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-chartitle-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-chartitle-uochartitle--uochartitle"></a>
#### `UO.CharTitle()` — `UO.CharTitle()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-A#helper-abdb35ebecf059ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`](ZH-TW-Runtime-Helpers-A#helper-a99463f681371ae4): `bridge.CharacterTitle`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "chartitle": return new InjectionValue(bridge.CharacterTitle);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-charactertitle"></a>

[Українська](UO-Commands-03#entry-api-uo-charactertitle) · [Русский](RU-UO-Commands-04#entry-api-uo-charactertitle) · [English](EN-UO-Commands-03#entry-api-uo-charactertitle) · [Deutsch](DE-UO-Commands-03#entry-api-uo-charactertitle) · [Français](FR-UO-Commands-03#entry-api-uo-charactertitle) · [Italiano](IT-UO-Commands-03#entry-api-uo-charactertitle) · [Español](ES-UO-Commands-03#entry-api-uo-charactertitle) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-charactertitle) · [日本語](JA-UO-Commands-03#entry-api-uo-charactertitle) · [한국어](KO-UO-Commands-03#entry-api-uo-charactertitle)

<a name="entry-api-uo-charactertitle-uocharactertitle"></a>
## UO.CharacterTitle

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-charactertitle-c-簽章"></a>
### C# 簽章

```csharp
string UO.CharacterTitle();
```

讀出角色的標題。

<a name="entry-api-uo-charactertitle-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-charactertitle-傳回值"></a>
### 傳回值

string 是客戶已知的標題。空字串意味著空/未知值或沒有物件。這不是 serial 或設定檔路徑。遊戲名稱/標題未依語言IDE翻譯。

<a name="entry-api-uo-charactertitle-行為"></a>
### 行為

- 讀取已經接收到的本地資料。該請求不會開啟狀態，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。
- C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-charactertitle-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-charactertitle-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.CharacterTitle();
UO.Print("CharacterTitle: " + Convert.ToString(result));
```

<a name="entry-api-uo-charactertitle-1登入後顯示文字---直接腳本"></a>
#### 1。登入後顯示文字 - 直接腳本

**參數與執行流程：**

- 沒有參數：讀取 self。
- 空字串被明確處理；這不是文字“0”。

```csharp
var text = UO.CharacterTitle();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-charactertitle-2新增文字到日誌訊息---腳本功能"></a>
#### 2。新增文字到日誌訊息 - 腳本功能

**參數與執行流程：**

- 您的字元被讀取，值被儲存為一行。
- + 運算子連接字串；此結果不需要 Convert.ToString。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.CharacterTitle();
    UO.Print("Player титул: " + text);
    return null;
}
```

<a name="entry-api-uo-charactertitle-3比較兩個快照---場景類"></a>
#### 3。比較兩個快照 - 場景類

**參數與執行流程：**

- 這兩個稱呼都指的是 self；UO.Wait 設定暫停1000 毫秒。
- 這種差異可能意味著更新資料或離開世界。此範例不會變更名稱或標題。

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
        var previous = UO.CharacterTitle();
        await Delay(1000);
        var current = UO.CharacterTitle();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-charactertitle-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-charactertitle-uocharactertitle--uocharactertitle"></a>
#### `UO.CharacterTitle()` — `UO.CharacterTitle()`

**參數:** 沒有參數。

**結果:** `string` / `String`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [CharacterTitle]`](ZH-TW-Runtime-Helpers-2#helper-25f1a82d3cec42ab).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`](ZH-TW-Runtime-Helpers-A#helper-a99463f681371ae4): `bridge.CharacterTitle`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
() => bridge.CharacterTitle
```

**建立 API:** 這些函式負責註冊 API，不會在每次命令呼叫時重新執行。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddText`](ZH-TW-Runtime-Helpers-6#helper-69230d5b0add3341).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-checklos"></a>

[Українська](UO-Commands-04#entry-api-uo-checklos) · [Русский](RU-UO-Commands-04#entry-api-uo-checklos) · [English](EN-UO-Commands-03#entry-api-uo-checklos) · [Deutsch](DE-UO-Commands-03#entry-api-uo-checklos) · [Français](FR-UO-Commands-03#entry-api-uo-checklos) · [Italiano](IT-UO-Commands-03#entry-api-uo-checklos) · [Español](ES-UO-Commands-03#entry-api-uo-checklos) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-checklos) · [日本語](JA-UO-Commands-03#entry-api-uo-checklos) · [한국어](KO-UO-Commands-03#entry-api-uo-checklos)

<a name="entry-api-uo-checklos-uochecklos"></a>
## UO.CheckLOS

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-checklos-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.CheckLOS(object? xfrom, object? yfrom, object? zfrom, object? xto, object? yto, object? zto, object? worldNum);
```

透過 CheckPortableLineOfSight 檢查兩個地圖點之間的線路的局部通過性。

<a name="entry-api-uo-checklos-參數"></a>
### 參數

- `xfrom` — 來源 X：0..65535。
- `yfrom` — 來源 Y：0..65535。
- `zfrom` — 初始Z、int。
- `xto` - 結束 X：0..65535。
- `yto` - 結束 Y：0..65535。
- `zto` — 最終Z、int。
- `worldNum` — 0..255。非零長度的光束僅讀取目前載入的_world.Map/World.Map：via CheckWorldStep 需要的 WorldNum == _world.MapIndex 和即時 Player.Pathfinder。未載入或請求另一個方面；沒有地圖/角色/探路者或步驟不可用 - 0。排除相同的 X/Y 會跳過整個細胞週期：X/Y 位於 0..65535, WorldNum V 0..255 和abs(Zfrom-Zto)<=20 回報 1 即使沒有加載卡或卡號不同。這不是幾何或可達性的證明。結果是局部的，不是解決方案 LOS 伺服器.

<a name="entry-api-uo-checklos-傳回值"></a>
### 傳回值

int 1 — 局部光線已到達 X/Y，最終高度與 Zto 的差異不超過 20； 0—無效座標、障礙物或檢查限制。

<a name="entry-api-uo-checklos-行為"></a>
### 行為

- 光束使用 Bresenham 演算法傳播，最大步長為 4096。在每個單元格上，都會考慮BadLocations、CheckWorldStep 和返回的高度。
- 當LosOptions != 0 另外使用CheckLosCell時；位 0x100 檢查對角線兩側的正方形。本機幾何檢查不會驗證特定於伺服器的LOS規則，並且不會移動任何內容。
- 次要byte（值＆0xFF）選擇演算法1..4；CheckLosCell中次byte的其他值使用3演算法。演算法1/2阻擋牆壁和不可通行，3另外NoShoot，4僅使用0x200啟用NoShoot，僅使用0x400P18⟧。位元0x100也檢查每個對角波束步長的兩側單元是否有任何選定的演算法。 value=0 禁用額外的 CheckLosCell/對角線檢查，但 BadLocations 和 CheckWorldStep 保留。例如4+0x100+0x200+0x400選擇具有三個標誌的自訂； setter 保留原始的int，而不是標準化演算法。
- 非零長度的光束僅讀取目前載入的_world.Map/World.Map：via CheckWorldStep 需要的 WorldNum == _world.MapIndex 和即時 Player.Pathfinder。未載入或請求另一個方面；沒有地圖/角色/探路者或步驟不可用 - 0。排除相同的 X/Y 會跳過整個細胞週期：X/Y 位於 0..65535, WorldNum V 0..255 和abs(Zfrom-Zto)<=20 回報 1 即使沒有加載卡或卡號不同。這不是幾何或可達性的證明。結果是局部的，不是解決方案 LOS 伺服器.
- CheckLosCell 繞過一個單元格的載入陸地/靜態/多/項目。具有ABS的不可逾越的土地塊(rayZ-land.Z)<=20。靜態/多/項目標誌僅適用於圖塊範圍。Z-2 .. tile.Z+max(1,Height)+2;在檢查 Wall/Impassable/ 之前跳過允許的自訂窗口NoShoot。光束 X/Y 使用 Bresenham，最大 4096 步驟； Z 從表面獲取 CheckWorldStep，不插值到Zto，最終的高度公差為 20.

<a name="entry-api-uo-checklos-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-checklos-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.CheckLOS(UO.X(), UO.Y(), UO.Z(), UO.X() + 1, UO.Y(), UO.Z(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-checklos-1目前儲存格上的行---直接腳本"></a>
#### 1。目前儲存格上的行 - 直接腳本

**參數與執行流程：**

- 相同的點在可接受的 X/Y/地圖範圍內通過。

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var visible = UO.CheckLOS(x,y,z,x,y,z,UO.WorldNum());
UO.Print(Convert.ToString(visible));
```

<a name="entry-api-uo-checklos-2檢查相鄰單元格---腳本函數"></a>
#### 2。檢查相鄰單元格 - 腳本函數

**參數與執行流程：**

- 從本地地圖讀取相鄰單元格的高度和滲透率。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var clear = UO.CheckLOS(x, y, z, x + 1, y, z, UO.WorldNum());
    UO.Print(Convert.ToString(clear));
    return null;
}
```

<a name="entry-api-uo-checklos-3座標無效腳本類"></a>
#### 3。座標無效－腳本類

**參數與執行流程：**

- 負 X 被拒絕，結果為 0，而不透過映射。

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
        var clear = UO.CheckLOS(-1, 0, 0, 0, 0, 0, 0);
        UO.Print(Convert.ToString(clear));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-checklos-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-checklos-uochecklosxfrom-yfrom-zfrom-xto-yto-zto-worldnum--uochecklosanyanyanyanyanyanyany"></a>
#### `UO.CheckLOS(xfrom, yfrom, zfrom, xto, yto, zto, worldNum)` — `UO.CheckLOS(Any,Any,Any,Any,Any,Any,Any)`

**參數:** `xfrom` (Any), `yfrom` (Any), `zfrom` (Any), `xto` (Any), `yto` (Any), `zto` (Any), `worldNum` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-3#helper-3cd9c5950d82e4d6).
- [`InjectionScript.Runtime.InjectionApiUO.CheckPortableLineOfSight`](ZH-TW-Runtime-Helpers-3#helper-37be45f6071c39dd): `CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "checklos": return new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-checklag"></a>

[Українська](UO-Commands-04#entry-api-uo-checklag) · [Русский](RU-UO-Commands-04#entry-api-uo-checklag) · [English](EN-UO-Commands-03#entry-api-uo-checklag) · [Deutsch](DE-UO-Commands-03#entry-api-uo-checklag) · [Français](FR-UO-Commands-03#entry-api-uo-checklag) · [Italiano](IT-UO-Commands-03#entry-api-uo-checklag) · [Español](ES-UO-Commands-03#entry-api-uo-checklag) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-checklag) · [日本語](JA-UO-Commands-03#entry-api-uo-checklag) · [한국어](KO-UO-Commands-03#entry-api-uo-checklag)

<a name="entry-api-uo-checklag-uochecklag"></a>
## UO.CheckLag

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-checklag-c-簽章"></a>
### C# 簽章

```csharp
int UO.CheckLag();
dynamic UO.CheckLag(object? timeoutMS);
int UO.CheckLag(object? timeout, object? retries);
```

檢查是否在指定時間內收到來自遊戲伺服器的新回應。在網路延遲後繼續腳本之前很方便。

<a name="entry-api-uo-checklag-參數"></a>
### 參數

- `timeout` — 超時 / timeoutMS — 一次嘗試的等待時間（以毫秒為單位），轉換為 int。負值限制為零。使用0可以發送請求，但不需要回應；這不是無限超時。
- `timeoutMS` — 超時 / timeoutMS — 一次嘗試的等待時間（以毫秒為單位），轉換為 int。負值限制為零。使用0可以發送請求，但不需要回應；這不是無限超時。
- `retries` - 重試 - 嘗試總數，而不是額外重複的次數。轉換為 int 並限制為 1。例如，(250, 3) - 在 250 毫秒內最多嘗試 3 次；成功的回應會提前完成檢查。

<a name="entry-api-uo-checklag-傳回值"></a>
### 傳回值

數字標誌int：1（滿足條件）-收到新回應；0（不滿足條件）- 請求不可能或過時限。单参数注册object？实际上返回这个int。這不是 ping 值或嘗試次數。

<a name="entry-api-uo-checklag-行為"></a>
### 行為

- CheckLag() 嘗試一次，等待 10000 毫秒。 CheckLag(timeoutMS) - 一次具有指定期望的嘗試。 CheckLag(超時，重試)重複檢查，直到成功或嘗試總次數用完。
- 等待會延遲呼叫腳本而不是確認遊戲操作。該命令不會重新連接，也不會更改網路設定。伺服器可能不會回應 echo: failure 本身並不能證明連線已中斷。時間還取決於流調度；不要對每一幀調用主動檢查。停止腳本會中斷等待。
- [UO.GetPing](ZH-TW-UO-Commands-11#entry-api-uo-getping) · [UO.CheckLag](ZH-TW-UO-Commands-03#entry-api-uo-checklag) · [UO.IsOnline](ZH-TW-UO-Commands-15#entry-api-uo-isonline)

<a name="entry-api-uo-checklag-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-checklag-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.CheckLag();
UO.Print("CheckLag: " + Convert.ToString(result));
```

<a name="entry-api-uo-checklag-1-checklag---1---直接脚本"></a>
#### 1。 CheckLag - 1 - 直接脚本

**參數與執行流程：**

- 沒有參數的表單最多可以等 10 秒。 true 表示新的迴聲響應。隱藏由單獨的命令調用，並且可以被遊戲機制覆蓋。

```csharp
if (Truth(Truth(UO.CheckLag()) == true))
{
    UO.UseSkill("Hiding");
}
else
{
    UO.Print("No fresh server response");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-checklag-2-checklag--2--腳本函數"></a>
#### 2。 CheckLag — 2 — 腳本函數

**參數與執行流程：**

- 250 — 等待一次嘗試，3 — 總嘗試次數。如果成功，則不再進行進一步的嘗試；使用 0 腳本不會繼續。這不是 250 ms ping 測量或三個額外的重複。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var responsive = UO.CheckLag(250, 3);
    if (Truth(responsive == 0))
    {
        UO.Print("No response after the allowed attempts");
        return null;
    }

    UO.Print("Fresh response received; the script can continue");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-checklag-3-checklag---3---場景類"></a>
#### 3。 CheckLag - 3 - 場景類

**參數與執行流程：**

- CanContinue(timeoutMs, attempts) 先檢查UO.IsOnline，然後檢查最新答案。 false 和 0 對這個謂詞來說是等價的。 500 ms 和2 嘗試次數分別指定；此功能不會觸發自動重連。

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
        if (!(Truth(CanContinue(500, 2))))
        {
            return null;
        }

        UO.UseSkill("Hiding");
        return null;
    }

    dynamic CanContinue(dynamic timeoutMs, dynamic attempts)
    {
        if (Truth(Truth(UO.IsOnline()) == false))
        {
            return false;
        }

        return Truth(Truth(UO.CheckLag(timeoutMs, attempts)) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-checklag-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-checklag-uochecklag--uochecklag"></a>
#### `UO.CheckLag()` — `UO.CheckLag()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckLag`](ZH-TW-Runtime-Helpers-5#helper-5b8ef4d5ca9a4cd5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](ZH-TW-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(10_000)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int CheckLag() => bridge.CheckLag(10_000);
```

<a name="entry-api-uo-checklag-uochecklagtimeoutms--uochecklagany"></a>
#### `UO.CheckLag(timeoutMS)` — `UO.CheckLag(Any)`

**參數:** `timeoutMS` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-8#helper-80a2a28531973060).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](ZH-TW-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(Arg(0, 10_000))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, 10_000)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "checklag": return new InjectionValue(bridge.CheckLag(Arg(0, 10_000)));
```

<a name="entry-api-uo-checklag-uochecklagtimeout-retries--uochecklaganyany"></a>
#### `UO.CheckLag(timeout, retries)` — `UO.CheckLag(Any,Any)`

**參數:** `timeout` (Any), `retries` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckLag`](ZH-TW-Runtime-Helpers-7#helper-756e27fce6e13197).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](ZH-TW-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(timeoutMs)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int CheckLag(InjectionValue timeout, InjectionValue retries)

        {

            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));

            int attempts = Math.Max(1, NumberConversions.ToInt(retries));

            for (int attempt = 0; attempt < attempts; attempt++)

            {

                if (bridge.CheckLag(timeoutMs) != 0)

                    return 1;

            }

            return 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-circletrans"></a>

[Українська](UO-Commands-04#entry-api-uo-circletrans) · [Русский](RU-UO-Commands-04#entry-api-uo-circletrans) · [English](EN-UO-Commands-03#entry-api-uo-circletrans) · [Deutsch](DE-UO-Commands-03#entry-api-uo-circletrans) · [Français](FR-UO-Commands-03#entry-api-uo-circletrans) · [Italiano](IT-UO-Commands-03#entry-api-uo-circletrans) · [Español](ES-UO-Commands-03#entry-api-uo-circletrans) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-circletrans) · [日本語](JA-UO-Commands-03#entry-api-uo-circletrans) · [한국어](KO-UO-Commands-03#entry-api-uo-circletrans)

<a name="entry-api-uo-circletrans-uocircletrans"></a>
## UO.CircleTrans

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-circletrans-c-簽章"></a>
### C# 簽章

```csharp
int UO.CircleTrans();
void UO.CircleTrans(object? enabled);
```

讀取或更改活動設定檔的透明度圓設定。

<a name="entry-api-uo-circletrans-參數"></a>
### 參數

- `enabled` - int：0 停用，任何非零值啟用。如果沒有參數，則設定是唯讀的。

<a name="entry-api-uo-circletrans-傳回值"></a>
### 傳回值

不含參數 int 1/0；帶參數的表單回傳 null。

<a name="entry-api-uo-circletrans-行為"></a>
### 行為

- 在沒有設定檔的情況下閱讀給出0。沒有設定檔的條目會列印錯誤；如果有設定文件，則更改 UseCircleOfTransparency 並儲存設定檔。這是客戶端的視覺客製化。

<a name="entry-api-uo-circletrans-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-circletrans-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.CircleTrans();
UO.Print("CircleTrans: " + Convert.ToString(result));
```

<a name="entry-api-uo-circletrans-1讀取設定-直接腳本"></a>
#### 1。讀取設定-直接腳本

**參數與執行流程：**

- 閱讀不會改變個人資料。

```csharp
var enabled = UO.CircleTrans();
UO.Print(Convert.ToString(enabled));
```

<a name="entry-api-uo-circletrans-2啟用透明度---腳本函數"></a>
#### 2。啟用透明度 - 腳本函數

**參數與執行流程：**

- 錄音時透明圈保持開啟。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CircleTrans(1);
    return null;
}
```

<a name="entry-api-uo-circletrans-3恢復先前的值---腳本類"></a>
#### 3。恢復先前的值 - 腳本類

**參數與執行流程：**

- 臨時更改設定後，將恢復已儲存的標誌。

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
        var previous = UO.CircleTrans();
        UO.CircleTrans(0);
        UO.CircleTrans(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-circletrans-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-circletrans-uocircletrans--uocircletrans"></a>
#### `UO.CircleTrans()` — `UO.CircleTrans()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](ZH-TW-Runtime-Helpers-E#helper-e00f11bc787f52de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](ZH-TW-Runtime-Helpers-F#helper-f82f7b8c0202ae8a): `bridge.CircleTrans()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int CircleTrans() => bridge.CircleTrans();
```

<a name="entry-api-uo-circletrans-uocircletransenabled--uocircletransinteger"></a>
#### `UO.CircleTrans(enabled)` — `UO.CircleTrans(Integer)`

**參數:** `enabled` (Integer)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](ZH-TW-Runtime-Helpers-D#helper-d60653e1e790917d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](ZH-TW-Runtime-Helpers-5#helper-5f9c3819d88f5ee7): `bridge.CircleTrans(enabled)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearbadlocationlist"></a>

[Українська](UO-Commands-04#entry-api-uo-clearbadlocationlist) · [Русский](RU-UO-Commands-04#entry-api-uo-clearbadlocationlist) · [English](EN-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [Français](FR-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [Español](ES-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [日本語](JA-UO-Commands-03#entry-api-uo-clearbadlocationlist) · [한국어](KO-UO-Commands-03#entry-api-uo-clearbadlocationlist)

<a name="entry-api-uo-clearbadlocationlist-uoclearbadlocationlist"></a>
## UO.ClearBadLocationList

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clearbadlocationlist-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClearBadLocationList();
```

刪除SetBadLocation保存的所有對。

<a name="entry-api-uo-clearbadlocationlist-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-clearbadlocationlist-傳回值"></a>
### 傳回值

void - 無回傳值。使用單獨的線路撥打電話；它不是 true/false 或步數。

<a name="entry-api-uo-clearbadlocationlist-行為"></a>
### 行為

- 不改變伺服器上的地圖、人物或障礙物。僅清除應用程式運行時清單。
- 已接收到的路徑數組和運行路徑的禁止快照不會改變。對於新結果，重複路徑請求或再次開始移動。列表SetBadObject單獨清除。

<a name="entry-api-uo-clearbadlocationlist-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clearbadlocationlist-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClearBadLocationList");
UO.ClearBadLocationList();
```

<a name="entry-api-uo-clearbadlocationlist-1清除清單---直接腳本"></a>
#### 1。清除清單 - 直接腳本

**參數與執行流程：**

- 沒有參數。
- 沒有回傳值。

```csharp
UO.ClearBadLocationList();
```

<a name="entry-api-uo-clearbadlocationlist-2開始一套新的禁令腳本功能"></a>
#### 2。開始一套新的禁令－腳本功能

**參數與執行流程：**

- 首先，刪除先前的對，然後新增新的對。
- 這不是物理障礙或對客戶端卡的更改。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearBadLocationList();
    UO.SetBadLocation(1445, 1690);
    return null;
}
```

<a name="entry-api-uo-clearbadlocationlist-3清理後重複計算-場景類"></a>
#### 3。清理後重複計算-場景類

**參數與執行流程：**

- 目標是東邊四個單元格，Optimized=true，Accuracy=0。
- 清除後的空數組可能是由於常見的阻塞或搜尋限製造成的。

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
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
        if (Truth(ArrayLength(path) == 0))
        {
            UO.Print("No complete path under current constraints");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearbadlocationlist-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clearbadlocationlist-uoclearbadlocationlist--uoclearbadlocationlist"></a>
#### `UO.ClearBadLocationList()` — `UO.ClearBadLocationList()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-1#helper-14ef9787c740ea3e).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clearbadlocationlist": state.BadLocations.Clear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearbadobjectlist"></a>

[Українська](UO-Commands-04#entry-api-uo-clearbadobjectlist) · [Русский](RU-UO-Commands-04#entry-api-uo-clearbadobjectlist) · [English](EN-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [Français](FR-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [Español](ES-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [日本語](JA-UO-Commands-03#entry-api-uo-clearbadobjectlist) · [한국어](KO-UO-Commands-03#entry-api-uo-clearbadobjectlist)

<a name="entry-api-uo-clearbadobjectlist-uoclearbadobjectlist"></a>
## UO.ClearBadObjectList

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clearbadobjectlist-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClearBadObjectList();
```

刪除目前運行時由SetBadObject新增的所有type/hue/半徑規則。

<a name="entry-api-uo-clearbadobjectlist-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-clearbadobjectlist-傳回值"></a>
### 傳回值

void - 無回傳值。使用單獨的線路撥打電話；它不是 true/false 或步數。

<a name="entry-api-uo-clearbadobjectlist-行為"></a>
### 行為

- 沒有參數。當列表為空時再次呼叫是安全的。
- 不清潔SetBadLocation或移除自然障礙物。新的移動或路徑請求使用已清除的清單；先前啟動的路線會儲存自己的快照。

<a name="entry-api-uo-clearbadobjectlist-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clearbadobjectlist-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClearBadObjectList");
UO.ClearBadObjectList();
```

<a name="entry-api-uo-clearbadobjectlist-1重設專案規則---直接腳本"></a>
#### 1。重設專案規則 - 直接腳本

**參數與執行流程：**

- 沒有爭論；通話記錄在單獨的線路上。
- 沒有結果true/false，也沒有刪除的規則數。

```csharp
UO.ClearBadObjectList();
```

<a name="entry-api-uo-clearbadobjectlist-2替換規則集---腳本函數"></a>
#### 2。替換規則集 - 腳本函數

**參數與執行流程：**

- 清除後，只加入任意顏色的type=0x398C。
- Radius=2 排除下一條路線中適當物品周圍的 5×5 正方形。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, -1, 2);
    return null;
}
```

<a name="entry-api-uo-clearbadobjectlist-3完全重置應用程式禁止後重新計算路徑---腳本類"></a>
#### 3。完全重置應用程式禁止後重新計算路徑 - 腳本類

**參數與執行流程：**

- 這兩個列表是獨立的：呼叫兩個命令來重置兩者。
- 東邊的三個方塊是目標的一個例子。保留地圖通行性、海拔高度和搜尋限制；空數組仍然是有效結果。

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
        UO.ClearBadObjectList();
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearbadobjectlist-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clearbadobjectlist-uoclearbadobjectlist--uoclearbadobjectlist"></a>
#### `UO.ClearBadObjectList()` — `UO.ClearBadObjectList()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-8#helper-8c66bd14721298cc).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clearbadobjectlist": state.BadObjects.Clear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearchatuserignore"></a>

[Українська](UO-Commands-04#entry-api-uo-clearchatuserignore) · [Русский](RU-UO-Commands-04#entry-api-uo-clearchatuserignore) · [English](EN-UO-Commands-03#entry-api-uo-clearchatuserignore) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearchatuserignore) · [Français](FR-UO-Commands-03#entry-api-uo-clearchatuserignore) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearchatuserignore) · [Español](ES-UO-Commands-03#entry-api-uo-clearchatuserignore) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearchatuserignore) · [日本語](JA-UO-Commands-03#entry-api-uo-clearchatuserignore) · [한국어](KO-UO-Commands-03#entry-api-uo-clearchatuserignore)

<a name="entry-api-uo-clearchatuserignore-uoclearchatuserignore"></a>
## UO.ClearChatUserIgnore

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clearchatuserignore-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClearChatUserIgnore();
```

刪除所有不區分大小寫的寄件者姓名過濾器JournalManager。

<a name="entry-api-uo-clearchatuserignore-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-clearchatuserignore-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="entry-api-uo-clearchatuserignore-行為"></a>
### 行為

- 刪除過濾器不會刪除歷史條目或取消 AddJournalIgnore 文字過濾​​器。

<a name="entry-api-uo-clearchatuserignore-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clearchatuserignore-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClearChatUserIgnore");
UO.ClearChatUserIgnore();
```

<a name="entry-api-uo-clearchatuserignore-1清除狀態-直接腳本"></a>
#### 1。清除狀態-直接腳本

**參數與執行流程：**

- 刪除所有不區分大小寫的寄件者姓名過濾器JournalManager。

```csharp
UO.ClearChatUserIgnore();
```

<a name="entry-api-uo-clearchatuserignore-2設定後清除-腳本功能"></a>
#### 2。設定後清除-腳本功能

**參數與執行流程：**

- 代表供應商重新啟用訊息顯示。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddChatUserIgnore("Vendor");
    UO.ClearChatUserIgnore();
    return null;
}
```

<a name="entry-api-uo-clearchatuserignore-3重新清除---腳本類"></a>
#### 3。重新清除 - 腳本類

**參數與執行流程：**

- 清除空集是可以接受的，並且不會建立新設定。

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
        UO.ClearChatUserIgnore();
        UO.ClearChatUserIgnore();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearchatuserignore-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clearchatuserignore-uoclearchatuserignore--uoclearchatuserignore"></a>
#### `UO.ClearChatUserIgnore()` — `UO.ClearChatUserIgnore()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-5#helper-55c3395fc29a09fc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearChatUserIgnore`](ZH-TW-Runtime-Helpers-D#helper-df67821e71bcc138): `bridge.ClearChatUserIgnore()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clearchatuserignore": bridge.ClearChatUserIgnore(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearclassmask"></a>

[Українська](UO-Commands-04#entry-api-uo-clearclassmask) · [Русский](RU-UO-Commands-04#entry-api-uo-clearclassmask) · [English](EN-UO-Commands-03#entry-api-uo-clearclassmask) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearclassmask) · [Français](FR-UO-Commands-03#entry-api-uo-clearclassmask) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearclassmask) · [Español](ES-UO-Commands-03#entry-api-uo-clearclassmask) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearclassmask) · [日本語](JA-UO-Commands-03#entry-api-uo-clearclassmask) · [한국어](KO-UO-Commands-03#entry-api-uo-clearclassmask)

<a name="entry-api-uo-clearclassmask-uoclearclassmask"></a>
## UO.ClearClassMask

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clearclassmask-c-簽章"></a>
### C# 簽章

```csharp
int UO.ClearClassMask();
int UO.ClearClassMask(object? name);
```

刪除目前腳本運行時的一項自訂裝置規則或所有規則。在重新配置集或停用臨時優先權之前很有用。

<a name="entry-api-uo-clearclassmask-參數"></a>
### 參數

- `name` — 傳遞給SetClassMask 的可選名稱。大小寫並不重要。如果沒有參數，則刪除此運行時的所有規則。這不是優先權字串：此處不允許使用“mage|tank”；一次刪除一個或不帶參數呼叫。

<a name="entry-api-uo-clearclassmask-傳回值"></a>
### 傳回值

int — 已刪除規則的數量。名字1意味著刪除，0－沒有這樣的規則。如果沒有參數，則傳回 0..N，而不是布林標誌。因此，將整體結果與 > 0 進行比較，而不是與 true 進行比較。

<a name="entry-api-uo-clearclassmask-行為"></a>
### 行為

- 不取消已發送的攻擊，也不停止腳本。不改变角色装备。
- 一旦刪除，下一個AttackNearest仍然不知道該名稱。也將其從classMask中刪除或重新註冊；未知的名稱會阻止所有選擇。
- 其他人的運行時間和他們的規則不受影響。對於沒有類別的常規搜尋使用 classMask=-1，不是一套空的強製衣服。

<a name="entry-api-uo-clearclassmask-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clearclassmask-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.ClearClassMask();
UO.Print("ClearClassMask: " + Convert.ToString(result));
```

<a name="entry-api-uo-clearclassmask-1刪除臨時類別並使用剩餘的一個---直接腳本"></a>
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

<a name="entry-api-uo-clearclassmask-2為另一個任務重新建立所有規則---腳本函數"></a>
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

<a name="entry-api-uo-clearclassmask-3重置規則並轉到正常的即時目標---場景類"></a>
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
<a name="entry-api-uo-clearclassmask-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clearclassmask-uoclearclassmask--uoclearclassmask"></a>
#### `UO.ClearClassMask()` — `UO.ClearClassMask()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [ClearClassMask]`](ZH-TW-Runtime-Helpers-B#helper-b0630efda832f0ad).
- [`InjectionScript.Runtime.InjectionApiUO.ClearClassMask`](ZH-TW-Runtime-Helpers-0#helper-05e4c63b67c51d20): `ClearClassMask(null)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(ClearClassMask(null))
```

<a name="entry-api-uo-clearclassmask-uoclearclassmaskname--uoclearclassmaskany"></a>
#### `UO.ClearClassMask(name)` — `UO.ClearClassMask(Any)`

**參數:** `name` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [ClearClassMask]`](ZH-TW-Runtime-Helpers-4#helper-40c20bfd791b7655).
- [`InjectionScript.Runtime.InjectionApiUO.ClearClassMask`](ZH-TW-Runtime-Helpers-0#helper-05e4c63b67c51d20): `ClearClassMask(ReadClassName(args[0]))`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadClassName`](ZH-TW-Runtime-Helpers-F#helper-f745a2499208f808): `ReadClassName(args[0])`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(ClearClassMask(ReadClassName(args[0])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearcontextmenu"></a>

[Українська](UO-Commands-04#entry-api-uo-clearcontextmenu) · [Русский](RU-UO-Commands-04#entry-api-uo-clearcontextmenu) · [English](EN-UO-Commands-03#entry-api-uo-clearcontextmenu) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearcontextmenu) · [Français](FR-UO-Commands-03#entry-api-uo-clearcontextmenu) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearcontextmenu) · [Español](ES-UO-Commands-03#entry-api-uo-clearcontextmenu) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearcontextmenu) · [日本語](JA-UO-Commands-03#entry-api-uo-clearcontextmenu) · [한국어](KO-UO-Commands-03#entry-api-uo-clearcontextmenu)

<a name="entry-api-uo-clearcontextmenu-uoclearcontextmenu"></a>
## UO.ClearContextMenu

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clearcontextmenu-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClearContextMenu();
```

刪除目前的本機上下文選單模型。

<a name="entry-api-uo-clearcontextmenu-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-clearcontextmenu-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="entry-api-uo-clearcontextmenu-行為"></a>
### 行為

- 如果存在模型，則呼叫 ServerMenus.Context 上的 Dispose；下一個請求後可能會出現新的伺服器選單。這不是CloseMenu。

<a name="entry-api-uo-clearcontextmenu-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clearcontextmenu-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClearContextMenu");
UO.ClearContextMenu();
```

<a name="entry-api-uo-clearcontextmenu-1清除狀態-直接腳本"></a>
#### 1。清除狀態-直接腳本

**參數與執行流程：**

- 刪除目前的本機上下文選單模型。

```csharp
UO.ClearContextMenu();
```

<a name="entry-api-uo-clearcontextmenu-2設定後清除-腳本功能"></a>
#### 2。設定後清除-腳本功能

**參數與執行流程：**

- 讀取快照後刪除本機上下文選單。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var entries = UO.GetContextMenu();
    UO.ClearContextMenu();
    return null;
}
```

<a name="entry-api-uo-clearcontextmenu-3重新清除---腳本類"></a>
#### 3。重新清除 - 腳本類

**參數與執行流程：**

- 清除空集是可以接受的，並且不會建立新設定。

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
        UO.ClearContextMenu();
        UO.ClearContextMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearcontextmenu-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clearcontextmenu-uoclearcontextmenu--uoclearcontextmenu"></a>
#### `UO.ClearContextMenu()` — `UO.ClearContextMenu()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-F#helper-fcfa5ca733504de5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearContextMenu`](ZH-TW-Runtime-Helpers-1#helper-1fe5ea627519f4a1): `bridge.ClearContextMenu()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clearcontextmenu": bridge.ClearContextMenu(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearfigures"></a>

[Українська](UO-Commands-04#entry-api-uo-clearfigures) · [Русский](RU-UO-Commands-04#entry-api-uo-clearfigures) · [English](EN-UO-Commands-03#entry-api-uo-clearfigures) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearfigures) · [Français](FR-UO-Commands-03#entry-api-uo-clearfigures) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearfigures) · [Español](ES-UO-Commands-03#entry-api-uo-clearfigures) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearfigures) · [日本語](JA-UO-Commands-03#entry-api-uo-clearfigures) · [한국어](KO-UO-Commands-03#entry-api-uo-clearfigures)

<a name="entry-api-uo-clearfigures-uoclearfigures"></a>
## UO.ClearFigures

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clearfigures-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClearFigures();
```

刪除所有自訂地圖形狀及其運行時條目。

<a name="entry-api-uo-clearfigures-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-clearfigures-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="entry-api-uo-clearfigures-行為"></a>
### 行為

- 清除 WorldMapGump.ClearBadNewbieMapFigures 併狀態.MapFigures。底圖和UserStatics沒有改變。
- ClearBadNewbieMapFigures 清除 WorldMapGump 正在進行的靜態收集，然後該指令清除 MapFigures 的運行時狀態。此清理範圍由整個客戶端集合決定，而不僅僅是呼叫腳本的名稱。
- 保留常規自訂地圖標籤 (userMarkers.usr)。

<a name="entry-api-uo-clearfigures-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clearfigures-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClearFigures");
UO.ClearFigures();
```

<a name="entry-api-uo-clearfigures-1清除狀態-直接腳本"></a>
#### 1。清除狀態-直接腳本

**參數與執行流程：**

- 刪除所有自訂地圖形狀及其運行時條目。

```csharp
UO.ClearFigures();
```

<a name="entry-api-uo-clearfigures-2設定後清除-腳本功能"></a>
#### 2。設定後清除-腳本功能

**參數與執行流程：**

- 為目前地圖建立本機形狀，然後刪除所有自訂形狀。

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] figure = new dynamic[checked((int)(9) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = figure[2] + 1;
    figure[5] = figure[3] + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    var figureId = UO.AddFigure(figure);
    UO.ClearFigures();
    return null;
}
```

<a name="entry-api-uo-clearfigures-3重新清除---腳本類"></a>
#### 3。重新清除 - 腳本類

**參數與執行流程：**

- 清除空集是可以接受的，並且不會建立新設定。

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
        UO.ClearFigures();
        UO.ClearFigures();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearfigures-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clearfigures-uoclearfigures--uoclearfigures"></a>
#### `UO.ClearFigures()` — `UO.ClearFigures()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-C#helper-c03cec55412ccfa2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMapFigures`](ZH-TW-Runtime-Helpers-D#helper-d8671edf399a1709): `bridge.ClearMapFigures()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clearfigures":

                    bridge.ClearMapFigures();

                    state.MapFigures.Clear();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearfindlist"></a>

[Українська](UO-Commands-04#entry-api-uo-clearfindlist) · [Русский](RU-UO-Commands-04#entry-api-uo-clearfindlist) · [English](EN-UO-Commands-03#entry-api-uo-clearfindlist) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearfindlist) · [Français](FR-UO-Commands-03#entry-api-uo-clearfindlist) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearfindlist) · [Español](ES-UO-Commands-03#entry-api-uo-clearfindlist) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearfindlist) · [日本語](JA-UO-Commands-04#entry-api-uo-clearfindlist) · [한국어](KO-UO-Commands-03#entry-api-uo-clearfindlist)

<a name="entry-api-uo-clearfindlist-uoclearfindlist"></a>
## UO.ClearFindList

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clearfindlist-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClearFindList();
void UO.ClearFindList(object? list);
```

刪除目前運行時的一個命名搜尋集或所有集AddFindList的定義。在重新配置過濾器之前使用，以防止規則堆積。

<a name="entry-api-uo-clearfindlist-參數"></a>
### 參數

- `list` — 规则集的名称，例如“loot”。传递不带 | 的字符串：此字符用作记录内的分隔符。該名稱不區分大小寫。这不是 serial 容器或找到的项目数组。如果缺少参数，则删除此运行时中 AddFindList 的所有定义。

<a name="entry-api-uo-clearfindlist-傳回值"></a>
### 傳回值

void：無回傳值。不要將呼叫分配給變量，也不要在 true/1 上測試它。定義的狀態可以推斷UO.InfoFindList()；搜尋本身是透過UO.FindList()單獨啟動的。

<a name="entry-api-uo-clearfindlist-行為"></a>
### 行為

- 定义处于给定脚本运行时的状态。獨立的其他運行時有自己的一套；關閉IDE視窗不會清除這些規則。這不是設定檔或全域遊戲物件列表。
- AddFindList 將條目追加到最後；重複的內容不會被刪除。若要重新配置您的套件，請先呼叫 ClearFindList(“name”)。更改定義不會清除已收到的FindItem/FindCount/GetFoundItems。
- 此記錄儲存文字欄位。數位文字0x0EED儲存為“3821”，字串“0x0EED”儲存為“0x0EED”。搜尋將兩個選項轉換為數字，DeleteFindList 比較儲存的文字。新增和刪除時使用相同的形式。
- FindList 中的未知名稱不是空的註冊集：引擎嘗試將其解析為數字類型清單。非數字名稱會導致轉換錯誤。刪除最後一個條目後，在搜尋該名稱之前建立新集。
- 不存在的名稱是安全的：不會刪除任何內容。此指令不會刪除遊戲物品、清除Ignore或取消移動。

<a name="entry-api-uo-clearfindlist-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clearfindlist-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClearFindList");
UO.ClearFindList();
```

<a name="entry-api-uo-clearfindlist-1重新配置一套---直接腳本"></a>
#### 1。重新配置一套 - 直接腳本

**參數與執行流程：**

- 在BuildLoot內，僅清除戰利品。該腳本的其他命名集將被保留。

```csharp
BuildLoot();
BuildLoot();
UO.InfoFindList();

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}
```

<a name="entry-api-uo-clearfindlist-2更換季節性套裝保留備用---腳本功能"></a>
#### 2。更換季節性套裝，保留備用 - 腳本功能

**參數與執行流程：**

- SEASON寄存器並不重要。儲備剩餘；現在季節只有新的type/hue。清理後，首先新增記錄，然後允許按名稱搜尋。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddFindList("reserve", 0x0EED);
    UO.AddFindList("season", 0x0F7A);
    UO.ClearFindList("SEASON");
    UO.AddFindList("season", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="entry-api-uo-clearfindlist-3新腳本模式之前完全重置---腳本類"></a>
#### 3。新腳本模式之前完全重置 - 腳本類

**參數與執行流程：**

- ClearFindList() 影響目前運行時的所有定義，因此自命名形式通常更適合庫過程。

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
        UO.AddFindList("old_loot", 0x0EED);
        UO.AddFindList("old_watch", 0x0190);
        UO.AddFindList("old_watch", 0x0191);
        UO.ClearFindList();
        UO.AddFindList("current", 0x0F7A, -1);
        var found = UO.FindList("current", "backpack");
        if (Truth(found != ""))
        {
            UO.AddObject("current_supply", found);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearfindlist-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clearfindlist-uoclearfindlist--uoclearfindlist"></a>
#### `UO.ClearFindList()` — `UO.ClearFindList()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-6#helper-6a92903e09756c67).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](ZH-TW-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ZH-TW-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clearfindlist":

                    if (arguments.Length == 0) LegacyList("AddFindList").Clear();

                    else LegacyList("AddFindList").RemoveAll(value => value.Split('|')[0]

                        .Equals(Text(0), StringComparison.OrdinalIgnoreCase));

                    break;
```

<a name="entry-api-uo-clearfindlist-uoclearfindlistlist--uoclearfindlistany"></a>
#### `UO.ClearFindList(list)` — `UO.ClearFindList(Any)`

**參數:** `list` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-6#helper-6a92903e09756c67).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](ZH-TW-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ZH-TW-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clearfindlist":

                    if (arguments.Length == 0) LegacyList("AddFindList").Clear();

                    else LegacyList("AddFindList").RemoveAll(value => value.Split('|')[0]

                        .Equals(Text(0), StringComparison.OrdinalIgnoreCase));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-cleargumpsignore"></a>

[Українська](UO-Commands-04#entry-api-uo-cleargumpsignore) · [Русский](RU-UO-Commands-04#entry-api-uo-cleargumpsignore) · [English](EN-UO-Commands-03#entry-api-uo-cleargumpsignore) · [Deutsch](DE-UO-Commands-03#entry-api-uo-cleargumpsignore) · [Français](FR-UO-Commands-03#entry-api-uo-cleargumpsignore) · [Italiano](IT-UO-Commands-03#entry-api-uo-cleargumpsignore) · [Español](ES-UO-Commands-03#entry-api-uo-cleargumpsignore) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-cleargumpsignore) · [日本語](JA-UO-Commands-04#entry-api-uo-cleargumpsignore) · [한국어](KO-UO-Commands-03#entry-api-uo-cleargumpsignore)

<a name="entry-api-uo-cleargumpsignore-uocleargumpsignore"></a>
## UO.ClearGumpsIgnore

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-cleargumpsignore-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClearGumpsIgnore();
```

清除兩組被忽略的gump ID 和gump serial 運行時間。

<a name="entry-api-uo-cleargumpsignore-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-cleargumpsignore-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="entry-api-uo-cleargumpsignore-行為"></a>
### 行為

- 不關窗戶。一旦清除，GetGumpInfo可以再次返回之前忽略的gump的快照。

<a name="entry-api-uo-cleargumpsignore-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-cleargumpsignore-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClearGumpsIgnore");
UO.ClearGumpsIgnore();
```

<a name="entry-api-uo-cleargumpsignore-1清除狀態-直接腳本"></a>
#### 1。清除狀態-直接腳本

**參數與執行流程：**

- 清除兩組被忽略的gump ID 和gump serial 運行時間。

```csharp
UO.ClearGumpsIgnore();
```

<a name="entry-api-uo-cleargumpsignore-2設定後清除-腳本功能"></a>
#### 2。設定後清除-腳本功能

**參數與執行流程：**

- 刪除已新增的忽略規則。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddGumpIgnoreByID(0x1234);
    UO.ClearGumpsIgnore();
    return null;
}
```

<a name="entry-api-uo-cleargumpsignore-3重新清除---腳本類"></a>
#### 3。重新清除 - 腳本類

**參數與執行流程：**

- 清除空集是可以接受的，並且不會建立新設定。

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
        UO.ClearGumpsIgnore();
        UO.ClearGumpsIgnore();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cleargumpsignore-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-cleargumpsignore-uocleargumpsignore--uocleargumpsignore"></a>
#### `UO.ClearGumpsIgnore()` — `UO.ClearGumpsIgnore()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-C#helper-cf53488cc8e74306).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "cleargumpsignore":

                    state.IgnoredGumpIds.Clear(); state.IgnoredGumpSerials.Clear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearignorelist"></a>

[Українська](UO-Commands-04#entry-api-uo-clearignorelist) · [Русский](RU-UO-Commands-04#entry-api-uo-clearignorelist) · [English](EN-UO-Commands-03#entry-api-uo-clearignorelist) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearignorelist) · [Français](FR-UO-Commands-03#entry-api-uo-clearignorelist) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearignorelist) · [Español](ES-UO-Commands-03#entry-api-uo-clearignorelist) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearignorelist) · [日本語](JA-UO-Commands-04#entry-api-uo-clearignorelist) · [한국어](KO-UO-Commands-03#entry-api-uo-clearignorelist)

<a name="entry-api-uo-clearignorelist-uoclearignorelist"></a>
## UO.ClearIgnoreList

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clearignorelist-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClearIgnoreList();
void UO.ClearIgnoreList(object? list);
```

重置搜尋例外。有名字 - 只有一套type/hue。無參數 - 所有命名集和所有透過 Ignore 新增的 serial。使用乾淨的規則開始新的排序很有用。

<a name="entry-api-uo-clearignorelist-參數"></a>
### 參數

- `list` — 任意非空名稱，例如「loot_skip」。該名稱不區分大小寫。這不是物品的名稱，不是serial容器的名稱，也不是FindList的名稱。選修的。它的缺失意味著全面重置，而不僅僅是活動清單。

<a name="entry-api-uo-clearignorelist-傳回值"></a>
### 傳回值

void - 無值。在沒有 var 結果 = 且沒有檢查 =true 的情況下在單獨的行上使用。此命令改變本機過濾器；不傳回項目數量，也不向伺服器發送任何內容。

<a name="entry-api-uo-clearignorelist-行為"></a>
### 行為

- ClearIgnoreList("name") 的結果與 DeleteIgnoreList("name") 等效。這裡不允許有空字串；要停用而不刪除，請使用 SelectIgnoreList("")。
- 命名清單包含規則graphic/type + hue，常規Ignore包含特定的serial。這些是不同的過濾器：當搜尋支援它們時，它們就會被組合起來。物件保持可見並可直接存取UseObject/MoveItem；這不是Hide或禁止行動。
- 列表名稱不區分大小寫；邊緣空間被移除。一個命名清單處於活動狀態，最初是預設的。 AddIgnoreList 不會自動選擇它。 SelectIgnoreList("") 僅停用指定的過濾器。
- 這些規則適用於新搜索，包括新增後上傳的項目。在新的搜尋之前，不會重新計算已接收到的陣列和先前的結果FindCount。除非您想排除所有內容，否則請勿選擇具有規則 -1,-1 的清單。
- 考慮過濾器 FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx 和擴展樣本 GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true，如果提供的話，會繞過和 serial， 和 type/hue。完整列表 GetContent/GetEquipment, GetWorldItems() 沒有爭論和言語 FindMobile（人類，附近，...）不要使用這些規則。
- GetIgnoreList 僅傳回明確新增的serial；指定清單的行不包含在此陣列中。 IgnoreReset 清除整個serial-過濾器，IgnoreOff(serial) 刪除一個serial-異常；命名的規則將被保留。不帶參數的ClearIgnoreList() 會清除兩個視圖。
- 该状态属于客户端配置文件脚本的一般状态；该更改会影响具有此状态的其他脚本。這些設定包含在已儲存的快照中。更改规则后，另一个脚本已经可以使用之前拍摄的快照执行搜索 - 下一次搜索将看到更新。

<a name="entry-api-uo-clearignorelist-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clearignorelist-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClearIgnoreList");
UO.ClearIgnoreList();
```

<a name="entry-api-uo-clearignorelist-1清除臨時設置保留其餘內容---直接腳本"></a>
#### 1。清除臨時設置，保留其餘內容 - 直接腳本

**參數與執行流程：**

- 暫時除去，保留繼續排除長袍。常規清單serial未清除。

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.AddIgnoreList("keep", 0x1F03);
UO.ClearIgnoreList("temporary");
UO.SelectIgnoreList("keep");
```

<a name="entry-api-uo-clearignorelist-2開始搜索沒有先前的異常---腳本功能"></a>
#### 2。開始搜索，沒有先前的異常 - 腳本功能

**參數與執行流程：**

- 如果沒有參數，兩種類型的異常都會拋出。舊變數/陣列不會被清除。新的FindType重新產生結果。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearIgnoreList();
    var item = UO.FindType(0x0EED, -1, "ground");
    if (Truth(item != ""))
    {
        UO.AddObject("fresh_gold", item);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clearignorelist-3替換設定內容---腳本類"></a>
#### 3。替換設定內容 - 腳本類

**參數與執行流程：**

- 在新增規則之前，舊的排序規則已被刪除：所有金色，只有長袍上的0x0044顏色。在單獨的命令之間，另一個腳本可能會看到中間狀態。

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
        UO.ClearIgnoreList("sorting");
        UO.AddIgnoreList("sorting", 0x0EED);
        UO.AddIgnoreList("sorting", 0x1F03, 0x0044);
        UO.SelectIgnoreList("sorting");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearignorelist-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clearignorelist-uoclearignorelist--uoclearignorelist"></a>
#### `UO.ClearIgnoreList()` — `UO.ClearIgnoreList()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-4#helper-44f2ee4f5c0a76b4).
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](ZH-TW-Runtime-Helpers-5#helper-54efd6ebcecd42b1): `IgnoreReset()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Clear`](ZH-TW-Runtime-Helpers-F#helper-f3810679ce130441): `state.IgnoreTypeLists.Clear()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](ZH-TW-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ZH-TW-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clearignorelist":

                    if (arguments.Length == 0)

                    {

                        IgnoreReset();

                        state.IgnoreTypeLists.Clear();

                    }

                    else

                        state.IgnoreTypeLists.Remove(Text(0));

                    break;
```

<a name="entry-api-uo-clearignorelist-uoclearignorelistlist--uoclearignorelistany"></a>
#### `UO.ClearIgnoreList(list)` — `UO.ClearIgnoreList(Any)`

**參數:** `list` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-4#helper-44f2ee4f5c0a76b4).
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](ZH-TW-Runtime-Helpers-5#helper-54efd6ebcecd42b1): `IgnoreReset()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Clear`](ZH-TW-Runtime-Helpers-F#helper-f3810679ce130441): `state.IgnoreTypeLists.Clear()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](ZH-TW-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ZH-TW-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clearignorelist":

                    if (arguments.Length == 0)

                    {

                        IgnoreReset();

                        state.IgnoreTypeLists.Clear();

                    }

                    else

                        state.IgnoreTypeLists.Remove(Text(0));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearinfowindow"></a>

[Українська](UO-Commands-04#entry-api-uo-clearinfowindow) · [Русский](RU-UO-Commands-04#entry-api-uo-clearinfowindow) · [English](EN-UO-Commands-03#entry-api-uo-clearinfowindow) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearinfowindow) · [Français](FR-UO-Commands-03#entry-api-uo-clearinfowindow) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearinfowindow) · [Español](ES-UO-Commands-03#entry-api-uo-clearinfowindow) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearinfowindow) · [日本語](JA-UO-Commands-04#entry-api-uo-clearinfowindow) · [한국어](KO-UO-Commands-03#entry-api-uo-clearinfowindow)

<a name="entry-api-uo-clearinfowindow-uoclearinfowindow"></a>
## UO.ClearInfoWindow

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clearinfowindow-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClearInfoWindow();
```

清除客戶端文字視窗的行。

<a name="entry-api-uo-clearinfowindow-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-clearinfowindow-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="entry-api-uo-clearinfowindow-行為"></a>
### 行為

- TextClear清空緩衝區；如果視窗打開，則用空內容更新它。窗戶不一定會關閉。

<a name="entry-api-uo-clearinfowindow-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clearinfowindow-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClearInfoWindow");
UO.ClearInfoWindow();
```

<a name="entry-api-uo-clearinfowindow-1清除狀態-直接腳本"></a>
#### 1。清除狀態-直接腳本

**參數與執行流程：**

- 清除客戶端文字視窗的行。

```csharp
UO.ClearInfoWindow();
```

<a name="entry-api-uo-clearinfowindow-2設定後清除-腳本功能"></a>
#### 2。設定後清除-腳本功能

**參數與執行流程：**

- 清除先前新增的文字視窗行。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FillInfoWindow("status");
    UO.ClearInfoWindow();
    return null;
}
```

<a name="entry-api-uo-clearinfowindow-3重新清除---腳本類"></a>
#### 3。重新清除 - 腳本類

**參數與執行流程：**

- 清除空集是可以接受的，並且不會建立新設定。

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
        UO.ClearInfoWindow();
        UO.ClearInfoWindow();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearinfowindow-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clearinfowindow-uoclearinfowindow--uoclearinfowindow"></a>
#### `UO.ClearInfoWindow()` — `UO.ClearInfoWindow()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-7#helper-7b60ca5d159440b4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](ZH-TW-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearjournal"></a>

[Українська](UO-Commands-04#entry-api-uo-clearjournal) · [Русский](RU-UO-Commands-04#entry-api-uo-clearjournal) · [English](EN-UO-Commands-03#entry-api-uo-clearjournal) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearjournal) · [Français](FR-UO-Commands-03#entry-api-uo-clearjournal) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearjournal) · [Español](ES-UO-Commands-03#entry-api-uo-clearjournal) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearjournal) · [日本語](JA-UO-Commands-04#entry-api-uo-clearjournal) · [한국어](KO-UO-Commands-03#entry-api-uo-clearjournal)

<a name="entry-api-uo-clearjournal-uoclearjournal"></a>
## UO.ClearJournal

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clearjournal-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClearJournal();
```

從共用本機日誌中刪除行。

<a name="entry-api-uo-clearjournal-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-clearjournal-傳回值"></a>
### 傳回值

void - 無回傳值。不傳回刪除的行數。重置點擊計數器和當前腳本選擇。

<a name="entry-api-uo-clearjournal-行為"></a>
### 行為

- 共用緩衝區可供所有腳本使用：已刪除的行不再存在。先前由其他腳本保存的快照可能會保留，但它們的索引將變為-1。
- 如果沒有文字過濾器，整個 Classic UO 緩衝區都會被清除，包括 System.本地日誌檔案和伺服器訊息不會被刪除。

<a name="entry-api-uo-clearjournal-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clearjournal-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClearJournal");
UO.ClearJournal();
```

<a name="entry-api-uo-clearjournal-1清除選定的日誌區域---直接腳本"></a>
#### 1。清除選定的日誌區域 - 直接腳本

**參數與執行流程：**

- 沒有爭論。共享緩衝區的所有行都被刪除。
- 最後的搜尋計數器變成0； Print 清除後可以新增一行。

```csharp
UO.ClearJournal();
var count = UO.LineCount();
UO.Print("Search matches after clear: " + Convert.ToString(count));
```

<a name="entry-api-uo-clearjournal-2等待前清除---腳本函數"></a>
#### 2。等待前清除 - 腳本函數

**參數與執行流程：**

- 清除發生在保存時間戳之前。 1000 - 以毫秒為單位的有限等待。
- 時間戳通常足以排除舊訊息；清理也會影響其他腳本。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearJournal();
    var started = Now();
    var found = UO.WaitJournalLine(started, "notice", 1000);
    UO.Print(Convert.ToString(found));
    return null;
}
```

<a name="entry-api-uo-clearjournal-3檢查重置所選條目---腳本類"></a>
#### 3。檢查重置所選條目 - 腳本類

**參數與執行流程：**

- 透過目前腳本清理後index=-1，即使只刪除了部分緩衝區。
- 文字變數儲存了先前讀取的副本，而GetFoundedText已經被清除。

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
        UO.ClearJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearjournal-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clearjournal-uoclearjournal--uoclearjournal"></a>
#### `UO.ClearJournal()` — `UO.ClearJournal()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-0#helper-062ccd5908b91ff8).
- [`InjectionScript.Runtime.InjectionApiUO.DeleteJournal`](ZH-TW-Runtime-Helpers-9#helper-9e196c36580c027b): `DeleteJournal()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clearjournal": DeleteJournal(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearjournalignore"></a>

[Українська](UO-Commands-04#entry-api-uo-clearjournalignore) · [Русский](RU-UO-Commands-04#entry-api-uo-clearjournalignore) · [English](EN-UO-Commands-03#entry-api-uo-clearjournalignore) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearjournalignore) · [Français](FR-UO-Commands-03#entry-api-uo-clearjournalignore) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearjournalignore) · [Español](ES-UO-Commands-03#entry-api-uo-clearjournalignore) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearjournalignore) · [日本語](JA-UO-Commands-04#entry-api-uo-clearjournalignore) · [한국어](KO-UO-Commands-03#entry-api-uo-clearjournalignore)

<a name="entry-api-uo-clearjournalignore-uoclearjournalignore"></a>
## UO.ClearJournalIgnore

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clearjournalignore-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClearJournalIgnore();
```

刪除所有文字過濾器JournalManager。

<a name="entry-api-uo-clearjournalignore-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-clearjournalignore-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="entry-api-uo-clearjournalignore-行為"></a>
### 行為

- 刪除過濾器不會刪除歷史記錄或取消AddChatUserIgnore名稱過濾器。

<a name="entry-api-uo-clearjournalignore-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clearjournalignore-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClearJournalIgnore");
UO.ClearJournalIgnore();
```

<a name="entry-api-uo-clearjournalignore-1清除狀態-直接腳本"></a>
#### 1。清除狀態-直接腳本

**參數與執行流程：**

- 刪除所有文字過濾器JournalManager。

```csharp
UO.ClearJournalIgnore();
```

<a name="entry-api-uo-clearjournalignore-2設定後清除-腳本功能"></a>
#### 2。設定後清除-腳本功能

**參數與執行流程：**

- 允許再次顯示“您看到”文字。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddJournalIgnore("You see");
    UO.ClearJournalIgnore();
    return null;
}
```

<a name="entry-api-uo-clearjournalignore-3重新清除---腳本類"></a>
#### 3。重新清除 - 腳本類

**參數與執行流程：**

- 清除空集是可以接受的，並且不會建立新設定。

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
        UO.ClearJournalIgnore();
        UO.ClearJournalIgnore();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearjournalignore-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clearjournalignore-uoclearjournalignore--uoclearjournalignore"></a>
#### `UO.ClearJournalIgnore()` — `UO.ClearJournalIgnore()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-1#helper-10fd624dfcfa2ea5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearJournalIgnore`](ZH-TW-Runtime-Helpers-5#helper-51362c06d1211035): `bridge.ClearJournalIgnore()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clearjournalignore": bridge.ClearJournalIgnore(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearshoplist"></a>

<a name="entry-api-uo-clearshoplist-uo-clearshoplist"></a>
<a name="entry-api-uo-clearshoplist-uoclearshoplist"></a>
## UO.ClearShopList

[進入點實作](ZH-TW-Runtime-Entry-Points#entry-uo-clearshoplist)

[Українська](UO-Topic-shops-vendors#uo-clearshoplist) · [English](EN-UO-Topic-shops-vendors#uo-clearshoplist) · [Русский](RU-UO-Topic-shops-vendors#uo-clearshoplist) · [Deutsch](DE-UO-Topic-shops-vendors#uo-clearshoplist) · [Français](FR-UO-Topic-shops-vendors#uo-clearshoplist) · [Italiano](IT-UO-Topic-shops-vendors#uo-clearshoplist) · [Español](ES-UO-Topic-shops-vendors#uo-clearshoplist) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-clearshoplist) · [日本語](JA-UO-Topic-shops-vendors#uo-clearshoplist) · [한국어](KO-UO-Topic-shops-vendors#uo-clearshoplist)

<a name="entry-api-uo-clearshoplist-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClearShopList();
```

<a name="entry-api-uo-clearshoplist-用途"></a>
### 用途

清除此擁有者的購買／出售規則並停用兩項自動化。清單定義及戰利品規則保留，已傳送的伺服器請求不會撤銷。

<a name="entry-api-uo-clearshoplist-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-clearshoplist-傳回值"></a>
### 傳回值

`void`. 讀取僅取得目前狀態。設定只影響後續符合條件的操作，不代表伺服器已成功執行。

<a name="entry-api-uo-clearshoplist-作用範圍"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="entry-api-uo-clearshoplist-實際行為"></a>
### 實際行為

控制器處理伺服器實際傳來的商人報價，套用數量／價格限制並傳送購買／出售請求。讀取不會開啟交易。延遲在請求之後排定，不是 Wait，也不重排既有期限。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

腳本自動化僅在此執行仍有效時運作；完成或 Stop 會移除其控制器。範例的 5000 是等待毫秒數，請在此期間手動開啟所需 NPC 的報價。設定規則不會開啟交易，也不代表交易成功。

所有已啟用清單（`Enabled=true`）的規則都會執行，不受 GUI 編輯器目前顯示哪個清單影響。`default` 清單會保留；失去目標的清單參照會恢復成停用清單。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="entry-api-uo-clearshoplist-獨立範例"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
UO.ClearShopList();
UO.Print("Buy enabled: " + UO.AutoBuyEnabled());
UO.Print("Sell enabled: " + UO.AutoSellEnabled());
```

```csharp
UO.Buy(0x0E21, -1, 10);
UO.Wait(5000);
UO.ClearShopList();
```

<a name="entry-api-uo-clearshoplist-透過聊天"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,ClearShopList
```

[購買與出售：規則擁有者與商人報價](ZH-TW-Shop-Lists)


<a name="entry-api-uo-clearsystemjournal"></a>

[Українська](UO-Commands-04#entry-api-uo-clearsystemjournal) · [Русский](RU-UO-Commands-04#entry-api-uo-clearsystemjournal) · [English](EN-UO-Commands-03#entry-api-uo-clearsystemjournal) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearsystemjournal) · [Français](FR-UO-Commands-04#entry-api-uo-clearsystemjournal) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearsystemjournal) · [Español](ES-UO-Commands-03#entry-api-uo-clearsystemjournal) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearsystemjournal) · [日本語](JA-UO-Commands-04#entry-api-uo-clearsystemjournal) · [한국어](KO-UO-Commands-04#entry-api-uo-clearsystemjournal)

<a name="entry-api-uo-clearsystemjournal-uoclearsystemjournal"></a>
## UO.ClearSystemJournal

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clearsystemjournal-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClearSystemJournal();
```

刪除帶有作者姓名 System 的行。

<a name="entry-api-uo-clearsystemjournal-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-clearsystemjournal-傳回值"></a>
### 傳回值

void - 無回傳值。不傳回刪除的行數。重置點擊計數器和當前腳本選擇。

<a name="entry-api-uo-clearsystemjournal-行為"></a>
### 行為

- 共用緩衝區可供所有腳本使用：已刪除的行不再存在。先前由其他腳本保存的快照可能會保留，但它們的索引將變為-1。
- 系統以作者姓名識別，不區分大小寫；這是通用日誌過濾器ClassicUO。

<a name="entry-api-uo-clearsystemjournal-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clearsystemjournal-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClearSystemJournal");
UO.ClearSystemJournal();
```

<a name="entry-api-uo-clearsystemjournal-1清除選定的日誌區域---直接腳本"></a>
#### 1。清除選定的日誌區域 - 直接腳本

**參數與執行流程：**

- 沒有爭論。僅刪除系統行。
- 最後的搜尋計數器變成0； Print 清除後可以新增一行。

```csharp
UO.ClearSystemJournal();
var count = UO.LineCount();
UO.Print("Search matches after clear: " + Convert.ToString(count));
```

<a name="entry-api-uo-clearsystemjournal-2等待前清除---腳本函數"></a>
#### 2。等待前清除 - 腳本函數

**參數與執行流程：**

- 清除發生在保存時間戳之前。 1000 - 以毫秒為單位的有限等待。
- 時間戳通常足以排除舊訊息；清理也會影響其他腳本。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearSystemJournal();
    var started = Now();
    var found = UO.WaitJournalLine(started, "notice", 1000);
    UO.Print(Convert.ToString(found));
    return null;
}
```

<a name="entry-api-uo-clearsystemjournal-3檢查重置所選條目---腳本類"></a>
#### 3。檢查重置所選條目 - 腳本類

**參數與執行流程：**

- 透過目前腳本清理後index=-1，即使只刪除了部分緩衝區。
- 文字變數儲存了先前讀取的副本，而GetFoundedText已經被清除。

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
        UO.ClearSystemJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearsystemjournal-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clearsystemjournal-uoclearsystemjournal--uoclearsystemjournal"></a>
#### `UO.ClearSystemJournal()` — `UO.ClearSystemJournal()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-E#helper-edcc14212f74c013).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteSystemJournal`](ZH-TW-Runtime-Helpers-A#helper-a39e54070f27000e): `bridge.DeleteSystemJournal()`.
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](ZH-TW-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(null)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clearsystemjournal": bridge.DeleteSystemJournal(); SelectJournalEntry(null); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clearuserstatics"></a>

[Українська](UO-Commands-04#entry-api-uo-clearuserstatics) · [Русский](RU-UO-Commands-04#entry-api-uo-clearuserstatics) · [English](EN-UO-Commands-03#entry-api-uo-clearuserstatics) · [Deutsch](DE-UO-Commands-03#entry-api-uo-clearuserstatics) · [Français](FR-UO-Commands-04#entry-api-uo-clearuserstatics) · [Italiano](IT-UO-Commands-03#entry-api-uo-clearuserstatics) · [Español](ES-UO-Commands-03#entry-api-uo-clearuserstatics) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clearuserstatics) · [日本語](JA-UO-Commands-04#entry-api-uo-clearuserstatics) · [한국어](KO-UO-Commands-04#entry-api-uo-clearuserstatics)

<a name="entry-api-uo-clearuserstatics-uoclearuserstatics"></a>
## UO.ClearUserStatics

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clearuserstatics-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClearUserStatics();
```

刪除所有使用者靜態運行時條目和本機靜態管理器物件。

<a name="entry-api-uo-clearuserstatics-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-clearuserstatics-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="entry-api-uo-clearuserstatics-行為"></a>
### 行為

- State.UserStatics和管理器物件被清除。上傳的地圖檔案和真實伺服器項目不會被刪除。

<a name="entry-api-uo-clearuserstatics-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clearuserstatics-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClearUserStatics");
UO.ClearUserStatics();
```

<a name="entry-api-uo-clearuserstatics-1清除狀態-直接腳本"></a>
#### 1。清除狀態-直接腳本

**參數與執行流程：**

- 刪除所有使用者靜態運行時條目和本機靜態管理器物件。

```csharp
UO.ClearUserStatics();
```

<a name="entry-api-uo-clearuserstatics-2設定後清除-腳本功能"></a>
#### 2。設定後清除-腳本功能

**參數與執行流程：**

- 在目前儲存格上新增本機靜態，然後刪除所有自訂靜態。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var localStatic = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.WorldNum());
    UO.ClearUserStatics();
    return null;
}
```

<a name="entry-api-uo-clearuserstatics-3重新清除---腳本類"></a>
#### 3。重新清除 - 腳本類

**參數與執行流程：**

- 清除空集是可以接受的，並且不會建立新設定。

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
        UO.ClearUserStatics();
        UO.ClearUserStatics();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clearuserstatics-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clearuserstatics-uoclearuserstatics--uoclearuserstatics"></a>
#### `UO.ClearUserStatics()` — `UO.ClearUserStatics()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-5#helper-5cd902a7b12af474).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearUserStatics`](ZH-TW-Runtime-Helpers-2#helper-2d31e6881aa2ee90): `bridge.ClearUserStatics()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clearuserstatics": state.UserStatics.Clear(); bridge.ClearUserStatics(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-click"></a>

[Українська](UO-Commands-04#entry-api-uo-click) · [Русский](RU-UO-Commands-04#entry-api-uo-click) · [English](EN-UO-Commands-03#entry-api-uo-click) · [Deutsch](DE-UO-Commands-04#entry-api-uo-click) · [Français](FR-UO-Commands-04#entry-api-uo-click) · [Italiano](IT-UO-Commands-04#entry-api-uo-click) · [Español](ES-UO-Commands-04#entry-api-uo-click) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-click) · [日本語](JA-UO-Commands-04#entry-api-uo-click) · [한국어](KO-UO-Commands-04#entry-api-uo-click)

<a name="entry-api-uo-click-uoclick"></a>
## UO.Click

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-click-c-簽章"></a>
### C# 簽章

```csharp
void UO.Click(object? name);
```

透過 GameActions.SingleClick 發送物件的點選。

<a name="entry-api-uo-click-參數"></a>
### 參數

- `name` — 物件的序號或支援的 self/backpack/lasttarget/saved 物件名稱；數字字串和 0x 字串由執行時間解析。

<a name="entry-api-uo-click-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="entry-api-uo-click-行為"></a>
### 行為

- Click透過ObjectChecked解析連結。 ClickOnObject 首先使用serial 的Arg 并调用Click(int)。這是對物品簽名/資訊的請求，而不是 DoubleClick 或物品的使用。伺服器響應是異步的。

<a name="entry-api-uo-click-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-click-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.Click");
UO.Click("self");
```

<a name="entry-api-uo-click-1點擊人物-直接腳本"></a>
#### 1。點擊人物-直接腳本

**參數與執行流程：**

- 點選一下就會傳送到self。

```csharp
UO.Click("self");
```

<a name="entry-api-uo-click-2點擊最後一個目標-腳本功能"></a>
#### 2。點擊最後一個目標-腳本功能

**參數與執行流程：**

- 在發送之前，會檢查目標的本地存在性。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.Click(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-click-3他們會點擊背包-腳本類"></a>
#### 3。他們會點擊背包-腳本類

**參數與執行流程：**

- 點擊背包不會像雙擊那樣打開它。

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
        var bag = UO.Backpack();
        if (Truth(bag != 0))
        {
            UO.Click(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-click-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-click-uoclickname--uoclickany"></a>
#### `UO.Click(name)` — `UO.Click(Any)`

**參數:** `name` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Click`](ZH-TW-Runtime-Helpers-4#helper-49dc839cfccb5dba).
- [`InjectionScript.Runtime.InjectionApiUO.ObjectChecked`](ZH-TW-Runtime-Helpers-E#helper-e3fd377b33eb7902): `ObjectChecked(name, id => Click(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.Click`](ZH-TW-Runtime-Helpers-C#helper-c3c0e744ec0ddecc): `Click(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clickonobject"></a>

[Українська](UO-Commands-04#entry-api-uo-clickonobject) · [Русский](RU-UO-Commands-04#entry-api-uo-clickonobject) · [English](EN-UO-Commands-03#entry-api-uo-clickonobject) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clickonobject) · [Français](FR-UO-Commands-04#entry-api-uo-clickonobject) · [Italiano](IT-UO-Commands-04#entry-api-uo-clickonobject) · [Español](ES-UO-Commands-04#entry-api-uo-clickonobject) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clickonobject) · [日本語](JA-UO-Commands-04#entry-api-uo-clickonobject) · [한국어](KO-UO-Commands-04#entry-api-uo-clickonobject)

<a name="entry-api-uo-clickonobject-uoclickonobject"></a>
## UO.ClickOnObject

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clickonobject-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClickOnObject(object? objID);
```

透過 GameActions.SingleClick 發送物件的點選。

<a name="entry-api-uo-clickonobject-參數"></a>
### 參數

- `objID` — 物件的序號或支援的 self/backpack/lasttarget/saved 物件名稱；數字字串和 0x 字串由執行時間解析。

<a name="entry-api-uo-clickonobject-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="entry-api-uo-clickonobject-行為"></a>
### 行為

- Click透過ObjectChecked解析連結。 ClickOnObject 首先使用serial 的Arg 并调用Click(int)。這是對物品簽名/資訊的請求，而不是 DoubleClick 或物品的使用。伺服器響應是異步的。

<a name="entry-api-uo-clickonobject-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clickonobject-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClickOnObject");
UO.ClickOnObject("self");
```

<a name="entry-api-uo-clickonobject-1點擊人物-直接腳本"></a>
#### 1。點擊人物-直接腳本

**參數與執行流程：**

- 點選一下就會傳送到self。

```csharp
UO.ClickOnObject("self");
```

<a name="entry-api-uo-clickonobject-2點擊最後一個目標-腳本功能"></a>
#### 2。點擊最後一個目標-腳本功能

**參數與執行流程：**

- 在發送之前，會檢查目標的本地存在性。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClickOnObject(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clickonobject-3他們會點擊背包-腳本類"></a>
#### 3。他們會點擊背包-腳本類

**參數與執行流程：**

- 點擊背包不會像雙擊那樣打開它。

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
        var bag = UO.Backpack();
        if (Truth(bag != 0))
        {
            UO.ClickOnObject(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clickonobject-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clickonobject-uoclickonobjectobjid--uoclickonobjectany"></a>
#### `UO.ClickOnObject(objID)` — `UO.ClickOnObject(Any)`

**參數:** `objID` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-E#helper-e06e1aab57c89ed6).
- [`InjectionScript.Runtime.InjectionApiUO.Click`](ZH-TW-Runtime-Helpers-C#helper-c3c0e744ec0ddecc): `Click(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clickonobject": Click(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clienthide"></a>

[Українська](UO-Commands-04#entry-api-uo-clienthide) · [Русский](RU-UO-Commands-04#entry-api-uo-clienthide) · [English](EN-UO-Commands-03#entry-api-uo-clienthide) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clienthide) · [Français](FR-UO-Commands-04#entry-api-uo-clienthide) · [Italiano](IT-UO-Commands-04#entry-api-uo-clienthide) · [Español](ES-UO-Commands-04#entry-api-uo-clienthide) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clienthide) · [日本語](JA-UO-Commands-04#entry-api-uo-clienthide) · [한국어](KO-UO-Commands-04#entry-api-uo-clienthide)

<a name="entry-api-uo-clienthide-uoclienthide"></a>
## UO.ClientHide

Hide 只在本機隱藏已載入物件，不使用 Hiding 技能。Resend/Resync 清除這種隱藏並還原原先的繪製狀態，重複 Hide 後亦然。物件資料和伺服器 Hidden 旗標不會改變。


[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clienthide-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.ClientHide(object? objID);
```

僅在ClassicUO顯示中隱藏serial已裝載的物品或其他角色，包括容器、紙娃娃和裝備的物品。

<a name="entry-api-uo-clienthide-參數"></a>
### 參數

- `objID` — 特定載入物件的序號：int 或十六進位/十進位字串。這不是graphic/type。對於已儲存的名稱，請使用 GetSerial(name)。此參數為必填項；景象沒有出現。

<a name="entry-api-uo-clienthide-傳回值"></a>
### 傳回值

發送橋指令後int1。歷史結果並不能確認物件的存在：即使對於未知的serial或self，網橋也會輸出失敗，並且運行時返回1。不要使用該值作為隱藏是否成功的測試。相容性元資料顯示object？ 。

<a name="entry-api-uo-clienthide-行為"></a>
### 行為

- 僅需要一個參數。若要使用滑鼠選擇，請使用UO.Hide()。
- Hide(serial) ​​立即作用於已知的載入物件。傳遞特定堆疊/項目的serial，而不是graphic/type。無論數量如何，所選堆疊都會完全隱藏。
- 此項目保留在容器中：數量、擁有者、內容和伺服器狀態不會改變。 FindType/GetContent還能找到。隱藏不是搜尋過濾器、遺留、刪除、隱藏技能或伺服器端不可見性。
- 普通容器、交易視窗和戰利品網格不會繪製隱藏物品，也不接受對其進行點擊/拖曳。當重建並重新開啟視窗且使用相同的載入物件時，該標誌仍存在。
- 裝備的物品從紙娃娃、小槽和角色圖像中消失。它保持裝備狀態：伺服器上的圖層、裝甲和狀態不會改變。隱藏的長袍不再與內衣重疊。管理器中的角色圖像使用相同的標誌進行更新；實際設備清單仍然可用。
- Hide不隱藏自己的性格、土地和靜態。不存在的serial給了一條訊息。隱藏包本身不會關閉已開啟的內容窗口，也不會自動隱藏其中包含的每個項目。
- 目前API中沒有單獨的取消隱藏指令。隱藏屬於已載入的物件實例：將其從客戶端世界中刪除並再次載入（例如，重新連線時）會重置標誌。簡單地關閉/打開箱子並不能保證退回物品。

<a name="entry-api-uo-clienthide-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clienthide-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.ClientHide(0x40001234);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-clienthide-1透過已知的-id-隱藏項目---直接腳本"></a>
#### 1。透過已知的 ID 隱藏項目 - 直接腳本

**參數與執行流程：**

- ObjID 是一個特定的項目，而不是它的type。它從顯示器上消失，保留在容器中。

```csharp
var item = 0x40001234;
if (Truth(UO.Exists(item)))
{
    UO.ClientHide(item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienthide-2隱藏找到的堆疊---腳本函數"></a>
#### 2。隱藏找到的堆疊 - 腳本函數

**參數與執行流程：**

- FindType 搜尋 backpack 中任意顏色的 graphic 0x0EED。返回的serial傳輸給ClientHide；整個堆疊被完全隱藏。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        UO.ClientHide(item);
        UO.Print("Amount is still: " + Convert.ToString(UO.GetQuantity(item)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienthide-3使用命名物件---腳本類"></a>
#### 3。使用命名物件 - 腳本類

**參數與執行流程：**

- GetSerial 解析之前儲存的裝飾名稱。該物品必須先被裝載，例如打開其容器。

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
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.ClientHide(item);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clienthide-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clienthide-uoclienthideobjid--uoclienthideany"></a>
#### `UO.ClientHide(objID)` — `UO.ClientHide(Any)`

**參數:** `objID` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-7#helper-7c38c5d10758ead5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](ZH-TW-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clienthide": bridge.ClientHide(Arg(0)); return InjectionValue.True;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientinfo"></a>

[Українська](UO-Commands-04#entry-api-uo-clientinfo) · [Русский](RU-UO-Commands-04#entry-api-uo-clientinfo) · [English](EN-UO-Commands-03#entry-api-uo-clientinfo) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientinfo) · [Français](FR-UO-Commands-04#entry-api-uo-clientinfo) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientinfo) · [Español](ES-UO-Commands-04#entry-api-uo-clientinfo) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientinfo) · [日本語](JA-UO-Commands-04#entry-api-uo-clientinfo) · [한국어](KO-UO-Commands-04#entry-api-uo-clientinfo)

<a name="entry-api-uo-clientinfo-uoclientinfo"></a>
## UO.ClientInfo

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clientinfo-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.ClientInfo();
```

讀取有關正在運行的客戶端的簡要資訊。

<a name="entry-api-uo-clientinfo-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-clientinfo-傳回值"></a>
### 傳回值

三個string的陣列：[0] - 產品名稱，[1] - 正在運行的客戶端版本，[2] - 客戶端目錄。索引以 0 開頭。這不是字串JSON，也不是字典。

<a name="entry-api-uo-clientinfo-行為"></a>
### 行為

- 資料從RuntimeProductName、RuntimeProductVersion和ClientPath讀取。該命令不會更改任何內容，也不會將任何內容傳送到伺服器。
- 在通用輔助函數中進行索引之前使用 ArrayLength。不要將客戶端資訊與角色統計資料或伺服器版本混淆。
- 讀取有關目前 ClassicUO 客戶端的資訊。

<a name="entry-api-uo-clientinfo-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clientinfo-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.ClientInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-clientinfo-1讀取所有三個字段---直接腳本"></a>
#### 1。讀取所有三個字段 - 直接腳本

**參數與執行流程：**

- 0 - 產品，1 - 版本，2 - 目錄。啟動時取得版本值；在範例中它不是固定的。

```csharp
var info = UO.ClientInfo();
UO.Print("Product: " + info[0]);
UO.Print("Client version: " + info[1]);
UO.Print("Client folder: " + info[2]);
```

<a name="entry-api-uo-clientinfo-2循環遍歷數組---腳本函數"></a>
#### 2。循環遍歷數組 - 腳本函數

**參數與執行流程：**

- ArrayLength 傳回字段數。最後一個有效索引等於長度減去1。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var info = UO.ClientInfo();
    var i = 0;
    while (Truth(i < ArrayLength(info)))
    {
        UO.Print(Convert.ToString(i) + ": " + info[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientinfo-3完整的客戶端簽名檢索功能-腳本類"></a>
#### 3。完整的客戶端簽名檢索功能-腳本類

**參數與執行流程：**

- ClientCaption 傳回標題和版本的字串。原來的數組沒有改變。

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
        UO.Print(ClientCaption());
        return null;
    }

    dynamic ClientCaption()
    {
        var info = UO.ClientInfo();
        if (Truth(ArrayLength(info) < 2))
        {
            return "Client information unavailable";
        }

        return info[0] + " / " + info[1];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientinfo-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clientinfo-uoclientinfo--uoclientinfo"></a>
#### `UO.ClientInfo()` — `UO.ClientInfo()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Array`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-F#helper-f163501b231ae31c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](ZH-TW-Runtime-Helpers-A#helper-a0531e710e3c33a8): `bridge.RuntimeProductName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](ZH-TW-Runtime-Helpers-0#helper-0582d841b89f6032): `bridge.RuntimeProductVersion`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](ZH-TW-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clientinfo":

                    return new InjectionValue(new[]

                    {

                        new InjectionValue(bridge.RuntimeProductName),

                        new InjectionValue(bridge.RuntimeProductVersion),

                        new InjectionValue(bridge.ClientPath)

                    });
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientmarkchar"></a>

[Українська](UO-Commands-04#entry-api-uo-clientmarkchar) · [Русский](RU-UO-Commands-04#entry-api-uo-clientmarkchar) · [English](EN-UO-Commands-03#entry-api-uo-clientmarkchar) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientmarkchar) · [Français](FR-UO-Commands-04#entry-api-uo-clientmarkchar) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientmarkchar) · [Español](ES-UO-Commands-04#entry-api-uo-clientmarkchar) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientmarkchar) · [日本語](JA-UO-Commands-04#entry-api-uo-clientmarkchar) · [한국어](KO-UO-Commands-04#entry-api-uo-clientmarkchar)

<a name="entry-api-uo-clientmarkchar-uoclientmarkchar"></a>
## UO.ClientMarkChar

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clientmarkchar-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClientMarkChar(object? actionIndex, object? id);
```

更新客戶端標籤LastTarget和/或LastAttack。

<a name="entry-api-uo-clientmarkchar-參數"></a>
### 參數

- `actionIndex` - int: 1 - LastTarget; 2 - LastAttack； 3 - 兩者皆有。其他值列印錯誤。
- `id` — 物件的序號或支援的 self/backpack/lasttarget/saved 物件名稱；數字字串和 0x 字串由執行時間解析。

<a name="entry-api-uo-clientmarkchar-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="entry-api-uo-clientmarkchar-行為"></a>
### 行為

- ClientMarkChar 修改已儲存的目標而不發送攻擊或回應伺服器目標。後續命令可以使用新標籤。

<a name="entry-api-uo-clientmarkchar-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clientmarkchar-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClientMarkChar");
UO.ClientMarkChar(1, "self");
```

<a name="entry-api-uo-clientmarkchar-1更新lasttarget---直接腳本"></a>
#### 1。更新LastTarget - 直接腳本

**參數與執行流程：**

- 保存的目標成為你自己的角色。

```csharp
UO.ClientMarkChar(1,"self");
```

<a name="entry-api-uo-clientmarkchar-2更新兩個標籤---腳本函數"></a>
#### 2。更新兩個標籤 - 腳本函數

**參數與執行流程：**

- 後一個目標用於兩個客戶端標記。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClientMarkChar(3, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientmarkchar-3不正確的操作---腳本類"></a>
#### 3。不正確的操作 - 腳本類

**參數與執行流程：**

- 零不是操作集的一部分，會導致錯誤訊息。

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
        UO.ClientMarkChar(0, "self");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientmarkchar-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clientmarkchar-uoclientmarkcharactionindex-id--uoclientmarkcharanyany"></a>
#### `UO.ClientMarkChar(actionIndex, id)` — `UO.ClientMarkChar(Any,Any)`

**參數:** `actionIndex` (Any), `id` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ClientMarkChar`](ZH-TW-Runtime-Helpers-C#helper-c93867236dc9ea37).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientMarkChar`](ZH-TW-Runtime-Helpers-3#helper-385eb9360b147d46): `bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(actionIndex)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)

            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientpath"></a>

[Українська](UO-Commands-04#entry-api-uo-clientpath) · [Русский](RU-UO-Commands-04#entry-api-uo-clientpath) · [English](EN-UO-Commands-03#entry-api-uo-clientpath) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientpath) · [Français](FR-UO-Commands-04#entry-api-uo-clientpath) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientpath) · [Español](ES-UO-Commands-04#entry-api-uo-clientpath) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientpath) · [日本語](JA-UO-Commands-04#entry-api-uo-clientpath) · [한국어](KO-UO-Commands-04#entry-api-uo-clientpath)

<a name="entry-api-uo-clientpath-uoclientpath"></a>
## UO.ClientPath

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clientpath-c-簽章"></a>
### C# 簽章

```csharp
string UO.ClientPath();
```

返回客戶端安裝/可執行目錄。

<a name="entry-api-uo-clientpath-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-clientpath-傳回值"></a>
### 傳回值

string — 目錄路徑。它不是bool，不是數組，也不是ID。空路徑表示該值不可用；不要將其用作預設的當前工作資料夾。

<a name="entry-api-uo-clientpath-行為"></a>
### 行為

- 閱讀 CUOEnviroment.ExecutablePath。這不是駕駛路線、航路點清單、腳本資料夾或遊戲資料的路徑。
- 此命令僅讀取路徑，不開啟、建立或儲存任何內容。不應假定尾部分隔符號；如果需要，幫助器範例會新增它。
- 名稱是遊戲/客戶端名稱API，拼寫為UO。 ClientPath 返回客戶端目錄，ClientProfilePath 返回活動設定檔目錄。

<a name="entry-api-uo-clientpath-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clientpath-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.ClientPath();
UO.Print("ClientPath: " + Convert.ToString(result));
```

<a name="entry-api-uo-clientpath-1讀取路徑-直接腳本"></a>
#### 1。讀取路徑-直接腳本

**參數與執行流程：**

- 沒有爭論。資料夾 - 字串；空值單獨處理。

```csharp
var folder = UO.ClientPath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientpath-2將客戶端資料夾與設定檔資料夾進行比較---腳本功能"></a>
#### 2。將客戶端資料夾與設定檔資料夾進行比較 - 腳本功能

**參數與執行流程：**

- 這些資料夾有不同的用途。該腳本輸出這兩行，而不更改配置或設定檔。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientpath-3用於建立檔案路徑的完整功能---腳本類"></a>
#### 3。用於建立檔案路徑的完整功能 - 腳本類

**參數與執行流程：**

- ChildPath 完整顯示：folder 是結果目錄，leaf 是檔案名稱。這是給定名稱的字串連接，而不是通用路徑規範化器。
- 檔案未被建立或讀取；首先，您可以檢查結果字串。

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
        var folder = UO.ClientPath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientpath-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clientpath-uoclientpath--uoclientpath"></a>
#### `UO.ClientPath()` — `UO.ClientPath()`

**參數:** 沒有參數。

**結果:** `string` / `String`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-C#helper-cd6115196f08b7e0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](ZH-TW-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clientpath": return new InjectionValue(bridge.ClientPath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientprint"></a>

[Українська](UO-Commands-04#entry-api-uo-clientprint) · [Русский](RU-UO-Commands-04#entry-api-uo-clientprint) · [English](EN-UO-Commands-03#entry-api-uo-clientprint) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientprint) · [Français](FR-UO-Commands-04#entry-api-uo-clientprint) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientprint) · [Español](ES-UO-Commands-04#entry-api-uo-clientprint) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientprint) · [日本語](JA-UO-Commands-04#entry-api-uo-clientprint) · [한국어](KO-UO-Commands-04#entry-api-uo-clientprint)

<a name="entry-api-uo-clientprint-uoclientprint"></a>
## UO.ClientPrint

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clientprint-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClientPrint(object? text);
```

顯示有​​關腳本進度或停止條件的本機訊息。你可以看到它，而不是其他玩家。

<a name="entry-api-uo-clientprint-參數"></a>
### 參數

<a name="entry-api-uo-clientprint-傳回值"></a>
### 傳回值

對返回類型為`void`的方法的呼叫被編寫為獨立語句C#；無法分配或檢查結果。完成聲明並不構成遊戲伺服器的確認。

<a name="entry-api-uo-clientprint-行為"></a>
### 行為

- 該訊息將發送到遊戲視窗的左下區域和本地日誌。輸出 IDE 中提供了副本。在管理員的常規日誌中，啟用腳本訊息過濾器：該條目在沒有遊戲視窗的情況下可用。伺服器系統訊息過濾器不會選擇此類記錄。網路語音包不傳送。頭部上方的銘文是UO.CharPrint。
- `UO.Print` 在遊戲訊息日誌中新增一個條目：先讀取或儲存所需的搜尋字串/結果，然後記錄診斷訊息。在快速循環中，在發生變更時而不是每次迭代時記錄訊息。
- 使用此腳本運行時的系統訊息的顏色：最初 0x0440, 變化 UO.ConColor。這是本地條目；命令名稱並不意味著發送到伺服器。
- [UO.Print](ZH-TW-UO-Commands-18#entry-api-uo-print) · [UO.CharPrint](ZH-TW-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](ZH-TW-UO-Commands-19#entry-api-uo-say) · [UO.ConColor](ZH-TW-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-clientprint-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clientprint-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式，沒有傳回值（`void`）。訊息文字直接出現在呼叫中。

```csharp
UO.ClientPrint("Hello from C#");
```

<a name="entry-api-uo-clientprint-1簡短報告-直接腳本"></a>
#### 1。簡短報告-直接腳本

**參數與執行流程：**

- processed=12 — 已處理項目的演示數量。 Convert.ToString 將其轉換為字串。這個例子只報告了一個數字；它不傳送物件本身。

```csharp
var processed = 12;
UO.ClientPrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-clientprint-2過載警告---腳本函數"></a>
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
        UO.ClientPrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientprint-3僅報告體重變化---腳本類"></a>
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
            UO.ClientPrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientprint-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clientprint-uoclientprinttext--uoclientprintany"></a>
#### `UO.ClientPrint(text)` — `UO.ClientPrint(Any)`

**參數:** `text` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-F#helper-fb3378221a657d3f).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientprintex"></a>

[Українська](UO-Commands-04#entry-api-uo-clientprintex) · [Русский](RU-UO-Commands-04#entry-api-uo-clientprintex) · [English](EN-UO-Commands-03#entry-api-uo-clientprintex) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientprintex) · [Français](FR-UO-Commands-04#entry-api-uo-clientprintex) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientprintex) · [Español](ES-UO-Commands-04#entry-api-uo-clientprintex) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientprintex) · [日本語](JA-UO-Commands-04#entry-api-uo-clientprintex) · [한국어](KO-UO-Commands-04#entry-api-uo-clientprintex)

<a name="entry-api-uo-clientprintex-uoclientprintex"></a>
## UO.ClientPrintEx

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clientprintex-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClientPrintEx(object? senderID, object? color, object? font, object? text);
```

在載入的物件上方建立只有您可見的銘文：例如，所選目標的標記或角色上方的警告。這不是角色的講話或遊戲視窗底部的消息。

<a name="entry-api-uo-clientprintex-參數"></a>
### 參數

- `senderID` 是物件的序列，而不是 graphic/type 或座標。三參數形式的UO.CharPrint還可以理解self、lasttarget和儲存的物件名稱。對於UO.ClientPrintEx中的SenderID，請使用數字，例如UO.Hex2Int(UO.GetSerial("self")）；字串別名不會被解析為物件。
- `color` 是UO hue，而不是RGB。取該數字的最低有效16位； 0x0044就是一個例子。 -1 變成 0xFFFF 而不是「任何顏色」的意思。這裡沒有使用顏色ConColor。
- `font` — 字型編號UO，而非磅值或 Windows 字型名稱。數量限制在0..255範圍內；特定字體的可用性取決於遊戲檔案。在範例中，3 是普通字體編號。

<a name="entry-api-uo-clientprintex-傳回值"></a>
### 傳回值

對返回類型為`void`的方法的呼叫被編寫為獨立語句C#；無法分配或檢查結果。完成聲明並不構成遊戲伺服器的確認。

<a name="entry-api-uo-clientprintex-行為"></a>
### 行為

- 該物件必須存在於載入的世界中且不能被刪除；不會繪製空白文字或遺失的目標。該命令不會從伺服器下載物件。伺服器和其他玩家不會收到此訊息。沒有遊戲窗口，世界上就看不到銘文；它不能取代管理器的系統日誌。
- UO.CharPrint(color, msg) 選擇他的角色。 UO.CharPrint(id, color, msg) 選擇指定物件。兩種形式都使用字體3。 UO.ClientPrintEx 需要按 SenderID、Color、Font、Text 順序排列的所有四個參數。
- 字體編號是 UO，而不是磅值或 Windows 字體名稱。數量限制在0..255範圍內；特定字體的可用性取決於遊戲檔案。在範例中，3 是普通字體編號。
- GetSerial 傳回十六進位字串。 Hex2Int 將其轉換為 int，然後與數字0 進行比較；字串「0x00000000」不能被檢查為數字0。
- [UO.Print](ZH-TW-UO-Commands-18#entry-api-uo-print) · [UO.CharPrint](ZH-TW-UO-Commands-03#entry-api-uo-charprint) · [UO.ClientPrintEx](ZH-TW-UO-Commands-03#entry-api-uo-clientprintex) · [UO.AddToSystemJournalEx](ZH-TW-UO-Commands-01#entry-api-uo-addtosystemjournalex)

<a name="entry-api-uo-clientprintex-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clientprintex-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClientPrintEx");
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="entry-api-uo-clientprintex-1-uoclientprintex---1---直接脚本"></a>
#### 1。 UO.ClientPrintEx - 1 - 直接脚本

**參數與執行流程：**

- 第一種形式 CharPrint 將 Ready 置於其字元上方。 ClientPrintEx透過UO.Hex2Int(UO.GetSerial("self")接收它serial）並明確地將字體傳遞給3。銘文不包含任何遊戲模式。
- GetSerial 傳回十六進位字串。 Hex2Int 將其轉換為 int，然後與數字0 進行比較；字串「0x00000000」不能被檢查為數字0。

```csharp
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="entry-api-uo-clientprintex-2-uoclientprintex--2--腳本函數"></a>
#### 2。 UO.ClientPrintEx — 2 — 腳本函數

**參數與執行流程：**

- 目標 — 最後一個目標的serial。零意味著在此範例中沒有要標記的人。選定目標 - 僅本機簽章：目標未受到攻擊且活動伺服器目標未填入。
- GetSerial 傳回十六進位字串。 Hex2Int 將其轉換為 int，然後與數字0 進行比較；字串「0x00000000」不能被檢查為數字0。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientprintex-3-uoclientprintex---3---場景類"></a>
#### 3。 UO.ClientPrintEx - 3 - 場景類

**參數與執行流程：**

- ShowWeightWarning 在下面完整聲明。她將重量與已知的正極限進行比較，只有在超載時才重寫她的角色；不會扔掉任何東西。轉換。 ToString 將權重轉換為文字。
- GetSerial 傳回十六進位字串。 Hex2Int 將其轉換為 int，然後與數字0 進行比較；字串「0x00000000」不能被檢查為數字0。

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
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientprintex-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clientprintex-uoclientprintexsenderid-color-font-text--uoclientprintexanyanyanyany"></a>
#### `UO.ClientPrintEx(senderID, color, font, text)` — `UO.ClientPrintEx(Any,Any,Any,Any)`

**參數:** `senderID` (Any), `color` (Any), `font` (Any), `text` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-7#helper-70cefee220f133ae).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrintEx`](ZH-TW-Runtime-Helpers-B#helper-bbd923faacaec229): `bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(3)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clientprintex":

                    bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientprofilepath"></a>

[Українська](UO-Commands-04#entry-api-uo-clientprofilepath) · [Русский](RU-UO-Commands-04#entry-api-uo-clientprofilepath) · [English](EN-UO-Commands-04#entry-api-uo-clientprofilepath) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientprofilepath) · [Français](FR-UO-Commands-04#entry-api-uo-clientprofilepath) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientprofilepath) · [Español](ES-UO-Commands-04#entry-api-uo-clientprofilepath) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientprofilepath) · [日本語](JA-UO-Commands-04#entry-api-uo-clientprofilepath) · [한국어](KO-UO-Commands-04#entry-api-uo-clientprofilepath)

<a name="entry-api-uo-clientprofilepath-uoclientprofilepath"></a>
## UO.ClientProfilePath

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clientprofilepath-c-簽章"></a>
### C# 簽章

```csharp
string UO.ClientProfilePath();
```

傳回目前客戶端設定檔目錄。

<a name="entry-api-uo-clientprofilepath-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-clientprofilepath-傳回值"></a>
### 傳回值

string — 目錄路徑。它不是bool，不是數組，也不是ID。空路徑表示該值不可用；不要將其用作預設的當前工作資料夾。

<a name="entry-api-uo-clientprofilepath-行為"></a>
### 行為

- 讀取ProfileManager.ProfilePath；如果尚未選擇配置文件，則返回空字串。通話本身不會建立設定文件，也不會傳輸設定。
- 此命令僅讀取路徑，不開啟、建立或儲存任何內容。不應假定尾部分隔符號；如果需要，幫助器範例會新增它。
- 名稱是遊戲/客戶端名稱API，拼寫為UO。 ClientPath 返回客戶端目錄，ClientProfilePath 返回活動設定檔目錄。

<a name="entry-api-uo-clientprofilepath-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clientprofilepath-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.ClientProfilePath();
UO.Print("ClientProfilePath: " + Convert.ToString(result));
```

<a name="entry-api-uo-clientprofilepath-1讀取路徑-直接腳本"></a>
#### 1。讀取路徑-直接腳本

**參數與執行流程：**

- 沒有爭論。資料夾 - 字串；空值單獨處理。

```csharp
var folder = UO.ClientProfilePath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientprofilepath-2將客戶端資料夾與設定檔資料夾進行比較---腳本功能"></a>
#### 2。將客戶端資料夾與設定檔資料夾進行比較 - 腳本功能

**參數與執行流程：**

- 這些資料夾有不同的用途。該腳本輸出這兩行，而不更改配置或設定檔。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientprofilepath-3用於建立檔案路徑的完整功能---腳本類"></a>
#### 3。用於建立檔案路徑的完整功能 - 腳本類

**參數與執行流程：**

- ChildPath 完整顯示：folder 是結果目錄，leaf 是檔案名稱。這是給定名稱的字串連接，而不是通用路徑規範化器。
- 檔案未被建立或讀取；首先，您可以檢查結果字串。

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
        var folder = UO.ClientProfilePath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientprofilepath-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clientprofilepath-uoclientprofilepath--uoclientprofilepath"></a>
#### `UO.ClientProfilePath()` — `UO.ClientProfilePath()`

**參數:** 沒有參數。

**結果:** `string` / `String`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-A#helper-a7ddadfc918f28b2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](ZH-TW-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "shardpath":

                case "clientprofilepath": return new InjectionValue(bridge.CurrentProfilePath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientrequestobjecttarget"></a>

[Українська](UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Русский](RU-UO-Commands-05#entry-api-uo-clientrequestobjecttarget) · [English](EN-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Français](FR-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Español](ES-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientrequestobjecttarget) · [日本語](JA-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [한국어](KO-UO-Commands-04#entry-api-uo-clientrequestobjecttarget)

<a name="entry-api-uo-clientrequestobjecttarget-uoclientrequestobjecttarget"></a>
## UO.ClientRequestObjectTarget

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clientrequestobjecttarget-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClientRequestObjectTarget();
```

開啟本地十字準線以手動選擇項目或角色。

<a name="entry-api-uo-clientrequestobjecttarget-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-clientrequestobjecttarget-傳回值"></a>
### 傳回值

void - 無回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。元資料object？對於相容的形式不會改變實際結果void。

<a name="entry-api-uo-clientrequestobjecttarget-行為"></a>
### 行為

- 該運行時的先前結果將會重設。該命令立即返回，無需等待單擊。
- 結果在WaitForClientTargetResponse或ClientTargetResponsePresent之後讀取ClientTargetResponse。
- 停止正在運行的過程會刪除最近幀中屬於它的範圍。如果另一個請求已經替換了遊標，則取消它不受影響。
- 一個客戶端介面十字準線不能同時用於兩個獨立的手動選擇。在處理完前一個請求之前，請勿啟動新請求。

<a name="entry-api-uo-clientrequestobjecttarget-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clientrequestobjecttarget-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClientRequestObjectTarget");
UO.ClientRequestObjectTarget();
```

<a name="entry-api-uo-clientrequestobjecttarget-1選擇一個項目或角色---直接腳本"></a>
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

<a name="entry-api-uo-clientrequestobjecttarget-2取消是一個回應但不是一個物件---腳本函數"></a>
#### 2。取消是一個回應，但不是一個物件 - 腳本函數

**參數與執行流程：**

- CancelTarget取消本地選擇；回呼返回空結果。
- ClientTargetResponsePresent 給出1，但陣列的長度為0。在未檢查長度的情況下請勿訪問結果[0]。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestObjectTarget();
    UO.CancelTarget();
    if (Truth(UO.ClientTargetResponsePresent()))
    {
        var result = UO.ClientTargetResponse();
        UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientrequestobjecttarget-3選擇物件並儲存命名參考---腳本類"></a>
#### 3。選擇物件並儲存命名參考 - 腳本類

**參數與執行流程：**

- 回應包含五個欄位；serial 在結果[0]中。超时和取消不会产生可用的serial。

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
        UO.ClientRequestObjectTarget();
        if (UO.WaitForClientTargetResponse(5000) == 0)
            return false;
        var result = UO.ClientTargetResponse();
        if (((object? [])result).Length != 5 || Convert.ToInt32(result[0]) == 0)
            return false;
        UO.AddObject("selected_object", result[0]);
        UO.Print($"Saved object: {UO.GetName(result[0])}");
        return true;
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientrequestobjecttarget-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clientrequestobjecttarget-uoclientrequestobjecttarget--uoclientrequestobjecttarget"></a>
#### `UO.ClientRequestObjectTarget()` — `UO.ClientRequestObjectTarget()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-8#helper-80310dd9ab0dcfee).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](ZH-TW-Runtime-Helpers-2#helper-2468e7f368bf3a7c): `bridge.RequestClientTarget(false)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clientrequestobjecttarget": bridge.RequestClientTarget(false); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientrequesttiletarget"></a>

[Українська](UO-Commands-05#entry-api-uo-clientrequesttiletarget) · [Русский](RU-UO-Commands-05#entry-api-uo-clientrequesttiletarget) · [English](EN-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Français](FR-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Español](ES-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientrequesttiletarget) · [日本語](JA-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [한국어](KO-UO-Commands-04#entry-api-uo-clientrequesttiletarget)

<a name="entry-api-uo-clientrequesttiletarget-uoclientrequesttiletarget"></a>
## UO.ClientRequestTileTarget

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clientrequesttiletarget-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClientRequestTileTarget();
```

開啟本地十字線以手動選擇點/圖塊或物件。

<a name="entry-api-uo-clientrequesttiletarget-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-clientrequesttiletarget-傳回值"></a>
### 傳回值

void - 無回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。元資料object？對於相容的形式不會改變實際結果void。

<a name="entry-api-uo-clientrequesttiletarget-行為"></a>
### 行為

- 該運行時的先前結果將會重設。該命令立即返回，無需等待單擊。
- 結果在WaitForClientTargetResponse或ClientTargetResponsePresent之後讀取ClientTargetResponse。
- 停止正在運行的過程會刪除最近幀中屬於它的範圍。如果另一個請求已經替換了遊標，則取消它不受影響。
- 一個客戶端介面十字準線不能同時用於兩個獨立的手動選擇。在處理完前一個請求之前，請勿啟動新請求。

<a name="entry-api-uo-clientrequesttiletarget-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clientrequesttiletarget-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClientRequestTileTarget");
UO.ClientRequestTileTarget();
```

<a name="entry-api-uo-clientrequesttiletarget-1讀取所選圖塊的座標---直接腳本"></a>
#### 1。讀取所選圖塊的座標 - 直接腳本

**參數與執行流程：**

- 結果[1] - graphic，結果[2]/[3]/[4] - X/Y/Z。世界圖塊serial的結果[0]等於0。
- 類型、座標和 serial 是單獨的字段。該數組中沒有靜態層索引。

```csharp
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

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientrequesttiletarget-2儲存選定單元格的座標---腳本函數"></a>
#### 2。儲存選定單元格的座標 - 腳本函數

**參數與執行流程：**

- 對於單元格，X/Y/Z 位於字段2/3/4 中。全球商店字串； graphic 和 serial 不取代此處的座標。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestTileTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    var selection = (object? [])UO.ClientTargetResponse();
    if (selection.Length != 5)
        return false;
    UO.SetGlobal("route.x", Convert.ToString(selection[2]));
    UO.SetGlobal("route.y", Convert.ToString(selection[3]));
    UO.SetGlobal("route.z", Convert.ToString(selection[4]));
    return true;
    return null;
}
```

<a name="entry-api-uo-clientrequesttiletarget-3中止本機儲存格選擇---腳本類"></a>
#### 3。中止本機儲存格選擇 - 腳本類

**參數與執行流程：**

- CancelTarget 覆蓋本地遊標。取消後出現回調並不代表選擇成功。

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
        UO.ClientRequestTileTarget();
        await WaitAsync(1000);
        UO.CancelTarget();
        if (UO.ClientTargetResponsePresent() != 0)
        {
            var result = (object? [])UO.ClientTargetResponse();
            UO.Print($"Response after cancel: {result.Length} fields");
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientrequesttiletarget-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clientrequesttiletarget-uoclientrequesttiletarget--uoclientrequesttiletarget"></a>
#### `UO.ClientRequestTileTarget()` — `UO.ClientRequestTileTarget()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-D#helper-d4ab0f2e13bebcc3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](ZH-TW-Runtime-Helpers-2#helper-2468e7f368bf3a7c): `bridge.RequestClientTarget(true)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clientrequesttiletarget": bridge.RequestClientTarget(true); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clienttargetresponse"></a>

[Українська](UO-Commands-05#entry-api-uo-clienttargetresponse) · [Русский](RU-UO-Commands-05#entry-api-uo-clienttargetresponse) · [English](EN-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Français](FR-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Italiano](IT-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Español](ES-UO-Commands-04#entry-api-uo-clienttargetresponse) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clienttargetresponse) · [日本語](JA-UO-Commands-04#entry-api-uo-clienttargetresponse) · [한국어](KO-UO-Commands-04#entry-api-uo-clienttargetresponse)

<a name="entry-api-uo-clienttargetresponse-uoclienttargetresponse"></a>
## UO.ClientTargetResponse

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-clienttargetresponse-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.ClientTargetResponse();
```

將最後一個本地ClientRequest*的結果複製到陣列中。

<a name="entry-api-uo-clienttargetresponse-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-clienttargetresponse-傳回值"></a>
### 傳回值

五個數組 int: [0]=serial 目的 （0 在地面/靜態）， [1]=graphic/type, [2]=X, [3]=Y, [4]=Z。在選擇之前、透過新請求重設之後、或在取消或不適當的選擇時傳回空數組。沒有任何 hue、地圖、靜態圖層索引和土地/靜態屬性。這不是具有命名字段的對象。

<a name="entry-api-uo-clienttargetresponse-行為"></a>
### 行為

- 讀取不會消耗結果：可以再次讀取結果。新的 ClientRequest* 取代了它。
- 在存取索引之前始終檢查ArrayLength(結果)=5。

<a name="entry-api-uo-clienttargetresponse-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-clienttargetresponse-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.ClientTargetResponse();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-clienttargetresponse-1選擇一個項目或角色---直接腳本"></a>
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

<a name="entry-api-uo-clienttargetresponse-2讀取所選圖塊的座標---腳本函數"></a>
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

<a name="entry-api-uo-clienttargetresponse-3取消是一個回應但不是一個物件---腳本類"></a>
#### 3。取消是一個回應，但不是一個物件 - 腳本類

**參數與執行流程：**

- CancelTarget取消本地選擇；回呼返回空結果。
- ClientTargetResponsePresent 給出1，但陣列的長度為0。在未檢查長度的情況下請勿訪問結果[0]。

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
        UO.ClientRequestObjectTarget();
        UO.CancelTarget();
        if (Truth(UO.ClientTargetResponsePresent()))
        {
            var result = UO.ClientTargetResponse();
            UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clienttargetresponse-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-clienttargetresponse-uoclienttargetresponse--uoclienttargetresponse"></a>
#### `UO.ClientTargetResponse()` — `UO.ClientTargetResponse()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-3#helper-3c581e99cee5b27f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponse`](ZH-TW-Runtime-Helpers-D#helper-d974c43074e2aa90): `bridge.ClientTargetResponse()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponse":

                    return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


