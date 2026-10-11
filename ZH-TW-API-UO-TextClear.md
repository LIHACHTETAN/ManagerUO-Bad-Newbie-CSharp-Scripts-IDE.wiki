[Українська](API-UO-TextClear) · [Русский](RU-API-UO-TextClear) · [English](EN-API-UO-TextClear) · [Deutsch](DE-API-UO-TextClear) · [Français](FR-API-UO-TextClear) · [Italiano](IT-API-UO-TextClear) · [Español](ES-API-UO-TextClear) · [繁體中文](ZH-TW-API-UO-TextClear) · [日本語](JA-API-UO-TextClear) · [한국어](KO-API-UO-TextClear)

# UO.TextClear

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.TextClear();
```

清除本機文字視窗的緩衝區。

## 參數

沒有參數。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 清除_textWindow；如果視窗已打開，則用空列表重新顯示它。 A closed window remains closed.客戶端日誌未清除。
- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 清除本機文字視窗的緩衝區。

```csharp
UO.TextClear();
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 清除_textWindow；如果視窗已打開，則用空列表重新顯示它。 A closed window remains closed.客戶端日誌未清除。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.TextPrint("Old line");
    UO.TextClear();
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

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
        UO.TextClose();
        UO.TextClear();
        UO.TextOpen();
        return null;
    }
}
```
