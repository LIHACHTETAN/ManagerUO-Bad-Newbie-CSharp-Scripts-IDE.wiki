[Українська](API-UO-CloseSimpleGump) · [Русский](RU-API-UO-CloseSimpleGump) · [English](EN-API-UO-CloseSimpleGump) · [Deutsch](DE-API-UO-CloseSimpleGump) · [Français](FR-API-UO-CloseSimpleGump) · [Italiano](IT-API-UO-CloseSimpleGump) · [Español](ES-API-UO-CloseSimpleGump) · [繁體中文](ZH-TW-API-UO-CloseSimpleGump) · [日本語](JA-API-UO-CloseSimpleGump) · [한국어](KO-API-UO-CloseSimpleGump)

# UO.CloseSimpleGump

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.CloseSimpleGump(object? arg0);
```

本地關閉允許透過嚴格索引關閉的伺服器口令。

## 參數

- `GumpIndex` — 強制 int — 活動伺服器口令的索引，從 0 到 GetGumpsCount()-1。這不是 GumpID/serial。負數和列表外的索引無效。開啟、關閉和重新排序視窗可以更改索引；行動前檢查GetGumpID/GetGumpSerial。

## 傳回值

void - 不回傳任何內容。結果不應解釋為伺服器或bool的確認。

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。
- 無效索引和 NoClose 不會改變任何內容。該命令不會將按鈕回應傳送到伺服器。這個答案，請使用SendGumpSelect。
- 關閉會修改清單和索引。若要批次關閉，請從最後一個索引遍歷清單到第一個索引。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。關閉第一個視窗-直接腳本

**參數與執行流程：**

- 0是索引，不是ID。如果視窗禁止關閉，它將保持開啟。

```csharp
UO.CloseSimpleGump(0);
```

### 2。關閉所有啟用的視窗 - 腳本功能

**參數與執行流程：**

- 反向遍歷減少了收盤後指數變化的影響。並行開啟新視窗時，請再次檢查清單。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var i = UO.GetGumpsCount() - 1;
    while (Truth(i >= 0))
    {
        UO.CloseSimpleGump(i);
        i = i - 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。關閉前儲存資訊-腳本類

**參數與執行流程：**

- info[1] - 儲存的 GumpID。該操作不傳回任何內容，因此結果不會指派給變數。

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            UO.CloseSimpleGump(0);
            UO.Print(Hex(info[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
