[Українська](API-UO-AddObject) · [Русский](RU-API-UO-AddObject) · [English](EN-API-UO-AddObject) · [Deutsch](DE-API-UO-AddObject) · [Français](FR-API-UO-AddObject) · [Italiano](IT-API-UO-AddObject) · [Español](ES-API-UO-AddObject) · [繁體中文](ZH-TW-API-UO-AddObject) · [日本語](JA-API-UO-AddObject) · [한국어](KO-API-UO-AddObject)

# UO.AddObject

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.AddObject(object? arg0);
void UO.AddObject(object? arg0, object? arg1);
```

儲存命名的 serial 物件以供腳本稍後使用。雙參數形式立即指定物件；單參數觸發遊標對物件的選擇。

## 參數

- `name` 是一個非空名稱，物件在運行時可用。
- `objectRawId` - serial 或已儲存的物件名稱。單參數重載不接受此參數，而是請求選擇一個物件。

## 傳回值

`void`。透過按名稱讀取物件來檢查已儲存的綁定；該呼叫不會傳回 serial。

## 行為

- 給定兩個參數，運行時解析 `objectRawId` 並將 serial 儲存在 `name` 下。透過一個參數，客戶端請求物件選擇：選擇項目或mobile，但不選擇卡片單元格。選擇前，先刪除先前的同名綁定；取消/遺失遊標不會恢復它。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。以方便的名稱保存已知項目的serial。 - 直接腳本

**參數與執行流程：**

- 以方便的名稱保存已知項目的serial。

```csharp
UO.AddObject("supplyBox", "0x40012345");
```

### 2。請求用遊標選擇一個項目或mobile並將其命名為目標。 - 腳本功能

**參數與執行流程：**

- 請求用遊標選擇一個項目或mobile並將其命名為目標。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("target");
    return null;
}
```

### 3。再次儲存名稱會將綁定替換為新的 serial。 - 腳本類

**參數與執行流程：**

- 再次儲存名稱會將綁定替換為新的 serial。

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
        var selectedSerial = "0x40012345";
        UO.AddObject("supplyBox", selectedSerial);
        return null;
    }
}
```
