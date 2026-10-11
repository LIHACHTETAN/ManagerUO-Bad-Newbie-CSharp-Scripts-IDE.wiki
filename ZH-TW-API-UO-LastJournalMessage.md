[Українська](API-UO-LastJournalMessage) · [Русский](RU-API-UO-LastJournalMessage) · [English](EN-API-UO-LastJournalMessage) · [Deutsch](DE-API-UO-LastJournalMessage) · [Français](FR-API-UO-LastJournalMessage) · [Italiano](IT-API-UO-LastJournalMessage) · [Español](ES-API-UO-LastJournalMessage) · [繁體中文](ZH-TW-API-UO-LastJournalMessage) · [日本語](JA-API-UO-LastJournalMessage) · [한국어](KO-API-UO-LastJournalMessage)

# UO.LastJournalMessage

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.LastJournalMessage();
```

讀取最新本機日誌條目的文字。

## 參數

沒有參數。

## 傳回值

string — 新條目的文本；如果沒有日誌或條目本身包含空文本，則為空字串。

## 行為

- 搜尋並Journal/GetJournal/LastJournalMessage儲存目前腳本中單一條目的文字和欄位。新訊息不會取代這些欄位。如果一筆記錄被從有限日誌中逐出，則保留的欄位仍然存在，但LineIndex/GetFoundedTextIndex返回-1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。
- 以與 Journal(0) ​​相同的方式更新行* 選擇和欄位。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。讀取和儲存文字 - 直接腳本

**參數與執行流程：**

- 沒有爭論； text 複製目前的最後一行。
- 閱讀後的列印本身可能成為最後一條訊息。

```csharp
var text = UO.LastJournalMessage();
UO.Print(text);
```

### 2。檢查子字串 - 腳本函數

**參數與執行流程：**

- FindText 回傳1 或0 的位置。僅檢查最後一行。
- 若要搜尋整個日誌，請使用InJournal。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.LastJournalMessage();
    if (Truth(FindText(text, "bank") > 0))
    {
        UO.Print("Text contains bank");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

### 3。與搜尋結果比較 - 腳本類

**參數與執行流程：**

- 匹配的內容會保存到最新的讀取為止，因此它不會隨著新的選擇而改變。
- 最後一則訊息可能與找到的訊息不同； found > 0 表示尋找成功。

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
        var found = UO.InJournal("needle");
        var matched = UO.GetFoundedText();
        var latest = UO.LastJournalMessage();
        UO.Print("Found: " + matched);
        UO.Print("Latest: " + latest);
        return null;
    }
}
```
