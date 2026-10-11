[Українська](API-UO-GetScriptPath) · [Русский](RU-API-UO-GetScriptPath) · [English](EN-API-UO-GetScriptPath) · [Deutsch](DE-API-UO-GetScriptPath) · [Français](FR-API-UO-GetScriptPath) · [Italiano](IT-API-UO-GetScriptPath) · [Español](ES-API-UO-GetScriptPath) · [繁體中文](ZH-TW-API-UO-GetScriptPath) · [日本語](JA-API-UO-GetScriptPath) · [한국어](KO-API-UO-GetScriptPath)

# UO.GetScriptPath

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
string UO.GetScriptPath(object? arg0);
```

讀取活動啟動來源檔案路徑。

## 參數

- `ScriptIndex` - 強制 ScriptIndex - 整數，索引從零開始，從新鮮GetScriptsList開始。對於負數或缺失索引，將傳回所描述的空/未知結果。不要傳遞主題的serial、過程名稱或從IDE啟動的ID。

## 傳回值

string：來源檔案的儲存路徑，如果沒有索引則為「」。運行檔案時，這通常是完整路徑；命令或來源在記憶體中可能沒有常規檔案。

## 行為

- 考虑正在运行和暂停的启动；那些已完成并收到取消请求的人不包括在内。正在運行的腳本通常會考慮自身。仅仅加载 IDE 选项卡并不被视为启动。
- 索引是啟動順序中的目前位置。啟動/停止腳本可以改變位置。不同的呼叫不會形成共同的原子快照；在下一個控制命令之前重新讀取列表。
- GetScriptsList 給出索引，GetScriptsCount 數量，GetScriptState 三態碼。不要用一個替換另一個或將任何非空結果視為 true。
- ScriptIndex=0 選擇第一個目前運行。結果顯示其來源；該命令不會開啟、儲存或執行該檔案。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。第一次呼叫和結果 - 直接腳本

**參數與執行流程：**

- 運行給定的C#腳本。傳遞的數字0表示索引；空括號表示沒有參數。文字 Print 僅是範例訊息。
- ScriptIndex=0 選擇第一個目前運行。結果顯示其來源；該命令不會開啟、儲存或執行該檔案。
- string：來源檔案的儲存路徑，如果沒有索引則為「」。運行檔案時，這通常是完整路徑；命令或來源在記憶體中可能沒有常規檔案。
- 強制ScriptIndex是一個整數，從新的GetScriptsList開始索引從零開始。對於負數或缺失索引，將傳回所描述的空/未知結果。不要傳遞專案的serial、流程名稱或從IDE啟動的ID。

```csharp
var index = 0;
var path = UO.GetScriptPath(index);
if (Truth(path!=""))
{
    UO.Print(path);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。在循環或條件中使用 - 腳本函數

**參數與執行流程：**

- 這是命令共享的具體範例。陣列索引從零開始；處理前請檢查長度。 UO.Wait(250)，在使用它的地方，等待250毫秒。
- ScriptIndex=0 選擇第一個目前運行。結果顯示其來源；該命令不會開啟、儲存或執行該檔案。
- string：來源檔案的儲存路徑，如果沒有索引則為「」。運行檔案時，這通常是完整路徑；命令或來源在記憶體中可能沒有常規檔案。
- 強制ScriptIndex是一個整數，從新的GetScriptsList開始索引從零開始。對於負數或缺失索引，將傳回所描述的空/未知結果。不要傳遞專案的serial、流程名稱或從IDE啟動的ID。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        UO.Print(UO.GetScriptName(index) + " -> " + UO.GetScriptPath(index));
    }

    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- Main 下面是整個函數。它的參數和結果與其所呼叫的 API 指令分開解釋。
- 僅當路徑為空時，ReadScriptPath 才會替換後備參數。這是一個單獨的函數，而不是新的 GetScriptPath 重載。
- string：來源檔案的儲存路徑，如果沒有索引則為「」。運行檔案時，這通常是完整路徑；命令或來源在記憶體中可能沒有常規檔案。
- 強制ScriptIndex是一個整數，從新的GetScriptsList開始索引從零開始。對於負數或缺失索引，將傳回所描述的空/未知結果。不要傳遞專案的serial、流程名稱或從IDE啟動的ID。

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
        UO.Print(ReadScriptPath(0, "path unavailable"));
        return null;
    }

    dynamic ReadScriptPath(dynamic index, dynamic fallback)
    {
        var path = UO.GetScriptPath(index);
        if (Truth(path == ""))
        {
            return fallback;
        }

        return path;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
