[Українська](API-UO-GetContextMenu) · [Русский](RU-API-UO-GetContextMenu) · [English](EN-API-UO-GetContextMenu) · [Deutsch](DE-API-UO-GetContextMenu) · [Français](FR-API-UO-GetContextMenu) · [Italiano](IT-API-UO-GetContextMenu) · [Español](ES-API-UO-GetContextMenu) · [繁體中文](ZH-TW-API-UO-GetContextMenu) · [日本語](JA-API-UO-GetContextMenu) · [한국어](KO-API-UO-GetContextMenu)

# UO.GetContextMenu

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetContextMenu();
```

讀取目前上下文選單模型的項目字串。

## 參數

沒有參數。

## 傳回值

來自 ServerMenus.Context.GetYokoItems() 的字串陣列；如果沒有模型，則為空數組。

## 行為

- 不發送RequestContextMenu，也不等待伺服器回應。要獲得新選單，請先單獨請求並等待模型出現。 ClearContextMenu 讀取後刪除模型。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。讀取目前選單 - 直接腳本

**參數與執行流程：**

- 讀取現有模型。

```csharp
var entries = UO.GetContextMenu();
for (int i = (int)(0); i <= ArrayLength(entries)-1; i += (int)(1))
{
    UO.Print(entries[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2。請求並稍後閱讀 - 腳本函數

**參數與執行流程：**

- 500 ms - 範例暫停，不保證伺服器回應；空數組是可以接受的。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.RequestContextMenu(UO.Self());
    await Delay(500);
    var entries = UO.GetContextMenu();
    UO.Print(Convert.ToString(ArrayLength(entries)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3。清理前的快照 - 腳本類

**參數與執行流程：**

- 清除選單模型後儲存的陣列不會消失。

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
        var entries = UO.GetContextMenu();
        UO.ClearContextMenu();
        UO.Print(Convert.ToString(ArrayLength(entries)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
