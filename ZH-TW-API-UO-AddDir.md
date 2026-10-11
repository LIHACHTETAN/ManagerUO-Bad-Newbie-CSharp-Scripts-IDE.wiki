[Українська](API-UO-AddDir) · [Русский](RU-API-UO-AddDir) · [English](EN-API-UO-AddDir) · [Deutsch](DE-API-UO-AddDir) · [Français](FR-API-UO-AddDir) · [Italiano](IT-API-UO-AddDir) · [Español](ES-API-UO-AddDir) · [繁體中文](ZH-TW-API-UO-AddDir) · [日本語](JA-API-UO-AddDir) · [한국어](KO-API-UO-AddDir)

# UO.AddDir

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.AddDir(object? arg0);
```

## 參數

- `directions`是保存在legacy清單中的字串。該值的含義和格式取決於使用它的兼容腳本。

## 傳回值

`void`。新增的條目並不是對變動的確認。

## 行為

- 該值被加入到目前運行時狀態的清單`AddDir`中。呼叫本身不傳遞運動資料包，不移動角色，也沒有用於讀取此列表的已記錄的公共 getter。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。將方向儲存為相容舊版的條目，而無需移動角色。 - 直接腳本

**參數與執行流程：**

- 將方向儲存為相容舊版的條目，而無需移動角色。

```csharp
UO.AddDir("E");
```

### 2。將變數中的值傳遞到舊列表AddDir。 - 腳本功能

**參數與執行流程：**

- 將變數中的值傳遞到舊列表AddDir。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var directionEntry = "north-east";
    UO.AddDir(directionEntry);
    return null;
}
```

### 3。每次呼叫都會向運行時狀態新增另一個字串條目。 - 腳本類

**參數與執行流程：**

- 每次呼叫都會向運行時狀態新增另一個字串條目。
- 輔助程序也不發送運動命令。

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
        AddLegacyDirection("W");
        return null;
    }

    void AddLegacyDirection(dynamic entry)
    {
        UO.AddDir(entry);
    }
}
```
