[Українська](API-UO-StartScript) · [Русский](RU-API-UO-StartScript) · [English](EN-API-UO-StartScript) · [Deutsch](DE-API-UO-StartScript) · [Français](FR-API-UO-StartScript) · [Italiano](IT-API-UO-StartScript) · [Español](ES-API-UO-StartScript) · [繁體中文](ZH-TW-API-UO-StartScript) · [日本語](JA-API-UO-StartScript) · [한국어](KO-API-UO-StartScript)

# UO.StartScript

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.StartScript(object? arg0);
```

## 參數

## 傳回值

int：自接受運行以來的活動運行數； 65535 (0xFFFF) ​​= 啟動錯誤。這不是新腳本的索引，也不是 bool，也不是完成的結果。

## 行為

- 考虑正在运行和暂停的启动；那些已完成并收到取消请求的人不包括在内。正在運行的腳本通常會考慮自身。仅仅加载 IDE 选项卡并不被视为启动。
- 索引是啟動順序中的目前位置。啟動/停止腳本可以改變位置。不同的呼叫不會形成共同的原子快照；在下一個控制命令之前重新讀取列表。
- GetScriptsList 給出索引，GetScriptsCount 數量，GetScriptState 三態碼。不要用一個替換另一個或將任何非空結果視為 true。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。第一次呼叫和結果 - 直接腳本

**參數與執行流程：**

- 運行給定的C#腳本。傳遞的數字0表示索引；空括號表示沒有參數。文字 Print 僅是範例訊息。
- 在範例之前，需要單獨建立指定的Worker.csx檔案。無效/不可存取的路徑、不適當的 Main、禁用的 C# 或並行運行停用將導致失敗。如果先前的運行仍然停止，則可以延遲重試；接受開始並不意味著完成。在讀取傳回的數量之前，可能會完成一個簡短的腳本。
- int：自接受運行以來的活動運行數； 65535 (0xFFFF) ​​= 啟動錯誤。這不是新腳本的索引，也不是 bool，也不是完成的結果。
- 強制 ScriptPath 是一個字串。相對路徑從該客戶端的AutoLoad資料夾開始；絕對路徑是可以接受的。用引號將有空格的路徑括起來。您需要帶有頂級程式碼的 .csx 或帶有受支援入口點 C# 的常規 .cs/.csproj。

```csharp
var count = UO.StartScript("Scripts/Worker.csx");
if (Truth(count==65535))
{
    UO.Print("launch failed");
}
else
{
    UO.Print("Active executions: " + Convert.ToString(count));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。在循環或條件中使用 - 腳本函數

**參數與執行流程：**

- 這是命令共享的具體範例。陣列索引從零開始；處理前請檢查長度。 UO.Wait(250)，在使用它的地方，等待250毫秒。
- 在範例之前，需要單獨建立指定的Worker.csx檔案。無效/不可存取的路徑、不適當的 Main、禁用的 C# 或並行運行停用將導致失敗。如果先前的運行仍然停止，則可以延遲重試；接受開始並不意味著完成。在讀取傳回的數量之前，可能會完成一個簡短的腳本。
- int：自接受運行以來的活動運行數； 65535 (0xFFFF) ​​= 啟動錯誤。這不是新腳本的索引，也不是 bool，也不是完成的結果。
- 強制 ScriptPath 是一個字串。相對路徑從該客戶端的AutoLoad資料夾開始；絕對路徑是可以接受的。用引號將有空格的路徑括起來。您需要帶有頂級程式碼的 .csx 或帶有受支援入口點 C# 的常規 .cs/.csproj。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.StartScript("Scripts/My Worker.csx");
    if (Truth(count != 65535))
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            UO.Print(Convert.ToString(index) + ": " + UO.GetScriptPath(index));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- Main 下面是整個函數。它的參數和結果與其所呼叫的 API 指令分開解釋。
- TryStartCSharp 將結果與65535 進行比較並傳回 true/false。它不會等待完成，也不會將數量轉換為索引。
- int：自接受運行以來的活動運行數； 65535 (0xFFFF) ​​= 啟動錯誤。這不是新腳本的索引，也不是 bool，也不是完成的結果。
- 強制 ScriptPath 是一個字串。相對路徑從該客戶端的AutoLoad資料夾開始；絕對路徑是可以接受的。用引號將有空格的路徑括起來。您需要帶有頂級程式碼的 .csx 或帶有受支援入口點 C# 的常規 .cs/.csproj。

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
        if (Truth(TryStartCSharp("Scripts/Worker.csx")))
        {
            UO.Print("launch accepted");
        }
        else
        {
            UO.Print("check file, Main and execution settings");
        }

        return null;
    }

    dynamic TryStartCSharp(dynamic fileName)
    {
        var count = UO.StartScript(fileName);
        return Truth(count != 65535);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
