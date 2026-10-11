[Українська](API-UO-InJournal) · [Русский](RU-API-UO-InJournal) · [English](EN-API-UO-InJournal) · [Deutsch](DE-API-UO-InJournal) · [Français](FR-API-UO-InJournal) · [Italiano](IT-API-UO-InJournal) · [Español](ES-API-UO-InJournal) · [繁體中文](ZH-TW-API-UO-InJournal) · [日本語](JA-API-UO-InJournal) · [한국어](KO-API-UO-InJournal)

# UO.InJournal

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.InJournal(object? arg0);
int UO.InJournal(object? arg0, object? arg1);
int UO.InJournal(object? arg0, object? arg1, object? arg2);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

在本機日誌中搜尋訊息並儲存找到的記錄及其欄位。

## 參數

- `pattern` — 透過 | 搜尋到的子字串或多個替代項，例如 success|failed。每個替代項邊緣的空格將被刪除，空替代項將被跳過。這是純文本，而不是正規表示式。使用非空模板。
- `Convert.ToString` — 透過 | 搜尋到的子字串或多個替代項，例如 success|failed。每個替代項邊緣的空格將被刪除，空替代項將被跳過。這是純文本，而不是正規表示式。使用非空模板。
- `maxLinesOrIgnoreCase` — 僅兩個參數的形式： -1 — 整個可用日誌，不區分大小寫； 0 - 不檢查任何線路；正數 - 檢查最後一行的數量不超過此數量，區分大小寫。其他負值僅限於0。
- `serial` — 第三個及後續參數包括擴展形式。這種形式的第二個參數是訊息作者的數字serial，而不是graphic/type。 -1禁用過濾器；0選擇serial=0。包含數字的十六進位字串也會轉換為數字；這裡不允許使用物件別名。
- `color` — 擴充形式的第三個參數是數字 UO hue; -1或0xFFFF停用過濾器。 0選擇hue=0。這不是RGB。
- `startTime` — Now() 的可選開始標籤，int 以毫秒為單位。給定一個正的endTime，值startTime=0意味著開始執行。如果兩個標記都缺失/非正，則沒有時間過濾器。
- `endTime` — 可選的結束標籤 Now()，int 以毫秒為單位。缺席或 0 - 當前時間。正邊界的順序並不重要。未來標籤僅限於當前時間。
- `newestOnly` - 可選bool，預設false。 true 第一個匹配後停止搜尋； LineCount 然後0 或1。 false 統計所有符合行，仍然選擇最新的。
- `caseSensitive` - 可選bool擴展形式，預設false。 true 區分大小寫。另一方面，僅模式形式始終區分大小寫。

## 傳回值
int: 0 – 沒有合適的線路；正數是最新匹配條目的位置，從整個日誌的末尾開始計算，從1開始。這不是匹配數或模式替代數。對於零索引，使用LineIndex/GetFoundedTextIndex，對於匹配數，使用LineCount，對於替代數，使用GetFoundedTextID。後續的新訊息可能會變更索引，但所選記錄的已儲存欄位仍然可用。

## 行為

- 搜尋並Journal/GetJournal/LastJournalMessage儲存目前腳本中單一條目的文字和欄位。新訊息不會取代這些欄位。如果一筆記錄被從有限日誌中逐出，則保留的欄位仍然存在，但LineIndex/GetFoundedTextIndex返回-1。下一次搜尋或讀取會選擇另一個條目；不成功的搜尋、無效的索引以及透過此腳本清除都會重設選擇。
- 搜尋不需要新文字。目前模板為空 InJournal 匹配任何字串，但不指定 ID 替代方案；檢查是否存在字串使用 HighJournal/LowJournal.
- 兩個參數形式指定限制/情況，而不是serial。對於serial，也必須傳遞顏色。單參數SetJournalLine可以限制搜尋區域。
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Now() 提供目前執行的主機：這是日誌使用的相同本機時鐘的整數毫秒數。不要將其替換為環境。 TickCount、Unix 時間或您自己的碼錶：來源會有所不同。在正常的 .cs/.csproj 程式中，對傳遞的 CSharpScriptGlobals 呼叫 context.Now() 。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。檢查訊息區分大小寫 - 直接腳本

**參數與執行流程：**

- pattern=你看到的是子字串，大小寫很重要。 found=0表示不存在。
- 文字是從找到的條目中複製的；新訊息的到來不會取代它。

```csharp
var found = UO.InJournal("You see");
if (Truth(found > 0))
{
    var text = UO.GetFoundedText();
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。多項選擇不區分大小寫 - 腳本功能

**參數與執行流程：**

- 第二個參數 -1 刪除行限制並停用區分大小寫。
- 結果=0成功，1失敗；這是替代的數字，而不是說話者的ID。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.InJournal("success|failed", -1);
    if (Truth(found > 0))
    {
        var outcome = UO.GetFoundedTextID();
        UO.Print("Alternative: " + Convert.ToString(outcome));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。僅檢查最後二十行 - 腳本類

**參數與執行流程：**

- 20 - 要檢查的最大行數，大小寫很重要。 matches - 選取區域中符合行的數量。
- 找到包含位置加上1，不符。寫入診斷文字也可以加入到日誌中。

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
        var found = UO.InJournal("bank", 20);
        var matches = UO.LineCount();
        UO.Print("Matches: " + Convert.ToString(matches));
        return null;
    }
}
```

### 4。所有進階選項 - 直接腳本

**參數與執行流程：**

- serial=0x00001234 — 作者示例，颜色=0x0044 — hue。替換為實際值。開始/endTime — 毫秒標記。
- true 在第一行停止搜尋； false 不區分大小寫。單獨等待350毫秒，InJournal本身不等待。

```csharp
var started = Now();
UO.Wait(350);
var found = UO.InJournal("hello", 0x00001234, 0x0044, started, Now(), true, false);
if (Truth(found > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5。僅按時間過濾 - 腳本函數

**參數與執行流程：**

- serial=-1 和 color=-1 禁用這兩個過濾器。兩個標記限制時間。
- 省略newestOnly和caseSensitive：false和false。如果沒有匹配，則返回0。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var started = Now();
    UO.Wait(100);
    var found = UO.InJournal("notice", -1, -1, started, Now());
    if (Truth(found == 0))
    {
        UO.Print("No matching message");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
