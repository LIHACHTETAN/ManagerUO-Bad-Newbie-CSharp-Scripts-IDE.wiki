[Українська](API-UO-GetScriptName) · [Русский](RU-API-UO-GetScriptName) · [English](EN-API-UO-GetScriptName) · [Deutsch](DE-API-UO-GetScriptName) · [Français](FR-API-UO-GetScriptName) · [Italiano](IT-API-UO-GetScriptName) · [Español](ES-API-UO-GetScriptName) · [繁體中文](ZH-TW-API-UO-GetScriptName) · [日本語](JA-API-UO-GetScriptName) · [한국어](KO-API-UO-GetScriptName)

# UO.GetScriptName

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
string UO.GetScriptName(object? arg0);
```

讀取活動運行的顯示名稱。

## 參數

- `ScriptIndex` - 強制 ScriptIndex - 整數，索引從零開始，從新鮮GetScriptsList開始。對於負數或缺失索引，將傳回所描述的空/未知結果。不要傳遞主題的serial、過程名稱或從IDE啟動的ID。

## 傳回值

string：顯示名稱，如果沒有索引則為「」。現有啟動也可以將其名稱明確設定為空字串。

## 行為

- 考虑正在运行和暂停的启动；那些已完成并收到取消请求的人不包括在内。正在運行的腳本通常會考慮自身。仅仅加载 IDE 选项卡并不被视为启动。
- 索引是啟動順序中的目前位置。啟動/停止腳本可以改變位置。不同的呼叫不會形成共同的原子快照；在下一個控制命令之前重新讀取列表。
- GetScriptsList 給出索引，GetScriptsCount 數量，GetScriptState 三態碼。不要用一個替換另一個或將任何非空結果視為 true。
- ScriptIndex=0 - 目前第一次啟動，不一定呼叫腳本。 SetScriptName 更改顯示名稱而不重新命名檔案。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。第一次呼叫和結果 - 直接腳本

**參數與執行流程：**

- 運行給定的C#腳本。傳遞的數字0表示索引；空括號表示沒有參數。文字 Print 僅是範例訊息。
- ScriptIndex=0 - 目前第一次啟動，不一定呼叫腳本。 SetScriptName 更改顯示名稱而不重新命名檔案。
- string：顯示名稱，如果沒有索引則為「」。現有啟動也可以將其名稱明確設定為空字串。
- 強制ScriptIndex是一個整數，從新的GetScriptsList開始索引從零開始。對於負數或缺失索引，將傳回所描述的空/未知結果。不要傳遞專案的serial、流程名稱或從IDE啟動的ID。

```csharp
var index = 0;
var name = UO.GetScriptName(index);
UO.Print(name);
```

### 2。在循環或條件中使用 - 腳本函數

**參數與執行流程：**

- 這是命令共享的具體範例。陣列索引從零開始；處理前請檢查長度。 UO.Wait(250)，在使用它的地方，等待250毫秒。
- ScriptIndex=0 - 目前第一次啟動，不一定呼叫腳本。 SetScriptName 更改顯示名稱而不重新命名檔案。
- string：顯示名稱，如果沒有索引則為「」。現有啟動也可以將其名稱明確設定為空字串。
- 強制ScriptIndex是一個整數，從新的GetScriptsList開始索引從零開始。對於負數或缺失索引，將傳回所描述的空/未知結果。不要傳遞專案的serial、流程名稱或從IDE啟動的ID。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        var name = UO.GetScriptName(index);
        UO.Print(Convert.ToString(index) + " = " + name);
    }

    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- Main 下面是整個函數。它的參數和結果與其所呼叫的 API 指令分開解釋。
- DescribeScript 檢查狀態並將名稱與路徑連接。通話之間可以暫停； 「missing」是我們函數的值，而不是GetScriptName的結果。
- string：顯示名稱，如果沒有索引則為「」。現有啟動也可以將其名稱明確設定為空字串。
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
        UO.Print(DescribeScript(0));
        return null;
    }

    dynamic DescribeScript(dynamic index)
    {
        if (Truth(UO.GetScriptState(index) == 0))
        {
            return "missing";
        }

        return UO.GetScriptName(index) + " | " + UO.GetScriptPath(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
