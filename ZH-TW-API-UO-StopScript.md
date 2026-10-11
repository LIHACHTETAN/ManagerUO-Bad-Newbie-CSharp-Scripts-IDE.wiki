[Українська](API-UO-StopScript) · [Русский](RU-API-UO-StopScript) · [English](EN-API-UO-StopScript) · [Deutsch](DE-API-UO-StopScript) · [Français](FR-API-UO-StopScript) · [Italiano](IT-API-UO-StopScript) · [Español](ES-API-UO-StopScript) · [繁體中文](ZH-TW-API-UO-StopScript) · [日本語](JA-API-UO-StopScript) · [한국어](KO-API-UO-StopScript)

# UO.StopScript

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.StopScript(object? arg0);
```

請求取消一項活動啟動，包括一項已暫停的啟動。當需要完成此運行而不是稍後繼續運行時使用。

## 參數

- `ScriptIndex` - 必需的 ScriptIndex — 目前啟動指數： 0 表示第一個，然後 1, 2……透過獲取它 GetScriptsList;它不是 serial，檔名而不是結果 StartScript。負數/缺失索引不會改變任何東西。

## 傳回值

void - 無回傳值。不要將呼叫與 true/1 進行比較。透過單獨讀取GetScriptState檢查情況；這樣讀取的結果是0（無開始）、1（運行）、2（暫停）。

## 行為

- 僅適用於目前會話的運行。未執行的開啟選項卡不是主動啟動。停止不會刪除原始檔案或斷開與伺服器的連線。
- 指數是動態的：在另一次運行完成後，頭寸可能會改變。多個API呼叫不是原子操作。這些範例是為了避免對清單進行並行變更而設計的；在操作之前再次尋找所需的運行，並且不通過UO.Wait儲存索引。
- 取消是合作的：等待暫停並由引擎檢查；已發送到伺服器的操作不會被取消。取消的啟動會立即從活動清單中刪除，但資源釋放可能仍會持續。不要根據前一個索引檢查完成情況：它下面可能已經有另一個運行。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。停止一個過程 - 直接腳本

**參數與執行流程：**

- MineOre — 啟動名稱。 -1不轉移到StopScript。停止後，已儲存的索引將不再使用。
- 指數是動態的：在另一次運行完成後，頭寸可能會改變。多個API呼叫不是原子操作。這些範例是為了避免對清單進行並行變更而設計的；在操作之前再次尋找所需的運行，並且不通過UO.Wait儲存索引。

```csharp
var index = FindNamedRun("MineOre");
if (Truth(index >= 0))
{
    UO.StopScript(index);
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

### 2。停止暫停的啟動 - 腳本函數

**參數與執行流程：**

- 代碼2選擇暫停運行。 StopScript 結束它而不是取消暫停；其他任務繼續進行。
- 指數是動態的：在另一次運行完成後，頭寸可能會改變。多個API呼叫不是原子操作。這些範例是為了避免對清單進行並行變更而設計的；在操作之前再次尋找所需的運行，並且不通過UO.Wait儲存索引。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var index = FindNamedRun("MineOre");
    if (Truth(index >= 0))
    {
        if (Truth(UO.GetScriptState(index) == 2))
        {
            UO.StopScript(index);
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

### 3。停止從特定檔案執行 - 腳本類

**參數與執行流程：**

- 絕對路徑選擇檔案的第一個活動運行。這並不是刪除檔案或停止該檔案中的所有過程。
- 指數是動態的：在另一次運行完成後，頭寸可能會改變。多個API呼叫不是原子操作。這些範例是為了避免對清單進行並行變更而設計的；在操作之前再次尋找所需的運行，並且不通過UO.Wait儲存索引。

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
        var wantedPath = "D:/Game/AutoLoad/Scripts/Worker.csx";
        var index = FindFileRun(wantedPath);
        if (Truth(index >= 0))
        {
            UO.StopScript(index);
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
