[Українська](API-UO-SetScriptName) · [Русский](RU-API-UO-SetScriptName) · [English](EN-API-UO-SetScriptName) · [Deutsch](DE-API-UO-SetScriptName) · [Français](FR-API-UO-SetScriptName) · [Italiano](IT-API-UO-SetScriptName) · [Español](ES-API-UO-SetScriptName) · [繁體中文](ZH-TW-API-UO-SetScriptName) · [日本語](JA-API-UO-SetScriptName) · [한국어](KO-API-UO-SetScriptName)

# UO.SetScriptName

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SetScriptName(object? arg0, object? arg1);
```

變更一項活動運行的顯示名稱。幫助區分清單中和通過GetScriptName正在運行的任務。

## 參數

- `ScriptIndex` - 必需的 ScriptIndex — 目前啟動指數： 0 表示第一個，然後 1, 2……透過獲取它 GetScriptsList;它不是 serial，檔名而不是結果 StartScript。負數/缺失索引不會改變任何東西。
- `Value` - 必需值 - 新名稱，轉換為字串。允許有空格；空字串也是可以接受的。這是當前運行的簽名，而不是來源中文件或過程的新名稱。

## 傳回值

void - 無回傳值。不要將呼叫與 true/1 進行比較。透過單獨讀取GetScriptState檢查情況；這樣讀取的結果是0（無開始）、1（運行）、2（暫停）。

## 行為

- 僅適用於目前會話的運行。未執行的開啟選項卡不是主動啟動。停止不會刪除原始檔案或斷開與伺服器的連線。
- 指數是動態的：在另一次運行完成後，頭寸可能會改變。多個API呼叫不是原子操作。這些範例是為了避免對清單進行並行變更而設計的；在操作之前再次尋找所需的運行，並且不通過UO.Wait儲存索引。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。給任務一個清晰的名字－直接腳本

**參數與執行流程：**

- 在活躍運行中搜尋MineOre，挖礦是新的簽名。引號內的名稱是使用者建立的並且可以替換。
- 指數是動態的：在另一次運行完成後，頭寸可能會改變。多個API呼叫不是原子操作。這些範例是為了避免對清單進行並行變更而設計的；在操作之前再次尋找所需的運行，並且不通過UO.Wait儲存索引。

```csharp
var index = FindNamedRun("MineOre");
if (Truth(index >= 0))
{
    UO.SetScriptName(index, "Mining");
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

### 2。區分不同檔案中的任務—腳本函數

**參數與執行流程：**

- 將 wantedPath 替換為您的絕對路徑。該檔案第一次主動啟動的簽章發生變化，但磁碟上的檔案仍保留在同一位置。
- 指數是動態的：在另一次運行完成後，頭寸可能會改變。多個API呼叫不是原子操作。這些範例是為了避免對清單進行並行變更而設計的；在操作之前再次尋找所需的運行，並且不通過UO.Wait儲存索引。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedPath = "D:/Game/AutoLoad/Scripts/Worker.csx";
    var index = FindFileRun(wantedPath);
    if (Truth(index >= 0))
    {
        UO.SetScriptName(index, "Worker A");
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
```

### 3。將狀態新增至簽名 - 腳本類

**參數與執行流程：**

- GetScriptState = 2 將暫停的文字加入名稱中。這是一次性簽名：繼續後不會自動更新，本身不控制暫停。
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
        var index = FindNamedRun("Mining");
        if (Truth(index >= 0))
        {
            var newName = "Mining";
            if (Truth(UO.GetScriptState(index) == 2))
            {
                newName = "Mining (paused)";
            }

            UO.SetScriptName(index, newName);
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
}
```
