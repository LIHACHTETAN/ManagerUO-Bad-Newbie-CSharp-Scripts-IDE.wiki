[Українська](API-UO-TextOpen) · [Русский](RU-API-UO-TextOpen) · [English](EN-API-UO-TextOpen) · [Deutsch](DE-API-UO-TextOpen) · [Français](FR-API-UO-TextOpen) · [Italiano](IT-API-UO-TextOpen) · [Español](ES-API-UO-TextOpen) · [繁體中文](ZH-TW-API-UO-TextOpen) · [日本語](JA-API-UO-TextOpen) · [한국어](KO-API-UO-TextOpen)

# UO.TextOpen

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.TextOpen();
```

開啟本機文字視窗。

## 參數

沒有參數。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 儲存 _textWindowOpen=true 並調用 YokoTextWindowGump.用當前_textWindow顯示。緩衝區沒有被清除；重新開啟會顯示累積的行數。
- 此動作是本機介面/緩衝區；沒有網路訊息或伺服器確認。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 開啟本機文字視窗。

```csharp
UO.TextOpen();
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 儲存 _textWindowOpen=true 並調用 YokoTextWindowGump.用當前_textWindow顯示。緩衝區沒有被清除；重新開啟會顯示累積的行數。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.TextPrint("Example");
    UO.TextOpen();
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
        UO.TextOpen();
        UO.Wait(500);
        UO.TextClose();
        return null;
    }
}
```
