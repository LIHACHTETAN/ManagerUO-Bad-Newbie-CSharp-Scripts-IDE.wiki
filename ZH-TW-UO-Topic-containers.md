[Українська](UO-Topic-containers) · [Русский](RU-UO-Topic-containers) · [English](EN-UO-Topic-containers) · [Deutsch](DE-UO-Topic-containers) · [Français](FR-UO-Topic-containers) · [Italiano](IT-UO-Topic-containers) · [Español](ES-UO-Topic-containers) · [繁體中文](ZH-TW-UO-Topic-containers) · [日本語](JA-UO-Topic-containers) · [한국어](KO-UO-Topic-containers)

# 貨櫃

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

詳細命令頁面: [UO.LastContainer](ZH-TW-API-UO-LastContainer)

閱讀內容，打開並選擇目標容器。關閉或尚未裝載的貨櫃不會向客戶提供完整的物品清單。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| Backpack | [UO.Backpack](ZH-TW-UO-Topic-containers#uobackpack) |
| Bank | [UO.ObjAtLayerEx](ZH-TW-UO-Topic-character-Part-4#uoobjatlayerex) · [UO.OpenContainer](ZH-TW-UO-Topic-containers#uoopencontainer-1) |
| OpenContainer | [UO.OpenContainer](ZH-TW-UO-Topic-containers#uoopencontainer-1) |
| LastContainer | [UO.LastContainer](ZH-TW-UO-Topic-containers#uolastcontainer) |
| ContainerOf | [UO.ContainerOf](ZH-TW-UO-Topic-containers#uocontainerof) · [UO.GetParent](ZH-TW-UO-Topic-containers#uogetparent) |
| IsContainer | [UO.IsContainer](ZH-TW-UO-Topic-containers#uoiscontainer) |
|嵌套容器 | [UO.GetContent](ZH-TW-UO-Topic-containers#uogetcontent) · [UO.FindTypeEx](ZH-TW-UO-Topic-search-Part-2#uofindtypeex) ​​· [UO.FindTypesArrayEx](ZH-TW-UO-Topic-search-Part-2#uofindtypesarrayex) |
| Receiving Container | [UO.SetReceivingContainer](ZH-TW-UO-Topic-containers#uosetreceivingcontainer) · [UO.UnsetReceivingContainer](ZH-TW-UO-Topic-containers#uounsetreceivingcontainer) |
| Catch Bag | [UO.SetCatchBag](ZH-TW-UO-Topic-containers#uosetcatchbag) · [UO.UnsetCatchBag](ZH-TW-UO-Topic-containers#uounsetcatchbag) |
| Container Transfers | [UO.MoveItem](ZH-TW-UO-Topic-items-Part-2#uomoveitem) · [UO.MoveItems](ZH-TW-UO-Topic-items-Part-2#uomoveitems) · [UO.MassMove](ZH-TW-UO-Topic-items#uomassmove-1) · [UO.EmptyContainer](ZH-TW-UO-Topic-items#uoemptycontainer) |

<a id="все-команды-темы"></a>
## 所有主題命令

### Backpack / Ground

[UO.Backpack](ZH-TW-UO-Topic-containers#uobackpack) · [UO.Ground](ZH-TW-UO-Topic-containers#uoground)

### OpenContainer

[UO.OpenContainer](ZH-TW-UO-Topic-containers#uoopencontainer-1)

### LastContainer

[UO.LastContainer](ZH-TW-UO-Topic-containers#uolastcontainer)

### ContainerOf

[UO.ContainerOf](ZH-TW-UO-Topic-containers#uocontainerof) · [UO.GetParent](ZH-TW-UO-Topic-containers#uogetparent) · [UO.ContainerOff](ZH-TW-UO-Topic-containers#uocontaineroff)

### IsContainer

[UO.IsContainer](ZH-TW-UO-Topic-containers#uoiscontainer)

### 嵌套容器

[UO.GetContent](ZH-TW-UO-Topic-containers#uogetcontent)

### 接收容器

[UO.SetReceivingContainer](ZH-TW-UO-Topic-containers#uosetreceivingcontainer) · [UO.UnsetReceivingContainer](ZH-TW-UO-Topic-containers#uounsetreceivingcontainer)

### 抓袋

[UO.SetCatchBag](ZH-TW-UO-Topic-containers#uosetcatchbag) · [UO.UnsetCatchBag](ZH-TW-UO-Topic-containers#uounsetcatchbag)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.OpenContainer

[參數、結果及所有場景](ZH-TW-UO-Topic-containers#uoopencontainer-1)

```csharp
UO.OpenContainer("lasttarget");
```

### UO.EmptyContainer

[參數、結果及所有場景](ZH-TW-UO-Topic-items#uoemptycontainer)

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## 完整指令說明

---

<a name="uo-backpack"></a>
## UO.Backpack

[Українська](UO-Topic-containers#uobackpack) · [Русский](RU-UO-Topic-containers#uobackpack) · [English](EN-UO-Topic-containers#uobackpack) · [Deutsch](DE-UO-Topic-containers#uobackpack) · [Français](FR-UO-Topic-containers#uobackpack) · [Italiano](IT-UO-Topic-containers#uobackpack) · [Español](ES-UO-Topic-containers#uobackpack) · [繁體中文](ZH-TW-UO-Topic-containers#uobackpack) · [日本語](JA-UO-Topic-containers#uobackpack) · [한국어](KO-UO-Topic-containers#uobackpack)

<a name="uo-backpack-c-簽章"></a>
### C# 簽章

```csharp
int UO.Backpack();
```

返回目前角色裝備背包的ID。

<a name="uo-backpack-參數"></a>
### 參數

沒有參數。

<a name="uo-backpack-傳回值"></a>
### 傳回值

int - serial/ID，而非 graphic/type、圖層、項目數或 bool。 0—當前沒有物件。所有32位serial均被保存；檢查 != 0，而不是 == true 或 > 0。儲存的結果不會自行更新。在目前播放器的Backpack圖層上搜尋未刪除的項目。沒有/被摧毀的玩家，沒有移除背包或包包 - 0。返回容器，而不是內容；不建立新包。

<a name="uo-backpack-行為"></a>
### 行為

- 沒有參數。通过游戏流上的Invoke读取本地数据；取消脚本会中断对该线程的等待。不发送包裹，不打开容器/目标，也不转移物品。
- 除非被腳本變數覆蓋，否則將再次讀取不含括號的內建self/backpack。字串名稱由接收命令處理。在攜帶目的地中，「self」表示背包，UO.Self()返回角色的serial。對於 ID 容器，明確使用 UO.Backpack()。
- World.Clear 移除玩家；隨後的讀數產生0。進入世界或更換裝備包都可以改變ID。單獨的讀取不是原子的。非零 ID 不證明連線、伺服器解析或內容載入。

<a name="uo-backpack-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-backpack-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Backpack();
UO.Print("Backpack: " + Convert.ToString(result));
```

<a name="uo-backpack-1讀取並輸出id直接腳本"></a>
#### 1。讀取並輸出ID－直接腳本

**參數與執行流程：**

- id 儲存一次呼叫的結果； HEX 將 serial 格式化為日誌。此範例沒有選擇或使用任何內容。

```csharp
var id = UO.Backpack();
UO.Print("ID: " + Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-backpack-2檢測變化id---腳本函數"></a>
#### 2。檢測變化ID - 腳本函數

**參數與執行流程：**

- before/after 以250 ms 的間隔讀取。 UO.Wait 僅作為範例添加。相等意味著最終的ID相同；中間的變化可能會被錯過。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Backpack();
    await Delay(250);
    var after = UO.Backpack();
    if (Truth(before != after))
    {
        UO.Print("ID changed: " + Hex(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-backpack-3全功能isownserial腳本類"></a>
#### 3。全功能IsOwnSerial——腳本類

**參數與執行流程：**

- 候選人 - 已保存IDLastTarget。 IsOwnSerial（候選者）取 1 serial 並回傳 bool：true 為目前非零自己的 ID，否則為 false。完整給出了函數定義；目標不變。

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
        var candidate = UO.LastTarget();
        if (Truth(Truth(IsOwnSerial(candidate)) == true))
        {
            UO.Print("Own object selected");
        }
        else
        {
            UO.Print("Different object or no own object");
        }

        return null;
    }

    dynamic IsOwnSerial(dynamic candidate)
    {
        var current = UO.Backpack();
        return Truth(current != 0) && Truth(current == candidate);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-backpack-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-backpack-uobackpack--uobackpack"></a>
#### `UO.Backpack()` — `UO.Backpack()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](ZH-TW-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgebackpack): `bridge.Backpack`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "backpack": return new InjectionValue(bridge.Backpack);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-containerof"></a>
## UO.ContainerOf

[Українська](UO-Topic-containers#uocontainerof) · [Русский](RU-UO-Topic-containers#uocontainerof) · [English](EN-UO-Topic-containers#uocontainerof) · [Deutsch](DE-UO-Topic-containers#uocontainerof) · [Français](FR-UO-Topic-containers#uocontainerof) · [Italiano](IT-UO-Topic-containers#uocontainerof) · [Español](ES-UO-Topic-containers#uocontainerof) · [繁體中文](ZH-TW-UO-Topic-containers#uocontainerof) · [日本語](JA-UO-Topic-containers#uocontainerof) · [한국어](KO-UO-Topic-containers#uocontainerof)

<a name="uo-containerof-c-簽章"></a>
### C# 簽章

```csharp
string UO.ContainerOf(object? name);
```

讀取該項目的直接父項。

<a name="uo-containerof-參數"></a>
### 參數

- `name` — 特定对象的串行/ID：int、十进制/十六进制字符串或设置别名self、backpack、lasttarget、lastobject 或名称AddObject。這不是graphic/type。

<a name="uo-containerof-傳回值"></a>
### 傳回值

「0x40001234」形式的string - 容器/角色擁有者的serial。對於地面上的物品，它是“0x00000000”或“0xFFFFFFFF”。對於未知名稱/物件或手機 - “0x00000000”。它不是容器的graphic，不是專案本身的ID，也不是嵌套包的根擁有者。

<a name="uo-containerof-行為"></a>
### 行為

- 讀取本地item的Container字段，無需遞歸遍歷和呼叫伺服器。在解釋空結果之前檢查Exists。 Ground 使用兩種有效的表示形式。

<a name="uo-containerof-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-containerof-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.ContainerOf("backpack");
UO.Print("ContainerOf: " + Convert.ToString(result));
```

<a name="uo-containerof-1找出物品的容器---直接腳本"></a>
#### 1。找出物品的容器 - 直接腳本

**參數與執行流程：**

- 專案是找到的堆疊的serial。 type=0x0EED 僅由FindType 傳輸。
- Parent 表示實際的背包，而不是包含背包的角色。

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var parent = UO.ContainerOf(item);
    UO.Print(Convert.ToString(parent));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-containerof-2找出背包的主人腳本函數"></a>
#### 2。找出背包的主人——腳本函數

**參數與執行流程：**

- 爭論的焦點是背包本身。
- 裝備背包的父級將是角色的serial。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.GetSerial("backpack");
    if (Truth(UO.Exists(bag)))
    {
        UO.Print(Convert.ToString(UO.ContainerOf(bag)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-containerof-3檢查地面物品---腳本類"></a>
#### 3。檢查地面物品 - 腳本類

**參數與執行流程：**

- GetContent("ground") 給出容器外的 ID 物品。
- 土地的兩種表述都是有效的。沒有 Exists 的空父級不足以推斷項目的位置。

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
        var items = UO.GetContent("ground");
        if (Truth(ArrayLength(items) > 0))
        {
            var item = items[0];
            if (Truth(UO.Exists(item)))
            {
                UO.Print(Convert.ToString(UO.ContainerOf(item)));
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-containerof-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-containerof-uocontainerofname--uocontainerofany"></a>
#### `UO.ContainerOf(name)` — `UO.ContainerOf(Any)`

**參數:** `name` (Any)

**結果:** `string` / `String`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ContainerOf`](ZH-TW-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuocontainerof).
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](ZH-TW-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuotrygetobject): `TryGetObject(name, out int id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`](ZH-TW-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgecontainerof): `bridge.ContainerOf(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string ContainerOf(InjectionValue name)

        {

            if (TryGetObject(name, out int id))

            {

                var containerId = bridge.ContainerOf(id);

                if (containerId < 0)

                    return "0xFFFFFFFF";



                return $"0x{containerId:X8}";

            }



            return "0x00000000";

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-containeroff"></a>
## UO.ContainerOff

[Українська](UO-Topic-containers#uocontaineroff) · [Русский](RU-UO-Topic-containers#uocontaineroff) · [English](EN-UO-Topic-containers#uocontaineroff) · [Deutsch](DE-UO-Topic-containers#uocontaineroff) · [Français](FR-UO-Topic-containers#uocontaineroff) · [Italiano](IT-UO-Topic-containers#uocontaineroff) · [Español](ES-UO-Topic-containers#uocontaineroff) · [繁體中文](ZH-TW-UO-Topic-containers#uocontaineroff) · [日本語](JA-UO-Topic-containers#uocontaineroff) · [한국어](KO-UO-Topic-containers#uocontaineroff)

<a name="uo-containeroff-c-簽章"></a>
### C# 簽章

```csharp
void UO.ContainerOff();
```

重設指定的接收運行時容器。

<a name="uo-containeroff-參數"></a>
### 參數

沒有參數。

<a name="uo-containeroff-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="uo-containeroff-行為"></a>
### 行為

- 呼叫UnsetReceivingContainer並寫入State.ReceivingContainer=0。如果背包可用，則以下沒有明確分配的Grab操作將使用背包。項目不會移動，容器視窗也不會關閉。

<a name="uo-containeroff-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-containeroff-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ContainerOff");
UO.ContainerOff();
```

<a name="uo-containeroff-1重置分配---直接脚本"></a>
#### 1。重置分配 - 直接脚本

**參數與執行流程：**

- 狀態ReceivingContainer變為0。

```csharp
UO.ContainerOff();
```

<a name="uo-containeroff-2分配後重設---腳本功能"></a>
#### 2。分配後重設 - 腳本功能

**參數與執行流程：**

- 任務已清除；該操作不會移動內容。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetReceivingContainer("backpack");
    UO.ContainerOff();
    return null;
}
```

<a name="uo-containeroff-3重置---腳本類"></a>
#### 3。重置 - 腳本類

**參數與執行流程：**

- 空狀態允許重複重置。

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
        UO.ContainerOff();
        UO.ContainerOff();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-containeroff-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-containeroff-uocontaineroff--uocontaineroff"></a>
#### `UO.ContainerOff()` — `UO.ContainerOff()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuounsetreceivingcontainer).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](ZH-TW-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeunsetreceivingcontainer): `bridge.UnsetReceivingContainer()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getcontent"></a>
## UO.GetContent

[Українська](UO-Topic-containers#uogetcontent) · [Русский](RU-UO-Topic-containers#uogetcontent) · [English](EN-UO-Topic-containers#uogetcontent) · [Deutsch](DE-UO-Topic-containers#uogetcontent) · [Français](FR-UO-Topic-containers#uogetcontent) · [Italiano](IT-UO-Topic-containers#uogetcontent) · [Español](ES-UO-Topic-containers#uogetcontent) · [繁體中文](ZH-TW-UO-Topic-containers#uogetcontent) · [日本語](JA-UO-Topic-containers#uogetcontent) · [한국어](KO-UO-Topic-containers#uogetcontent)

<a name="uo-getcontent-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetContent(object? id);
```

直接讀取地面上貨櫃或裝載物品的內容。

<a name="uo-getcontent-參數"></a>
### 參數

- `id` — Serial/ID 具體對象： int、十進制/十六進位字串或已建立的別名 self, backpack, lasttarget, lastobject 或姓名 AddObject。這不是 graphic/type。條款 my/backpack 選擇背包。僅明確 0, "0“ 或者 ”ground「選擇土地。別名未知，背包遺失，負面 ID 或不適當的值類型會導致空數組。

<a name="uo-getcontent-傳回值"></a>
### 傳回值

每個直接子級的陣列 <int> - serial。對於ground/0 - 容器外的物品；考慮正常接地標記 0 和 0xFFFFFFFF。如果沒有條目，則傳回空數組。此清單包含 ID，而非 type，且沒有圖層。

<a name="uo-getcontent-行為"></a>
### 行為

- 讀取客戶端已經下載的資料。該命令不會開啟容器、移動項目或從整個伺服器下載物件。
- 陣列 - 索引從 0 開始的陣列。保存在var，訪問前檢查ArrayLength。拍攝快照後，元素可能會從世界中消失：在採取行動之前檢查Exists(serial)。
- 沒有嵌套袋的遞歸遍歷、距離排序、Ignore或FindDistance/FindVertical過濾器。常規的FindType快照保持不變。
- 未打開的箱子可能看起來是空的：沒有收到資料並不能證明伺服器是空的。首先使用打開的容器並等待其內容物。

<a name="uo-getcontent-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getcontent-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetContent("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getcontent-1取得清單大小---直接腳本"></a>
#### 1。取得清單大小 - 直接腳本

**參數與執行流程：**

- ID="backpack" - 目前角色的背包，僅限直接嵌套物品。
- 長度 - 記錄數/ID。這不是堆疊中的金額數量。空列表給出0。

```csharp
var items = UO.GetContent("backpack");
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getcontent-2遍歷所有找到的id腳本函數"></a>
#### 2。遍歷所有找到的ID——腳本函數

**參數與執行流程：**

- ID="backpack" - 目前角色的背包，僅限直接嵌套物品。
- items[i] — 數字 serial。十六進制僅用於輸出。循環不存取最後一個索引。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetContent("backpack");
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getcontent-3讀取前檢查第一筆記錄---腳本類"></a>
#### 3。讀取前檢查第一筆記錄 - 腳本類

**參數與執行流程：**

- ID="backpack" - 目前角色的背包，僅限直接嵌套物品。
- 檢查兩個不同的事情：快照中的記錄和物件現在是否存在。沒有明確排序的順序並不意味著接近。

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
        var items = UO.GetContent("backpack");
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-getcontent-4取得所有下載的土地項目---直接腳本"></a>
#### 4。取得所有下載的土地項目 - 直接腳本

**參數與執行流程：**

- ID="ground" 明確選擇地面。 NPC/players 不包含在此清單中。
- 這裡的搜尋半徑不限於FindDistance。對於過濾器type和距離，有GetWorldItems（type，顏色，距離）。

```csharp
var groundItems = UO.GetContent("ground");
UO.Print(Convert.ToString(ArrayLength(groundItems)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getcontent-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-getcontent-uogetcontentid--uogetcontentany"></a>
#### `UO.GetContent(id)` — `UO.GetContent(Any)`

**參數:** `id` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-7).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](ZH-TW-Runtime-Helpers-F#injectionscriptruntimenumberconversionstrystr2int): `NumberConversions.TryStr2Int(text, out int literal)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogetobject): `GetObject(text)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEquipment`](ZH-TW-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgegetequipment): `bridge.GetEquipment(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`](ZH-TW-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetcontent): `bridge.GetContent(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](ZH-TW-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgebackpack): `bridge.Backpack`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getcontent":

                case "getequipment":

                {

                    InjectionValue selection = arguments[0];

                    bool ground = false, explicitZero;

                    int container;

                    if (selection.Kind == InjectionValueKind.String)

                    {

                        string text = Text(0).Trim();

                        ground = text.Equals("ground", StringComparison.OrdinalIgnoreCase);

                        explicitZero = NumberConversions.TryStr2Int(text, out int literal) && literal == 0;

                        container = ground ? 0 : text.Equals("my", StringComparison.OrdinalIgnoreCase)

                            ? bridge.Backpack : GetObject(text);

                    }

                    else

                    {

                        if (selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal)

                            return new InjectionValue(Array.Empty<InjectionValue>());

                        container = Arg(0);

                        explicitZero = selection.Kind == InjectionValueKind.Integer ? selection.Integer == 0 : selection.Decimal == 0d;

                    }

                    // Only an explicit ground/zero selector may query world items.

                    if (container < 0 || container == 0 && !ground && !explicitZero)

                        return new InjectionValue(Array.Empty<InjectionValue>());

                    bool equipment = name.Equals("GetEquipment", StringComparison.OrdinalIgnoreCase);

                    int[] items = equipment

                        ? container == 0 ? Array.Empty<int>() : bridge.GetEquipment(container)

                        : bridge.GetContent(container);

                    return new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray());

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getparent"></a>
## UO.GetParent

[Українська](UO-Topic-containers#uogetparent) · [Русский](RU-UO-Topic-containers#uogetparent) · [English](EN-UO-Topic-containers#uogetparent) · [Deutsch](DE-UO-Topic-containers#uogetparent) · [Français](FR-UO-Topic-containers#uogetparent) · [Italiano](IT-UO-Topic-containers#uogetparent) · [Español](ES-UO-Topic-containers#uogetparent) · [繁體中文](ZH-TW-UO-Topic-containers#uogetparent) · [日本語](JA-UO-Topic-containers#uogetparent) · [한국어](KO-UO-Topic-containers#uogetparent)

<a name="uo-getparent-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetParent(object? objID);
```

讀取該項目的直接父項。

<a name="uo-getparent-參數"></a>
### 參數

- `objID` — 特定对象的串行/ID：int、十进制/十六进制字符串或设置别名self、backpack、lasttarget、lastobject 或名称AddObject。這不是graphic/type。

<a name="uo-getparent-傳回值"></a>
### 傳回值

int - serial 容器/角色擁有者。對於地面上的物品，它是0或-1（位0xFFFFFFFF），取決於客戶端的輸入。對於未知物體或移動設備 - 0。它不是容器的graphic，不是專案本身的ID，也不是嵌套包的根擁有者。

<a name="uo-getparent-行為"></a>
### 行為

- 讀取本地item的Container字段，無需遞歸遍歷和呼叫伺服器。在解釋空結果之前檢查Exists。 Ground 使用兩種有效的表示形式。

<a name="uo-getparent-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getparent-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetParent("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getparent-1找出物品的容器---直接腳本"></a>
#### 1。找出物品的容器 - 直接腳本

**參數與執行流程：**

- 專案是找到的堆疊的serial。 type=0x0EED 僅由FindType 傳輸。
- Parent 表示實際的背包，而不是包含背包的角色。

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var parent = UO.GetParent(item);
    UO.Print(Convert.ToString(parent));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparent-2找出背包的主人腳本函數"></a>
#### 2。找出背包的主人——腳本函數

**參數與執行流程：**

- 爭論的焦點是背包本身。
- 裝備背包的父級將是角色的serial。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.GetSerial("backpack");
    if (Truth(UO.Exists(bag)))
    {
        UO.Print(Convert.ToString(UO.GetParent(bag)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getparent-3檢查地面物品---腳本類"></a>
#### 3。檢查地面物品 - 腳本類

**參數與執行流程：**

- GetContent("ground") 給出容器外的 ID 物品。
- 土地的兩種表述都是有效的。沒有 Exists 的空父級不足以推斷項目的位置。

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
        var items = UO.GetContent("ground");
        if (Truth(ArrayLength(items) > 0))
        {
            var item = items[0];
            if (Truth(UO.Exists(item)))
            {
                UO.Print(Convert.ToString(UO.GetParent(item)));
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getparent-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-getparent-uogetparentobjid--uogetparentany"></a>
#### `UO.GetParent(objID)` — `UO.GetParent(Any)`

**參數:** `objID` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`](ZH-TW-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgecontainerof): `bridge.ContainerOf(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getparent": return new InjectionValue(bridge.ContainerOf(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ground"></a>
## UO.Ground

[Українська](UO-Topic-containers#uoground) · [Русский](RU-UO-Topic-containers#uoground) · [English](EN-UO-Topic-containers#uoground) · [Deutsch](DE-UO-Topic-containers#uoground) · [Français](FR-UO-Topic-containers#uoground) · [Italiano](IT-UO-Topic-containers#uoground) · [Español](ES-UO-Topic-containers#uoground) · [繁體中文](ZH-TW-UO-Topic-containers#uoground) · [日本語](JA-UO-Topic-containers#uoground) · [한국어](KO-UO-Topic-containers#uoground)

<a name="uo-ground-c-簽章"></a>
### C# 簽章

```csharp
int UO.Ground();
```

傳回搜尋容器參數或傳送目的地的特殊土地指示符。

<a name="uo-ground-參數"></a>
### 參數

沒有參數。

<a name="uo-ground-傳回值"></a>
### 傳回值

int，永远是0。这个零是有效的地面指示符，不是false，不是搜索错误，不是ID项目，graphic，地图编号或坐标。不要檢查Ground()作為成功的標誌；檢查傳遞該值的搜尋或傳輸結果。

<a name="uo-ground-行為"></a>
### 行為

- 沒有參數。 Ground() 呼叫本身不搜尋任何東西，不移動任何東西，不開啟目標，不傳送資料包，也不改變先前搜尋的結果。進入遊戲前，同樣返回0。
- 發送 FindType、FindList、Count、FindTypeEx、FindTypesArrayEx、CountEx 或 MoveItem 指令到容器/目標位置。搜尋會看到載入的世界對象，但不會載入遠處的儲存格。用於傳輸到地面 X/Y/Z - 世界座標，而不是容器視窗像素。
- FindType(type, color) 仍然在庫存中尋找：第二個參數是顏色。對於土地，寫 FindType(type,顏色,UO.Ground())。在舊緊湊型FindType/MoveItem中，數字-1表示庫存；在相容的FindTypeEx/FindTypesArrayEx/CountEx - 1 也允許作為接地。使用UO.Ground()或明確名稱ground，請勿在未經檢查的情況下在不同指令之間傳遞數字名稱。
- 命令與上述範例之間的符號差異描述了該客戶端。

<a name="uo-ground-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-ground-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Ground();
UO.Print("Ground: " + Convert.ToString(result));
```

<a name="uo-ground-1讀取土地符號---直接腳本"></a>
#### 1。讀取土地符號 - 直接腳本

**參數與執行流程：**

- 目的地接收int0，Print輸出該數字。呼叫本身不會丟棄任何內容。

```csharp
var destination = UO.Ground();
UO.Print(Convert.ToString(destination));
```

<a name="uo-ground-2找到地上的一堆金子---腳本函數"></a>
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

<a name="uo-ground-3地球上找兩個圖的完整函數-腳本類"></a>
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

<a name="uo-ground-4將已知項目移至角色的儲存格---直接腳本"></a>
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
<a name="uo-ground-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-ground-uoground--uoground"></a>
#### `UO.Ground()` — `UO.Ground()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-8).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "ground": return new InjectionValue(0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-iscontainer"></a>
## UO.IsContainer

[Українська](UO-Topic-containers#uoiscontainer) · [Русский](RU-UO-Topic-containers#uoiscontainer) · [English](EN-UO-Topic-containers#uoiscontainer) · [Deutsch](DE-UO-Topic-containers#uoiscontainer) · [Français](FR-UO-Topic-containers#uoiscontainer) · [Italiano](IT-UO-Topic-containers#uoiscontainer) · [Español](ES-UO-Topic-containers#uoiscontainer) · [繁體中文](ZH-TW-UO-Topic-containers#uoiscontainer) · [日本語](JA-UO-Topic-containers#uoiscontainer) · [한국어](KO-UO-Topic-containers#uoiscontainer)

<a name="uo-iscontainer-c-簽章"></a>
### C# 簽章

```csharp
int UO.IsContainer(object? objID);
```

檢查已載入項目的圖形類型的tiledata中的Container標誌。

<a name="uo-iscontainer-參數"></a>
### 參數

- `objID` — 特定对象的强制 serial/ID：int，十六进制字符串或别名 self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse或名稱AddObject。這不是graphic/type。未指定的名稱解析為0；該指令不會開啟任何新目標。

<a name="uo-iscontainer-傳回值"></a>
### 傳回值

int 1 - 已知項目在其 graphic 資料中具有容器屬性。 int 0 - 沒有這樣的標誌，該物件是mobile，未知或已刪除。这不是容器中物品的数量，不是打开口香糖的标志，也不是对内容物访问的确认。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

<a name="uo-iscontainer-行為"></a>
### 行為

- 讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。
- 結果指的是閱讀的那一刻。在UO.Wait或其他操作之後，物件及其標誌可能會發生變化。

<a name="uo-iscontainer-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-iscontainer-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.IsContainer(UO.GetSerial("lastobject"));
UO.Print("IsContainer: " + Convert.ToString(result));
```

<a name="uo-iscontainer-1檢查上次使用的項目---直接腳本"></a>
#### 1。檢查上次使用的項目 - 直接腳本

**參數與執行流程：**

- item 是物件 lastobject 的 serial，而非其 type。
- 此命令僅讀取容器屬性，並不會開啟它。

```csharp
var item = UO.GetSerial("lastobject");
if (Truth(UO.IsContainer(item)))
{
    UO.Print("Known container: " + item);
}
else
{
    UO.Print("Not a known container");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-iscontainer-2搜尋前選擇容器---腳本功能"></a>
#### 2。搜尋前選擇容器 - 腳本功能

**參數與執行流程：**

- 必須提前選擇袋子，並且必須讓客戶知道其中的內容。
- FindType接收type黃金，任何hue和serial容器。空結果並不能證明伺服器容器是空的。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.GetSerial("lasttarget");
    if (Truth(UO.IsContainer(bag)))
    {
        var found = UO.FindType(0x0EED, -1, bag);
        UO.Print("Known gold item: " + found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-iscontainer-3分別檢查是否存在以及分類-場景類"></a>
#### 3。分別檢查是否存在以及分類-場景類

**參數與執行流程：**

- Exists 和 IsContainer 回答相同 serial 的不同問題。
- 如果tiledata不合適或尚未可用，分類可能與預期不同；不要用它作為胸部權利的檢查。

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
        var exists = UO.Exists(bag);
        var container = UO.IsContainer(bag);
        UO.Print("Loaded: " + Convert.ToString(exists));
        UO.Print("Container flag: " + Convert.ToString(container));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-iscontainer-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-iscontainer-uoiscontainerobjid--uoiscontainerany"></a>
#### `UO.IsContainer(objID)` — `UO.IsContainer(Any)`

**參數:** `objID` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-15).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsContainer`](ZH-TW-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeiscontainer): `bridge.IsContainer(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "iscontainer": return new InjectionValue(bridge.IsContainer(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lastcontainer"></a>
## UO.LastContainer

[Українська](UO-Topic-containers#uolastcontainer) · [Русский](RU-UO-Topic-containers#uolastcontainer) · [English](EN-UO-Topic-containers#uolastcontainer) · [Deutsch](DE-UO-Topic-containers#uolastcontainer) · [Français](FR-UO-Topic-containers#uolastcontainer) · [Italiano](IT-UO-Topic-containers#uolastcontainer) · [Español](ES-UO-Topic-containers#uolastcontainer) · [繁體中文](ZH-TW-UO-Topic-containers#uolastcontainer) · [日本語](JA-UO-Topic-containers#uolastcontainer) · [한국어](KO-UO-Topic-containers#uolastcontainer)

<a name="uo-lastcontainer-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.LastContainer();
```

讀取最後一個容器的serial。

<a name="uo-lastcontainer-參數"></a>
### 參數

沒有參數。

<a name="uo-lastcontainer-傳回值"></a>
### 傳回值

int — 已儲存serial； 0 表示未安裝serial。它不是bool，也不是graphic/type；非零的ID可能不再存在於世界上。

<a name="uo-lastcontainer-行為"></a>
### 行為

- 欄位來源：_world.LastContainer。該指令不會選擇、使用或攻擊該物件。
- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

<a name="uo-lastcontainer-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-lastcontainer-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.LastContainer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-lastcontainer-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 讀取最後一個容器的serial。

```csharp
var id = UO.LastContainer();
UO.Print(Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-lastcontainer-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 欄位來源：_world.LastContainer。該指令不會選擇、使用或攻擊該物件。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastContainer();
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print(UO.GetName(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lastcontainer-3完整的輔助函數---腳本類"></a>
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
        var before = UO.LastContainer();
        UO.Wait(500);
        var after = UO.LastContainer();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lastcontainer-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-lastcontainer-uolastcontainer--uolastcontainer"></a>
#### `UO.LastContainer()` — `UO.LastContainer()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-19).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastContainer`](ZH-TW-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgegetlastcontainer): `bridge.GetLastContainer()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "lastcontainer": return new InjectionValue(bridge.GetLastContainer());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-opencontainer"></a>
## UO.OpenContainer

[Українська](UO-Topic-containers#uoopencontainer-1) · [Русский](RU-UO-Topic-containers#uoopencontainer-1) · [English](EN-UO-Topic-containers#uoopencontainer-1) · [Deutsch](DE-UO-Topic-containers#uoopencontainer-1) · [Français](FR-UO-Topic-containers#uoopencontainer-1) · [Italiano](IT-UO-Topic-containers#uoopencontainer-1) · [Español](ES-UO-Topic-containers#uoopencontainer-1) · [繁體中文](ZH-TW-UO-Topic-containers#uoopencontainer-1) · [日本語](JA-UO-Topic-containers#uoopencontainer-1) · [한국어](KO-UO-Topic-containers#uoopencontainer-1)

<a name="uo-opencontainer-c-簽章"></a>
### C# 簽章

```csharp
void UO.OpenContainer(object? id);
void UO.OpenContainer(object? id, object? timeout);
```

請求打開容器。

<a name="uo-opencontainer-參數"></a>
### 參數

- `id` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。
- `timeout` — 可選 int，毫秒；預設為0。負值不會增加預期。

<a name="uo-opencontainer-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-opencontainer-行為"></a>
### 行為

- Bridge.OpenContainer 呼叫UseObject(id)，然後僅當逾時>0 時才呼叫UO.Wait(timeout)。停頓是固定的；不檢查容器的存在/內容。
- 沒有超時就沒有暫停。暫停結束不應被視為內容已開啟或完全載入的證據。

<a name="uo-opencontainer-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-opencontainer-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.OpenContainer");
UO.OpenContainer("lasttarget");
```

<a name="uo-opencontainer-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 請求打開容器。

```csharp
UO.OpenContainer("lasttarget");
```

<a name="uo-opencontainer-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge.OpenContainer 呼叫UseObject(id)，然後僅當逾時>0 時才呼叫UO.Wait(timeout)。停頓是固定的；不檢查容器的存在/內容。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.OpenContainer("lasttarget", 1000);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-opencontainer-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 沒有超時就沒有暫停。暫停結束不應被視為內容已開啟或完全載入的證據。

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
            UO.OpenContainer(id, 1000);
            UO.Print(UO.GetName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-opencontainer-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-opencontainer-uoopencontainerid--uoopencontainerany"></a>
#### `UO.OpenContainer(id)` — `UO.OpenContainer(Any)`

**參數:** `id` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenContainer`](ZH-TW-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoopencontainer).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenContainer`](ZH-TW-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeopencontainer): `bridge.OpenContainer(GetObject(id), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void OpenContainer(InjectionValue id) => bridge.OpenContainer(GetObject(id), 0);
```

<a name="uo-opencontainer-uoopencontainerid-timeout--uoopencontaineranyany"></a>
#### `UO.OpenContainer(id, timeout)` — `UO.OpenContainer(Any,Any)`

**參數:** `id` (Any), `timeout` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenContainer`](ZH-TW-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoopencontainer).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenContainer`](ZH-TW-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeopencontainer): `bridge.OpenContainer(GetObject(id), NumberConversions.ToInt(timeout))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(timeout)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void OpenContainer(InjectionValue id, InjectionValue timeout) => bridge.OpenContainer(GetObject(id), NumberConversions.ToInt(timeout));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setcatchbag"></a>
## UO.SetCatchBag

[Українська](UO-Topic-containers#uosetcatchbag) · [Русский](RU-UO-Topic-containers#uosetcatchbag) · [English](EN-UO-Topic-containers#uosetcatchbag) · [Deutsch](DE-UO-Topic-containers#uosetcatchbag) · [Français](FR-UO-Topic-containers#uosetcatchbag) · [Italiano](IT-UO-Topic-containers#uosetcatchbag) · [Español](ES-UO-Topic-containers#uosetcatchbag) · [繁體中文](ZH-TW-UO-Topic-containers#uosetcatchbag) · [日本語](JA-UO-Topic-containers#uosetcatchbag) · [한국어](KO-UO-Topic-containers#uosetcatchbag)

<a name="uo-setcatchbag-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetCatchBag();
void UO.SetCatchBag(object? container);
```

<a name="uo-setcatchbag-參數"></a>
### 參數

- `container` — 容器的序號，其保存的名稱「backpack」或「my」。 0 取消分配。如果沒有參數，則使用 lastobject - 最後應用的對象，而不是重置。如果名稱未解析為正數serial，則分配將被刪除。安裝本身不會檢查伺服器可用性和物件遷移的適用性。

<a name="uo-setcatchbag-傳回值"></a>
### 傳回值

void：無回傳值。如果 UO.SetCatchBag(...)，則不能使用 var 結果 = UO.SetCatchBag(...)，或期望數字 1 作為確認。實際的移動由單獨的命令執行，例如Grab。

<a name="uo-setcatchbag-行為"></a>
### 行為

- UO.SetCatchBag()和UO.SetReceivingContainer()具有不同的不帶參數的形式值：第一個採用lastobject，第二個重置容器。
- 明確重設：UO.UnsetCatchBag()、UO.UnsetReceivingContainer() 或 UO.SetCatchBag(0)。重置後，Grab 將使用其背包，無需單獨分配。
- 設定serial並不意味著伺服器將允許該項目放置在那裡。在實際傳輸過程中會檢查距離、存在性和可用性。
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="uo-setcatchbag-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-setcatchbag-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetCatchBag");
UO.SetCatchBag();
```

<a name="uo-setcatchbag-1明確分配你的背包---直接腳本"></a>
#### 1。明確分配你的背包 - 直接腳本

**參數與執行流程：**

- 單一容器參數接收字串“backpack”。運行時允許它在你的背包的serial中。
- 該呼叫寫在單獨的行上，沒有 var 結果，因為它會傳回 Unit。訊息Print描述了設置，並不確認項目的傳輸。

```csharp
var destination = "backpack";
UO.SetCatchBag(destination);
UO.Print("Receiving container: own backpack");
```

<a name="uo-setcatchbag-2選擇上次使用的容器---腳本功能"></a>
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

<a name="uo-setcatchbag-3設定特定的serial然後返回預設目的地-腳本類"></a>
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
<a name="uo-setcatchbag-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-setcatchbag-uosetcatchbag--uosetcatchbag"></a>
#### `UO.SetCatchBag()` — `UO.SetCatchBag()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-4).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](ZH-TW-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuosetreceivingcontainer): `SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject")`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `arguments[0].ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setcatchbag":

                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");

                    break;
```

<a name="uo-setcatchbag-uosetcatchbagcontainer--uosetcatchbagany"></a>
#### `UO.SetCatchBag(container)` — `UO.SetCatchBag(Any)`

**參數:** `container` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-4).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](ZH-TW-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuosetreceivingcontainer): `SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject")`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `arguments[0].ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setcatchbag":

                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setreceivingcontainer"></a>
## UO.SetReceivingContainer

[Українська](UO-Topic-containers#uosetreceivingcontainer) · [Русский](RU-UO-Topic-containers#uosetreceivingcontainer) · [English](EN-UO-Topic-containers#uosetreceivingcontainer) · [Deutsch](DE-UO-Topic-containers#uosetreceivingcontainer) · [Français](FR-UO-Topic-containers#uosetreceivingcontainer) · [Italiano](IT-UO-Topic-containers#uosetreceivingcontainer) · [Español](ES-UO-Topic-containers#uosetreceivingcontainer) · [繁體中文](ZH-TW-UO-Topic-containers#uosetreceivingcontainer) · [日本語](JA-UO-Topic-containers#uosetreceivingcontainer) · [한국어](KO-UO-Topic-containers#uosetreceivingcontainer)

<a name="uo-setreceivingcontainer-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetReceivingContainer();
void UO.SetReceivingContainer(object? id);
```

設定未來 Grab 的接收容器。

<a name="uo-setreceivingcontainer-參數"></a>
### 參數

- `id` - 可選serial/別名。 “my”/“backpack”-當前背包。正數ID被保留，不進行存在性檢查；0/負數/無參數清除設定。

<a name="uo-setreceivingcontainer-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-setreceivingcontainer-行為"></a>
### 行為

- 字串已解析為GetObject，但特殊的 my/backpack 除外。橋接器.SetReceivingContainer 分配狀態.ReceivingContainer。此呼叫不會傳輸該項目。
- 清除後，Grab 在沒有明確目的的情況下使用背包。正值ID本身並不能確認容器已載入或可供伺服器存取。
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="uo-setreceivingcontainer-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-setreceivingcontainer-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetReceivingContainer");
UO.SetReceivingContainer();
```

<a name="uo-setreceivingcontainer-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 設定未來 Grab 的接收容器。

```csharp
UO.SetReceivingContainer("backpack");
```

<a name="uo-setreceivingcontainer-2明確選項---腳本函數"></a>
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

<a name="uo-setreceivingcontainer-3完整的輔助函數---腳本類"></a>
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
<a name="uo-setreceivingcontainer-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-setreceivingcontainer-uosetreceivingcontainer--uosetreceivingcontainer"></a>
#### `UO.SetReceivingContainer()` — `UO.SetReceivingContainer()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](ZH-TW-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuosetreceivingcontainer).
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuounsetreceivingcontainer): `UnsetReceivingContainer()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer() => UnsetReceivingContainer();
```

<a name="uo-setreceivingcontainer-uosetreceivingcontainerid--uosetreceivingcontainerinteger"></a>
#### `UO.SetReceivingContainer(id)` — `UO.SetReceivingContainer(Integer)`

**參數:** `id` (Integer/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](ZH-TW-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuosetreceivingcontainer).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](ZH-TW-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeunsetreceivingcontainer): `bridge.UnsetReceivingContainer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReceivingContainer`](ZH-TW-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgesetreceivingcontainer): `bridge.SetReceivingContainer(id)`.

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

<a name="uo-setreceivingcontainer-uosetreceivingcontainerid--uosetreceivingcontainerstring"></a>
#### `UO.SetReceivingContainer(id)` — `UO.SetReceivingContainer(String)`

**參數:** `id` (Integer/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](ZH-TW-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuosetreceivingcontainer).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](ZH-TW-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuosetreceivingcontainer): `SetReceivingContainer(bridge.Backpack)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](ZH-TW-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgebackpack): `bridge.Backpack`.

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

---

<a name="uo-unsetcatchbag"></a>
## UO.UnsetCatchBag

[Українська](UO-Topic-containers#uounsetcatchbag) · [Русский](RU-UO-Topic-containers#uounsetcatchbag) · [English](EN-UO-Topic-containers#uounsetcatchbag) · [Deutsch](DE-UO-Topic-containers#uounsetcatchbag) · [Français](FR-UO-Topic-containers#uounsetcatchbag) · [Italiano](IT-UO-Topic-containers#uounsetcatchbag) · [Español](ES-UO-Topic-containers#uounsetcatchbag) · [繁體中文](ZH-TW-UO-Topic-containers#uounsetcatchbag) · [日本語](JA-UO-Topic-containers#uounsetcatchbag) · [한국어](KO-UO-Topic-containers#uounsetcatchbag)

<a name="uo-unsetcatchbag-c-簽章"></a>
### C# 簽章

```csharp
void UO.UnsetCatchBag();
```

清理 Grab 的接收容器。

<a name="uo-unsetcatchbag-參數"></a>
### 參數

沒有參數。

<a name="uo-unsetcatchbag-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-unsetcatchbag-行為"></a>
### 行為

- ExecuteLegacyManualAlias 呼叫UnsetReceivingContainer；橋分配ReceivingContainer=0。隨後的Grab使用的是背包。這不是去除袋子。
- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="uo-unsetcatchbag-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-unsetcatchbag-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.UnsetCatchBag");
UO.UnsetCatchBag();
```

<a name="uo-unsetcatchbag-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 清理 Grab 的接收容器。

```csharp
UO.UnsetCatchBag();
```

<a name="uo-unsetcatchbag-2明確選項---腳本函數"></a>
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

<a name="uo-unsetcatchbag-3完整的輔助函數---腳本類"></a>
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
<a name="uo-unsetcatchbag-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-unsetcatchbag-uounsetcatchbag--uounsetcatchbag"></a>
#### `UO.UnsetCatchBag()` — `UO.UnsetCatchBag()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-7).
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuounsetreceivingcontainer): `UnsetReceivingContainer()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "unsetcatchbag": UnsetReceivingContainer(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-unsetreceivingcontainer"></a>
## UO.UnsetReceivingContainer

[Українська](UO-Topic-containers#uounsetreceivingcontainer) · [Русский](RU-UO-Topic-containers#uounsetreceivingcontainer) · [English](EN-UO-Topic-containers#uounsetreceivingcontainer) · [Deutsch](DE-UO-Topic-containers#uounsetreceivingcontainer) · [Français](FR-UO-Topic-containers#uounsetreceivingcontainer) · [Italiano](IT-UO-Topic-containers#uounsetreceivingcontainer) · [Español](ES-UO-Topic-containers#uounsetreceivingcontainer) · [繁體中文](ZH-TW-UO-Topic-containers#uounsetreceivingcontainer) · [日本語](JA-UO-Topic-containers#uounsetreceivingcontainer) · [한국어](KO-UO-Topic-containers#uounsetreceivingcontainer)

<a name="uo-unsetreceivingcontainer-c-簽章"></a>
### C# 簽章

```csharp
void UO.UnsetReceivingContainer();
```

清除保存的接收容器。

<a name="uo-unsetreceivingcontainer-參數"></a>
### 參數

沒有參數。

<a name="uo-unsetreceivingcontainer-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-unsetreceivingcontainer-行為"></a>
### 行為

- UnsetReceivingContainer 賦值ReceivingContainer=0。隨後的 Grab 使用了一個沒有明確用途的背包。物品不會轉移。
- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。
- 此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。 單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

<a name="uo-unsetreceivingcontainer-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-unsetreceivingcontainer-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.UnsetReceivingContainer");
UO.UnsetReceivingContainer();
```

<a name="uo-unsetreceivingcontainer-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 清除保存的接收容器。

```csharp
UO.UnsetReceivingContainer();
```

<a name="uo-unsetreceivingcontainer-2明確選項---腳本函數"></a>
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

<a name="uo-unsetreceivingcontainer-3完整的輔助函數---腳本類"></a>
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
<a name="uo-unsetreceivingcontainer-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-unsetreceivingcontainer-uounsetreceivingcontainer--uounsetreceivingcontainer"></a>
#### `UO.UnsetReceivingContainer()` — `UO.UnsetReceivingContainer()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuounsetreceivingcontainer).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](ZH-TW-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeunsetreceivingcontainer): `bridge.UnsetReceivingContainer()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
