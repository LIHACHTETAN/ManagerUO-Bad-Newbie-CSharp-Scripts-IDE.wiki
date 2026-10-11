[Українська](API-UO-GetScriptsList) · [Русский](RU-API-UO-GetScriptsList) · [English](EN-API-UO-GetScriptsList) · [Deutsch](DE-API-UO-GetScriptsList) · [Français](FR-API-UO-GetScriptsList) · [Italiano](IT-API-UO-GetScriptsList) · [Español](ES-API-UO-GetScriptsList) · [繁體中文](ZH-TW-API-UO-GetScriptsList) · [日本語](JA-API-UO-GetScriptsList) · [한국어](KO-API-UO-GetScriptsList)

# UO.GetScriptsList

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetScriptsList();
```

傳回目前數字腳本索引。

## 參數

沒有參數。

## 傳回值

int 陣列：索引 0..N-1 或空數組。這些元素是數字，而不是名稱或文字條目。

## 行為

- 考虑正在运行和暂停的启动；那些已完成并收到取消请求的人不包括在内。正在運行的腳本通常會考慮自身。仅仅加载 IDE 选项卡并不被视为启动。
- 索引是啟動順序中的目前位置。啟動/停止腳本可以改變位置。不同的呼叫不會形成共同的原子快照；在下一個控制命令之前重新讀取列表。
- GetScriptsList 給出索引，GetScriptsCount 數量，GetScriptState 三態碼。不要用一個替換另一個或將任何非空結果視為 true。
- 沒有爭論。將每個數字傳遞給名稱、路徑或狀態的相應 getter。產生的陣列是一個單獨的快照；更改它不會控制腳本。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。第一次呼叫和結果 - 直接腳本

**參數與執行流程：**

- 運行給定的C#腳本。傳遞的數字0表示索引；空括號表示沒有參數。文字 Print 僅是範例訊息。
- 沒有爭論。將每個數字傳遞給名稱、路徑或狀態的相應 getter。產生的陣列是一個單獨的快照；更改它不會控制腳本。
- int 陣列：索引 0..N-1 或空數組。這些元素是數字，而不是名稱或文字條目。

```csharp
var indices = UO.GetScriptsList();
foreach (var index in indices)
{
    UO.Print(Convert.ToString(index) + ": " + UO.GetScriptName(index));
}
```

### 2。在循環或條件中使用 - 腳本函數

**參數與執行流程：**

- 這是命令共享的具體範例。陣列索引從零開始；處理前請檢查長度。 UO.Wait(250)，在使用它的地方，等待250毫秒。
- 沒有爭論。將每個數字傳遞給名稱、路徑或狀態的相應 getter。產生的陣列是一個單獨的快照；更改它不會控制腳本。
- int 陣列：索引 0..N-1 或空數組。這些元素是數字，而不是名稱或文字條目。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var indices = UO.GetScriptsList();
    if (Truth(ArrayLength(indices) > 0))
    {
        var firstIndex = indices[0];
        UO.Print(UO.GetScriptPath(firstIndex));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- Main 下面是整個函數。它的參數和結果與其所呼叫的 API 指令分開解釋。
- FindNamedScript 迭代目前索引並傳回顯示名稱或 -1 的第一個完全符合項目。名稱可能會重複，索引可能會稍後移動。
- int 陣列：索引 0..N-1 或空數組。這些元素是數字，而不是名稱或文字條目。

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
        var index = FindNamedScript("Mining");
        if (Truth(index >= 0))
        {
            UO.Print(Convert.ToString(index));
        }
        else
        {
            UO.Print("Name not found");
        }

        return null;
    }

    dynamic FindNamedScript(dynamic wanted)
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
