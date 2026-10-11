[Українська](API-UO-TargetByResource) · [Русский](RU-API-UO-TargetByResource) · [English](EN-API-UO-TargetByResource) · [Deutsch](DE-API-UO-TargetByResource) · [Français](FR-API-UO-TargetByResource) · [Italiano](IT-API-UO-TargetByResource) · [Español](ES-API-UO-TargetByResource) · [繁體中文](ZH-TW-API-UO-TargetByResource) · [日本語](JA-API-UO-TargetByResource) · [한국어](KO-API-UO-TargetByResource)

# UO.TargetByResource

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.TargetByResource(object? arg0, object? arg1);
```

在 graphic 搜尋項目，準備給定目標並使用找到的項目。

## 參數

- `ObjID` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。
- `Resource` — 圖形/type 要搜尋的項目，ResolveType 允許；這不是 Pascal API 中的資源欄位編號。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 在此實作中，FindType(ResolveType(Resource), -1, 0, -1, true) 搜尋項目。如果找到！ = 0，則先橋接.WaitTargetObject(ObjID)，然後橋接.UseObject(找到)。
- 未發現任何內容 - 未安裝或使用任何內容。該命令不發送單獨的資源目標資料包；範圍=0 從以下位置選擇項目 RootContainer=Player.Serial，包括庫存內容/設備； recursive=true 被傳遞給bridge，但是這個scope0分支本身使用 RootContainer.

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 在 graphic 搜尋項目，準備給定目標並使用找到的項目。

```csharp
UO.TargetByResource("self", "0x0E21");
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 在此實作中，FindType(ResolveType(Resource), -1, 0, -1, true) 搜尋項目。如果找到！ = 0，則先橋接.WaitTargetObject(ObjID)，然後橋接.UseObject(找到)。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.TargetByResource("lasttarget", "0x0E21");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 未發現任何內容 - 未安裝或使用任何內容。該命令不發送單獨的資源目標資料包；範圍=0 從以下位置選擇項目 RootContainer=Player.Serial，包括庫存內容/設備； recursive=true 被傳遞給bridge，但是這個scope0分支本身使用 RootContainer.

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
        UO.TargetByResource("self", "0x0E21");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
