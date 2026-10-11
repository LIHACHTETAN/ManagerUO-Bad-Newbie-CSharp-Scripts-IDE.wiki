[Українська](API-UO-LastStatus) · [Русский](RU-API-UO-LastStatus) · [English](EN-API-UO-LastStatus) · [Deutsch](DE-API-UO-LastStatus) · [Français](FR-API-UO-LastStatus) · [Italiano](IT-API-UO-LastStatus) · [Español](ES-API-UO-LastStatus) · [繁體中文](ZH-TW-API-UO-LastStatus) · [日本語](JA-API-UO-LastStatus) · [한국어](KO-API-UO-LastStatus)

# UO.LastStatus

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.LastStatus();
```

傳回客戶端接受狀態的最後一個物件的serial。

## 參數

沒有參數。

## 傳回值

int 是32 位元serial，而不是type，也不是邏輯結果。 0：尚未接受狀態或世界已被清除。保留最高有效位；負數也可以表示serial。檢查 != 0，而非 > 0 且不 == true。

## 行為

- 無參數。讀取不會發送資料包、開啟視窗或等待回應。 UO.GetStatus(id)、RequestStats和UpdateObject僅請求資料：發送不會改變LastStatus。
- 收到的套件0x11將serial和客戶端已知的X/Y一起儲存在所有腳本的World中。未知/被破壞的物件和不完整的基礎包不會替換該條目。其他物件的後續包可能會取代它。
- X/Y是實體在接收時的快照，而不是目前位置。對於mobile，這些是世界細胞；對於容器內的項目，這可能是內容的座標。狀態包本身不傳送X/Y。接收後移動/移除物件不會改變影像； World.Clear 重置它。對於現有要素的當前座標，請使用 GetX/GetY。
- 單一呼叫不形成原子快照；伺服器可以更新它們之間的記錄。等式 serial 並不能證明專門針對您的查詢的新答案。如果腳本沒有用變數覆寫它，則不帶括號的laststatus是即時內建值； UO.LastStatus()是一個註冊函數。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。讀取最後一個值 - 直接腳本

**參數與執行流程：**

- 该值被读取一次。對於serial，HEX保留了方便的十六進位表示法；對於座標 Convert.ToString 列印數字。該呼叫不會選擇對象。

```csharp
var value = UO.LastStatus();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2。查詢狀態並讀取已知資料－腳本功能

**參數與執行流程：**

- 主題 — serial self。 500 是以毫秒為單位的暫停，僅作為範例而選擇。它不保證答案：顯示當前記錄，該記錄可能仍然是舊的或屬於另一個物件。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatus();
        UO.Print("Known value: " + Hex(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整助手ReadSavedStatus - 腳本類

**參數與執行流程：**

- expectedId - serial，保存在Main中。助手的完整定義如下； -1表示所選條目不再存在，且不是指令本身的結果。之前/之後檢查降低了混合物件的風險，但不保證更新相同serial時的原子性。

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatus();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
