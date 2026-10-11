[Українська](API-UO-UserStaticExists) · [Русский](RU-API-UO-UserStaticExists) · [English](EN-API-UO-UserStaticExists) · [Deutsch](DE-API-UO-UserStaticExists) · [Français](FR-API-UO-UserStaticExists) · [Italiano](IT-API-UO-UserStaticExists) · [Español](ES-API-UO-UserStaticExists) · [繁體中文](ZH-TW-API-UO-UserStaticExists) · [日本語](JA-API-UO-UserStaticExists) · [한국어](KO-API-UO-UserStaticExists)

# UO.UserStaticExists

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.UserStaticExists(object? arg0);
```

檢查使用者靜態記錄中是否存在ID。

## 參數

- `id` — int ID AddUserStatic；不是graphic/type，也不是serial。

## 傳回值

數字標誌int：1 - 鑰匙處於狀態。 UserStatics、0 - 缺席。

## 行為

- 運行時字典中僅檢查ContainsKey。不檢查地圖上物件的可見性、橋物件的成功創建以及伺服器世界。
- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 檢查使用者靜態記錄中是否存在ID。

```csharp
UO.Print(UO.UserStaticExists(1));
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 運行時字典中僅檢查ContainsKey。不檢查地圖上物件的可見性、橋物件的成功創建以及伺服器世界。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.UserStaticExists(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
