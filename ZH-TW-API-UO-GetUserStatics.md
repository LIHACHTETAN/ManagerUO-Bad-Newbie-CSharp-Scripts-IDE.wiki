[Українська](API-UO-GetUserStatics) · [Русский](RU-API-UO-GetUserStatics) · [English](EN-API-UO-GetUserStatics) · [Deutsch](DE-API-UO-GetUserStatics) · [Français](FR-API-UO-GetUserStatics) · [Italiano](IT-API-UO-GetUserStatics) · [Español](ES-API-UO-GetUserStatics) · [繁體中文](ZH-TW-API-UO-GetUserStatics) · [日本語](JA-API-UO-GetUserStatics) · [한국어](KO-API-UO-GetUserStatics)

# UO.GetUserStatics

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetUserStatics();
```

讀取狀態。 UserStatics。

## 參數

沒有參數。

## 傳回值

字串陣列 [id, serializedText]，依 id 排序。每個id為int，serializedText - string；空字典給出空數組。

## 行為

- 讀取狀態。 UserStatics。幾何符號儲存為「graphic|x|y|z|hue|map」；較舊的文字條目 AddUserStatic 可能有不同的格式。這些是本機使用者條目，並非所有靜態地圖。
- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 讀取狀態。 UserStatics。

```csharp
var records = UO.GetUserStatics();
UO.Print(UO.GetArrayLength(records));
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 讀取狀態。 UserStatics。幾何符號儲存為「graphic|x|y|z|hue|map」；較舊的文字條目 AddUserStatic 可能有不同的格式。這些是本機使用者條目，並非所有靜態地圖。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var records = UO.GetUserStatics();
    if (Truth(UO.GetArrayLength(records) > 0))
    {
        UO.Print(records[0][0]);
        UO.Print(records[0][1]);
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
        var before = UO.GetUserStatics();
        UO.Wait(500);
        var after = UO.GetUserStatics();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
