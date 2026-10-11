[Українська](API-UO-CloseHandle) · [Русский](RU-API-UO-CloseHandle) · [English](EN-API-UO-CloseHandle) · [Deutsch](DE-API-UO-CloseHandle) · [Français](FR-API-UO-CloseHandle) · [Italiano](IT-API-UO-CloseHandle) · [Español](ES-API-UO-CloseHandle) · [繁體中文](ZH-TW-API-UO-CloseHandle) · [日本語](JA-API-UO-CloseHandle) · [한국어](KO-API-UO-CloseHandle)

# UO.CloseHandle

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.CloseHandle();
```

透過 Client.Game.Exit 請求當前客戶端應用程式退出。

## 參數

沒有參數。

## 傳回值

void - 無回傳值。

## 行為

- CloseUO 被送到同一個橋接器。 CloseHandle。 exit是在遊戲執行緒上執行的；如果缺少 Client.Game，則不會執行任何操作。該命令不是關閉單獨的命令。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。終止客戶端 - 直接腳本

**參數與執行流程：**

- 該呼叫請求終止客戶端應用程式。

```csharp
UO.CloseHandle();
```

### 2。明確終止條件 - 腳本函數

**參數與執行流程：**

- 此範例顯示了受控條件；值 0 使客戶端保持開啟狀態。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完成程式-腳本類

**參數與執行流程：**

- 完全聲明的幫助程序允許明確退出啟用。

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
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseHandle();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
