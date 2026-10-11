[Українська](API-UO-WaitingForMenu) · [Русский](RU-API-UO-WaitingForMenu) · [English](EN-API-UO-WaitingForMenu) · [Deutsch](DE-API-UO-WaitingForMenu) · [Français](FR-API-UO-WaitingForMenu) · [Italiano](IT-API-UO-WaitingForMenu) · [Español](ES-API-UO-WaitingForMenu) · [繁體中文](ZH-TW-API-UO-WaitingForMenu) · [日本語](JA-API-UO-WaitingForMenu) · [한국어](KO-API-UO-WaitingForMenu)

# UO.WaitingForMenu

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.WaitingForMenu(object? arg0);
int UO.WaitingForMenu(object? arg0, object? arg1);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

所需的伺服器選單出現次數是有限的。

## 參數

- `delay` — int 超時（以毫秒為單位），負數變為 0。即使使用0，也會執行一項檢查。
- `delayValue` — int 超時（以毫秒為單位），負數變為 0。即使使用0，也會執行一項檢查。
- `menuCount` — 可選出現次數，最少1；預設為1。這不是菜單項目的數量。
- `menuCountValue` — 可選出現次數，最少1；預設為1。這不是菜單項目的數量。
- `blockMenu` — 可選的非零數字，當滿足條件時關閉選單； 0離開了他。
- `blockMenuValue` — 可選的非零數字，當滿足條件時關閉選單； 0離開了他。
- `menuName` - 可選的精確標題，區分大小寫；空允許任何人。
- `menuNameValue` - 可選的精確標題，區分大小寫；空允許任何人。
- `skillOrSerial` - 可選的最後一個參數：TriggerWaitAction可以先使用名為serial的技能或物件。預設情況下，0 不執行任何操作。

## 傳回值

數字標誌int：1 - 至少注意到menuCount不同的出現，並且最後一個具有所需的標題； 0 - 超時。現有的菜單可以立即統計。

## 行為

- TriggerWaitAction讀取GetLastMenuIdentity後；新身分增加了計數器。空標識會重置前一個選單的內存，因此在關閉/重新開啟後可以再次計數相同的選單。
- 僅使用新身分檢查計數邊界。如果 和 匹配，blockMenu 關閉選單。檢查之間 UO.Wait 到 25 ms；標頭由序數而不是子字串檢查。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 所需的伺服器選單出現次數是有限的。

```csharp
UO.Print(UO.WaitingForMenu(3000));
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- TriggerWaitAction讀取GetLastMenuIdentity後；新身分增加了計數器。空標識會重置前一個選單的內存，因此在關閉/重新開啟後可以再次計數相同的選單。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"));
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 僅使用新身分檢查計數邊界。如果 和 匹配，blockMenu 關閉選單。檢查之間 UO.Wait 到 25 ms；標頭由序數而不是子字串檢查。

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
        var found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget");
        if (Truth(found))
        {
            UO.Print(UO.GetLastMenuItems());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
