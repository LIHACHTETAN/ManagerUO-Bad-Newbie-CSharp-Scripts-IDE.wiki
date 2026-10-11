[Українська](API-UO-GetScriptState) · [Русский](RU-API-UO-GetScriptState) · [English](EN-API-UO-GetScriptState) · [Deutsch](DE-API-UO-GetScriptState) · [Français](FR-API-UO-GetScriptState) · [Italiano](IT-API-UO-GetScriptState) · [Español](ES-API-UO-GetScriptState) · [繁體中文](ZH-TW-API-UO-GetScriptState) · [日本語](JA-API-UO-GetScriptState) · [한국어](KO-API-UO-GetScriptState)

# UO.GetScriptState

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.GetScriptState(object? arg0);
```

透過索引讀取執行狀態。

## 參數

- `ScriptIndex` - 強制 ScriptIndex - 整數，索引從零開始，從新鮮GetScriptsList開始。對於負數或缺失索引，將傳回所描述的空/未知結果。不要傳遞主題的serial、過程名稱或從IDE啟動的ID。

## 傳回值

int - 狀態碼：0 = 否/未知，1 = 正在運行，2 = 暫停。這不是bool：明確與1或2進行比較。

## 行為

- 考虑正在运行和暂停的启动；那些已完成并收到取消请求的人不包括在内。正在運行的腳本通常會考慮自身。仅仅加载 IDE 选项卡并不被视为启动。
- 索引是啟動順序中的目前位置。啟動/停止腳本可以改變位置。不同的呼叫不會形成共同的原子快照；在下一個控制命令之前重新讀取列表。
- GetScriptsList 給出索引，GetScriptsCount 數量，GetScriptState 三態碼。不要用一個替換另一個或將任何非空結果視為 true。
- 考慮手動/調試暫停和配置的關閉暫停。 1狀態並不能保證腳本目前正在消耗CPU或接收伺服器資料。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。第一次呼叫和結果 - 直接腳本

**參數與執行流程：**

- 運行給定的C#腳本。傳遞的數字0表示索引；空括號表示沒有參數。文字 Print 僅是範例訊息。
- 考慮手動/調試暫停和配置的關閉暫停。 1狀態並不能保證腳本目前正在消耗CPU或接收伺服器資料。
- int - 狀態碼：0 = 否/未知，1 = 正在運行，2 = 暫停。這不是bool：明確與1或2進行比較。
- 強制ScriptIndex是一個整數，從新的GetScriptsList開始索引從零開始。對於負數或缺失索引，將傳回所描述的空/未知結果。不要傳遞專案的serial、流程名稱或從IDE啟動的ID。

```csharp
int state = UO.GetScriptState(0);
string text = state switch
{
    1 => "running",
    2 => "paused",
    _ => "unknown"
};
UO.Print(text);
```

### 2。在循環或條件中使用 - 腳本函數

**參數與執行流程：**

- 這是命令共享的具體範例。陣列索引從零開始；處理前請檢查長度。 UO.Wait(250)，在使用它的地方，等待250毫秒。
- 考慮手動/調試暫停和配置的關閉暫停。 1狀態並不能保證腳本目前正在消耗CPU或接收伺服器資料。
- int - 狀態碼：0 = 否/未知，1 = 正在運行，2 = 暫停。這不是bool：明確與1或2進行比較。
- 強制ScriptIndex是一個整數，從新的GetScriptsList開始索引從零開始。對於負數或缺失索引，將傳回所描述的空/未知結果。不要傳遞專案的serial、流程名稱或從IDE啟動的ID。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var paused = 0;
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptState(index) == 2))
        {
            paused += 1;
        }
    }

    UO.Print(Convert.ToString(paused));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- Main 下面是整個函數。它的參數和結果與其所呼叫的 API 指令分開解釋。
- IsScriptActive 將 1 和 2 轉換為 true，將 0 轉換為 false。 GetScriptState本身仍然回傳一個數字狀態碼。
- int - 狀態碼：0 = 否/未知，1 = 正在運行，2 = 暫停。這不是bool：明確與1或2進行比較。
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
        if (Truth(Truth(IsScriptActive(0)) == true))
        {
            UO.Print("running or paused");
        }
        else
        {
            UO.Print("not active");
        }

        return null;
    }

    dynamic IsScriptActive(dynamic index)
    {
        var state = UO.GetScriptState(index);
        return Truth(state == 1) || Truth(state == 2);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
