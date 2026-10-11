[Українська](API-UO-GetUserCodepage) · [Русский](RU-API-UO-GetUserCodepage) · [English](EN-API-UO-GetUserCodepage) · [Deutsch](DE-API-UO-GetUserCodepage) · [Français](FR-API-UO-GetUserCodepage) · [Italiano](IT-API-UO-GetUserCodepage) · [Español](ES-API-UO-GetUserCodepage) · [繁體中文](ZH-TW-API-UO-GetUserCodepage) · [日本語](JA-API-UO-GetUserCodepage) · [한국어](KO-API-UO-GetUserCodepage)

# UO.GetUserCodepage

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.GetUserCodepage();
```

返回 Encoding.Default.CodePage 而不讀取設定檔設定。

## 參數

沒有參數。

## 傳回值

int — 目前進程的 Encoding.Default.CodePage。這是.NET 編碼，而不是選定的語音編碼UO。

## 行為

- 返回 Encoding.Default.CodePage 而不讀取設定檔設定。價值取決於環境.NET;它不能被認為是有保證的 Windows ANSI。
- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 返回 Encoding.Default.CodePage 而不讀取設定檔設定。

```csharp
UO.Print(UO.GetUserCodepage());
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 返回 Encoding.Default.CodePage 而不讀取設定檔設定。價值取決於環境.NET;它不能被認為是有保證的 Windows ANSI。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var codepage = UO.GetUserCodepage();
    if (Truth(codepage == 65001))
    {
        UO.Print("UTF-8");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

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
        var before = UO.GetUserCodepage();
        UO.Wait(500);
        var after = UO.GetUserCodepage();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
