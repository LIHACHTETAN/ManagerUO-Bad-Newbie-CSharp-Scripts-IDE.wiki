# UO 指令 22

<a name="entry-api-uo-targetbyresource"></a>

[Українська](UO-Commands-29#entry-api-uo-targetbyresource) · [Русский](RU-UO-Commands-29#entry-api-uo-targetbyresource) · [English](EN-UO-Commands-22#entry-api-uo-targetbyresource) · [Deutsch](DE-UO-Commands-24#entry-api-uo-targetbyresource) · [Français](FR-UO-Commands-25#entry-api-uo-targetbyresource) · [Italiano](IT-UO-Commands-24#entry-api-uo-targetbyresource) · [Español](ES-UO-Commands-24#entry-api-uo-targetbyresource) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-targetbyresource) · [日本語](JA-UO-Commands-26#entry-api-uo-targetbyresource) · [한국어](KO-UO-Commands-25#entry-api-uo-targetbyresource)

<a name="entry-api-uo-targetbyresource-uotargetbyresource"></a>
## UO.TargetByResource

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-targetbyresource-c-簽章"></a>
### C# 簽章

```csharp
void UO.TargetByResource(object? objID, object? resource);
```

在 graphic 搜尋項目，準備給定目標並使用找到的項目。

<a name="entry-api-uo-targetbyresource-參數"></a>
### 參數

- `objID` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。
- `resource` — 圖形/type 要搜尋的項目，ResolveType 允許；這不是 Pascal API 中的資源欄位編號。

<a name="entry-api-uo-targetbyresource-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-targetbyresource-行為"></a>
### 行為

- 在此實作中，FindType(ResolveType(Resource), -1, 0, -1, true) 搜尋項目。如果找到！ = 0，則先橋接.WaitTargetObject(ObjID)，然後橋接.UseObject(找到)。
- 未發現任何內容 - 未安裝或使用任何內容。該命令不發送單獨的資源目標資料包；範圍=0 從以下位置選擇項目 RootContainer=Player.Serial，包括庫存內容/設備； recursive=true 被傳遞給bridge，但是這個scope0分支本身使用 RootContainer.

<a name="entry-api-uo-targetbyresource-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-targetbyresource-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.TargetByResource");
UO.TargetByResource("self", "0x0E21");
```

<a name="entry-api-uo-targetbyresource-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 在 graphic 搜尋項目，準備給定目標並使用找到的項目。

```csharp
UO.TargetByResource("self", "0x0E21");
```

<a name="entry-api-uo-targetbyresource-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 在此實作中，FindType(ResolveType(Resource), -1, 0, -1, true) 搜尋項目。如果找到！ = 0，則先橋接.WaitTargetObject(ObjID)，然後橋接.UseObject(找到)。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.TargetByResource("lasttarget", "0x0E21");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targetbyresource-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 未發現任何內容 - 未安裝或使用任何內容。該命令不發送單獨的資源目標資料包；範圍=0 從以下位置選擇項目 RootContainer=Player.Serial，包括庫存內容/設備； recursive=true 被傳遞給bridge，但是這個scope0分支本身使用 RootContainer.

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
        UO.TargetByResource("self", "0x0E21");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-targetbyresource-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-targetbyresource-uotargetbyresourceobjid-resource--uotargetbyresourceanyany"></a>
#### `UO.TargetByResource(objID, resource)` — `UO.TargetByResource(Any,Any)`

**參數:** `objID` (Any), `resource` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-B#helper-b581b36419b1652e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](ZH-TW-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(arguments[1]), -1, 0, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ZH-TW-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](ZH-TW-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ZH-TW-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(found)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "targetbyresource":

                {

                    int found = bridge.FindType(ResolveType(arguments[1]), -1, 0, -1, true);

                    if (found != 0) { bridge.WaitTargetObject(Arg(0)); bridge.UseObject(found); }

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-targetid"></a>

[Українська](UO-Commands-29#entry-api-uo-targetid) · [Русский](RU-UO-Commands-29#entry-api-uo-targetid) · [English](EN-UO-Commands-22#entry-api-uo-targetid) · [Deutsch](DE-UO-Commands-24#entry-api-uo-targetid) · [Français](FR-UO-Commands-25#entry-api-uo-targetid) · [Italiano](IT-UO-Commands-24#entry-api-uo-targetid) · [Español](ES-UO-Commands-24#entry-api-uo-targetid) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-targetid) · [日本語](JA-UO-Commands-26#entry-api-uo-targetid) · [한국어](KO-UO-Commands-25#entry-api-uo-targetid)

<a name="entry-api-uo-targetid-uotargetid"></a>
## UO.TargetID

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-targetid-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.TargetID();
```

讀取目前目標遊標的ID。

<a name="entry-api-uo-targetid-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-targetid-傳回值"></a>
### 傳回值

遊標的int - 32 位元ID，而非最後一個物件的serial。如果沒有遊標，則回傳0。若最高有效位被置位，則int為負； Int2Hex 保存其位。實數cursorID=0 和本地範圍也可以給出0：檢查TargetPresent 的活動。在此客戶端中，未使用空ID的特殊非空替換。

<a name="entry-api-uo-targetid-行為"></a>
### 行為

- LastTarget/GetSerial("lasttarget") 指所選對象，TargetID 指目標請求。這些值不能互相替換。

<a name="entry-api-uo-targetid-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-targetid-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.TargetID();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-targetid-1列印活動遊標的id---直接腳本"></a>
#### 1。列印活動遊標的ID - 直接腳本

**參數與執行流程：**

- 沒有爭論。
- Int2Hex 可讓您查看 ID 的所有位，包括最高有效位。

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.Print(UO.Int2Hex(UO.TargetID()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targetid-2區分兩種id腳本函數"></a>
#### 2。區分兩種ID——腳本函數

**參數與執行流程：**

- 遊標 — 視線的 ID，物體的 object — serial。
- 在TargetToObject中，傳遞的是object，而不是遊標。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cursor = UO.TargetID();
    var targetSerial = UO.GetSerial("lasttarget");
    UO.Print("Cursor: " + UO.Int2Hex(cursor));
    UO.Print("Object: " + targetSerial);
    return null;
}
```

<a name="entry-api-uo-targetid-3等待後檢查---腳本類"></a>
#### 3。等待後檢查 - 腳本類

**參數與執行流程：**

- 1000 — 等待逾時（以毫秒為單位）。
- 發生的符號就是結果WaitForTarget；不檢查遊標符號。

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
        if (Truth(UO.WaitForTarget(1000)))
        {
            var cursor = UO.TargetID();
            UO.Print("Request: " + UO.Int2Hex(cursor));
        }
        else
        {
            UO.Print("No cursor arrived");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-targetid-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-targetid-uotargetid--uotargetid"></a>
#### `UO.TargetID()` — `UO.TargetID()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-6#helper-6111d2cfd43a168b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTargetCursorId`](ZH-TW-Runtime-Helpers-C#helper-c3c0278903ac764d): `bridge.GetTargetCursorId()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "targetid": return new InjectionValue(bridge.GetTargetCursorId());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-targettoxyz"></a>

[Українська](UO-Commands-29#entry-api-uo-targettoxyz) · [Русский](RU-UO-Commands-29#entry-api-uo-targettoxyz) · [English](EN-UO-Commands-23#entry-api-uo-targettoxyz) · [Deutsch](DE-UO-Commands-24#entry-api-uo-targettoxyz) · [Français](FR-UO-Commands-25#entry-api-uo-targettoxyz) · [Italiano](IT-UO-Commands-24#entry-api-uo-targettoxyz) · [Español](ES-UO-Commands-24#entry-api-uo-targettoxyz) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-targettoxyz) · [日本語](JA-UO-Commands-26#entry-api-uo-targettoxyz) · [한국어](KO-UO-Commands-25#entry-api-uo-targettoxyz)

<a name="entry-api-uo-targettoxyz-uotargettoxyz"></a>
## UO.TargetToXYZ

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-targettoxyz-c-簽章"></a>
### C# 簽章

```csharp
void UO.TargetToXYZ(object? x, object? y, object? z);
```

立即使用圖塊座標回應已活動的伺服器目標。

<a name="entry-api-uo-targettoxyz-參數"></a>
### 參數

- `x` — 目前地圖上的世界 X 座標，0..65535。這不是螢幕像素或阿甘座標。
- `y` — 目前地圖上的世界 Y 座標，0..65535。
- `z` - 遊戲點的高度，用於網路目標使用 -128..127。這不是地板或設備層。

<a name="entry-api-uo-targettoxyz-傳回值"></a>
### 傳回值

void - 無回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。元資料object？對於相容的形式不會改變實際結果void。

<a name="entry-api-uo-targettoxyz-行為"></a>
### 行為

- 如果沒有活動伺服器遊標，它不會執行任何操作，也不會建立延遲回應。初步準備，請使用WaitTargetObject/WaitTargetTile/WaitTargetXYZ。
- 本地ClientRequest*和其他回調瞄準點不由此指令處理。
- graphic=0 的目標需要十字線；物體視線不接受地面。

<a name="entry-api-uo-targettoxyz-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-targettoxyz-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.TargetToXYZ");
UO.TargetToXYZ(1445, 1690, 0);
```

<a name="entry-api-uo-targettoxyz-1回覆開眼界-直接腳本"></a>
#### 1。回覆開眼界-直接腳本

**參數與執行流程：**

- 這些參數給出了真實點的範例：將座標和 graphic 替換為所需值。
- 沒有任何內容添加到未來範圍隊列中。

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targettoxyz-2首先等待視線-腳本功能"></a>
#### 2。首先等待視線-腳本功能

**參數與執行流程：**

- 3000 — 最長等待時間（以毫秒為單位）；請求視線的動作必須事先執行。
- 僅在視線出現後才呼叫命令；遊戲操作可能會因伺服器故障而結束。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToXYZ(1445, 1690, 0);
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targettoxyz-3檢查延遲回應---腳本類"></a>
#### 3。檢查延遲回應 - 腳本類

**參數與執行流程：**

- CancelTarget 關閉舊的視線並清理隊列。
- 如果沒有新的範圍，挑戰就不會產生預期。隊列輸出保持0，除非另一個腳本已更改它。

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
        UO.CancelTarget();
        UO.TargetToXYZ(1445, 1690, 0);
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-targettoxyz-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-targettoxyz-uotargettoxyzx-y-z--uotargettoxyzanyanyany"></a>
#### `UO.TargetToXYZ(x, y, z)` — `UO.TargetToXYZ(Any,Any,Any)`

**參數:** `x` (Any), `y` (Any), `z` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-8#helper-8c27fea0507cb4b8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`](ZH-TW-Runtime-Helpers-7#helper-78aa6e9faffa305f): `bridge.TargetToTile(0, Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "targettoxyz":

                    bridge.TargetToTile(0, Arg(0), Arg(1), Arg(2)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-targeting"></a>

[Українська](UO-Commands-29#entry-api-uo-targeting) · [Русский](RU-UO-Commands-29#entry-api-uo-targeting) · [English](EN-UO-Commands-23#entry-api-uo-targeting) · [Deutsch](DE-UO-Commands-24#entry-api-uo-targeting) · [Français](FR-UO-Commands-25#entry-api-uo-targeting) · [Italiano](IT-UO-Commands-24#entry-api-uo-targeting) · [Español](ES-UO-Commands-24#entry-api-uo-targeting) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-targeting) · [日本語](JA-UO-Commands-26#entry-api-uo-targeting) · [한국어](KO-UO-Commands-25#entry-api-uo-targeting)

<a name="entry-api-uo-targeting-uotargeting"></a>
## UO.Targeting

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-targeting-c-簽章"></a>
### C# 簽章

```csharp
int UO.Targeting();
```

檢查客戶端是否有活動的目標選擇遊標。

<a name="entry-api-uo-targeting-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-targeting-傳回值"></a>
### 傳回值

int 1 - TargetManager.IsTargeting 已安裝； 0 - 無活動遊標。本地回調目標也被考慮。這不是 serial 或隊列狀態 WaitTarget。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="entry-api-uo-targeting-行為"></a>
### 行為

- 讀取狀態一次；不等待遊標出現。
- 若要在遊戲操作後等待伺服器十字準線，請使用WaitForTarget。對於本地 ClientRequest* - WaitForClientTargetResponse 的結果。

<a name="entry-api-uo-targeting-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-targeting-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Targeting();
UO.Print("Targeting: " + Convert.ToString(result));
```

<a name="entry-api-uo-targeting-1顯示狀態---直接腳本"></a>
#### 1。顯示狀態 - 直接腳本

**參數與執行流程：**

- 沒有爭論。
- 顯示1或0。

```csharp
UO.Print(Convert.ToString(UO.Targeting()));
```

<a name="entry-api-uo-targeting-2取消開啟遊標-腳本函數"></a>
#### 2。取消開啟遊標-腳本函數

**參數與執行流程：**

- 透過活動遊標檢查條件。
- 該客戶端中的CancelTarget也會清除準備好的回應。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Targeting()))
    {
        UO.CancelTarget();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targeting-3請求遊戲動作後---場景類"></a>
#### 3。請求遊戲動作後 - 場景類

**參數與執行流程：**

- UseSkill請求技能，WaitForTarget等待3000毫秒。
- TargetToObject 僅回應活動伺服器目標；如果逾時，則不會執行該分支。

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
        UO.UseSkill("Anatomy");
        if (Truth(UO.WaitForTarget(3000)))
        {
            if (Truth(UO.Targeting()))
            {
                UO.TargetToObject("self");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-targeting-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-targeting-uotargeting--uotargeting"></a>
#### `UO.Targeting()` — `UO.Targeting()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.IsTargeting`](ZH-TW-Runtime-Helpers-9#helper-9b373f1db195c12b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTargeting`](ZH-TW-Runtime-Helpers-A#helper-a46e9004df627c9d): `bridge.IsTargeting()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int IsTargeting() => bridge.IsTargeting();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-terminate"></a>

[Українська](UO-Commands-29#entry-api-uo-terminate) · [Русский](RU-UO-Commands-29#entry-api-uo-terminate) · [English](EN-UO-Commands-23#entry-api-uo-terminate) · [Deutsch](DE-UO-Commands-24#entry-api-uo-terminate) · [Français](FR-UO-Commands-25#entry-api-uo-terminate) · [Italiano](IT-UO-Commands-24#entry-api-uo-terminate) · [Español](ES-UO-Commands-24#entry-api-uo-terminate) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-terminate) · [日本語](JA-UO-Commands-26#entry-api-uo-terminate) · [한국어](KO-UO-Commands-25#entry-api-uo-terminate)

<a name="entry-api-uo-terminate-uoterminate"></a>
## UO.Terminate

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-terminate-c-簽章"></a>
### C# 簽章

```csharp
void UO.Terminate();
void UO.Terminate(object? subrutineName);
```

<a name="entry-api-uo-terminate-參數"></a>
### 參數

- `subrutineName` — 選用字串。省略參數或傳入空字串會選取最後啟動的檔案；"all" 會要求取消所有執行。C# 檔案請使用目錄中的確切鍵，例如 `harvest.csx::Main`。`Harvest` 這類本地 callback 名稱只有在使用 `RegisterRoutine` 明確註冊後才有效。一個檔案有一個 `Main` 入口；類別中的各個方法不會自動成為可獨立啟動的程序。

<a name="entry-api-uo-terminate-傳回值"></a>
### 傳回值

void：此指令不傳回數字，也不等待工作執行緒終止。她立即​​要求取消。執行在下一次取消檢查時停止；暫停、斷點和內建等待會中斷。取消之前已分派的伺服器操作不會回滾。

<a name="entry-api-uo-terminate-行為"></a>
### 行為

`UO.FunRunning(name) == 0` 也可能在提出取消要求後立即出現，並不表示上一個 callback 的 `finally` 區塊已結束。在上一個工作實際結束前，同一個本地名稱的另一個 `CallSub` 或 `Exec` 會被略過。

- UO.Terminate() 按運行順序而不是按名稱、編輯器行、上次操作時間或顯示順序選擇過程。暫停的過程也被視為正在運行。
- 屬於本次運行的本地目標被清除，剩餘的自動路徑被取消。運動取消是在遊戲線程上進行的；如果該路線已被其他跑步或用戶替​​換，則前所有者不會停止該路線。發送到伺服器的步驟不會被撤回。
- 當啟用一次同時啟動的設定時，該命令仍然可用。取消的過程僅在其工作線程被清除後才釋放空間；在此之前，新的發布會被跳過。
- 按名稱停止也會取消對應的掛起啟動。已完成的程序不會改變。客戶端報告狀態中沒有合適的啟動。對不支援取消的第三方本機插件的卡住呼叫無法透過強制終止執行緒來安全地中斷。

<a name="entry-api-uo-terminate-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

C# 檔案請使用目錄中的確切鍵，例如 `harvest.csx::Main`。`Harvest` 這類本地 callback 名稱只有在使用 `RegisterRoutine` 明確註冊後才有效。一個檔案有一個 `Main` 入口；類別中的各個方法不會自動成為可獨立啟動的程序。

<a name="entry-api-uo-terminate-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

```csharp
UO.Terminate("harvest.csx::Main");
UO.Print("Cancellation requested for harvest.csx::Main");
```

<a name="entry-api-uo-terminate-1停止按名字收割留下其他程式直接腳本"></a>
#### 1。停止按名字收割，留下其他程式－直接腳本

這會要求取消已在執行的 `harvest.csx::Main`。訊息不代表其 `finally` 已完成，也不會回復已執行的遊戲動作。

```csharp
var procedureName = "harvest.csx::Main";
UO.Terminate(procedureName);
UO.Print("Cancellation requested for harvest.csx::Main");
```

<a name="entry-api-uo-terminate-2僅從特定檔案中選擇-main---腳本函數"></a>
#### 2。僅從特定檔案中選擇 Main - 腳本函數

確切鍵 `harvest.csx::Main` 與 `heal.csx::Main` 不同。請換成已載入檔案的鍵。`#2` 等任意後綴不會建立另一個入口。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var procedureKey = "harvest.csx::Main";
    UO.Terminate(procedureKey);
    UO.Print("Cancellation requested: " + procedureKey);
    return null;
}
```

<a name="entry-api-uo-terminate-3透過-exec---腳本類別相容控制台形式"></a>
#### 3。透過 Exec - 腳本類別相容控制台形式

字串 `terminate harvest.csx::Main` 透過 `UO.Exec` 傳入相同的鍵。含空白的鍵必須在指令字串中加上引號。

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
        var command = "terminate harvest.csx::Main";
        UO.Exec(command);
        UO.Print("Stop command sent");
        return null;
    }
}
```

<a name="entry-api-uo-terminate-4當健康狀況較低時停止上次運行---直接腳本"></a>
#### 4。當健康狀況較低時停止上次運行 - 直接腳本

**參數與執行流程：**

- 不帶參數的表單選擇最後一個正在執行的腳本，包括暫停的腳本。這是一項以身作則的政策，而不是針對健康狀況不佳的強制性應對措施；在取消請求之前會顯示一條訊息。

```csharp
if (UO.GetHP() <= 30)
{
    UO.Print("Low health: requesting cancellation of the most recent run");
    UO.Terminate();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-terminate-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-terminate-uoterminate--uoterminate"></a>
#### `UO.Terminate()` — `UO.Terminate()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Terminate`](ZH-TW-Runtime-Helpers-6#helper-66fb45b9e4b6fdd2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Terminate`](ZH-TW-Runtime-Helpers-9#helper-95d64ec97c642bfc): `bridge.Terminate(string.Empty)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Terminate() => bridge.Terminate(string.Empty);
```

<a name="entry-api-uo-terminate-uoterminatesubrutinename--uoterminatestring"></a>
#### `UO.Terminate(subrutineName)` — `UO.Terminate(String)`

**參數:** `subrutineName` (String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](ZH-TW-Runtime-Helpers-7#helper-7695f77f11e1d761).
- [`InjectionScript.Runtime.InjectionApiUO.Terminate`](ZH-TW-Runtime-Helpers-6#helper-6205bb5821527188).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Terminate`](ZH-TW-Runtime-Helpers-9#helper-95d64ec97c642bfc): `bridge.Terminate(subrutineName)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "Terminate" when arguments.Length == 1:
                string routine = Convert.ToString(arguments[0]) ?? "";
                if (Exists(routine)) { Cancel(routine); return true; }
                if (Cancel(routine)) return true;
                return false;
```

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Terminate(string subrutineName) => bridge.Terminate(subrutineName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-terminateall"></a>

[Українська](UO-Commands-29#entry-api-uo-terminateall) · [Русский](RU-UO-Commands-29#entry-api-uo-terminateall) · [English](EN-UO-Commands-23#entry-api-uo-terminateall) · [Deutsch](DE-UO-Commands-24#entry-api-uo-terminateall) · [Français](FR-UO-Commands-25#entry-api-uo-terminateall) · [Italiano](IT-UO-Commands-24#entry-api-uo-terminateall) · [Español](ES-UO-Commands-24#entry-api-uo-terminateall) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-terminateall) · [日本語](JA-UO-Commands-26#entry-api-uo-terminateall) · [한국어](KO-UO-Commands-25#entry-api-uo-terminateall)

<a name="entry-api-uo-terminateall-uoterminateall"></a>
## UO.TerminateAll

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-terminateall-c-簽章"></a>
### C# 簽章

```csharp
void UO.TerminateAll();
```

<a name="entry-api-uo-terminateall-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-terminateall-傳回值"></a>
### 傳回值

void：沒有結果。該命令請求取消所有當前運行，並將控制權傳回給呼叫程式碼（如果它本身尚未取消）。觸發取消檢查後，工作線程將被清理。

<a name="entry-api-uo-terminateall-行為"></a>
### 行為

- 確切的語法是UO.TerminateAll()，名稱內沒有空格，也沒有參數。支援 UO.Terminate("all") 作為相容的替代表示法。
- 停止運行過程、手動暫停和斷點過程、內建等待以及註冊的延遲運行。沒有工作時回電是安全的。
- 刪除本地景點和自動路線會考慮到它們的所有者。已停止腳本的剩餘路線在遊戲線程上被取消；用戶替換它的新路線將被保存。已發送的動議包不會被取消。
- 取消不會回滾已傳送到伺服器的操作。不支援取消的第三方本機外掛程式碼無法與串流一起安全銷毀。允許命令執行後新的明確啟動；當啟用該複選框時，它們會等待空間空閒，因為嘗試會被跳過，而不是排隊直到清理完成。

<a name="entry-api-uo-terminateall-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-terminateall-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.TerminateAll");
UO.TerminateAll();
```

<a name="entry-api-uo-terminateall-1停止所有腳本檢查工作腳本內部---直接腳本"></a>
#### 1。停止所有腳本檢查工作腳本內部 - 直接腳本

**參數與執行流程：**

- TerminateAll沒有參數。条件UO.Dead()在下一次迭代之前检查角色的死亡。
- 當條件滿足時，目前的Main和剩餘的運行C#都被取消。訊息Print位於停止之前，因為在它之後該過程的程式碼停止。
- 在此範例中，WaitAsync(250) ​​指定檢查之間的暫停250 毫秒。 stop 指令不會更改正常腳本暫停的長度。

```csharp
for (int cycle = (int)(1); cycle <= 10; cycle += (int)(1))
{
    if (Truth(UO.Dead()))
    {
        UO.Print("Character is dead: stopping all C# scripts");
        UO.TerminateAll();
    }
    await Delay(250);
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-terminateall-2與所有腳本功能相容的形式"></a>
#### 2。與所有腳本功能相容的形式

**參數與執行流程：**

- 此替代表示法使用 UO.Terminate 和一個參數 subrutineName="all"。這相當於UO.TerminateAll()。
- 字串 all 是一個特殊值，而不是需要宣告的過程的名稱。 EmergencyStop也被取消。
- 對於緊急遊戲鍵，請使用第一個範例中的單行命令：單獨的過程EmergencyStop本身受到並行運行禁止的約束。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print("Stopping all C# scripts");
    UO.Terminate("all");
    return null;
}
```

<a name="entry-api-uo-terminateall-3如果所需物件不可用則停止常規操作---腳本類"></a>
#### 3。如果所需物件不可用，則停止常規操作 - 腳本類

**參數與執行流程：**

- GetSerial 存放 serial 所需的對象，這裡是它自己的背包。 Exists=0表示該物件目前對客戶端來說是未知的。
- 只有當違反所選條件時，才會不帶參數地呼叫TerminateAll。該政策停止了所有程序，而不僅僅是對特定背包的操作。
- 首先，顯示停止原因。一旦提出取消請求，則當前流程也終止；不能指望下一步。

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
        var bag = UO.GetSerial("backpack");
        if (Truth(UO.Exists(bag) == 0))
        {
            UO.Print("Required backpack is unavailable: stopping all scripts");
            UO.TerminateAll();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-terminateall-4失去連接後停止所有工作---直接腳本"></a>
#### 4。失去連接後停止所有工作 - 直接腳本

**參數與執行流程：**

- 如果沒有連接，所有啟動都會停止。該命令不會傳回已取消腳本的數量，並且也會取消目前執行。

```csharp
if (UO.Connected() == 0)
{
    UO.Print("Disconnected: requesting cancellation of every active script");
    UO.TerminateAll();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-terminateall-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-terminateall-uoterminateall--uoterminateall"></a>
#### `UO.TerminateAll()` — `UO.TerminateAll()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.TerminateAll`](ZH-TW-Runtime-Helpers-0#helper-0673761e99013dfe).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Terminate`](ZH-TW-Runtime-Helpers-9#helper-95d64ec97c642bfc): `bridge.Terminate("all")`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void TerminateAll() => bridge.Terminate("all");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-textclear"></a>

[Українська](UO-Commands-29#entry-api-uo-textclear) · [Русский](RU-UO-Commands-29#entry-api-uo-textclear) · [English](EN-UO-Commands-23#entry-api-uo-textclear) · [Deutsch](DE-UO-Commands-24#entry-api-uo-textclear) · [Français](FR-UO-Commands-25#entry-api-uo-textclear) · [Italiano](IT-UO-Commands-24#entry-api-uo-textclear) · [Español](ES-UO-Commands-24#entry-api-uo-textclear) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-textclear) · [日本語](JA-UO-Commands-27#entry-api-uo-textclear) · [한국어](KO-UO-Commands-25#entry-api-uo-textclear)

<a name="entry-api-uo-textclear-uotextclear"></a>
## UO.TextClear

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-textclear-c-簽章"></a>
### C# 簽章

```csharp
void UO.TextClear();
```

清除本機文字視窗的緩衝區。

<a name="entry-api-uo-textclear-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-textclear-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-textclear-行為"></a>
### 行為

- 清除_textWindow；如果視窗已打開，則用空列表重新顯示它。 A closed window remains closed.客戶端日誌未清除。
- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

<a name="entry-api-uo-textclear-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-textclear-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.TextClear");
UO.TextClear();
```

<a name="entry-api-uo-textclear-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 清除本機文字視窗的緩衝區。

```csharp
UO.TextClear();
```

<a name="entry-api-uo-textclear-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 清除_textWindow；如果視窗已打開，則用空列表重新顯示它。 A closed window remains closed.客戶端日誌未清除。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Old line");
    UO.TextClear();
    return null;
}
```

<a name="entry-api-uo-textclear-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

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
        UO.TextClose();
        UO.TextClear();
        UO.TextOpen();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-textclear-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-textclear-uotextclear--uotextclear"></a>
#### `UO.TextClear()` — `UO.TextClear()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.TextClear`](ZH-TW-Runtime-Helpers-0#helper-009cc8c5e186a5b0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](ZH-TW-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void TextClear() => bridge.TextClear();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-textclose"></a>

[Українська](UO-Commands-29#entry-api-uo-textclose) · [Русский](RU-UO-Commands-29#entry-api-uo-textclose) · [English](EN-UO-Commands-23#entry-api-uo-textclose) · [Deutsch](DE-UO-Commands-24#entry-api-uo-textclose) · [Français](FR-UO-Commands-25#entry-api-uo-textclose) · [Italiano](IT-UO-Commands-24#entry-api-uo-textclose) · [Español](ES-UO-Commands-24#entry-api-uo-textclose) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-textclose) · [日本語](JA-UO-Commands-27#entry-api-uo-textclose) · [한국어](KO-UO-Commands-25#entry-api-uo-textclose)

<a name="entry-api-uo-textclose-uotextclose"></a>
## UO.TextClose

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-textclose-c-簽章"></a>
### C# 簽章

```csharp
void UO.TextClose();
```

關閉本機文字窗口，儲存緩衝區。

<a name="entry-api-uo-textclose-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-textclose-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-textclose-行為"></a>
### 行為

- 設定 _textWindowOpen=false 並處理現有的 BadNewbieTextWindowGump。 _textWindow清單沒有被清除； TextOpen將再次顯示其線條。
- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

<a name="entry-api-uo-textclose-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-textclose-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.TextClose");
UO.TextClose();
```

<a name="entry-api-uo-textclose-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 關閉本機文字窗口，儲存緩衝區。

```csharp
UO.TextClose();
```

<a name="entry-api-uo-textclose-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 設定 _textWindowOpen=false 並處理現有的 BadNewbieTextWindowGump。 _textWindow清單沒有被清除； TextOpen將再次顯示其線條。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Retained line");
    UO.TextClose();
    return null;
}
```

<a name="entry-api-uo-textclose-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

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
        UO.TextPrint("Retained line");
        UO.TextClose();
        UO.Wait(250);
        UO.TextOpen();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-textclose-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-textclose-uotextclose--uotextclose"></a>
#### `UO.TextClose()` — `UO.TextClose()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.TextClose`](ZH-TW-Runtime-Helpers-9#helper-943f68a281f99c3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClose`](ZH-TW-Runtime-Helpers-C#helper-ca59d5df4fb0f279): `bridge.TextClose()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void TextClose() => bridge.TextClose();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-textopen"></a>

[Українська](UO-Commands-29#entry-api-uo-textopen) · [Русский](RU-UO-Commands-29#entry-api-uo-textopen) · [English](EN-UO-Commands-23#entry-api-uo-textopen) · [Deutsch](DE-UO-Commands-24#entry-api-uo-textopen) · [Français](FR-UO-Commands-25#entry-api-uo-textopen) · [Italiano](IT-UO-Commands-24#entry-api-uo-textopen) · [Español](ES-UO-Commands-24#entry-api-uo-textopen) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-textopen) · [日本語](JA-UO-Commands-27#entry-api-uo-textopen) · [한국어](KO-UO-Commands-25#entry-api-uo-textopen)

<a name="entry-api-uo-textopen-uotextopen"></a>
## UO.TextOpen

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-textopen-c-簽章"></a>
### C# 簽章

```csharp
void UO.TextOpen();
```

開啟本機文字視窗。

<a name="entry-api-uo-textopen-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-textopen-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-textopen-行為"></a>
### 行為

- 儲存 _textWindowOpen=true 並調用 BadNewbieTextWindowGump.用當前_textWindow顯示。緩衝區沒有被清除；重新開啟會顯示累積的行數。
- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

<a name="entry-api-uo-textopen-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-textopen-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.TextOpen");
UO.TextOpen();
```

<a name="entry-api-uo-textopen-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 開啟本機文字視窗。

```csharp
UO.TextOpen();
```

<a name="entry-api-uo-textopen-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 儲存 _textWindowOpen=true 並調用 BadNewbieTextWindowGump.用當前_textWindow顯示。緩衝區沒有被清除；重新開啟會顯示累積的行數。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Example");
    UO.TextOpen();
    return null;
}
```

<a name="entry-api-uo-textopen-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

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
        UO.TextOpen();
        UO.Wait(500);
        UO.TextClose();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-textopen-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-textopen-uotextopen--uotextopen"></a>
#### `UO.TextOpen()` — `UO.TextOpen()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.TextOpen`](ZH-TW-Runtime-Helpers-6#helper-68926b02930238ec).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](ZH-TW-Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void TextOpen() => bridge.TextOpen();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-textprint"></a>

[Українська](UO-Commands-29#entry-api-uo-textprint) · [Русский](RU-UO-Commands-29#entry-api-uo-textprint) · [English](EN-UO-Commands-23#entry-api-uo-textprint) · [Deutsch](DE-UO-Commands-24#entry-api-uo-textprint) · [Français](FR-UO-Commands-25#entry-api-uo-textprint) · [Italiano](IT-UO-Commands-24#entry-api-uo-textprint) · [Español](ES-UO-Commands-24#entry-api-uo-textprint) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-textprint) · [日本語](JA-UO-Commands-27#entry-api-uo-textprint) · [한국어](KO-UO-Commands-25#entry-api-uo-textprint)

<a name="entry-api-uo-textprint-uotextprint"></a>
## UO.TextPrint

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-textprint-c-簽章"></a>
### C# 簽章

```csharp
void UO.TextPrint(object? text);
```

將一行新增至本機文字視窗並將其開啟。

<a name="entry-api-uo-textprint-參數"></a>
### 參數

- `text` — 透過 ToString 發送文字；儲存為已傳送。

<a name="entry-api-uo-textprint-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-textprint-行為"></a>
### 行為

- 在限制下，MaxTextWindowLines=2000 刪除舊行，然後新增文字或空白行，設定 _textWindowOpen=true 並顯示視窗。這不是日誌中的UO.Print，也不是對伺服器的講話。
- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

<a name="entry-api-uo-textprint-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-textprint-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.TextPrint");
UO.TextPrint("Example");
```

<a name="entry-api-uo-textprint-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 將一行新增至本機文字視窗並將其開啟。

```csharp
UO.TextPrint("Example");
```

<a name="entry-api-uo-textprint-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 在限制下，MaxTextWindowLines=2000 刪除舊行，然後新增文字或空白行，設定 _textWindowOpen=true 並顯示視窗。這不是日誌中的UO.Print，也不是對伺服器的講話。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Line 1";
    UO.TextPrint(message);
    UO.TextPrint("Line 2");
    return null;
}
```

<a name="entry-api-uo-textprint-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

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
        UO.TextClear();
        UO.TextPrint("Fresh report");
        UO.TextClose();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-textprint-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-textprint-uotextprinttext--uotextprintstring"></a>
#### `UO.TextPrint(text)` — `UO.TextPrint(String)`

**參數:** `text` (String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.TextPrint`](ZH-TW-Runtime-Helpers-C#helper-c869807c1683b0ea).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](ZH-TW-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(text)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void TextPrint(string text) => bridge.TextPrint(text);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ticksdead"></a>

[Українська](UO-Commands-29#entry-api-uo-ticksdead) · [Русский](RU-UO-Commands-29#entry-api-uo-ticksdead) · [English](EN-UO-Commands-23#entry-api-uo-ticksdead) · [Deutsch](DE-UO-Commands-24#entry-api-uo-ticksdead) · [Français](FR-UO-Commands-25#entry-api-uo-ticksdead) · [Italiano](IT-UO-Commands-24#entry-api-uo-ticksdead) · [Español](ES-UO-Commands-24#entry-api-uo-ticksdead) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-ticksdead) · [日本語](JA-UO-Commands-27#entry-api-uo-ticksdead) · [한국어](KO-UO-Commands-25#entry-api-uo-ticksdead)

<a name="entry-api-uo-ticksdead-uoticksdead"></a>
## UO.TicksDead

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-ticksdead-c-簽章"></a>
### C# 簽章

```csharp
int UO.TicksDead();
```

第一次讀取或標記注意到的死亡。

<a name="entry-api-uo-ticksdead-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-ticksdead-傳回值"></a>
### 傳回值

int — UO.Timer 從運行時開始算起的十分之一秒，最初為 0。不是死亡人數，也不是死亡持續時間。

<a name="entry-api-uo-ticksdead-行為"></a>
### 行為

- 每次呼叫時，如果bridge.Dead()!=0且ticksDead==0，則儲存Timer()。否則返回前一個ticksDead。復活後，該欄位不會透過此方法重置。
- 這是第一個呼叫標記 TicksDead 观察到的死亡时间，而不是服务器事件的确切时间。在前十分之一秒內的值 0 可以重新安裝。

<a name="entry-api-uo-ticksdead-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-ticksdead-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.TicksDead();
UO.Print("TicksDead: " + Convert.ToString(result));
```

<a name="entry-api-uo-ticksdead-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 第一次讀取或標記注意到的死亡。

```csharp
UO.Print(UO.TicksDead());
```

<a name="entry-api-uo-ticksdead-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 每次呼叫時，如果bridge.Dead()!=0且ticksDead==0，則儲存Timer()。否則返回前一個ticksDead。復活後，該欄位不會透過此方法重置。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsDead()))
    {
        var stamp = UO.TicksDead();
        UO.Print(UO.Timer() - stamp);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ticksdead-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 這是第一個呼叫標記 TicksDead 观察到的死亡时间，而不是服务器事件的确切时间。在前十分之一秒內的值 0 可以重新安裝。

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
        var before = UO.TicksDead();
        UO.Wait(500);
        UO.Print(before = UO.TicksDead());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ticksdead-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-ticksdead-uoticksdead--uoticksdead"></a>
#### `UO.TicksDead()` — `UO.TicksDead()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksDead`](ZH-TW-Runtime-Helpers-4#helper-41d6f60b1ca1b7a9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](ZH-TW-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](ZH-TW-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int TicksDead()

        {

            if (bridge.Dead() != 0 && ticksDead == 0)

                ticksDead = Timer();

            return ticksDead;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tickstarget"></a>

[Українська](UO-Commands-29#entry-api-uo-tickstarget) · [Русский](RU-UO-Commands-29#entry-api-uo-tickstarget) · [English](EN-UO-Commands-23#entry-api-uo-tickstarget) · [Deutsch](DE-UO-Commands-24#entry-api-uo-tickstarget) · [Français](FR-UO-Commands-25#entry-api-uo-tickstarget) · [Italiano](IT-UO-Commands-24#entry-api-uo-tickstarget) · [Español](ES-UO-Commands-24#entry-api-uo-tickstarget) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tickstarget) · [日本語](JA-UO-Commands-27#entry-api-uo-tickstarget) · [한국어](KO-UO-Commands-25#entry-api-uo-tickstarget)

<a name="entry-api-uo-tickstarget-uotickstarget"></a>
## UO.TicksTarget

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-tickstarget-c-簽章"></a>
### C# 簽章

```csharp
int UO.TicksTarget();
```

透過 WaitTargetObject/WaitTargetTile 及其呼叫 shell 讀取目標的上次設定時間戳。

<a name="entry-api-uo-tickstarget-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-tickstarget-傳回值"></a>
### 傳回值

int — 準備時UO.Timer的值，以運行時開始後的十分之一秒為單位。在第一次此類訓練之前 - 0。這是一個標記，不是等待時間，不是毫秒，也不是ID目標。

<a name="entry-api-uo-tickstarget-行為"></a>
### 行為

- 立即 TargetToObject/TargetToTile/TargetToXYZ 不准備隊列，也不更新此標記。
- 有些搜尋指令直接透過橋給出答案； TicksTarget 不是任何目標變更的通用時間。

<a name="entry-api-uo-tickstarget-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-tickstarget-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.TicksTarget();
UO.Print("TicksTarget: " + Convert.ToString(result));
```

<a name="entry-api-uo-tickstarget-1記住準備的時刻直接腳本"></a>
#### 1。記住準備的時刻—直接腳本

**參數與執行流程：**

- 沒有爭論； WaitTargetSelf 更新高程。
- 時間戳以十分之一秒為單位。

```csharp
UO.WaitTargetSelf();
var stamp = UO.TicksTarget();
UO.Print(Convert.ToString(stamp));
UO.CancelWaitTarget();
```

<a name="entry-api-uo-tickstarget-2計算經過的時間---腳本函數"></a>
#### 2。計算經過的時間 - 腳本函數

**參數與執行流程：**

- UO.Wait=250 毫秒。
- 由於標記的離散性，過去通常是2或3，而不是250。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetObject("self");
    await Delay(250);
    var elapsed = UO.Timer() - UO.TicksTarget();
    UO.Print("Tenths: " + Convert.ToString(elapsed));
    UO.CancelWaitTarget();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-tickstarget-3確保數字serial---場景類別的時間相同"></a>
#### 3。確保數字serial - 場景類別的時間相同

**參數與執行流程：**

- 你的角色的selfId - int serial。
- 數字形式與字串形式一樣更新標記； TicksTarget沒有參數。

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
        var selfId = UO.Hex2Int(UO.GetSerial("self"));
        UO.WaitTargetObject(selfId);
        UO.Print(Convert.ToString(UO.TicksTarget()));
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tickstarget-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-tickstarget-uotickstarget--uotickstarget"></a>
#### `UO.TicksTarget()` — `UO.TicksTarget()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksTarget`](ZH-TW-Runtime-Helpers-1#helper-1b7ec99ebaac6a6e).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int TicksTarget() => ticksTarget;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-time"></a>

[Українська](UO-Commands-29#entry-api-uo-time) · [Русский](RU-UO-Commands-30#entry-api-uo-time) · [English](EN-UO-Commands-23#entry-api-uo-time) · [Deutsch](DE-UO-Commands-24#entry-api-uo-time) · [Français](FR-UO-Commands-25#entry-api-uo-time) · [Italiano](IT-UO-Commands-24#entry-api-uo-time) · [Español](ES-UO-Commands-24#entry-api-uo-time) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-time) · [日本語](JA-UO-Commands-27#entry-api-uo-time) · [한국어](KO-UO-Commands-25#entry-api-uo-time)

<a name="entry-api-uo-time-uotime"></a>
## UO.Time

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-time-c-簽章"></a>
### C# 簽章

```csharp
int UO.Time();
```

使用數字 HHMMSS 讀取計算機的本地時間。方便選擇允許的操作時間，而不是測量持續時間。

<a name="entry-api-uo-time-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-time-傳回值"></a>
### 傳回值

int HHMMSS、0..235959 具有有效的分鐘和秒。 07:29:35 -> 72935；午夜 -> 0。零是有效時間，不是錯誤或邏輯標誌false。

<a name="entry-api-uo-time-行為"></a>
### 行為

- 沒有參數，沒有帶參數的形式。空括號僅讀取時間：呼叫不會等待、啟動計時器或向遊戲發送資料包。
- RealTimeSource。現在讀取DateTime。 Now：電腦的本地日期/時間，不是UTC，不是分片時間，也不是遊戲時鐘。時區、夏令時和手動時鐘變更都會影響結果。每次通話都會捕捉到不同的時刻。
- 不保留前導零，不保留毫秒。數字上 13:00:00 減 12:59:59 給出 4041，雖然一秒鐘過去了。午夜時分，數值再次變為零。
- 不要減去日曆程式碼來計算延遲。使用 Timer() 和一次運行的兩個標記。日曆時鐘可能會倒退。

<a name="entry-api-uo-time-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-time-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Time();
UO.Print("Time: " + Convert.ToString(result));
```

<a name="entry-api-uo-time-1顯示各個時間欄位---直接腳本"></a>
#### 1。顯示各個時間欄位 - 直接腳本

**參數與執行流程：**

- 標記被讀取一次，以免混淆不同的秒數。 Int(stamp/10000) — 小時； Int(stamp/100) MOD 100 — 分鐘； MOD 100 – 秒。簡單字串不會用零填充字段。

```csharp
var stamp = UO.Time();
var hour = stamp / 10000;
var minute = stamp / 100 % 100;
var second = stamp % 100;
UO.Print(Convert.ToString(hour) + ":" + Convert.ToString(minute) + ":" + Convert.ToString(second));
```

<a name="entry-api-uo-time-2僅允許在晚間時段播放劇集---腳本功能"></a>
#### 2。僅允許在晚間時段播放劇集 - 腳本功能

**參數與執行流程：**

- 180000 - 18:00:00（含）； 220000 - 22:00:00 不包括在內。一項檢查決定是否繼續 Main。日程未註冊，系列不會自動開始。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var stamp = UO.Time();
    if (Truth(stamp >= 180000) && Truth(stamp < 220000))
    {
        UO.Print("Evening batch permitted by local schedule");
    }
    else
    {
        UO.Print("Outside the local schedule");
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-time-3考慮午夜之後的間隔---場景類"></a>
#### 3。考慮午夜之後的間隔 - 場景類

**參數與執行流程：**

- ClockInWindow(stamp,first,last) 接受有效的HHMMSS。 230000..20000 表示從 23:00（含）到 02:00（不含）：OR 考慮午夜。等邊界意味著空間隔。在安靜期間，主賽結束；該函數已完整給出。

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
        if (Truth(ClockInWindow(UO.Time(), 230000, 20000)))
        {
            UO.Print("Local quiet period; do not start a new batch");
            return null;
        }

        UO.Print("Outside the local quiet period");
        return null;
    }

    dynamic ClockInWindow(dynamic stamp, dynamic first, dynamic last)
    {
        if (Truth(first == last))
        {
            return false;
        }

        if (Truth(first < last))
        {
            return Truth(stamp >= first) && Truth(stamp < last);
        }

        return Truth(stamp >= first) || Truth(stamp < last);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-time-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-time-uotime--uotime"></a>
#### `UO.Time()` — `UO.Time()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Time`](ZH-TW-Runtime-Helpers-A#helper-ae980b23d1c98929).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Time()

        {

            var now = timeSource.Now;

            return now.Hour * 10000 + now.Minute * 100 + now.Second;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-timer"></a>

[Українська](UO-Commands-29#entry-api-uo-timer) · [Русский](RU-UO-Commands-30#entry-api-uo-timer) · [English](EN-UO-Commands-23#entry-api-uo-timer) · [Deutsch](DE-UO-Commands-24#entry-api-uo-timer) · [Français](FR-UO-Commands-25#entry-api-uo-timer) · [Italiano](IT-UO-Commands-24#entry-api-uo-timer) · [Español](ES-UO-Commands-24#entry-api-uo-timer) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-timer) · [日本語](JA-UO-Commands-27#entry-api-uo-timer) · [한국어](KO-UO-Commands-25#entry-api-uo-timer)

<a name="entry-api-uo-timer-uotimer"></a>
## UO.Timer

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-timer-c-簽章"></a>
### C# 簽章

```csharp
int UO.Timer();
```

讀取目前運轉時的運轉時間（以十分之一秒為單位）。適合您自己的延遲和動作標記。

<a name="entry-api-uo-timer-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-timer-傳回值"></a>
### 傳回值

int0..2147483647；單位是100毫秒。在 399 毫秒3 將返回。這是時鐘讀數，不是true/false，也不是剩餘充值。

<a name="entry-api-uo-timer-行為"></a>
### 行為

- 沒有參數，沒有帶參數的形式。空括號僅讀取時間：呼叫不會等待、啟動計時器或向遊戲發送資料包。
- 起源屬於該運行時實例。一個新的運行程式可能會收到一個新的時鐘；您無法比較不同運行的值或將它們儲存為絕對日期。在 UO.Wait 和腳本暫停期間，即時繼續計時。
- 十分之幾的小數部分被丟棄。大約2485.5天后，數量達到2147483647並保持在那裡，不會溢出。
- 這是您的延遲，而不是技能/咒語的伺服器冷卻時間或成功確認。該命令不允許您繞過伺服器對移動、咒語或腳本的限制。

<a name="entry-api-uo-timer-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-timer-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Timer();
UO.Print("Timer: " + Convert.ToString(result));
```

<a name="entry-api-uo-timer-1測量操作的持續時間---直接腳本"></a>
#### 1。測量操作的持續時間 - 直接腳本

**參數與執行流程：**

- WaitAsync(250) 請求 250 毫秒；實際延遲可能會更長。兩個標記之間的差值除以10.0即可獲得秒數。指示步驟UO.Timer - 100 ms。

```csharp
var started = UO.Timer();
await Delay(250);
var elapsed = UO.Timer() - started;
var seconds = elapsed / 10.0;
UO.Print("Elapsed seconds: " + Convert.ToString(seconds));

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-timer-2將等待已請求的十字線限制為三秒---腳本功能"></a>
#### 2。將等待已請求的十字線限制為三秒 - 腳本功能

**參數與執行流程：**

- 極限30以該函數的單位給出。 UO.Wait(50) 在檢查之間釋放執行。 UO.Targeting 讀取視線的存在；範例不施放或瞄準。如果景象沒有出現，則循環結束。
- 即使計數器已停止在限值int，對上限的額外檢查也會結束等待。示波器狀態會重複讀取，並且在讀數之間可能會發生變化。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var started = UO.Timer();
    while (Truth(UO.Timer() - started < 30) && !(Truth(UO.Targeting())))
    {
        if (Truth(UO.Timer() >= 2147483647))
        {
            break;
        }

        await Delay(50);
    }

    if (Truth(UO.Targeting()))
    {
        UO.Print("Target cursor available");
    }
    else
    {
        UO.Print("Target wait ended");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-timer-3自訂重試間隔函數---腳本類"></a>
#### 3。自訂重試間隔函數 - 腳本類

**參數與執行流程：**

- IntervalPassed(started,current,interval)在Main下完全定義。 Interval=5 — 半秒（以此時鐘為單位）。負區間、反轉和上界上的int給出false；精確地達到該區間給出true。
- 這是您的延遲，而不是技能/咒語的伺服器冷卻時間或成功確認。該命令不允許您繞過伺服器對移動、咒語或腳本的限制。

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
        var started = UO.Timer();
        await Delay(500);
        var ready = IntervalPassed(started, UO.Timer(), 5);
        if (Truth(ready))
        {
            UO.Print("Local retry interval passed");
        }

        return null;
    }

    dynamic IntervalPassed(dynamic started, dynamic current, dynamic interval)
    {
        if (Truth(interval < 0) || Truth(current < started))
        {
            return false;
        }

        if (Truth(current >= 2147483647))
        {
            return false;
        }

        return current - started >= interval;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-timer-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-timer-uotimer--uotimer"></a>
#### `UO.Timer()` — `UO.Timer()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](ZH-TW-Runtime-Helpers-D#helper-da88028ce0608a94).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Timer() => (int)Math.Max(0d, Math.Min(int.MaxValue, timeSource.SinceStart.TotalMilliseconds / 100d));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-togglefly"></a>

[Українська](UO-Commands-29#entry-api-uo-togglefly) · [Русский](RU-UO-Commands-30#entry-api-uo-togglefly) · [English](EN-UO-Commands-23#entry-api-uo-togglefly) · [Deutsch](DE-UO-Commands-24#entry-api-uo-togglefly) · [Français](FR-UO-Commands-25#entry-api-uo-togglefly) · [Italiano](IT-UO-Commands-24#entry-api-uo-togglefly) · [Español](ES-UO-Commands-24#entry-api-uo-togglefly) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-togglefly) · [日本語](JA-UO-Commands-27#entry-api-uo-togglefly) · [한국어](KO-UO-Commands-25#entry-api-uo-togglefly)

<a name="entry-api-uo-togglefly-uotogglefly"></a>
## UO.ToggleFly

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-togglefly-c-簽章"></a>
### C# 簽章

```csharp
void UO.ToggleFly();
```

請求切換您自己的石像鬼的飛行：從地面到飛行，從飛行到地面。這是一個動作，UO.Flying()只檢查狀態。該命令在需要某種模式的路由之前很有用。

<a name="entry-api-uo-togglefly-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-togglefly-傳回值"></a>
### 傳回值

void - 沒有價值。這不是true/false或伺服器確認。處理完伺服器回應後，透過UO.Flying()查看實際結果。

<a name="entry-api-uo-togglefly-行為"></a>
### 行為

- 唯一的形式是UO.ToggleFly()，沒有ID、座標和參數true/false。與你的個性有關；無法更改其他mobile的航班。
- 使用子命令 0x0032 發送請求 0xBF。呼叫本身不會檢查種族、協議版本、伺服器權限或當前模式；在支援飛行的伺服器上為您自己的石像鬼選擇它。
- 伺服器可能會發生故障，狀態更新會稍後出現。不要在等待循環中呼叫ToggleFly：再次呼叫可能會取消先前的切換。發送一個請求並讀取 Flying，直到逾時。
- 高度Z和飛行標誌是不同的數據。 UO.Flying()回傳int1/true或0/false；如果沒有字元或舊協議，false也是可以的。

<a name="entry-api-uo-togglefly-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-togglefly-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ToggleFly");
UO.ToggleFly();
```

<a name="entry-api-uo-togglefly-1如有必要啟用飛行並檢查結果---直接腳本"></a>
#### 1。如有必要，啟用飛行並檢查結果 - 直接腳本

**參數與執行流程：**

- 此範例適用於支援飛行的伺服器上的 Gargoyle。如果觀察到飛行，則EnsureFlight(timeoutMs) ​​回傳1/true，否則回傳0/false。 2000 — 等待限制（以毫秒為單位）；每 50 毫秒檢查一次。如果您已經在飛行，則不會呼叫 ToggleFly。最多發送一個請求，然後檢查回應狀態。腳本暫停/調度程序延遲可以增加即時性。

```csharp
if (Truth(await EnsureFlight(2000)))
{
    UO.Print("Flight confirmed; ready for the next stage");
}
else
{
    UO.Print("Flight not confirmed; route was not started");
}

async Task<dynamic> EnsureFlight(dynamic timeoutMs)
{
    if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
    {
        return false;
    }
    if (Truth(UO.Flying()))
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
        if (Truth(UO.Flying()))
        {
            return true;
        }
        await Delay(50);
        waited += 50;
    }
    return UO.Flying();
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-togglefly-2僅在飛行期間請求登機---腳本函數"></a>
#### 2。僅在飛行期間請求登機 - 腳本函數

**參數與執行流程：**

- 最多40等待50毫秒，僅一個請求。 Connected 檢查可防止將關閉視為成功著陸。暫停腳本會增加實際時間。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()) && Truth(UO.Flying()))
    {
        UO.ToggleFly();
        var checks = 0;
        while (Truth(UO.Connected()) && Truth(UO.Flying()) && Truth(checks < 40))
        {
            await Delay(50);
            checks += 1;
        }

        if (Truth(UO.Connected()) && !(Truth(UO.Flying())))
        {
            UO.Print("Landing state observed");
        }
        else
        {
            UO.Print("Landing not confirmed");
        }
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-togglefly-3熱鍵的手動切換命令---腳本類"></a>
#### 3。熱鍵的手動切換命令 - 腳本類

**參數與執行流程：**

- 將 Main 指派給一個鍵以進行一次切換請求。這不是EnsureFlight：在航班請求著陸時再次按下。一個按鍵重複或兩個並行腳本可以發送多個請求；這裡沒有安裝限制器。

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
        if (Truth(UO.Connected()) && !(Truth(UO.Dead())))
        {
            UO.ToggleFly();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-togglefly-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-togglefly-uotogglefly--uotogglefly"></a>
#### `UO.ToggleFly()` — `UO.ToggleFly()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-2#helper-2e386a3a55928f91).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ToggleFly`](ZH-TW-Runtime-Helpers-B#helper-b22f68177b160b13): `bridge.ToggleFly()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "togglefly": bridge.ToggleFly(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-track"></a>

[Українська](UO-Commands-29#entry-api-uo-track) · [Русский](RU-UO-Commands-30#entry-api-uo-track) · [English](EN-UO-Commands-23#entry-api-uo-track) · [Deutsch](DE-UO-Commands-24#entry-api-uo-track) · [Français](FR-UO-Commands-25#entry-api-uo-track) · [Italiano](IT-UO-Commands-24#entry-api-uo-track) · [Español](ES-UO-Commands-24#entry-api-uo-track) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-track) · [日本語](JA-UO-Commands-27#entry-api-uo-track) · [한국어](KO-UO-Commands-25#entry-api-uo-track)

<a name="entry-api-uo-track-uotrack"></a>
## UO.Track

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-track-c-簽章"></a>
### C# 簽章

```csharp
void UO.Track();
void UO.Track(object? flag);
void UO.Track(object? flagRaw, object? x, object? y);
```

建立或刪除指向座標的局部箭頭。幫助標記返回地點。不觸發追蹤技能，不搜尋生物，也不移動角色。

<a name="entry-api-uo-track-參數"></a>
### 參數

- `flag` — 0 — 移除局部箭頭；任何其他整體表演。 UO.Track() 和 UO.Track(1) 將其放置在角色目前的 X/Y 位置。 UO.Track(1, x, y) 將其放置在指定點； UO.Track(0, x, y) 忽略座標。註冊的API中不包含二參數形式。
- `flagRaw` — 0 — 移除局部箭頭；任何其他整體表演。 UO.Track() 和 UO.Track(1) 將其放置在角色目前的 X/Y 位置。 UO.Track(1, x, y) 將其放置在指定點； UO.Track(0, x, y) 忽略座標。註冊的API中不包含二參數形式。
- `x` — 目前地圖上的單元座標，而非視窗像素。不接受 Z 和卡號。選擇地圖上的現有點；該團隊不會檢查地形、繪製路線或追蹤移動目標。
- `y` — 目前地圖上的單元座標，而非視窗像素。不接受 Z 和卡號。選擇地圖上的現有點；該團隊不會檢查地形、繪製路線或追蹤移動目標。

<a name="entry-api-uo-track-傳回值"></a>
### 傳回值

void - 无值；该命令不会返回移动成功或bool。僅更改本地令牌。

<a name="entry-api-uo-track-行為"></a>
### 行為

- 伺服器和本地箭頭是分開儲存的。 Track(0) 不會移除伺服器箭頭。如果沒有圖形，標記將被儲存並在視窗開啟時出現。關閉遊戲視窗不會刪除標記；斷開連接會清除它們。伺服器可以移動或移除其箭頭。座標並不能證明目標是可以實現的。
- 目前地圖上的單元座標，而不是視窗像素。不接受 Z 和卡號。選擇地圖上的現有點；該團隊不會檢查地形、繪製路線或追蹤移動目標。
- 0 — 刪除局部箭頭；任何其他整體表演。 UO.Track() 和 UO.Track(1) 將其放置在角色目前的 X/Y 位置。 UO.Track(1, x, y) 將其放置在指定點； UO.Track(0, x, y) 忽略座標。註冊的API中不包含二參數形式。

<a name="entry-api-uo-track-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-track-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.Track");
UO.Track();
```

<a name="entry-api-uo-track-1直接應用-直接腳本"></a>
#### 1。直接應用-直接腳本

**參數與執行流程：**

- UO.Track() 記住當前點：離開後，箭頭指向返回。該點不會隨著角色自動更新。

```csharp
UO.Track();
```

<a name="entry-api-uo-track-2遊戲條件-場景功能"></a>
#### 2。遊戲條件-場景功能

**參數與執行流程：**

- 在目前地圖上顯示指向1450,1690的局部箭頭。如果您已經在一個方格內，則 Track(0) ​​會將其刪除。替換你的座標。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 1450;
    var y = 1690;
    UO.Track(1, x, y);
    if (Truth(UO.GetDistance(x, y) <= 1))
    {
        UO.Track(0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-track-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- MarkIfDistant 函數使用相同的 X/Y 和距離：如果目標距離超過兩個單元格，則放置一個箭頭，否則將其刪除。整個函數如下圖所示；這裡沒有任何進展，也沒有成就的期望。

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
        MarkIfDistant(1450, 1690);
        return null;
    }

    void MarkIfDistant(dynamic x, dynamic y)
    {
        if (Truth(UO.GetDistance(x, y) > 2))
        {
            UO.Track(1, x, y);
        }
        else
        {
            UO.Track(0);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-track-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-track-uotrack--uotrack"></a>
#### `UO.Track()` — `UO.Track()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](ZH-TW-Runtime-Helpers-C#helper-cfd336780e1cc50d).
- [`InjectionScript.Runtime.InjectionApiUO.Track`](ZH-TW-Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(1, GetX(), GetY())`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](ZH-TW-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](ZH-TW-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Track() => Track(1, GetX(), GetY());
```

<a name="entry-api-uo-track-uotrackflag--uotrackany"></a>
#### `UO.Track(flag)` — `UO.Track(Any)`

**參數:** `flag` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](ZH-TW-Runtime-Helpers-6#helper-6cbc3862ce739a06).
- [`InjectionScript.Runtime.InjectionApiUO.Track`](ZH-TW-Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(NumberConversions.ToInt(flag), GetX(), GetY())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(flag)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](ZH-TW-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](ZH-TW-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Track(InjectionValue flag) => Track(NumberConversions.ToInt(flag), GetX(), GetY());
```

<a name="entry-api-uo-track-uotrackflagraw-x-y--uotrackanyanyany"></a>
#### `UO.Track(flagRaw, x, y)` — `UO.Track(Any,Any,Any)`

**參數:** `flagRaw` (Any), `x` (Any), `y` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](ZH-TW-Runtime-Helpers-8#helper-8d9d6e46aa94a6d8).
- [`InjectionScript.Runtime.InjectionApiUO.Track`](ZH-TW-Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(NumberConversions.ToInt(flagRaw), NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(flagRaw)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Track(InjectionValue flagRaw, InjectionValue x, InjectionValue y)

            => Track(NumberConversions.ToInt(flagRaw), NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tradecheck"></a>

[Українська](UO-Commands-30#entry-api-uo-tradecheck) · [Русский](RU-UO-Commands-30#entry-api-uo-tradecheck) · [English](EN-UO-Commands-23#entry-api-uo-tradecheck) · [Deutsch](DE-UO-Commands-24#entry-api-uo-tradecheck) · [Français](FR-UO-Commands-25#entry-api-uo-tradecheck) · [Italiano](IT-UO-Commands-24#entry-api-uo-tradecheck) · [Español](ES-UO-Commands-24#entry-api-uo-tradecheck) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tradecheck) · [日本語](JA-UO-Commands-27#entry-api-uo-tradecheck) · [한국어](KO-UO-Commands-25#entry-api-uo-tradecheck)

<a name="entry-api-uo-tradecheck-uotradecheck"></a>
## UO.TradeCheck

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-tradecheck-c-簽章"></a>
### C# 簽章

```csharp
int UO.TradeCheck(object? windowIndex);
dynamic UO.TradeCheck(object? tradeNum, object? num);
int UO.TradeCheck(object? windowIndex, object? checkbox, object? stateValue);
```

讀取同意標誌；三參數形式也修改自己的複選框。

<a name="entry-api-uo-tradecheck-參數"></a>
### 參數

- `windowIndex` — 整數：從0到TradeCount()-1的目前視窗索引。負數或缺失索引會產生空白結果。這不是serial。
- `tradeNum` — 整數：從0到TradeCount()-1的目前視窗索引。負數或缺失索引會產生空白結果。這不是serial。
- `num` — 僅二參數形式：1 — 自己的旗幟，2 — 夥伴的旗幟；其他意義給出0。 TradeNum 這裡從0 開始。
- `checkbox` — 僅三參數形式：0 — 您自己的旗幟，1 — 您夥伴的旗幟。別人的標誌只能讀取； 0給了另一個意義。
- `stateValue` — 僅適用於複選框=0：0/false 刪除同意，包括任何非零數字/true。如果 checkbox=1 該值將被忽略。

<a name="entry-api-uo-tradecheck-傳回值"></a>
### 傳回值

int: 1（滿足條件）-選取的複選框被選取； 0（不滿足條件）- 已移除、窗戶缺失或側面不正確。記錄表單傳回狀態而非成功交易的指示：清除複選框回傳0。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="entry-api-uo-tradecheck-行為"></a>
### 行為

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 給窗戶編號 1; TradeContainer/TradeOpponent/TradeName 和所有形式 TradeCheck - 和 0。這是該客戶端的一個明顯的兼容性：不同引擎的外部參考書使用不同的參考點。
- 讀取是使用當前世界的即時視窗在遊戲執行緒上執行的。關閉的窗戶不算數。讀取呼叫不發送資料包，也不等待回應。開啟、關閉、移至頂部視窗時，UI的順序可以改變；該號碼不是永久標識符。
- ConfirmTrade及其TradeCheck記錄僅在同意發生變化時發送資料包。別人是否同意由伺服器決定。 CancelTrade 發送取消一次。 1/true是本地狀態/處理，不保證交換完成。名稱和雙方協議並不能證明物品的成分沒有改變。

<a name="entry-api-uo-tradecheck-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-tradecheck-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.TradeCheck(0);
UO.Print("TradeCheck: " + Convert.ToString(result));
```

<a name="entry-api-uo-tradecheck-1直接閱讀或行動直接腳本"></a>
#### 1。直接閱讀或行動—直接腳本

**參數與執行流程：**

- UO.TradeCheck(0)和UO.TradeCheck(0,1)讀取第一個視窗的協定； UO.TradeCheck(0,2) - 別人的。沒有錄音，也沒有自動確認。

```csharp
var own = UO.TradeCheck(0);
var sameOwn = UO.TradeCheck(0, 1);
var other = UO.TradeCheck(0, 2);
UO.Print(Convert.ToString(own) + "/" + Convert.ToString(sameOwn) + "/" + Convert.ToString(other));
```

<a name="entry-api-uo-tradecheck-2其他腳本和選項---腳本功能"></a>
#### 2。其他腳本和選項 - 腳本功能

**參數與執行流程：**

- UO.TradeCheck(0,0,false)撤回同意。 UO.TradeCheck(0,1,false) 只讀伴侶的同意： false 無法改變別人的立場。我們期待退出後的結果0。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cleared = UO.TradeCheck(0, 0, false);
    var other = UO.TradeCheck(0, 1, false);
    UO.Print(Convert.ToString(cleared) + "/" + Convert.ToString(other));
    return null;
}
```

<a name="entry-api-uo-tradecheck-3具有所有功能的完整助手---腳本類"></a>
#### 3。具有所有功能的完整助手 - 腳本類

**參數與執行流程：**

- 助手是完整給的，實際上是從 Main 調用的。 Range/ID 檢查降低了錯誤的風險，但多個呼叫不是原子的：視窗可以在它們之間改變。對於動作 expectedPartner — 已儲存serial 角色；這不是對交易價格或內容的評論。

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
        var accepted = BothAccepted(0);
        if (Truth(Truth(accepted) == true))
        {
            UO.Print("Both boxes are checked; server completion is not known");
        }

        return null;
    }

    dynamic BothAccepted(dynamic index)
    {
        if (Truth(index < 0) || Truth(index >= UO.TradeCount()))
        {
            return false;
        }

        var own = UO.TradeCheck(index, 1);
        var other = UO.TradeCheck(index, 2);
        return Truth(Truth(own) == true) && Truth(Truth(other) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tradecheck-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-tradecheck-uotradecheckwindowindex--uotradecheckany"></a>
#### `UO.TradeCheck(windowIndex)` — `UO.TradeCheck(Any)`

**參數:** `windowIndex` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeCheck`](ZH-TW-Runtime-Helpers-3#helper-3de91eb0fe7f52a4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck`](ZH-TW-Runtime-Helpers-F#helper-fb1485e00b69450c): `bridge.TradeCheck(NumberConversions.ToInt(windowIndex), 0, 0, false)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int TradeCheck(InjectionValue windowIndex)

            => bridge.TradeCheck(NumberConversions.ToInt(windowIndex), 0, 0, false);
```

<a name="entry-api-uo-tradecheck-uotradechecktradenum-num--uotradecheckanyany"></a>
#### `UO.TradeCheck(tradeNum, num)` — `UO.TradeCheck(Any,Any)`

**參數:** `tradeNum` (Any), `num` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-1#helper-1432cb2754bd1f7b).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck`](ZH-TW-Runtime-Helpers-F#helper-fb1485e00b69450c): `bridge.TradeCheck(Arg(0), tradeSide - 1, 0, false)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "tradecheck":

                    // The compatibility reader uses participants 1/2; the legacy

                    // one/three-argument forms use checkbox indices 0/1.

                    int tradeSide = Arg(1);

                    return new InjectionValue(tradeSide is 1 or 2

                        ? bridge.TradeCheck(Arg(0), tradeSide - 1, 0, false) : 0);
```

<a name="entry-api-uo-tradecheck-uotradecheckwindowindex-checkbox-statevalue--uotradecheckanyanyany"></a>
#### `UO.TradeCheck(windowIndex, checkbox, stateValue)` — `UO.TradeCheck(Any,Any,Any)`

**參數:** `windowIndex` (Any), `checkbox` (Any), `stateValue` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeCheck`](ZH-TW-Runtime-Helpers-6#helper-66b335b0beda9251).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck`](ZH-TW-Runtime-Helpers-F#helper-fb1485e00b69450c): `bridge.TradeCheck(NumberConversions.ToInt(windowIndex), NumberConversions.ToInt(checkbox), NumberConversions.ToInt(stateValue), true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int TradeCheck(InjectionValue windowIndex, InjectionValue checkbox, InjectionValue stateValue)

            => bridge.TradeCheck(NumberConversions.ToInt(windowIndex), NumberConversions.ToInt(checkbox), NumberConversions.ToInt(stateValue), true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tradecontainer"></a>

[Українська](UO-Commands-30#entry-api-uo-tradecontainer) · [Русский](RU-UO-Commands-30#entry-api-uo-tradecontainer) · [English](EN-UO-Commands-23#entry-api-uo-tradecontainer) · [Deutsch](DE-UO-Commands-24#entry-api-uo-tradecontainer) · [Français](FR-UO-Commands-25#entry-api-uo-tradecontainer) · [Italiano](IT-UO-Commands-24#entry-api-uo-tradecontainer) · [Español](ES-UO-Commands-24#entry-api-uo-tradecontainer) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tradecontainer) · [日本語](JA-UO-Commands-27#entry-api-uo-tradecontainer) · [한국어](KO-UO-Commands-25#entry-api-uo-tradecontainer)

<a name="entry-api-uo-tradecontainer-uotradecontainer"></a>
## UO.TradeContainer

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-tradecontainer-c-簽章"></a>
### C# 簽章

```csharp
string UO.TradeContainer(object? windowIndex);
```

以十六進位字串形式傳回其交換容器的serial。

<a name="entry-api-uo-tradecontainer-參數"></a>
### 參數

- `windowIndex` — 整數：從0到TradeCount()-1的目前視窗索引。負數或缺失索引會產生空白結果。這不是serial。

<a name="entry-api-uo-tradecontainer-傳回值"></a>
### 傳回值

string：十六進位形式「0x40000011」；若沒有窗戶，則為「0x00000000」。這是其容器的 ID，而不是 bool，也不是空字串。

<a name="entry-api-uo-tradecontainer-行為"></a>
### 行為

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 給窗戶編號 1; TradeContainer/TradeOpponent/TradeName 和所有形式 TradeCheck - 和 0。這是該客戶端的一個明顯的兼容性：不同引擎的外部參考書使用不同的參考點。
- 讀取是使用當前世界的即時視窗在遊戲執行緒上執行的。關閉的窗戶不算數。讀取呼叫不發送資料包，也不等待回應。開啟、關閉、移至頂部視窗時，UI的順序可以改變；該號碼不是永久標識符。
- ConfirmTrade及其TradeCheck記錄僅在同意發生變化時發送資料包。別人是否同意由伺服器決定。 CancelTrade 發送取消一次。 1/true是本地狀態/處理，不保證交換完成。名稱和雙方協議並不能證明物品的成分沒有改變。

<a name="entry-api-uo-tradecontainer-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-tradecontainer-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.TradeContainer(0);
UO.Print("TradeContainer: " + Convert.ToString(result));
```

<a name="entry-api-uo-tradecontainer-1直接閱讀或行動直接腳本"></a>
#### 1。直接閱讀或行動—直接腳本

**參數與執行流程：**

- 呼叫一次，結果儲存在 value/result 中。 0 是第一個索引，1 是第一個數字（請參閱此指令的語法）。 HEX 顯示數字serial； Convert.ToString — 數字或字串。

```csharp
var value = UO.TradeContainer(0);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-tradecontainer-2其他腳本和選項---腳本功能"></a>
#### 2。其他腳本和選項 - 腳本功能

**參數與執行流程：**

- Total — 視窗數量的快照；索引 - 目前索引/編號。枚舉示例沒有證實任何事情。在 GetTradeContainer 中，兩個呼叫讀取第一個視窗 (1) 的容器 (1) ​​和其他人的 (2)。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(0); index <= total - 1; index += (int)(1))
    {
        var value = UO.TradeContainer(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="entry-api-uo-tradecontainer-3具有所有功能的完整助手---腳本類"></a>
#### 3。具有所有功能的完整助手 - 腳本類

**參數與執行流程：**

- 助手是完整給的，實際上是從 Main 調用的。 Range/ID 檢查降低了錯誤的風險，但多個呼叫不是原子的：視窗可以在它們之間改變。對於動作 expectedPartner — 已儲存serial 角色；這不是對交易價格或內容的評論。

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
        var value = ReadTradeValue(0);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 0) || Truth(index >= total + 0))
        {
            return "0x00000000";
        }

        return UO.TradeContainer(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tradecontainer-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-tradecontainer-uotradecontainerwindowindex--uotradecontainerany"></a>
#### `UO.TradeContainer(windowIndex)` — `UO.TradeContainer(Any)`

**參數:** `windowIndex` (Any)

**結果:** `string` / `String`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeContainer`](ZH-TW-Runtime-Helpers-3#helper-3e1aa8178a082c81).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](ZH-TW-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(bridge.TradeContainer(NumberConversions.ToInt(windowIndex)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeContainer`](ZH-TW-Runtime-Helpers-2#helper-278d1f2efa1df76b): `bridge.TradeContainer(NumberConversions.ToInt(windowIndex))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string TradeContainer(InjectionValue windowIndex) => NumberConversions.ToHex(bridge.TradeContainer(NumberConversions.ToInt(windowIndex)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tradecount"></a>

[Українська](UO-Commands-30#entry-api-uo-tradecount) · [Русский](RU-UO-Commands-30#entry-api-uo-tradecount) · [English](EN-UO-Commands-23#entry-api-uo-tradecount) · [Deutsch](DE-UO-Commands-25#entry-api-uo-tradecount) · [Français](FR-UO-Commands-25#entry-api-uo-tradecount) · [Italiano](IT-UO-Commands-24#entry-api-uo-tradecount) · [Español](ES-UO-Commands-24#entry-api-uo-tradecount) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tradecount) · [日本語](JA-UO-Commands-27#entry-api-uo-tradecount) · [한국어](KO-UO-Commands-25#entry-api-uo-tradecount)

<a name="entry-api-uo-tradecount-uotradecount"></a>
## UO.TradeCount

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-tradecount-c-簽章"></a>
### C# 簽章

```csharp
int UO.TradeCount();
```

傳回開啟的交換視窗的數量。

<a name="entry-api-uo-tradecount-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-tradecount-傳回值"></a>
### 傳回值

int：來自0的視窗數。這是一個數量，不是bool；要檢查可用性，請使用 > 0。

<a name="entry-api-uo-tradecount-行為"></a>
### 行為

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 給窗戶編號 1; TradeContainer/TradeOpponent/TradeName 和所有形式 TradeCheck - 和 0。這是該客戶端的一個明顯的兼容性：不同引擎的外部參考書使用不同的參考點。
- 讀取是使用當前世界的即時視窗在遊戲執行緒上執行的。關閉的窗戶不算數。讀取呼叫不發送資料包，也不等待回應。開啟、關閉、移至頂部視窗時，UI的順序可以改變；該號碼不是永久標識符。
- ConfirmTrade及其TradeCheck記錄僅在同意發生變化時發送資料包。別人是否同意由伺服器決定。 CancelTrade 發送取消一次。 1/true是本地狀態/處理，不保證交換完成。名稱和雙方協議並不能證明物品的成分沒有改變。

<a name="entry-api-uo-tradecount-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-tradecount-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.TradeCount();
UO.Print("TradeCount: " + Convert.ToString(result));
```

<a name="entry-api-uo-tradecount-1直接閱讀或行動直接腳本"></a>
#### 1。直接閱讀或行動—直接腳本

**參數與執行流程：**

- 呼叫一次，結果儲存在 value/result 中。 0 是第一個索引，1 是第一個數字（請參閱此指令的語法）。 HEX 顯示數字serial； Convert.ToString — 數字或字串。

```csharp
var value = UO.TradeCount();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-tradecount-2其他腳本和選項---腳本功能"></a>
#### 2。其他腳本和選項 - 腳本功能

**參數與執行流程：**

- 前/後 - 兩個獨立的快照，間隔 500 毫秒。暫停並不等待特定的交換；在讀數之間，狀態可能會改變幾次。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.TradeCount();
    await Delay(500);
    var after = UO.TradeCount();
    UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-tradecount-3具有所有功能的完整助手---腳本類"></a>
#### 3。具有所有功能的完整助手 - 腳本類

**參數與執行流程：**

- 助手是完整給的，實際上是從 Main 調用的。 Range/ID 檢查降低了錯誤的風險，但多個呼叫不是原子的：視窗可以在它們之間改變。對於動作 expectedPartner — 已儲存serial 角色；這不是對交易價格或內容的評論。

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
        var value = ReadTradeState();
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeState()
    {
        return UO.TradeCount();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tradecount-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-tradecount-uotradecount--uotradecount"></a>
#### `UO.TradeCount()` — `UO.TradeCount()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeCount`](ZH-TW-Runtime-Helpers-4#helper-4e892098d58c7d3b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCount`](ZH-TW-Runtime-Helpers-0#helper-097b3d17d421b097): `bridge.TradeCount()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int TradeCount() => bridge.TradeCount();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tradename"></a>

[Українська](UO-Commands-30#entry-api-uo-tradename) · [Русский](RU-UO-Commands-30#entry-api-uo-tradename) · [English](EN-UO-Commands-23#entry-api-uo-tradename) · [Deutsch](DE-UO-Commands-25#entry-api-uo-tradename) · [Français](FR-UO-Commands-25#entry-api-uo-tradename) · [Italiano](IT-UO-Commands-24#entry-api-uo-tradename) · [Español](ES-UO-Commands-24#entry-api-uo-tradename) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tradename) · [日本語](JA-UO-Commands-27#entry-api-uo-tradename) · [한국어](KO-UO-Commands-25#entry-api-uo-tradename)

<a name="entry-api-uo-tradename-uotradename"></a>
## UO.TradeName

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-tradename-c-簽章"></a>
### C# 簽章

```csharp
string UO.TradeName(object? windowIndex);
```

透過從零開始的索引從交換視窗傳回合作夥伴的名稱。

<a name="entry-api-uo-tradename-參數"></a>
### 參數

- `windowIndex` — 整數：從0到TradeCount()-1的目前視窗索引。負數或缺失索引會產生空白結果。這不是serial。

<a name="entry-api-uo-tradename-傳回值"></a>
### 傳回值

string：已儲存的夥伴名稱；如果沒有視窗/名稱，則為空字串。不使用容器項目名稱。

<a name="entry-api-uo-tradename-行為"></a>
### 行為

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 給窗戶編號 1; TradeContainer/TradeOpponent/TradeName 和所有形式 TradeCheck - 和 0。這是該客戶端的一個明顯的兼容性：不同引擎的外部參考書使用不同的參考點。
- 讀取是使用當前世界的即時視窗在遊戲執行緒上執行的。關閉的窗戶不算數。讀取呼叫不發送資料包，也不等待回應。開啟、關閉、移至頂部視窗時，UI的順序可以改變；該號碼不是永久標識符。
- ConfirmTrade及其TradeCheck記錄僅在同意發生變化時發送資料包。別人是否同意由伺服器決定。 CancelTrade 發送取消一次。 1/true是本地狀態/處理，不保證交換完成。名稱和雙方協議並不能證明物品的成分沒有改變。

<a name="entry-api-uo-tradename-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-tradename-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.TradeName(0);
UO.Print("TradeName: " + Convert.ToString(result));
```

<a name="entry-api-uo-tradename-1直接閱讀或行動直接腳本"></a>
#### 1。直接閱讀或行動—直接腳本

**參數與執行流程：**

- 呼叫一次，結果儲存在 value/result 中。 0 是第一個索引，1 是第一個數字（請參閱此指令的語法）。 HEX 顯示數字serial； Convert.ToString — 數字或字串。

```csharp
var value = UO.TradeName(0);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-tradename-2其他腳本和選項---腳本功能"></a>
#### 2。其他腳本和選項 - 腳本功能

**參數與執行流程：**

- Total — 視窗數量的快照；索引 - 目前索引/編號。枚舉示例沒有證實任何事情。在 GetTradeContainer 中，兩個呼叫讀取第一個視窗 (1) 的容器 (1) ​​和其他人的 (2)。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(0); index <= total - 1; index += (int)(1))
    {
        var value = UO.TradeName(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="entry-api-uo-tradename-3具有所有功能的完整助手---腳本類"></a>
#### 3。具有所有功能的完整助手 - 腳本類

**參數與執行流程：**

- 助手是完整給的，實際上是從 Main 調用的。 Range/ID 檢查降低了錯誤的風險，但多個呼叫不是原子的：視窗可以在它們之間改變。對於動作 expectedPartner — 已儲存serial 角色；這不是對交易價格或內容的評論。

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
        var value = ReadTradeValue(0);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 0) || Truth(index >= total + 0))
        {
            return "";
        }

        return UO.TradeName(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tradename-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-tradename-uotradenamewindowindex--uotradenameany"></a>
#### `UO.TradeName(windowIndex)` — `UO.TradeName(Any)`

**參數:** `windowIndex` (Any)

**結果:** `string` / `String`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeName`](ZH-TW-Runtime-Helpers-A#helper-a38dd701b305e764).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeName`](ZH-TW-Runtime-Helpers-3#helper-30d163f0a3f82410): `bridge.TradeName(NumberConversions.ToInt(windowIndex))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string TradeName(InjectionValue windowIndex) => bridge.TradeName(NumberConversions.ToInt(windowIndex));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tradeopponent"></a>

[Українська](UO-Commands-30#entry-api-uo-tradeopponent) · [Русский](RU-UO-Commands-30#entry-api-uo-tradeopponent) · [English](EN-UO-Commands-23#entry-api-uo-tradeopponent) · [Deutsch](DE-UO-Commands-25#entry-api-uo-tradeopponent) · [Français](FR-UO-Commands-25#entry-api-uo-tradeopponent) · [Italiano](IT-UO-Commands-24#entry-api-uo-tradeopponent) · [Español](ES-UO-Commands-24#entry-api-uo-tradeopponent) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tradeopponent) · [日本語](JA-UO-Commands-27#entry-api-uo-tradeopponent) · [한국어](KO-UO-Commands-25#entry-api-uo-tradeopponent)

<a name="entry-api-uo-tradeopponent-uotradeopponent"></a>
## UO.TradeOpponent

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-tradeopponent-c-簽章"></a>
### C# 簽章

```csharp
string UO.TradeOpponent(object? windowIndex);
```

以十六進位字串形式傳回夥伴容器的serial；這不是 ID 角色。

<a name="entry-api-uo-tradeopponent-參數"></a>
### 參數

- `windowIndex` — 整數：從0到TradeCount()-1的目前視窗索引。負數或缺失索引會產生空白結果。這不是serial。

<a name="entry-api-uo-tradeopponent-傳回值"></a>
### 傳回值

string：別人容器ID2的十六進位serial；如果沒有窗戶，則為「0x00000000」。對於 ID 字符，請使用 GetTradeOpponent(索引 + 1)。

<a name="entry-api-uo-tradeopponent-行為"></a>
### 行為

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 給窗戶編號 1; TradeContainer/TradeOpponent/TradeName 和所有形式 TradeCheck - 和 0。這是該客戶端的一個明顯的兼容性：不同引擎的外部參考書使用不同的參考點。
- 讀取是使用當前世界的即時視窗在遊戲執行緒上執行的。關閉的窗戶不算數。讀取呼叫不發送資料包，也不等待回應。開啟、關閉、移至頂部視窗時，UI的順序可以改變；該號碼不是永久標識符。
- ConfirmTrade及其TradeCheck記錄僅在同意發生變化時發送資料包。別人是否同意由伺服器決定。 CancelTrade 發送取消一次。 1/true是本地狀態/處理，不保證交換完成。名稱和雙方協議並不能證明物品的成分沒有改變。

<a name="entry-api-uo-tradeopponent-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-tradeopponent-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.TradeOpponent(0);
UO.Print("TradeOpponent: " + Convert.ToString(result));
```

<a name="entry-api-uo-tradeopponent-1直接閱讀或行動直接腳本"></a>
#### 1。直接閱讀或行動—直接腳本

**參數與執行流程：**

- 呼叫一次，結果儲存在 value/result 中。 0 是第一個索引，1 是第一個數字（請參閱此指令的語法）。 HEX 顯示數字serial； Convert.ToString — 數字或字串。

```csharp
var value = UO.TradeOpponent(0);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-tradeopponent-2其他腳本和選項---腳本功能"></a>
#### 2。其他腳本和選項 - 腳本功能

**參數與執行流程：**

- Total — 視窗數量的快照；索引 - 目前索引/編號。枚舉示例沒有證實任何事情。在 GetTradeContainer 中，兩個呼叫讀取第一個視窗 (1) 的容器 (1) ​​和其他人的 (2)。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(0); index <= total - 1; index += (int)(1))
    {
        var value = UO.TradeOpponent(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="entry-api-uo-tradeopponent-3具有所有功能的完整助手---腳本類"></a>
#### 3。具有所有功能的完整助手 - 腳本類

**參數與執行流程：**

- 助手是完整給的，實際上是從 Main 調用的。 Range/ID 檢查降低了錯誤的風險，但多個呼叫不是原子的：視窗可以在它們之間改變。對於動作 expectedPartner — 已儲存serial 角色；這不是對交易價格或內容的評論。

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
        var value = ReadTradeValue(0);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 0) || Truth(index >= total + 0))
        {
            return "0x00000000";
        }

        return UO.TradeOpponent(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tradeopponent-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-tradeopponent-uotradeopponentwindowindex--uotradeopponentany"></a>
#### `UO.TradeOpponent(windowIndex)` — `UO.TradeOpponent(Any)`

**參數:** `windowIndex` (Any)

**結果:** `string` / `String`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeOpponent`](ZH-TW-Runtime-Helpers-E#helper-e3e25cb332a4d5d1).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](ZH-TW-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(bridge.TradeOpponent(NumberConversions.ToInt(windowIndex)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeOpponent`](ZH-TW-Runtime-Helpers-F#helper-fdd0547985e4bde3): `bridge.TradeOpponent(NumberConversions.ToInt(windowIndex))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string TradeOpponent(InjectionValue windowIndex) => NumberConversions.ToHex(bridge.TradeOpponent(NumberConversions.ToInt(windowIndex)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-uoamessage"></a>

[Українська](UO-Commands-30#entry-api-uo-uoamessage) · [Русский](RU-UO-Commands-30#entry-api-uo-uoamessage) · [English](EN-UO-Commands-23#entry-api-uo-uoamessage) · [Deutsch](DE-UO-Commands-25#entry-api-uo-uoamessage) · [Français](FR-UO-Commands-25#entry-api-uo-uoamessage) · [Italiano](IT-UO-Commands-24#entry-api-uo-uoamessage) · [Español](ES-UO-Commands-24#entry-api-uo-uoamessage) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-uoamessage) · [日本語](JA-UO-Commands-27#entry-api-uo-uoamessage) · [한국어](KO-UO-Commands-25#entry-api-uo-uoamessage)

<a name="entry-api-uo-uoamessage-uouoamessage"></a>
## UO.UOAMessage

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-uoamessage-c-簽章"></a>
### C# 簽章

```csharp
void UO.UOAMessage(object? text);
```

在 ClassicUO 處列印本地訊息，並將 hue 設定為 UO.FontColor。適用於庫存、路線狀態或階段完成情況的腳本通知。

<a name="entry-api-uo-uoamessage-參數"></a>
### 參數

<a name="entry-api-uo-uoamessage-傳回值"></a>
### 傳回值

void：不回傳文字、日誌索引或true/false。呼叫執行本地輸出；沒有返回顯示確認。

<a name="entry-api-uo-uoamessage-行為"></a>
### 行為

- 使用目前運行時的狀態.FontColor，原來是0x03B2。記錄經過下部訊息區域和客戶端日誌，以及IDE輸出。
- 不向伺服器發送語音，不彈出窗口，不向其他玩家發送訊息。常規的UO.Print有自己的顏色。
- 對於不改變狀態的一則訊息的顏色。 FontColor您可以使用UO.Print(text,color)。

<a name="entry-api-uo-uoamessage-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-uoamessage-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式，沒有傳回值（`void`）。訊息文字直接出現在呼叫中。

```csharp
UO.UOAMessage("Hello from C#");
```

<a name="entry-api-uo-uoamessage-1突出顯示庫存警報---直接腳本"></a>
#### 1。突出顯示庫存警報 - 直接腳本

**參數與執行流程：**

- 0x0021 — 索引hue；最終的色調取決於客戶的色調檔案。訊息本地可見；它不是由角色說出來的。

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-uoamessage-2通用顏色通知程式---腳本函數"></a>
#### 2。通用顏色通知程式 - 腳本函數

**參數與執行流程：**

- 完整通知接受文本和hue。最後安裝的 hue 保留用於該運行時的下一個 UOAMessage。這裡沒有內建的 FontColor() 可供閱讀。

```csharp
return  RunScenario();
 object? RunScenario()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

<a name="entry-api-uo-uoamessage-3恢復為已知基色---腳本類"></a>
#### 3。恢復為已知基色 - 腳本類

**參數與執行流程：**

- 0x03B2 — 新運行時的初始值FontColor。最後根據正常完成/錯誤處理準確地返回選定的基礎；它不會恢復未知的先前值。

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
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-uoamessage-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-uoamessage-uouoamessagetext--uouoamessageany"></a>
#### `UO.UOAMessage(text)` — `UO.UOAMessage(Any)`

**參數:** `text` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-9#helper-9d04d05271e2912b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](ZH-TW-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(state.FontColor, Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ZH-TW-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "uoamessage": bridge.Print(state.FontColor, Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-uosay"></a>

[Українська](UO-Commands-30#entry-api-uo-uosay) · [Русский](RU-UO-Commands-30#entry-api-uo-uosay) · [English](EN-UO-Commands-23#entry-api-uo-uosay) · [Deutsch](DE-UO-Commands-25#entry-api-uo-uosay) · [Français](FR-UO-Commands-25#entry-api-uo-uosay) · [Italiano](IT-UO-Commands-24#entry-api-uo-uosay) · [Español](ES-UO-Commands-25#entry-api-uo-uosay) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-uosay) · [日本語](JA-UO-Commands-27#entry-api-uo-uosay) · [한국어](KO-UO-Commands-25#entry-api-uo-uosay)

<a name="entry-api-uo-uosay-uouosay"></a>
## UO.UOSay

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-uosay-c-簽章"></a>
### C# 簽章

```csharp
void UO.UOSay(object? text);
```

將角色的正常語音傳送到伺服器：例如，向銀行家發送地址或向寵物發送命令。

<a name="entry-api-uo-uosay-參數"></a>
### 參數

<a name="entry-api-uo-uosay-傳回值"></a>
### 傳回值

對返回類型為`void`的方法的呼叫被編寫為獨立語句C#；無法分配或檢查結果。完成聲明並不構成遊戲伺服器的確認。

<a name="entry-api-uo-uosay-行為"></a>
### 行為

- 對於協議版本2.0.0及更高版本，客戶端發送Unicode語音；對於較老的 - ASCII 演講。 SayU 這個名字並沒有強制舊協定採用 Unicode。如果沒有明確的顏色，則採用輪廓的SpeechHue； UO.UOSayColor中的0xFFFF也選擇此顏色。文字被傳送到伺服器，但腳本不會將其作為程式碼執行。
- [UO.Print](ZH-TW-UO-Commands-18#entry-api-uo-print) · [UO.CharPrint](ZH-TW-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](ZH-TW-UO-Commands-19#entry-api-uo-say) · [UO.ConColor](ZH-TW-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-uosay-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-uosay-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.UOSay");
UO.UOSay("bank");
```

<a name="entry-api-uo-uosay-1聯絡銀行家---直接腳本"></a>
#### 1。聯絡銀行家 - 直接腳本

**參數與執行流程：**

- 發貨前檢查Connected。 Bank 是一行語音，不是名稱API。要開設銀行，您通常需要附近有合適的NPC；如果伺服器使用不同的短語，請替換它。

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSay("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-uosay-2對按名稱選擇的寵物發出命令---腳本功能"></a>
#### 2。對按名稱選擇的寵物發出命令 - 腳本功能

**參數與執行流程：**

- petName是你的寵物的名字，這裡是Shadow。它組成了一行《Shadow follow me》。這是讓你的寵物跟隨你的命令，而不是讓你的角色移動的UO.Follow。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSay(petName + " follow me");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-uosay-3僅在超載時詢問銀行---腳本類"></a>
#### 3。僅在超載時詢問銀行 - 腳本類

**參數與執行流程：**

- RequestBankIfHeavy 檢查連接和可靠的正最大重量。只有當過載時，它才會發送bank並返回1作為已發送請求的標誌。 0—請求未發送。這個結果屬於助手，而不是語音命令。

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSay("bank");
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-uosay-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-uosay-uouosaytext--uouosayany"></a>
#### `UO.UOSay(text)` — `UO.UOSay(Any)`

**參數:** `text` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-5#helper-582011eed19aca09).
- [`InjectionScript.Runtime.InjectionApiUO.Say`](ZH-TW-Runtime-Helpers-7#helper-768e8e197d391cd4): `Say(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "uosay": Say(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-uosaycolor"></a>

[Українська](UO-Commands-30#entry-api-uo-uosaycolor) · [Русский](RU-UO-Commands-30#entry-api-uo-uosaycolor) · [English](EN-UO-Commands-23#entry-api-uo-uosaycolor) · [Deutsch](DE-UO-Commands-25#entry-api-uo-uosaycolor) · [Français](FR-UO-Commands-25#entry-api-uo-uosaycolor) · [Italiano](IT-UO-Commands-24#entry-api-uo-uosaycolor) · [Español](ES-UO-Commands-25#entry-api-uo-uosaycolor) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-uosaycolor) · [日本語](JA-UO-Commands-27#entry-api-uo-uosaycolor) · [한국어](KO-UO-Commands-25#entry-api-uo-uosaycolor)

<a name="entry-api-uo-uosaycolor-uouosaycolor"></a>
## UO.UOSayColor

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-uosaycolor-c-簽章"></a>
### C# 簽章

```csharp
void UO.UOSayColor(object? text, object? color);
```

將角色的正常語音傳送到伺服器：例如，向銀行家發送地址或向寵物發送命令。

<a name="entry-api-uo-uosaycolor-參數"></a>
### 參數

- `color` - UO hue，而非 RGB。數字或十六進位字串；橋接器使用低 16 位元。不要與graphic/type混淆。範例中的0x0044 就是所選的hue。對於協議版本2.0.0及更高版本，客戶端發送Unicode語音；對於較年長的人 - ASCII 演講。名稱 SayU 不會強制舊協定採用 Unicode。無明顯顏色時，取輪廓的SpeechHue；UO.UOSayColor中的0xFFFF也選這個顏色。文字被傳送到伺服器，但腳本不會將其作為程式碼執行。

<a name="entry-api-uo-uosaycolor-傳回值"></a>
### 傳回值

對返回類型為`void`的方法的呼叫被編寫為獨立語句C#；無法分配或檢查結果。完成聲明並不構成遊戲伺服器的確認。

<a name="entry-api-uo-uosaycolor-行為"></a>
### 行為

- 對於協議版本2.0.0及更高版本，客戶端發送Unicode語音；對於較老的 - ASCII 演講。 SayU 這個名字並沒有強制舊協定採用 Unicode。如果沒有明確的顏色，則採用輪廓的SpeechHue； UO.UOSayColor中的0xFFFF也選擇此顏色。文字被傳送到伺服器，但腳本不會將其作為程式碼執行。
- [UO.Print](ZH-TW-UO-Commands-18#entry-api-uo-print) · [UO.CharPrint](ZH-TW-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](ZH-TW-UO-Commands-19#entry-api-uo-say) · [UO.ConColor](ZH-TW-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-uosaycolor-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-uosaycolor-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.UOSayColor");
UO.UOSayColor("bank", 0x0044);
```

<a name="entry-api-uo-uosaycolor-1聯絡銀行家---直接腳本"></a>
#### 1。聯絡銀行家 - 直接腳本

**參數與執行流程：**

- 發貨前檢查Connected。 Bank 是一行語音，不是名稱API。要開設銀行，您通常需要附近有合適的NPC；如果伺服器使用不同的短語，請替換它。

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSayColor("bank", 0x0044);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-uosaycolor-2對按名稱選擇的寵物發出命令---腳本功能"></a>
#### 2。對按名稱選擇的寵物發出命令 - 腳本功能

**參數與執行流程：**

- petName是你的寵物的名字，這裡是Shadow。它組成了一行《Shadow follow me》。這是讓你的寵物跟隨你的命令，而不是讓你的角色移動的UO.Follow。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSayColor(petName + " follow me", 0x0044);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-uosaycolor-3僅在超載時詢問銀行---腳本類"></a>
#### 3。僅在超載時詢問銀行 - 腳本類

**參數與執行流程：**

- RequestBankIfHeavy 檢查連接和可靠的正最大重量。只有當過載時，它才會發送bank並返回1作為已發送請求的標誌。 0—請求未發送。這個結果屬於助手，而不是語音命令。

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSayColor("bank", 0x0044);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-uosaycolor-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-uosaycolor-uouosaycolortext-color--uouosaycoloranyany"></a>
#### `UO.UOSayColor(text, color)` — `UO.UOSayColor(Any,Any)`

**參數:** `text` (Any), `color` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-B#helper-b6f1a0b6298c4afc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`](ZH-TW-Runtime-Helpers-F#helper-f3521d4999bb4b41): `bridge.Say(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "uosaycolor": bridge.Say(Text(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-undress"></a>

[Українська](UO-Commands-30#entry-api-uo-undress) · [Русский](RU-UO-Commands-30#entry-api-uo-undress) · [English](EN-UO-Commands-23#entry-api-uo-undress) · [Deutsch](DE-UO-Commands-25#entry-api-uo-undress) · [Français](FR-UO-Commands-25#entry-api-uo-undress) · [Italiano](IT-UO-Commands-24#entry-api-uo-undress) · [Español](ES-UO-Commands-25#entry-api-uo-undress) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-undress) · [日本語](JA-UO-Commands-27#entry-api-uo-undress) · [한국어](KO-UO-Commands-25#entry-api-uo-undress)

<a name="entry-api-uo-undress-uoundress"></a>
## UO.Undress

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-undress-c-簽章"></a>
### C# 簽章

```csharp
int UO.Undress();
```

從3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24層移除衣服和盔甲。手、頭髮、鬍鬚、背包、坐騎和銀行不受影響。

<a name="entry-api-uo-undress-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-undress-傳回值"></a>
### 傳回值

數字標誌int：1（滿足條件）- 接受本地操作，0（不滿足條件）- 拒絕。這不是伺服器確認，不是ID，也不是數量。稍後伺服器可能會發生故障；接聽後檢查實際設備。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="entry-api-uo-undress-行為"></a>
### 行為

- 需要裝載物品並徒手拖曳。取下后，需要实际背包self：不使用备用背包GrabBag。未知、損壞和不合適的物品將被拒絕。其他人的物品無法透過UnequipItems移除。集合不是原子事務。
- EquipItems/UnequipItems 在接受操作之後、下一個元素之前應用DressSpeed； Disarm/Undress - 在每個佔用層之後。當提款被接受時，提款仍遵守DropDelay。其他運行時的相同設定不變；加速不會超越伺服器限制。
- 不正確的呼叫形式、未知的圖層名稱或不可轉換為數字的值可能會導致腳本錯誤，而不是0。設備快照僅包含已經載入的資料。在助手中，ChangeAndConfirm層=1是右手：對於另一件事，通過它的真實層。
- 對於數組，1表示接受所有列出的操作；如果拒絕，0將被退回。剩餘的元素仍然被處理，沒有回滾。空數組會產生 1 且不執行任何操作。當所需層已為空時，Disarm/Undress也給出1；部分失敗給出0。
- [UO.EquipItems](ZH-TW-UO-Commands-05#entry-api-uo-equipitems) · [UO.UnequipItems](ZH-TW-UO-Commands-22#entry-api-uo-unequipitems) · [UO.DressSpeed](ZH-TW-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](ZH-TW-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](ZH-TW-UO-Commands-18#entry-api-uo-objatlayerex)

<a name="entry-api-uo-undress-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-undress-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Undress();
UO.Print("Undress: " + Convert.ToString(result));
```

<a name="entry-api-uo-undress-1-undress---一個選定的項目或圖層---直接腳本"></a>
#### 1。 Undress - 一個選定的項目或圖層 - 直接腳本

**參數與執行流程：**

- 首先，在遊戲中選擇適當的項目：lasttarget - 它的ID。在Equip/WearItem範例中，1層需要副手武器。 Unequip(1) 移除右手； Disarm/Undress 使用自己的固定圖層。拒绝后不会自动重播。

```csharp
return UO.Undress();
```

<a name="entry-api-uo-undress-2-undress---兩個項目並保存id---腳本功能"></a>
#### 2。 Undress - 兩個項目並保存ID - 腳本功能

**參數與執行流程：**

- 裝備方面，0x0F5E是劍的例子，0x1B76是盾的例子。 FindType在背包裝載的物品中尋找它們，ASC轉換返回的十六進制-ID。為了刪除，讀取自己的目前層。如果所需的項目不可用，則腳本結束。陣列儲存兩個ID；每個項目都被完全轉移。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = UO.ObjAtLayerEx(5, UO.Self());
    var second = UO.ObjAtLayerEx(4, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    return UO.Undress();
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-undress-3-undress---功能齊全等待有限---腳本類"></a>
#### 3。 Undress - 功能齊全，等待有限 - 腳本類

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
        return ChangeAndConfirm();
        return null;
    }

    dynamic ChangeAndConfirm()
    {
        if (!(Truth(UO.Undress())))
        {
            return 0;
        }

        dynamic[] layers = new dynamic[checked((int)(16) + 1)];
        layers[0] = 3;
        layers[1] = 4;
        layers[2] = 5;
        layers[3] = 6;
        layers[4] = 7;
        layers[5] = 8;
        layers[6] = 10;
        layers[7] = 12;
        layers[8] = 13;
        layers[9] = 14;
        layers[10] = 17;
        layers[11] = 18;
        layers[12] = 19;
        layers[13] = 20;
        layers[14] = 22;
        layers[15] = 23;
        layers[16] = 24;
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            dynamic empty = true;
            for (int i = (int)(0); i <= ArrayLength(layers) - 1; i += (int)(1))
            {
                if (Truth(UO.ObjAtLayerEx(layers[i], UO.Self()) != 0))
                {
                    empty = false;
                }
            }

            if (Truth(empty))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-undress-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-undress-uoundress--uoundress"></a>
#### `UO.Undress()` — `UO.Undress()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Undress`](ZH-TW-Runtime-Helpers-F#helper-f0d77fe7952b4f1e).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](ZH-TW-Runtime-Helpers-6#helper-656f4979bb61a402): `Unequip(dressLayers, "Clothing removed.")`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Undress()

            => Unequip(dressLayers, "Clothing removed.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-unequip"></a>

[Українська](UO-Commands-30#entry-api-uo-unequip) · [Русский](RU-UO-Commands-30#entry-api-uo-unequip) · [English](EN-UO-Commands-23#entry-api-uo-unequip) · [Deutsch](DE-UO-Commands-25#entry-api-uo-unequip) · [Français](FR-UO-Commands-25#entry-api-uo-unequip) · [Italiano](IT-UO-Commands-25#entry-api-uo-unequip) · [Español](ES-UO-Commands-25#entry-api-uo-unequip) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-unequip) · [日本語](JA-UO-Commands-27#entry-api-uo-unequip) · [한국어](KO-UO-Commands-25#entry-api-uo-unequip)

<a name="entry-api-uo-unequip-uounequip"></a>
## UO.Unequip

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-unequip-c-簽章"></a>
### C# 簽章

```csharp
int UO.Unequip(object? layer);
```

將他的物品從指定層移除到他自己的背包中。

<a name="entry-api-uo-unequip-參數"></a>
### 參數

- `layer` - 層數，例如 1 - 右手，2 - 左手。 Equip和Unequip也接受圖層名稱，例如「Rhand」。 WearItem 使用數字層。該層必須與物品的可穿戴層相符；它不是graphic，也不是ID。

<a name="entry-api-uo-unequip-傳回值"></a>
### 傳回值

數字標誌int：1（滿足條件）- 接受本地操作，0（不滿足條件）- 拒絕。這不是伺服器確認，不是ID，也不是數量。稍後伺服器可能會發生故障；接聽後檢查實際設備。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="entry-api-uo-unequip-行為"></a>
### 行為

- 需要裝載物品並徒手拖曳。取下后，需要实际背包self：不使用备用背包GrabBag。未知、損壞和不合適的物品將被拒絕。其他人的物品無法透過UnequipItems移除。集合不是原子事務。
- EquipItems/UnequipItems 在接受操作之後、下一個元素之前應用DressSpeed； Disarm/Undress - 在每個佔用層之後。當提款被接受時，提款仍遵守DropDelay。其他運行時的相同設定不變；加速不會超越伺服器限制。
- 不正確的呼叫形式、未知的圖層名稱或不可轉換為數字的值可能會導致腳本錯誤，而不是0。設備快照僅包含已經載入的資料。在助手中，ChangeAndConfirm層=1是右手：對於另一件事，通過它的真實層。
- [UO.EquipItems](ZH-TW-UO-Commands-05#entry-api-uo-equipitems) · [UO.UnequipItems](ZH-TW-UO-Commands-22#entry-api-uo-unequipitems) · [UO.DressSpeed](ZH-TW-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](ZH-TW-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](ZH-TW-UO-Commands-18#entry-api-uo-objatlayerex)

<a name="entry-api-uo-unequip-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-unequip-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Unequip(1);
UO.Print("Unequip: " + Convert.ToString(result));
```

<a name="entry-api-uo-unequip-1-unequip---一個選定的項目或圖層---直接腳本"></a>
#### 1。 Unequip - 一個選定的項目或圖層 - 直接腳本

**參數與執行流程：**

- 首先，在遊戲中選擇適當的項目：lasttarget - 它的ID。在Equip/WearItem範例中，1層需要副手武器。 Unequip(1) 移除右手； Disarm/Undress 使用自己的固定圖層。拒绝后不会自动重播。

```csharp
return UO.Unequip(1);
```

<a name="entry-api-uo-unequip-2-unequip---兩個項目並保存id---腳本功能"></a>
#### 2。 Unequip - 兩個項目並保存ID - 腳本功能

**參數與執行流程：**

- 裝備方面，0x0F5E是劍的例子，0x1B76是盾的例子。 FindType在背包裝載的物品中尋找它們，ASC轉換返回的十六進制-ID。為了刪除，讀取自己的目前層。如果所需的項目不可用，則腳本結束。陣列儲存兩個ID；每個項目都被完全轉移。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = UO.ObjAtLayerEx(1, UO.Self());
    var second = UO.ObjAtLayerEx(2, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    var firstOk = UO.Unequip(1);
    var secondOk = UO.Unequip(2);
    return firstOk != 0 && secondOk != 0;
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-unequip-3-unequip---功能齊全等待有限---腳本類"></a>
#### 3。 Unequip - 功能齊全，等待有限 - 腳本類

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
        var item = UO.ObjAtLayerEx(1, UO.Self());
        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) != item))
        {
            return 0;
        }

        if (!(Truth(UO.Unequip(layer))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == 0))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-unequip-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-unequip-uounequiplayer--uounequipany"></a>
#### `UO.Unequip(layer)` — `UO.Unequip(Any)`

**參數:** `layer` (Any/String)

**結果:** `int` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-5#helper-5d39f42d4dfb3cb8).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](ZH-TW-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip`](ZH-TW-Runtime-Helpers-F#helper-f94cf662ee168973): `bridge.Unequip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "unequip":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Unequip(Text(0)) : bridge.Unequip(Arg(0)));
```

<a name="entry-api-uo-unequip-uounequiplayer--uounequipstring"></a>
#### `UO.Unequip(layer)` — `UO.Unequip(String)`

**參數:** `layer` (Any/String)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](ZH-TW-Runtime-Helpers-A#helper-a5cd17d603d3b216).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip`](ZH-TW-Runtime-Helpers-F#helper-f94cf662ee168973): `bridge.Unequip(ConvertLayer(layer))`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](ZH-TW-Runtime-Helpers-6#helper-690790caec713dac): `ConvertLayer(layer)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Unequip(string layer) => bridge.Unequip(ConvertLayer(layer));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-unequipitems"></a>

[Українська](UO-Commands-30#entry-api-uo-unequipitems) · [Русский](RU-UO-Commands-30#entry-api-uo-unequipitems) · [English](EN-UO-Commands-23#entry-api-uo-unequipitems) · [Deutsch](DE-UO-Commands-25#entry-api-uo-unequipitems) · [Français](FR-UO-Commands-25#entry-api-uo-unequipitems) · [Italiano](IT-UO-Commands-25#entry-api-uo-unequipitems) · [Español](ES-UO-Commands-25#entry-api-uo-unequipitems) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-unequipitems) · [日本語](JA-UO-Commands-27#entry-api-uo-unequipitems) · [한국어](KO-UO-Commands-26#entry-api-uo-unequipitems)

<a name="entry-api-uo-unequipitems-uounequipitems"></a>
## UO.UnequipItems

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-unequipitems-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.UnequipItems(object? items);
```

將列出的個人物品放入背包中。別人的物品的ID不會從同一層中刪除你的物品。

<a name="entry-api-uo-unequipitems-參數"></a>
### 參數

- `items` - 必需的ID 或項目陣列ID。數組元素是數字或數字十六進位字串。單一參數也接受“lasttarget”/名稱AddObject。對於數組，對索引 0 和 1 處的兩個元素使用變數宣告 items[1]。事物被傳輸，不是層數，也不是type。

<a name="entry-api-uo-unequipitems-傳回值"></a>
### 傳回值

數字標誌int：1（滿足條件）- 接受本地操作，0（不滿足條件）- 拒絕。這不是伺服器確認，不是ID，也不是數量。稍後伺服器可能會發生故障；接聽後檢查實際設備。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="entry-api-uo-unequipitems-行為"></a>
### 行為

- 需要裝載物品並徒手拖曳。取下后，需要实际背包self：不使用备用背包GrabBag。未知、損壞和不合適的物品將被拒絕。其他人的物品無法透過UnequipItems移除。集合不是原子事務。
- EquipItems/UnequipItems 在接受操作之後、下一個元素之前應用DressSpeed； Disarm/Undress - 在每個佔用層之後。當提款被接受時，提款仍遵守DropDelay。其他運行時的相同設定不變；加速不會超越伺服器限制。
- 不正確的呼叫形式、未知的圖層名稱或不可轉換為數字的值可能會導致腳本錯誤，而不是0。設備快照僅包含已經載入的資料。在助手中，ChangeAndConfirm層=1是右手：對於另一件事，通過它的真實層。
- 對於數組，1表示接受所有列出的操作；如果拒絕，0將被退回。剩餘的元素仍然被處理，沒有回滾。空數組會產生 1 且不執行任何操作。當所需層已為空時，Disarm/Undress也給出1；部分失敗給出0。
- [UO.EquipItems](ZH-TW-UO-Commands-05#entry-api-uo-equipitems) · [UO.UnequipItems](ZH-TW-UO-Commands-22#entry-api-uo-unequipitems) · [UO.DressSpeed](ZH-TW-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](ZH-TW-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](ZH-TW-UO-Commands-18#entry-api-uo-objatlayerex)

<a name="entry-api-uo-unequipitems-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-unequipitems-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.UnequipItems(UO.ObjAtLayerEx(1, "self"));
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-unequipitems-1-unequipitems---一個選定的項目或圖層---直接腳本"></a>
#### 1。 UnequipItems - 一個選定的項目或圖層 - 直接腳本

**參數與執行流程：**

- 首先，在遊戲中選擇適當的項目：lasttarget - 它的ID。在Equip/WearItem範例中，1層需要副手武器。 Unequip(1) 移除右手； Disarm/Undress 使用自己的固定圖層。拒绝后不会自动重播。

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.UnequipItems(item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-unequipitems-2-unequipitems---兩個項目並儲存-id---腳本函數"></a>
#### 2。 UnequipItems - 兩個項目並儲存 ID - 腳本函數

**參數與執行流程：**

- 裝備方面，0x0F5E是劍的例子，0x1B76是盾的例子。 FindType在背包裝載的物品中尋找它們，ASC轉換返回的十六進制-ID。為了刪除，讀取自己的目前層。如果所需的項目不可用，則腳本結束。陣列儲存兩個ID；每個項目都被完全轉移。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = UO.ObjAtLayerEx(1, UO.Self());
    var second = UO.ObjAtLayerEx(2, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    dynamic[] items = new dynamic[checked((int)(1) + 1)];
    items[0] = first;
    items[1] = second;
    return UO.UnequipItems(items);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-unequipitems-3-unequipitems---功能齊全等待有限---腳本類"></a>
#### 3。 UnequipItems - 功能齊全，等待有限 - 腳本類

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

        if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) != item))
        {
            return 0;
        }

        if (!(Truth(UO.UnequipItems(item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == 0))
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
<a name="entry-api-uo-unequipitems-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-unequipitems-uounequipitemsitems--uounequipitemsany"></a>
#### `UO.UnequipItems(items)` — `UO.UnequipItems(Any)`

**參數:** `items` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-3#helper-3681766f89a6de1f).
- [`InjectionScript.Runtime.InjectionApiUO.ChangeEquipmentItems`](ZH-TW-Runtime-Helpers-5#helper-5f5c00389279fed9): `ChangeEquipmentItems(ArrayArg(0), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](ZH-TW-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "unequipitems":

                    return new InjectionValue(ChangeEquipmentItems(ArrayArg(0), false));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-unsetarm"></a>

[Українська](UO-Commands-30#entry-api-uo-unsetarm) · [Русский](RU-UO-Commands-30#entry-api-uo-unsetarm) · [English](EN-UO-Commands-23#entry-api-uo-unsetarm) · [Deutsch](DE-UO-Commands-25#entry-api-uo-unsetarm) · [Français](FR-UO-Commands-25#entry-api-uo-unsetarm) · [Italiano](IT-UO-Commands-25#entry-api-uo-unsetarm) · [Español](ES-UO-Commands-25#entry-api-uo-unsetarm) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-unsetarm) · [日本語](JA-UO-Commands-27#entry-api-uo-unsetarm) · [한국어](KO-UO-Commands-26#entry-api-uo-unsetarm)

<a name="entry-api-uo-unsetarm-uounsetarm"></a>
## UO.UnsetArm

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-unsetarm-c-簽章"></a>
### C# 簽章

```csharp
void UO.UnsetArm(object? name);
```

刪除指定武器組的條目而不解除角色的武裝。

<a name="entry-api-uo-unsetarm-參數"></a>
### 參數

- `name` — 集合的字串名稱，例如「旅行」或「戰鬥」。名稱不區分大小寫。服裝和武器套裝分開存放：兩者允許使用相同的名稱。這不是 ID 的東西或檔名。只有SetDress允許沒有名稱：然後為DressSavedSet/EquipDressSet記錄一個單獨的集合。

<a name="entry-api-uo-unsetarm-傳回值"></a>
### 傳回值

void - 无值。使用單獨的線路撥打電話；不要分配結果或將其與true進行比較。儲存和刪除會更改條目，而不是設備。

<a name="entry-api-uo-unsetarm-行為"></a>
### 行為

- 服裝：層數3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24。武器：僅限1和2。頭髮、鬍鬚、背包、動物和銀行不包含在這些套裝中。
- 具體的serial已經加載的東西都記錄在自己的層中。再次儲存相同的名稱會取代該條目。空層也有意義：當恢復時，相應的佔用層將被釋放到自己的背包中。因此，已儲存的完全空集會從其圖層中刪除內容。
- 此集合儲存在運行時狀態中。呼叫本身不會建立文件，也不保證該集將被傳輸到另一個設定檔或新的運行時。首先，將所需的集合儲存為其使用狀態。載入/保存客戶端的一般狀態是一個單獨的機制。
- 刪除僅影響所選名稱的條目。物品保留在角色上，其他名稱和其他類型的套裝不受影響。重新刪除遺失的條目是可以接受的。 UnsetDress 和 UnsetArm 需要一個名稱。
- [UO.SetDress](ZH-TW-UO-Commands-20#entry-api-uo-setdress) · [UO.Dress](ZH-TW-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](ZH-TW-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](ZH-TW-UO-Commands-20#entry-api-uo-setarm) · [UO.Arm](ZH-TW-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](ZH-TW-UO-Commands-05#entry-api-uo-dressspeed)
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="entry-api-uo-unsetarm-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-unsetarm-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.UnsetArm");
UO.UnsetArm("battle");
```

<a name="entry-api-uo-unsetarm-1直接使用-直接腳本"></a>
#### 1。直接使用-直接腳本

**參數與執行流程：**

- 僅刪除指定的條目。衣服/武器無法脫下。

```csharp
UO.UnsetArm("battle");
```

<a name="entry-api-uo-unsetarm-2名稱和查詢模式---腳本功能"></a>
#### 2。名稱和查詢模式 - 腳本功能

**參數與執行流程：**

- 旅行和戰鬥這兩個名字分別刪除了。不同類型的集合的相同名稱將被保留。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.UnsetArm("travel");
    UO.UnsetArm("battle");
    return null;
}
```

<a name="entry-api-uo-unsetarm-3完整的幫助程序腳本---腳本類"></a>
#### 3。完整的幫助程序腳本 - 腳本類

**參數與執行流程：**

- CleanupSets 是一個完全聲明的過程，用於清理兩個專有名稱。 prefix 產生條目名稱，而不是檔案路徑。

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
        CleanupSets("mine_");
        return null;
    }

    void CleanupSets(dynamic prefix)
    {
        UO.UnsetArm(prefix + "travel");
        UO.UnsetArm(prefix + "battle");
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-unsetarm-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-unsetarm-uounsetarmname--uounsetarmstring"></a>
#### `UO.UnsetArm(name)` — `UO.UnsetArm(String)`

**參數:** `name` (String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetArm`](ZH-TW-Runtime-Helpers-E#helper-e9e9969b9c5d6118).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](ZH-TW-Runtime-Helpers-C#helper-c398e54996674988): `armSets.Remove(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Arm set removed.")`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void UnsetArm(string name)

        {

            armSets.Remove(name);

            SystemMessage("Arm set removed.");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-unsetcatchbag"></a>

[Українська](UO-Commands-30#entry-api-uo-unsetcatchbag) · [Русский](RU-UO-Commands-30#entry-api-uo-unsetcatchbag) · [English](EN-UO-Commands-23#entry-api-uo-unsetcatchbag) · [Deutsch](DE-UO-Commands-25#entry-api-uo-unsetcatchbag) · [Français](FR-UO-Commands-25#entry-api-uo-unsetcatchbag) · [Italiano](IT-UO-Commands-25#entry-api-uo-unsetcatchbag) · [Español](ES-UO-Commands-25#entry-api-uo-unsetcatchbag) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-unsetcatchbag) · [日本語](JA-UO-Commands-27#entry-api-uo-unsetcatchbag) · [한국어](KO-UO-Commands-26#entry-api-uo-unsetcatchbag)

<a name="entry-api-uo-unsetcatchbag-uounsetcatchbag"></a>
## UO.UnsetCatchBag

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-unsetcatchbag-c-簽章"></a>
### C# 簽章

```csharp
void UO.UnsetCatchBag();
```

清理 Grab 的接收容器。

<a name="entry-api-uo-unsetcatchbag-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-unsetcatchbag-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-unsetcatchbag-行為"></a>
### 行為

- ExecuteLegacyManualAlias 呼叫UnsetReceivingContainer；橋分配ReceivingContainer=0。隨後的Grab使用的是背包。這不是去除袋子。
- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="entry-api-uo-unsetcatchbag-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-unsetcatchbag-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.UnsetCatchBag");
UO.UnsetCatchBag();
```

<a name="entry-api-uo-unsetcatchbag-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 清理 Grab 的接收容器。

```csharp
UO.UnsetCatchBag();
```

<a name="entry-api-uo-unsetcatchbag-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias 呼叫UnsetReceivingContainer；橋分配ReceivingContainer=0。隨後的Grab使用的是背包。這不是去除袋子。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetCatchBag("backpack");
    UO.UnsetCatchBag();
    return null;
}
```

<a name="entry-api-uo-unsetcatchbag-3完整的輔助函數---腳本類"></a>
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
        UO.UnsetCatchBag();
        UO.Print(UO.Backpack());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-unsetcatchbag-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-unsetcatchbag-uounsetcatchbag--uounsetcatchbag"></a>
#### `UO.UnsetCatchBag()` — `UO.UnsetCatchBag()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-1#helper-19d7a64d56d60a30).
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](ZH-TW-Runtime-Helpers-6#helper-6e1579df57826268): `UnsetReceivingContainer()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "unsetcatchbag": UnsetReceivingContainer(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-unsetdress"></a>

[Українська](UO-Commands-30#entry-api-uo-unsetdress) · [Русский](RU-UO-Commands-30#entry-api-uo-unsetdress) · [English](EN-UO-Commands-23#entry-api-uo-unsetdress) · [Deutsch](DE-UO-Commands-25#entry-api-uo-unsetdress) · [Français](FR-UO-Commands-26#entry-api-uo-unsetdress) · [Italiano](IT-UO-Commands-25#entry-api-uo-unsetdress) · [Español](ES-UO-Commands-25#entry-api-uo-unsetdress) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-unsetdress) · [日本語](JA-UO-Commands-27#entry-api-uo-unsetdress) · [한국어](KO-UO-Commands-26#entry-api-uo-unsetdress)

<a name="entry-api-uo-unsetdress-uounsetdress"></a>
## UO.UnsetDress

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-unsetdress-c-簽章"></a>
### C# 簽章

```csharp
void UO.UnsetDress(object? name);
```

刪除一組指定衣服的條目而不刪除該項目。

<a name="entry-api-uo-unsetdress-參數"></a>
### 參數

- `name` — 集合的字串名稱，例如「旅行」或「戰鬥」。名稱不區分大小寫。服裝和武器套裝分開存放：兩者允許使用相同的名稱。這不是 ID 的東西或檔名。只有SetDress允許沒有名稱：然後為DressSavedSet/EquipDressSet記錄一個單獨的集合。

<a name="entry-api-uo-unsetdress-傳回值"></a>
### 傳回值

void - 无值。使用單獨的線路撥打電話；不要分配結果或將其與true進行比較。儲存和刪除會更改條目，而不是設備。

<a name="entry-api-uo-unsetdress-行為"></a>
### 行為

- 服裝：層數3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24。武器：僅限1和2。頭髮、鬍鬚、背包、動物和銀行不包含在這些套裝中。
- 具體的serial已經加載的東西都記錄在自己的層中。再次儲存相同的名稱會取代該條目。空層也有意義：當恢復時，相應的佔用層將被釋放到自己的背包中。因此，已儲存的完全空集會從其圖層中刪除內容。
- 此集合儲存在運行時狀態中。呼叫本身不會建立文件，也不保證該集將被傳輸到另一個設定檔或新的運行時。首先，將所需的集合儲存為其使用狀態。載入/保存客戶端的一般狀態是一個單獨的機制。
- 刪除僅影響所選名稱的條目。物品保留在角色上，其他名稱和其他類型的套裝不受影響。重新刪除遺失的條目是可以接受的。 UnsetDress 和 UnsetArm 需要一個名稱。
- [UO.SetDress](ZH-TW-UO-Commands-20#entry-api-uo-setdress) · [UO.Dress](ZH-TW-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](ZH-TW-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](ZH-TW-UO-Commands-20#entry-api-uo-setarm) · [UO.Arm](ZH-TW-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](ZH-TW-UO-Commands-05#entry-api-uo-dressspeed)
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="entry-api-uo-unsetdress-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-unsetdress-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.UnsetDress");
UO.UnsetDress("travel");
```

<a name="entry-api-uo-unsetdress-1直接使用-直接腳本"></a>
#### 1。直接使用-直接腳本

**參數與執行流程：**

- 僅刪除指定的條目。衣服/武器無法脫下。

```csharp
UO.UnsetDress("travel");
```

<a name="entry-api-uo-unsetdress-2名稱和查詢模式---腳本功能"></a>
#### 2。名稱和查詢模式 - 腳本功能

**參數與執行流程：**

- 旅行和戰鬥這兩個名字分別刪除了。不同類型的集合的相同名稱將被保留。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.UnsetDress("travel");
    UO.UnsetDress("battle");
    return null;
}
```

<a name="entry-api-uo-unsetdress-3完整的幫助程序腳本---腳本類"></a>
#### 3。完整的幫助程序腳本 - 腳本類

**參數與執行流程：**

- CleanupSets 是一個完全聲明的過程，用於清理兩個專有名稱。 prefix 產生條目名稱，而不是檔案路徑。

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
        CleanupSets("mine_");
        return null;
    }

    void CleanupSets(dynamic prefix)
    {
        UO.UnsetDress(prefix + "travel");
        UO.UnsetDress(prefix + "battle");
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-unsetdress-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-unsetdress-uounsetdressname--uounsetdressstring"></a>
#### `UO.UnsetDress(name)` — `UO.UnsetDress(String)`

**參數:** `name` (String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetDress`](ZH-TW-Runtime-Helpers-4#helper-49cbd857b7f6fb4b).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](ZH-TW-Runtime-Helpers-C#helper-c398e54996674988): `dressSets.Remove(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Dress set removed.")`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void UnsetDress(string name)

        {

            dressSets.Remove(name);

            SystemMessage("Dress set removed.");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-unsetreceivingcontainer"></a>

[Українська](UO-Commands-30#entry-api-uo-unsetreceivingcontainer) · [Русский](RU-UO-Commands-30#entry-api-uo-unsetreceivingcontainer) · [English](EN-UO-Commands-23#entry-api-uo-unsetreceivingcontainer) · [Deutsch](DE-UO-Commands-25#entry-api-uo-unsetreceivingcontainer) · [Français](FR-UO-Commands-26#entry-api-uo-unsetreceivingcontainer) · [Italiano](IT-UO-Commands-25#entry-api-uo-unsetreceivingcontainer) · [Español](ES-UO-Commands-25#entry-api-uo-unsetreceivingcontainer) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-unsetreceivingcontainer) · [日本語](JA-UO-Commands-27#entry-api-uo-unsetreceivingcontainer) · [한국어](KO-UO-Commands-26#entry-api-uo-unsetreceivingcontainer)

<a name="entry-api-uo-unsetreceivingcontainer-uounsetreceivingcontainer"></a>
## UO.UnsetReceivingContainer

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-unsetreceivingcontainer-c-簽章"></a>
### C# 簽章

```csharp
void UO.UnsetReceivingContainer();
```

清除保存的接收容器。

<a name="entry-api-uo-unsetreceivingcontainer-參數"></a>
### 參數

沒有參數。

<a name="entry-api-uo-unsetreceivingcontainer-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-unsetreceivingcontainer-行為"></a>
### 行為

- UnsetReceivingContainer 賦值ReceivingContainer=0。隨後的 Grab 使用了一個沒有明確用途的背包。物品不會轉移。
- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="entry-api-uo-unsetreceivingcontainer-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-unsetreceivingcontainer-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.UnsetReceivingContainer");
UO.UnsetReceivingContainer();
```

<a name="entry-api-uo-unsetreceivingcontainer-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 清除保存的接收容器。

```csharp
UO.UnsetReceivingContainer();
```

<a name="entry-api-uo-unsetreceivingcontainer-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- UnsetReceivingContainer 賦值ReceivingContainer=0。隨後的 Grab 使用了一個沒有明確用途的背包。物品不會轉移。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetReceivingContainer("backpack");
    UO.UnsetReceivingContainer();
    return null;
}
```

<a name="entry-api-uo-unsetreceivingcontainer-3完整的輔助函數---腳本類"></a>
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
        UO.UnsetReceivingContainer();
        UO.Print(UO.Backpack());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-unsetreceivingcontainer-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-unsetreceivingcontainer-uounsetreceivingcontainer--uounsetreceivingcontainer"></a>
#### `UO.UnsetReceivingContainer()` — `UO.UnsetReceivingContainer()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](ZH-TW-Runtime-Helpers-6#helper-6e1579df57826268).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](ZH-TW-Runtime-Helpers-7#helper-77f7bed12f84aed1): `bridge.UnsetReceivingContainer()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-updatefigure"></a>

[Українська](UO-Commands-30#entry-api-uo-updatefigure) · [Русский](RU-UO-Commands-30#entry-api-uo-updatefigure) · [English](EN-UO-Commands-23#entry-api-uo-updatefigure) · [Deutsch](DE-UO-Commands-25#entry-api-uo-updatefigure) · [Français](FR-UO-Commands-26#entry-api-uo-updatefigure) · [Italiano](IT-UO-Commands-25#entry-api-uo-updatefigure) · [Español](ES-UO-Commands-25#entry-api-uo-updatefigure) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-updatefigure) · [日本語](JA-UO-Commands-27#entry-api-uo-updatefigure) · [한국어](KO-UO-Commands-26#entry-api-uo-updatefigure)

<a name="entry-api-uo-updatefigure-uoupdatefigure"></a>
## UO.UpdateFigure

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-updatefigure-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.UpdateFigure(object? figureID, object? figure);
```

取代現有本地地圖圖形的描述。

<a name="entry-api-uo-updatefigure-參數"></a>
### 參數

- `figureID` - 狀態中的 int ID。 MapFigures 被AddFigure 接收。未知的ID給出0。
- `figure` — 帶 | 的陣列或字串：[kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]。最少前 9 數字欄位； worldNum預設為當前地圖，文字預設為空。
- `figure[0] (kind)` - 種類應為 0..4，座標 - 0..1，FigureID - 正數。當違反這些邊界時，WorldMapGump.SetBadNewbieMapFigure 返回0。
- `figure[1] (coord)` - 種類應為 0..4，座標 - 0..1，FigureID - 正數。當違反這些邊界時，WorldMapGump.SetBadNewbieMapFigure 返回0。

<a name="entry-api-uo-updatefigure-傳回值"></a>
### 傳回值

數位標誌 int: 1 - 解析成功並橋接。 SetMapFigure返回非零結果，之後記錄被更新； 0 - 無 ID，結構/數字文字欄位錯誤或橋接失敗。

<a name="entry-api-uo-updatefigure-行為"></a>
### 行為

- TryMapFigureArg 接受陣列或 |string。第一個9字段被轉換；數字文字由TryStr2Int檢查。不支援的視圖/短符號 - 0，其他視圖轉換錯誤可能會破壞腳本。
- 如果橋接器發生故障，則不會取代現有的運行時條目。成功後，將 SerializeMapFigure 與 10 數字欄位和文字一起儲存。該圖僅是本地的，不是伺服器專案。
- 種類：0直線，1橢圓（32輪廓線段），2矩形輪廓，3箭頭，4文本。 coord=0 — 轉換為地圖的世界座標，coord=1 — 相對於地圖繪製區域的像素。 x1/y1 和 x2/y2 - 末端/邊界；對於世界箭頭 x2=y2=0 設定玩家的起點和 x1/y1 的目標。顏色 — 0x00BBGGRR（次要byte紅色），輪廓顏色。 brushColor/brushStyle 已儲存，但渲染器不會讀取它們：沒有填充。 worldNum<0 在任何地圖上顯示，否則僅在指定地圖上顯示。文字是在地圖字體中的第一個點（非文字形狀的 +3 像素）繪製的，而不是輪廓顏色。
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="entry-api-uo-updatefigure-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-updatefigure-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

```csharp
object?[] figure = { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 };
var id = UO.AddFigure(figure);
figure[8] = 65280;
UO.Print("Updated flag: " + Convert.ToString(UO.UpdateFigure(id, figure)));
```

<a name="entry-api-uo-updatefigure-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 取代現有本地地圖圖形的描述。

```csharp
dynamic[] figure = new dynamic[checked((int)(8) + 1)];
figure[0] = 0;
figure[1] = 0;
figure[2] = 100;
figure[3] = 100;
figure[4] = 101;
figure[5] = 101;
figure[6] = 0;
figure[7] = 0;
figure[8] = 0;
UO.Print(UO.UpdateFigure(1, figure));
```

<a name="entry-api-uo-updatefigure-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- TryMapFigureArg 接受陣列或 |string。第一個9字段被轉換；數字文字由TryStr2Int檢查。不支援的視圖/短符號 - 0，其他視圖轉換錯誤可能會破壞腳本。

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.UpdateFigure(id, figure));
        UO.RemoveFigure(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-updatefigure-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 如果橋接器發生故障，則不會取代現有的運行時條目。成功後，將 SerializeMapFigure 與 10 數字欄位和文字一起儲存。該圖僅是本地的，不是伺服器專案。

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
        var figure = "0|0|100|100|101|101|0|0|0";
        UO.Print(UO.UpdateFigure(1, figure));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-updatefigure-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-updatefigure-uoupdatefigurefigureid-figure--uoupdatefigureanyany"></a>
#### `UO.UpdateFigure(figureID, figure)` — `UO.UpdateFigure(Any,Any)`

**參數:** `figureID` (Any), `figure` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-8#helper-8bc5c88d4cb43eac).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](ZH-TW-Runtime-Helpers-3#helper-35cf24539e81de11): `TryMapFigureArg(1, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](ZH-TW-Runtime-Helpers-7#helper-75867d3798246055): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](ZH-TW-Runtime-Helpers-8#helper-82885928c6e118ce): `SerializeMapFigure(figure, figureText)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "updatefigure":

                {

                    int id = Arg(0);

                    if (!state.MapFigures.ContainsKey(id) || !TryMapFigureArg(1, out int[] figure, out string figureText))

                        return InjectionValue.False;

                    if (bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0)

                        return InjectionValue.False;

                    state.MapFigures[id] = SerializeMapFigure(figure, figureText);

                    return InjectionValue.True;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-updateobject"></a>

[Українська](UO-Commands-30#entry-api-uo-updateobject) · [Русский](RU-UO-Commands-30#entry-api-uo-updateobject) · [English](EN-UO-Commands-23#entry-api-uo-updateobject) · [Deutsch](DE-UO-Commands-25#entry-api-uo-updateobject) · [Français](FR-UO-Commands-26#entry-api-uo-updateobject) · [Italiano](IT-UO-Commands-25#entry-api-uo-updateobject) · [Español](ES-UO-Commands-25#entry-api-uo-updateobject) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-updateobject) · [日本語](JA-UO-Commands-27#entry-api-uo-updateobject) · [한국어](KO-UO-Commands-26#entry-api-uo-updateobject)

<a name="entry-api-uo-updateobject-uoupdateobject"></a>
## UO.UpdateObject

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

<a name="entry-api-uo-updateobject-c-簽章"></a>
### C# 簽章

```csharp
void UO.UpdateObject(object? id);
```

請求更新已載入的物件。

<a name="entry-api-uo-updateobject-參數"></a>
### 參數

- `id` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。

<a name="entry-api-uo-updateobject-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="entry-api-uo-updateobject-行為"></a>
### 行為

- 對於行動設備，呼叫 RequestMobileStatus(..., true)，對於項目 - SingleClick。如果兩個本地表中都不存在serial，則不執行任何操作。這不是下載未知物件或確認更新。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

<a name="entry-api-uo-updateobject-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="entry-api-uo-updateobject-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.UpdateObject");
UO.UpdateObject(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-updateobject-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 請求更新已載入的物件。

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UpdateObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-updateobject-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 對於行動設備，呼叫 RequestMobileStatus(..., true)，對於項目 - SingleClick。如果兩個本地表中都不存在serial，則不執行任何操作。這不是下載未知物件或確認更新。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UpdateObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-updateobject-3完整的輔助函數---腳本類"></a>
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
            UO.UpdateObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-updateobject-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="entry-api-uo-updateobject-uoupdateobjectid--uoupdateobjectany"></a>
#### `UO.UpdateObject(id)` — `UO.UpdateObject(Any)`

**參數:** `id` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UpdateObject`](ZH-TW-Runtime-Helpers-0#helper-0d345d055a27ec35).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UpdateObject`](ZH-TW-Runtime-Helpers-9#helper-92590b11e4e0afa5): `bridge.UpdateObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void UpdateObject(InjectionValue id) => bridge.UpdateObject(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


