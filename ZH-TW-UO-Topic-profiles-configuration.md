[Українська](UO-Topic-profiles-configuration) · [Русский](RU-UO-Topic-profiles-configuration) · [English](EN-UO-Topic-profiles-configuration) · [Deutsch](DE-UO-Topic-profiles-configuration) · [Français](FR-UO-Topic-profiles-configuration) · [Italiano](IT-UO-Topic-profiles-configuration) · [Español](ES-UO-Topic-profiles-configuration) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration) · [日本語](JA-UO-Topic-profiles-configuration) · [한국어](KO-UO-Topic-profiles-configuration)

# 設定檔和設定

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

設定檔、儲存設定、全域值和熱鍵。全域運行時值和局部製程變數具有不同的生存期。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| GetProfile | [UO.GetProfile](ZH-TW-UO-Topic-profiles-configuration#uo-getprofile) |
| ProfileName | [UO.ProfileName](ZH-TW-UO-Topic-profiles-configuration#uo-profilename) |
| ProfileShardName | [UO.ProfileShardName](ZH-TW-UO-Topic-profiles-configuration#uo-profileshardname) |
| ChangeProfile | [UO.ChangeProfile](ZH-TW-UO-Topic-profiles-configuration#uo-changeprofile) |
| ExtChangeProfile | [UO.ExtChangeProfile](ZH-TW-UO-Topic-profiles-configuration#uo-extchangeprofile) |
| ResetProfile | [UO.ResetProfile](ZH-TW-UO-Topic-profiles-configuration#uo-resetprofile) |
| SaveConfig | [UO.SaveConfig](ZH-TW-UO-Topic-profiles-configuration#uo-saveconfig) |
| Global Variables | [UO.GetGlobal](ZH-TW-UO-Topic-profiles-configuration#uo-getglobal) · [UO.SetGlobal](ZH-TW-UO-Topic-profiles-configuration#uo-setglobal) · [UO.GListGet](ZH-TW-UO-Topic-profiles-configuration#uo-glistget) · [UO.GListSet](ZH-TW-UO-Topic-profiles-configuration#uo-glistset) · [UO.GListSize](ZH-TW-UO-Topic-profiles-configuration#uo-glistsize) |
| EasyUO Variables | [UO.GetEasyUO](ZH-TW-UO-Topic-profiles-configuration#uo-geteasyuo) · [UO.SetEasyUO](ZH-TW-UO-Topic-profiles-configuration#uo-seteasyuo) |
| MUL Path | [UO.SetMulPath](ZH-TW-UO-Topic-profiles-configuration#uo-setmulpath) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 型材

[UO.GetProfile](ZH-TW-UO-Topic-profiles-configuration#uo-getprofile) · [UO.ProfileName](ZH-TW-UO-Topic-profiles-configuration#uo-profilename) · [UO.ProfileShardName](ZH-TW-UO-Topic-profiles-configuration#uo-profileshardname) · [UO.ChangeProfile](ZH-TW-UO-Topic-profiles-configuration#uo-changeprofile) · [UO.ExtChangeProfile](ZH-TW-UO-Topic-profiles-configuration#uo-extchangeprofile) · [UO.ResetProfile](ZH-TW-UO-Topic-profiles-configuration#uo-resetprofile) · [UO.SaveConfig](ZH-TW-UO-Topic-profiles-configuration#uo-saveconfig) · [UO.ReqProfile](ZH-TW-UO-Topic-profiles-configuration#uo-reqprofile) · [UO.ClientProfilePath](ZH-TW-UO-Topic-profiles-configuration#uo-clientprofilepath) · [UO.ClientPath](ZH-TW-UO-Topic-profiles-configuration#uo-clientpath) · [UO.SetMulPath](ZH-TW-UO-Topic-profiles-configuration#uo-setmulpath)

### 全域變數

[UO.GetGlobal](ZH-TW-UO-Topic-profiles-configuration#uo-getglobal) · [UO.SetGlobal](ZH-TW-UO-Topic-profiles-configuration#uo-setglobal) · [UO.GetEasyUO](ZH-TW-UO-Topic-profiles-configuration#uo-geteasyuo) · [UO.SetEasyUO](ZH-TW-UO-Topic-profiles-configuration#uo-seteasyuo) · [UO.GListClear](ZH-TW-UO-Topic-profiles-configuration#uo-glistclear) · [UO.GListGet](ZH-TW-UO-Topic-profiles-configuration#uo-glistget) · [UO.GListPosName](ZH-TW-UO-Topic-profiles-configuration#uo-glistposname) · [UO.GListPosValue](ZH-TW-UO-Topic-profiles-configuration#uo-glistposvalue) · [UO.GListSet](ZH-TW-UO-Topic-profiles-configuration#uo-glistset) · [UO.GListSize](ZH-TW-UO-Topic-profiles-configuration#uo-glistsize)

### 熱鍵/設定

[UO.LoadHotkeys](ZH-TW-UO-Topic-profiles-configuration#uo-loadhotkeys) · [UO.SaveHotkeys](ZH-TW-UO-Topic-profiles-configuration#uo-savehotkeys) · [UO.Set](ZH-TW-UO-Topic-profiles-configuration#uo-set) · [UO.SetDefault](ZH-TW-UO-Topic-profiles-configuration#uo-setdefault)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.GetGlobal

[參數、結果及所有場景](ZH-TW-UO-Topic-profiles-configuration#uo-getglobal)

```csharp
var text = UO.GetGlobal("manual.delay");
var delayMs = 350;
if (Truth(text != "N/A") && Truth(IsNumeric(text)))
{
    var parsed = Val(text);
    if (Truth(parsed >= 50) && Truth(parsed <= 5000))
    {
        delayMs = checked((int)parsed);
    }
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

### UO.SetGlobal

[參數、結果及所有場景](ZH-TW-UO-Topic-profiles-configuration#uo-setglobal)

```csharp
UO.SetGlobal("manual.delay", 350);
UO.SetGlobal("manual.delay", 600);
var text = UO.GetGlobal("manual.delay");
if (Truth(IsNumeric(text)))
{
    await Delay(Val(text));
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

## 完整指令說明

---

<a name="uo-changeprofile"></a>
## UO.ChangeProfile

[Українська](UO-Topic-profiles-configuration#uo-changeprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-changeprofile) · [English](EN-UO-Topic-profiles-configuration#uo-changeprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-changeprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-changeprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-changeprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-changeprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-changeprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-changeprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-changeprofile)

<a name="uo-changeprofile-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.ChangeProfile(object? name);
```

會話斷開連線時變更下一個自客戶端連線的選定設定檔。

<a name="uo-changeprofile-參數"></a>
### 參數

- `name` — 由TryResolveProfileCharacter為所選分片解析的已儲存設定檔/角色名稱。空/未知名稱給出 -4。

<a name="uo-changeprofile-傳回值"></a>
### 傳回值

int: 0 — 選擇已準備好； -2 — 經理會話或連接/遊戲世界處於活動狀態； -3 — 執行多個腳本； -4 - 不允許設定檔名稱/分片。

<a name="uo-changeprofile-行為"></a>
### 行為

- ChangeProfile 傳遞空碎片/字元； ExtChangeProfile 允許明確分片和字元。在管理器會話中，您需要在 ClassicUO Manager 中選擇另一個會話 - 正在執行的會話會儲存其設定檔。
- 如果成功，請儲存並卸載目前設定文件，更改LastServerName，儲存設定並指派下一個字元。連線本身不會啟動； Connect 是單獨呼叫的。

<a name="uo-changeprofile-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-changeprofile-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.ChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-changeprofile-1檢查故障碼-直接腳本"></a>
#### 1。檢查故障碼-直接腳本

**參數與執行流程：**

- 使用實際儲存的設定檔名稱；負代碼描述失敗。

```csharp
var status = UO.ChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="uo-changeprofile-2空名稱---腳本函數"></a>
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

<a name="uo-changeprofile-3選擇成功後連線-腳本類"></a>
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
<a name="uo-changeprofile-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-changeprofile-uochangeprofilename--uochangeprofileany"></a>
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

---

<a name="uo-clientpath"></a>
## UO.ClientPath

[Українська](UO-Topic-profiles-configuration#uo-clientpath) · [Русский](RU-UO-Topic-profiles-configuration#uo-clientpath) · [English](EN-UO-Topic-profiles-configuration#uo-clientpath) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-clientpath) · [Français](FR-UO-Topic-profiles-configuration#uo-clientpath) · [Italiano](IT-UO-Topic-profiles-configuration#uo-clientpath) · [Español](ES-UO-Topic-profiles-configuration#uo-clientpath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-clientpath) · [日本語](JA-UO-Topic-profiles-configuration#uo-clientpath) · [한국어](KO-UO-Topic-profiles-configuration#uo-clientpath)

<a name="uo-clientpath-c-簽章"></a>
### C# 簽章

```csharp
string UO.ClientPath();
```

返回客戶端安裝/可執行目錄。

<a name="uo-clientpath-參數"></a>
### 參數

沒有參數。

<a name="uo-clientpath-傳回值"></a>
### 傳回值

string — 目錄路徑。它不是bool，不是數組，也不是ID。空路徑表示該值不可用；不要將其用作預設的當前工作資料夾。

<a name="uo-clientpath-行為"></a>
### 行為

- 閱讀 CUOEnviroment.ExecutablePath。這不是駕駛路線、航路點清單、腳本資料夾或遊戲資料的路徑。
- 此命令僅讀取路徑，不開啟、建立或儲存任何內容。不應假定尾部分隔符號；如果需要，幫助器範例會新增它。
- 名稱是遊戲/客戶端名稱API，拼寫為UO。 ClientPath 返回客戶端目錄，ClientProfilePath 返回活動設定檔目錄。

<a name="uo-clientpath-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-clientpath-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.ClientPath();
UO.Print("ClientPath: " + Convert.ToString(result));
```

<a name="uo-clientpath-1讀取路徑-直接腳本"></a>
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

<a name="uo-clientpath-2將客戶端資料夾與設定檔資料夾進行比較---腳本功能"></a>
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

<a name="uo-clientpath-3用於建立檔案路徑的完整功能---腳本類"></a>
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
<a name="uo-clientpath-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-clientpath-uoclientpath--uoclientpath"></a>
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

---

<a name="uo-clientprofilepath"></a>
## UO.ClientProfilePath

[Українська](UO-Topic-profiles-configuration#uo-clientprofilepath) · [Русский](RU-UO-Topic-profiles-configuration#uo-clientprofilepath) · [English](EN-UO-Topic-profiles-configuration#uo-clientprofilepath) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-clientprofilepath) · [Français](FR-UO-Topic-profiles-configuration#uo-clientprofilepath) · [Italiano](IT-UO-Topic-profiles-configuration#uo-clientprofilepath) · [Español](ES-UO-Topic-profiles-configuration#uo-clientprofilepath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-clientprofilepath) · [日本語](JA-UO-Topic-profiles-configuration#uo-clientprofilepath) · [한국어](KO-UO-Topic-profiles-configuration#uo-clientprofilepath)

<a name="uo-clientprofilepath-c-簽章"></a>
### C# 簽章

```csharp
string UO.ClientProfilePath();
```

傳回目前客戶端設定檔目錄。

<a name="uo-clientprofilepath-參數"></a>
### 參數

沒有參數。

<a name="uo-clientprofilepath-傳回值"></a>
### 傳回值

string — 目錄路徑。它不是bool，不是數組，也不是ID。空路徑表示該值不可用；不要將其用作預設的當前工作資料夾。

<a name="uo-clientprofilepath-行為"></a>
### 行為

- 讀取ProfileManager.ProfilePath；如果尚未選擇配置文件，則返回空字串。通話本身不會建立設定文件，也不會傳輸設定。
- 此命令僅讀取路徑，不開啟、建立或儲存任何內容。不應假定尾部分隔符號；如果需要，幫助器範例會新增它。
- 名稱是遊戲/客戶端名稱API，拼寫為UO。 ClientPath 返回客戶端目錄，ClientProfilePath 返回活動設定檔目錄。

<a name="uo-clientprofilepath-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-clientprofilepath-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.ClientProfilePath();
UO.Print("ClientProfilePath: " + Convert.ToString(result));
```

<a name="uo-clientprofilepath-1讀取路徑-直接腳本"></a>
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

<a name="uo-clientprofilepath-2將客戶端資料夾與設定檔資料夾進行比較---腳本功能"></a>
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

<a name="uo-clientprofilepath-3用於建立檔案路徑的完整功能---腳本類"></a>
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
<a name="uo-clientprofilepath-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-clientprofilepath-uoclientprofilepath--uoclientprofilepath"></a>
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

---

<a name="uo-extchangeprofile"></a>
## UO.ExtChangeProfile

[Українська](UO-Topic-profiles-configuration#uo-extchangeprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-extchangeprofile) · [English](EN-UO-Topic-profiles-configuration#uo-extchangeprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-extchangeprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-extchangeprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-extchangeprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-extchangeprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-extchangeprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-extchangeprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-extchangeprofile)

<a name="uo-extchangeprofile-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.ExtChangeProfile(object? profileName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName, object? charName);
```

會話斷開連線時變更下一個自客戶端連線的選定設定檔。

<a name="uo-extchangeprofile-參數"></a>
### 參數

- `profileName` — 由TryResolveProfileCharacter為所選分片解析的已儲存設定檔/角色名稱。空/未知名稱給出 -4。
- `shardName` — 可選的分片名稱。空值使用 CurrentProfile.ServerName、World.ServerName 或 LastServerName。
- `charName` - 可選的角色名稱。空值使用已儲存的設定檔名稱。

<a name="uo-extchangeprofile-傳回值"></a>
### 傳回值

int: 0 — 選擇已準備好； -2 — 經理會話或連接/遊戲世界處於活動狀態； -3 — 執行多個腳本； -4 - 不允許設定檔名稱/分片。

<a name="uo-extchangeprofile-行為"></a>
### 行為

- ChangeProfile 傳遞空碎片/字元； ExtChangeProfile 允許明確分片和字元。在管理器會話中，您需要在 ClassicUO Manager 中選擇另一個會話 - 正在執行的會話會儲存其設定檔。
- 如果成功，請儲存並卸載目前設定文件，更改LastServerName，儲存設定並指派下一個字元。連線本身不會啟動； Connect 是單獨呼叫的。

<a name="uo-extchangeprofile-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-extchangeprofile-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.ExtChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-extchangeprofile-1檢查故障碼-直接腳本"></a>
#### 1。檢查故障碼-直接腳本

**參數與執行流程：**

- 使用實際儲存的設定檔名稱；負代碼描述失敗。

```csharp
var status = UO.ExtChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="uo-extchangeprofile-2空名稱---腳本函數"></a>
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

<a name="uo-extchangeprofile-3選擇成功後連線-腳本類"></a>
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
<a name="uo-extchangeprofile-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-extchangeprofile-uoextchangeprofileprofilename--uoextchangeprofileany"></a>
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

<a name="uo-extchangeprofile-uoextchangeprofileprofilename-shardname--uoextchangeprofileanyany"></a>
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

<a name="uo-extchangeprofile-uoextchangeprofileprofilename-shardname-charname--uoextchangeprofileanyanyany"></a>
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

---

<a name="uo-glistclear"></a>
## UO.GListClear

[Українська](UO-Topic-profiles-configuration#uo-glistclear) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistclear) · [English](EN-UO-Topic-profiles-configuration#uo-glistclear) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistclear) · [Français](FR-UO-Topic-profiles-configuration#uo-glistclear) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistclear) · [Español](ES-UO-Topic-profiles-configuration#uo-glistclear) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistclear) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistclear) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistclear)

<a name="uo-glistclear-c-簽章"></a>
### C# 簽章

```csharp
void UO.GListClear();
```

在執行一系列新操作之前清除整個臨時清單。

<a name="uo-glistclear-參數"></a>
### 參數

沒有參數。

<a name="uo-glistclear-傳回值"></a>
### 傳回值

void - 沒有結果。清除後，GListSize()返回0。

<a name="uo-glistclear-行為"></a>
### 行為

- 此清單屬於運行時實例。其他腳本運行有自己的清單。 GList不是共用的跨設定檔儲存空間；這些指令不會寫入文件，也不會進入已儲存的設定檔狀態。新的運行時得到一個空列表。它也不是var/變數聲明，也不是UO.SetGlobal。
- 新名稱添加到末尾。重複不區分大小寫的名稱會取代其原始位置的含義和拼字。閱讀不會刪除任何內容。如果您需要穩定的索引，則無法在搜尋過程中清除或新增記錄。
- 操作是本地的：沒有資料包、沒有物件搜尋、沒有延遲。 Set/Get 依序找出名稱；對於較大的集合，請使用字典。沒有單獨的命令用於刪除該系列中的一個鍵；清除會清除所有條目。

<a name="uo-glistclear-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-glistclear-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.GListClear");
UO.GListClear();
```

<a name="uo-glistclear-1-glistclear---1---直接脚本"></a>
#### 1。 GListClear - 1 - 直接脚本

**參數與執行流程：**

- Clear 消除了這兩個規則，Size 確認了空性。角色的物品保留在原處。

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("Batch rules cleared");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistclear-2-glistclear--2--腳本函數"></a>
#### 2。 GListClear — 2 — 腳本函數

**參數與執行流程：**

- 在新增礦石之前刪除舊規則；搜尋僅顯示帶有 graphic 0x19B9 的新規則。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    UO.GListClear();
    UO.GListSet("ore", 0x19B9);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistclear-3-glistclear---3---場景類"></a>
#### 3。 GListClear - 3 - 場景類

**參數與執行流程：**

- 清除清單後，先前讀入保留的數字仍然可用。此清單已包含 0 條目。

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var retained = UO.GListGet("bandage");
        UO.GListClear();
        UO.Print("Retained graphic: " + Convert.ToString(retained));
        UO.Print("Remaining entries: " + Convert.ToString(UO.GListSize()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistclear-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-glistclear-uoglistclear--uoglistclear"></a>
#### `UO.GListClear()` — `UO.GListClear()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.GListClear`](ZH-TW-Runtime-Helpers-0#helper-0185522eca3ac0ef).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void GListClear() => globalList.Clear();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistget"></a>
## UO.GListGet

[Українська](UO-Topic-profiles-configuration#uo-glistget) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistget) · [English](EN-UO-Topic-profiles-configuration#uo-glistget) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistget) · [Français](FR-UO-Topic-profiles-configuration#uo-glistget) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistget) · [Español](ES-UO-Topic-profiles-configuration#uo-glistget) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistget) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistget) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistget)

<a name="uo-glistget-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GListGet(object? nameValue);
```

按規則或計數器名稱從臨時清單中讀取值。

<a name="uo-glistget-參數"></a>
### 參數

- `nameValue` — object？被轉換為字串。名稱的比較不區分大小寫：「bandage」和「BANDAGE」是一個鍵。建議使用非空字串名稱；空名稱也是可以接受的。

<a name="uo-glistget-傳回值"></a>
### 傳回值

object？ — 相同類型的保存值。如果沒有鑰匙，int0。保留的0與缺失的GListGet無法區分；檢查名字。

<a name="uo-glistget-行為"></a>
### 行為

- 此清單屬於運行時實例。其他腳本運行有自己的清單。 GList不是共用的跨設定檔儲存空間；這些指令不會寫入文件，也不會進入已儲存的設定檔狀態。新的運行時得到一個空列表。它也不是var/變數聲明，也不是UO.SetGlobal。
- 新名稱添加到末尾。重複不區分大小寫的名稱會取代其原始位置的含義和拼字。閱讀不會刪除任何內容。如果您需要穩定的索引，則無法在搜尋過程中清除或新增記錄。
- 操作是本地的：沒有資料包、沒有物件搜尋、沒有延遲。 Set/Get 依序找出名稱；對於較大的集合，請使用字典。沒有單獨的命令用於刪除該系列中的一個鍵；清除會清除所有條目。

<a name="uo-glistget-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-glistget-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
UO.GListSet("simple_value", 42);
object? result = UO.GListGet("simple_value");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-glistget-1-glistget---1---直接脚本"></a>
#### 1。 GListGet - 1 - 直接脚本

**參數與執行流程：**

- BANDAGE找到繃帶鑰匙。 0x0E21 - graphic繃帶，不是他獨有的serial。

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var graphic = UO.GListGet("BANDAGE");
if (Truth(graphic == 0x0E21))
{
    UO.Print("Bandage rule selected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistget-2-glistget--2--腳本函數"></a>
#### 2。 GListGet — 2 — 腳本函數

**參數與執行流程：**

- 完整的函數HasEntry迭代名稱；所以已處理的0與缺失是不同的。對於自己的金鑰，此處使用ASCII-名稱。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistget-3-glistget---3---場景類"></a>
#### 3。 GListGet - 3 - 場景類

**參數與執行流程：**

- 延遲 — 毫秒數；僅當值在 50–5000 範圍內時才呼叫 UO.Wait。該範例等待 350 毫秒。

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
        UO.GListClear();
        UO.GListSet("delay", 350);
        var delayMs = UO.GListGet("delay");
        if (Truth(delayMs >= 50) && Truth(delayMs <= 5000))
        {
            await Delay(delayMs);
        }
        else
        {
            UO.Print("Delay outside the accepted range");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistget-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-glistget-uoglistgetnamevalue--uoglistgetany"></a>
#### `UO.GListGet(nameValue)` — `UO.GListGet(Any)`

**參數:** `nameValue` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.GListGet`](ZH-TW-Runtime-Helpers-0#helper-07e0ea2a2ee1cbee).
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `nameValue.ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListGet(InjectionValue nameValue)

        {

            string name = nameValue.ToString();

            int index = globalList.FindIndex(pair => pair.Key.Equals(name, StringComparison.OrdinalIgnoreCase));

            return index >= 0 ? globalList[index].Value : InjectionValue.Zero;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistposname"></a>
## UO.GListPosName

[Українська](UO-Topic-profiles-configuration#uo-glistposname) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistposname) · [English](EN-UO-Topic-profiles-configuration#uo-glistposname) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistposname) · [Français](FR-UO-Topic-profiles-configuration#uo-glistposname) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistposname) · [Español](ES-UO-Topic-profiles-configuration#uo-glistposname) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistposname) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistposname) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistposname)

<a name="uo-glistposname-c-簽章"></a>
### C# 簽章

```csharp
string UO.GListPosName(object? index);
```

按位置讀取記錄名稱以枚舉規則。

<a name="uo-glistposname-參數"></a>
### 參數

- `index` - int：從 0 到 GListSize()-1 的索引。它不是 serial、graphic 或堆疊中的單元數。

<a name="uo-glistposname-傳回值"></a>
### 傳回值

string 是暫存器最後記錄形式的名稱。無效索引傳回“”；空鍵也會回傳“”。

<a name="uo-glistposname-行為"></a>
### 行為

- 此清單屬於運行時實例。其他腳本運行有自己的清單。 GList不是共用的跨設定檔儲存空間；這些指令不會寫入文件，也不會進入已儲存的設定檔狀態。新的運行時得到一個空列表。它也不是var/變數聲明，也不是UO.SetGlobal。
- 新名稱添加到末尾。重複不區分大小寫的名稱會取代其原始位置的含義和拼字。閱讀不會刪除任何內容。如果您需要穩定的索引，則無法在搜尋過程中清除或新增記錄。
- 操作是本地的：沒有資料包、沒有物件搜尋、沒有延遲。 Set/Get 依序找出名稱；對於較大的集合，請使用字典。沒有單獨的命令用於刪除該系列中的一個鍵；清除會清除所有條目。

<a name="uo-glistposname-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-glistposname-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
UO.GListClear();
UO.GListSet("simple_value", 42);
var result = UO.GListPosName(0);
UO.Print("GListPosName: " + Convert.ToString(result));
```

<a name="uo-glistposname-1-glistposname---1---直接脚本"></a>
#### 1。 GListPosName - 1 - 直接脚本

**參數與執行流程：**

- 索引0表示第一條規則。在讀取之前，先檢查清單是否為空。

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
if (Truth(UO.GListSize() > 0))
{
    var first = UO.GListPosName(0);
    UO.Print("First rule: " + first);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposname-2-glistposname--2--腳本函數"></a>
#### 2。 GListPosName — 2 — 腳本函數

**參數與執行流程：**

- HasEntry 對於寫入的空計數器會傳回 true，對於遺失的名稱傳回 false。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposname-3-glistposname---3---場景類"></a>
#### 3。 GListPosName - 3 - 場景類

**參數與執行流程：**

- 重複BANDAGE改變第一個位置的名字拼法；黃金仍位居第二。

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        UO.GListSet("BANDAGE", 0x0E21);
        var i = 0;
        while (Truth(i < UO.GListSize()))
        {
            var name = UO.GListPosName(i);
            var graphic = UO.GListPosValue(i);
            UO.Print(name + " | graphic: " + Convert.ToString(graphic));
            i = i + 1;
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistposname-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-glistposname-uoglistposnameindex--uoglistposnameinteger"></a>
#### `UO.GListPosName(index)` — `UO.GListPosName(Integer)`

**參數:** `index` (Integer)

**結果:** `string` / `String`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.GListPosName`](ZH-TW-Runtime-Helpers-1#helper-149313f30e67ae7e).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string GListPosName(int index) => index >= 0 && index < globalList.Count ? globalList[index].Key : string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistposvalue"></a>
## UO.GListPosValue

[Українська](UO-Topic-profiles-configuration#uo-glistposvalue) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistposvalue) · [English](EN-UO-Topic-profiles-configuration#uo-glistposvalue) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistposvalue) · [Français](FR-UO-Topic-profiles-configuration#uo-glistposvalue) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistposvalue) · [Español](ES-UO-Topic-profiles-configuration#uo-glistposvalue) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistposvalue) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistposvalue) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistposvalue)

<a name="uo-glistposvalue-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GListPosValue(object? index);
```

從預先填入的清單中按位置讀取條目的值，例如 graphic。

<a name="uo-glistposvalue-參數"></a>
### 參數

- `index` - int：從 0 到 GListSize()-1 的索引。它不是 serial、graphic 或堆疊中的單元數。

<a name="uo-glistposvalue-傳回值"></a>
### 傳回值

object？ — 具有保留類型的值；無效索引傳回int0。檢查邊界，因為正確的0是可以接受的。

<a name="uo-glistposvalue-行為"></a>
### 行為

- 此清單屬於運行時實例。其他腳本運行有自己的清單。 GList不是共用的跨設定檔儲存空間；這些指令不會寫入文件，也不會進入已儲存的設定檔狀態。新的運行時得到一個空列表。它也不是var/變數聲明，也不是UO.SetGlobal。
- 新名稱添加到末尾。重複不區分大小寫的名稱會取代其原始位置的含義和拼字。閱讀不會刪除任何內容。如果您需要穩定的索引，則無法在搜尋過程中清除或新增記錄。
- 操作是本地的：沒有資料包、沒有物件搜尋、沒有延遲。 Set/Get 依序找出名稱；對於較大的集合，請使用字典。沒有單獨的命令用於刪除該系列中的一個鍵；清除會清除所有條目。

<a name="uo-glistposvalue-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-glistposvalue-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
UO.GListClear();
UO.GListSet("simple_value", 42);
object? result = UO.GListPosValue(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-glistposvalue-1-glistposvalue---1---直接脚本"></a>
#### 1。 GListPosValue - 1 - 直接脚本

**參數與執行流程：**

- 索引1選擇第二條黃金法則。在讀取值之前進行邊界檢查。

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var index = 1;
if (Truth(index >= 0) && Truth(index < UO.GListSize()))
{
    var graphic = UO.GListPosValue(index);
    UO.Print("Second rule graphic: " + Convert.ToString(graphic));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposvalue-2-glistposvalue--2--腳本函數"></a>
#### 2。 GListPosValue — 2 — 腳本函數

**參數與執行流程：**

- 暴力搜索規則中的graphic繃帶，而不是世界中的物品；沒有發送遊戲請求。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var total = UO.GListSize();
    var i = 0;
    while (Truth(i < total))
    {
        var graphic = UO.GListPosValue(i);
        if (Truth(graphic == 0x0E21))
        {
            UO.Print("Bandage rule at index " + Convert.ToString(i));
        }

        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposvalue-3-glistposvalue---3---場景類"></a>
#### 3。 GListPosValue - 3 - 場景類

**參數與執行流程：**

- 索引0存在，因此值0是一個有效的計數器；此處檢查值是否為非空將出現錯誤。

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
        UO.GListClear();
        UO.GListSet("processed", 0);
        var index = 0;
        if (Truth(index < UO.GListSize()))
        {
            var count = UO.GListPosValue(index);
            UO.Print("Valid zero count: " + Convert.ToString(count));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistposvalue-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-glistposvalue-uoglistposvalueindex--uoglistposvalueinteger"></a>
#### `UO.GListPosValue(index)` — `UO.GListPosValue(Integer)`

**參數:** `index` (Integer)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.GListPosValue`](ZH-TW-Runtime-Helpers-A#helper-ae7ded435b32a801).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListPosValue(int index) => index >= 0 && index < globalList.Count ? globalList[index].Value : InjectionValue.Zero;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistset"></a>
## UO.GListSet

[Українська](UO-Topic-profiles-configuration#uo-glistset) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistset) · [English](EN-UO-Topic-profiles-configuration#uo-glistset) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistset) · [Français](FR-UO-Topic-profiles-configuration#uo-glistset) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistset) · [Español](ES-UO-Topic-profiles-configuration#uo-glistset) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistset) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistset) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistset)

<a name="uo-glistset-c-簽章"></a>
### C# 簽章

```csharp
void UO.GListSet(object? nameValue, object? value);
```

將命名值寫入臨時清單：例如，graphic 戰利品規則或已處理物品計數器。

<a name="uo-glistset-參數"></a>
### 參數

- `nameValue` — object？被轉換為字串。名稱的比較不區分大小寫：「bandage」和「BANDAGE」是一個鍵。建議使用非空字串名稱；空名稱也是可以接受的。

<a name="uo-glistset-傳回值"></a>
### 傳回值

void - 沒有結果；一個單獨的指令，沒有分配。

<a name="uo-glistset-行為"></a>
### 行為

- 此清單屬於運行時實例。其他腳本運行有自己的清單。 GList不是共用的跨設定檔儲存空間；這些指令不會寫入文件，也不會進入已儲存的設定檔狀態。新的運行時得到一個空列表。它也不是var/變數聲明，也不是UO.SetGlobal。
- 新名稱添加到末尾。重複不區分大小寫的名稱會取代其原始位置的含義和拼字。閱讀不會刪除任何內容。如果您需要穩定的索引，則無法在搜尋過程中清除或新增記錄。
- 操作是本地的：沒有資料包、沒有物件搜尋、沒有延遲。 Set/Get 依序找出名稱；對於較大的集合，請使用字典。沒有單獨的命令用於刪除該系列中的一個鍵；清除會清除所有條目。

<a name="uo-glistset-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-glistset-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.GListSet");
UO.GListSet("gold", 0x0EED);
```

<a name="uo-glistset-1-glistset---1---直接脚本"></a>
#### 1。 GListSet - 1 - 直接脚本

**參數與執行流程：**

- 繃帶和黃金是規則的名稱，編號是graphic。 BANDAGE 取代第一個條目，不建立第三個；輸出顯示順序。

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListSet("BANDAGE", 0x0E21);
var i = 0;
while (Truth(i < UO.GListSize()))
{
    var name = UO.GListPosName(i);
    var graphic = UO.GListPosValue(i);
    UO.Print(name + " | graphic: " + Convert.ToString(graphic));
    i = i + 1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistset-2-glistset--2--腳本函數"></a>
#### 2。 GListSet — 2 — 腳本函數

**參數與執行流程：**

- 處理從0開始。三步驟將儲存的計數器增加到3；遊戲物品不會在這裡移動。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    for (int i = (int)(1); i <= 3; i += (int)(1))
    {
        UO.GListSet("processed", UO.GListGet("processed") + 1);
    }

    UO.Print("Recorded count: " + Convert.ToString(UO.GListGet("processed")));
    return null;
}
```

<a name="uo-glistset-3-glistset---3---場景類"></a>
#### 3。 GListSet - 3 - 場景類

**參數與執行流程：**

- mode — 字串，limit — 數字2。模式選擇分支，數量將處理限制為兩個步驟。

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
        UO.GListClear();
        UO.GListSet("mode", "inspect");
        UO.GListSet("limit", 2);
        if (Truth(UO.GListGet("mode") == "inspect"))
        {
            for (int i = (int)(1); i <= UO.GListGet("limit"); i += (int)(1))
            {
                UO.Print("Inspect batch: " + Convert.ToString(i));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistset-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-glistset-uoglistsetnamevalue-value--uoglistsetanyany"></a>
#### `UO.GListSet(nameValue, value)` — `UO.GListSet(Any,Any)`

**參數:** `nameValue` (Any), `value` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.GListSet`](ZH-TW-Runtime-Helpers-C#helper-c6196ee8d35de5e7).
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `nameValue.ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void GListSet(InjectionValue nameValue, InjectionValue value)

        {

            string name = nameValue.ToString();

            int index = globalList.FindIndex(pair => pair.Key.Equals(name, StringComparison.OrdinalIgnoreCase));

            var entry = new KeyValuePair<string, InjectionValue>(name, value);

            if (index >= 0)

                globalList[index] = entry;

            else

                globalList.Add(entry);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistsize"></a>
## UO.GListSize

[Українська](UO-Topic-profiles-configuration#uo-glistsize) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistsize) · [English](EN-UO-Topic-profiles-configuration#uo-glistsize) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistsize) · [Français](FR-UO-Topic-profiles-configuration#uo-glistsize) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistsize) · [Español](ES-UO-Topic-profiles-configuration#uo-glistsize) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistsize) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistsize) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistsize)

<a name="uo-glistsize-c-簽章"></a>
### C# 簽章

```csharp
int UO.GListSize();
```

計算臨時清單中的命名條目以檢查是否為空或限制暴力。

<a name="uo-glistsize-參數"></a>
### 參數

沒有參數。

<a name="uo-glistsize-傳回值"></a>
### 傳回值

int >= 0 — 唯一名稱的數量，而不是堆疊中的項目或單元的數量。

<a name="uo-glistsize-行為"></a>
### 行為

- 此清單屬於運行時實例。其他腳本運行有自己的清單。 GList不是共用的跨設定檔儲存空間；這些指令不會寫入文件，也不會進入已儲存的設定檔狀態。新的運行時得到一個空列表。它也不是var/變數聲明，也不是UO.SetGlobal。
- 新名稱添加到末尾。重複不區分大小寫的名稱會取代其原始位置的含義和拼字。閱讀不會刪除任何內容。如果您需要穩定的索引，則無法在搜尋過程中清除或新增記錄。
- 操作是本地的：沒有資料包、沒有物件搜尋、沒有延遲。 Set/Get 依序找出名稱；對於較大的集合，請使用字典。沒有單獨的命令用於刪除該系列中的一個鍵；清除會清除所有條目。

<a name="uo-glistsize-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-glistsize-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.GListSize();
UO.Print("GListSize: " + Convert.ToString(result));
```

<a name="uo-glistsize-1-glistsize---1---直接脚本"></a>
#### 1。 GListSize - 1 - 直接脚本

**參數與執行流程：**

- 空集會在處理規則之前停止該程序。

```csharp
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("No batch rules; stop here");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistsize-2-glistsize--2--腳本函數"></a>
#### 2。 GListSize — 2 — 腳本函數

**參數與執行流程：**

- 這兩個規則在索引0和1上迭代；條件 i < Size 不允許存取索引 2。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistsize-3-glistsize---3---場景類"></a>
#### 3。 GListSize - 3 - 場景類

**參數與執行流程：**

- 替換BANDAGE不會增加名稱數量；前後尺寸為2。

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var before = UO.GListSize();
        UO.GListSet("BANDAGE", 0x0E21);
        if (Truth(UO.GListSize() == before))
        {
            UO.Print("Existing rule updated without an extra entry");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistsize-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-glistsize-uoglistsize--uoglistsize"></a>
#### `UO.GListSize()` — `UO.GListSize()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.GListSize`](ZH-TW-Runtime-Helpers-D#helper-d377d3de4a07781d).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int GListSize() => globalList.Count;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-geteasyuo"></a>
## UO.GetEasyUO

[Українська](UO-Topic-profiles-configuration#uo-geteasyuo) · [Русский](RU-UO-Topic-profiles-configuration#uo-geteasyuo) · [English](EN-UO-Topic-profiles-configuration#uo-geteasyuo) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-geteasyuo) · [Français](FR-UO-Topic-profiles-configuration#uo-geteasyuo) · [Italiano](IT-UO-Topic-profiles-configuration#uo-geteasyuo) · [Español](ES-UO-Topic-profiles-configuration#uo-geteasyuo) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-geteasyuo) · [日本語](JA-UO-Topic-profiles-configuration#uo-geteasyuo) · [한국어](KO-UO-Topic-profiles-configuration#uo-geteasyuo)

<a name="uo-geteasyuo-c-簽章"></a>
### C# 簽章

```csharp
string UO.GetEasyUO(object? number);
```

從使用者的 Windows 登錄檔 EasyUO 讀取字串。

<a name="uo-geteasyuo-參數"></a>
### 參數

- `number` - int/NumberConversions.ToInt 轉換的值。形成十進制名稱註冊表值。

<a name="uo-geteasyuo-傳回值"></a>
### 傳回值

string — 值HKCU\Software\EasyUO\<數字>；如果不存在，則檢查名稱 *<number>。如果鍵/值遺失或位於 Windows 之外，則傳回空字串。

<a name="uo-geteasyuo-行為"></a>
### 行為

- 閱讀不會創造鑰匙或進入遊戲世界。舊版註冊表介面與GetGlobal不同。系統註冊表存取錯誤可能會蔓延；橋上沒有單獨的掛鉤。

<a name="uo-geteasyuo-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-geteasyuo-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.GetEasyUO(1);
UO.Print("GetEasyUO: " + Convert.ToString(result));
```

<a name="uo-geteasyuo-1閱讀條目1---直接腳本"></a>
#### 1。閱讀條目1 - 直接腳本

**參數與執行流程：**

- 先讀取名稱1，然後讀取*1。

```csharp
var value = UO.GetEasyUO(1);
UO.Print(value);
```

<a name="uo-geteasyuo-2檢查空結果---腳本函數"></a>
#### 2。檢查空結果 - 腳本函數

**參數與執行流程：**

- 空字串可以是沒有值或儲存的空文字。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetEasyUO(999);
    if (Truth(Len(value) == 0))
    {
        UO.Print("empty");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-geteasyuo-3已存號碼-腳本類"></a>
#### 3。已存號碼-腳本類

**參數與執行流程：**

- 該數字定義註冊表值，而不是物件的serial。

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
        var number = 2;
        var value = UO.GetEasyUO(number);
        UO.Print(value);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-geteasyuo-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-geteasyuo-uogeteasyuonumber--uogeteasyuoany"></a>
#### `UO.GetEasyUO(number)` — `UO.GetEasyUO(Any)`

**參數:** `number` (Any)

**結果:** `string` / `String`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetEasyUO`](ZH-TW-Runtime-Helpers-2#helper-205e7a43f3e4400d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEasyUO`](ZH-TW-Runtime-Helpers-8#helper-8487d2f608321491): `bridge.GetEasyUO(NumberConversions.ToInt(number))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(number)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string GetEasyUO(InjectionValue number) => bridge.GetEasyUO(NumberConversions.ToInt(number));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getglobal"></a>
## UO.GetGlobal

[Українська](UO-Topic-profiles-configuration#uo-getglobal) · [Русский](RU-UO-Topic-profiles-configuration#uo-getglobal) · [English](EN-UO-Topic-profiles-configuration#uo-getglobal) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-getglobal) · [Français](FR-UO-Topic-profiles-configuration#uo-getglobal) · [Italiano](IT-UO-Topic-profiles-configuration#uo-getglobal) · [Español](ES-UO-Topic-profiles-configuration#uo-getglobal) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-getglobal) · [日本語](JA-UO-Topic-profiles-configuration#uo-getglobal) · [한국어](KO-UO-Topic-profiles-configuration#uo-getglobal)

<a name="uo-getglobal-c-簽章"></a>
### C# 簽章

```csharp
string UO.GetGlobal(object? name);
dynamic UO.GetGlobal(object? globalRegion, object? varName);
```

<a name="uo-getglobal-參數"></a>
### 參數

- `name` — 縮寫名稱。大小写很重要：“Loot”和“loot”是不同的键。这不是文件路径。
- `globalRegion` - GlobalRegion - 自訂區域標籤，VarName - 裡面的名稱；兩者都轉換為字串。在這種形式中，兩個部分的大小寫並不重要。標籤 0 和 1 有效，但不啟用跨設定檔共享，也不選擇伺服器儲存。請勿在這些名稱中使用 U+001F 控制分隔符號。
- `varName` - GlobalRegion - 自訂區域標籤，VarName - 裡面的名稱；兩者都轉換為字串。在這種形式中，兩個部分的大小寫並不重要。標籤 0 和 1 有效，但不啟用跨設定檔共享，也不選擇伺服器儲存。請勿在這些名稱中使用 U+001F 控制分隔符號。

<a name="uo-getglobal-傳回值"></a>
### 傳回值

始終string：GetGlobal(name) 傳回儲存的字串，如果金鑰遺失，則傳回「N/A」。 GetGlobal(GlobalRegion, VarName) 實際上傳回一個字串或「」(如果不存在)，儘管註冊為 object?。這不是bool或自動恢復的號碼。

<a name="uo-getglobal-行為"></a>
### 行為

- 短形式和區域形式是當前運行時狀態下的兩個獨立的儲存。 SetGlobal("x", value) 不會寫入 GetGlobal(0, "x")。快照包括兩個存儲，但呼叫本身不保存檔案：寫入磁碟是由設定檔保存機製完成的。其他設定檔不會自動接收這些值。全域var/變數宣告和 GList 是獨立的機制。
- 保留的「N/A」（縮寫形式）和「」（區域形式）與缺少一個 GetGlobal 沒有什麼區別。對於設置，請選擇缺席標記以外的有效值，或建立單獨的缺席鍵。先檢查字串，然後轉換數字。
- [UO.GetGlobal](ZH-TW-UO-Topic-profiles-configuration#uo-getglobal) · [UO.SetGlobal](ZH-TW-UO-Topic-profiles-configuration#uo-setglobal) · [UO.GListGet](ZH-TW-UO-Topic-profiles-configuration#uo-glistget)

<a name="uo-getglobal-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getglobal-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.GetGlobal("manual.delay");
UO.Print("GetGlobal: " + Convert.ToString(result));
```

<a name="uo-getglobal-1-getglobal---1---直接脚本"></a>
#### 1。 GetGlobal - 1 - 直接脚本

**參數與執行流程：**

- 延遲：manual.delay - 名稱； 350/600 - 毫秒。 GetGlobal 讀取該行，IsNumeric 在 Val 之前檢查它。 UO.Wait 僅暫停此腳本。此範例不會更改網路速度。

```csharp
var text = UO.GetGlobal("manual.delay");
var delayMs = 350;
if (Truth(text != "N/A") && Truth(IsNumeric(text)))
{
    var parsed = Val(text);
    if (Truth(parsed >= 50) && Truth(parsed <= 5000))
    {
        delayMs = checked((int)parsed);
    }
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

<a name="uo-getglobal-2-getglobal--2--腳本函數"></a>
#### 2。 GetGlobal — 2 — 腳本函數

**參數與執行流程：**

- 模式：手動和聚集-不同區域標籤；模式鍵。讀取MANUAL/MODE可找到手動/模式。只有隱藏模式才會觸發隱藏技能； SetGlobal本身在遊戲中不會執行任何操作。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetGlobal("manual", "mode", "hide");
    UO.SetGlobal("gather", "mode", "idle");
    var mode = UO.GetGlobal("MANUAL", "MODE");
    if (Truth(mode == "hide"))
    {
        UO.UseSkill("Hiding");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getglobal-3-getglobal---3---場景類"></a>
#### 3。 GetGlobal - 3 - 場景類

**參數與執行流程：**

- ReadDelay（名稱，後備）完整顯示：對於缺失、非數字或超出50–5000 設定範圍的情況，返回備用 350 毫秒。此週期僅限於三次等待嘗試，而不是無限。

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
        for (int attempt = (int)(1); attempt <= 3; attempt += (int)(1))
        {
            await Delay(ReadDelay("manual.delay", 350));
        }

        return null;
    }

    dynamic ReadDelay(dynamic name, dynamic fallback)
    {
        var text = UO.GetGlobal(name);
        if (Truth(text == "N/A"))
        {
            return fallback;
        }

        if (!(Truth(IsNumeric(text))))
        {
            return fallback;
        }

        var value = Val(text);
        if (Truth(value < 50) || Truth(value > 5000))
        {
            return fallback;
        }

        return value;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getglobal-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-getglobal-uogetglobalname--uogetglobalstring"></a>
#### `UO.GetGlobal(name)` — `UO.GetGlobal(String)`

**參數:** `name` (String)

**結果:** `string` / `String`.

**呼叫時:**
- [`InjectionScript.Runtime.State.Globals.GetGlobal`](ZH-TW-Runtime-Helpers-6#helper-61d113cb989c02d8).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string GetGlobal(string name)
        {
            lock (globalsLock)
                return globals.TryGetValue(name, out var value) ? value : "N/A";
        }
```

<a name="uo-getglobal-uogetglobalglobalregion-varname--uogetglobalanyany"></a>
#### `UO.GetGlobal(globalRegion, varName)` — `UO.GetGlobal(Any,Any)`

**參數:** `globalRegion` (Any), `varName` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-A#helper-a666d9f923c5829a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getglobal":

                    return new InjectionValue(state.GlobalVariables.TryGetValue(Text(0) + "\u001F" + Text(1), out string globalValue)

                        ? globalValue : string.Empty);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getprofile"></a>
## UO.GetProfile

[Українська](UO-Topic-profiles-configuration#uo-getprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-getprofile) · [English](EN-UO-Topic-profiles-configuration#uo-getprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-getprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-getprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-getprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-getprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-getprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-getprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-getprofile)

<a name="uo-getprofile-c-簽章"></a>
### C# 簽章

```csharp
string UO.GetProfile(object? serial);
```

讀取伺服器為設定檔視窗發送的公共字元描述。對於閱讀註釋或搜尋所選字元的描述中的文字很有用。這些不是經理設定檔設定。

<a name="uo-getprofile-參數"></a>
### 參數

- `serial` — 字元序列：一個數字、帶有 ID 0x... 的字串或物件選擇器，例如「self」或「lasttarget」。這不是正文類型、檔案名稱或經理設定檔。

<a name="uo-getprofile-傳回值"></a>
### 傳回值

string — 主要描述文本，無標題和簽名。空描述是合法的；如果在 3 秒內沒有回應，也可能出現空白結果。這不是true/false。每次呼叫都會傳送請求；如果描述已儲存在會話中，則立即傳回該描述，包括開啟視窗的草稿。這並不能保證新的伺服器回應。

<a name="uo-getprofile-行為"></a>
### 行為

- 描述及其草稿屬於會議。關閉遊戲視窗會儲存它們而不發布它們，打開它們會恢復設定檔視窗。明確關閉您自己的個人資料會發送一次修改後的文字；別人的簡訊沒有發送。新的伺服器回應將替換舊數據，斷開連接會將其清除。 GetProfile 本身不編輯任何內容。

<a name="uo-getprofile-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getprofile-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.GetProfile("self");
UO.Print("GetProfile: " + Convert.ToString(result));
```

<a name="uo-getprofile-1直接應用-直接腳本"></a>
#### 1。直接應用-直接腳本

**參數與執行流程：**

- 「self」-你的角色描述；不是帳戶配置。顯示從伺服器接收的文字或已儲存在會話中的文字。

```csharp
var note = UO.GetProfile("self");
if (Truth(note != ""))
{
    UO.Print(note);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getprofile-2遊戲條件-場景功能"></a>
#### 2。遊戲條件-場景功能

**參數與執行流程：**

- 需要現有的lasttarget。 FindText 在自由文字中搜尋區分大小寫的單字「Healer」。如果匹配，AddObject 將所選的 serial 保存在名稱 healerNote 下。這是用戶備註，不是職業證明NPC。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (!(Truth(UO.Exists("lasttarget"))))
    {
        return null;
    }

    var note = UO.GetProfile("lasttarget");
    if (Truth(FindText(note, "Healer") > 0))
    {
        UO.AddObject("healerNote", "lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

<a name="uo-getprofile-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 整個函數HasPublicNote如下圖所示。检查对象和子字符串是否存在，返回 true/false。 “公会”——演示文本；空响应并不能确认服务器上不存在此类记录。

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
        if (Truth(HasPublicNote("lasttarget", "Guild")))
        {
            UO.AddObject("guildNote", "lasttarget");
        }

        return null;
    }

    dynamic HasPublicNote(dynamic serial, dynamic phrase)
    {
        if (!(Truth(UO.Exists(serial))))
        {
            return false;
        }

        return FindText(UO.GetProfile(serial), phrase) > 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
    int FindText(int start, object? text, object? value)
    {
        string input = Convert.ToString(text) ?? "";
        return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getprofile-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-getprofile-uogetprofileserial--uogetprofileany"></a>
#### `UO.GetProfile(serial)` — `UO.GetProfile(Any)`

**參數:** `serial` (Any)

**結果:** `string` / `String`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](ZH-TW-Runtime-Helpers-B#helper-b2188aa159bbcf8f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetProfile`](ZH-TW-Runtime-Helpers-5#helper-5990082e102ee666): `bridge.GetProfile(GetObject(serial))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(serial)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string GetProfile(InjectionValue serial) => bridge.GetProfile(GetObject(serial));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-loadhotkeys"></a>
## UO.LoadHotkeys

[Українська](UO-Topic-profiles-configuration#uo-loadhotkeys) · [Русский](RU-UO-Topic-profiles-configuration#uo-loadhotkeys) · [English](EN-UO-Topic-profiles-configuration#uo-loadhotkeys) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-loadhotkeys) · [Français](FR-UO-Topic-profiles-configuration#uo-loadhotkeys) · [Italiano](IT-UO-Topic-profiles-configuration#uo-loadhotkeys) · [Español](ES-UO-Topic-profiles-configuration#uo-loadhotkeys) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-loadhotkeys) · [日本語](JA-UO-Topic-profiles-configuration#uo-loadhotkeys) · [한국어](KO-UO-Topic-profiles-configuration#uo-loadhotkeys)

<a name="uo-loadhotkeys-c-簽章"></a>
### C# 簽章

```csharp
void UO.LoadHotkeys();
```

載入已儲存的巨集和熱鍵。

<a name="uo-loadhotkeys-參數"></a>
### 參數

沒有參數。

<a name="uo-loadhotkeys-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-loadhotkeys-行為"></a>
### 行為

- LoadHotkeys 透過 Invoke 呼叫 _world.Macros.Load。當前巨集表被本機設定檔資料取代。
- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

<a name="uo-loadhotkeys-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-loadhotkeys-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.LoadHotkeys");
UO.LoadHotkeys();
```

<a name="uo-loadhotkeys-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 載入已儲存的巨集和熱鍵。

```csharp
UO.LoadHotkeys();
```

<a name="uo-loadhotkeys-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- LoadHotkeys 透過 Invoke 呼叫 _world.Macros.Load。當前巨集表被本機設定檔資料取代。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.LoadHotkeys();
    return null;
}
```

<a name="uo-loadhotkeys-3完整的輔助函數---腳本類"></a>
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
        UO.LoadHotkeys();
        UO.Print("Macros loaded");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-loadhotkeys-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-loadhotkeys-uoloadhotkeys--uoloadhotkeys"></a>
#### `UO.LoadHotkeys()` — `UO.LoadHotkeys()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-2#helper-28cf5f8d3d289284).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LoadHotkeys`](ZH-TW-Runtime-Helpers-F#helper-f64758d6b573bfc5): `bridge.LoadHotkeys()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "loadhotkeys": bridge.LoadHotkeys(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-profilename"></a>
## UO.ProfileName

[Українська](UO-Topic-profiles-configuration#uo-profilename) · [Русский](RU-UO-Topic-profiles-configuration#uo-profilename) · [English](EN-UO-Topic-profiles-configuration#uo-profilename) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-profilename) · [Français](FR-UO-Topic-profiles-configuration#uo-profilename) · [Italiano](IT-UO-Topic-profiles-configuration#uo-profilename) · [Español](ES-UO-Topic-profiles-configuration#uo-profilename) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-profilename) · [日本語](JA-UO-Topic-profiles-configuration#uo-profilename) · [한국어](KO-UO-Topic-profiles-configuration#uo-profilename)

<a name="uo-profilename-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.ProfileName();
```

讀取目前設定檔的名稱。

<a name="uo-profilename-參數"></a>
### 參數

沒有參數。

<a name="uo-profilename-傳回值"></a>
### 傳回值

string — 橋接欄位的文字。 ProfileName;如果沒有可用數據，則可能會出現空字串。這不是連接符號，也不是數字ID。

<a name="uo-profilename-行為"></a>
### 行為

- ExecuteClientApiCompatibility 返回網橋。 ProfileName 不更改設定檔或伺服器選擇。
- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

<a name="uo-profilename-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-profilename-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.ProfileName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-profilename-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 讀取目前設定檔的名稱。

```csharp
var value = UO.ProfileName();
UO.Print(value);
```

<a name="uo-profilename-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteClientApiCompatibility 返回網橋。 ProfileName 不更改設定檔或伺服器選擇。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ProfileName();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-profilename-3完整的輔助函數---腳本類"></a>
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
        var before = UO.ProfileName();
        UO.Wait(500);
        var after = UO.ProfileName();
        UO.Print(before = after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-profilename-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-profilename-uoprofilename--uoprofilename"></a>
#### `UO.ProfileName()` — `UO.ProfileName()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-F#helper-f388616b2852ce1d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ProfileName`](ZH-TW-Runtime-Helpers-A#helper-afe83dff6caaf76f): `bridge.ProfileName`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "profilename": return new InjectionValue(bridge.ProfileName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-profileshardname"></a>
## UO.ProfileShardName

[Українська](UO-Topic-profiles-configuration#uo-profileshardname) · [Русский](RU-UO-Topic-profiles-configuration#uo-profileshardname) · [English](EN-UO-Topic-profiles-configuration#uo-profileshardname) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-profileshardname) · [Français](FR-UO-Topic-profiles-configuration#uo-profileshardname) · [Italiano](IT-UO-Topic-profiles-configuration#uo-profileshardname) · [Español](ES-UO-Topic-profiles-configuration#uo-profileshardname) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-profileshardname) · [日本語](JA-UO-Topic-profiles-configuration#uo-profileshardname) · [한국어](KO-UO-Topic-profiles-configuration#uo-profileshardname)

<a name="uo-profileshardname-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.ProfileShardName();
```

讀取分片名稱。

<a name="uo-profileshardname-參數"></a>
### 參數

沒有參數。

<a name="uo-profileshardname-傳回值"></a>
### 傳回值

string — 橋接欄位的文字。 ShardName;如果沒有可用數據，則可能會出現空字串。這不是連接符號，也不是數字ID。

<a name="uo-profileshardname-行為"></a>
### 行為

- ExecuteClientApiCompatibility 返回網橋。 ShardName 不更改設定檔或伺服器選擇。
- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

<a name="uo-profileshardname-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-profileshardname-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.ProfileShardName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-profileshardname-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 讀取分片名稱。

```csharp
var value = UO.ProfileShardName();
UO.Print(value);
```

<a name="uo-profileshardname-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteClientApiCompatibility 返回網橋。 ShardName 不更改設定檔或伺服器選擇。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ProfileShardName();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-profileshardname-3完整的輔助函數---腳本類"></a>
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
        var before = UO.ProfileShardName();
        UO.Wait(500);
        var after = UO.ProfileShardName();
        UO.Print(before = after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-profileshardname-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-profileshardname-uoprofileshardname--uoprofileshardname"></a>
#### `UO.ProfileShardName()` — `UO.ProfileShardName()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-A#helper-af6cc269e52fb6a8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](ZH-TW-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "shardname":

                case "profileshardname": return new InjectionValue(bridge.ShardName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-reqprofile"></a>
## UO.ReqProfile

[Українська](UO-Topic-profiles-configuration#uo-reqprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-reqprofile) · [English](EN-UO-Topic-profiles-configuration#uo-reqprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-reqprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-reqprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-reqprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-reqprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-reqprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-reqprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-reqprofile)

<a name="uo-reqprofile-c-簽章"></a>
### C# 簽章

```csharp
void UO.ReqProfile();
void UO.ReqProfile(object? mobile);
```

列印角色的已知個人資料文字。

<a name="uo-reqprofile-參數"></a>
### 參數

- `mobile` - 可選serial/別名。沒有參數 - “lasttarget”。這不是本地設定設定檔ClassicUO。

<a name="uo-reqprofile-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-reqprofile-行為"></a>
### 行為

- ExecuteLegacyManualAlias 呼叫GetProfile，然後呼叫SystemMessage。 Bridge.GetProfile 發送 RequestProfile，然後最多 3 秒檢查 CharacterPanels.Profile.CurrentText，並暫停 25 毫秒。已經存在的文字可以立即返回；超時後，它會顯示一條訊息並給出一個空白行。此命令列印文字但不返回它。
- 對於 string 的值，請使用 UO.GetProfile。文字的存在並不能證明成功重命名或角色狀態。

<a name="uo-reqprofile-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-reqprofile-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ReqProfile");
UO.ReqProfile();
```

<a name="uo-reqprofile-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 列印角色的已知個人資料文字。

```csharp
UO.ReqProfile();
```

<a name="uo-reqprofile-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias 呼叫GetProfile，然後呼叫SystemMessage。 Bridge.GetProfile 發送 RequestProfile，然後最多 3 秒檢查 CharacterPanels.Profile.CurrentText，並暫停 25 毫秒。已經存在的文字可以立即返回；超時後，它會顯示一條訊息並給出一個空白行。此命令列印文字但不返回它。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ReqProfile("self");
    return null;
}
```

<a name="uo-reqprofile-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 對於 string 的值，請使用 UO.GetProfile。文字的存在並不能證明成功重命名或角色狀態。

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
            UO.ReqProfile(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-reqprofile-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-reqprofile-uoreqprofile--uoreqprofile"></a>
#### `UO.ReqProfile()` — `UO.ReqProfile()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-0#helper-0e597eef8a2f6657).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](ZH-TW-Runtime-Helpers-B#helper-b2188aa159bbcf8f): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<a name="uo-reqprofile-uoreqprofilemobile--uoreqprofileany"></a>
#### `UO.ReqProfile(mobile)` — `UO.ReqProfile(Any)`

**參數:** `mobile` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-0#helper-0e597eef8a2f6657).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](ZH-TW-Runtime-Helpers-B#helper-b2188aa159bbcf8f): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-resetprofile"></a>
## UO.ResetProfile

[Українська](UO-Topic-profiles-configuration#uo-resetprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-resetprofile) · [English](EN-UO-Topic-profiles-configuration#uo-resetprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-resetprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-resetprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-resetprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-resetprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-resetprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-resetprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-resetprofile)

<a name="uo-resetprofile-c-簽章"></a>
### C# 簽章

```csharp
void UO.ResetProfile();
```

將活動設定檔重設為預設值。

<a name="uo-resetprofile-參數"></a>
### 參數

沒有參數。

<a name="uo-resetprofile-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-resetprofile-行為"></a>
### 行為

- ResetProfile 原因 ProfileManager.ResetCurrentProfileToDefault;如果沒有活動的設定文件，則會顯示錯誤。更改本地設置，因此保存的用戶值可能會遺失。
- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

<a name="uo-resetprofile-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-resetprofile-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ResetProfile");
UO.ResetProfile();
```

<a name="uo-resetprofile-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 將活動設定檔重設為預設值。

```csharp
UO.ResetProfile();
```

<a name="uo-resetprofile-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ResetProfile 原因 ProfileManager.ResetCurrentProfileToDefault;如果沒有活動的設定文件，則會顯示錯誤。更改本地設置，因此保存的用戶值可能會遺失。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.ResetProfile();
    return null;
}
```

<a name="uo-resetprofile-3完整的輔助函數---腳本類"></a>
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
        UO.ResetProfile();
        UO.SaveConfig();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-resetprofile-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-resetprofile-uoresetprofile--uoresetprofile"></a>
#### `UO.ResetProfile()` — `UO.ResetProfile()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-C#helper-c9cec2dc5efa45f3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetProfile`](ZH-TW-Runtime-Helpers-0#helper-0b4cbedf06f0c46b): `bridge.ResetProfile()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "resetprofile": bridge.ResetProfile(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-saveconfig"></a>
## UO.SaveConfig

[Українська](UO-Topic-profiles-configuration#uo-saveconfig) · [Русский](RU-UO-Topic-profiles-configuration#uo-saveconfig) · [English](EN-UO-Topic-profiles-configuration#uo-saveconfig) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-saveconfig) · [Français](FR-UO-Topic-profiles-configuration#uo-saveconfig) · [Italiano](IT-UO-Topic-profiles-configuration#uo-saveconfig) · [Español](ES-UO-Topic-profiles-configuration#uo-saveconfig) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-saveconfig) · [日本語](JA-UO-Topic-profiles-configuration#uo-saveconfig) · [한국어](KO-UO-Topic-profiles-configuration#uo-saveconfig)

<a name="uo-saveconfig-c-簽章"></a>
### C# 簽章

```csharp
void UO.SaveConfig();
```

儲存目前的 ClassicUO 設定檔。

<a name="uo-saveconfig-參數"></a>
### 參數

沒有參數。

<a name="uo-saveconfig-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-saveconfig-行為"></a>
### 行為

- SaveConfig 透過 Invoke 呼叫 ProfileManager.SaveCurrentProfile。此指令寫入本機設定檔設定；該路徑取自ProfileManager。
- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

<a name="uo-saveconfig-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-saveconfig-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SaveConfig");
UO.SaveConfig();
```

<a name="uo-saveconfig-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 儲存目前的 ClassicUO 設定檔。

```csharp
UO.SaveConfig();
```

<a name="uo-saveconfig-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- SaveConfig 透過 Invoke 呼叫 ProfileManager.SaveCurrentProfile。此指令寫入本機設定檔設定；該路徑取自ProfileManager。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.SaveConfig();
    return null;
}
```

<a name="uo-saveconfig-3完整的輔助函數---腳本類"></a>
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
        UO.SaveConfig();
        UO.Print(UO.ShardPath());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-saveconfig-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-saveconfig-uosaveconfig--uosaveconfig"></a>
#### `UO.SaveConfig()` — `UO.SaveConfig()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.SaveConfig`](ZH-TW-Runtime-Helpers-D#helper-d550dc34614cab80).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveConfig`](ZH-TW-Runtime-Helpers-5#helper-5a556197256f5342): `bridge.SaveConfig()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SaveConfig() => bridge.SaveConfig();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-savehotkeys"></a>
## UO.SaveHotkeys

[Українська](UO-Topic-profiles-configuration#uo-savehotkeys) · [Русский](RU-UO-Topic-profiles-configuration#uo-savehotkeys) · [English](EN-UO-Topic-profiles-configuration#uo-savehotkeys) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-savehotkeys) · [Français](FR-UO-Topic-profiles-configuration#uo-savehotkeys) · [Italiano](IT-UO-Topic-profiles-configuration#uo-savehotkeys) · [Español](ES-UO-Topic-profiles-configuration#uo-savehotkeys) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-savehotkeys) · [日本語](JA-UO-Topic-profiles-configuration#uo-savehotkeys) · [한국어](KO-UO-Topic-profiles-configuration#uo-savehotkeys)

<a name="uo-savehotkeys-c-簽章"></a>
### C# 簽章

```csharp
void UO.SaveHotkeys();
```

保存巨集和熱鍵。

<a name="uo-savehotkeys-參數"></a>
### 參數

沒有參數。

<a name="uo-savehotkeys-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-savehotkeys-行為"></a>
### 行為

- SaveHotkeys 透過 Invoke 呼叫 _world.Macros.Save。儲存目前設定檔的本機巨集表。
- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

<a name="uo-savehotkeys-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-savehotkeys-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SaveHotkeys");
UO.SaveHotkeys();
```

<a name="uo-savehotkeys-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 保存巨集和熱鍵。

```csharp
UO.SaveHotkeys();
```

<a name="uo-savehotkeys-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- SaveHotkeys 透過 Invoke 呼叫 _world.Macros.Save。儲存目前設定檔的本機巨集表。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.SaveHotkeys();
    return null;
}
```

<a name="uo-savehotkeys-3完整的輔助函數---腳本類"></a>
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
        UO.SaveHotkeys();
        UO.LoadHotkeys();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-savehotkeys-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-savehotkeys-uosavehotkeys--uosavehotkeys"></a>
#### `UO.SaveHotkeys()` — `UO.SaveHotkeys()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-3#helper-3a60414d2527c7fc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveHotkeys`](ZH-TW-Runtime-Helpers-A#helper-a3639fbb024ad35f): `bridge.SaveHotkeys()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "savehotkeys": bridge.SaveHotkeys(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-set"></a>
## UO.Set

[Українська](UO-Topic-profiles-configuration#uo-set) · [Русский](RU-UO-Topic-profiles-configuration#uo-set) · [English](EN-UO-Topic-profiles-configuration#uo-set) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-set) · [Français](FR-UO-Topic-profiles-configuration#uo-set) · [Italiano](IT-UO-Topic-profiles-configuration#uo-set) · [Español](ES-UO-Topic-profiles-configuration#uo-set) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-set) · [日本語](JA-UO-Topic-profiles-configuration#uo-set) · [한국어](KO-UO-Topic-profiles-configuration#uo-set)

<a name="uo-set-c-簽章"></a>
### C# 簽章

```csharp
void UO.Set(object? name, object? value);
```

更改三個舊設定之一。

<a name="uo-set-參數"></a>
### 參數

- `name` — 不區分大小寫的字串：「finddistance」、「grabdelay」或「equipfordress」。未知的名字被默默無視。
- `value` - int 或 double/0x-文本。对于字符串形式TryStr2Int；不正确的文本变成0，而不是错误。

<a name="uo-set-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-set-行為"></a>
### 行為

- finddistance調用bridge。 SetFindDistance，grabdelay呼叫bridge。 SetGrabDelay，equipfordress分配狀態。 UseEquipForDress。這是三個獨立的設定；對於任意屬性，沒有通用的設定器。
- 字串值先轉換為TryStr2Int，並使用fallback=0。因此，拼字錯誤可能會將0寫入識別的設定中。 Set本人不找東西，也不換衣服。

<a name="uo-set-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-set-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.Set");
UO.Set("finddistance", 10);
```

<a name="uo-set-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 更改三個舊設定之一。

```csharp
UO.Set("finddistance", 10);
```

<a name="uo-set-2明確選項---腳本函數"></a>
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

<a name="uo-set-3完整的輔助函數---腳本類"></a>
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
<a name="uo-set-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-set-uosetname-value--uosetstringinteger"></a>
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

<a name="uo-set-uosetname-value--uosetstringstring"></a>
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

---

<a name="uo-setdefault"></a>
## UO.SetDefault

[Українська](UO-Topic-profiles-configuration#uo-setdefault) · [Русский](RU-UO-Topic-profiles-configuration#uo-setdefault) · [English](EN-UO-Topic-profiles-configuration#uo-setdefault) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-setdefault) · [Français](FR-UO-Topic-profiles-configuration#uo-setdefault) · [Italiano](IT-UO-Topic-profiles-configuration#uo-setdefault) · [Español](ES-UO-Topic-profiles-configuration#uo-setdefault) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-setdefault) · [日本語](JA-UO-Topic-profiles-configuration#uo-setdefault) · [한국어](KO-UO-Topic-profiles-configuration#uo-setdefault)

<a name="uo-setdefault-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetDefault(object? name, object? @object);
```

在運行時狀態儲存命名別名serial。

<a name="uo-setdefault-參數"></a>
### 參數

- `name` — 將別名命名為文本，大小寫處理物件字典。
- `object` — 透過 Arg/GetObject 的串列/別名。名稱和 serial 按此順序排列。

<a name="uo-setdefault-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-setdefault-行為"></a>
### 行為

- ExecuteLegacyManualAlias 呼叫 state.Objects.Set(Text(0),Arg(1))。沒有互動選擇； serial的存在尚未被驗證。
- 這是記錄物件名稱，而不是重置設定檔或將所有設定更改為預設值。在後續呼叫中，別名將再次解析。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-setdefault-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-setdefault-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetDefault");
UO.SetDefault("manualObject", UO.Self());
```

<a name="uo-setdefault-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 在運行時狀態儲存命名別名serial。

```csharp
UO.SetDefault("manualObject", UO.Self());
```

<a name="uo-setdefault-2明確選項---腳本函數"></a>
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

<a name="uo-setdefault-3完整的輔助函數---腳本類"></a>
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
<a name="uo-setdefault-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-setdefault-uosetdefaultname-object--uosetdefaultanyany"></a>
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

---

<a name="uo-seteasyuo"></a>
## UO.SetEasyUO

[Українська](UO-Topic-profiles-configuration#uo-seteasyuo) · [Русский](RU-UO-Topic-profiles-configuration#uo-seteasyuo) · [English](EN-UO-Topic-profiles-configuration#uo-seteasyuo) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-seteasyuo) · [Français](FR-UO-Topic-profiles-configuration#uo-seteasyuo) · [Italiano](IT-UO-Topic-profiles-configuration#uo-seteasyuo) · [Español](ES-UO-Topic-profiles-configuration#uo-seteasyuo) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-seteasyuo) · [日本語](JA-UO-Topic-profiles-configuration#uo-seteasyuo) · [한국어](KO-UO-Topic-profiles-configuration#uo-seteasyuo)

<a name="uo-seteasyuo-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetEasyUO(object? number, object? value);
```

將字串值寫入 Windows 登錄檔 EasyUO。

<a name="uo-seteasyuo-參數"></a>
### 參數

- `number` — int 值編號，格式為double，不含 * 字首。
- `value` — 透過 ToString 發送文字；儲存為已傳送。

<a name="uo-seteasyuo-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-seteasyuo-行為"></a>
### 行為

- 在 Windows 上，開啟/建立具有寫入權限的 HKCU\Software\EasyUO，SetValue(decimalNumber,value,RegistryValueKind.string)。在其他作業系統上，它會顯示一則訊息但不會記錄它。
- 這是目前使用者註冊表中的外部永久條目，不是作用域全域運行時，也不是遊戲serial。此功能不會隱藏註冊表存取錯誤。

<a name="uo-seteasyuo-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-seteasyuo-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetEasyUO");
UO.SetEasyUO(9001, "manual-example");
```

<a name="uo-seteasyuo-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 將字串值寫入 Windows 登錄檔 EasyUO。

```csharp
UO.SetEasyUO(9001, "manual-example");
```

<a name="uo-seteasyuo-2明確選項---腳本函數"></a>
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

<a name="uo-seteasyuo-3完整的輔助函數---腳本類"></a>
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
<a name="uo-seteasyuo-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-seteasyuo-uoseteasyuonumber-value--uoseteasyuoanyany"></a>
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

---

<a name="uo-setglobal"></a>
## UO.SetGlobal

[Українська](UO-Topic-profiles-configuration#uo-setglobal) · [Русский](RU-UO-Topic-profiles-configuration#uo-setglobal) · [English](EN-UO-Topic-profiles-configuration#uo-setglobal) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-setglobal) · [Français](FR-UO-Topic-profiles-configuration#uo-setglobal) · [Italiano](IT-UO-Topic-profiles-configuration#uo-setglobal) · [Español](ES-UO-Topic-profiles-configuration#uo-setglobal) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-setglobal) · [日本語](JA-UO-Topic-profiles-configuration#uo-setglobal) · [한국어](KO-UO-Topic-profiles-configuration#uo-setglobal)

<a name="uo-setglobal-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetGlobal(object? name, object? value);
void UO.SetGlobal(object? globalRegion, object? varName, object? varValue);
```

寫入命名腳本設定以供以後透過UO.GetGlobal讀取。重複的條目會取代相同鍵的值。

<a name="uo-setglobal-參數"></a>
### 參數

- `name` — 縮寫名稱。大小写很重要：“Loot”和“loot”是不同的键。这不是文件路径。
- `globalRegion` - GlobalRegion - 自訂區域標籤，VarName - 裡面的名稱；兩者都轉換為字串。在這種形式中，兩個部分的大小寫並不重要。標籤 0 和 1 有效，但不啟用跨設定檔共享，也不選擇伺服器儲存。請勿在這些名稱中使用 U+001F 控制分隔符號。
- `varName` - GlobalRegion - 自訂區域標籤，VarName - 裡面的名稱；兩者都轉換為字串。在這種形式中，兩個部分的大小寫並不重要。標籤 0 和 1 有效，但不啟用跨設定檔共享，也不選擇伺服器儲存。請勿在這些名稱中使用 U+001F 控制分隔符號。

<a name="uo-setglobal-傳回值"></a>
### 傳回值

void - 無回傳值。作為單獨的一行調用，不分配結果並與 true 進行比較。

<a name="uo-setglobal-行為"></a>
### 行為

- 短形式和區域形式是當前運行時狀態下的兩個獨立的儲存。 SetGlobal("x", value) 不會寫入 GetGlobal(0, "x")。快照包括兩個存儲，但呼叫本身不保存檔案：寫入磁碟是由設定檔保存機製完成的。其他設定檔不會自動接收這些值。全域var/變數宣告和 GList 是獨立的機制。
- 保留的「N/A」（縮寫形式）和「」（區域形式）與缺少一個 GetGlobal 沒有什麼區別。對於設置，請選擇缺席標記以外的有效值，或建立單獨的缺席鍵。先檢查字串，然後轉換數字。
- [UO.GetGlobal](ZH-TW-UO-Topic-profiles-configuration#uo-getglobal) · [UO.SetGlobal](ZH-TW-UO-Topic-profiles-configuration#uo-setglobal) · [UO.GListGet](ZH-TW-UO-Topic-profiles-configuration#uo-glistget)
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-setglobal-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-setglobal-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetGlobal");
UO.SetGlobal("manual.delay", 350);
```

<a name="uo-setglobal-1-setglobal---1---直接脚本"></a>
#### 1。 SetGlobal - 1 - 直接脚本

**參數與執行流程：**

- 延遲：manual.delay - 名稱； 350/600 - 毫秒。 GetGlobal 讀取該行，IsNumeric 在 Val 之前檢查它。 UO.Wait 僅暫停此腳本。此範例不會更改網路速度。

```csharp
UO.SetGlobal("manual.delay", 350);
UO.SetGlobal("manual.delay", 600);
var text = UO.GetGlobal("manual.delay");
if (Truth(IsNumeric(text)))
{
    await Delay(Val(text));
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

<a name="uo-setglobal-2-setglobal--2--腳本函數"></a>
#### 2。 SetGlobal — 2 — 腳本函數

**參數與執行流程：**

- 模式：手動和聚集-不同區域標籤；模式鍵。讀取MANUAL/MODE可找到手動/模式。只有隱藏模式才會觸發隱藏技能； SetGlobal本身在遊戲中不會執行任何操作。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetGlobal("manual", "mode", "idle");
    UO.SetGlobal("gather", "mode", "hide");
    UO.SetGlobal("MANUAL", "MODE", "hide");
    if (Truth(UO.GetGlobal("manual", "mode") == "hide"))
    {
        UO.UseSkill("Hiding");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setglobal-3-setglobal---3---場景類"></a>
#### 3。 SetGlobal - 3 - 場景類

**參數與執行流程：**

- ReadDelay（名稱，後備）完整顯示：對於缺失、非數字或超出50–5000 設定範圍的情況，返回備用 350 毫秒。此週期僅限於三次等待嘗試，而不是無限。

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
        UO.SetGlobal("manual.delay", "invalid");
        for (int attempt = (int)(1); attempt <= 3; attempt += (int)(1))
        {
            await Delay(ReadDelay("manual.delay", 350));
        }

        return null;
    }

    dynamic ReadDelay(dynamic name, dynamic fallback)
    {
        var text = UO.GetGlobal(name);
        if (Truth(text == "N/A"))
        {
            return fallback;
        }

        if (!(Truth(IsNumeric(text))))
        {
            return fallback;
        }

        var value = Val(text);
        if (Truth(value < 50) || Truth(value > 5000))
        {
            return fallback;
        }

        return value;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setglobal-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-setglobal-uosetglobalname-value--uosetglobalstringdecimal"></a>
#### `UO.SetGlobal(name, value)` — `UO.SetGlobal(String,Decimal)`

**參數:** `name` (String), `value` (Decimal/Integer/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.State.Globals.SetGlobal`](ZH-TW-Runtime-Helpers-9#helper-98cdec48a161e9fc).
- [`InjectionScript.Runtime.State.Globals.SetGlobal`](ZH-TW-Runtime-Helpers-E#helper-e96b85587a5d39f9): `SetGlobal(name, value.ToString())`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetGlobal(string name, double value) => SetGlobal(name, value.ToString());
```

<a name="uo-setglobal-uosetglobalname-value--uosetglobalstringinteger"></a>
#### `UO.SetGlobal(name, value)` — `UO.SetGlobal(String,Integer)`

**參數:** `name` (String), `value` (Decimal/Integer/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.State.Globals.SetGlobal`](ZH-TW-Runtime-Helpers-8#helper-8e4e8203568b126e).
- [`InjectionScript.Runtime.State.Globals.SetGlobal`](ZH-TW-Runtime-Helpers-E#helper-e96b85587a5d39f9): `SetGlobal(name, value.ToString())`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetGlobal(string name, int value) => SetGlobal(name, value.ToString());
```

<a name="uo-setglobal-uosetglobalname-value--uosetglobalstringstring"></a>
#### `UO.SetGlobal(name, value)` — `UO.SetGlobal(String,String)`

**參數:** `name` (String), `value` (Decimal/Integer/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.State.Globals.SetGlobal`](ZH-TW-Runtime-Helpers-E#helper-e96b85587a5d39f9).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetGlobal(string name, string value)
        {
            lock (globalsLock)
                globals[name] = value;
        }
```

<a name="uo-setglobal-uosetglobalglobalregion-varname-varvalue--uosetglobalanyanyany"></a>
#### `UO.SetGlobal(globalRegion, varName, varValue)` — `UO.SetGlobal(Any,Any,Any)`

**參數:** `globalRegion` (Any), `varName` (Any), `varValue` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-F#helper-fdb48d3c8e2796ee).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setglobal":

                    state.GlobalVariables[Text(0) + "\u001F" + Text(1)] = Text(2);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setmulpath"></a>
## UO.SetMulPath

[Українська](UO-Topic-profiles-configuration#uo-setmulpath) · [Русский](RU-UO-Topic-profiles-configuration#uo-setmulpath) · [English](EN-UO-Topic-profiles-configuration#uo-setmulpath) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-setmulpath) · [Français](FR-UO-Topic-profiles-configuration#uo-setmulpath) · [Italiano](IT-UO-Topic-profiles-configuration#uo-setmulpath) · [Español](ES-UO-Topic-profiles-configuration#uo-setmulpath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-setmulpath) · [日本語](JA-UO-Topic-profiles-configuration#uo-setmulpath) · [한국어](KO-UO-Topic-profiles-configuration#uo-setmulpath)

<a name="uo-setmulpath-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetMulPath(object? pathValue);
```

在運行時保存路徑字串mulPath。

<a name="uo-setmulpath-參數"></a>
### 參數

- `pathValue` — 透過 ToString 發送文字；儲存為已傳送。

<a name="uo-setmulpath-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-setmulpath-行為"></a>
### 行為

- 分配 mulPath = ToString 或空字串。該函數不會開啟文件，不會重新載入地圖數據，也不會檢查路徑可用性。
- 這是目前運行時的兼容性儲存。項目私有mulPath/showZ沒有消費者；該更改不會重新載入資源或更改高度顯示。

<a name="uo-setmulpath-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-setmulpath-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetMulPath");
UO.SetMulPath("C:\\Ultima Online");
```

<a name="uo-setmulpath-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 在運行時保存路徑字串mulPath。

```csharp
UO.SetMulPath("C:\\Ultima Online");
```

<a name="uo-setmulpath-2明確選項---腳本函數"></a>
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

<a name="uo-setmulpath-3完整的輔助函數---腳本類"></a>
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
<a name="uo-setmulpath-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-setmulpath-uosetmulpathpathvalue--uosetmulpathany"></a>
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
