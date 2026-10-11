[Українська](API-UO-BookSetText) · [Русский](RU-API-UO-BookSetText) · [English](EN-API-UO-BookSetText) · [Deutsch](DE-API-UO-BookSetText) · [Français](FR-API-UO-BookSetText) · [Italiano](IT-API-UO-BookSetText) · [Español](ES-API-UO-BookSetText) · [繁體中文](ZH-TW-API-UO-BookSetText) · [日本語](JA-API-UO-BookSetText) · [한국어](KO-API-UO-BookSetText)

# UO.BookSetText

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.BookSetText(object? arg0);
```

從打開的可編輯書籍的第一頁寫入文字。

## 參數

- `Text` — 文本。行由 Chr(10) ​​分隔； Chr(13) 被刪除。每頁最多 10 行，每行最多 53 個字元。禁止使用空字符。

## 傳回值

void - 無值。這是一個寫入請求，而不是true/false或伺服器確認。伺服器可能會禁止編輯。

## 行為

- 首先，使用遊戲動作開啟所需的書籍。指令使用最後打開的書：不接受ID書。如果您有多本書，請確保選擇正確的一本。 Get 會讀取已載入的頁面，本身並不會要求遺失的頁面。
- 在管理器中，書籍的內容儲存在會話中，並且無需圖形即可使用。關閉遊戲視窗會儲存書籍和草稿，再次開啟會恢復它們。關閉工作簿本身會將其從開啟的工作簿中刪除；斷開連線會重置伺服器書籍。
- 變更僅適用於您正在編輯的圖書。無效頁面或太長的文字將被拒絕。 BookSetText 在首次提交之前檢查所有頁面：錯誤的延遲頁面不會導致部分寫入。
- BookSetText：Chr(12) 明確分隔頁面。如果 Chr(12) 不存在，則每 10 行形成一個頁面。剩餘的舊頁面不會被清除：要完全替換它們，首先單獨呼叫BookClearText。空白文字僅取代第一頁。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接應用-直接腳本

**參數與執行流程：**

- 所有範例都假設所需的書籍已打開，所需的頁面已收到，並且正在編輯該書籍以進行記錄。數字1、2和3是頁碼；確保它們存在。文本/名称用于演示目的。

```csharp
UO.BookSetText("Mining route" + Chr(10) + "Start at camp");

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

### 2。練習場景-場景功能

**參數與執行流程：**

- 所有範例都假設所需的書籍已打開，所需的頁面已收到，並且正在編輯該書籍以進行記錄。數字1、2和3是頁碼；確保它們存在。文本/名称用于演示目的。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.BookSetText("Camp A" + Chr(12) + "Camp B" + Chr(12) + "Return home");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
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
        WriteRoute("Northern mine", "Bring bandages");
        return null;
    }

    void WriteRoute(dynamic destination, dynamic supplies)
    {
        var firstPage = "Destination" + Chr(10) + destination;
        var secondPage = "Supplies" + Chr(10) + supplies;
        UO.BookSetText(firstPage + Chr(12) + secondPage);
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
}
```
