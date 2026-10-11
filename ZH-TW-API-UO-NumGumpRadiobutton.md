[Українська](API-UO-NumGumpRadiobutton) · [Русский](RU-API-UO-NumGumpRadiobutton) · [English](EN-API-UO-NumGumpRadiobutton) · [Deutsch](DE-API-UO-NumGumpRadiobutton) · [Français](FR-API-UO-NumGumpRadiobutton) · [Italiano](IT-API-UO-NumGumpRadiobutton) · [Español](ES-API-UO-NumGumpRadiobutton) · [繁體中文](ZH-TW-API-UO-NumGumpRadiobutton) · [日本語](JA-API-UO-NumGumpRadiobutton) · [한국어](KO-API-UO-NumGumpRadiobutton)

# UO.NumGumpRadiobutton

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.NumGumpRadiobutton(object? arg0, object? arg1, object? arg2);
```

依索引設定伺服器 Gump 中單選按鈕的狀態。

## 參數

- `GumpIndex` — 強制 int — 活動伺服器口令的索引，從 0 到 GetGumpsCount()-1。這不是 GumpID/serial。負數和列表外的索引無效。開啟、關閉和重新排序視窗可以更改索引；行動前檢查GetGumpID/GetGumpSerial。
- `RadiobuttonID` - int - Gump 描述中的確切 ID 元素。這不是元件的序號；而是元件的序號。缺失的 ID 不會被索引取代。
- `Value` — int — 1 啟用/選擇，0 停用。非零數字值、true 和checked 也被識別。推薦0和1。

## 傳回值

int (bool) — 1，如果找到所需的元素且其最終值與指定的值相符； 0 如果索引無效、ID/元素類型遺失，或欄位未採用精確值。重新設定已經設定的值也成功。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。
- 更改本地狀態。發送欄位和選取的單選按鈕，然後傳送按鈕回應。
- 選擇單選按鈕會取消選擇同一組中相鄰的單選按鈕；常規複選框是獨立的。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。設定值並檢查結果 - 直接腳本

**參數與執行流程：**

- 0 — 視窗索引； 33 — 精確的 RadiobuttonID； 1 - 新值。將 33 替換為阿甘中的 ID。

```csharp
var ok = UO.NumGumpRadiobutton(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。清除值 - 腳本函數

**參數與執行流程：**

- 0 清除欄位或取消選取它。傳回更改成功，而不是欄位的新值。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NumGumpRadiobutton(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

### 3。回覆前填寫 - 腳本類

**參數與執行流程：**

- 100 - 伺服器ButtonID確認範例；它需要更換你的窗戶的ID。 0到SendGumpSelect(0,100)是視窗索引。
- 答案可以關閉阿甘並改變索引。 send表示本地發送，是未經伺服器確認的操作結果。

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
        if (Truth(UO.NumGumpRadiobutton(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
