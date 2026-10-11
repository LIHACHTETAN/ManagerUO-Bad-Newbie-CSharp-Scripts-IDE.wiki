[Українська](API-UO-ReqVirtuesGump) · [Русский](RU-API-UO-ReqVirtuesGump) · [English](EN-API-UO-ReqVirtuesGump) · [Deutsch](DE-API-UO-ReqVirtuesGump) · [Français](FR-API-UO-ReqVirtuesGump) · [Italiano](IT-API-UO-ReqVirtuesGump) · [Español](ES-API-UO-ReqVirtuesGump) · [繁體中文](ZH-TW-API-UO-ReqVirtuesGump) · [日本語](JA-API-UO-ReqVirtuesGump) · [한국어](KO-API-UO-ReqVirtuesGump)

# UO.ReqVirtuesGump

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.ReqVirtuesGump();
```

請求角色的美德視窗。

## 參數

沒有參數。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- RequestVirtuesGump，若有玩家，則用gumpID=0x1CD，按鈕=1和serial字元呼叫ReplyGump。沒有玩家就沒有請求。
- 在範例中，UO.Wait僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 請求角色的美德視窗。

```csharp
UO.ReqVirtuesGump();
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- RequestVirtuesGump，若有玩家，則用gumpID=0x1CD，按鈕=1和serial字元呼叫ReplyGump。沒有玩家就沒有請求。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Self() != 0))
    {
        UO.ReqVirtuesGump();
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
        UO.ReqVirtuesGump();
        UO.Wait(500);
        UO.Print(UO.GetGumpsCount());
        return null;
    }
}
```
