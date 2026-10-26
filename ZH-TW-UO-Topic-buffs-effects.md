[Українська](UO-Topic-buffs-effects) · [Русский](RU-UO-Topic-buffs-effects) · [English](EN-UO-Topic-buffs-effects) · [Deutsch](DE-UO-Topic-buffs-effects) · [Français](FR-UO-Topic-buffs-effects) · [Italiano](IT-UO-Topic-buffs-effects) · [Español](ES-UO-Topic-buffs-effects) · [繁體中文](ZH-TW-UO-Topic-buffs-effects) · [日本語](JA-UO-Topic-buffs-effects) · [한국어](KO-UO-Topic-buffs-effects)

# 增益和效果

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

效果和狀態檢查面板。負面的狀態檢查並不意味著所有可能的影響都不存在。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| Buff Bar | [UO.GetBuffBarInfo](ZH-TW-UO-Topic-buffs-effects#uogetbuffbarinfo-1) |
| Poison | [UO.Poisoned](ZH-TW-UO-Topic-character-Part-4#uopoisoned) |
| Paralyze | [UO.Paralyzed](ZH-TW-UO-Topic-character-Part-4#uoparalyzed) |
| Frozen | [UO.Frozen](ZH-TW-UO-Topic-character#uofrozen) |
| Flying | [UO.Flying](ZH-TW-UO-Topic-character#uoflying) |
| 阻力 | [UO.GetResist](ZH-TW-UO-Topic-character-Part-2#uogetresist) · [UO.GetPhysicalResist](ZH-TW-UO-Topic-character-Part-2#uogetphysicalresist) · [UO.GetFireResist](ZH-TW-UO-Topic-character-Part-2#uogetfireresist) · [UO.GetColdResist](ZH-TW-UO-Topic-character#uogetcoldresist) · [UO.GetPoisonResist](ZH-TW-UO-Topic-character-Part-2#uogetpoisonresist) · [UO.GetEnergyResist](ZH-TW-UO-Topic-character#uogetenergyresist) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 增益條

[UO.GetBuffBarInfo](ZH-TW-UO-Topic-buffs-effects#uogetbuffbarinfo-1)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.GetBuffBarInfo

[參數、結果及所有場景](ZH-TW-UO-Topic-buffs-effects#uogetbuffbarinfo-1)

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.Paralyzed

[參數、結果及所有場景](ZH-TW-UO-Topic-character-Part-4#uoparalyzed)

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

## 完整指令說明

---

<a name="uo-getbuffbarinfo"></a>
## UO.GetBuffBarInfo

[Українська](UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Русский](RU-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [English](EN-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Deutsch](DE-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Français](FR-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Italiano](IT-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Español](ES-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [繁體中文](ZH-TW-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [日本語](JA-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [한국어](KO-UO-Topic-buffs-effects#uogetbuffbarinfo-1)

<a name="uo-getbuffbarinfo-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetBuffBarInfo();
```

傳回目前角色的增益圖示的快照。

<a name="uo-getbuffbarinfo-參數"></a>
### 參數

沒有參數。

<a name="uo-getbuffbarinfo-傳回值"></a>
### 傳回值

格式為 type|graphic|remainingMilliseconds|文字的行數組。 remainingMilliseconds=-1 對於 Timer=uint.MaxValue；否則 max(0,Timer-Time.Ticks)。沒有字元/圖示 - 空數組。

<a name="uo-getbuffbarinfo-行為"></a>
### 行為

- 資料取自Player.BuffIcons.Values，無需向伺服器要求。值remainingMilliseconds指的是客戶端定時器，可能已經過時； -1表示無限期定時器，而不是錯誤。文字可以包含 |字符，因此預計不會只有四個簡單的單字。

<a name="uo-getbuffbarinfo-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getbuffbarinfo-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetBuffBarInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getbuffbarinfo-1顯示增益條的快照---直接腳本"></a>
#### 1。顯示增益條的快照 - 直接腳本

**參數與執行流程：**

- 每行包含type、graphic、定時器餘數和文字。

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getbuffbarinfo-2已知增益的數量---腳本函數"></a>
#### 2。已知增益的數量 - 腳本函數

**參數與執行流程：**

- 大小反映了目前客戶端圖示。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var buffs = UO.GetBuffBarInfo();
    UO.Print(Convert.ToString(ArrayLength(buffs)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getbuffbarinfo-3休息後的新鏡頭劇本課"></a>
#### 3。休息後的新鏡頭－劇本課

**參數與執行流程：**

- 新的呼叫重新讀取目前集合；舊陣列仍然是快照。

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
        var before = UO.GetBuffBarInfo();
        await Delay(1000);
        var after = UO.GetBuffBarInfo();
        UO.Print(Convert.ToString(ArrayLength(before)) + " " + Convert.ToString(ArrayLength(after)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getbuffbarinfo-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-getbuffbarinfo-uogetbuffbarinfo--uogetbuffbarinfo"></a>
#### `UO.GetBuffBarInfo()` — `UO.GetBuffBarInfo()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-0#helper-02a5ab52bd6b37e4).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](ZH-TW-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetBuffBarInfo())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetBuffBarInfo`](ZH-TW-Runtime-Helpers-3#helper-37c73cf1b3760623): `bridge.GetBuffBarInfo()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
