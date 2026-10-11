[Українська](API-UO-GetJournal) · [Русский](RU-API-UO-GetJournal) · [English](EN-API-UO-GetJournal) · [Deutsch](DE-API-UO-GetJournal) · [Français](FR-API-UO-GetJournal) · [Italiano](IT-API-UO-GetJournal) · [Español](ES-API-UO-GetJournal) · [繁體中文](ZH-TW-API-UO-GetJournal) · [日本語](JA-API-UO-GetJournal) · [한국어](KO-API-UO-GetJournal)

# UO.GetJournal

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
string UO.GetJournal(object? arg0);
```

讀取目前索引處的行文本，並為 GetFoundedText/Line* 選擇該條目。

## 參數

- `index` - 必填 int - 目前索引：0 表示最新行，1 - 上一行。當訊息到達時索引會移動。這不是serial，也不是ID模式的變體，也不是InJournal的正結果。
- `StringIndex` - 必填 int - 目前索引：0 表示最新行，1 - 上一行。當訊息到達時索引會移動。這不是serial，也不是ID模式的變體，也不是InJournal的正結果。

## 傳回值

string — 字串的文本，如果索引不正確/日誌為空，則為空字串。現有行也可以有空文字：讀取後，LineIndex >= 0 確認該條目已被選取。這不是行數。

## 行為

- 搜尋並Journal/GetJournal/LastJournalMessage儲存目前腳本中單一條目的文字和欄位。新訊息不會取代這些欄位。如果一筆記錄被從有限日誌中逐出，則保留的欄位仍然存在，但LineIndex/GetFoundedTextIndex返回-1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。
- 直讀復位ID替代方案；GetFoundedTextID/FoundedParamId 之後是0。 Journal本身不會重新計算LineCount。
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。最後一行及其作者是直接腳本

**參數與執行流程：**

- 0 是最新的線路。首先，讀取文字和作者，然後顯示結果。
- Print可以新增留言；已儲存的文字/作者是指先前選取的條目。

```csharp
var text = UO.GetJournal(0);
var author = UO.LineName();
UO.Print(author + ": " + text);
```

### 2。上一行（如果存在）是腳本函數

**參數與執行流程：**

- 1 是前一個條目，HighJournal 是最大可用索引。
- 日誌可能會在呼叫之間發生變化。對於已經找到的行數據，使用GetFoundedText。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var text = UO.GetJournal(1);
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。區分空文本和無字串 - 腳本類

**參數與執行流程：**

- LineIndex=-1 表示所選條目遺失/刪除。 Len(text)=0 本身並不意味著這一點。
- 儲存測試結果，直到診斷輸出加入到日誌中。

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
        var text = UO.GetJournal(0);
        var index = UO.LineIndex();
        if (Truth(index < 0))
        {
            UO.Print("No record");
        }
        else
        {
            UO.Print("Text length: " + Convert.ToString(Len(text)));
        }

        return null;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
