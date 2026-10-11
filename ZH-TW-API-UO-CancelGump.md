[Українська](API-UO-CancelGump) · [Русский](RU-API-UO-CancelGump) · [English](EN-API-UO-CancelGump) · [Deutsch](DE-API-UO-CancelGump) · [Français](FR-API-UO-CancelGump) · [Italiano](IT-API-UO-CancelGump) · [Español](ES-API-UO-CancelGump) · [繁體中文](ZH-TW-API-UO-CancelGump) · [日本語](JA-API-UO-CancelGump) · [한국어](KO-API-UO-CancelGump)

# UO.CancelGump

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.CancelGump();
void UO.CancelGump(object? arg0);
```

透過相容的解析器CloseSimpleGump關閉選定的伺服器口令。

## 參數

- `gumpId` - 可選int/數值。解析器首先尋找符合的伺服器/本機serial，然後尋找伺服器gump索引。如果沒有參數，則傳遞 -1 並選擇最後一個 Gump。

## 傳回值

void - 無回傳值。

## 行為

- 名為 gumpId 的參數不保證只搜尋 ID。 CloseGumpUnsafe為伺服器gump傳送按鈕0，然後刪除本機視窗。如果沒有找到gump，則不執行任何操作。這不是CancelMenu，也不是清除待處理的WaitGump。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。關閉最後一個阿甘 - 直接腳本

**參數與執行流程：**

- 不含參數的形式選擇最新的可用伺服器口令。

```csharp
UO.CancelGump();
```

### 2。透過已知的ID關閉gump - 腳本函數

**參數與執行流程：**

- 使用第一個gump的實際ID；該列表可能會在呼叫之間發生變化。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetGumpID(0);
    if (Truth(id != 0))
    {
        UO.CancelGump(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。明確最後一個索引 - 腳本類

**參數與執行流程：**

- 值 -1 明確選擇解析器中的最後一個口令。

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
        UO.CancelGump(-1);
        return null;
    }
}
```
