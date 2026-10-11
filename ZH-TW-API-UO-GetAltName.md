[Українська](API-UO-GetAltName) · [Русский](RU-API-UO-GetAltName) · [English](EN-API-UO-GetAltName) · [Deutsch](DE-API-UO-GetAltName) · [Français](FR-API-UO-GetAltName) · [Italiano](IT-API-UO-GetAltName) · [Español](ES-API-UO-GetAltName) · [繁體中文](ZH-TW-API-UO-GetAltName) · [日本語](JA-API-UO-GetAltName) · [한국어](KO-API-UO-GetAltName)

# UO.GetAltName

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetAltName(object? arg0);
```

讀取客戶已知的角色頭銜：例如姓名後的職業或簽名。

## 參數

- `ObjID` — 必需的 serial/ID 對象，而非 type 也不是 cliloc。接受 int、十進位/十六進位字串、self、backpack、lasttarget、finditem 或名稱 AddObject。 0表示沒有物體。

## 傳回值

string — 移动设备标题字段的文本。如果標題未知、物件不是字元或缺少 ID，則為空字串。它不是 serial、全名或屬性陣列。 GetAltName 使用與 GetTitle 相同的欄位。

## 行為

- 呼叫本身讀取本地數據，不等待伺服器，也不發送單擊。要請求姓名/頭銜，請單獨使用ClickOnObject；回應是異步到來的。
- 對於現有字符，空字串也是可接受的。 Exists 檢查回答了另一個問題：物件是否已載入。
- 在此實作中，備用名稱被對應到角色的標題欄位。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。你的角色的標題 - 直接腳本

**參數與執行流程：**

- ObjID=self — 目前客戶端的角色。
- title 僅包含標題；空白欄位並不意味著腳本錯誤。

```csharp
var title = UO.GetAltName("self");
UO.Print(title);
```

### 2。檢查選定的字元 - 腳本功能

**參數與執行流程：**

- ObjID=id — 最後一個目標的serial。 GetName和標題分開讀取。
- 項目目標沒有標題字段，並且將給出空字串。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        var title = UO.GetAltName(id);
        if (Truth(title != ""))
        {
            UO.Print(UO.GetName(id) + " " + title);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。閱讀前提示輸入名稱 - 腳本類

**參數與執行流程：**

- 350 — 點選後以毫秒為單位的暫停範例；這不是一個 getter 參數。
- 伺服器可能會稍後回應，也可能不會傳輸標題。保留對空字串的處理。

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ClickOnObject(id);
            UO.Wait(350);
            UO.Print(UO.GetAltName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
