[Українська](API-UO-HelpRequest) · [Русский](RU-API-UO-HelpRequest) · [English](EN-API-UO-HelpRequest) · [Deutsch](DE-API-UO-HelpRequest) · [Français](FR-API-UO-HelpRequest) · [Italiano](IT-API-UO-HelpRequest) · [Español](ES-API-UO-HelpRequest) · [繁體中文](ZH-TW-API-UO-HelpRequest) · [日本語](JA-API-UO-HelpRequest) · [한국어](KO-API-UO-HelpRequest)

# UO.HelpRequest

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.HelpRequest();
```

請求伺服器幫助選單。

## 參數

沒有參數。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteClientApiCompatibility 呼叫 HelpRequest，後者透過 Invoke 發送 GameActions.RequestHelp。菜單的內容由伺服器決定。
- 在範例中，UO.Wait僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 請求伺服器幫助選單。

```csharp
UO.HelpRequest();
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteClientApiCompatibility 呼叫 HelpRequest，後者透過 Invoke 發送 GameActions.RequestHelp。菜單的內容由伺服器決定。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsOnline()))
    {
        UO.HelpRequest();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 在範例中，UO.Wait僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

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
        if (Truth(UO.IsOnline()))
        {
            UO.HelpRequest();
            UO.Print("Help requested");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
