[Українська](API-UO-ClientInfo) · [Русский](RU-API-UO-ClientInfo) · [English](EN-API-UO-ClientInfo) · [Deutsch](DE-API-UO-ClientInfo) · [Français](FR-API-UO-ClientInfo) · [Italiano](IT-API-UO-ClientInfo) · [Español](ES-API-UO-ClientInfo) · [繁體中文](ZH-TW-API-UO-ClientInfo) · [日本語](JA-API-UO-ClientInfo) · [한국어](KO-API-UO-ClientInfo)

# UO.ClientInfo

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.ClientInfo();
```

讀取有關正在運行的客戶端的簡要資訊。

## 參數

沒有參數。

## 傳回值

三個string的陣列：[0] - 產品名稱，[1] - 正在運行的客戶端版本，[2] - 客戶端目錄。索引以 0 開頭。這不是字串JSON，也不是字典。

## 行為

- 資料從RuntimeProductName、RuntimeProductVersion和ClientPath讀取。該命令不會更改任何內容，也不會將任何內容傳送到伺服器。
- 在通用輔助函數中進行索引之前使用 ArrayLength。不要將客戶端資訊與角色統計資料或伺服器版本混淆。
- 讀取有關目前 ClassicUO 客戶端的資訊。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。讀取所有三個字段 - 直接腳本

**參數與執行流程：**

- 0 - 產品，1 - 版本，2 - 目錄。啟動時取得版本值；在範例中它不是固定的。

```csharp
var info = UO.ClientInfo();
UO.Print("Product: " + info[0]);
UO.Print("Client version: " + info[1]);
UO.Print("Client folder: " + info[2]);
```

### 2。循環遍歷數組 - 腳本函數

**參數與執行流程：**

- ArrayLength 傳回字段數。最後一個有效索引等於長度減去1。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.ClientInfo();
    var i = 0;
    while (Truth(i < ArrayLength(info)))
    {
        UO.Print(Convert.ToString(i) + ": " + info[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的客戶端簽名檢索功能-腳本類

**參數與執行流程：**

- ClientCaption 傳回標題和版本的字串。原來的數組沒有改變。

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
        UO.Print(ClientCaption());
        return null;
    }

    dynamic ClientCaption()
    {
        var info = UO.ClientInfo();
        if (Truth(ArrayLength(info) < 2))
        {
            return "Client information unavailable";
        }

        return info[0] + " / " + info[1];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
