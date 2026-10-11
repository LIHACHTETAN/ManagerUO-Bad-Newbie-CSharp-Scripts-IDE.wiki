[Українська](API-UO-GetScriptsCount) · [Русский](RU-API-UO-GetScriptsCount) · [English](EN-API-UO-GetScriptsCount) · [Deutsch](DE-API-UO-GetScriptsCount) · [Français](FR-API-UO-GetScriptsCount) · [Italiano](IT-API-UO-GetScriptsCount) · [Español](ES-API-UO-GetScriptsCount) · [繁體中文](ZH-TW-API-UO-GetScriptsCount) · [日本語](JA-API-UO-GetScriptsCount) · [한국어](KO-API-UO-GetScriptsCount)

# UO.GetScriptsCount

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.GetScriptsCount();
```

計算此客戶端中的活動運行。

## 參數

沒有參數。

## 傳回值

int >= 0：活動運行的數量，包括暫停的運行。這是一個數量，而不是 bool 或腳本索引。

## 行為

- 考虑正在运行和暂停的启动；那些已完成并收到取消请求的人不包括在内。正在運行的腳本通常會考慮自身。仅仅加载 IDE 选项卡并不被视为启动。
- 索引是啟動順序中的目前位置。啟動/停止腳本可以改變位置。不同的呼叫不會形成共同的原子快照；在下一個控制命令之前重新讀取列表。
- GetScriptsList 給出索引，GetScriptsCount 數量，GetScriptState 三態碼。不要用一個替換另一個或將任何非空結果視為 true。
- 沒有爭論。計數不會對清單進行排序，也不會更改運行的狀態。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。第一次呼叫和結果 - 直接腳本

**參數與執行流程：**

- 運行給定的C#腳本。傳遞的數字0表示索引；空括號表示沒有參數。文字 Print 僅是範例訊息。
- 沒有爭論。計數不會對清單進行排序，也不會更改運行的狀態。
- int >= 0：活動運行的數量，包括暫停的運行。這是一個數量，而不是 bool 或腳本索引。

```csharp
var count = UO.GetScriptsCount();
UO.Print(Convert.ToString(count));
```

### 2。在循環或條件中使用 - 腳本函數

**參數與執行流程：**

- 這是命令共享的具體範例。陣列索引從零開始；處理前請檢查長度。 UO.Wait(250)，在使用它的地方，等待250毫秒。
- 沒有爭論。計數不會對清單進行排序，也不會更改運行的狀態。
- int >= 0：活動運行的數量，包括暫停的運行。這是一個數量，而不是 bool 或腳本索引。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetScriptsCount();
    await Delay(250);
    var after = UO.GetScriptsCount();
    UO.Print(Convert.ToString(after - before));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- Main 下面是整個函數。它的參數和結果與其所呼叫的 API 指令分開解釋。
- HasOtherScripts 與1 比較計數：呼叫腳本通常佔用一個條目。與 GetScriptsCount 不同，輔助函數傳回 true/false。
- int >= 0：活動運行的數量，包括暫停的運行。這是一個數量，而不是 bool 或腳本索引。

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
        if (Truth(HasOtherScripts()))
        {
            UO.Print("Other executions are active");
        }
        else
        {
            UO.Print("No other active executions");
        }

        return null;
    }

    dynamic HasOtherScripts()
    {
        var count = UO.GetScriptsCount();
        return count > 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
