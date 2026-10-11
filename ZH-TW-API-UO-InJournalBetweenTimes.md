[Українська](API-UO-InJournalBetweenTimes) · [Русский](RU-API-UO-InJournalBetweenTimes) · [English](EN-API-UO-InJournalBetweenTimes) · [Deutsch](DE-API-UO-InJournalBetweenTimes) · [Français](FR-API-UO-InJournalBetweenTimes) · [Italiano](IT-API-UO-InJournalBetweenTimes) · [Español](ES-API-UO-InJournalBetweenTimes) · [繁體中文](ZH-TW-API-UO-InJournalBetweenTimes) · [日本語](JA-API-UO-InJournalBetweenTimes) · [한국어](KO-API-UO-InJournalBetweenTimes)

# UO.InJournalBetweenTimes

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.InJournalBetweenTimes(object? arg0, object? arg1);
int UO.InJournalBetweenTimes(object? arg0, object? arg1, object? arg2);
int UO.InJournalBetweenTimes(object? arg0, object? arg1, object? arg2, object? arg3);
```

搜尋兩個執行時間戳之間的字串並儲存最新的匹配條目。

## 參數

- `pattern` — 透過 | 搜尋到的子字串或多個替代項，例如 success|failed。每個替代項邊緣的空格將被刪除，空替代項將被跳過。這是純文本，而不是正規表示式。使用非空模板。
- `text` — 透過 | 搜尋到的子字串或多個替代項，例如 success|failed。每個替代項邊緣的空格將被刪除，空替代項將被跳過。這是純文本，而不是正規表示式。使用非空模板。
- `startTime` — 强制标签 Now()：从运行时开始算起的 int 毫秒数。 0 - 開始執行。这不是记录的年龄或小数日期LineTime。
- `endTime` — 可選的 Now() 結束標籤。如果省略或非正數，則使用目前時間。正邊界可以以相反的順序傳達；未來的邊界僅限於當前時間。
- `limit` - 可選的第四個參數： -1 - 無限制且不區分大小寫；正數 — 區間內的最大行數，區分大小寫； 0 和除 -1 之外的負值 - 不檢查字串。
- `maxLinesOrIgnoreCase` — 相容註冊中限制的第四個參數的另一個名稱：-1 停用限制和區分大小寫，否則為非負行限制。

## 傳回值
int: 0 – 沒有合適的線路；正數是最新匹配條目的位置，從整個日誌的末尾開始計算，從1開始。這不是匹配數或模式替代數。對於零索引，使用LineIndex/GetFoundedTextIndex，對於匹配數，使用LineCount，對於替代數，使用GetFoundedTextID。後續的新訊息可能會變更索引，但所選記錄的已儲存欄位仍然可用。

## 行為

- 搜尋並Journal/GetJournal/LastJournalMessage儲存目前腳本中單一條目的文字和欄位。新訊息不會取代這些欄位。如果一筆記錄被從有限日誌中逐出，則保留的欄位仍然存在，但LineIndex/GetFoundedTextIndex返回-1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。
- 具有兩個或三個參數的表單區分大小寫。包括邊框。計算間隔不會暫停腳本。
- 在這裡，將整個標籤傳遞給 Now()。 LineTime 返回另一個單位。主目錄： .

Now() 提供目前執行的主機：這是日誌使用的相同本機時鐘的整數毫秒數。不要將其替換為環境。 TickCount、Unix 時間或您自己的碼錶：來源會有所不同。在正常的 .cs/.csproj 程式中，對傳遞的 CSharpScriptGlobals 呼叫 context.Now() 。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。操作後檢查訊息 - 直接腳本

**參數與執行流程：**

- 開始保存到UseSkill。 endTime省略－截至目前時間；隱藏是伺服器端文字的範例。
- 考慮案例。該訊息並未證明目前狀態； UO.Hidden() 讀取角色的狀態。

```csharp
var started = Now();
UO.UseSkill("Hiding");
UO.Wait(500);
if (Truth(UO.InJournalBetweenTimes("hidden", started) > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。從開始開始的固定間隔 - 腳本功能

**參數與執行流程：**

- startTime=0 — 開始執行；結束 — 以毫秒為單位儲存結束標籤。
- 結束後的新訊息不包括在內。運行之前的舊記錄也在區間之外。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ended = Now();
    var found = UO.InJournalBetweenTimes("notice", 0, ended);
    UO.Print("Search result: " + Convert.ToString(found));
    return null;
}
```

### 3。間隔和不區分大小寫的替代方案 - 腳本類

**參數與執行流程：**

- 最後一個 -1 刪除行限制並停用大小寫。第三個參數是結束標籤，而不是延遲。
- 結果ID：0為成功，1為失敗。需檢查發現 > 0。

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
        var started = Now();
        UO.Wait(350);
        var found = UO.InJournalBetweenTimes("success|failed", started, Now(), -1);
        if (Truth(found > 0))
        {
            UO.Print(Convert.ToString(UO.GetFoundedTextID()));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
