[Українська](API-UO-LineCount) · [Русский](RU-API-UO-LineCount) · [English](EN-API-UO-LineCount) · [Deutsch](DE-API-UO-LineCount) · [Français](FR-API-UO-LineCount) · [Italiano](IT-API-UO-LineCount) · [Español](ES-API-UO-LineCount) · [繁體中文](ZH-TW-API-UO-LineCount) · [日本語](JA-API-UO-LineCount) · [한국어](KO-API-UO-LineCount)

# UO.LineCount

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.LineCount();
```

讀取上次搜尋中符合的行數。

## 參數

沒有參數。

## 傳回值

int是最後檢查區域中匹配記錄的數量。 0 如果沒有匹配項；對於newestOnly=true不超過1。這不是整個日誌中的行數，也不是一則訊息中子字串出現的次數，也不是找到的文字的位置。

## 行為

- 搜尋考慮限制、時間、serial、hue 和單一參數SetJournalLine。直接Journal/GetJournal不會重新計算計數器。清潔會重置它。該計數器屬於目前腳本的橋。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。所有比賽都是直接腳本

**參數與執行流程：**

- 無限制搜尋並註冊。計算的是線數，而不是線內礦石的數量。
- 結果－位置加上1；匹配 - 單獨的數量。

```csharp
var result = UO.InJournal("ore", -1);
var matches = UO.LineCount();
UO.Print(Convert.ToString(matches));
```

### 2。最後十行之間的匹配是腳本的函數

**參數與執行流程：**

- 10－要檢查的最大行數；情況被考慮。
- 計數範圍可以從 0 到 10，即使還有更多較舊的匹配。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var result = UO.InJournal("ore", 10);
    UO.Print(Convert.ToString(UO.LineCount()));
    return null;
}
```

### 3。提前完成搜尋 - 腳本類

**參數與執行流程：**

- serial/color=-1, time=0/0 — 過濾器已停用。 true 在第一個符合行處停止搜尋。
- checkedMatches等於0或1，並不表示整個日誌中的總匹配。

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
        var result = UO.InJournal("ore", -1, -1, 0, 0, true, false);
        var checkedMatches = UO.LineCount();
        UO.Print(Convert.ToString(checkedMatches));
        return null;
    }
}
```
