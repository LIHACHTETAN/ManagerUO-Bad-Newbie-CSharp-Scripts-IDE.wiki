[Українська](API-UO-RemoveUserStatic) · [Русский](RU-API-UO-RemoveUserStatic) · [English](EN-API-UO-RemoveUserStatic) · [Deutsch](DE-API-UO-RemoveUserStatic) · [Français](FR-API-UO-RemoveUserStatic) · [Italiano](IT-API-UO-RemoveUserStatic) · [Español](ES-API-UO-RemoveUserStatic) · [繁體中文](ZH-TW-API-UO-RemoveUserStatic) · [日本語](JA-API-UO-RemoveUserStatic) · [한국어](KO-API-UO-RemoveUserStatic)

# UO.RemoveUserStatic

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.RemoveUserStatic(object? arg0);
```

刪除ID處的用戶靜態記錄。

## 參數

- `ID` - int ID，回AddUserStatic；不是graphic/type。

## 傳回值

數字標誌 int：1 - 記錄已刪除，0 - ID 遺失。

## 行為

- 第一個狀態。 UserStatics。刪除；僅當刪除成功時，才會呼叫bridge.RemoveUserStatic(id)。刪除不適用於標準靜態地圖檔。
- 本機自訂幾何體將從目前狀態中刪除。伺服器物品和其他ID物品不會改變。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 刪除ID處的用戶靜態記錄。

```csharp
UO.Print(UO.RemoveUserStatic(1));
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 第一個狀態。 UserStatics。刪除；僅當刪除成功時，才會呼叫bridge.RemoveUserStatic(id)。刪除不適用於標準靜態地圖檔。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.RemoveUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 本機自訂幾何體將從目前狀態中刪除。伺服器物品和其他ID物品不會改變。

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
            var id = records[0][0];
            UO.Print(UO.RemoveUserStatic(id));
            UO.Print(UO.UserStaticExists(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
