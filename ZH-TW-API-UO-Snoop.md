[Українська](API-UO-Snoop) · [Русский](RU-API-UO-Snoop) · [English](EN-API-UO-Snoop) · [Deutsch](DE-API-UO-Snoop) · [Français](FR-API-UO-Snoop) · [Italiano](IT-API-UO-Snoop) · [Español](ES-API-UO-Snoop) · [繁體中文](ZH-TW-API-UO-Snoop) · [日本語](JA-API-UO-Snoop) · [한국어](KO-API-UO-Snoop)

# UO.Snoop

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.Snoop();
void UO.Snoop(object? arg0);
```

使用容器/對象，通常請求將其開啟。

## 參數

- `container` - 可選serial/別名。預設為橋接。 LastTarget。此指令不檢查 IsContainer 或從屬關係。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteLegacyManualAlias 呼叫網橋。 UseObject(Arg(0,bridge.LastTarget))。這是常規的double點擊請求，而不是偵聽技能的單獨客戶端演算法。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 使用容器/對象，通常請求將其開啟。

```csharp
UO.Snoop();
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias 呼叫網橋。 UseObject(Arg(0,bridge.LastTarget))。這是常規的double點擊請求，而不是偵聽技能的單獨客戶端演算法。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsContainer("lasttarget")))
    {
        UO.Snoop("lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Snoop(id);
            UO.Wait(500);
            UO.Print(UO.GetContent(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
