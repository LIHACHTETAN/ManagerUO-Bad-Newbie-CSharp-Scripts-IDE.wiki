[Українська](API-UO-PauseResumeScript) · [Русский](RU-API-UO-PauseResumeScript) · [English](EN-API-UO-PauseResumeScript) · [Deutsch](DE-API-UO-PauseResumeScript) · [Français](FR-API-UO-PauseResumeScript) · [Italiano](IT-API-UO-PauseResumeScript) · [Español](ES-API-UO-PauseResumeScript) · [繁體中文](ZH-TW-API-UO-PauseResumeScript) · [日本語](JA-API-UO-PauseResumeScript) · [한국어](KO-API-UO-PauseResumeScript)

# UO.PauseResumeScript

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.PauseResumeScript(object? scriptIndex);
```

手動暫停一項活動運行。用於暫時停止採礦或其他過程，而不丟失當前進度。

## 參數

- `scriptIndex` - 必需的 ScriptIndex — 目前啟動指數： 0 表示第一個，然後 1, 2……透過獲取它 GetScriptsList;它不是 serial，檔名而不是結果 StartScript。負數/缺失索引不會改變任何東西。

## 傳回值

void - 無回傳值。不要將呼叫與 true/1 進行比較。透過單獨讀取GetScriptState檢查情況；這樣讀取的結果是0（無開始）、1（運行）、2（暫停）。

## 行為

- 僅適用於目前會話的運行。未執行的開啟選項卡不是主動啟動。停止不會刪除原始檔案或斷開與伺服器的連線。
- 指數是動態的：在另一次運行完成後，頭寸可能會改變。多個API呼叫不是原子操作。這些範例是為了避免對清單進行並行變更而設計的；在操作之前再次尋找所需的運行，並且不通過UO.Wait儲存索引。
- 這是一個開關，而不是“始終繼續”命令。手動和自動暫停是獨立的：切換到手動不會消除連線中斷暫停。代碼2沒有解釋暫停的原因。如果你以這種方式停止自己的啟動，它將無法進行下一次呼叫來繼續它；從 IDE/manager 或其他腳本恢復。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

```csharp
for (int index = 0; index < UO.GetScriptsCount(); index++)
    if (UO.GetScriptName(index) == "Worker")
    { UO.PauseResumeScript(index); break; }
```

### 1。按名稱切換暫停 - 直接腳本

**參數與執行流程：**

- MineOre 是已運行過程的顯示名稱範例。 FindNamedRun 傳回第一個符合的索引或-1。從另一個控制器呼叫；再次呼叫會將手動暫停變更回來。
- 指數是動態的：在另一次運行完成後，頭寸可能會改變。多個API呼叫不是原子操作。這些範例是為了避免對清單進行並行變更而設計的；在操作之前再次尋找所需的運行，並且不通過UO.Wait儲存索引。

```csharp
var index = FindNamedRun("MineOre");
if (Truth(index >= 0))
{
    UO.PauseResumeScript(index);
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }
    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。暫停正在運行的啟動 - 腳本函數

**參數與執行流程：**

- Check == 1 將操作限制為正在執行的觸發器。值2不用作「清除手動暫停」指示，因為它可能指示沒有通訊。
- 指數是動態的：在另一次運行完成後，頭寸可能會改變。多個API呼叫不是原子操作。這些範例是為了避免對清單進行並行變更而設計的；在操作之前再次尋找所需的運行，並且不通過UO.Wait儲存索引。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var index = FindNamedRun("MineOre");
    if (Truth(index >= 0))
    {
        if (Truth(UO.GetScriptState(index) == 1))
        {
            UO.PauseResumeScript(index);
        }
    }

    return null;
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }

    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。選擇按檔案運行-腳本類

**參數與執行流程：**

- 將絕對路徑替換為您的路徑。 FindFileRun 以不區分大小寫的方式比較路徑並返回該檔案的第一次運行；可以在一個檔案中執行多個過程。
- 指數是動態的：在另一次運行完成後，頭寸可能會改變。多個API呼叫不是原子操作。這些範例是為了避免對清單進行並行變更而設計的；在操作之前再次尋找所需的運行，並且不通過UO.Wait儲存索引。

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
        var wantedPath = "D:/Game/AutoLoad/Scripts/Worker.csx";
        var index = FindFileRun(wantedPath);
        if (Truth(index >= 0))
        {
            UO.PauseResumeScript(index);
        }

        return null;
    }

    dynamic FindFileRun(dynamic wantedPath)
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            if (Truth(Convert.ToString(ReplaceText(UO.GetScriptPath(index), Chr(92), "/")) == Convert.ToString(ReplaceText(wantedPath, Chr(92), "/"))))
            {
                return index;
            }
        }

        return -1;
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReplaceText(object? value, object? oldValue, object? newValue) => (Convert.ToString(value) ?? "").Replace(Convert.ToString(oldValue) ?? "", Convert.ToString(newValue) ?? "");
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

### `UO.PauseResumeScript(scriptIndex)` — `UO.PauseResumeScript(Any)`

**參數:** `scriptIndex` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-E#helper-ee0180e0a4ce62fc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PauseResumeScript`](ZH-TW-Runtime-Helpers-E#helper-eb45b6d1694177c2): `bridge.PauseResumeScript(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "pauseresumescript": bridge.PauseResumeScript(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
