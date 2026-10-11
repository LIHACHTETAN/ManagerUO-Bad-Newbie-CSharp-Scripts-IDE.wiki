[Українська](API-UO-DeleteObject) · [Русский](RU-API-UO-DeleteObject) · [English](EN-API-UO-DeleteObject) · [Deutsch](DE-API-UO-DeleteObject) · [Français](FR-API-UO-DeleteObject) · [Italiano](IT-API-UO-DeleteObject) · [Español](ES-API-UO-DeleteObject) · [繁體中文](ZH-TW-API-UO-DeleteObject) · [日本語](JA-API-UO-DeleteObject) · [한국어](KO-API-UO-DeleteObject)

# UO.DeleteObject

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.DeleteObject(object? arg0);
```

從運行時表中刪除儲存的物件名稱。

## 參數

- `name` - string 物件表中的名稱；僅刪除此條目。

## 傳回值

void - 無回傳值。

## 行為

- 當找到名稱時，刪除該條目並列印確認訊息；如果沒有名稱，則會列印未找到的訊息。伺服器物件及其內容不會被刪除。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。刪除已建立的名稱 - 直接腳本

**參數與執行流程：**

- 僅刪除與角色serial的臨時連線。

```csharp
UO.AddObject("temporary",UO.Self());
UO.DeleteObject("temporary");
```

### 2。缺少名稱 - 腳本函數

**參數與執行流程：**

- 缺少名稱會導致出現診斷訊息。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DeleteObject("missing-example-name");
    return null;
}
```

### 3。將名稱儲存在變數 - 腳本類別中

**參數與執行流程：**

- string 變數指定要刪除的確切條目。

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
        var name = "temporary";
        UO.AddObject(name, UO.Self());
        UO.DeleteObject(name);
        return null;
    }
}
```
