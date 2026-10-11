[Українська](API-UO-GetGumpButtonsDescription) · [Русский](RU-API-UO-GetGumpButtonsDescription) · [English](EN-API-UO-GetGumpButtonsDescription) · [Deutsch](DE-API-UO-GetGumpButtonsDescription) · [Français](FR-API-UO-GetGumpButtonsDescription) · [Italiano](IT-API-UO-GetGumpButtonsDescription) · [Español](ES-API-UO-GetGumpButtonsDescription) · [繁體中文](ZH-TW-API-UO-GetGumpButtonsDescription) · [日本語](JA-API-UO-GetGumpButtonsDescription) · [한국어](KO-API-UO-GetGumpButtonsDescription)

# UO.GetGumpButtonsDescription

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetGumpButtonsDescription(object? arg0);
```

傳回常規伺服器 Gump 按鈕的描述。

## 參數

- `GumpIndex` — 強制 int — 活動伺服器口令的索引，從 0 到 GetGumpsCount()-1。這不是 GumpID/serial。負數和列表外的索引無效。開啟、關閉和重新排序視窗可以更改索引；行動前檢查GetGumpID/GetGumpSerial。

## 傳回值

Array<string> - 常規按鈕的描述。 [] - 無效索引或沒有符合元素。行索引以0開頭；它不是 ID 控制項。

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。
- 每行包含 ButtonID、操作、toPage 和圖形。單選按鈕不是常規的答案按鈕。
- 當SilentMode=0時，非空結果也會加入文字視窗並開啟它。 SetSilentMode(1) 只回傳數組。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。讀取第一行 - 直接腳本

**參數與執行流程：**

- 0 — 視窗索引。 ArrayLength 在呼叫lines[0]之前檢查線路是否存在。

```csharp
var lines = UO.GetGumpButtonsDescription(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。遍歷所有行而不自動視窗 - 腳本函數

**參數與執行流程：**

- SetSilentMode(1) ​​停用附加文字視窗。範例中的明確 Print 仍然列印字串。
- i 是陣列索引；從對應的描述中取得所需按鈕/開關的ID。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpButtonsDescription(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。讀取上次開啟的伺服器視窗資料 - 腳本類

**參數與執行流程：**

- 計數被轉換為最後一個視窗的索引。從載入的伺服器gump讀取資料；這裡不包括本機視窗。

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpButtonsDescription(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```
