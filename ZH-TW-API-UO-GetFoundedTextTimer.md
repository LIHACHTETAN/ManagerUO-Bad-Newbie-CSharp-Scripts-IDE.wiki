[Українська](API-UO-GetFoundedTextTimer) · [Русский](RU-API-UO-GetFoundedTextTimer) · [English](EN-API-UO-GetFoundedTextTimer) · [Deutsch](DE-API-UO-GetFoundedTextTimer) · [Français](FR-API-UO-GetFoundedTextTimer) · [Italiano](IT-API-UO-GetFoundedTextTimer) · [Español](ES-API-UO-GetFoundedTextTimer) · [繁體中文](ZH-TW-API-UO-GetFoundedTextTimer) · [日本語](JA-API-UO-GetFoundedTextTimer) · [한국어](KO-API-UO-GetFoundedTextTimer)

# UO.GetFoundedTextTimer

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.GetFoundedTextTimer();
```

傳回所選日誌條目的毫秒時間戳記。

## 參數

沒有參數。

## 傳回值

int — 從運行時開始記錄時刻（以毫秒為單位），與 Now() 相容。開始前的條目給出0。沒有選擇也0；不正確的日曆標記給出 -1。它不是過去式或十分之一秒UO.Timer()。

## 行為

- 搜尋並Journal/GetJournal/LastJournalMessage儲存目前腳本中單一條目的文字和欄位。新訊息不會取代這些欄位。如果一筆記錄被從有限日誌中逐出，則保留的欄位仍然存在，但LineIndex/GetFoundedTextIndex返回-1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。
- Getter 不會執行搜尋並選擇最新行。 Null/空值可能是有效資料；考慮搜尋結果。
- 主目錄： https://forum.yoko.com.ua/viewtopic.php?p=27633 .

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。搜尋後讀取字段 -​​ 直接腳本

**參數與執行流程：**

- 通知 - 搜尋文字的範例。僅在成功搜尋後才會呼叫不帶參數的 Getter。
- int — 從運行時開始記錄時刻（以毫秒為單位），與 Now() 相容。開始前的條目給出0。沒有選擇也0；不正確的日曆標記給出 -1。它不是過去式或十分之一秒UO.Timer()。

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.GetFoundedTextTimer();
    UO.Print("Timestamp ms: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。讀取特定行的字段 - 腳本函數

**參數與執行流程：**

- Journal(0) 選擇一個新條目。索引和值讀取到Print。
- 索引檢查可讓您區分不存在記錄和有效的 null 或空白欄位。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.GetFoundedTextTimer();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。在下次查找之前儲存欄位 - 腳本類

**參數與執行流程：**

- 第一次搜尋選擇成功，第二次搜尋取代或重置選擇。已儲存已包含必填欄位的副本。
- 儲存的var不會隨著新的搜尋、清除或接收訊息而改變。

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.GetFoundedTextTimer();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
