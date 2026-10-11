[Українська](API-UO-SelectGump) · [Русский](RU-API-UO-SelectGump) · [English](EN-API-UO-SelectGump) · [Deutsch](DE-API-UO-SelectGump) · [Français](FR-API-UO-SelectGump) · [Italiano](IT-API-UO-SelectGump) · [Español](ES-API-UO-SelectGump) · [繁體中文](ZH-TW-API-UO-SelectGump) · [日本語](JA-API-UO-SelectGump) · [한국어](KO-API-UO-SelectGump)

# UO.SelectGump

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SelectGump(object? arg0);
```

選擇現有的伺服器口令以供後續呼叫。

## 參數

- `id` - int：先符合LocalSerial或ServerSerial，然後在目前的gumps列表中索引零。這些不是 ID 按鈕。
- `gumpId` - int：先符合LocalSerial或ServerSerial，然後在目前的gumps列表中索引零。這些不是 ID 按鈕。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Bridge.SelectGump 儲存 _selectedServerGump。若 serial 不匹配，則採用索引 0..count-1。未找到 - 選定的 Gump 變為 null 並顯示一則訊息。
- Gump 無法打開，也沒有回應傳送到伺服器。開啟/關閉視窗時索引會發生變化；為了穩定選擇，請使用目前的serial/id。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 選擇現有的伺服器口令以供後續呼叫。

```csharp
if (Truth(UO.GumpExists(0)))
{
    UO.SelectGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge.SelectGump 儲存 _selectedServerGump。若 serial 不匹配，則採用索引 0..count-1。未找到 - 選定的 Gump 變為 null 並顯示一則訊息。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var serial = UO.GetGumpSerial(0);
        UO.SelectGump(serial);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- Gump 無法打開，也沒有回應傳送到伺服器。開啟/關閉視窗時索引會發生變化；為了穩定選擇，請使用目前的serial/id。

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.SelectGump(0);
            UO.Print(UO.LastGump("gumpid"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
