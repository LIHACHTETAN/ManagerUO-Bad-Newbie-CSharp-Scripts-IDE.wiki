[Українська](API-UO-BookGetPageText) · [Русский](RU-API-UO-BookGetPageText) · [English](EN-API-UO-BookGetPageText) · [Deutsch](DE-API-UO-BookGetPageText) · [Français](FR-API-UO-BookGetPageText) · [Italiano](IT-API-UO-BookGetPageText) · [Español](ES-API-UO-BookGetPageText) · [繁體中文](ZH-TW-API-UO-BookGetPageText) · [日本語](JA-API-UO-BookGetPageText) · [한국어](KO-API-UO-BookGetPageText)

# UO.BookGetPageText

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.BookGetPageText(object? arg0);
```

閱讀最後打開的一本書的一頁文字。

## 參數

- `Page` — 1 的頁碼，而非 serial 書。上限是伺服器報告的頁數。

## 傳回值

string — 由換行符號分隔的頁行，最後沒有空白行。如果工作簿未開啟、尚未接收頁面或編號不正確，也會傳回空字串。這並不表示該頁面存在或可寫入。

## 行為

- 首先，使用遊戲動作開啟所需的書籍。指令使用最後打開的書：不接受ID書。如果您有多本書，請確保選擇正確的一本。 Get 會讀取已載入的頁面，本身並不會要求遺失的頁面。
- 在管理器中，書籍的內容儲存在會話中，並且無需圖形即可使用。關閉遊戲視窗會儲存書籍和草稿，再次開啟會恢復它們。關閉工作簿本身會將其從開啟的工作簿中刪除；斷開連線會重置伺服器書籍。
- 變更僅適用於您正在編輯的圖書。無效頁面或太長的文字將被拒絕。 BookSetText 在首次提交之前檢查所有頁面：錯誤的延遲頁面不會導致部分寫入。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接應用-直接腳本

**參數與執行流程：**

- 所有範例都假設所需的書籍已打開，所需的頁面已收到，並且正在編輯該書籍以進行記錄。數字1、2和3是頁碼；確保它們存在。文本/名称用于演示目的。

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。練習場景-場景功能

**參數與執行流程：**

- 所有範例都假設所需的書籍已打開，所需的頁面已收到，並且正在編輯該書籍以進行記錄。數字1、2和3是頁碼；確保它們存在。文本/名称用于演示目的。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var firstPage = UO.BookGetPageText(1);
    if (Truth(firstPage != ""))
    {
        UO.BookSetPageText(3, firstPage);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 所有範例都假設所需的書籍已打開，所需的頁面已收到，並且正在編輯該書籍以進行記錄。數字1、2和3是頁碼；確保它們存在。文本/名称用于演示目的。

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
        ReplaceCampNote(2);
        return null;
    }

    void ReplaceCampNote(dynamic page)
    {
        var text = UO.BookGetPageText(page);
        if (Truth(text == "Camp A"))
        {
            UO.BookSetPageText(page, "Camp B");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
