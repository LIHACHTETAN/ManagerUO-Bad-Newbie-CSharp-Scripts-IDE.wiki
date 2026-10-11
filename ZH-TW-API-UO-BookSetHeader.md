[Українська](API-UO-BookSetHeader) · [Русский](RU-API-UO-BookSetHeader) · [English](EN-API-UO-BookSetHeader) · [Deutsch](DE-API-UO-BookSetHeader) · [Français](FR-API-UO-BookSetHeader) · [Italiano](IT-API-UO-BookSetHeader) · [Español](ES-API-UO-BookSetHeader) · [繁體中文](ZH-TW-API-UO-BookSetHeader) · [日本語](JA-API-UO-BookSetHeader) · [한국어](KO-API-UO-BookSetHeader)

# UO.BookSetHeader

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.BookSetHeader(object? arg0, object? arg1);
```

指定開啟的可編輯書籍的標題和作者。

## 參數

- `Title`——標題；圖形編輯器和命令保存前 47 字元。
- `Author`——作者；前 29 字符被保存。

## 傳回值

void - 無值。這是一個寫入請求，而不是true/false或伺服器確認。伺服器可能會禁止編輯。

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
UO.BookSetHeader("Mining route", "Alice");
```

### 2。練習場景-場景功能

**參數與執行流程：**

- 所有範例都假設所需的書籍已打開，所需的頁面已收到，並且正在編輯該書籍以進行記錄。數字1、2和3是頁碼；確保它們存在。文本/名称用于演示目的。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var route = "Northern mine";
    var author = "Alice";
    UO.BookSetHeader("Route: " + route, author);
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 所有範例都假設所需的書籍已打開，所需的頁面已收到，並且正在編輯該書籍以進行記錄。數字1、2和3是頁碼；確保它們存在。文本/名称用于演示目的。
- 輔助功能完整給出。 true 表示只進行本機檢查和呼叫；它不會傳回伺服器對錄製的確認。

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
        var requested = SetNotebookHeader("Supply list", "Alice");
        return null;
    }

    dynamic SetNotebookHeader(dynamic title, dynamic author)
    {
        if (Truth(Len(title) > 47) || Truth(Len(author) > 29))
        {
            return false;
        }

        UO.BookSetHeader(title, author);
        return true;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
